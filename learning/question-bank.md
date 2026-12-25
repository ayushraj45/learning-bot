# Question bank

Interview questions already asked or taught, so none repeat. Format: `- <question> (track, module) — <date> — grade if drill`

## Java
- What happens if you override equals but not hashCode? (J1) — 11-18
- Drill: key mutated after HashMap put, get returns null; why, 2 fixes with costs? (J1) — 11-18 — awaiting grade
- Why is String immutable, what does new String("hi") == "hi" give, StringBuilder vs += in loops? (J1) — 11-19
- How do you create an immutable class? Is `final` enough? Are records immutable? (J1) — 11-20
- How does HashMap work internally, including collision and resize? (J2) — 11-23
- ConcurrentHashMap vs synchronizedMap; why is containsKey+put still a race? (J2) — 11-23
- Why does removing inside a for-each throw ConcurrentModificationException, and how do you fix it? (J2) — 11-24
- ArrayList vs LinkedList; is LinkedList insert really O(1)? (J2) — 11-24
- Drill: ConcurrentHashMap containsKey/get/put counter loses counts; why, fixes with costs? (J2) — 11-24 — awaiting grade
- TreeMap vs LinkedHashMap vs PriorityQueue; LRU cache and top K? (J2) — 11-26
- Drill: TreeSet with score-only comparator drops a tied player; why, fix, cost if score mutates? (J2) — 11-26 — awaiting grade
- What is IoC/DI, why constructor injection, what if two beans match or depend on each other? (J6) — 11-27
- Are Spring singletons thread-safe; what happens if you inject a prototype into one? (J6) — 11-30
- Walk through the bean lifecycle; why might @Transactional not work from @PostConstruct? (J6) — 11-30
- volatile vs synchronized; is volatile count++ thread-safe? (J4) — 12-07
- Write or spot a deadlock; how do you prevent (lock ordering, tryLock) and detect (thread dump) it? (J4) — 12-07
- When would you pick ReentrantLock over synchronized? (J4) — 12-09
- Why is newFixedThreadPool risky, and how do you size a thread pool? (J4) — 12-10
- Endpoint calls slow services sequentially; how do you parallelise with CompletableFuture, and why not the common pool? (J4) — 12-11
- Drill: singleton service keeps userId in a field, users see others' data; why, synchronized vs prototype, better fix + cost? (J6) — 11-30 — awaiting grade
- Why didn't my @Transactional method roll back (self-invocation, proxy)? (J6) — 12-01
- Outer catches inner exception but whole transaction rolls back; does a checked exception roll back? (REQUIRED/REQUIRES_NEW) (J6) — 12-02
- List endpoint slows as data grows; what is N+1 and how do you fix it (fetch join vs EntityGraph vs BatchSize)? (J6) — 12-02
- How do you handle validation and errors in a REST API, and why DTOs instead of entities? (J6) — 12-03
- How does Spring Boot auto-configuration work; how do you override it or debug a missing bean? (J6) — 12-04
- Drill: collection fetch join + Pageable returns 20 orders but SQL has no LIMIT and OOMs; why, fix, cost? (J6) — 12-05 — awaiting grade
- Drill: @Transactional method throws checked IOException after markPaid, order stays PAID; why, fixes with costs, runtime exception case? (J6) — 12-09 — awaiting grade
- What does a stream with map but no terminal operation print, and why (laziness, intermediate vs terminal)? (J3) — 12-11
- Total order amount per customer with streams (groupingBy downstream vs toMap duplicate keys)? (J3) — 12-14
- Would you use parallel streams in a web service; what goes wrong (common pool, shared mutable state)? (J3) — 12-14

- Drill: fixed pool of 4, tasks submit subtasks to the same pool and call get(); freezes under load with idle CPU; why, 2 fixes with costs, why a bigger pool isn't a fix? (J4) — 12-12 — awaiting grade
- Drill: toMap crashes on duplicate customer ids in prod; parallelStream + HashMap "fix" gives wrong totals; why, 2 correct ways with costs? (J3) — 12-18 — awaiting grade
- Two concurrent withdrawals overdraw despite @Transactional; why (isolation levels, lost update), how to fix? (J7) — 12-16

- Taught: what errors do error boundaries not catch, where to place them? (R4) — 12-17
- Drill: open-in-view=false, returning an entity with lazy items throws LazyInitializationException; why, 2 fixes with costs, why not turn it back on? (J6) — 12-16 — awaiting grade
- How do you stop concurrent updates overwriting each other (@Version vs SELECT FOR UPDATE, where to retry)? (J7) — 12-16
- Composite index (a,b): does column order matter; equality before range? (J7) — 12-17
- Retried payment POST charges twice: how to prevent? (Idempotency-Key + unique constraint, same transaction) (J7) — 12-17
- Connection timeouts under load but DB CPU is low; why (pool exhaustion, remote call inside @Transactional)? (J7) — 12-21
- List API gets slower on deep pages; why, and offset vs keyset trade-offs? (J7) — 12-21
- try-with-resources vs try/finally; what if body and close() both throw (suppressed)? (J1) — 12-22
- Checked vs unchecked exceptions: which do you prefer, why, and what does Spring roll back on? (J1) — 12-22
- Drill: finally { w.close() } throws and masks the body's exception; what does caller see, 2 fixes with costs, finally with return? (J1) — 12-22 — awaiting grade

