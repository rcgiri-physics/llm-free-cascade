# Changelog

## 0.11.2

### Removed
- **OpenCode Zen**: its free chat models now only work from the OpenCode client,
  and the default model (`grok-code`) is gone. `OPENCODE_API_KEY` is now ignored.

### Changed
- Replaced default models that were retired or no longer listed:
  - NVIDIA: `nvidia/nemotron-3.5-lightning-30b-a3b`
  - Cloudflare: `@cf/zai-org/glm-4.7-flash`
  - DeepSeek (paid): `deepseek-flash`

  The new models can think before answering, and thinking counts towards
  `maxTokens`, so a very low limit can now give an empty response.
- Groq's listed free limits are now 10 requests/min and 100 requests/day per
  model, down from 30 and 1,000.
- `npm run check:providers` checks NVIDIA without a key.

## 0.11.1

### Fixed
- `probe` sent a limit of 32 tokens, too few for reasoning models such as Groq's
  `gpt-oss-120b`, so working keys were reported as failing. It now sends 256.
- An empty response error now includes the provider's finish reason, so a
  `maxTokens` set too low is easy to recognise.

## 0.11.0

### Removed
- **Cerebras, SambaNova, Together, Hugging Face and LLM7**, which no longer offer
  a usable standing free tier (or, for LLM7, one that could be verified). Their
  `*_API_KEY` variables are now ignored. Any of them can still join the chain as
  a custom provider:
  `custom: { cerebras: { baseUrl: 'https://api.cerebras.ai/v1', model: '<model>', apiKey } }`

### Changed
- **Failures are classified by HTTP status first**, then by error text. A 400,
  413 or 422 about one request now skips the provider for that call instead of
  benching it for `cooldownMs`. A 5xx is never read as a rate limit because of
  digits in its text. A 402 moves on to the next key.
- A Gemini safety block no longer benches Gemini.
- Circuit-breaker cooldowns double each time the breaker trips again without a
  success in between, up to 15 minutes.
- Requests no longer follow redirects, so keys in custom headers can't reach
  another host.
- `serve`: the response `model` is now the model that answered (the provider is
  in the `x-llm-provider` header), `finish_reason` is the provider's real one,
  and non-default `presence_penalty`, `frequency_penalty`, `logprobs` and
  `logit_bias` return a 400 instead of being ignored.
- OpenRouter's default model is now `openrouter/free`; the previous default was
  retired.

### Added
- `temperature`, `topP`, `stop` and `seed` in `generate()`, also accepted by `serve`.
- `signal` in `generate()`. An aborted call rejects with code `ABORTED` and no
  provider is penalised. `serve` uses it when a client disconnects.
- `model` and `finishReason` in results. Streams report them through `model` and
  `info`, which also holds `usage` when the provider sends it in a stream.
- `sticky` option: try the provider that last succeeded first.
- `keyless` option for custom providers, for Ollama and the like.
- `onRestart` for streams: a stream that fails after sending text moves to the
  rest of the chain, and tells you to discard the partial answer.
- Context-window routing: `contextTokens`, plus remembering context-length errors
  for an hour, so prompts that won't fit skip a provider without a request.
- `fileCooldownStore()` and `LLM_CASCADE_COOLDOWN_FILE`: provider cooldowns that
  survive a restart.
- `discoverFreeModels()` and `npx llm-free-cascade free-models`.

### Fixed
- SSE: CRLF line endings, a final event with no blank line, and a large chunk
  holding many events being mistaken for one oversized event.
- An error event inside a stream was ignored, so a cut-off answer looked complete.
- A failing `cooldownStore` rejected the whole call. It now falls back to a
  local cooldown.
- `deadlineMs` could be overrun by the key and model attempts inside one provider.
- Array-style message content crashed the response parser.
- Error messages in the `{"error":"text"}`, `detail`, `errors[]` and plain-text
  shapes were lost.
- An omitted `system` sent a system message with no content.
- `serve`: dropped `temperature`, `top_p`, `stop` and `seed` without saying so, had
  no limit on how long a client could take to send a request, ignored
  backpressure, and returned a 500 for a malformed URL.
