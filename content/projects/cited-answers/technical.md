## Indexing, step by step

1. **Parse.** Markdown and plain text are read with their headings kept. A PDF's text is read page by page, and each page becomes a section.
2. **Split.** A document is split first at headings, then by size, into passages of about 350 tokens with a small overlap.
3. **Label.** Each passage keeps the document title, its section path, for example Leave policy > Sick leave, and its place in the document.
4. **Embed.** The section path and the text are embedded together, so a passage knows where it sits. The model's id is stored with the index, and a query embedded by another model is refused.
5. **Store.** The passage goes into the store with its vector and its searchable text: in memory by default, or PostgreSQL with pgvector.

## A question, step by step

1. **Search by meaning.** The question is embedded, and the 30 nearest passages are fetched.
2. **Search by words.** The 30 best matches by BM25 are fetched (full-text search in PostgreSQL), with codes such as `E-41` kept whole. Passages the asker may not read are left out of both searches.
3. **Merge.** The two lists are combined with reciprocal rank fusion: each passage scores one divided by 60 plus its rank, summed over the lists it appears in.
4. **Re-rank.** The top 20 are re-ordered, by word overlap by default or by a local cross-encoder. A passage from an archived, draft or replaced document never ranks above the current passage on the same section.
5. **Answer.** The top six go to the answerer, labelled P1 to P6. It returns sentences, each with a quote and a passage label, or it returns that the passages do not answer the question.
6. **Check the quotes.** Code looks for each quote in the passage it names: exactly, then after normalising quotes, dashes, hyphenation and spaces, then by a fuzzy match of 95% or better. A sentence whose quote is not found is removed.
7. **Check support.** A judge model reads each sentence with its quote and says whether the quote backs everything the sentence states. By default a sentence it rejects is removed and listed under the answer.
8. **Reply.** The answer is shown with its quotes, and each quote links to its document with the quoted words marked.

## The table, when PostgreSQL is the store

```
create table if not exists chunks (
  id           text primary key,
  document     text not null references documents(name) on delete cascade,
  title        text not null,
  section_path text not null,
  body         text not null,
  start_char   integer not null,
  end_char     integer not null,
  lang         regconfig not null default 'english',
  status       text not null default 'current',
  effective    text,
  superseded_by text,
  access       text[],
  embedding    vector(1024) not null,
  tsv          tsvector generated always as (
                 setweight(to_tsvector(lang, title || ' ' || section_path), 'A') || to_tsvector(lang, body)
               ) stored
);
create index if not exists chunks_embedding on chunks using hnsw (embedding vector_cosine_ops);
create index if not exists chunks_tsv on chunks using gin (tsv);
```

The vector's size is the embedder's, and 1,024 is the default.

## What the answerer returns

```
{
  "answerable": true,
  "sentences": [
    { "text": "Full-time employees get 27 days of paid annual leave a year.",
      "quote": "Full-time employees receive 27 days of paid annual leave per leave year",
      "passage": "P3" }
  ]
}
```

## The gate

A workflow scores every pull request and its base branch, and writes the comparison to the job summary. Retrieval scores are held to hard limits, and any question that loses its right passage from the six sent fails the build. Scores that vary between identical runs are held to a noise band, measured by running the same settings twice. Wrong refusals are gated beside correct ones. The workflow also runs nightly against the last scores kept from main, to catch a hosted model that changed under the same name. Without a model configured, it scores the no-model path.

## Decisions, and what I turned down

- **A store that can be swapped.** Memory is the default, because ten documents do not need a database. PostgreSQL keeps vectors and text search in one table.
- **Search both ways.** Meaning finds a paraphrase. Exact words find a part number, an error code or a name.
- **Merge by rank, not by score.** The two searches score on different scales.
- **Quotes, checked in code.** A model can be asked to cite and still invent. Exact comparison fails on curly quotes and broken lines, so the check normalises first.
- **Refusal is a first-class answer.** A model's safety refusal, a cut-off answer and unreadable output are counted apart from it.
- **Labels that survive a new passage size.** Right answers are stored as a document plus exact text, not passage ids.
- **I turned down a separate vector database.** It would be another system to run, for a document set of this size.

## When things go wrong

| What happens                            | What the system does                                                    |
| --------------------------------------- | ----------------------------------------------------------------------- |
| A quote is not in its passage           | Drops that sentence. If none are left, the answer becomes "not covered" |
| A quote does not back its sentence      | With a judge model, drops that sentence and lists it under the answer   |
| A document cannot be read, or is a scan | Lists it as not indexed, with the reason                                |
| A document changes                      | Its passages are replaced, tracked by a hash of the content             |
