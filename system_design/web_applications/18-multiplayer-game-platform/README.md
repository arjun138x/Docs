# 18. Multiplayer game platform

**Reference pattern:** browser-accessible real-time multiplayer rooms with matchmaking and persistent accounts.

## Requirements and targets
- Authenticate players, match into sessions, exchange low-latency input/state, record results, and recover from disconnects.
- Game simulation is latency-sensitive; rankings/rewards are durable and must resist client tampering.

## High-level architecture
```mermaid
flowchart LR
  C[Game clients] --> G[Edge / realtime gateway]
  G --> M[Matchmaking]
  M --> S[Session allocator]
  S --> R[Authoritative game server]
  R --> G
  R --> E[Match result event]
  E --> P[Progression / ranking]
  P --> D[(Player DB)]
  G --> A[Auth + abuse controls]
```

## Interfaces and data
- `POST /matchmaking/tickets`, `GET /players/{id}`, and realtime `join`, `input`, `state`, and `result` messages over the session connection.
- HTTPS APIs for profile, matchmaking, inventory; WebSocket/UDP-like transport for session input/state depending on platform.
- Session ID, player membership, server tick, input sequence, authoritative state, result, rating, and reward ledger.
- Client sends intent/input, never authoritative score, currency, or final outcome.

## Main flows
1. Matchmaker validates region, mode, skill band, and party constraints; creates a session on a healthy server and issues short-lived join credentials.
2. Server simulates authoritative state at fixed ticks, validates input rate/range, and broadcasts snapshots or deltas.
3. Disconnect policy allows bounded reconnect using session token; server emits signed/validated result event once. Progression consumer deduplicates result ID.

## Full-stack, scale, and operations
- Client: interpolation/prediction with reconciliation, reconnect state, controller/keyboard accessibility, patch/version checks, and clear network-quality feedback.
- Place sessions near players; autoscale by active sessions/CPU and drain gracefully. Persist only necessary snapshots/results, not every ephemeral frame.
- Secure matchmaking/join tokens, anti-cheat telemetry with privacy limits, rate limits, account recovery, and abuse reporting.
- Monitor tick duration, input-to-state latency, packet loss, disconnects, matchmaking wait, server utilization, cheating flags, and reward inconsistencies.
- Test jitter/loss, clock skew, server crash, reconnect, duplicate result, malicious input rate, version mismatch, and overload degradation.

## Key trade-offs
- Client prediction improves feel but can diverge; authoritative server corrects state.
- Regional matchmaking lowers latency but may increase queue time; make the policy visible/configurable.

## ఇంటర్వ్యూ ప్రశ్నలు మరియు సమాధానాలు

### 1. మల్టీప్లేయర్ గేమ్‌లో authoritative game server ఎందుకు అవసరం?
**సమాధానం:** గేమ్‌లో తుది state, స్కోరు, విజయం/ఓటమి వంటి నిర్ణయాలను server తీసుకోవాలి. Client పంపే input‌ను మాత్రమే server ధృవీకరించి simulation నడుపుతుంది. Client‌నే authoritative‌గా నమ్మితే, మార్పు చేసిన client ద్వారా score లేదా rewards‌ను మోసం చేయవచ్చు.

### 2. Client prediction మరియు server reconciliation ఎలా పనిచేస్తాయి?
**సమాధానం:** కదలిక వెంటనే కనిపించడానికి client తన input‌ను స్థానికంగా అమలు చేసి అంచనా state చూపిస్తుంది. అదే సమయంలో input‌ను sequence number‌తో server‌కు పంపుతుంది. Server authoritative state‌ను తిరిగి పంపినప్పుడు, client తన అంచనాతో పోల్చి తేడా ఉంటే సరిచేసుకుంటుంది. దీని వల్ల స్పందన వేగంగా ఉంటుంది, కానీ server‌దే తుది నిర్ణయం.

### 3. ఆటగాళ్లను match చేయడానికి ఏ అంశాలను పరిగణిస్తారు?
**సమాధానం:** Region/latency, game mode, skill rating, party size, platform లేదా version compatibility, అలాగే వేచి ఉన్న సమయాన్ని పరిగణించాలి. ముందుగా గట్టి skill పరిధిలో వెతికి, queue ఎక్కువసేపు ఉంటే పరిధిని క్రమంగా విస్తరించవచ్చు. Matchmaking వేగం, ఆట నాణ్యత మధ్య సమతుల్యం అవసరం.

