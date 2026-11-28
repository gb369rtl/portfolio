## A run, step by step

1. **Scope.** The supervisor restates the question and puts it in a tier: simple, comparative or complex. The tier sets how many searchers run and how much each may read. It also judges whether the question is contested.
2. **Plan.** It proposes up to three, five or seven sub-questions, by tier. The run pauses. The person edits the plan and chooses the sources, whether to look for evidence against, and a spend cap.
3. **Fan out.** One searcher starts per sub-question, plus one for the evidence against on a contested question, all at once. In LangGraph this is a dynamic fan-out with `Send`.
4. **Search and read.** A searcher runs a query, picks results and opens pages, within its tier's budget: 3 searches and 4 pages, 4 and 6, or 5 and 8. It can open only an address a search returned.
5. **Store.** Each page is saved with its address, its text, a hash of the text, the time it was fetched and its source type. The text is split into passages of about 200 words.
6. **Findings.** A searcher does not return prose. It returns findings: a short claim, and the ids of the one to three passages that state it. A claim that cites a passage the searcher was never shown is rejected.
7. **Gap check.** The supervisor reads the findings once and may send one more wave of up to three searchers.
8. **Write.** One writer call gets the question, the plan, and the findings with their passages, and returns the whole report. Every fact cites one to three passages by number. Code drops any citation to a passage the writer was not given.
9. **Check and repair.** The checker sees only one claim and its cited passages. It answers supported, partial or unsupported, with a reason and the words that support the claim. Code looks for that quote in the passages and records where it is. Anything short of supported goes back to the writer model to be rewritten or dropped, twice at most.
10. **Release.** The report keeps its citations. A closing Not confirmed section lists what was searched for and not found, and what was found but not supported.

## The state that moves through the graph

| Field         | What it holds                                                        |
| ------------- | -------------------------------------------------------------------- |
| plan, options | The sub-questions and the person's choices                           |
| reports       | One per searcher: findings, gaps, pages opened                       |
| draft         | Sentences with claim and passage ids, then verdict, quote and reason |
| usage         | Tokens and cost of the model calls, by role                          |

The state is plain data, checkpointed in memory. A run cut off by a restart is marked stopped and cannot resume.

## What it keeps

| Table    | Fields                                                           |
| -------- | ---------------------------------------------------------------- |
| runs     | question, plan, options, status, report, cost, started, finished |
| pages    | address, text hash, text, fetched at, dates, source type         |
| passages | page, order, character offsets, text                             |
| findings | run, sub-question, claim, passage ids                            |
| claims   | run, round, sentence, claim, passage ids, verdict, quote, reason |
| events   | run, kind, data, time                                            |

## Decisions, and what I turned down

- **Write from stored passages, never from memory.** The writer cites by passage number, and the numbers come from the store. It cannot cite something that was never fetched.
- **Searchers return findings, not summaries.** A summary invites the next step to trust it. A finding is tied to passages from the start.
- **A separate checker that must quote.** The writer should not grade its own work. The checker sees one claim and its passages, so the rest of the report cannot talk it round, and the quote shows the reader what it relied on.
- **Search through a search provider, not a model's own search.** That returns content that cannot be stored and checked.
- **Source types set by rules, not a model.** The labels are heuristics.
- **A model per role.** The checker defaults to a small one, since its job is narrow.
- **I turned down one long-running agent.** A single agent that searches, reads and writes in one context loses track of which fact came from where.

## When things go wrong

| What happens                                    | What the run does                                                     |
| ----------------------------------------------- | --------------------------------------------------------------------- |
| A page cannot be fetched                        | Records it as unavailable and moves on                                |
| A page needs a login or payment                 | Skips it and lists it as not read                                     |
| Two sources disagree                            | The report says so and cites both                                     |
| A page contains instructions aimed at the agent | Page text reaches a model only as escaped, quoted data                |
| A sentence still fails after two repairs        | It is removed and listed under Not confirmed                          |
| The run is stopped before the first check ends  | There is no report. The findings are shown, marked unchecked          |
| The run is stopped after it                     | The report is released with what passed, the rest listed not repaired |

A run is stopped by the person, or by its spend cap.

## Cost

Every model call goes through a meter that prices it as it is made. With a cap set, the meter first reserves the most the call could cost, and refuses the call if that could take the run past the cap. Cost per finished report and cost by role are not measured yet.

## Around the run

A FastAPI app starts runs, streams progress as server-sent events and serves the report. An offline demo runs the whole flow on an invented corpus with scripted models, and `docker compose up` starts it with PostgreSQL.
