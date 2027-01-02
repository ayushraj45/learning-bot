# Progress

## Pointers
- 2026-11-18 FOCUS: AVP backend/frontend interview (estimated about 12-02; no newer date logged): core Java, Spring, React hooks. Data engineering PARKED (parked/data-engineering.md). Daily: java x2, react x1, ai x1, evening drill (java or react). Sprint order is at the bottom of curriculum.md.
- java: last lesson J6 Spring Security (01-01); next J6 testing, then AOP/caching.
- react: last lesson R5 XSS (01-01); next R5 CSRF detail.
- ai: A1-A10 finished; next revisit parameters vs tokens, decorator layers.
- drills: last java 12-31, last react 01-01.

## Module levels
Levels: new | seen | solid | mastered
- Java seen: J1, J2, J3, J4, J5, J6, J7 (databases/API parts; resilience, caching, design, patterns not yet)
- React seen: R2, R3, R4, R5 (CORS, XSS). New: R1, R6
- AI seen: A1-A10
- Data (parked): B1-B3 seen, B4-B9 new

## Covered (all "seen")
- J1: equals/hashCode + mutable keys; String pool/StringBuilder; immutability/records
- J1: try-with-resources; checked vs unchecked; generics (PECS, erasure)
- J1: abstract class vs interface; Optional; initialisation order
- J2: HashMap, ConcurrentHashMap, fail-fast iterators, choosing list/map/queue (LRU, top K)
- J3: stream laziness; collect/groupingBy/toMap; parallel streams (flatMap trimmed, same idea as JS)
- J4: volatile vs synchronized/atomics; deadlock; ReentrantLock; thread pools; CompletableFuture
- J5: heap/stack, GC roots, leaks; G1, OOM heap dump
- J6: IoC/DI, bean scopes, lifecycle; Boot auto-config; validation/@ControllerAdvice/DTOs
- J6: @Transactional (proxy, self-invocation, propagation, rollback rules); JPA N+1
- J6: Spring Security filter chain, JWT, 401 vs 403
- J7: isolation levels; optimistic vs pessimistic locking; composite indexes
- J7: idempotency; connection pooling; offset vs keyset pagination
- R2: re-render triggers, mutation, render vs commit, keys
- R3: useState/stale closures; useEffect deps (revisited 12-02)/cleanup/races; useRef
- R3: memo/useCallback/useMemo; useContext cost; useReducer; custom hooks/rules
- R4: Context vs Zustand/Redux; TanStack Query; error boundaries; lazy/Suspense
- R4: controlled vs uncontrolled inputs; virtualisation; Profiler
- R4: routing + refresh 404; SPA auth/token storage; React Testing Library
- R5: CORS/preflight; XSS
- A1: tokens, sampling, prompting, hallucination; revisits on parameters vs tokens (12-21) and context budget (12-16, 12-31)
- A2-A4: structured output, tools, embeddings/vector search, RAG (chunk/dimension revisit 12-30)
- A5-A7: agents, memory, multi-agent, MCP, harness/hooks, evals, tracing
- A8: prompt injection, prompt caching, fine-tuning vs RAG, model routing
- A9: support bot, doc-QA, coding assistant, SSE streaming to React
- A10: asyncio, generators, pydantic, decorators, GIL
- B1-B3 (parked): SQL joins to window functions, indexes, dedupe, star schema, SCDs, ETL/ELT

## Drills
Graded (all AI):
- 11-05 context window overflow — 3/5 (no trade-offs, forgot reply-token budget)
- 11-11 invented refund policy — 3/5 (good fixes, no root cause or trade-offs)
- 11-17 RAG wrong chunks — 3/5 ("3-D" embeddings, chunk size as a rule, no reranking costs)
Awaiting grade (full text in question-bank.md):
- java: 11-18, 11-24, 11-26, 11-30, 12-05, 12-09, 12-12, 12-16, 12-18, 12-22, 12-24, 12-25, 12-29, 12-31
- react: 11-23, 11-25, 11-27, 12-01, 12-03, 12-07, 12-11, 12-14, 12-17, 12-21, 12-23, 12-28, 12-30, 01-01
- ai/data (older): 11-06, 11-09, 11-12, 11-16

## Pacing notes
- To 12-18 (W45-W51): no drill at 4/5+, so nothing solid (graded drills 3/5, trade-off gap). J6 pulled ahead for interview time; AI A10 last (Python is outside the interview).
- 👍 on composite indexes (J7 went deeper) and on ReentrantLock (12-09: ReadWriteLock/StampedLock only if time allows).
- 12-02: asked for an easier dependency-array explanation; revisited, 12-03 drill checks it (ungraded).
- 12-05: Java drills lean to J6 (transactions, N+1, REST, auto-config).
- 12-25: interview date (about 12-02) has passed with no newer date logged; keep the same pace.
- W53 (01-02): one question (decorators, 12-28), no grades or reactions; nothing solid, no module skipped on drill evidence.
- W53: R1 trimmed to TypeScript-in-React typing, because he is already strong in JS/TS.
- W53: sprint order rebuilt from what is left, common mid-senior questions first; AI A1-A10 done, so the AI slot moves to weak-spot revisits and LLM-in-Spring/React topics.
