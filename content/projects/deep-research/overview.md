## What it is

A research agent that answers a question with a written report. Every sentence that states a fact cites one to three passages that were fetched and stored. A separate checker reads each one against those passages before the report is released.

## The problem

Model-written research reads well and cites badly. A link is missing, or it is there but the page does not say what the sentence claims. The whole report has to be checked again by hand.

## How it works, in short

A supervisor breaks the question into sub-questions, and the person can edit the plan. Searchers work on them in parallel and save what they read. The writer gets their findings and the saved passages, and nothing else. A checker reads each claim next to its passages, and what fails is rewritten or dropped. The report comes out with its sources and a list of what was not confirmed.

## What it covers

- A plan the person can change before the search starts
- The web, chosen sites, or only pages the person lists
- Parallel searchers, each with a budget
- Every page that was read, stored with its text and fetch time
- A separate checker that must quote the words it relied on
- A cost estimate before the search, and a spend cap during it

## At a glance

|           |                                                                       |
| --------- | --------------------------------------------------------------------- |
| Input     | One question                                                          |
| Output    | A cited report, plus what was not confirmed                           |
| Stack     | Python, LangGraph, FastAPI, PostgreSQL                                |
| Judged by | Support rate over a question set, by a second model. Not measured yet |

## Measured

One question, run four times over six listed pages on 2026-11-27, with Claude Opus 5.5 as supervisor and writer and Claude Haiku 5.5 as checker. All four stopped at their spend cap, so no repair round ran. A fifth run on 2026-11-28, with a higher cap so the repair rounds could run, crashed after 41 s and $0.08 when a searcher returned its findings in the wrong shape. That bug is fixed, and no run with real models has finished yet.

- In run 4 the first check round passed 114 of 137 facts. That is the checker model's own judgement, not audited by a person.
- All 59 citations in run 4 pointed to the six listed pages. That shows the limit held. It is not a citation accuracy score.
- The runs spent $2.01, $0.11, $0.83 and $0.94 under caps of $2.40, $0.45, $1.10 and $1.10. None passed its cap, and none ran to the end.

Not measured yet: support rate, coverage and answer correctness over a question set.

## Where it stands

Built, and measured on one question so far. The suite has 109 tests. The code is public on GitHub, and a replay of recorded runs is online.
