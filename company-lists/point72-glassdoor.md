# Point72: Glassdoor SWE interview notes

Source: all 20 Glassdoor "Software Engineer" interviews for Point72 (2018–2026), pulled 2026-12-12. These are paraphrased digests, not quotes.

## Process
- Varies a lot by team (Cubist/QD vs core tech vs data). Typically: recruiter call → OA or tech screen → onsite with 2 technicals plus a hiring-manager behavioral round.
- 2026 onsite format: **AI-assisted coding** round, **ML system design**, and a leadership round.
- Data and enterprise teams lean heavily on SQL, Java and Python. Trading teams lean on C++ and low-latency.

## Questions reported
- Tech screen (2026): hit a paginated JSON API, filter, and answer aggregate questions; scaling a web scraper
- How would you evaluate a RAG system?
- BFS graph problem; general DSA
- Low-latency backtester that models order latency (take-home, HK)
- C++ trading (older): shared-memory IPC on Linux, OpenOnload, lambdas / `std::bind`, reference collapsing, spot bugs in short C++ snippets, trading-system design patterns
- SQL outer joins and optimization; T-SQL; Java HashMap (equals/hashCode); Java core API on HackerRank
- Python/pandas; JavaScript/Express/event loop (web teams)

## Takeaways
1. Ask the recruiter which team it is first; the prep differs completely.
2. For a C++ trading seat, the older C++ questions above are the relevant ones. LeetCode's Point72 tag (mostly SQL) isn't.
