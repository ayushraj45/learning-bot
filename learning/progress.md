# Progress

## Pointers
- 2026-11-18 FOCUS: AVP backend/frontend interview (estimated about 12-02; no newer date logged): core Java, Spring, React hooks. Data engineering PARKED (parked/data-engineering.md). Daily: java x2, react x1, ai x1, evening drill (java or react). Sprint order is at the bottom of curriculum.md.
- java: J3 collect/groupingBy done (12-14); parallel streams done (12-14), flatMap trimmed (same idea as JS); isolation levels done (12-16); optimistic vs pessimistic locking done (12-16); composite indexes done (12-17); REST idempotency done (12-17); connection pooling done (12-21); offset vs keyset pagination done (12-21); try-with-resources done (12-22); checked vs unchecked done (12-22); generics invariance/PECS/erasure done (12-24); JVM heap/stack/GC roots/leaks done (12-25); G1 regions/pause target/OOM heap dump done (12-28); abstract class vs interface done (12-29); Optional done (12-30); J1 init order done (12-31); J6 Spring Security filter chain/JWT/401 vs 403 done (01-01); next J6 testing, then AOP/caching.
- react: custom hooks/rules of hooks done (12-09); Context vs Zustand/Redux done (12-11); TanStack Query done (12-16); error boundaries done (12-17); lazy/Suspense done (12-18); controlled vs uncontrolled inputs done (12-21); list virtualisation done (12-23); React Profiler done (12-25); SPA auth flow/token storage done (12-28); RTL basics done (12-29); client-side routing done (12-30); virtualised row state drill (12-30); CORS/preflight done (12-31); XSS done (01-01); XSS drill (01-01); next R5 CSRF detail.
- ai: streaming LLM to React via SSE done (12-17); parameters vs tokens vs context weak spot revisited (12-21); asyncio lazy coroutines/gather/blocking done (12-23); generators + LLM streaming done (12-24); pydantic validation of LLM output done (12-25); decorators + retry done (12-28); GIL done (12-29), A10 finished; embeddings/chunk size weak spot revisited (12-30); context budget weak spot revisited via RAG top-k (12-31); next revisit parameters vs tokens, decorator layers.

## Module levels
Levels: new | seen | solid | mastered
- Java seen: J1 (equals/strings/immutability, exceptions, generics), J2, J6 (core, transactions, JPA N+1, REST, auto-config). J4 (volatile/synchronized, locks, thread pools, CompletableFuture). J3 (stream laziness, groupingBy, parallel streams). J7 (isolation levels, locking, indexes, idempotency, pooling, pagination). J5 (heap/stack, GC roots, leaks)
- React seen: R2, R3 (hooks incl. useContext, custom hooks). R4 (Context vs stores, TanStack Query, error boundaries, lazy, inputs, virtualisation, profiling). R5 (CORS, XSS). New: R1, R6
- AI seen: A1-A7, A8 (injection, prompt caching, fine-tuning vs RAG, routing), A9 (support bot, doc-QA). A10 (asyncio)
- Data (parked): B1-B3 seen, B4-B9 new