- Redaction now covers common key shapes and custom header values.

## 0.10.0

### Added
- **OpenAI-compatible server** (`npx llm-free-cascade serve`, `src/server.js`):
  `/v1/chat/completions` (plain and streaming) and `/v1/models`, so any OpenAI
  client can use the cascade. Loopback-only by default; binding elsewhere
  requires `LLM_CASCADE_SERVER_KEY`. Host-header check against DNS rebinding,
  JSON-only bodies, 1 MB body cap, `max_tokens` capped at 8192, 120 s deadline,
  provider error text never forwarded. Tools, images and `n > 1` are rejected
  with a 400. Requested in rcgiri-physics/llm-free-cascade#1.

## 0.9.0

Fixes what made the cascade slow when it had several keys and models, and
refreshes the provider list against what free tiers look like in October 2026.
Backward compatible for callers that pass `order` and pin `models` as strings
(as mcqplex does); see "Behaviour changes" for the rest.

### Added
- **Per-key and per-model rotation.** Keys are used round-robin; a rate-limited
  or rejected key rests and is skipped without a request, instead of being
  retried first on every call.
- **Model fallbacks inside a provider.** `fallbackModels` in `providers.json`
  and `models: { groq: [a, b] }`; a 429 on one model falls to the next on the
  same key before leaving the provider (most free tiers limit per model).
- **Reset-aware cooldowns** from `Retry-After`, "try again in 2m59s" hints in
  the error text, per-minute vs per-day wording, and each provider's daily
  reset time (`dayReset`).
- **Error classification.** A prompt that is too long for one provider no longer
  cools that provider for everyone; a retired model (404) is dropped for all
  keys; a 401/403 takes only that key out.
- **Circuit breaker** (`breakerMs`) for repeated timeouts / network errors / 5xx.
- `providerTimeoutMs`, `adaptiveOrder`.
- **`custom` providers** and **`baseUrls`** overrides (plus `LLM_CUSTOM_PROVIDERS`
  and `<PROVIDER>_BASE_URL` in `fromEnv()`), so a gateway like OmniRoute or
  LiteLLM, or any OpenAI-compatible endpoint, needs no code change.
- **Observability:** `stats()`, `onAttempt`, `probe()`; CLI `status` and
  `probe [--watch N] [--json]`; `npm run check:providers`.
- New providers: SiliconFlow, ModelScope, OVHcloud AI Endpoints, LLM7 (LLM7's
  free tier is marked unverified).
- `providers.json` gains `fallbackModels`, `tier`, `limits`, `limitsSource`,
  `verifiedAt`, `dayReset` and user-facing flags (`trial`, `requiresPhone`,
  `requiresCard`, `commercialOk`, `trainsOnData`, `region`). The `keys` CLI shows them.

### Behaviour changes
- **Default order is now by tier** (Groq, Gemini, Cerebras first; paid last)
  instead of Gemini first. Pass `order` (or `LLM_PROVIDER_ORDER`) to keep your own.
- **Default models are tried with their fallbacks** unless you pin a model
  (string) or use a `modelResolver`.
- **429 cooldowns are shorter and more exact** unless you set
  `rateLimitCooldownMs`, which pins them as before.
- Groq's default model is now `openai/gpt-oss-120b`; Zhipu now points at the
  international `api.z.ai` (default `glm-4.7-flash`). A key from
  `open.bigmodel.cn` needs `baseUrls: { zhipu: 'https://open.bigmodel.cn/api/paas/v4' }`.
- Pollinations' default model is `openai-fast` (the old `openai` is gone).
- Metadata corrections: Cerebras is a 30-day $5 trial, SambaNova needs a payment
  method, Cohere's trial key is non-commercial, OpenRouter's 50 requests/day is
  global per user.
- A provider on cooldown from a 429 now recovers when its keys/models do, not
  after the full `cooldownMs`.

### Not done, on purpose
- **Hedged (parallel) requests.** They double-spend free quota for a latency
  win; `providerTimeoutMs` and the circuit breaker address the cost of a slow or
  dead provider without it.
- **GitHub Models** was planned and dropped: it was retired on 2026-07-30.