## React
- What causes a re-render, and why doesn't mutating state work? (R2) — 11-18
- Why not use array index as key (inputs show wrong values after delete)? (R2) — 11-23
- Drill: todo mutated in place + setTodos(same array), stale UI; why, 2 fixes with costs? (R2) — 11-23 — awaiting grade
- Why does setCount(count + 1) twice add only 1, and why do timers see old values? (R3) — 11-24
- Drill: overlapping uploads with setFiles([...files, saved]) lose a file; why, fix, keeping pick order? (R3) — 11-25 — awaiting grade
- Why does useEffect run twice or every render, and when does cleanup run? (R3) — 11-26
- Why does a page show stale fetch results, and abort vs ignore flag? (R3) — 11-27
- useRef vs useState vs a normal variable; why does a let timer id break? (R3) — 11-30
- Drill: chat effect with [roomId, theme] reconnects on theme toggle; why, what if theme is removed, fix + cost? (R3) — 11-27 — awaiting grade
- Why does a React.memo child still re-render, and when do useCallback/useMemo help? (R3) — 12-01
- When would you pick useReducer over useState? (R3) — 12-07
- Drill: memoised rows with useCallback([]) lose selections and inline style re-renders all; why, fix, trade-offs? (R3) — 12-01 — awaiting grade
- How do you decide what goes in a useEffect dependency array, and can you leave something out? (R3) — 12-02
- Drill: effect depends on an object built during render and fetches forever; why, what does switching to [] break, proper fix + cost? (R3) — 12-03 — awaiting grade
- App got slow after putting state in Context; why do consumers re-render and how do you fix it? (R3) — 12-04
- Drill: setInterval(() => setCount(count + 1)) in a [] effect sticks at 1; why, 2 fixes with costs? (R3) — 12-07 — awaiting grade
- Drill: Header and ProductPage both call useCart() (useState inside), badge stays 0; why, fix, cost when cart changes often? (R3) — 12-11 — awaiting grade
- Why not just use Context instead of Redux/Zustand (selectors, re-renders)? (R4) — 12-11
- Drill: EditForm does useState(user.name), switching user keeps the old name; why, 2 fixes with costs? (R3) — 12-14 — awaiting grade
- Drill: search box shows results for "rea" after typing "react"; why with correct deps, abort vs ignore fix with costs, does debounce alone fix it? (R3) — 12-17 — awaiting grade
- Initial bundle is 2 MB and first load is slow; what do you do (React.lazy, Suspense, route splitting, chunk failure)? (R4) — 12-18
- Why use TanStack Query instead of fetching in useEffect and storing in Redux (query keys, staleTime, invalidation)? (R4) — 12-16
- Table of 10,000 rows is janky; why isn't memo enough, how does virtualisation work and what does it cost? (R4) — 12-23
- 50-field form lags on typing; controlled vs uncontrolled inputs and trade-offs? (R4) — 12-21
- Why can't hooks be called conditionally? Custom hooks share logic, not state (R3) — 12-09
- Drill: status filter changes but queryKey is just ['orders'], list stays old; root cause, fix, switching back, cost? (R4) — 12-21 — awaiting grade

- Drill: root ErrorBoundary but fetch rejection and onClick throw never show fallback; why, how to surface each, boundary placement costs? (R4) — 12-23 — awaiting grade

