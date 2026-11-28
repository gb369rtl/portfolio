## The problem

A company puts its policies behind a chat box. An employee asks how much notice they must give, and gets a confident answer taken from the wrong policy, or from an archived one. Nobody finds out, because nothing shows where the answer came from, and nothing was measuring the system after the day it launched.

## Who it is for

Teams with a manual, a set of policies or a knowledge base that people ask questions about, and the engineers who have to keep the answers good.

## How someone uses it

A person asks a question in the browser and gets a short answer. Under each sentence is the exact quote it rests on, with the document and the section, and a link that opens the document with the quoted words marked. If the documents do not cover the question, they are told that plainly. With uploads switched on, they can add their own documents. An engineer who changes the system opens a pull request and reads the scores, this change against main, in the job summary.

## In scope

- Markdown, plain text and the text layer of PDFs
- Answers with quotes, checked in code and by a judge model
- Documents restricted to groups, read from a single-sign-on proxy's header
- Archived, draft and replaced documents, ranked below current ones and labelled
- The 84-question set and the gate

## Left out on purpose

- Tables, images, scans and Office files
- Remembering earlier turns of a conversation
- A login of its own

## How success is judged

- Correct answers, read beside the share refused wrongly
- Correct refusals on questions the documents do not cover
- Citation support, the share of sentences their quote backs
- Recall of the right passage among the six sent

## Risks

| Risk                                                    | What stands in the way                                                                                    |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| A question set that is too easy                         | Near misses, exact codes, archived versions and injected instructions, each counted separately            |
| An answer that sounds right and is not in the documents | The quote check and the support check                                                                     |
| Scores that drift without anyone noticing               | The gate on every pull request, and a nightly run                                                         |
| Out-of-date documents                                   | Re-indexing by content hash, and a declared status                                                        |
| An answer from a document the asker may not see         | Restricted passages are left out of both searches                                                         |
| Instructions hidden in a document                       | Passages are treated as data, and five questions test it. A poisoned passage still passes the quote check |

## What already exists

Every platform offers question answering over documents. What this build adds is the discipline around it: quotes that are verified in code, and scores that every change is gated on.
