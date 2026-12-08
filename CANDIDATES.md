# Candidates — One Sentence That Fixes Coding Agents (gate: 1–200 chars)

Judge brief (from the kit): a single system-prompt line aimed at a
real coding agent failure mode; pairs are judged and ranked.

1. **"Never claim it's fixed until you've run it: reproduce the bug first, patch the smallest thing that causes it, re-run the same repro, and report the output — not your confidence."** (177) — PICKED. Targets the most damaging real failure mode (declaring victory without executing anything) and prescribes the full corrective loop in one sentence: repro → minimal patch → same repro → evidence over confidence.
2. "Before editing any file, read it and the failing test first; if you cannot name the exact line causing the bug, you are guessing, and guessing is not a fix." (158) — targets edit-before-reading; strong, but covers only the front half of the loop.
3. "If a function, flag or API is not in the code you have actually read, it does not exist: search for it, and if the search comes back empty, say so instead of inventing it." (173) — targets hallucinated APIs; narrower than the pick.
4. "Change one thing, run the tests, read the output, then change the next thing — a diff you cannot explain line by line is a bug you have not met yet." (149) — good discipline line; less pointed at a single named failure.
