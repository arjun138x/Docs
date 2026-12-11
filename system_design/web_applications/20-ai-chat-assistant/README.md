# 20. AI chat assistant

**Reference pattern:** conversational web application with streamed model responses, history, tools, and usage limits.

## Requirements and targets
- Users manage conversations, stream responses, attach supported files, and optionally invoke tools.
- Model calls are slow, costly, and can fail or emit unsafe/untrusted text; user-visible cancellation and clear generation state are essential.

## High-level architecture
```mermaid
flowchart LR
  C[Web / mobile client] --> A[Conversation API]
  A --> D[(Conversation DB)]
  A --> Q[Quota / policy]
  Q --> O[Generation orchestrator]
  O --> R[Retrieval service]
  O --> T[Tool sandbox / allowlist]
  O --> M[Model provider]
  M --> O
  O --> S[Stream gateway]
  S --> C
  A --> E[Usage / audit events]
```

## Interfaces and data
- `POST /conversations`, `POST /conversations/{id}/turns` (stream response), cancel generation, list history, and file-upload session.
- Conversation, turn, model/config version, token usage, tool invocation/result, attachment reference, safety decision, and idempotency/request ID.
- Persist user turn before generation; store assistant response and terminal state even when model output fails partway.

## Main flows
1. Authenticate, enforce tenant/user quota and content policy, validate input, and create generation record.
2. Orchestrator assembles bounded context, retrieves authorized data if enabled, and calls provider with timeout/cancellation. Stream deltas over SSE/WebSocket.
3. Tool calls require schema validation, per-tool authorization, sandboxing, and explicit side-effect confirmation where appropriate. Record tool inputs/outputs under retention policy.
4. Finalize response, token/cost usage, and safety metadata; support retry as a new generation linked to the prior attempt.

## Full-stack, scale, and operations
- Client: token streaming, cancel/regenerate, partial/error states, keyboard/screen-reader behavior, citations/source disclosure, and safe rendering (sanitize Markdown/HTML).
- Queue or limit expensive generations; separate interactive inference from batch jobs. Bound context, output tokens, attachments, and concurrent requests.
- Treat prompts, retrieved documents, and model output as untrusted; prevent prompt injection from granting tools access. Avoid secrets in context; isolate tenants and tools.
- Monitor time-to-first-token, generation completion/abort, provider errors, token/cost per user, queue wait, tool failures, and safety review signals.
- Test stream disconnect/reconnect, provider timeout, cancellation race, cross-tenant retrieval, malicious document/tool input, output rendering, and quota races.

## Key trade-offs
- Larger context can improve continuity but raises cost/latency and may introduce irrelevant or sensitive data.
- Provider fallback improves availability only if privacy, model behavior, and output compatibility are acceptable and disclosed.