## Covered
- J1: equals/hashCode + mutable keys; Strings/pool/StringBuilder; immutable class, records — seen
- J2: HashMap, ConcurrentHashMap, fail-fast iterators, list/queue/map choices (LRU, top K) — seen
- J6: IoC/DI, bean scopes, lifecycle — seen
- J6: @Transactional proxies/self-invocation, REQUIRED vs REQUIRES_NEW, rollback rules — seen
- J6: JPA N+1; REST validation/@ControllerAdvice/DTOs; Boot auto-configuration — seen
- J4: volatile (visibility) vs synchronized (exclusion), count++ race, atomics — seen (12-07)
- J4: deadlock, lock ordering, tryLock, jstack — seen (12-07)
- J4: ReentrantLock vs synchronized (tryLock, interruptible, fair, Conditions, unlock in finally) — seen (12-09)
- J4: ExecutorService, bounded queue, rejection policy, CPU vs I/O pool sizing — seen (12-10)
- J4: CompletableFuture (thenCombine/thenCompose, common pool trap, timeouts, errors) — seen (12-11)
- J3: streams: lambdas/method refs, intermediate vs terminal, laziness, no reuse — seen (12-11)
- J3: collect, groupingBy + downstream collectors, toMap duplicate keys — seen (12-14)
- J3: parallel streams (common pool, shared state, when worth it) — seen (12-14)
- J7: isolation levels, lost update under @Transactional — seen (12-16)
- J7: optimistic (@Version, retry or 409) vs pessimistic (FOR UPDATE) locking — seen (12-16)
- J7: composite indexes (leftmost prefix, equality before range/sort, write cost) — seen (12-17)
- J7: REST idempotency (safe retries, Idempotency-Key, unique constraint, same transaction) — seen (12-17)
- J7: connection pooling (HikariCP, exhaustion from remote calls inside transactions, sizing) — seen (12-21)
- J7: pagination (offset cost and duplicates, keyset with tie-breaker, Page vs Slice) — seen (12-21)
- R2: re-render triggers, mutation, render vs commit, keys — seen
- R4: client-side routing (History API, route params, refresh 404 and index.html fallback, Link vs anchor) — seen (12-30)
- R3: useState snapshot/updater/stale closures; useEffect deps (revisited 12-02)/cleanup/fetch races — seen
- R3: useRef; React.memo/useCallback/useMemo; useContext re-render cost — seen
- R3: useReducer vs useState, pure reducer, stable dispatch — seen (12-07)
- R3: custom hooks (share logic not state), rules of hooks (call order) — seen (12-09)
- R4: Context vs Zustand/Redux Toolkit (selectors, when each) — seen (12-11)
- R4: TanStack Query (query keys, staleTime, dedupe, invalidation) — seen (12-16)
- R4: error boundaries (render-only, not handlers/async, placement, reset via key) — seen (12-17)
- R4: code splitting (React.lazy + Suspense, default export, route-level, chunk failure + error boundary) — seen (12-18)
- A1: tokens/context, sampling, prompting patterns, system prompts, hallucination — seen
- A1: parameters vs tokens vs context window revisit (weights fixed at inference, chat memory is resent text) — seen (12-21)
- A2-A4: structured output, tool calling, embeddings, vector DB/hybrid, RAG chunking/reranking/eval — seen
- A5-A6: agents vs workflows, memory, multi-agent, MCP, harness/hooks — seen
- A7: golden set evals, observability/tracing — seen
- A8: prompt injection — seen
- A8: prompt caching (stable prefix first, expiry/write cost) — seen (12-10)
- A8: model routing and cascades (hard checks, escalation cost, evals per route) — seen (12-14)
- A8: fine-tuning vs RAG (knowledge vs behaviour, costs of each) — seen (12-11)
- A9: support bot pipeline, doc-QA permission-aware retrieval, coding assistant (search tools, test loop, sandbox) — seen (12-07)
- A1: context budget revisit (reply tokens share the window, stop reason, trimming costs) — seen (12-16)
- A9: streaming LLM answers via SSE to React (fetch reader, AbortController cancel, batch renders) — seen (12-17)
- R4: controlled vs uncontrolled inputs (re-render cost, FormData, undefined-value warning) — seen (12-21)
- J1: try-with-resources (reverse close, suppressed exceptions, finally overwrite trap) — seen (12-22)
- J1: checked vs unchecked (recoverable vs bug, wrap with cause, lambdas, Spring rollback default) — seen (12-22)
- J1: generics (invariance, ? extends / ? super, PECS, erasure) — seen (12-24)
- R4: list virtualisation (cost is mounted DOM nodes, windowing, lost row state, find-in-page, when to skip) — seen (12-23)
- A10: asyncio (coroutine lazy until awaited, gather = Promise.all, blocking call freezes loop, to_thread) — seen (12-23)
- A10: generators (lazy yield, single use, async generators, StreamingResponse for LLM tokens) — seen (12-24)
- A10: pydantic (runtime validation, coercion vs strict, validate LLM JSON, capped retry with errors fed back, model_json_schema) — seen (12-25)
- J5: heap vs stack, GC roots/reachability, young/old, leak = reachable but unused (static cache) — seen (12-25)
- R4: profiling (Profiler record, "why did this render", parent-rendered vs props changed, prod build, measure before memo) — seen (12-25)
- J5: G1 (regions, garbage-first, MaxGCPauseMillis is a goal, stop-the-world, OOM heap dump + dominator tree) — seen (12-28)
- R4: SPA auth (localStorage XSS risk vs httpOnly cookie + CSRF, in-memory access token + refresh cookie, route guards are UX, 401 interceptor) — seen (12-28)
- A10: decorators (wrap fn, 3 layers with args, functools.wraps, retry only transient errors, async wrapper) — seen (12-28)
- A10: GIL (one thread runs Python code at a time, released on I/O, multiprocessing for CPU, locks still needed) — seen (12-29)
- J1: abstract class vs interface (state, single inheritance, default-method clash, template method) — seen (12-29)
- R4: React Testing Library (test behaviour, getBy/findBy/queryBy, userEvent, mock network with MSW) — seen (12-29)
- A3/A4: embedding dimensions + chunk size revisit (trade-offs, split by structure, measure retrieval) — seen (12-30)
- J1: Optional (orElse always evaluated vs orElseGet, orElseThrow, not for fields/params) — seen (12-30)
- A1/A4: context budget vs RAG top-k revisit (reserve reply tokens first, stop reason, rerank) — seen (12-31)
- J6: Spring Security filter chain (authn vs authz, JWT filter, SecurityContext, rule order, why @ControllerAdvice misses filter errors) — seen (01-01)
- J1: initialisation order (static, parent before child, overridable call in constructor NPE) — seen (12-31)
- R5: CORS (origin, preflight, credentials, Spring Security cors, not CSRF protection) — seen (12-31)
- R5: XSS (JSX escaping, dangerouslySetInnerHTML + DOMPurify, javascript: URLs, CSP, httpOnly limits) — seen (01-01)
- B1-B3 (parked): SQL joins to window functions, indexes, dedupe, star schema, SCDs, ETL/ELT — seen

