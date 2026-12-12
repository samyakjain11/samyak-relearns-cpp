# Citadel (hedge fund): Glassdoor SWE interview notes

Source: top 50 of 198 Glassdoor "Software Engineer" interviews for Citadel (sorted by relevance, mostly 2024–2026), pulled 2026-12-12. These are paraphrased digests, not quotes.

## Process
- **OA:** HackerRank with 2–3 LC medium/hard problems, sometimes plus 10–15 MCQs on systems (concurrency, locks, caching). Reviewers say the questions resemble the Citadel LeetCode tag with tweaks, plus some number theory/mod.
- **Tech screens:** 45–60 min. Resume first, then live coding, often in Python for desk-aligned roles and C++ for low-latency ones.
- **Onsite / virtual onsite:** 3–4 rounds, then team matching. One format is one big problem over 3 rounds: design it, implement it, then discuss it. Another chains questions so one solution feeds the next.
- Underspecified "scenario" problems are common. Clarify the requirements before you code.

## Questions reported
- Low-latency system design + **custom hashmap with a heavy performance focus** (Apr 2026)
- C++ round: MPSC lock-free queue discussion, review a SPSC ring buffer, a debugging question (Aug 2026)
- Production-quality OOP in Python with unit tests: board game sim, Battleship, Connect-style games
- Order matching: stock broker class that matches buy/sell with a heap; trading book with add/remove, scaled to multiple nodes; match a stream of order-id strings
- Track differences between two data sources; compare nested dicts; dedupe a dictionary
- Design Spotify with a per-user cost function
- Trie for words; word search with a trie; BFS maze with obstacles; coin change; kth largest; balanced BST from scratch (with duplicates); robot path cycle detection; substring occurrences / palindrome problems; string→int without the library
- pandas/numpy questions for data-heavy desks

## Takeaways
1. Order-book and matching-engine design comes up across both Citadel and CitSec. Know heaps and maps by price level cold.
2. Practice writing clean, tested, class-based code under time pressure, not just LC functions.
