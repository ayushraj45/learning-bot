# Progress

## Pointers
- 2026-11-18 FOCUS CHANGE: interview ~2 weeks from then (about 12-02). AVP backend/frontend: core Java, Spring, React hooks. Data engineering PARKED (parked/data-engineering.md). Daily: java x2, react x1, ai x1, evening drill (java or react). Sprint order is at the bottom of curriculum.md.
- java: J1, J2 basics, J6 IoC/DI, bean scopes, lifecycle, @Transactional self-invocation done. propagation (REQUIRED vs REQUIRES_NEW) + rollback rules done. JPA N+1 done (12-02). REST validation, @ControllerAdvice, DTOs done (12-03). Boot auto-configuration done (12-04). Next: J4 synchronized/volatile.
- react: R2 re-renders + keys, R3 useState + useEffect + fetch races, useRef, React.memo/useCallback done; dependency array revisited (12-02). useContext re-render cost done (12-04). Next: useReducer, then custom hooks.
- ai: A1-A7 done for the sprint (A7: evals, observability). A9 support-bot pipeline (12-02), doc-QA permissions (12-03) done. Next: A9 coding assistant design, then rest of A8.

## Module levels
Levels: new | seen | solid | mastered
- AI seen: A1, A2, A3, A4, A5, A6, A7, A8 (injection only), A9 (support bot, doc-QA permissions)
- AI new: A10
- Java seen: J1, J2, J6 (IoC/DI, scopes, lifecycle, proxies)
- Java new: J3, J4, J5, J7
- React seen: R2, R3
- React new: R1, R4, R5, R6
- Data (parked): B1-B3 seen, B4-B9 new

## Covered
- A1: tokens/context/params, sampling, few-shot, chain-of-thought, system vs user prompts, hallucination
- A2: schema-constrained output + validate/retry; tool calling loop
- A3: embeddings + cosine; vector DB, ANN/HNSW, hybrid search
- A4: chunking, reranking, query rewriting, filters, RAG eval
- A5: agent vs workflow, memory, single vs multi-agent (planning lesson trimmed for sprint)
- A6: MCP; harness and hooks
- A7: golden set, regression runs, code checks vs LLM judge, flipped/must-pass cases
- A7: observability: traces/spans, tokens/cost, TTFT/p95, redaction + sampling
- A8: prompt injection, direct/indirect, blast radius
- J1: equals/hashCode + mutable keys; String immutability/pool/StringBuilder; immutable class, defensive copies, records
- J2: HashMap internals; ConcurrentHashMap vs synchronizedMap + check-then-act; fail-fast iterators
- J2: ArrayList vs LinkedList/ArrayDeque; TreeMap/LinkedHashMap (LRU)/PriorityQueue (top K)
- J6: IoC/beans, scanning, constructor injection, @Primary/@Qualifier, circular dependencies
- J6: bean scopes: singleton shared state/thread safety, prototype-in-singleton, ObjectProvider
- J6: bean lifecycle: injection, @PostConstruct, BeanPostProcessor/proxy, @PreDestroy (not prototypes)
- J6: proxies and @Transactional self-invocation; fixes (separate bean, TransactionTemplate)
- J6: propagation REQUIRED vs REQUIRES_NEW, rollback only on unchecked (rollbackFor), UnexpectedRollbackException (12-02)
- J6: JPA N+1: lazy per-parent queries, fetch join/@EntityGraph/@BatchSize, pagination cost, EAGER not a fix (12-02)
- J6: REST: @Valid on DTOs, @RestControllerAdvice, DTO vs entity (mass assignment), DB-backed rules (12-03)
- J6: Boot auto-configuration: conditions, @ConditionalOnMissingBean back-off, --debug report, imports file (12-04)
- R2: re-render triggers, mutation/Object.is, render vs commit; keys and reconciliation
- R3: useContext re-render cost: all consumers re-render, memoise value, split contexts, store selectors (12-04)
- R3: render snapshot, updater form, stale closures; useEffect deps/cleanup/Strict Mode; fetch races (abort/ignore)
- R3: useRef (persists without re-render; vs state and plain variables; no ref access during render)
- R3: React.memo shallow prop compare, useCallback/useMemo for stable references, when not to memoise
- R3: revisit: choosing effect dependencies (list what it reads; restructure, don't omit) (12-02)
- A9: support bot pipeline: input checks, router, RAG+tools, grounded generation, output validation, human fallback, trade-offs
- A9: doc-QA permission-aware retrieval: ACL metadata, pre vs post filtering, stale ACLs (12-03)
- B1 (parked): joins, GROUP BY/HAVING, CTEs, window functions, RANK family, running totals, LAG/LEAD, indexes, dedupe, gaps and islands
- B2-B3 (parked): star schema/grain, SCD 1/2, normalisation, ETL/ELT + idempotency

## Drills
Graded:
- 11-05 ai: context window overflow — 3/5 (no trade-offs, forgot reply-token budget)
- 11-11 ai: invented refund policy — 3/5 (good fixes, no root cause or trade-offs)
- 11-17 ai: RAG wrong chunks — 3/5 ("3-D" embeddings, chunk size as a rule, reranking costs missing)
Awaiting grade:
- java: 11-18 mutable HashMap key; 11-24 ConcurrentHashMap counter race; 11-26 TreeSet score-only comparator; 11-30 singleton field leaks user data
- react: 11-23 mutated todo state; 11-25 overlapping uploads; 11-27 chat reconnects on theme change; 12-01 memo rows + stale useCallback; 12-03 object dependency fetch loop
- ai/data (older): 11-06 window vs GROUP BY; 11-09 refund agent injection; 11-12 LOWER(email) index; 11-16 grain/fan-out

## Pacing notes
- 12-03 drill: React picked (even though Java was drilled less recently) to check the dependency-array weak spot.
- 12-02: he asked for an easier explanation of the dependency array (Lesson 54), so React slot revisited it before useContext.
- W45 and 11-12: graded drills 3/5 with a trade-off gap, so nothing solid. 👍 on indexes → go deeper (composite indexes).
- 11-26: J6 pulled ahead of J3-J5 and the rest of J1; interview close and no Spring covered yet.
- 11-27 weekly: no module skipped or marked solid (no drill at 4/5+; no questions, grades or reactions logged for Java/React).
- 11-27 weekly: Java reordered to finish high-yield J6 first, then J4, J3, J7 transactions/indexes, since only a few days remain. Exceptions/generics, J5 and rest of J1 move behind these.
- 11-27 weekly: React goes useRef/memoisation → useContext/useReducer/custom hooks → Context vs Redux/Zustand; these are core hooks and state trade-offs.
- 11-27 weekly: AI goes A7 → A9; rest of A8 after, A10 last (Python is outside the Java/React interview).
- 11-27 weekly: J7 databases includes composite indexes because of the indexes 👍 (strongest area to deepen on the backend).
