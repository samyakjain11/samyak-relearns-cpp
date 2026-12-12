# Citadel Securities: Glassdoor SWE interview notes

Source: all 49 Glassdoor "Software Engineer" interviews for Citadel Securities (2019–2026), pulled 2026-12-12. These are paraphrased digests, not quotes.

## Process
- **OA:** HackerRank, 2 problems in 60–70 min. Most say LC medium; some say medium/hard or two hards. Graph and DP come up most. Some OAs add multiple choice on systems/algorithms.
- **Phone/Zoom tech screens:** CoderPad, often half resume deep-dive and half coding. **It varies by team**; one 2026 review was specifically for an options team.
- **Onsite:** 3–5 rounds. Topics: LC, system design, C++ depth/debugging, multithreading, networking/OS, culture fit. Problems often build on each other across rounds, with follow-ups like "now make it faster".
- Several say a C++ interviewer expected C++ even when told Python. Expect C++ for trading teams.

## Questions reported (most recent first)
- **Options team (Aug 2026):** reconstruct a stack that a worker has processed
- Order-book string problem (DSA round), then a heavy **C++ debugging** round (Jun 2026)
- Implement a queue backed by a vector (no constraints given)
- Make sure you have data from all exchanges for a timestamp, then print the cross-exchange median (C++)
- Optimize an O(n²) best-time-to-buy/sell-stock solution to O(n)
- Open-ended systems design with tradeoffs
- Ways packets get lost on different network setups; concurrency vs multi-core; multithreading round
- How does `std::unordered_map` work? What's new in C++14/17?
- Behavior of `std::atomic` types
- Implement a templated hash map; implement a thread pool for sending messages
- Implement `shared_ptr`; implement a simple stock exchange
- Design a random generator from a list of probabilities
- Model a market with the right data structures for optimal complexity
- Graph + topological sort (several), BFS, priority-queue problems, longest increasing subsequence, longest fibonacci-like subsequence, largest subarray with sum k, matrix rotation to a target, bit ops, modified binary tree / deadlock (MCQ)
- Design a distributed transaction-processing system

## Takeaways for Dec 15 (options tech, CoderPad)
1. Be fluent in C++ in a plain editor. Expect trading-flavored DSA (order books, matching, stacks/queues) with escalating follow-ups.
2. Have short answers ready on smart-pointer internals, `unordered_map` internals, atomics and memory ordering, and thread pools.
3. Practice reading and debugging someone else's C++ quickly.
