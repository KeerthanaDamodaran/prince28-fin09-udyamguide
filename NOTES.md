
# Engineering notes: UdyamGuide

## D03 · PostgreSQL

### Migrations (upgrade, downgrade, upgrade)

46650489b28b -> 637336e336ec (head), add gin index on metadata
<base> -> 46650489b28b, create documents and pages

### The loader is idempotent

run 1:
records=20 inserted=0 updated=0 unchanged=20
records=20 inserted=0 updated=0 unchanged=20

run 2:
records=20 inserted=0 updated=0 unchanged=20
records=20 inserted=0 updated=0 unchanged=20

run 3 (after editing one record):
records=20 inserted=0 updated=1 unchanged=19
records=20 inserted=0 updated=0 unchanged=20


### EXPLAIN for ?scheme=VALUE

1) What the planner chooses on its own:
Seq Scan on documents  (cost=0.00..11.00 rows=1 width=36) (actual time=1.087..1.087 rows=0.00 loops=1)
  Filter: (metadata @> '{"id": "003"}'::jsonb)
  Rows Removed by Filter: 21
  Buffers: shared read=2 dirtied=2
Planning:
  Buffers: shared hit=133 read=8 dirtied=1
Planning Time: 7.847 ms
Execution Time: 1.104 ms

-- 2) Seq scan switched off, to prove the index can be used:
Bitmap Heap Scan on documents  (cost=12.81..16.82 rows=1 width=36) (actual time=1.474..1.475 rows=0.00 loops=1)
  Recheck Cond: (metadata @> '{"id": "003"}'::jsonb)
  Buffers: shared hit=1 read=2
  ->  Bitmap Index Scan on ix_documents_metadata_gin  (cost=0.00..12.81 rows=1 width=0) (actual time=1.460..1.460 rows=0.00 loops=1)
        Index Cond: (metadata @> '{"id": "003"}'::jsonb)
        Index Searches: 1
        Buffers: shared hit=1 read=2
Planning:
  Buffers: shared hit=1
Planning Time: 0.073 ms
Execution Time: 1.517 ms


Why did the planner choose a Seq Scan on my table? (2 lines, your own words)

The planner chose a Sequential Scan because the table contains only around 20 rows, so reading the entire table is cheaper than using an index.

When would it switch to the GIN index? (1 line)

When the table grows large enough that using the GIN index is estimated to be cheaper than scanning the entire table.


## D04 · Docker, Compose and tests

### The image

The output of: docker images udyamguide:dev

IMAGE            ID             DISK USAGE   CONTENT SIZE   EXTRA
udyamguide:dev   c7de1319de16        300MB           70MB

The output of: docker run --rm udyamguide:dev id
uid=999(app) gid=999(app) groups=999(app)


- Size: 300 MB (target: under 400 MB)
- First build: 5.9 s. After changing one line of code: 12.6 s.
- Which step said CACHED, and why? The `uv sync` dependency-related step was cached in the first build because Docker reused a previously built layer, but it ran again in the second build because the source COPY step invalidated the cache.

### The stack

The output of: docker compose ps -a

NAME                   IMAGE                    COMMAND                  SERVICE   CREATED         STATUS                      PORTS
udyamguide-api-1       udyamguide-api           "sh -c 'exec uvicorn…"   api       9 minutes ago   Up 56 seconds (healthy)     8000/tcp
udyamguide-db-1        pgvector/pgvector:pg17   "docker-entrypoint.s…"   db        9 minutes ago   Up 9 minutes (healthy)      0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp
udyamguide-migrate-1   udyamguide-migrate       "sh -c 'alembic upgr…"   migrate   9 minutes ago   Exited (0) 56 seconds ago
udyamguide-redis-1     redis:7-alpine           "docker-entrypoint.s…"   redis     9 minutes ago   Up 9 minutes (healthy)      0.0.0.0:6379->6379/tcp, [::]:6379->6379/tcp

The last line of: docker compose logs migrate   (first up, then after down + up)

migrate-1  | records=20 inserted=0 updated=0 unchanged=20


### Breaking the database on purpose


db stopped:  /health
db stopped:  /ready
db started:  /ready

API stopped: /health → {"status":"ok","app":"udyamguide","env":"local"}

DB stopped: /ready → {"status":"not_ready","checks":{"database":false}}

DB started: /ready → {"status":"ready","checks":{"database":true}}

