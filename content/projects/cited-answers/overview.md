## What it is

Question answering over a set of documents. Every sentence of an answer quotes the passage it rests on, code checks that the quote is really there, and the quality of the search is measured on every change and never assumed.

## The problem

Teams build a system that answers questions from their documents, try ten questions by hand, and ship it. Then someone changes how the documents are split, or swaps a model, and nobody knows whether answers got better or worse. Meanwhile the system sometimes answers confidently from a passage that does not say that.

## How it works, in short

Documents are split into passages and stored as vectors and as searchable text, in memory by default or in PostgreSQL with pgvector. A question is searched both ways, and the two result lists are merged and re-ranked. The answerer sees only the top six passages, must quote the words it used, and must say when the documents do not cover the question. Code finds each quote in its passage, and a judge model checks that the quote backs its sentence. A fixed set of 84 questions runs through the same path, and a gate fails a change that makes the scores worse.

## What it covers

- Splitting documents by their headings, keeping the title and section on every passage
- Search by meaning and by exact words, merged into one ranking, then re-ranked
- A quote on every sentence, linked into its document
- A quote check in code, and a support check by a judge model
- Group permissions, archived versions, and PDF documents
- An 84-question set, gated on every pull request and nightly

## At a glance

|           |                                                                                |
| --------- | ------------------------------------------------------------------------------ |
| Input     | A question, and a set of documents                                             |
| Output    | An answer with quotes, or a plain statement that the documents do not cover it |
| Stack     | Python, FastAPI, PostgreSQL with pgvector as an option, GitHub Actions         |
| Judged by | Correct answers beside wrong refusals, correct refusals, citation support      |

## Measured

Measured on 2026-11-27 with Claude Opus 5.5 answering and Claude Haiku 5.5 judging, over ten documents (72 passages) and 84 questions, 13 of which the documents do not cover. Each configuration ran once.

- **Default configuration** (stand-in search, unsupported sentences dropped): 83.1% correct, 7.0% refused wrongly.
- **The same answers with unsupported sentences kept:** 90.1% correct, 5.6% refused wrongly.
- **With local search models** (Qwen3-Embedding-0.6B, bge-reranker-v2-m3): 87.3% correct, 2.8% refused wrongly.
- **In all three:** all 13 uncovered questions were refused, and every quote was found in its passage. The judge, another model from the same provider, backed 89.7% of sentences in the default run.
- **With no model at all:** 46.5% correct, 40.8% refused wrongly. These are stand-in figures, not a real answerer's.

Two identical runs on the earlier 64-question set differed on 2 of 56 answerable questions, which is a thin basis for the noise.

Not measured yet: questions about PDFs, other providers' answerers and embedders, a judge from another provider, and more repeated runs.

## Where it stands

Built and measured. The suite has 89 tests. The code is public on GitHub, and a replay of recorded runs is online.