## Drills
Graded:
- 11-05 ai: context window overflow — 3/5 (no trade-offs, forgot reply-token budget)
- 11-11 ai: invented refund policy — 3/5 (good fixes, no root cause or trade-offs)
- 11-17 ai: RAG wrong chunks — 3/5 ("3-D" embeddings, chunk size as a rule, no reranking costs)
Awaiting grade:
- java: 11-18 mutable HashMap key; 11-24 ConcurrentHashMap counter race; 11-26 TreeSet score-only comparator; 11-30 singleton field leaks user data; 12-05 fetch join + Pageable paginates in memory; 12-09 checked exception commits (rollbackFor); 12-12 pool starvation (task waits on own pool, J4); 12-16 LazyInitializationException with open-in-view off (J6); 12-18 toMap duplicate key + parallel HashMap race (J3)
- react: 12-23 error boundary misses async/handler errors (R4); 11-23 mutated todo state; 11-25 overlapping uploads; 11-27 chat reconnects on theme change; 12-01 memo rows + stale useCallback; 12-03 object dependency fetch loop; 12-07 setInterval stale closure stuck at 1; 12-11 useCart state not shared; 12-14 edit form keeps previous user's name (useState from prop); 12-17 search box fetch race (stale results); 12-21 TanStack query key missing the status filter (R4); 12-28 parallel 401s + rotating refresh token race (R4); 12-30 virtualised rows lose typed note (R4)
- java (cont.): 12-25 self-invocation REQUIRES_NEW audit lost (J6); 12-22 finally close() masks original exception (J1); 12-24 raw List heap pollution / erasure CCE (J1); 12-29 cache key without equals/hashCode leaks memory (J5/J1); 12-31 orElse(repo.save()) inserts for existing users (J1)
- ai/data (older): 11-06 window vs GROUP BY; 11-09 refund agent injection; 11-12 LOWER(email) index; 11-16 grain/fan-out

## Pacing notes
- Up to 11-27: no drill at 4/5+, so nothing solid (graded drills 3/5, trade-off gap). J6 pulled ahead of J3-J5 and rest of J1 (11-26) for interview time; Java then J4, J3, J7; React hooks then state libraries; AI A7 → A9 → rest of A8, A10 last (Python is outside the interview).
- 👍 on indexes → J7 databases goes deeper (composite indexes).
- 12-02: he asked for an easier dependency-array explanation (Lesson 54), so it was revisited before useContext; 12-03 drill checks it.
- 12-05 weekly: no module skipped or marked solid; no grades or reactions in the 11-30 to 12-05 logs, only the one dependency-array question.
- 12-05 weekly: sprint order unchanged; curriculum.md now lists only the remaining items.
- 12-12 weekly: 👍 on ReentrantLock (12-09): locks can go deeper (ReadWriteLock/StampedLock) only if time allows; J4 stays `seen` since no drill grade. No questions or grades this week (W50); sprint order unchanged. Drills are piling up ungraded, so keep them short.
- 12-18 weekly (W51): no questions, grades or reactions logged; nothing marked solid, sprint order unchanged. Still missing J1 exceptions/generics and J5 JVM: do them after pooling/pagination since they are core-Java interview staples. Drills stay short.
- 12-25 note: interview date (about 12-02) has passed with no newer date logged; keep the sprint going at the same pace.
- 12-25 weekly (W52): no questions, grades or reactions logged; nothing solid, sprint order unchanged. J1 exceptions/generics and first J5 lesson now done. Remaining Java priority: J5 G1/OOM, then J6 Spring Security/testing, J7 resilience/caching/design; React R4 forms/routing/RTL then R5 (CORS, XSS, storage), R6. AI: finish A10 (decorators, GIL) and stop there; Python is outside the interview.
- 12-05 weekly: Java drills lean to J6 (only the singleton drill so far covers Spring): transactions, N+1, REST, auto-config.