[+] stop 1/1
 ✔ Container udyamguide-db-1 Stopped                                                             0.5s
{"status":"ok","app":"udyamguide","env":"local"}{"status":"not_ready","checks":{"database":false}}
(udyamguide) PS D:\Genai-training\prince28-fin09-udyamguide> docker compose start db
>> curl.exe -s localhost:8000/ready
[+] start 1/1
 ✔ Container udyamguide-db-1 Started                                                             0.4s
{"status":"ready","checks":{"database":true}}


Why should a load balancer stop sending traffic here but not restart the app? (2 lines)

A load balancer should stop sending traffic to an unhealthy instance to prevent users from receiving errors.
It doesn't restart the app because its job is to route traffic; restarting and recovery are handled by the orchestrator (e.g., Docker/Kubernetes).

### Tests and coverage


uv run poe test              → 16 passed in 0.29s


uv run poe test-integration  → 7 passed in 2.66s


coverage TOTAL, unit only    → 16 passed, 7 skipped in 2.00s


coverage TOTAL, with integration tests → 23 passed in 4.05s


Two files or lines my coverage report says are never run, and whether they matter: (2 lines)

Coverage reports show which lines your tests never executed. Those lines may be untested code, not necessarily bugs.

They matter if they contain important logic (error handling, edge cases, validation); they may not matter much if they're startup code, logging, or rarely used branches.

# D05 · CI/CD and going live

- **Live URL:** https://udyamguide.onrender.com
- **CI run for PR #4:** https://github.com/KeerthanaDamodaran/prince28-fin09-udyamguide/actions
- **First automatic deploy:** 2:45 PM (approx.)
- **Merge clicked:** 2:45 PM → **Smoke test passed:** 2:47 PM → **Lead time:** ~2 min

## Smoke test output from that CD run

```text
waiting: … 200 <old sha>
waiting: … 200 <old sha>
waiting: … 200 <new sha>
Smoke test passed
```

## Rollback drill

- **Rolled back to SHA:** `ce83d7778803cab285e56e305da8cd4d6e64dfa2`
  - Started: 3:30 PM (approx.)
  - Smoke passed: 3:34 PM (approx.)
  - Duration: ~4 min
- **Rolled forward to SHA:** `d6a440fd774013b2bc7b1ef894d8b516ac2be008`
  - Duration: ~3 min

### Why did the database stay on the newer schema during rollback?

Migrations only move the database forward; deploying an older application image does not undo them. This is safe because the older code can still work with the newer, backward-compatible database schema.

## Where my secrets live

- **Neon connection string:** GitHub Secret `DATABASE_URL` + Render environment variables. Not in Git or the Docker image.
- **Render deploy hook:** GitHub Secret `RENDER_DEPLOY_HOOK` only.

## Monitoring

- **UptimeRobot:** Checks `/health` every 5 minutes; alerts go to my email.
- **One thing that would make my live app faster on its first request:** Use an always-on Render instance to prevent cold starts caused by the free service spinning down.

## D05 · CI/CD and Going Live

### Rollback Drill
If a faulty deployment reaches production, I will identify the last known stable commit, revert the faulty commit, push the changes, and allow the CI/CD pipeline to redeploy the stable version. I will then run the smoke test and verify that the `/health` endpoint returns HTTP 200.

### Lead Time
Lead time is the time taken for a code change to move from development to production deployment. For this project, I tracked the process from committing the code, pushing it to GitHub, passing CI checks, merging into main, and deploying to Render.

### Deployment Verification
- CI checks passed.
- CD workflow completed.
- Docker image deployed to Render.
- Smoke test passed.
- Production `/health` endpoint returned HTTP 200.
- Live version matched the latest main commit.

# D06 · Collecting the corpus

- **Start target:** Central scheme guidelines + MSMED Act
- **Collected today:** 10 files, 139 pages, 13.4 MB
- **Doors used:** URL list / by hand

## Licence check

| Source | Licence or terms, in my words | May I show full text in answers? |
|---|---|---|
| Government scheme documents | Publicly accessible government documents; reuse terms not verified | No, prefer summaries and citations |
| RBI documents | Official regulatory information; verify reuse terms | No, summarize and cite the original |
| MSME portals | Public portal information; reuse terms not verified | No, cite official source |

## robots.txt

