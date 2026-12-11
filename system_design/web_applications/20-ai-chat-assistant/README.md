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

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. AI response‌ను stream చేయడం వల్ల ఏమి ప్రయోజనం?
**సమాధానం:** పూర్తి సమాధానం కోసం వేచి ఉండకుండా మొదటి token వెంటనే చూపవచ్చు; perceived latency తగ్గుతుంది. Stream connection తెగినా generation state‌ను నిల్వ చేసి, client‌కు completed/partial/failed స్థితి స్పష్టంగా చూపాలి.

### 2. ప్రతి prompt‌కు quota ఎలా అమలు చేస్తారు?
**సమాధానం:** User/tenant ఆధారంగా request rate, concurrent generation, input/output token పరిమితులు అమలు చేస్తాను. Generation ప్రారంభానికి ముందు quota reserve చేసి, పూర్తయ్యాక వాస్తవ usage‌తో సర్దుబాటు చేస్తాను.

### 3. Model provider timeout వచ్చినప్పుడు ఏమి చేస్తారు?
**సమాధానం:** Generation‌ను failed లేదా partialగా గుర్తించి, user‌కు retry/cancel ఎంపిక ఇస్తాను. అదే request‌ను తెలియకుండా మళ్లీ పంపి duplicate ఖర్చు చేయకుండా request ID, provider state, usage‌ను track చేస్తాను.

### 4. Conversation context‌ను ఎలా నిర్వహిస్తారు?
**సమాధానం:** అవసరమైన turns‌ను మాత్రమే token budgetలో చేర్చి, పాత భాగాలను summarize చేయవచ్చు. Contextలో sensitive data, tenant boundary, relevance తనిఖీ చేసి, ప్రతి provider request‌కు పరిమితి పెడతాను.

### 5. Retrieval-augmented generationలో tenant isolation ఎలా కాపాడుతారు?
**సమాధానం:** Retrieval సమయంలో authenticated tenant/user scope‌ను తప్పనిసరిగా filter చేస్తాను. Retrieved document‌ను untrusted input‌గా పరిగణించి, promptలోని సూచనలను tool authorization‌కు బదులుగా ఉపయోగించను.

### 6. Tool calling‌ను సురక్షితంగా ఎలా అమలు చేస్తారు?
**సమాధానం:** Allowlisted tools మాత్రమే expose చేసి, input schema validate చేసి, ప్రతి call‌కు user/tenant authorization మళ్లీ తనిఖీ చేస్తాను. Side-effect ఉన్న చర్యలకు confirmation, sandbox, timeout, audit log అవసరం.

### 7. Prompt injection నుంచి ఎలా రక్షిస్తారు?
**సమాధానం:** Retrieved content లేదా user prompt‌ను trusted policyగా చూడను. Tool permissions‌ను model output నుంచి నేరుగా నిర్ణయించకుండా, server-side policyలో అమలు చేస్తాను; tools‌కు కనీస access, bounded arguments ఇస్తాను.

### 8. Model output browser‌లో సురక్షితంగా ఎలా చూపిస్తారు?
**సమాధానం:** Model output‌ను untrustedగా పరిగణించి, HTML/Markdown‌ను sanitize చేస్తాను; links‌ను validate చేసి unsafe schemes‌ను నిరాకరిస్తాను. Streamingలో partial markup వల్ల script అమలు జరగకుండా renderer‌ను రక్షిస్తాను.

### 9. Model provider fallback ఎప్పుడు ఉపయోగించాలి?
**సమాధానం:** ప్రత్యామ్నాయ provider privacy, region, quality, latency, output format అవసరాలను తీరుస్తేనే fallback చేస్తాను. User data బదిలీ, behavior మార్పు ప్రభావాన్ని పరిగణించి, అవసరమైతే productలో disclose చేస్తాను.

### 10. AI chat service‌లో ఏ metrics ముఖ్యమైనవి?
**సమాధానం:** Time-to-first-token, completion/abort/error rate, provider latency, token ఖర్చు, queue wait, tool failures, safety review signals‌ను చూస్తాను. Prompt లేదా వ్యక్తిగత సమాచారం metrics/logs‌లో అనవసరంగా నిల్వ చేయను.

