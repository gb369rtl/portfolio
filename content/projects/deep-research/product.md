## The problem

An analyst asks a model for a summary of a technical question and gets two confident pages. Three of the links are dead ends, and one sentence says the opposite of its source. Finding that out took longer than doing the research.

## Who it is for

Analysts and engineers who need a first draft they can verify quickly.

## How someone uses it

They type a question. A plan appears with an estimate of its cost. They adjust it, choose what may be read, and can set a spend cap. They watch the searchers work and the list of sources grow, and can stop the run. In the report, clicking a citation opens the stored passage, with the checked words highlighted, its source type and the date it was fetched. At the end there is a list of what was searched for and not found, and what was found but not supported. The report exports as Markdown.

## In scope

- Public web pages: the whole web, chosen sites, or only pages the person lists
- A report with inline citations
- A list of what was not confirmed
- A hard spend cap

## Left out on purpose

- Paywalled sources and anything that needs a login
- Giving an opinion. The report states what the sources say.
- Judging whether a source is right. The check tests a sentence against its passage.

## How success is judged

- Support rate and coverage over a question set, scored by a model from another family than the checker
- Answer correctness on questions with known answers

None of these is measured yet. What exists is six runs of one question: four on 2026-11-27 that each stopped at its spend cap before repair, one on 2026-11-28 that crashed on a bug, since fixed, and one the same day whose single repair round recovered 11 of 20 failed facts.

## Risks

| Risk                                   | What stands in the way                                                  |
| -------------------------------------- | ----------------------------------------------------------------------- |
| A sentence the source does not support | The checker and the repair loop. The checker's error rate is unmeasured |
| A source that is itself wrong          | Each source is labelled by type, by rules, beside its citation          |
| An old page presented as current       | Every passage carries its fetch date, and a published date when found   |
| Instructions hidden in a page          | Page text reaches a model only as quoted data                           |
| A one-sided answer                     | On a contested question, one searcher looks for the evidence against    |

## What already exists

The large assistants each have a research mode, and LangChain publishes an open one. What this build adds is that checking is a first-class step, that the checker must quote the words it relied on, and that everything read is kept, so any claim can be audited later.
