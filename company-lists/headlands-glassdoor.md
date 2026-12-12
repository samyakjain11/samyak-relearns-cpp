# Headlands Technologies: Glassdoor SWE interview notes

Source: all 19 Glassdoor "Software Engineer" interviews for Headlands (2017–2026), pulled 2026-12-12. These are paraphrased digests, not quotes.

## Process
- **OA:** one C++ HackerRank problem, 100–120 min, C++14/STL expected. Several people say the algorithm is LC-medium, but **you read stdin and print formatted stdout yourself**, so input parsing/validation eats the clock. One person mentioned a 10-day window to take it.
- **Tech screen:** 1 hour, 1-on-1 with a developer or researcher. Covers STL, algorithms, and open-ended questions.
- **Final:** about 6 one-hour Zoom interviews in a single day. Topics: algorithms, OS, networking, concurrency, debugging existing code, implementing something.
- Some rounds are deliberately underspecified ("implement something in C++" with very little spec). Ask clarifying questions and state your assumptions.

## Questions reported
- OA: decompose a graph into components (the algorithm took ~5 min; parsing took the rest)
- OA: a graph problem; another reported a design-style problem built from scratch that took a long time to implement
- OA/onsite: DP on trees; build a market order book in C++
- Given a pattern, decide whether text matches it (regex/wildcard style)
- Explain false sharing
- How would you find and remove dead code in a large codebase?
- Why is some people's code slow? How do you hunt bugs, and how does your approach change with different tools available?
- Networking and protocol questions (one screen was mostly networking)
- A difficult bug you tracked down; past projects
- 2nd round (non-coding): BQ, why trading, brainteaser

## Takeaways
1. Practice LC mediums **with full stdin/stdout parsing in C++**, timed at 100 min. This matches what Cole described.
2. Use union-find and graph connectivity on parsed input.
3. Brush up on concurrency (false sharing, cache lines), OS and networking for later rounds.
