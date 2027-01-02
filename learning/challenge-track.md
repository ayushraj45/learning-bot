# Coding challenge track

Only coding-challenge runs read and update this file (see CLAUDE.md, "Coding challenge").
Started 2026-11-17. Earlier challenges were SQL (data engineering) and are not part of this track.

## Plan (changed 2026-11-18 for the Java/React interview sprint)
- Weekdays (16:30 run): next NeetCode 150 problem, now in **Java** (earlier ones were Python; the pointer is unchanged).
- Saturday (09:00): a React task (build a component/hook or fix a buggy one).
- Sunday (09:00): a Spring Boot practical (small REST API or debug a buggy snippet).

## NeetCode 150 pattern order (about how many problems each)
1. Arrays and hashing (9)
2. Two pointers (5)
3. Sliding window (6)
4. Stack (7)
5. Binary search (7)
6. Linked list (11)
7. Trees (15)
8. Heap / priority queue (7)
9. Backtracking (9)
10. Tries (3)
11. Graphs (13)
12. Advanced graphs (6)
13. 1-D dynamic programming (12)
14. 2-D dynamic programming (11)
15. Greedy (8)
16. Intervals (6)
17. Math and geometry (8)
18. Bit manipulation (7)

Within a pattern, go in NeetCode's order (easy problems first).

## Pointer
- Next NeetCode problem: Stack #6 (Car Fleet)
- Last practical kind set: debug (set 2026-12-27: ticket-booking service). Next Sunday: a build task
- Last React task kind: build (set 2027-01-02: payment approvals queue). Next Saturday: a fix task

## Set so far (one line each: date, type, problem)
- 2026-11-17 neetcode: 217 Contains Duplicate (Arrays and hashing)
- 2026-11-18 neetcode: 242 Valid Anagram (Arrays and hashing, Java)
- 2026-11-21 react: debounced user search (useDebouncedValue + AbortController race handling)

- 2026-11-23 neetcode: 1 Two Sum (Arrays and hashing, Java)
- 2026-11-24 neetcode: 49 Group Anagrams (Arrays and hashing, Java)
- 2026-11-26 neetcode: 347 Top K Frequent Elements (Arrays and hashing, Java)
- 2026-11-27 neetcode: 271 Encode and Decode Strings (Arrays and hashing, Java)
- 2026-11-28 react: fix buggy ticket dashboard (effect deps/cleanup, stale closures, fetch race, mutation, index keys, derived state)
- 2026-11-29 practical: Spring Boot money transfer API (validation, @RestControllerAdvice, @Transactional rollback, optimistic/pessimistic locking, tests)
- 2026-11-30 neetcode: 238 Product of Array Except Self (Arrays and hashing, Java)
- 2026-12-01 neetcode: 36 Valid Sudoku (Arrays and hashing, Java)
- 2026-12-02 neetcode: 128 Longest Consecutive Sequence (Arrays and hashing, Java)
- 2026-12-04 neetcode: 125 Valid Palindrome (Two pointers, Java)
- 2026-12-05 react: build infinite-scroll transaction feed (useReducer custom hook, IntersectionObserver, abort, retry, category reset)
- 2026-12-06 practical: debug Spring order service (N+1, @Transactional self-invocation with REQUIRES_NEW, validation + @RestControllerAdvice, request-scoped bean proxy)
- 2026-12-07 neetcode: 167 Two Sum II (Two pointers, Java)
- 2026-12-09 neetcode: 15 3Sum (Two pointers, Java)
- 2026-12-11 neetcode: 11 Container With Most Water (Two pointers, Java)
- 2026-12-12 react: fix buggy notifications panel (derived state, interval cleanup, fetch race, state mutation, index keys, missing deps)
- 2026-12-16 neetcode: 42 Trapping Rain Water (Two pointers, Java)
- 2026-12-17 neetcode: 121 Best Time to Buy and Sell Stock (Sliding window, Java)
- 2026-12-18 neetcode: 3 Longest Substring Without Repeating Characters (Sliding window, Java)
- 2026-12-19 react: build accessible Modal (portal, focus trap/return, Escape, scroll lock) + useLocalStorage hook
- 2026-12-20 practical: build Spring Boot library book-loan API (validation, @RestControllerAdvice, @Version locking on last copy, @Transactional borrow/return, N+1 avoidance, 4 tests)
- 2026-12-21 neetcode: 424 Longest Repeating Character Replacement (Sliding window, Java)
- 2026-12-23 neetcode: 567 Permutation in String (Sliding window, Java)
- 2026-12-25 neetcode: 76 Minimum Window Substring (Sliding window, Java)
- 2026-12-26 react: fix buggy product autocomplete + cart badge (fetch race/abort, effect-derived open state, stale closure count, ref-as-state, index/missing keys, listener cleanup, React.memo with unstable props)
- 2026-12-27 practical: debug Spring ticket-booking service (checked-exception rollback, @Transactional on private method, last-seat race/locking, LazyInitializationException with open-in-view off, stateful singleton field, @Async without @EnableAsync/self-invocation)

- 2026-12-28 neetcode: 20 Valid Parentheses (Stack, Java)
- 2026-12-29 neetcode: 155 Min Stack (Stack, Java)
- 2026-12-30 neetcode: 150 Evaluate Reverse Polish Notation (Stack, Java)
- 2026-12-31 neetcode: 22 Generate Parentheses (Stack, Java)
- 2027-01-01 neetcode: 739 Daily Temperatures (Stack, Java)
- 2027-01-02 react: build live payment approvals queue (polling hook, optimistic approve/reject with rollback, stale-response race, derived totals, cleanup)

## Struggled with (set again as a Revisit 3+ days later, then remove)
Add a problem here if the Q&A logs show Ayush struggled with it, or if he adds it himself.
