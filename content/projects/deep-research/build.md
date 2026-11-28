## Build order

1. The fetcher and the store
2. One searcher, returning findings tied to passages
3. The writer, limited to passage numbers
4. The supervisor and the parallel fan-out
5. The checker and the repair loop
6. The API and the report page
7. The evaluation commands
8. History, stop, export, Docker and an offline demo
9. Chosen sources, source labels, evidence against, the estimate and the spend cap

## How it is tested

The suite has 109 tests. They use a real PostgreSQL, a local web of test sites and scripted models, so no test calls a real model. Each stage ended on a test: five searchers run at once, and false sentences I plant are caught and removed. All 109 passed on 2026-11-28.

## Measured

One question, about the US federal minimum wage, run four times on 2026-11-27 and twice on 2026-11-28 over six pages the run was told to read. Claude Opus 5.5 was supervisor and writer, and Claude Haiku 5.5 was checker. The searchers ran on Opus 5.5 in run 1 and on Haiku 5.5 after.

| Run | Spend cap | Spent | Where it stopped                                                                                                       |
| --- | --------- | ----- | ---------------------------------------------------------------------------------------------------------------------- |
| 1   | $2.40     | $2.01 | While still searching. The findings were kept, unchecked                                                               |
| 2   | $0.45     | $0.11 | Before writing. The writer call's worst case, $0.95, would have passed the cap                                         |
| 3   | $1.10     | $0.83 | Before repair. The first check round passed 75 of 91 facts                                                             |
| 4   | $1.10     | $0.94 | Before repair. The first check round passed 114 of 137 facts                                                           |
| 5   | $1.60     | $0.08 | Crashed after 41 s, before writing. One searcher returned its findings in the wrong shape. Nothing was checked         |
| 6   | $1.60     | $1.25 | Before repair round 2. The first check round passed 81 of 101 facts, and one repair round recovered 11 of the other 20 |

Runs 1 to 4 stopped at their cap before any repair, and run 5 crashed. Run 6 ran one repair round, which recovered 11 of the 20 facts the first check had found only partly supported, then stopped at its cap and released 92 supported facts, with the other 9 under Not confirmed. Its estimate was about $0.44, up to $0.85; it spent $1.25, of which the writer's two calls took $1.04. It took 5.3 min on a shared machine, so the time is only indicative. Run 5's crash, and a second fault that left the failed run marked as still searching, were both fixed with tests the same day. The pass figures are the checker model's own judgement, not audited by a person. Run 3 lost its checked draft to a bug, fixed the same day. Run 4 released the 114 checked facts and listed the other 23 under Not confirmed. All 59 of its citations pointed to the six listed pages, which shows the limit held, not that the citations are right. Its estimate was about $0.43, up to $1.00, and it had spent $0.94 when it stopped.

## Not measured yet

- Support rate, coverage and answer correctness over a question set. 20 questions are drawn from the 824 in FRAMES, and 20 of my own are not written
- The checker's error rate against labelled pairs, and its agreement with a person
- What repair adds beyond one round on one question
- Cost and time per finished report, and cost by role

## Not built

- A clarifying question to the person before the plan
- A follow-up question that reuses what was already read
- A folder of files as a source
- Resuming a run after a restart