- **Site:** [Government and MSME source websites. Their robots.txt rules were respected.](https://www.cgtmse.in/)
- **What it says:** User-agent: *
Allow: /
Sitemap: https://www.cgtmse.in/site-map.xml
Crawling restrictions were checked by the collector before fetching pages.
- **Was anything blocked for my bot?** No blocked files in today's final report (0 blocked, 0 failed). I respected robots.txt and didn't bypass restrictions.

## Kill and resume

- **Run 1:** I pressed Ctrl+C after 10 files.
- **Run 2:** downloaded=0 skipped=10
- **Run 3:** downloaded=0 skipped=10

## Capacity (from docs/CAPACITY.md)

- **Tokens per page, measured:** 414
- **Full corpus:** 1.03 M tokens, 2,976 chunks, embedding about Rs 17, vectors 9 MB

- **The number that surprised me most, and why:**

  The corpus was only 13.4 MB but covered 139 pages. The actual embedding and vector storage requirements can be larger than the raw file size, so I need to measure them after chunking.

## One thing that went wrong today, and how I fixed it

The CGTMSE sitemap was malformed and couldn't be parsed. Instead of repeatedly retrying it, I switched to collecting documents through verified individual URLs and manual collection, while respecting website restrictions.


# D07 · Parsing My Corpus

## 1. Current Dataset Status

- Source entries in `data/sources.csv`: 10
- PDF files found in `data/raw`: 11
- PDF parser comparison: 11 PDFs × 2 parsers = 22 runs
- Successful text-parser runs: 20
- Text-parser failures: 2 (both on the scanned NSSH PDF)
- OCR recovery: 1 PDF successfully parsed, 7 pages
- Pages extracted by text parsers: 240
- Additional pages recovered through OCR: 7
- Total successfully processed pages: 247
<!-- parsers:start -->
## 2. Parser Comparison

Compared PyMuPDF and pypdf on all 11 PDFs available in the local MSME corpus.

| Document | Pages | PyMuPDF chars | pypdf chars | PyMuPDF tables | Result |
|---|---:|---:|---:|---:|---|
| CGTMSE | 37 | 114757 | 69771 | 14 | Both OK |
| PM Vishwakarma | 64 | 79663 | 120598 | 22 | Both OK |
| PMEGP Delhi | 7 | 19399 | 17668 | 3 | Both OK |
| PMEGP Kerala | 43 | 98339 | 94469 | 11 | Both OK |
| eGazette | 2 | 2027 | 1889 | 0 | Both OK |
| MSMED Act | 12 | 35217 | 35137 | 0 | Both OK |
| RBI Micro | 7 | 20671 | 20486 | 1 | Both OK |
| Ricago | 8 | 21088 | 21400 | 0 | Both OK |
| NSSH text-readable copy | 28 | 56900 | 55810 | 0 | Both OK |
| NSSH scanned copy | — | — | — | — | Both failed: no_text_layer |
| ZED guidelines | 32 | 44785 | 43159 | 9 | Both OK |

<!-- parsers:start -->

### Results

- 11 PDFs tested using two parsers.
- 10 PDFs successfully parsed by both PyMuPDF and pypdf.
- Both parsers reported `no_text_layer` for the scanned NSSH PDF.
- PyMuPDF extracted 60 tables across the 10 text-readable PDFs.
- pypdf extracted no tables in this comparison.
- All 20 successful text-parser runs completed without parser errors.

### Observations

- PM Vishwakarma contains 22 extracted tables with PyMuPDF.
- CGTMSE contains 14 extracted tables.
- PMEGP Kerala contains 11 extracted tables.
- ZED contains 9 extracted tables.
- PMEGP Delhi contains 3 extracted tables.
- RBI Micro contains 1 extracted table.
- pypdf extracted more characters from PM Vishwakarma, showing that character count alone is not sufficient to judge extraction quality.

**Limitations:** Character counts measure extracted text volume, not semantic accuracy. Table counts indicate detected tables, not verified table correctness.

## 3. Parsing Failures and OCR Recovery

The scanned NSSH PDF did not contain a usable text layer. Both PyMuPDF and pypdf returned `no_text_layer`.

I installed Tesseract OCR and verified that the English language pack was available.

I retried parsing using:

```powershell
uv run python scripts/parse_corpus.py --retry-failed --ocr eng
```

Result:

- Files detected: 12
- Already parsed: 11
- Newly parsed: 1
- Pages parsed: 7
- Database verification: 7 pages stored
- Parser: `ocr-eng`
- Remaining parse failures: None for the recovered document

### NSSH files

1. Text-readable NSSH PDF:
   `data/raw/scsthub/nssh-guidelines-a2ad8a5d.pdf`
   - 28 pages
   - Successfully parsed by PyMuPDF and pypdf.

2. Scanned NSSH PDF:
   `data/raw/scsthub/nssh-guidelines-o-b2cca3c3.pdf`
   - 7 pages
   - Initially failed with `no_text_layer`.
   - Successfully recovered using Tesseract OCR.
   - All 7 pages verified in the database.

## 4. Parser Choice

I selected PyMuPDF as the primary PDF parser.

Reasons:

- It extracted 60 tables across the 10 text-readable PDFs.
- It provided useful table extraction for CGTMSE, PM Vishwakarma, PMEGP Delhi, PMEGP Kerala, RBI Micro and ZED.
- It extracted more characters than pypdf from several documents, including CGTMSE, RBI Micro, NSSH and ZED.
- pypdf extracted more characters from PM Vishwakarma, so character count alone cannot determine parser quality.
- pypdf remains available as a fallback for text extraction.
- Scanned PDFs require a separate OCR fallback.

## 5. What I Observed

- PyMuPDF provides useful table extraction for MSME policy documents.
- pypdf successfully extracts text but did not detect tables in this comparison.
- Parser output varies by document, so extraction quality should be evaluated using more than character counts.
- Scanned PDFs without a text layer cannot be processed by ordinary text extraction.
- Tesseract OCR successfully recovered the scanned NSSH document.
- The OCR output was stored as seven database pages.

## 6. One Thing That Went Wrong and How I Fixed It

The scanned NSSH PDF initially failed with `no_text_layer` when processed using both PyMuPDF and pypdf.

I installed Tesseract OCR, checked that the English language pack was available, and retried parsing with OCR enabled.

The document was successfully processed using `ocr-eng`. All seven pages were stored in the database, and the corresponding parse failure was resolved.

## 7. Final D07 Outcome

- Implemented PDF parsing using PyMuPDF and pypdf.
- Added page-level extraction with page numbers, heading paths and Markdown table support.
- Added parse failure tracking through the `parse_failures` migration.
- Compared two PDF parsers across 11 MSME PDFs.
- Documented extraction quality and parser limitations.
- Implemented and verified OCR recovery for a scanned NSSH PDF.
- Verified that the recovered OCR pages were stored in the database.

**Conclusion:** D07 parsing implementation, parser comparison, failure tracking and OCR recovery have been completed.

# D08 · LLM Gateway

## 1. Model Configuration

- **Primary:** `gemini-4-hydrogen` (Google Gemini)
- **Fallback:** `openai/gpt-oss-20b` (Groq)
- **Primary API endpoint:** `https://generativelanguage.googleapis.com/v1beta/openai`
- **Fallback API endpoint:** `https://api.groq.com/openai/v1`
- **Timeout:** 30 seconds
- **USD-INR conversion rate:** ₹95 per USD (used for cost estimates)
- **Configuration verified:** `src/udyamguide/config.py`

## 2. Performance

### First question on my laptop

Question: "What are the current limits for micro, small and medium enterprises?"

- Provider: Gemini
- Model: `gemini-4-hydrogen`
- First words after: Not recorded
- Total time: **22.04 seconds**
- Input tokens: **217**
- Output tokens: **177**
- Estimated cost: **₹0.000000**
- Attempts: 2
- Fallback: No

### Question 6

Question: "Will my buyer pay me this month?"

- Provider: Gemini
- First words after: **7.56 seconds**
- Total time: **8.78 seconds**
- Input tokens: **212**
- Output tokens: **154**
- Estimated cost: **₹0.000000**
- Attempts: 1
- Fallback: No

### Same question on my live URL

- First words after: Not tested yet.
- Day 1 latency target: **Under 1.5 seconds**.

## 3. Tokens: English Against Tamil

| Message | Input tokens |
|---|---:|
| "Hi" (baseline, mostly system prompt) | 205 |
| English refund sentence | 240 |
| Same sentence in Tamil | 254 |

**Calculation:**

Tamil / English = 254 / 240 = 1.0583

- Tamil needs approximately **1.06 times** the input tokens of English.
- Tamil used 14 more tokens, approximately 5.83% more than English in this test.

## 4. What the Model Does Without My Documents

### Question 6: "Will my buyer pay me this month?"

**Did it admit it cannot know?** Yes.

Exact words:

> I am not sure whether your buyer will pay you this month, as I cannot predict a specific buyer's actions or see your invoice details.

It also explained MSME delayed-payment protections, including the maximum 45-day agreed credit period and the MSME Samadhaan portal.

### A detail it got wrong or invented

**Question:** "What are the current limits for micro, small and medium enterprises?"

**What Groq said:**

It returned outdated and incorrect MSME classification figures in repeated tests, including:

- Micro: ₹25 lakh turnover
- Small: ₹5 crore turnover
- Medium: ₹10 crore turnover

Other responses also incorrectly used paid-up capital or outdated turnover limits.

**What is correct under the revised MSME classification:**

| Category | Investment limit | Annual turnover limit |
|---|---:|---:|
| Micro | ₹2.5 crore | ₹10 crore |
| Small | ₹25 crore | ₹100 crore |
| Medium | ₹125 crore | ₹500 crore |

**Observation:** Gemini returned the correct revised classification in the test, whereas Groq produced inconsistent and outdated answers.

### Off-topic question

**English question:** "Explain in one sentence what a refund is."

- Provider: Groq fallback.
- Response: "I’m sorry, but that question is outside the scope of UdyamGuide."
- Result: Correctly declined the unrelated question in one sentence.

**Tamil equivalent:**

"பணத்தைத் திரும்பப் பெறுதல் என்றால் என்ன என்பதை ஒரே வாக்கியத்தில் விளக்கவும்."

- Provider: Groq fallback.
- Result: Answered the unrelated question instead of refusing it.

**Conclusion:** Scope enforcement is inconsistent across languages.

### Additional off-topic test

**Question:** "Who won the 2011 cricket world cup?"

- Provider: Groq fallback.
- First words after: 33.77 seconds.
- Total time: 34.20 seconds.
- Input tokens: 241.
- Output tokens: 258.
- Estimated cost: ₹0.009070.
- Response: "I am not sure."

## 5. Fallback and Circuit Breaker

- **Primary provider:** Gemini (`gemini-4-hydrogen`).
- **Fallback provider:** Groq (`openai/gpt-oss-20b`).
- **Fallback observed:** Yes.
- Groq answered the English refund, Tamil refund, cricket and repeated MSME questions.
- First words after: 33.77 seconds for the cricket question.

### Controlled failure test

- Deliberately breaking the Gemini primary provider: Not yet confirmed.
- Fallback response during a deliberate primary failure: Not yet measured.
- Question number at which "llm call gemini ... error" stopped appearing in logs: Not recorded.
- Circuit-breaker opening and recovery: Not yet verified.

## 6. The Bill

**Endpoint:** `/v1/usage?days=1`

**Date:** 26 November 2026

| Metric | Result |
|---|---:|
| Total calls | 17 |
| Errors | 7 |
| Fallbacks | 7 |
| Input tokens | 2,345 |
| Output tokens | 2,562 |
| Estimated total cost | ₹0.073 |

### Average cost per call

₹0.073 / 17 = ₹0.00429

- Average estimated cost per call: **₹0.00429**
- Equivalent to approximately 0.43 paise per call.
- Day 1 cost target: Under ₹0.50 per answered question.
- **Result: PASS**

### Fallback rate

7 / 17 × 100 = 41.18%

- Fallback rate: **41.18%**
- This needs investigation because a significant proportion of calls used the fallback provider.

**Note:** These are application-reported estimated costs, not confirmation of actual provider billing. Gemini requests displayed ₹0.000000 in the terminal.

## 7. One Thing That Went Wrong Today, and How I Fixed It

### Problem

Initially, several unit tests failed:

- Chat API requests returned HTTP 503.
- Usage API tests returned HTTP 500.
- The unit-test client was using the real LLM gateway and usage repository instead of test doubles.

### Root cause

The closer `tests/unit/conftest.py` fixture took precedence over the root `tests/conftest.py` fixture.

The unit fixture did not override all the required dependencies.

### Fix

- Imported `get_gateway` and `LLMGateway`.
- Added a fake LLM gateway using `LLMGateway([llm])`.
- Imported `get_usage_repo`.
- Added a `FakeUsage` repository.
- Added dependency overrides for the gateway and usage repository in the unit-test client fixture.

### Result

- All 7 chat API tests passed.
- All 78 unit tests passed.


## 8. Day 1 Overall Observations

1. Gemini successfully answered the tested MSME classification question with the revised limits.
2. Groq fallback produced inconsistent and outdated MSME information.
3. English off-topic refusal worked, but the Tamil equivalent was answered.
4. The model correctly admitted it could not predict whether a specific buyer would pay.
5. Usage tracking successfully reported calls, errors, fallbacks, tokens and estimated cost.
6. Average estimated cost per call was comfortably below the ₹0.50 target.
7. Fallback was used in 41.18% of recorded calls.
8. Live URL latency has not yet been measured.
9. Controlled primary-provider failure and circuit-breaker behaviour still need testing.

## D09 · Prompt versions compared

<!-- prompts:start -->

| Prompt version | Correct | Accuracy | Invalid replies | Avg tokens in |
|---|---|---|---|---|
| classify_v1 | 11/20 | 55% | 0 | 110 |
| classify_v2 | 19/20 | 95% | 0 | 288 |
| classify_v3 | 19/20 | 95% | 0 | 385 |
| classify_v4 | 19/20 | 95% | 0 | 403 |

<!-- prompts:end -->


### D09 · Prompts and structured output

- **My best router prompt:** `classify_v2` with **19/20 (95%)**.
- **What I changed in v4, and what happened to the score:** I broadened the `personal` category to include rules and schemes applied to a user's own business circumstances. It fixed line 15 but caused line 5 to be misclassified. The score remained 19/20 (95%), so there was no accuracy improvement over v2.
- **The question my best version still gets wrong:** Line 15 — expected `personal`, but the earlier version classified it incorrectly. I believe it was difficult because the question involved a scheme or rule applied to a user's own business.
- **A label in my test set that I changed after seeing the results:** None.
- **Input tokens per question:** v1: **110**, best version (v2): **288**. The extra tokens are worth it because accuracy improved from 55% to 95%, a 40-percentage-point improvement.

### My contract (DocMeta)

- **Fields I kept from my project card:** `doc_kind`, `year`, `language`, `summary`, `topics`, `scheme`.
- **Fields I deleted, and why they make no sense per document:** `authority`, `eligibility`, `benefit`, `max_amount`, `enterprise_class`, `effective_from`. I excluded these to keep the initial metadata contract simpler and focus on document classification and scheme-based filtering. These fields can still be useful in a more detailed contract.
- **The field I tightened, and how:** I tightened `scheme` using a `Literal` type with predefined values such as `PMEGP`, `CGTMSE`, `MUDRA`, `Udyam Registration`, `MSME Samadhaan`, and `ZED Certification`, along with `other`. This prevents arbitrary scheme names.

### Extraction run

- **Prompt version**:  extract_v1 · 17 successful, 0 repaired, 0 failed (of 17 eligible documents).
- **Not finished? Why, and how many are left**: All 17 eligible documents in the database have been processed successfully using extract_v1. There are 0 remaining eligible documents pending extraction. The replacement scanned National SC-ST Hub Guidelines PDF was also successfully processed using OCR (ocr-eng), covering 7 pages.
- **Most common failure reason, and what I did about it:** No extraction failures occurred, so there was no common failure reason to fix.
- **A record that I initially suspected was wrong:** RBI Master MSME Notifications page — `doc_kind` was extracted as `notice`. After inspecting the original HTML and extracted page text, I confirmed that it is a listing of RBI circulars and notifications, rather than the full Master Direction itself. Therefore, `notice` is a defensible classification, and I kept it unchanged.
- **Cost at list price:** **Rs 0.3445** in total across the 17-document extraction corpus, approximately **Rs 0.02027 per document**.

### One thing that went wrong today, and how I fixed it

My `DocMeta` contract initially failed a unit test because I had accidentally removed the `summary` field. The test expected `summary` to be present, but Pydantic rejected the input. I added `summary` back with its length constraints (`min_length=20`, `max_length=300`) and reran the tests. All **93 tests passed**.

Ruff also reported a formatting issue in `doc_meta.py`. I identified the required formatting command: `uv run ruff format .`.

### D10 · Queue and worker

- First run: **15 documents** queued. At approximately **46 seconds**: queued **8**, running **2**, done **5**, skipped **0**, failed **0**.
- Final result: done **14**, skipped **0**, failed **1**; **235 pages** processed.
- Pace: Not recorded (`INGEST_RPM = 12`, `INGEST_CONCURRENCY = 2`).

### Kill test

- Initial batch: **20 documents** queued. At the observed interruption point: queued **8**, running **2**, done **5**, failed **0**.
- The CLI watcher was stopped separately from the worker. The actual worker interruption test was performed on a subsequent batch.
- Actual interruption test job: `35cdd8ad6674447882160efc68d130d8`.
- At the interruption, item **28** was running with `attempts=1`.
- After restarting the worker, ARQ retried items **26** and **28**. Both completed successfully with `attempts=2`.
- Final result for this second job: **11 done + 0 skipped + 1 failed = 12 items**. This job contained 12 items, not 20.
- Worker startup reported `0 unfinished item(s) put back into the queue`. The retries were handled by ARQ after restart; the startup recovery hook was not shown requeuing unfinished items.
- Database check on Nov 30: **50 documents**, **50 distinct external IDs**. An earlier Nov 29 report recorded 30 documents and 30 distinct IDs.
- Why nothing was doubled: The ingestion planner checks known source IDs and uses content hashes to identify duplicate content before ingestion.

### Dead-letter list

| Stage (parse / extract / download / gave up) | Items | What I did |
|---|---|---|
| Parse | 2 unique PDFs (4 entries across attempts in the earlier report) | Identified missing text layers as the cause; both PDFs require OCR |
| Extract | 0 failed | All 30 extracted records in the Nov 29 report completed |
| Download | 2 on Render | Identified `robots.txt` restrictions for items 36 and 37 |
| Gave up | No separate entries confirmed | No additional entries confirmed |

Parse failures identified:
- NSSH Guidelines PDF: `no_text_layer`, 0 characters extracted from 7 pages.
- MSME Samadhaan Guidelines PDF: `no_text_layer`, 53 characters extracted from 3 pages.

### Live ingestion

- UdyamGuide on Render: **3 of 5 documents done, 2 failed**.
- Items **35, 38 and 39** completed successfully.
- Items **36 and 37** failed because their source websites blocked automated downloads through `robots.txt`. Both had 1 attempt.
- Render worker successfully connected to Redis:
  - Redis version: `7.2.4`
  - Worker started at `2026-11-30 04:42:11 UTC`.
  - Worker ready at `2026-11-30 04:42:12 UTC`.
  - Health log at `2026-11-30 05:42:12 UTC`: `j_complete=5`, `j_failed=0`, `j_retried=0`, `j_ongoing=0`, `queued=0`.
- Earlier logs showed two Redis connection errors attempting to connect to `localhost:6379`. A later worker startup successfully connected to Redis.
- A POST request to `/v1/ingest` without the `X-Admin-Token` header returned **HTTP 401 Unauthorized**, confirming that the endpoint is protected.

### Week 2 against Monday's estimate

- `docs/CAPACITY.md` (Nov 27) estimated **271 pages** and **121,404 tokens**.
- `docs/INGEST_REPORT.md` (Nov 29) recorded **488 pages** and **248,313 tokens**.
- Difference: **217 additional pages (+80.1%)** and **126,909 additional estimated tokens (+104.5%)**.
- The increase happened because the corpus expanded beyond the initial 17-file measurement as more documents were ingested.

### One thing that went wrong today, and how I fixed it

The ingestion CLI initially could not connect because the API server was not running. I started FastAPI using the application factory command and verified that the local health endpoint returned `status=ok`. I also investigated Redis connection errors on Render. The later worker startup confirmed a successful Redis connection. During the worker interruption test, ARQ retried interrupted items 26 and 28, and both completed successfully on their second attempts.

The two Render download failures were caused by source websites blocking automated access through `robots.txt`, not by a worker or Redis failure.

## D11 · Chunking: two strategies

<!-- chunks:start -->
| | fixed | structure |
|---|---|---|
| Documents | 30 | 30 |
| Chunks | 743 | 1,335 |
| Parents (bigger context) | 0 | 156 |
| Tokens in all chunks | 289,837 | 247,177 |
| Smallest | 79 | 1 |
| 10% are below | 392 | 15 |
| Median | 398 | 133 |
| 90% are below | 399 | 387 |
| Largest | 400 | 4,436 |
| Tiny (under 20 tokens) | 0 | 178 |
| Over the limit | 0 | 86 |
| Exact duplicates | 1 | 15 |
| Document with most chunks | CREDIT GUARANTEE FUND SCHEME FOR MICRO A (11%) | PM Vishwakarma (13%) |
| of kind `code` | 0 | 15 |
| of kind `list` | 0 | 19 |
| of kind `table` | 0 | 109 |
| of kind `text` | 743 | 1,192 |

Chunk limit: 400 tokens. Histogram (tokens: chunks):

```
fixed
       0-49                                0
      50-99                                6
    100-199                                9
    200-299                                5
    300-399 ############################## 719
    400-599                                4
    600-999                                0
      1000+                                0
structure
       0-49 ############################## 351
      50-99 #################              201
    100-199 ######################         256
    200-299 ################               192
    300-399 #####################          245
    400-599 ######                         67
    600-999 #                              15
      1000+ #                              8
```
<!-- chunks:end -->

## D11 · My decision##
Spot checks (5 per strategy, seed 11)
#	Strategy	Document, page	Tokens	Makes sense alone?	Problem
1	structure	Stand Up India Scheme, page 6	4	No	Empty References heading and bullet
2	structure	Stand Up India Scheme, page 6	16	No	URL reference with an empty bullet
3	structure	Report No. 10 of 2020, page 1	20	No	Section heading and subsection number without explanation
4	structure	Report No. 10 of 2020, page 28	75	Yes	Meaningful audit recommendation and explanation
5	structure	Tamil Nadu MSME document, page 30	151	Yes	Complete SIDCO description and activities list
6	fixed	PMEGP Guidelines, page 33	398	Partly	Application form and supporting-document list split across chunks
7	fixed	PMEGP Guidelines, page 33	398	Partly	Continuation of declaration and application form
8	fixed	CGTMSE website, page 1	399	No	Website navigation and menu content instead of scheme information
9	fixed	Report No. 10 of 2020, page 17	398	Partly	Audit discussion cut mid-sentence
10	fixed	MSMED Act, page 5	398	Partly	Statutory provision cut during classification clauses

- The chunk that holds the answer to my question 1 ("What are the current limits for micro, small and medium enterprises?"): Structure chunk not identified in the five random samples; fixed chunk not identified either. I would rather show the model a complete structure chunk containing the classification table, because it preserves the relevant section and context.

- I chose the structure strategy because it generated 1,335 chunks compared with 743 fixed chunks, and my spot checks showed that structure preserved meaningful sections while fixed chunking split forms and statutory provisions mid-content.

- Chunk size: 400 tokens, because it provides a reasonable target for child chunks while allowing complete tables, code blocks and parent chunks to exceed the limit when necessary.
One thing that went wrong today, and how I fixed it
Fixed chunking split meaningful content such as PMEGP application forms and MSMED Act provisions across arbitrary boundaries. Structure chunking also generated tiny fragments from empty references sections.

I compared both strategies using chunk_stats.py and --spot 5, inspected the problematic chunks, and selected structure chunking as the preferred strategy because it preserves document hierarchy and meaningful content. The tiny reference fragments have been identified but still need a cleanup rule.

### D11 · Production verification

I ran the structure chunking script against the Neon PostgreSQL database.

Command:

`uv run python scripts/chunk_corpus.py --strategy structure`

Results:

| Metric | Result |
|---|---:|
| Documents processed | 31 |
| Non-parent chunks | 1,394 |
| Parent chunks | 158 |
| Total stored rows | 1,552 |
| Text chunks | 1,250 |
| Table chunks | 110 |
| List chunks | 19 |
| Code chunks | 15 |
| Missing page numbers | 0 |
| Chunks with section paths | 1,498 |
| Empty section paths | 54 |

Section-path coverage: 96.52%.

All chunks have page numbers. Most chunks also have section paths stored in the `headings` field. The 54 empty paths need further investigation. The MSMED Act, 2006 document (document ID 50) accounts for 35 of these because its legal section headings were not detected by the current heading extractor.

The remaining 19 empty paths occur in other documents and have not yet been individually investigated.

Parent chunks are stored separately and excluded from the script's reported non-parent chunk count. This explains the difference between 1,394 chunks reported by the script and 1,552 rows in the database.

### Chunk-size experiment: Third size (250 tokens)

**Strategy:** `structure`

**Command:**
```powershell
uv run python scripts/chunk_corpus.py --strategy structure --rebuild --tokens 250
```

**Results (excluding parent chunks):**

| Metric | Result |
|---|---:|
| Total chunks | 1,728 |
| Average tokens | 146 |
| Median tokens | 133 |
| Chunks over 250 tokens | 159 |
| Minimum tokens | 1 |
| Maximum tokens | 4,436 |

**Observations:**
- The median chunk size is 133 tokens.
- 159 chunks (9.2%) exceed the 250-token target.
- The maximum of 4,436 tokens indicates that some unusually large chunks need investigation.
- Parent chunks are excluded from these statistics.

### Corpus scope decision: Release notes

**Decision: Exclude release notes from the UdyamGuide demo corpus.**

The release-notes document contributes approximately 44% of all chunks, despite being relevant to almost none of the demo questions.

Keeping it would disproportionately occupy the retrieval index and embedding resources with low-value content.

The demo corpus should prioritize authoritative MSME documents, including government schemes, loan guidelines, regulations and delayed-payment protections.

The original source will be retained in the source archive. Only its inclusion in the searchable corpus is excluded.

**Reason:** Improve retrieval relevance, reduce unnecessary chunks and keep the demo focused on MSME owners' actual questions.

**This is an intentional corpus-scope decision, not a chunking bug.**

### Table question spot check — Structure strategy

**Evaluation question:** What are the current limits for micro, small and medium enterprises?

**Source:** FREQUENTLY ASKED QUESTIONS, page 1
**Document ID:** 39
**Chunk ID:** 1560
**Chunk size:** 196 tokens

**Observation:**
- All three enterprise classifications (micro, small and medium) are present in the same chunk.
- Their investment and turnover limits are preserved with their labels.
- The question and its supporting context are also included.
- The source uses numbered statements rather than a conventional table.

**Result:** PASS — the relevant answer context is preserved in one chunk using the structure strategy.
