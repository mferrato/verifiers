## Summary

- Adds `NeMoRLChatCompletionsClient`, a new client type extending
  `OpenAIChatCompletionsClient` for NeMo Gym model servers
- Registers `"nemorl_chat_completions"` as a new `ClientType`
- Includes unit tests

## Motivation

NeMo Gym's verifiers_agent currently requires a pinned verifiers version
(`==0.1.9.post3`), a custom 70-line HTTP client, and a runtime patch of
`parse_response_messages` to shuttle token IDs through the pipeline.

The root cause: NeMo Gym model servers (vllm_model, openai_model) return
token information as extra fields in the chat completion message dict
(`message.prompt_token_ids`, `message.generation_token_ids`,
`message.generation_log_probs`), but `parse_tokens()` expects them as
attributes on the response/choice objects. This client bridges that gap
with a single `get_native_response` override that relocates the fields
after the standard OpenAI SDK call.

With this client, the NeMo Gym verifiers_agent can drop the version pin,
the custom HTTP client, and the runtime patch — reducing ~340 lines to ~250.

## Test plan

- [x] Unit: token IDs relocated from message to response/choice
- [x] Unit: string token IDs normalized to ints
- [x] Unit: graceful passthrough when no token data present
- [x] Unit: end-to-end flow through `from_native_response` produces `ResponseTokens`
- [x] Integration: validated on A10 GPU with Qwen3-4B + NeMo Gym + acereason-math