## AI
- What's a token and why does it matter? (A1) — 11-04
- What does temperature do; settings for extraction vs creative? (A1) — 11-05
- Drill: "context length exceeded" after ~30 messages; why, fixes with trade-offs? (A1) — 11-05 — 3/5
- Few-shot vs a better instruction? (A1) — 11-06
- How would you improve an LLM that gets multi-step problems wrong (chain-of-thought)? (A1) — 11-06
- System vs user prompt; can you rely on the system prompt for security? (A1) — 11-09
- How do you protect an agent from direct and indirect prompt injection? / Drill: refund agent obeys instructions in a customer email; cause, fixes with costs? (A8) — 11-09 — drill awaiting grade
- How do you reduce hallucinations in production? / Drill: support bot invented a 90-day refund policy; why, fixes with costs? (A1) — 11-11 — drill 3/5
- How do you get reliable JSON from an LLM? (A2) — 11-12
- How does tool calling work, and what can go wrong in the loop? (A2) — 11-12
- What is an embedding and how does semantic search work? (A3) — 11-16
- How does a vector DB search fast, and what's the trade-off (ANN/HNSW, hybrid)? (A3) — 11-16
- RAG retrieves wrong chunks; how do you debug and improve it (chunking, reranking, rewriting, filters)? (A4) — 11-17
- Drill: HR RAG answers paternity question from maternity/partial chunk; root cause, fixes with costs? (A4) — 11-17 — 3/5
- How do you evaluate a RAG system? (A4) — 11-18
- How would you stream an LLM answer to a React UI? (A9) — 12-17
- Agent vs workflow: when would you pick each? (A5) — 11-23
- How would you give an agent memory or handle a very long task? (A5) — 11-24
- When would you use multiple agents, and what does it cost? (A5) — 11-25
- What is MCP, how does it differ from tool calling, what are the risks? (A6) — 11-26
- What is an agent harness; how do you guarantee an agent never does something (hooks vs prompts)? (A6) — 11-27
- How do you know a prompt or model change didn't make things worse (golden set, graders)? (A7) — 11-30
- Your AI feature got slow, expensive and sometimes wrong; how do you debug it (tracing, cost, latency)? (A7) — 12-01
- Design a customer support bot for 100k users: pipeline around the LLM, trade-offs? (A9) — 12-02
- Design a document Q&A bot: how do you stop it leaking restricted content (ACL filtering, stale permissions)? (A9) — 12-03
- Design a coding assistant: how does it find code in a big repo and edit safely (search tools, test loop, sandbox)? (A9) — 12-07
- How would you cut LLM cost and latency (prompt caching, why did the cache miss)? (A8) — 12-10
- Would you fine-tune or use RAG for a bot over internal docs, and what does each cost? (A8) — 12-11
- Your LLM bill is too high; how do you cut it without hurting quality (model routing, cascade)? (A8) — 12-14
- Chatbot fails or truncates on long conversations; why, and how do you budget the context window? (A1) — 12-16
- Does the model learn from users' chats? Parameters vs tokens vs context window (A1) — 12-21

## Data (parked)
- Why did my LEFT JOIN drop rows / how do you find customers with no orders? (B1) — 11-05
- WHERE vs HAVING, including filtering customers by order count and spend (B1) — 11-05
- CTE vs subquery; what's a correlated subquery? (B1) — 11-06
- Latest order or top N per group, including ties (B1) — 11-06
- Drill: orders above the customer's own average; why window over GROUP BY? (B1) — 11-06 — awaiting grade
- RANK vs DENSE_RANK vs ROW_NUMBER; second highest salary per department (B1) — 11-09
- Running totals with duplicate dates: RANGE vs ROWS (B1) — 11-09
- LAG/LEAD: gaps between orders, first-row value, month-over-month growth (B1) — 11-09
- How do you investigate a slow query (indexes, EXPLAIN)? (B1) — 11-11
- Drill: LOWER(email) filter slow on indexed 50M rows; why, 2 fixes with costs? (B1) — 11-12 — awaiting grade
- Dedupe keeping the latest row per key (tied timestamps); why not DISTINCT? (B1) — 11-12
- Longest login streak (gaps and islands) (B1) — 11-16
- Monthly cohort retention (B1) — 11-16
- Star schema: fact vs dimension, grain (B2) — 11-16
- Drill: SUM(order_total) doubles after joining items; why, 2 fixes with costs? (B2) — 11-16 — awaiting grade
- SCD Type 1 vs 2 (B2) — 11-17
- Normalised vs denormalised: when each? (B2) — 11-17
- ETL vs ELT; how do you make a pipeline safe to retry? (B3) — 11-18

- Drill: raw List adds Integer to List<String>; size prints 1, get(0) throws CCE; why allowed (erasure), why arrays differ, costs? (J1) — 12-24 — awaiting grade
- ai: why does an async endpoint stall under load / call an LLM 10x in parallel? (asyncio gather, blocking call) - taught 12-23
- java: why can't List<Integer> be passed as List<Number>; extends vs super (PECS) - taught 12-24
- ai: how do you stream an LLM response from a Python API without buffering (generators, StreamingResponse) - taught 12-24
- LLM returns malformed JSON, how do you handle it? (ai, A10 pydantic) — 2026-12-25 — taught

- 12-25 java: "Java has GC, how can it still leak memory?" (static cache, GC roots)
- Drill: REQUIRES_NEW audit() called via this. inside @Transactional pay(); no audit row after failure; why, 2 fixes with costs, private method? (J6) — 12-25 — awaiting grade
- 12-25 react: "A page feels slow, how do you find out why?" (Profiler, why did this render, prod build)