### 4. గేమ్ server‌లు ఎక్కువ మంది ఆటగాళ్లను ఎలా నిర్వహిస్తాయి?
**సమాధానం:** ప్రతి match/session‌కు సరిపోయే game server‌ను కేటాయించి, sessions‌ను region ఆధారంగా సమీపంలో ఉంచుతాను. Active sessions, CPU వినియోగం, tick సమయం వంటి metrics ఆధారంగా capacity పెంచుతాను. Matchmaking/API సేవలను simulation server‌ల నుండి వేరుగా ఉంచితే వాటిని స్వతంత్రంగా scale చేయవచ్చు.

### 5. ఆటగాడి network disconnect అయితే ఏమి చేస్తారు?
**సమాధానం:** పరిమిత సమయం పాటు session‌ను నిలిపి, ఆటగాడికి short-lived reconnect token ఇస్తాను. తిరిగి కనెక్ట్ అయిన client తన చివరి server tick లేదా sequence‌ను పంపుతుంది; server ప్రస్తుత authoritative state‌ను అందిస్తుంది. Reconnect గడువు ముగిస్తే game mode నియమాల ప్రకారం ఆటగాడిని తొలగించడం లేదా AI‌తో భర్తీ చేయడం జరుగుతుంది.

### 6. ప్రతి game tick‌ను database‌లో ఎందుకు నిల్వ చేయకూడదు?
**సమాధానం:** ప్రతి tick‌ను నిల్వ చేయడం వల్ల write volume, ఖర్చు, latency చాలా పెరుగుతాయి. సాధారణంగా live state‌ను memoryలో ఉంచి, అవసరమైన checkpoints, match ఫలితాలు, progression మార్పులను మాత్రమే durable storage‌లో రాస్తాను. Replay లేదా anti-cheat అవసరాలుంటే పరిమిత input/event log‌ను విడిగా నిల్వ చేయవచ్చు.

### 7. Duplicate match-result event వల్ల rewards రెండుసార్లు రాకుండా ఎలా చూస్తారు?
**సమాధానం:** ప్రతి result‌కు స్థిరమైన unique event ID ఇస్తాను. Progression consumer ఆ ID‌ను transaction‌లో నమోదు చేసి, ఇప్పటికే ప్రాసెస్ అయి ఉంటే మళ్లీ reward ఇవ్వకుండా చేస్తుంది. Event ప్రచురణకు outbox pattern, consumer‌కు idempotency ఉపయోగిస్తాను.

### 8. Latency, consistency మధ్య ఏ trade-off ఉంటుంది?
**సమాధానం:** ప్రతి చర్యకు database round-trip కోసం వేచి ఉంటే consistency బలపడుతుంది కానీ gameplay నెమ్మదిస్తుంది. కాబట్టి వేగంగా మారే gameplay state‌ను authoritative server memoryలో తక్కువ latencyతో నిర్వహిస్తాను; ముఖ్యమైన ఫలితాలు, inventory, rewards‌ను మాత్రమే durable మరియు నియంత్రిత మార్గంలో commit చేస్తాను. Server క్రమం, tick లేదా input sequence ద్వారా state‌ను సమన్వయం చేస్తాను.

### 9. Client-side cheating‌ను ఎలా తగ్గిస్తారు?
**సమాధానం:** Client‌ను నమ్మదగిన authority‌గా పరిగణించను. Server input రేటు, విలువల పరిధి, కదలిక వేగం, game rules‌ను validate చేస్తుంది; score, currency, final result‌ను client నుంచి స్వీకరించదు. అసాధారణ ప్రవర్తనను గమనించి rate-limit లేదా review చేస్తాను. Telemetry ఆధారంగా మాత్రమే ఆటగాడిని శిక్షించకుండా false positive ప్రమాదాన్ని కూడా పరిగణిస్తాను.

### 10. ఈ వ్యవస్థను ఎలా పరీక్షించి పర్యవేక్షిస్తారు?
**సమాధానం:** Unit మరియు integration tests‌తో పాటు packet loss, jitter, latency, clock skew, disconnect/reconnect, server crash, duplicate events, peak load వంటి పరిస్థితులను simulation/load tests‌లో పరీక్షిస్తాను. Production‌లో tick duration, input-to-state latency, packet loss, disconnect రేటు, matchmaking wait, server utilization, result-processing lag వంటి metrics‌ను పర్యవేక్షిస్తాను. User‌కు కనిపించే సమస్యల ఆధారంగా alerts ఏర్పాటు చేస్తాను.

