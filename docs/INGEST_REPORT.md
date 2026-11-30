# Ingestion report

<!-- generated:start -->
_Generated 29 Nov 2026 20:58 from the database._

| What | Count |
|---|---|
| Documents in the database | 30 |
| Pages | 488 |
| Tokens of text (characters ÷ 4) | 248,313 |
| Files the parser gave up on | 2 |
| Documents with an extracted record | 30 |
| Documents whose extraction failed | 0 |

| Queue | Count |
|---|---|
| Ingest jobs started | 4 |
| Items finished (done or skipped) | 30 |
| Items that needed more than one try | 4 |
| Items in the dead-letter list | 4 |

Model calls for extraction: 74 · tokens in 79,363 · tokens out 24,275 · cost at list price Rs 1.10

Last job `94281856b284456a9409eea8fad01819`: 2 requested, 0 ok, 2 failed, 0.1 minutes.

Dead-letter list by stage: parse 4
<!-- generated:end -->

## What I learnt

1. I learnt how to build a document ingestion pipeline that processes multiple files and tracks their status.
2. I understood how retries and dead-letter queues help identify and handle documents that fail during parsing.
3. I learnt that monitoring pages, token usage, processing failures and model costs is important for building a reliable RAG application.
