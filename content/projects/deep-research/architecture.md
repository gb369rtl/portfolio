## What each part does

- **Scope and plan.** The supervisor restates the question, sets its tier, and writes the sub-questions.
- **Review.** The graph pauses. The person edits the plan and chooses the sources and a spend cap.
- **Sources.** In a run limited to listed pages, fetches each one once and stores it.
- **Searchers.** One per sub-question, plus one for the evidence against on a contested question, at the same time. Each searches and opens pages within a budget, then returns findings.
- **Gap check.** The supervisor reads the findings once and may send one more wave of searchers.
- **Store.** PostgreSQL. It holds runs, pages, passages, findings, and claims with their verdicts.
- **Write.** One model call builds the report from the findings and their passages, citing by number.
- **Check.** Reads each claim against its one to three passages. Repair happens here: failed sentences are rewritten or dropped, twice at most.
- **Release.** Saves the report, with what failed under Not confirmed.

## What crosses each arrow

- **Review to searchers.** One sub-question each, and a budget.
- **Searchers to store.** Pages and passages.
- **Store to write.** Passages with their numbers. The searchers' own reasoning is not passed on.
- **Write to check.** Each fact as a claim that stands on its own, with the passages it cites.
