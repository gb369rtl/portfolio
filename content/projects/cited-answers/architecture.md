## What each part does

- **Split and embed.** Parses Markdown, text and PDFs, splits each document at headings and by size, and embeds each passage with its section path.
- **Passage store.** One passage per row, with its vector and its searchable text. In memory by default, or PostgreSQL with pgvector.
- **Hybrid search.** Two searches, merged by rank, then re-ranked. Passages the asker may not read are left out, and current versions rank above archived ones.
- **Answerer.** Writes sentences that each carry a quote and a passage label, or says the documents do not cover the question.
- **Quote check.** Code that finds each quote in its passage and removes a sentence whose quote is not there.
- **Support check.** A judge model that says whether each quote backs its sentence.
- **Question set and scorer.** The 84 fixed questions, and the scores computed from them.
- **Quality gate.** Compares the scores with main's on every pull request, and nightly.

## What crosses each arrow

- **Store to search.** The 30 nearest passages by meaning and the 30 best by words.
- **Search to answerer.** The top six passages after re-ranking.
- **Support check to scorer.** The checked answer, its quotes, and the passages it was given.
- **Scorer to gate.** The scores, and whether each is within its limit.
