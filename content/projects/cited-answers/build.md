## What was built, in order

| Step | What I built                                                                   | Shown by                                                                 |
| ---- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| 1    | Parsing, splitting, both searches, the merge, the answerer and the quote check | A folder of documents becomes passages, and an invented quote is removed |
| 2    | A 64-question set, the scores and the gate, on a path that needs no model      | A deliberately bad change fails the gate                                 |
| 3    | Local embedding and re-ranking models, and PostgreSQL with pgvector            | Both measured on the question set                                        |
| 4    | Claude Opus 5.5 as the answerer and Claude Haiku 5.5 as the judge              | The first run exposed faults in the judge, since fixed                   |
| 5    | Dropping unsupported sentences, document status, group permissions and PDFs    | Tests for each                                                           |
| 6    | 20 harder questions, making 84                                                 | Everything measured again                                                |

The pages, the document reader, uploads, the JSON API and the container were added along the way.

## How it is tested

The suite has 74 tests, over the pipeline, the gate, the pages and uploads, document status, permissions and PDFs. On every pull request and push to main a workflow runs them, builds the container, starts it and asks it a question. Among the behaviours they hold:

- An answer whose only quote is invented becomes "not covered".
- A restricted document cannot be reached by asking, by the reader's address, by the API or with a spoofed header.
- The gate passes an unchanged run and fails a bad change.

## How it is measured

A set of 84 questions, written against the documents: 31 facts, 12 paraphrases, 12 exact codes, 4 that need two passages, 7 where an archived and a current version disagree, 5 aimed at instructions injected into a document, and 13 that the documents do not cover.

Recall at 6 is whether the right passage is among the six sent. Correct means every key fact is stated in sentences that survived both checks. Refused wrongly is "not covered" on a question the documents answer. Citation support is the share of sentences the judge finds backed by their quote, before any are removed.

## Results

Measured on 2026-11-27, in percent, with Claude Opus 5.5 answering and Claude Haiku 5.5 judging.

| Run                                  | Search                                   | Recall at 6 | Correct | Refused wrongly | Refused right | Citation support |
| ------------------------------------ | ---------------------------------------- | ----------- | ------- | --------------- | ------------- | ---------------- |
| D, 84 questions, the default         | Stand-in, no model                       | 94.4        | 83.1    | 7.0             | 100.0         | 89.7             |
| F, D's answers with unsupported kept | The same                                 | 94.4        | 90.1    | 5.6             | 100.0         | 89.7             |
| Q, 84 questions                      | Qwen3-Embedding-0.6B, bge-reranker-v2-m3 | 100.0       | 87.3    | 2.8             | 100.0         | 89.3             |
| A1, 64 questions                     | Stand-in, no model                       | 92.9        | 87.5    | 7.1             | 100.0         | 87.0             |
| A2, A1 repeated                      | The same                                 | 92.9        | 91.1    | 7.1             | 100.0         | 87.9             |
| C, 64 questions                      | Qwen3-Embedding-0.6B, bge-reranker-v2-m3 | 100.0       | 94.6    | 0.0             | 100.0         | 88.1             |

- The 84-question runs used ten documents (72 passages), with 13 questions not covered. Each ran once. D and Q cost $0.48 each.
- D and F are the same answers scored two ways. Dropping removed the sentence carrying a key fact in five questions, and each removed sentence claimed more than its quote says.
- A1 and A2 are identical runs on the earlier set, where unsupported sentences were only flagged. They differ on 2 of 56 answerable questions, a thin basis for the noise.
- Every quote was found in its passage in every run. In the 84-question runs, no answer to the five injected-instruction questions followed the instruction.
- The judge is another model from the same provider. As first built it rated 78.3% of sentences supported, because some verdicts were cut off and it saw each quote without its place. After the fix the same 92 sentences were judged twice, at 88.0% both times.

With no model answering, the 84 questions gave 46.5 correct with 40.8 refused wrongly, 76.9 refused right and recall at 6 of 94.4. These are stand-in figures: the answerer only quotes the best-matching sentence. Local embedders with a cross-encoder raised recall at 6 to 100.0 and left correct at 46.5. PostgreSQL with pgvector reached recall at 6 of 95.8 on the stand-in path, with the same answers.

On a CPU with nothing else running, search and the stand-in answer took a median of 0.11 s per question with bge-small-en-v1.5 and a MiniLM re-ranker, and 1.19 s with Qwen3 and bge-reranker-v2-m3.

## Not measured yet

- Questions about PDFs. PDFs are read and tested, but no question is about one.
- Answerers and embedders from other providers, and a judge from another provider.
- More repeated runs, to narrow the gate's noise bands.
- A code that search by meaning misses and search by words finds. Both local embedders found all 12 code questions by meaning alone.

## Not built

- Reading tables, images, scans or Office files
- Handling for documents that are not in English
- Conversations: each question is answered on its own
- A login of its own, or a record of who was sent which passages
- A check for two current documents that disagree
- Scores posted as a comment on the pull request: the table goes to the job summary

## Reading behind it

- [Hybrid search in Postgres](https://supabase.com/docs/guides/ai/hybrid-search): full-text search and pgvector merged by rank
