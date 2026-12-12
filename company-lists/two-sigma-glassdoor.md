# Two Sigma: Glassdoor SWE interview notes

Source: top 50 of 187 Glassdoor "Software Engineer" interviews for Two Sigma (sorted by relevance; spans 2012–2026, so older formats are mixed in), pulled 2026-12-12. These are paraphrased digests, not quotes.

## Process (recent)
- **OA:** HackerRank or CodeSignal, 2 problems in 75–90 min (older ones: 2–3 hrs). Difficulty varies from easy to hard. Often unusual company-specific problems, e.g. decoding a custom string encoding.
- **Phone screen:** 1 hr. CS trivia (process vs thread, hashmap internals, sorting tradeoffs) plus a coding problem.
- **Onsite / superday:** about 3 one-hour technicals (LC medium/hard; they emphasize testing and code quality but you still need to *finish*), then about 3 behaviorals if you pass, then hiring and management committees. The process is known to be slow.
- 2026 reports: one hour of Python implementing a mock DB class, then Python optimization; others had back-to-back LC hards on data structures.

## Questions reported
- Implement a DB class (Python); design a class for managing time-stamped financial data
- LRU cache, LFU follow-up; median of a data stream; RPN / postfix calculator (then generalize to n-ary operators)
- Friend circles / number of provinces (union-find); longest string chain; regex matching (+ auto-generate tests); wildcard-style matching
- Join two out-of-order timestamped streams within a time window, with threads (classic)
- Remove a node and its subtree from an array-encoded tree in O(n)
- Stock buy/sell with 2 transactions; optimal game picking from either end of an array; Huffman coding; build-order optimizer (topo sort + times); closest city on a grid
- Design an ATM; Connect-7 game (OOP design); memory allocator design; how to send data to another process
- Detect a cycle in a linked list in O(1) space; random sampling without replacement; k-selection
- CS fundamentals: process vs thread, heap and hash-table internals, quicksort vs mergesort, singleton, parallelism

## Takeaways
1. Expect OOP and data-structure design (LRU/LFU, DB class) alongside graph/DP. Write tests as you go.
2. Graphs are the most common topic ("they love those").
