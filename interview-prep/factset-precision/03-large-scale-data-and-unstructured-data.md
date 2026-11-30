# 03: Large-Scale Data and Unstructured Data

**Role:** Python AI/ML Engineer – GenAI & LLM Systems (via Precision Technologies, end client FactSet)
**Why this file exists:** FactSet is a data company before it is an AI company. Every GenAI system there sits on top of huge structured datasets (daily prices for 100k+ securities, fundamentals, estimates) and huge unstructured ones (SEC filings, earnings-call transcripts, news, emails). Expect the interviewer to test whether you can **move, clean, store and query data at scale**, not just call an LLM.

**How to use this file**
- Every topic follows the same structure:
  1. **Definition**: 1 to 3 sentences you can say word for word.
  2. **Drill-down**: the parts, each key term defined, how it works inside, types and variants, comparison tables, when to use and when not.
  3. **Theoretical example**: a worked example in words, numbers, small tables or ASCII diagrams, plus an everyday **analogy**. This is where the *why* is.
  4. **Code**: only where it clarifies, always after the theory.
  5. **Common traps / misconceptions**.
  6. **Q&A** at the end of each section, grouped Basic / Intermediate / Advanced / Scenario.
- New terms? Check the [Glossary](#glossary) first.
- Say the answers out loud. The first sentence of each answer is the one to memorise.
- Wherever you see `[your example]`, put in a real story from your own work. **Never make up numbers.** If you don't have a story, say "I haven't run that at that scale, but here is how I would approach it".
- "verify" means check the detail before quoting it as fact. Versions and defaults change.

---

## Table of contents

- [Glossary](#glossary)
0. [Your 60-second framing](#0-your-60-second-framing)
1. [SQL for interviews](#1-sql-for-interviews)
   - 1.1 Schema used in this file
   - 1.2 Joins, GROUP BY, HAVING
   - 1.3 Window functions
   - 1.4 CTEs
   - 1.5 Indexes and EXPLAIN
   - 1.6 Keyset pagination
   - 1.7 Upserts (MERGE / ON CONFLICT)
   - 1.8 Transactions and isolation
   - 1.9 OLTP vs OLAP, partitioned tables
   - 1.10 SQL practice problems (16)
   - 1.11 SQL Q&A
2. [Pipelines: ETL/ELT, batch/streaming, idempotency, backfills, orchestration](#2-pipelines-etlelt-batchstreaming-idempotency-backfills-orchestration)
3. [Pandas](#3-pandas)
4. [Polars](#4-polars)
5. [Apache Spark / PySpark, DuckDB, and choosing a tool](#5-apache-spark--pyspark-duckdb-and-choosing-a-tool)
6. [Storage formats, table formats and the S3 data lake](#6-storage-formats-table-formats-and-the-s3-data-lake)
7. [Optimizing memory, processing time and cost](#7-optimizing-memory-processing-time-and-cost)
8. [Structured and unstructured data](#8-structured-and-unstructured-data)
9. [Data quality, lineage, metadata, PII](#9-data-quality-lineage-metadata-pii)
10. [Choosing databases](#10-choosing-databases)
11. [Design exercise: ingest 1M SEC filings + transcripts](#11-design-exercise-ingest-1m-sec-filings--transcripts)
12. [Cheat sheet](#12-cheat-sheet)
13. [Top 15 most likely questions](#13-top-15-most-likely-questions)

Q&A numbering runs through the whole file (Q1 to Q129), so you can say "let me practise Q64 to Q85" (the Spark set).

---

## Glossary

One line per term. Grouped by area; section numbers point to the full explanation.

**SQL and databases (1, 10)**
- **ACID**: transaction guarantees: Atomicity, Consistency, Isolation, Durability.
- **Aggregate function**: turns many values into one (SUM, COUNT, AVG, MIN, MAX).
- **Anti-join**: rows from the left table with no match on the right (`NOT EXISTS`).
- **B-tree**: balanced sorted tree; the default index structure for equality and range lookups.
- **BRIN index**: tiny index storing min/max per block range; for huge naturally ordered tables.
- **Cardinality**: number of distinct values in a column, or how many rows match on each side of a relationship.
- **Clustered index**: index whose order is the physical order of the table rows (InnoDB PK, SQL Server).
- **Composite index**: index on several columns; usable by the leftmost prefix of its columns.
- **Covering index**: index containing every column a query needs, enabling an index-only scan.
- **CTE**: named temporary result defined with WITH, visible only in one statement.
- **Recursive CTE**: CTE that references itself to walk hierarchies (anchor + recursive member).
- **Cost-based optimizer**: picks the cheapest plan using table statistics.
- **EXPLAIN / EXPLAIN ANALYZE**: show the planned / the actually executed query plan with timings.
- **Hash join / merge join / nested loop**: join algorithms: hash table probe / walk two sorted inputs / per-row lookups.
- **Isolation level**: how much of concurrent transactions' effects a transaction can see.
- **Dirty read / non-repeatable read / phantom / lost update / write skew**: the concurrency anomalies isolation levels prevent.
- **Keyset pagination**: next page by "rows after the last key seen", not OFFSET.
- **LATERAL join**: join where the right-hand subquery can reference the current left row.
- **MERGE / upsert / ON CONFLICT**: insert-or-update in one atomic statement.
- **MVCC**: multi-version concurrency control; readers see a snapshot, writers create new row versions.
- **Normalisation / denormalisation**: storing each fact once in narrow tables / duplicating data into wide tables for fast reads.
- **OLTP / OLAP**: many small transactions / few large analytical scans.
- **Partition pruning**: skipping table partitions (or lake folders) that can't match the filter.
- **Point-in-time (as-of) join**: attach the latest value known at each event's time; prevents look-ahead bias.
- **Look-ahead bias**: using information that wasn't yet public at the time being analysed.
- **Selectivity**: fraction of rows a predicate matches; low fraction = highly selective.
- **Semi-join**: left rows with at least one match, without duplicating them (`EXISTS`).
- **Sharding**: splitting data across multiple database servers.
- **Window function / frame**: per-row calculation over related rows / the slice of rows (ROWS, RANGE) it looks at.
- **Inverted index**: term → list of documents; the core of keyword search.
- **BM25**: standard keyword relevance scoring function used by search engines.
- **ANN / HNSW / IVF**: approximate nearest-neighbour search / graph-based index / cluster-based index for vectors.
- **Hybrid search**: combining keyword (BM25) and vector similarity scores in one query.
- **Polyglot persistence**: using several database types, each for the workload it fits.

**Pipelines (2)**
- **ETL / ELT**: transform before loading / load raw, transform inside the warehouse or lakehouse.
- **Medallion architecture**: bronze (raw) → silver (clean, conformed) → gold (business-ready) layers.
- **Batch / streaming**: process bounded data on a schedule / unbounded events continuously.
- **Micro-batch**: streaming implemented as frequent small batches (Spark Structured Streaming).
- **Event time / processing time / ingestion time**: when it happened / when processed / when it landed.
- **Tumbling / sliding / session window**: fixed non-overlapping / fixed overlapping / gap-based time windows.
- **Checkpoint**: saved state and input offsets so a stream job resumes correctly after failure.
- **Backpressure**: slowing intake when downstream can't keep up.
- **Lambda / Kappa architecture**: batch + speed layers / one streaming pipeline with replay.
- **Idempotent**: running it again gives the same result; no duplicates or repeated side effects.
- **Deterministic id**: id derived from content or natural key (hash), so reruns overwrite instead of duplicating.
- **Logical date / data interval**: the period a pipeline run is about, independent of when it runs.
- **High-watermark**: stored max timestamp/id already processed, for incremental extraction.
- **Streaming watermark**: a stream engine's estimate of event-time progress, used to close windows.
- **CDC**: change data capture; inserts/updates/deletes read from the database log as events.
- **Backfill**: running a pipeline for historical periods.
- **Late-arriving data**: data whose event time is in an already-processed period.
- **Bitemporal**: tracking both valid time (true in the world) and transaction time (when recorded).
- **At-most-once / at-least-once / exactly-once / effectively-once**: delivery semantics; effectively-once = at-least-once + idempotency.
- **Outbox pattern**: write the change and the event to publish in one DB transaction, relay later.
- **DLQ (dead-letter queue)**: where messages go after repeated processing failures.
- **Orchestrator / DAG / task / sensor**: scheduler of pipeline steps / dependency graph / unit of work / a wait-for-condition task.
- **XCom**: Airflow's mechanism for passing small metadata between tasks.
- **Distributed Map**: Step Functions state that fans out over many items (e.g. S3 objects) in parallel.
- **Software-defined asset**: Dagster's model: declare the data assets, runs are derived.

**Pandas and Polars (3, 4)**
- **Vectorization**: whole-array operations in compiled code instead of Python loops.
- **dtype**: a column's storage type; decides memory and allowed operations.
- **category dtype**: dictionary of distinct values + integer codes.
- **Downcasting**: converting to a smaller numeric type when values allow.
- **Nullable dtypes (Int64, pd.NA)**: types that hold missing values without becoming float.
- **Arrow-backed dtypes**: pandas columns stored in Apache Arrow memory.
- **Chunked / out-of-core processing**: processing data larger than memory in pieces.
- **Distributive / algebraic / holistic aggregation**: combinable directly / via a few parts / needs all data (median).
- **Split-apply-combine**: the groupby model.
- **agg / transform / filter / apply**: one row per group / same-length result / keep or drop groups / anything.
- **View / copy**: shares memory / owns its data.
- **Chained assignment**: assigning through two indexing steps; unreliable, never works under CoW.
- **Copy-on-Write (CoW)**: derived objects behave as copies; physical copy only when written.
- **resample / rolling / expanding / EWM**: change frequency / moving window / growing window / exponentially weighted.
- **merge_asof / join_asof**: pandas / Polars as-of (point-in-time) joins.
- **Apache Arrow**: standard columnar in-memory format shared by Polars, DuckDB, PyArrow, Spark.
- **Eager / lazy execution**: run now / build a plan and run on collect.
- **LazyFrame**: Polars' query-plan object.
- **Expression**: Polars' composable column computation (`pl.col("x").mean()`).
- **Context**: where expressions run in Polars: select, with_columns, filter, group_by().agg().
- **Predicate pushdown / projection pushdown / slice pushdown**: filter early / read only used columns / stop after N rows.
- **Common sub-expression elimination**: compute a repeated expression once.
- **Streaming engine**: Polars' batch-by-batch executor for larger-than-memory data.

**Spark and engines (5)**
- **Driver / executor**: the planning-and-scheduling process / the worker processes running tasks.
- **Partition**: a chunk of data processed by one task.
- **Task / stage / job**: work on one partition / tasks between shuffles / all work for one action.
- **Cluster manager**: YARN, Kubernetes or a platform scheduler that allocates resources.
- **Transformation / action**: lazy plan step / triggers execution.
- **Lineage**: the chain of transformations Spark uses to recompute lost partitions.
- **DAG (Spark)**: the graph of stages and operations for a job.
- **Catalyst**: Spark SQL's optimizer (analysis, logical optimisation, physical planning, codegen).
- **Tungsten / whole-stage codegen**: Spark's execution engine work / fusing a stage's operators into generated code.
- **RDD / DataFrame / Dataset**: low-level object collection / schema'd optimised table / typed DataFrame (JVM).
- **Narrow / wide transformation**: no data movement / requires a shuffle.
- **Shuffle**: redistributing data across executors by key (disk + network).
- **Partial aggregation**: aggregating within partitions before shuffling.
- **Broadcast hash join**: small table copied to all executors; big table not shuffled.
- **Sort-merge join**: shuffle and sort both sides, then merge.
- **Shuffle hash join**: shuffle both sides, hash the smaller per partition.
- **Build side / probe side**: input loaded into the hash table / input streamed past it.
- **AQE**: Adaptive Query Execution; re-optimises at runtime (coalesce partitions, switch joins, split skew).
- **Data skew / straggler**: uneven key distribution / the slow task it causes.
- **Salting**: adding a random suffix to hot keys to spread them over partitions.
- **Caching / persist / storage level**: keeping computed data in memory/disk for reuse / how and where.
- **Checkpoint (Spark batch)**: saving data to reliable storage to truncate lineage.
- **repartition / coalesce**: reshuffle to N partitions / merge down without shuffle.
- **partitionBy (write)**: output folder layout by column value.
- **Small-files problem**: too many tiny files; per-file overhead dominates.
- **Compaction**: rewriting many small files into fewer large ones.
- **UDF / pandas UDF**: custom Python function per row / per Arrow batch.
- **Spill**: data written to disk when execution memory runs out.
- **Unified memory / memoryOverhead**: heap shared by execution and storage / off-heap memory incl. Python workers.
- **Dynamic allocation**: adding/removing executors based on load.
- **EMR / Glue / Databricks**: managed Spark clusters / serverless Spark ETL / lakehouse platform.
- **DPU**: Glue's unit of compute capacity.
- **DuckDB**: in-process columnar SQL engine for single-machine analytics.
- **Morsel-driven parallelism**: splitting work into small chunks across threads (DuckDB, Polars).

**Storage (6)**
- **Row-oriented / column-oriented format**: record fields together / column values together.
- **CSV / JSON Lines / Avro / Parquet / ORC**: text table / one JSON object per line / row binary with schema / columnar / columnar (Hive).
- **Splittable**: one file can be read in parallel by several tasks.
- **Schema-on-read / schema-on-write**: interpret at query time / validate at write time.
- **Row group / column chunk / page / footer**: Parquet's row slice / one column in it / encoding unit / metadata with stats.
- **Dictionary / RLE / bit-packing / delta encoding**: Parquet encodings for repeated, run-length, small-integer and sequential values.
- **Bloom filter**: probabilistic "definitely not present" check per column chunk.
- **Codec (snappy, zstd, gzip, lz4)**: compression algorithm; ratio vs speed trade-off.
- **Hive-style partitioning**: `col=value/` folders.
- **Over-partitioning**: too many fine partitions → tiny files and slow planning.
- **Z-order / liquid clustering / sort order**: multi-column data clustering for better skipping.
- **Hidden partitioning / partition evolution**: Iceberg partitions by transforms / changing the scheme without rewrites.
- **Open table format (Iceberg, Delta, Hudi)**: metadata layer giving ACID tables on object storage.
- **Snapshot / time travel**: table state at a version / querying an old snapshot.
- **Copy-on-write / merge-on-read (tables)**: rewrite files on update / write delete or log files, merge at read.
- **Schema registry**: service storing schema versions and enforcing compatibility.
- **Data lake / lakehouse**: raw + processed data in object storage / lake + table formats with warehouse features.
- **Glue Data Catalog**: AWS's managed metastore of table definitions.
- **Crawler**: Glue job that infers schemas and partitions from S3.
- **Partition projection**: Athena computes partition locations from a pattern instead of the catalog.
- **Athena**: serverless SQL over S3, priced by bytes scanned.
- **Lake Formation**: fine-grained access control on catalog tables.

**Optimisation (7)**
- **Latency / throughput**: time per unit / units per time.
- **CPU-bound / I/O-bound / memory-bound**: limited by compute / by waiting on reads and network / by RAM.
- **Amdahl's law**: speed-up is capped by the fraction of work you improve.
- **GIL**: CPython's global interpreter lock; threads don't run Python bytecode in parallel.
- **Spot instance**: discounted interruptible EC2 capacity.
- **Right-sizing**: matching resources to measured needs.

**Unstructured data (8)**
- **Structured / semi-structured / unstructured**: fixed schema / self-describing flexible / no data model.
- **JSONB**: Postgres binary JSON type, indexable with GIN.
- **Text layer**: the extractable text inside a digital PDF.
- **OCR**: recognising text from images.
- **Layout-aware parsing**: using page geometry/ML to recover reading order, sections and tables.
- **Reading order**: the sequence a human would read a page's blocks in.
- **Lattice / stream table**: ruled table with lines / whitespace-aligned table.
- **EDGAR / CIK / accession number**: SEC filing system / filer id / unique filing id.
- **10-K / 10-Q / 8-K / 10-K/A**: annual / quarterly / current-event report / amendment.
- **XBRL / iXBRL**: machine-readable tags on financial values / embedded in the HTML.
- **MIME / multipart**: email body structure of typed parts / container part types.
- **Message-ID / In-Reply-To / References**: email unique id / parent id / ancestor ids (threading).
- **Content-Transfer-Encoding**: base64 or quoted-printable encoding of an email part.
- **MinHash / SimHash**: techniques for detecting near-duplicate documents.
- **Boilerplate removal**: stripping navigation, ads and footers from HTML.
- **Unicode normalisation (NFC/NFKC)**: canonical character forms; NFKC also folds compatibility characters.
- **Metadata extraction**: deriving structured attributes (issuer, type, dates) from documents.
- **Structured output**: LLM response constrained to a JSON schema.
- **Pydantic model / validator**: Python schema class / custom rule on fields.
- **Grounding / evidence check**: verifying an extracted value's supporting quote exists in the source.
- **Entity resolution / entity linking**: matching records to one real-world entity / mapping text mentions to entities.
- **Blocking**: limiting candidate comparisons to records sharing a cheap key.
- **Golden record / survivorship**: the canonical merged record / rules for choosing its values.
- **Ticker / CUSIP / ISIN / SEDOL / LEI / FIGI**: listing symbol / US-Canada security id / global security id / UK security id / legal entity id / open instrument id.
- **Entity / security / listing**: the company / an instrument it issues / where that instrument trades.
- **Schema evolution / backward / forward compatibility**: changing structure safely / new reads old / old reads new.
- **Schema drift**: unannounced changes in incoming data structure.
- **Star schema / snowflake schema**: fact + denormalised dimensions / dimensions normalised further.
- **Fact table / dimension table / grain**: measures / descriptive attributes / what one fact row represents.
- **Surrogate key / natural key**: internal id / business identifier (ticker, ISIN).
- **Conformed dimension**: one dimension shared by many fact tables.
- **SCD Type 1 / 2 / 3**: overwrite / new row per change with validity dates / previous-value column.
- **Chunking / context header**: splitting text into retrieval units / document context prepended to each chunk.

**Quality and governance (9)**
- **Data quality dimensions**: accuracy, completeness, consistency, timeliness, validity, uniqueness.
- **Expectation / quality gate**: a declared data rule / a pipeline step that blocks publishing on failure.
- **Quarantine**: holding area for records or files that failed validation.
- **Reconciliation**: comparing counts/totals between source and target.
- **Great Expectations / Pandera / Deequ / dbt tests / Soda**: data validation frameworks.
- **Data contract**: enforced, versioned agreement on schema, meaning, quality, SLA and ownership.
- **Data lineage (table / column level)**: record of data flow between datasets / between columns.
- **OpenLineage / Marquez**: open lineage event standard / its reference backend.
- **Facet**: extensible metadata attached to OpenLineage events.
- **Impact analysis / root-cause analysis**: what breaks downstream / where a bad value came from.
- **Technical / business / operational metadata**: schema and location / definitions and owners / freshness and quality.
- **Data catalog**: searchable inventory of datasets with metadata.
- **PII / quasi-identifier**: personal data / attributes that re-identify in combination.
- **Redaction / masking / tokenisation / pseudonymisation**: remove / partially hide / replace with vault-mapped token / replace identifiers consistently.
- **HMAC**: keyed hash; one-way and not reversible by guessing without the key.
- **Macie / Comprehend PII / Presidio**: AWS S3 sensitive-data discovery / AWS text PII detection / open-source PII detection.
- **Data minimisation**: collecting only the data you need.

---

## 0. Your 60-second framing

If they ask "How comfortable are you with large-scale data?", be honest and structured:

> "My strongest area is LLM systems: RAG, multi-agent workflows, and FastAPI services on AWS. Underneath all of that is data work: getting documents in, cleaning them, extracting metadata, chunking, embedding, and indexing them, and keeping that pipeline idempotent so I can rerun it safely. For tabular data I use SQL and Pandas or Polars every day `[your example]`. For data bigger than one machine I know the Spark model well: partitions, shuffles, skew, broadcast joins. I pick the smallest tool that fits. Often DuckDB or Polars on Parquet is enough, and I go to Spark on EMR or Glue only when the data or the parallelism really needs it."

That answer shows three things interviewers look for: honesty, the right mental model, and good judgement about cost.

---

## 1. SQL for interviews

### 1.1 Schema used in this file

Every SQL example uses this small FactSet-style schema (PostgreSQL syntax unless stated otherwise).

```sql
CREATE TABLE securities (
    security_id   BIGINT PRIMARY KEY,
    ticker        TEXT NOT NULL,
    name          TEXT NOT NULL,
    exchange      TEXT NOT NULL,        -- 'NASDAQ', 'NYSE', 'LSE', ...
    sector        TEXT,
    cik           TEXT                  -- SEC Central Index Key (US filers only)
);

CREATE TABLE prices (
    security_id   BIGINT NOT NULL REFERENCES securities(security_id),
    trade_date    DATE   NOT NULL,
    open          NUMERIC(18,6),
    high          NUMERIC(18,6),
    low           NUMERIC(18,6),
    close         NUMERIC(18,6),
    volume        BIGINT,
    PRIMARY KEY (security_id, trade_date)
);

CREATE TABLE fundamentals (            -- one row per company, period and metric
    security_id        BIGINT NOT NULL,
    fiscal_period_end  DATE   NOT NULL,   -- e.g. 2025-12-31
    metric             TEXT   NOT NULL,   -- 'revenue', 'net_income', 'eps'
    value              NUMERIC(24,6),
    report_date        DATE   NOT NULL,   -- when the market first learned it
    PRIMARY KEY (security_id, fiscal_period_end, metric, report_date)
);

CREATE TABLE estimates (               -- analyst estimates
    security_id    BIGINT NOT NULL,
    analyst_id     BIGINT NOT NULL,
    fiscal_period  TEXT   NOT NULL,       -- 'FY2026', '2026Q1'
    metric         TEXT   NOT NULL,
    estimate_value NUMERIC(24,6),
    estimate_date  DATE   NOT NULL
);

CREATE TABLE filings (
    filing_id     BIGINT PRIMARY KEY,
    cik           TEXT NOT NULL,
    form_type     TEXT NOT NULL,          -- '10-K', '10-Q', '8-K'
    filed_at      TIMESTAMPTZ NOT NULL,
    accession_no  TEXT UNIQUE NOT NULL
);
```

Note the `report_date` on fundamentals. Finance data is **point-in-time**: the Q4 revenue of a company is only "known" after the company reports it. Using a number before it was public is called **look-ahead bias**. Mentioning this on your own is a strong signal at FactSet.

### 1.2 Joins, GROUP BY, HAVING

**Definition.** A **join** combines rows from two tables by matching values in related columns (the join condition). **GROUP BY** collapses all rows that share the same key values into one summary row per group, computed with aggregate functions. **HAVING** filters those groups after aggregation, the same way WHERE filters rows before it.

**Drill-down.**

Key terms:
- **Join key / join predicate**: the column(s) and condition used to match rows, e.g. `p.security_id = s.security_id`.
- **Cardinality of a relationship**: how many rows on each side can match. 1:1 (security ↔ its current profile), 1:N (security → many daily prices), N:M (analysts ↔ securities they cover).
- **Aggregate function**: takes many values and returns one: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `percentile_cont`.
- **Semi-join**: "keep left rows that have at least one match", never duplicates the left row (`EXISTS`, `IN`).
- **Anti-join**: "keep left rows that have no match" (`NOT EXISTS`, `LEFT JOIN ... WHERE right.key IS NULL`).
- **LATERAL join**: the right-hand subquery can refer to columns of the current left row, like a for-each loop.

Join types:

| Join | Keeps | Unmatched rows | Typical FactSet use |
|---|---|---|---|
| INNER | only matching pairs | dropped | prices with their security details |
| LEFT OUTER | all left rows | right columns NULL | every security, even ones with no price today |
| RIGHT OUTER | all right rows | left columns NULL | rarely used; rewrite as LEFT |
| FULL OUTER | all rows from both | NULL on the missing side | reconcile two vendors' price files |
| CROSS | every combination (m × n rows) | n/a | securities × calendar dates to build a complete grid |
| SELF | a table joined to itself | depends | compare a company's quarter with its prior quarter |
| SEMI (`EXISTS`) | left rows with ≥1 match, once | dropped | securities that filed an 8-K this week |
| ANTI (`NOT EXISTS`) | left rows with no match | kept | securities missing today's price |
| LATERAL | per left row, the subquery's rows | depends (`LEFT JOIN LATERAL ... ON TRUE` keeps) | latest EPS known on each trade date |

**Logical order of evaluation.** SQL is written SELECT-first but evaluated in this order. Knowing it explains most "why doesn't this work?" questions:

```
1 FROM / JOIN  →  2 WHERE  →  3 GROUP BY  →  4 aggregates  →  5 HAVING
→  6 window functions  →  7 SELECT (aliases created)  →  8 DISTINCT  →  9 ORDER BY  →  10 LIMIT/OFFSET
```

So: you can't use a SELECT alias in WHERE (it doesn't exist yet), you can't use a window function in WHERE (windows run at step 6), and you can use aggregates in HAVING but not in WHERE.

**When to use what.** Use a semi-join (`EXISTS`) when you only need to know *whether* a match exists, because a plain join would duplicate the left row once per match. Use GROUP BY when you want one row per group; use a window function (1.3) when you want to keep every row and add a group-level value.

**Advantages and limitations.** Joins let you keep data normalised (each fact stored once) and combine it at query time. The cost is that large joins are the most expensive operation in any engine (they need hashing, sorting or, in distributed systems, a shuffle), and a wrong join condition silently produces wrong totals rather than an error.

**Theoretical example.** Two tiny tables:

```
securities                 prices (trade_date = 2026-11-20)
security_id | ticker       security_id | volume
1           | AAA          1           | 100
2           | BBB          1           | 120   <- duplicate row from a bad load
3           | CCC          2           | 50
```

- INNER JOIN → 3 rows (AAA 100, AAA 120, BBB 50). CCC disappears.
- LEFT JOIN → 4 rows (AAA 100, AAA 120, BBB 50, CCC NULL). CCC appears with NULL volume.
- Anti-join (NOT EXISTS) → 1 row: CCC, the security missing a price.
- Semi-join (EXISTS) → 2 rows: AAA once (not twice), BBB.
- `GROUP BY ticker` with `SUM(volume)` → AAA 220, BBB 50. **The duplicate row inflated AAA**: the query is "correct", the data is not. This is why uniqueness checks matter (section 9).

Fan-out: if AAA also has 2 rows in `estimates`, then `prices JOIN estimates` gives 2 × 2 = 4 rows for AAA, and `SUM(volume)` becomes 440. Fix: aggregate each table to one row per security first, then join.

**Analogy.** A teacher has a class list (securities) and an exam-score sheet (prices). INNER JOIN: only students on both sheets. LEFT JOIN: every student, blank score if absent. GROUP BY class: one line per class with the average. HAVING: "only classes whose average is above 70".

```sql
-- Average daily volume per exchange in 2026, only exchanges with > 1,000 listed securities
SELECT s.exchange,
       COUNT(DISTINCT s.security_id) AS n_securities,
       AVG(p.volume)                 AS avg_volume
FROM   securities s
JOIN   prices p ON p.security_id = s.security_id
WHERE  p.trade_date >= DATE '2026-01-01'          -- row filter (before grouping)
GROUP  BY s.exchange
HAVING COUNT(DISTINCT s.security_id) > 1000;      -- group filter (after grouping)

-- Anti-join: securities with NO price row on a given day (missing data check)
SELECT s.security_id, s.ticker
FROM   securities s
WHERE  NOT EXISTS (
         SELECT 1 FROM prices p
         WHERE  p.security_id = s.security_id
         AND    p.trade_date  = DATE '2026-11-20');
```

**Common traps / misconceptions**
- Putting a filter on the right table in `WHERE` after a LEFT JOIN turns it back into an INNER JOIN. Put it in the `ON` clause instead.
- `NOT IN (subquery)` returns nothing if the subquery has a single NULL. Use `NOT EXISTS`.
- **Join fan-out**: joining prices (many per security) to estimates (many per security) multiplies rows, so your SUM is inflated. Aggregate each side first, then join.
- `COUNT(*)` counts rows; `COUNT(col)` skips NULLs; `COUNT(DISTINCT col)` is expensive at scale.
- `AVG` of integers in some databases does integer division (SQL Server). Cast if needed.

### 1.3 Window functions

**Definition.** A **window function** computes a value for each row from a set of related rows, its *window*, defined by an `OVER (PARTITION BY ... ORDER BY ... frame)` clause. Unlike GROUP BY, it does not collapse rows: every input row stays in the output with the computed value added.

**Drill-down.**

Anatomy:

```
func(args) OVER ( PARTITION BY <group cols>   ORDER BY <sort cols>   <frame> )
```

- **Partition**: the subset of rows that belong together (all rows of one security). The window never crosses a partition boundary. No PARTITION BY = the whole result is one partition.
- **Ordering**: the sort order inside each partition (by trade_date). Required for ranking, LAG/LEAD and running totals.
- **Frame**: the slice of the partition, relative to the current row, that the function looks at.
  - `ROWS`: counts physical rows. `ROWS BETWEEN 19 PRECEDING AND CURRENT ROW` = exactly 20 rows.
  - `RANGE`: uses the ORDER BY *value*. Rows with equal values (ties) are treated as one block; with an interval it means "values within X of the current one".
  - `GROUPS`: counts groups of tied values (Postgres 11+, not everywhere).
  - Bounds: `UNBOUNDED PRECEDING`, `n PRECEDING`, `CURRENT ROW`, `n FOLLOWING`, `UNBOUNDED FOLLOWING`.
  - **Default frame**: with ORDER BY and no frame, `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (a running total, tie-inclusive). Without ORDER BY, the whole partition.

Function families:

| Family | Functions | Frame used? | FactSet example |
|---|---|---|---|
| Ranking | `ROW_NUMBER` (1,2,3, no ties), `RANK` (1,1,3), `DENSE_RANK` (1,1,2), `NTILE(n)` | no | latest price per security; deciles of returns |
| Offset / value | `LAG(x,n)`, `LEAD(x,n)`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE` | LAG/LEAD no; FIRST/LAST yes | daily return; month's opening price |
| Aggregate | `SUM`, `AVG`, `MIN`, `MAX`, `COUNT` with OVER | yes | 20-day moving average, YTD volume, running peak |
| Distribution | `PERCENT_RANK`, `CUME_DIST` | no | percentile of today's volume vs history |

**How it works internally (step by step).**
1. The engine evaluates FROM/WHERE/GROUP BY first (windows run after them).
2. It groups rows by the PARTITION BY key (sort or hash). In a distributed engine like Spark, this is a **shuffle**.
3. It sorts each partition by the ORDER BY key.
4. It walks the sorted rows once, keeping the current frame. For running and sliding sums it adds the new row and subtracts the row that left the frame, so the cost is roughly linear after the sort. (Functions like a moving median can't be updated incrementally and are much more expensive.)

**Window function vs alternatives.**

| | GROUP BY | Window function | Self-join / correlated subquery |
|---|---|---|---|
| Output rows | one per group | one per input row | one per input row |
| Can see neighbouring rows? | no | yes (LAG, frames) | yes, but awkward |
| Typical cost | hash/sort once | sort once per window spec | often quadratic or many lookups |
| Use for | totals per group | moving averages, ranks, returns, dedupe | engines without window support |

**When not to use.** Very wide frames over huge partitions with non-incremental functions; many different window specs in one query (each different PARTITION/ORDER can mean another sort, so reuse a named `WINDOW`).

**Theoretical example: 3-day moving average, step by step.** One security, five days:

```
row | trade_date | close | frame rows (ROWS 2 PRECEDING..CURRENT) | AVG   | COUNT
1   | Nov 17     | 10    | {10}                                  | 10.0  | 1  -> partial, report NULL
2   | Nov 18     | 12    | {10,12}                               | 11.0  | 2  -> partial, report NULL
3   | Nov 19     | 11    | {10,12,11}                            | 11.0  | 3
4   | Nov 20     | 14    | {12,11,14}  (10 left the frame)       | 12.33 | 3
5   | Nov 21     | 13    | {11,14,13}                            | 12.67 | 3
```

LAG at a partition boundary: if the next row belongs to a different security, `LAG(close)` returns NULL for its first row, not the previous security's close. That's what PARTITION BY protects you from.

ROWS vs RANGE with ties: suppose a bad load left two rows for Nov 20 (14 and 15). A running `SUM` with the default RANGE frame gives **both** Nov 20 rows the same total (it includes both tied rows), while ROWS gives them different totals. Same data, different answers. Always state the frame explicitly.

**Analogy.** Runners in a race. GROUP BY says "average time per age group". A window function writes next to each runner "your rank in your age group" and "how far behind the runner ahead of you you were", without removing anyone from the list.

```sql
-- 20-day moving average, daily return, running total of volume, rank
SELECT security_id,
       trade_date,
       close,
       AVG(close) OVER w20                                   AS ma_20,
       COUNT(*)   OVER w20                                   AS n_in_window,
       close / LAG(close) OVER w - 1                         AS daily_return,
       SUM(volume) OVER (PARTITION BY security_id,
                                      date_trunc('year', trade_date)
                         ORDER BY trade_date
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS ytd_volume,
       ROW_NUMBER() OVER (PARTITION BY security_id ORDER BY trade_date DESC) AS rn_latest
FROM   prices
WINDOW w   AS (PARTITION BY security_id ORDER BY trade_date),
       w20 AS (PARTITION BY security_id ORDER BY trade_date
               ROWS BETWEEN 19 PRECEDING AND CURRENT ROW);
```

**Common traps / misconceptions**
- **`ROWS` vs `RANGE`.** With `ORDER BY` and no frame, the default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, which treats ties (same date) as one block. For moving averages always write `ROWS BETWEEN ...` explicitly.
- `ROWS 19 PRECEDING` means "20 *rows*", not "20 *calendar days*". If a security has missing days, the 20 rows can cover 30 days. That is usually what you want for "20 trading days". If you want calendar days, Postgres supports `RANGE BETWEEN INTERVAL '27 days' PRECEDING AND CURRENT ROW` (verify on your engine).
- The first 19 rows have a partial window. Return NULL when `n_in_window < 20`, otherwise you publish a "20-day" average built from 3 days.
- `LAST_VALUE` with the default frame returns the current row, not the last row of the partition. You need `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.
- You cannot use a window function in `WHERE`. Wrap it in a CTE/subquery, then filter (or use `QUALIFY` in Snowflake/DuckDB/Databricks/BigQuery).

### 1.4 CTEs

**Definition.** A **Common Table Expression (CTE)** is a named, temporary result set defined with `WITH name AS (...)` at the start of a statement and visible only inside that statement. A **recursive CTE** refers to itself, so it can iterate over hierarchical or graph-shaped data.

**Drill-down.**
- **Non-recursive CTE**: a named sub-query. Used to break a long query into readable steps.
- **Recursive CTE** has three parts:
  - **Anchor member**: the starting rows (the ultimate parent company).
  - **Recursive member**: a query that joins the table to the CTE's *previous iteration* (find children of the rows found last time).
  - **Termination**: recursion stops when an iteration returns no new rows (or hits your depth limit).
  - They're combined with `UNION ALL` (keep duplicates, faster) or `UNION` (removes duplicates, which also stops some cycles).
- **Materialised vs inlined**: an inlined CTE is merged into the main query and optimised with it; a materialised CTE is computed once and stored like a temporary table. Postgres 12+ inlines single-use, side-effect-free CTEs by default; `MATERIALIZED` / `NOT MATERIALIZED` overrides.

| | CTE | Subquery | Temp table | View |
|---|---|---|---|---|
| Lifetime | one statement | one statement | session | permanent |
| Named / reusable in the query | yes | no | yes | yes |
| Can be indexed | no | no | yes | no (unless materialised view) |
| Recursion | yes | no | no | via recursive view |
| Best for | readable multi-step logic, hierarchies | short one-off filters | big intermediate results reused many times | shared logic across many queries |

**When to use / not.** Use CTEs for clarity and recursion. If an intermediate result is large and reused by several later queries, a temp table (which you can index and ANALYZE) is often faster. In some warehouses a CTE referenced twice is computed twice, so check the plan.

**Theoretical example: recursive CTE iteration by iteration.** Ownership data:

```
entity_id | parent_id | name
1001      | NULL      | Parent Holdings
1002      | 1001      | Sub A
1003      | 1001      | Sub B
1004      | 1002      | Sub A-1
```

- Iteration 0 (anchor): {1001 Parent Holdings, depth 0}
- Iteration 1: rows whose parent is in {1001} → {1002 Sub A, 1003 Sub B}, depth 1
- Iteration 2: parents in {1002, 1003} → {1004 Sub A-1}, depth 2
- Iteration 3: parents in {1004} → nothing → stop.

Result: 4 rows, the full tree. If bad data said 1001's parent is 1004 (a cycle), it would loop forever, which is why the depth limit is there.

**Analogy.** Naming the steps of a recipe ("make the sauce", "boil the pasta", "combine") instead of writing one giant paragraph. A recursive CTE is a family tree: start with the grandparent, then find their children, then those children's children, until no one new is found.

```sql
WITH daily AS (
    SELECT security_id, trade_date,
           close / LAG(close) OVER (PARTITION BY security_id ORDER BY trade_date) - 1 AS ret
    FROM prices
),
big_moves AS (
    SELECT * FROM daily WHERE abs(ret) > 0.10
)
SELECT s.ticker, b.trade_date, round(b.ret * 100, 2) AS pct_move
FROM   big_moves b JOIN securities s USING (security_id)
ORDER  BY abs(b.ret) DESC
LIMIT  20;
```

**Recursive CTE** walks a hierarchy, for example a corporate ownership tree (parent company → subsidiaries):

```sql
WITH RECURSIVE tree AS (
    SELECT entity_id, parent_id, name, 0 AS depth
    FROM entities WHERE entity_id = 1001          -- start at the ultimate parent
    UNION ALL
    SELECT e.entity_id, e.parent_id, e.name, t.depth + 1
    FROM entities e JOIN tree t ON e.parent_id = t.entity_id
    WHERE t.depth < 20                            -- safety limit against cycles
)
SELECT * FROM tree;
```

**Common traps / misconceptions**
- In Postgres 12+, a CTE that is used once is usually inlined (optimised like a subquery). Before 12 it was always materialised, which blocked optimisations. You can force either with `MATERIALIZED` / `NOT MATERIALIZED`.
- Recursive CTEs without a depth limit or cycle check can loop forever on bad data.

### 1.5 Indexes and EXPLAIN

**Definition.** An **index** is an auxiliary data structure, most often a B-tree, that maps column values to row locations so the database can find matching rows without scanning the whole table. **EXPLAIN** shows the execution plan the query optimizer chose; **EXPLAIN ANALYZE** also runs the query and reports actual row counts and timings for each step.

**Drill-down.**

Key terms:
- **Heap**: in Postgres, the table's actual rows stored in 8 KB pages in no particular order.
- **B-tree**: a balanced tree of pages. **Root and internal pages** hold key ranges and pointers; **leaf pages** hold the sorted keys plus row pointers (TIDs) and are linked left-to-right, so range scans just walk the leaves. Lookup cost grows with tree depth, which is only about 3 to 5 levels even for hundreds of millions of rows.
- **Selectivity**: the fraction of rows a predicate matches. Indexes win for highly selective predicates (a few percent of rows or less); for low selectivity a sequential scan is cheaper because it reads pages in order.
- **Cost-based optimizer**: estimates the cost of alternative plans using **statistics** (row counts, distinct values, most-common values, histograms, collected by `ANALYZE`) and picks the cheapest.
- **Composite index**: an index on several columns, sorted by the first, then the second. The **leftmost-prefix rule**: it serves predicates on (a), (a, b), (a, b, c), but not efficiently on (b) alone.
- **Covering index**: contains every column the query needs (`INCLUDE`), enabling an **index-only scan**.
- **Partial index**: indexes only rows matching a WHERE clause.
- **Expression index**: indexes the result of an expression, like `lower(ticker)`.
- **Clustered vs non-clustered**: in a clustered index (MySQL InnoDB primary key, SQL Server clustered index) the table rows themselves are stored in index order. Postgres tables are heaps; all indexes are secondary, and `CLUSTER` reorders the table once but isn't maintained.

Index types (Postgres):

| Type | Structure | Supports | Use for |
|---|---|---|---|
| B-tree (default) | balanced sorted tree | `=`, `<`, `>`, BETWEEN, ORDER BY, prefix LIKE | ids, dates, tickers |
| Hash | hash table | `=` only | rarely needed |
| GIN | inverted index (value → list of rows) | arrays, JSONB containment, full-text | tags, JSON metadata, document search |
| GiST | generalized search tree | ranges, geometry, nearest-neighbour | time ranges, geo |
| BRIN | min/max per block range | ranges on naturally ordered data | append-only price/time tables (tiny index) |
| HNSW / IVFFlat (pgvector) | graph / clustered lists | approximate nearest-neighbour | embeddings |

**When an index helps / hurts.**
- Helps: selective filters, joins on indexed keys (nested loop with index lookups), ORDER BY ... LIMIT that matches the index order.
- Doesn't help: low-selectivity filters ("all rows where exchange = 'NYSE'"), small tables, functions applied to the column, leading wildcards.
- Hurts: write-heavy tables, because every INSERT/UPDATE must update every index (write amplification) and indexes take disk and memory.

**Theoretical example: why an index is faster (illustrative numbers).** Suppose `prices` has 500 million rows, about 100 rows per 8 KB page, so about 5 million pages.
- Query: one security's 2026 prices (about 220 rows).
- **Seq scan**: read all 5,000,000 pages and check every row. Mostly sequential I/O, but huge.
- **Index scan on (security_id, trade_date)**: descend about 4 B-tree levels (4 page reads), walk a few leaf pages to collect 220 row pointers, then fetch the heap pages. If that security's rows are scattered, up to 220 random page reads; if the table is physically ordered by security, maybe 3. Either way, hundreds of pages instead of millions.
- Now change the query to "all NYSE rows in 2026" (say 20% of the table): the index would produce 100 million pointers and random reads; a seq scan (or a bitmap scan, or a partition scan) is cheaper. The optimizer makes this choice using its statistics, which is why stale statistics cause bad plans.

**Analogy.** An index is the index at the back of a textbook: look up "dividends", go straight to page 212 instead of reading 600 pages. But each time the author adds a page, the index must be updated, which is why indexes speed up reads and slow down writes. And if you want "every page that mentions a number", the index is useless: just read the book.

```sql
-- Composite index: column order matters. Equality column first, range column second.
CREATE INDEX idx_prices_sec_date ON prices (security_id, trade_date);

-- Covering index: includes close so the query never visits the table (index-only scan)
CREATE INDEX idx_prices_sec_date_cov ON prices (security_id, trade_date) INCLUDE (close);

-- BRIN index: tiny index for huge append-only tables where data is physically in date order
CREATE INDEX idx_prices_date_brin ON prices USING brin (trade_date);

-- Partial index: only index what you query
CREATE INDEX idx_filings_10k ON filings (cik, filed_at) WHERE form_type = '10-K';

EXPLAIN (ANALYZE, BUFFERS)
SELECT trade_date, close
FROM   prices
WHERE  security_id = 4242 AND trade_date >= DATE '2026-01-01';
```

How to read a plan (Postgres):
- **Seq Scan**: reads the whole table. Fine for small tables or when you need most rows; bad for a needle in a haystack.
- **Index Scan / Index Only Scan**: uses the index. Index Only Scan doesn't touch the table (needs a covering index and a recently vacuumed table).
- **Bitmap Heap Scan**: collects matching row locations from the index, then reads table pages in order. Good for medium selectivity.
- **Nested Loop**: for each outer row, look up inner rows. Great when the outer side is small and the inner side is indexed.
- **Hash Join**: build a hash table from the smaller side, probe it with the bigger side. Good for big unsorted joins.
- **Merge Join**: both sides sorted on the join key, walk them together.
- Compare **estimated rows vs actual rows**. A big mismatch means stale statistics; run `ANALYZE prices;`.

**Common traps / misconceptions**
- A composite index on `(security_id, trade_date)` helps `WHERE security_id = ?` and `WHERE security_id = ? AND trade_date > ?`, but not `WHERE trade_date > ?` alone (leftmost-prefix rule; Postgres can sometimes still use it but inefficiently).
- Wrapping the column in a function kills the index: `WHERE date(filed_at) = '2026-11-20'` cannot use an index on `filed_at`. Write a range: `filed_at >= '2026-11-20' AND filed_at < '2026-11-21'`, or create an expression index.
- `LIKE '%apple%'` cannot use a B-tree. Use a trigram (`pg_trgm`) GIN index or full-text search.
- Too many indexes slow down every insert. A nightly load of millions of rows is often faster if you drop non-essential indexes, load, then rebuild.

### 1.6 Keyset pagination

**Definition.** **Keyset pagination** (seek pagination) fetches the next page by filtering on the sort key of the last row already returned, `WHERE key < :last_key ORDER BY key LIMIT n`, instead of skipping rows with `OFFSET`.

**Drill-down.**
- **OFFSET pagination**: `ORDER BY ... LIMIT 50 OFFSET 100000`. The database must produce and discard 100,000 rows. Cost grows with page number: O(offset + limit).
- **Keyset pagination**: with an index matching the ORDER BY, the database seeks directly to the last key and reads the next 50. Cost is O(log n + limit), the same for page 1 and page 10,000.
- **Cursor token**: the last row's sort values, sent to the client (usually base64-encoded and opaque) and sent back to fetch the next page.
- **Tie-breaker**: the sort key must be unique. `filed_at` alone is not (two filings can share a timestamp), so sort by `(filed_at, filing_id)`.
- **Row-value comparison**: `(a, b) < (x, y)` means `a < x OR (a = x AND b < y)`, which the index on `(a, b)` can serve directly.

| | OFFSET | Keyset | Server-side cursor (`DECLARE CURSOR`) |
|---|---|---|---|
| Deep page cost | grows linearly | constant | constant |
| Jump to page N | yes | no (only next/previous) | no |
| Stable when rows are inserted | no (rows shift: duplicates/skips) | yes | yes (snapshot) |
| Stateless across HTTP requests | yes | yes | no (holds a connection/transaction) |
| Use for | small tables, admin UIs | APIs, infinite scroll, large exports | one long-running batch export |

**Theoretical example.** 1 million filings, 50 per page.
- Page 10,000 with OFFSET: the database reads 500,000 rows and returns 50. Page 1 read 50. Latency grows page after page.
- Page 10,000 with keyset: one index descent (about 4 page reads) plus 50 rows. Same as page 1.
- Stability: a user is on page 2 (rows 51 to 100). A new 8-K is filed and becomes row 1. With OFFSET, page 3 now starts at what used to be row 100, so the user sees row 100 twice. With keyset, page 3 starts strictly after the last row seen, so no duplicates.

**Analogy.** OFFSET is counting books from the start of the shelf every time you want the next 50. Keyset is leaving a bookmark and continuing from it.

```sql
-- Page 1
SELECT filing_id, filed_at, form_type
FROM   filings
ORDER  BY filed_at DESC, filing_id DESC
LIMIT  50;

-- Next page: pass the last (filed_at, filing_id) seen as the cursor
SELECT filing_id, filed_at, form_type
FROM   filings
WHERE  (filed_at, filing_id) < (:last_filed_at, :last_filing_id)   -- row-value comparison
ORDER  BY filed_at DESC, filing_id DESC
LIMIT  50;
-- Needs: CREATE INDEX ON filings (filed_at DESC, filing_id DESC);
```

**Common traps / misconceptions:** the sort key must be unique (add the id as a tie-breaker, or you skip or repeat rows); you can't jump to "page 37" directly; encode the cursor as an opaque token in your API (base64 of the values) so clients don't depend on it.

### 1.7 Upserts (MERGE / ON CONFLICT)

**Definition.** An **upsert** inserts a row if its key does not exist and updates the existing row if it does, as one atomic statement. In PostgreSQL it is `INSERT ... ON CONFLICT`; in standard SQL (and Snowflake, Spark/Delta, Iceberg, SQL Server, Oracle, Postgres 15+) it is `MERGE`, which can also delete rows.

**Drill-down.**
- **Conflict target**: the columns of a unique index or primary key that decide "already exists", e.g. `(security_id, trade_date)`. Without a unique constraint, ON CONFLICT has nothing to detect.
- **EXCLUDED**: in Postgres, the pseudo-row holding the values you tried to insert.
- **DO NOTHING vs DO UPDATE**: ignore the new row, or overwrite selected columns.
- **MERGE clauses**: `WHEN MATCHED [AND cond] THEN UPDATE/DELETE`, `WHEN NOT MATCHED THEN INSERT`, and in some engines `WHEN NOT MATCHED BY SOURCE` (target rows missing from the source, e.g. to delete them; Postgres added it in 17, verify).
- **Idempotency**: upserting the same batch twice leaves the table in the same state. This is why upserts are the backbone of re-runnable pipelines (section 2.3).
- **In lakehouse tables** (Delta/Iceberg/Hudi), MERGE rewrites the affected data files (copy-on-write) or writes delete files plus new files (merge-on-read). It's much heavier than a row update in Postgres, so you limit it to the affected partitions.

| Approach | How | Pros | Cons |
|---|---|---|---|
| `INSERT ... ON CONFLICT` | row-level, uses unique index | atomic, concurrency-safe, simple | Postgres-specific; batch must not contain duplicate keys |
| `MERGE` | set-based source vs target | standard, can delete, very flexible | more complex; concurrency semantics vary by engine |
| Delete + insert (by key or by partition) | delete the day's rows, insert the new ones, in one transaction | easy to reason about; great for "replace the whole day" | needs a transaction; heavy if the slice is large |
| Insert-overwrite partition | replace a whole partition/folder | natural in data lakes | coarse-grained; atomic only with a table format |

**Theoretical example.**

```
target before                     batch
(4242, 2026-11-20, close 191.0)   (4242, 2026-11-20, close 191.9)   <- correction
                                  (5151, 2026-11-20, close  50.0)   <- new row
```

- Run 1 with upsert → target = {(4242, 191.9), (5151, 50.0)}: one update, one insert.
- Run 2 (a retry) with the same batch → still {(4242, 191.9), (5151, 50.0)}. Nothing changed. **Idempotent.**
- Same batch with plain INSERT → run 1 fails on the duplicate 4242 key (if there's a PK) or, worse, creates a second 4242 row (if there isn't). Run 2 adds more duplicates.
- If the batch itself contained 4242 twice (191.9 and 192.0), Postgres raises "ON CONFLICT DO UPDATE command cannot affect row a second time". Dedupe the batch first: decide which version wins (latest `loaded_at`).

**Analogy.** A contact list on your phone: saving a contact with an existing number updates that contact instead of creating a duplicate.

```sql
-- PostgreSQL: INSERT ... ON CONFLICT (needs a unique constraint / PK on the conflict columns)
INSERT INTO prices (security_id, trade_date, open, high, low, close, volume)
VALUES (4242, DATE '2026-11-20', 190.1, 192.5, 189.7, 191.9, 51234567)
ON CONFLICT (security_id, trade_date)
DO UPDATE SET open = EXCLUDED.open, high = EXCLUDED.high, low = EXCLUDED.low,
              close = EXCLUDED.close, volume = EXCLUDED.volume
WHERE prices.close IS DISTINCT FROM EXCLUDED.close           -- skip no-op updates
   OR prices.volume IS DISTINCT FROM EXCLUDED.volume;

-- Standard SQL MERGE (Postgres 15+, Snowflake, SQL Server, Oracle, Spark/Delta, Iceberg)
MERGE INTO prices AS t
USING staging_prices AS s
ON  t.security_id = s.security_id AND t.trade_date = s.trade_date
WHEN MATCHED AND t.close IS DISTINCT FROM s.close THEN
     UPDATE SET close = s.close, volume = s.volume
WHEN NOT MATCHED THEN
     INSERT (security_id, trade_date, open, high, low, close, volume)
     VALUES (s.security_id, s.trade_date, s.open, s.high, s.low, s.close, s.volume);
```

**Bulk pattern for big loads:** `COPY` the file into an unlogged staging table → validate → one `INSERT ... ON CONFLICT` or `MERGE` from staging into the target, all in one transaction.

**Common traps / misconceptions**
- If the source batch has two rows with the same key, Postgres `ON CONFLICT` fails ("command cannot affect row a second time") and MERGE fails or behaves non-deterministically depending on the engine. Deduplicate the staging data first (ROW_NUMBER, keep the latest).
- In Postgres, `MERGE` does not by itself protect against concurrent inserts of the same key the way `ON CONFLICT` does; under concurrency you can still get unique violations (verify for your version). For concurrent single-row upserts prefer `ON CONFLICT`.

### 1.8 Transactions and isolation

**Definition.** A **transaction** is a sequence of database operations executed as one logical unit that satisfies **ACID**. The **isolation level** defines which effects of other, concurrently running transactions a transaction is allowed to see.

**Drill-down.**

ACID, one line each:
- **Atomicity**: all statements commit or none do. Implemented with a write-ahead log (WAL) and rollback.
- **Consistency**: a transaction moves the database from one valid state to another; constraints (PK, FK, CHECK) hold at commit.
- **Isolation**: concurrent transactions don't interfere beyond what the isolation level allows.
- **Durability**: once committed, the change survives a crash (it's in the WAL on disk).

How Postgres provides isolation: **MVCC (multi-version concurrency control)**. An UPDATE doesn't overwrite a row; it writes a new version and marks the old one as expired. Each transaction reads from a **snapshot**: the set of versions committed when the snapshot was taken. So readers never block writers and writers never block readers. Old versions are cleaned up later by **VACUUM**. Writers updating the *same* row still take a row lock and wait for each other.

Anomalies (what can go wrong):
- **Dirty read**: seeing another transaction's uncommitted change.
- **Non-repeatable read**: reading the same row twice and getting different values because someone committed in between.
- **Phantom read**: running the same range query twice and new rows appear.
- **Lost update**: two transactions read the same value, both write, one write is silently lost.
- **Write skew**: two transactions each read overlapping data, make decisions, and write *different* rows, together breaking a rule neither broke alone (only Serializable prevents it).

| Level | Dirty read | Non-repeatable read | Phantom read | Notes |
|---|---|---|---|---|
| Read Uncommitted | possible (not in Postgres) | possible | possible | Postgres treats it as Read Committed |
| **Read Committed** | no | possible | possible | **Postgres default**; each *statement* gets a fresh snapshot |
| Repeatable Read | no | no | possible in the SQL standard; **not in Postgres** | MySQL InnoDB default; in Postgres it's snapshot isolation for the whole transaction |
| Serializable | no | no | no | Postgres uses Serializable Snapshot Isolation (SSI): may abort with a serialization error, so the app must retry |

Pessimistic vs optimistic concurrency:

| | Pessimistic | Optimistic |
|---|---|---|
| How | lock first (`SELECT ... FOR UPDATE`) | no lock; check a `version` column at write time (`UPDATE ... WHERE version = :v`) |
| Good when | conflicts are frequent | conflicts are rare |
| Cost | waiting, possible deadlocks | retries when a conflict happens |

**When to use stronger isolation.** Use Read Committed plus atomic statements for most work. Use Serializable (with retries) when correctness depends on reading several rows and acting on them, like "allocate the next filing sequence number" or "only one active job per dataset".

**Theoretical example: lost update timeline.** A `job_counts` row has `processed = 10`. Two workers each processed 1 document.

```
time | Worker T1                          | Worker T2
t1   | BEGIN; SELECT processed  -> 10     |
t2   |                                    | BEGIN; SELECT processed -> 10
t3   | UPDATE SET processed = 11; COMMIT  |
t4   |                                    | UPDATE SET processed = 11; COMMIT
```

Final value 11, should be 12. One update was lost. Fixes: `UPDATE job_counts SET processed = processed + 1` (atomic, the database re-reads the latest value under the row lock), `SELECT ... FOR UPDATE` at t1 (T2 waits), or optimistic locking (T2's `WHERE version = 7` matches 0 rows, so it retries).

**Analogy.** A bank transfer: take money from A, give it to B. Atomicity: both or neither. Isolation: whether someone checking balances mid-transfer can see the money "in flight". MVCC: everyone reads from a photo of the ledger taken when they started, while the clerk keeps writing new pages.

```python
# Python + psycopg 3: one transaction, retry on serialization failure
import psycopg
from psycopg import errors

def load_batch(conn_str: str, rows: list[tuple]) -> None:
    for attempt in range(3):
        try:
            with psycopg.connect(conn_str) as conn:
                conn.isolation_level = psycopg.IsolationLevel.SERIALIZABLE
                with conn.transaction(), conn.cursor() as cur:
                    cur.executemany(
                        """INSERT INTO prices (security_id, trade_date, close, volume)
                           VALUES (%s, %s, %s, %s)
                           ON CONFLICT (security_id, trade_date)
                           DO UPDATE SET close = EXCLUDED.close, volume = EXCLUDED.volume""",
                        rows)
            return
        except errors.SerializationFailure:
            continue          # safe to retry because the statement is idempotent
    raise RuntimeError("gave up after 3 attempts")
```

**Common traps / misconceptions:** long transactions hold locks and, in Postgres, block VACUUM, so tables bloat; never wait on an HTTP or LLM call inside an open transaction.

### 1.9 OLTP vs OLAP, partitioned tables

**Definition.** **OLTP** (online transaction processing) systems handle many short, concurrent transactions that each read or write a few rows. **OLAP** (online analytical processing) systems run fewer, complex queries that scan and aggregate large amounts of historical data. **Table partitioning** splits one logical table into physical child tables by a partition key, so queries and maintenance touch only the relevant pieces.

**Drill-down.**

Storage layout, the root of the difference:
- **Row-oriented** storage keeps all columns of a row together on disk. Reading or updating one whole row is cheap. Reading one column across a billion rows means reading every column too.
- **Column-oriented** storage keeps each column together. Scanning one column is cheap and compresses very well (similar values side by side), but updating one row touches many places.

Data modelling:
- **Normalisation (3NF)**: each fact stored once, many narrow tables joined by keys. Good for OLTP: no update anomalies.
- **Denormalisation / star schema**: a central **fact table** (prices, trades) surrounded by **dimension tables** (security, date, exchange), sometimes flattened further into wide tables. Good for OLAP: fewer joins, faster scans (section 8.9).

| | OLTP | OLAP |
|---|---|---|
| Typical systems | Postgres, MySQL, Aurora, DynamoDB | Redshift, Snowflake, BigQuery, Athena, ClickHouse, DuckDB |
| Storage | row-oriented | column-oriented |
| Query shape | point lookups, small updates | scans, aggregations, big joins |
| Schema | normalised (3NF) | star schema, wide tables |
| Concurrency | thousands of small transactions | fewer, heavier queries |
| Freshness | real time | minutes to a day (batch loads) |
| FactSet example | client watchlists, alert settings, entitlements | 20 years of prices, fundamentals research |

Partitioning:
- **Range partitioning**: by ranges of a value, usually date (one partition per month).
- **List partitioning**: by explicit values (one per exchange or region).
- **Hash partitioning**: by hash of a key, to spread load evenly (by security_id into 16 buckets).
- **Partition pruning**: the planner (or executor, at run time for parameters) skips partitions whose range can't match the WHERE clause.
- **Partitioning vs indexing vs sharding**: an index helps find rows *inside* a table; partitioning splits a table *inside one database*; sharding splits data across *multiple database servers*.

**When to partition.** Large tables (tens of GB and up) with a column that most queries filter on and that also drives retention (date). Not for small tables, and not on columns that queries rarely filter by.

**Advantages:** pruning, instant retention (`DROP` a partition instead of a huge `DELETE` that bloats the table), smaller per-partition indexes, maintenance one partition at a time. **Limitations:** queries without the key scan all partitions, thousands of partitions slow planning, unique constraints must include the partition key.

**Theoretical example.**

Row vs column layout for three price rows:

```
Row store (pages hold whole rows):
  [4242|2026-11-20|191.9|51M] [5151|2026-11-20|50.0|3M] [7777|2026-11-20|12.3|9M]

Column store (each column stored together):
  security_id: [4242, 5151, 7777]
  trade_date : [2026-11-20, 2026-11-20, 2026-11-20]   <- compresses to "x3"
  close      : [191.9, 50.0, 12.3]
  volume     : [51M, 3M, 9M]
```

`SELECT AVG(close)` reads one quarter of the bytes in the column store (and even less after compression), but the whole table in the row store.

Pruning: `prices_p` has 120 monthly partitions (10 years). `WHERE trade_date BETWEEN '2026-11-01' AND '2026-11-30'` touches 1 partition out of 120. `WHERE security_id = 4242` with no date filter touches all 120.

**Analogy.** OLTP is a supermarket checkout: many quick, small transactions. OLAP is head office analysing a year of receipts. Partitioning is filing receipts in one folder per month: to find November's, you open one folder.

```sql
CREATE TABLE prices_p (
    security_id BIGINT NOT NULL,
    trade_date  DATE   NOT NULL,
    close       NUMERIC(18,6),
    volume      BIGINT,
    PRIMARY KEY (security_id, trade_date)        -- PK must include the partition key
) PARTITION BY RANGE (trade_date);

CREATE TABLE prices_2026_11 PARTITION OF prices_p
    FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');

-- Retention: instant, no table bloat
ALTER TABLE prices_p DETACH PARTITION prices_2016_01;
DROP TABLE prices_2016_01;
```

**Common traps / misconceptions:** queries that don't filter on the partition key scan every partition; thousands of tiny partitions slow planning; unique constraints must include the partition key.

### 1.10 SQL practice problems (16)

Practise writing these by hand before looking at the answer.

**P1. Latest close for every security.**
```sql
-- Portable version
SELECT security_id, trade_date, close
FROM (SELECT p.*, ROW_NUMBER() OVER (PARTITION BY security_id ORDER BY trade_date DESC) AS rn
      FROM prices p) x
WHERE rn = 1;

-- Postgres shortcut
SELECT DISTINCT ON (security_id) security_id, trade_date, close
FROM prices ORDER BY security_id, trade_date DESC;
```
Follow-up they may ask: "It's slow on 500M rows." Answer: an index on `(security_id, trade_date DESC)` plus a `LATERAL ... LIMIT 1` per security, or maintain a small `latest_prices` table updated by the daily load.

**P2. 20-day moving average, NULL until 20 rows exist.**
```sql
SELECT security_id, trade_date, close,
       CASE WHEN COUNT(*) OVER w = 20 THEN AVG(close) OVER w END AS ma_20
FROM prices
WINDOW w AS (PARTITION BY security_id ORDER BY trade_date
             ROWS BETWEEN 19 PRECEDING AND CURRENT ROW);
```

**P3. Daily return and 1-day log return.**
```sql
SELECT security_id, trade_date,
       close / NULLIF(LAG(close) OVER w, 0) - 1      AS simple_ret,
       ln(close / NULLIF(LAG(close) OVER w, 0))      AS log_ret
FROM prices
WINDOW w AS (PARTITION BY security_id ORDER BY trade_date);
```
(Real systems use *adjusted* close so splits and dividends don't create fake -50% days. Mention it.)

**P4. Top 3 securities by volume per exchange on a given day.**
```sql
WITH ranked AS (
  SELECT s.exchange, s.ticker, p.volume,
         ROW_NUMBER() OVER (PARTITION BY s.exchange ORDER BY p.volume DESC) AS rn
  FROM prices p JOIN securities s USING (security_id)
  WHERE p.trade_date = DATE '2026-11-20')
SELECT exchange, ticker, volume FROM ranked WHERE rn <= 3 ORDER BY exchange, rn;
```

**P5. Securities missing a price on the latest trading day.**
```sql
WITH last_day AS (SELECT MAX(trade_date) AS d FROM prices)
SELECT s.security_id, s.ticker
FROM securities s CROSS JOIN last_day
WHERE NOT EXISTS (SELECT 1 FROM prices p
                  WHERE p.security_id = s.security_id AND p.trade_date = last_day.d);
```

**P6. Find gaps of more than 5 calendar days between consecutive prices (stale data check).**
```sql
SELECT security_id, prev_date, trade_date, trade_date - prev_date AS gap_days
FROM (SELECT security_id, trade_date,
             LAG(trade_date) OVER (PARTITION BY security_id ORDER BY trade_date) AS prev_date
      FROM prices) x
WHERE trade_date - prev_date > 5;
```

**P7. Year-to-date running volume.**
```sql
SELECT security_id, trade_date, volume,
       SUM(volume) OVER (PARTITION BY security_id, EXTRACT(YEAR FROM trade_date)
                         ORDER BY trade_date
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS ytd_volume
FROM prices;
```

**P8. Year-over-year revenue growth using the latest restated value per period.**
```sql
WITH latest AS (                      -- keep the most recent version of each period
  SELECT DISTINCT ON (security_id, fiscal_period_end)
         security_id, fiscal_period_end, value AS revenue
  FROM fundamentals
  WHERE metric = 'revenue'
  ORDER BY security_id, fiscal_period_end, report_date DESC)
SELECT security_id, fiscal_period_end, revenue,
       revenue / NULLIF(LAG(revenue, 4) OVER (PARTITION BY security_id
                                             ORDER BY fiscal_period_end), 0) - 1 AS yoy
FROM latest;              -- LAG(…, 4) assumes quarterly rows with no missing quarters
```
Mention the trap: `LAG(4)` silently compares the wrong quarters if one is missing. Safer: self-join on `fiscal_period_end = prior.fiscal_period_end + INTERVAL '1 year'` (careful with fiscal year-ends that move).

**P9. Point-in-time join: for each price row, the latest EPS that was public on that date.** (This is the classic finance question.)
```sql
SELECT p.security_id, p.trade_date, p.close, f.value AS eps_known, f.report_date
FROM prices p
LEFT JOIN LATERAL (
    SELECT value, report_date
    FROM fundamentals f
    WHERE f.security_id = p.security_id
      AND f.metric = 'eps'
      AND f.report_date <= p.trade_date            -- only what was known then
    ORDER BY f.report_date DESC
    LIMIT 1) f ON TRUE
WHERE p.trade_date >= DATE '2026-01-01';
```
In Pandas this is `pd.merge_asof`, in Polars `join_asof`, in DuckDB `ASOF JOIN`.

**P10. Consensus estimate: average of each analyst's latest estimate.**
```sql
WITH latest_per_analyst AS (
  SELECT DISTINCT ON (security_id, fiscal_period, metric, analyst_id)
         security_id, fiscal_period, metric, analyst_id, estimate_value
  FROM estimates
  WHERE estimate_date <= DATE '2026-11-20'
  ORDER BY security_id, fiscal_period, metric, analyst_id, estimate_date DESC)
SELECT security_id, fiscal_period, metric,
       AVG(estimate_value) AS consensus_mean,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY estimate_value) AS consensus_median,
       COUNT(*) AS n_analysts
FROM latest_per_analyst
GROUP BY security_id, fiscal_period, metric
HAVING COUNT(*) >= 3;
```
Trap: averaging *all* estimates counts an analyst who revised five times five times.

**P11. Find and delete duplicate price rows, keeping one.** (Assume a staging table without a PK.)
```sql
-- Find
SELECT security_id, trade_date, COUNT(*) FROM staging_prices
GROUP BY security_id, trade_date HAVING COUNT(*) > 1;

-- Delete all but the most recently loaded copy
DELETE FROM staging_prices sp
USING (SELECT ctid, ROW_NUMBER() OVER (PARTITION BY security_id, trade_date
                                       ORDER BY loaded_at DESC) AS rn
       FROM staging_prices) d
WHERE sp.ctid = d.ctid AND d.rn > 1;      -- ctid is Postgres' physical row id
```

**P12. Percentage of securities per sector that moved more than 5% on a day, only sectors with at least 50 securities.**
```sql
WITH r AS (
  SELECT s.sector, p.security_id,
         p.close / NULLIF(LAG(p.close) OVER (PARTITION BY p.security_id ORDER BY p.trade_date),0) - 1 AS ret,
         p.trade_date
  FROM prices p JOIN securities s USING (security_id)
  WHERE p.trade_date BETWEEN DATE '2026-11-19' AND DATE '2026-11-20')
SELECT sector,
       COUNT(*) AS n,
       ROUND(100.0 * AVG(CASE WHEN abs(ret) > 0.05 THEN 1 ELSE 0 END), 2) AS pct_big_movers
FROM r
WHERE trade_date = DATE '2026-11-20'
GROUP BY sector
HAVING COUNT(*) >= 50
ORDER BY pct_big_movers DESC;
```
Trap: you must compute `LAG` *before* filtering to one day, otherwise the previous row is not in the result set. That's why the window is inside the CTE with a 2-day range (and a holiday would break even that; a robust version uses a wider range).

**P13. Longest streak of consecutive up-days per security (gaps-and-islands).**
```sql
WITH d AS (
  SELECT security_id, trade_date,
         CASE WHEN close > LAG(close) OVER (PARTITION BY security_id ORDER BY trade_date)
              THEN 1 ELSE 0 END AS up
  FROM prices),
g AS (
  SELECT *,
         ROW_NUMBER() OVER (PARTITION BY security_id ORDER BY trade_date)
       - ROW_NUMBER() OVER (PARTITION BY security_id, up ORDER BY trade_date) AS grp
  FROM d)
SELECT security_id, MAX(streak) AS longest_up_streak
FROM (SELECT security_id, grp, COUNT(*) AS streak FROM g WHERE up = 1
      GROUP BY security_id, grp) s
GROUP BY security_id;
```
Why it works: inside one run of consecutive up-days, both row numbers grow by 1 each row, so their difference stays constant and labels the island.

**P14. Maximum drawdown per security (largest fall from a previous peak).**
```sql
WITH peaks AS (
  SELECT security_id, trade_date, close,
         MAX(close) OVER (PARTITION BY security_id ORDER BY trade_date
                          ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_peak
  FROM prices)
SELECT security_id, MIN(close / running_peak - 1) AS max_drawdown
FROM peaks GROUP BY security_id;
```

**P15. Idempotent daily load from staging (dedupe + upsert in one statement).**
```sql
INSERT INTO prices (security_id, trade_date, open, high, low, close, volume)
SELECT DISTINCT ON (security_id, trade_date)
       security_id, trade_date, open, high, low, close, volume
FROM staging_prices
WHERE trade_date = :run_date
ORDER BY security_id, trade_date, loaded_at DESC
ON CONFLICT (security_id, trade_date) DO UPDATE
SET open = EXCLUDED.open, high = EXCLUDED.high, low = EXCLUDED.low,
    close = EXCLUDED.close, volume = EXCLUDED.volume;
```

**P16. Second most recent 10-K per company, and the days between the two.**
```sql
WITH k AS (
  SELECT cik, filed_at,
         ROW_NUMBER() OVER (PARTITION BY cik ORDER BY filed_at DESC) AS rn,
         LEAD(filed_at) OVER (PARTITION BY cik ORDER BY filed_at DESC) AS prior_filed_at
  FROM filings WHERE form_type IN ('10-K', '10-K/A'))
SELECT cik, filed_at AS latest_10k,
       prior_filed_at, filed_at::date - prior_filed_at::date AS days_between
FROM k WHERE rn = 1;
```
Follow-up: should `10-K/A` (amendments) count? Usually no for "annual cadence", so filter it out. Asking that question in the interview is a good look.

### 1.11 SQL Q&A

#### Basic

**Q1. What is the difference between WHERE and HAVING?**
WHERE filters individual rows before grouping; HAVING filters groups after aggregation. So `WHERE volume > 0` removes bad rows first, and `HAVING COUNT(*) > 1000` keeps only exchanges with many rows. Rule of thumb: if the condition doesn't need an aggregate, put it in WHERE, because filtering early means less data to group.

**Q2. Explain INNER, LEFT and FULL OUTER joins with an example.**
An inner join keeps only rows that match on both sides; a left join keeps every row from the left side and fills NULLs when there's no match; a full outer join keeps everything from both sides. Example: `securities LEFT JOIN prices` on a date gives every security, with NULL close for those that didn't trade, which is exactly how I'd find missing data.

**Q3. What is a window function and how is it different from GROUP BY?**
A window function calculates across related rows but keeps every row, while GROUP BY collapses each group into one row. For example `AVG(close) OVER (PARTITION BY security_id ORDER BY trade_date ROWS BETWEEN 19 PRECEDING AND CURRENT ROW)` puts a 20-day moving average next to each daily price.

**Q4. ROW_NUMBER vs RANK vs DENSE_RANK?**
They differ only on ties. ROW_NUMBER gives 1,2,3 even for ties (arbitrary order unless you add a tie-breaker), RANK gives 1,1,3, DENSE_RANK gives 1,1,2. I use ROW_NUMBER for deduplication ("keep the latest row"), and RANK or DENSE_RANK for leaderboards.

**Q5. What is a CTE and why use one?**
A CTE is a named sub-query defined with WITH that you can use later in the same statement. It makes multi-step logic readable and testable step by step, and a recursive CTE can walk hierarchies like parent and subsidiary companies. In modern Postgres a CTE that's referenced once is inlined, so it usually costs nothing extra.

**Q6. What does an index do, and what does it cost?**
An index is a sorted structure that lets the database find rows without scanning the whole table. The cost is extra storage and slower writes, because every insert or update also updates every index. So for a table loaded once a night and read all day, indexes are worth it; for a write-heavy staging table, keep them minimal.

**Q7. What is ACID?**
ACID is the set of guarantees a transaction gives: Atomicity (all or nothing), Consistency (constraints hold before and after), Isolation (concurrent transactions don't see each other's partial work beyond the isolation level), and Durability (committed data survives a crash). Postgres implements atomicity and durability with the write-ahead log, and isolation with MVCC snapshots.

**Q8. What is the difference between UNION and UNION ALL?**
UNION ALL simply appends the two result sets; UNION also removes duplicate rows, which needs a sort or hash over the whole result. So UNION ALL is faster and is the right default when duplicates are impossible or wanted. I use UNION only when I really need distinct rows.

**Q9. What is a semi-join and an anti-join?**
A semi-join returns rows from the left table that have at least one match on the right, without duplicating them, written with EXISTS or IN. An anti-join returns left rows with no match, written with NOT EXISTS. Example: "securities with an 8-K this week" is a semi-join; "securities with no price today" is an anti-join.

**Q10. What is normalisation, and when do you denormalise?**
Normalisation means storing each fact once in narrow related tables, which avoids update anomalies and suits OLTP. Denormalisation means duplicating data into wider tables or a star schema to avoid joins, which suits analytical reads. So a security's name lives once in the OLTP securities table, but an analytics table might repeat sector and exchange on every price row.

**Q11. Clustered vs non-clustered index?**
In a clustered index the table's rows are physically stored in index order, so there can only be one; a non-clustered (secondary) index is a separate structure pointing to the rows. MySQL InnoDB clusters by primary key and SQL Server lets you choose; Postgres tables are heaps, so all indexes are secondary, and `CLUSTER` only reorders the table once.

#### Intermediate

**Q12. How would you calculate a 20-day moving average of close price per security?**
Use AVG as a window function partitioned by security, ordered by date, with an explicit ROWS frame of 19 preceding rows plus the current row. I also return NULL until 20 rows exist, so early values aren't misleading. (Write P2.) I'd mention that rows means trading days, not calendar days, and that I'd use adjusted close so splits don't distort it.

**Q13. Why is OFFSET pagination slow and what do you use instead?**
OFFSET makes the database read and discard all the skipped rows, so page 10,000 is much slower than page 1. I use keyset pagination: order by a unique key like `(filed_at, filing_id)` and ask for rows after the last one seen, which is an index seek and constant time per page. Results also stay stable if new rows arrive while someone is paging.

**Q14. How do you make a load idempotent in SQL?**
Give the target a natural unique key and write with an upsert, so running the same batch twice gives the same final state. In Postgres that's `INSERT ... ON CONFLICT (security_id, trade_date) DO UPDATE`; in a warehouse or lakehouse it's `MERGE`. Another pattern is "delete the partition for that date, then insert it again" inside one transaction. Either way I dedupe the source batch first.

**Q15. How do you read EXPLAIN ANALYZE output?**
I look for where the time goes and whether estimates match reality. Specifically: the node with the biggest actual time, sequential scans on big tables where I expected an index, and estimated row counts that are far from actual counts, which means stale statistics or correlated columns. Then I fix by adding the right index, rewriting a non-sargable predicate, or running ANALYZE.

**Q16. What isolation level does Postgres use by default and what can go wrong?**
Read Committed: each statement sees data committed before that statement began. The classic problem is the lost update: two jobs read the same row, both change it, and one change is lost. I fix it with an atomic UPDATE, `SELECT ... FOR UPDATE`, a version column for optimistic locking, or Serializable isolation with retries.

**Q17. What is the logical order in which a SQL query is evaluated?**
FROM and JOIN first, then WHERE, GROUP BY, aggregates, HAVING, window functions, SELECT, DISTINCT, ORDER BY, and finally LIMIT. This explains common errors: you can't reference a SELECT alias in WHERE because it doesn't exist yet, and you can't filter on a window function in WHERE because windows are computed after it. The fix is a CTE or subquery, or QUALIFY where supported.

**Q18. What is MVCC?**
Multi-version concurrency control keeps several versions of a row so each transaction reads a consistent snapshot without locking readers. An update writes a new version and marks the old one expired, and VACUUM later removes versions no one can see. The practical consequences are that readers don't block writers, heavy updates create bloat, and long-running transactions stop VACUUM from cleaning up.

**Q19. ROWS vs RANGE in a window frame?**
ROWS counts physical rows, so `ROWS 19 PRECEDING` is exactly 20 rows; RANGE works on the ORDER BY value, so tied rows are treated together and an interval like `RANGE INTERVAL '28 days' PRECEDING` means calendar time. The default frame with ORDER BY is RANGE UNBOUNDED PRECEDING to CURRENT ROW, which gives surprising results with duplicate dates, so I always write the frame explicitly.

#### Advanced

**Q20. What is a point-in-time join and why does it matter at FactSet?**
A point-in-time join attaches to each event the latest value that was actually known at that moment, for example the EPS that had been reported on or before each trade date. If you join on fiscal period instead, a backtest "knows" earnings weeks before they were published, which is look-ahead bias and makes strategies look far better than they are. In SQL I use a LATERAL subquery with `report_date <= trade_date ORDER BY report_date DESC LIMIT 1`; in Pandas `merge_asof`; in DuckDB `ASOF JOIN`.

**Q21. When would you partition a table, and what are the risks?**
I partition a big table by the column most queries filter on and the one I use for retention, usually date. Benefits: partition pruning, fast drops of old data, smaller indexes per partition, and parallel maintenance. Risks: queries without the partition key scan everything, too many small partitions slow the planner, and unique keys must include the partition key. For prices, monthly partitions are a sensible default; daily would create thousands of partitions for little gain.

**Q22. OLTP vs OLAP: where would FactSet's price history live, and where would a user's watchlist live?**
The watchlist is OLTP: small, frequent, single-row reads and writes, so Postgres or DynamoDB. Price history for analytics is OLAP: big scans and aggregations across years and securities, so a columnar store like Redshift, Snowflake, or Parquet on S3 queried by Athena or DuckDB. Often both exist: an OLTP copy of recent data for APIs and a columnar copy for research.

#### Scenario

**Q23. "This query used to take 2 seconds and now takes 3 minutes. Nothing in the code changed." What do you do?**
First I'd assume the data or the plan changed, not the code. I'd run EXPLAIN ANALYZE and compare to the old plan if I have it. Common causes: the table grew and stats are stale so the planner switched from an index scan to a seq scan or to a bad nested loop (fix: ANALYZE); table bloat from heavy updates (fix: VACUUM, or check for long-running transactions blocking it); lock contention from a concurrent load (check `pg_stat_activity` and `pg_locks`); or a parameter value with very different selectivity. I'd fix the cause, then add monitoring on query latency so we see the next regression early.

**Q24. "Your daily price load inserted duplicate rows." How do you fix it now and prevent it?**
Now: find the duplicates with GROUP BY HAVING COUNT > 1, delete all but the latest copy with ROW_NUMBER, inside a transaction, after taking a backup or snapshot. Prevent: add a primary key or unique constraint on `(security_id, trade_date)` so the database refuses duplicates, change the load to dedupe plus upsert, and add a data-quality check on uniqueness that fails the pipeline before publishing. The root cause is usually a retry that re-inserted a batch, so the real fix is idempotent writes.

---

## 2. Pipelines: ETL/ELT, batch/streaming, idempotency, backfills, orchestration

### 2.1 ETL vs ELT

**Definition.** **ETL** (Extract, Transform, Load) cleans and reshapes data in a separate processing engine *before* loading it into the target store. **ELT** (Extract, Load, Transform) loads raw data into the target (warehouse or lakehouse) first and transforms it there, usually with SQL.

**Drill-down.**
- **Extract**: read from a source: database, API (SEC EDGAR), SFTP vendor files, S3 drops, message queues. Full extract or incremental (2.4).
- **Transform**: parse, type-cast, clean, deduplicate, join reference data, map identifiers, aggregate, compute features. For documents: parse PDF/HTML, OCR, chunk, embed.
- **Load**: write to the target: a table, a Parquet folder, a search or vector index.
- **Staging area**: a temporary landing zone where raw extracts sit before transformation.
- **Medallion architecture** (common lakehouse layering):
  - **Bronze**: raw, immutable, exactly as received, plus ingestion metadata. Your safety net for replays.
  - **Silver**: cleaned, typed, deduplicated, with conformed identifiers (one security id).
  - **Gold**: business-level, query-ready tables: daily consensus, factor features, document chunks ready for retrieval.
- **Variants**: **EtLT** (light cleanup like PII masking on the way in, heavy transforms later), **reverse ETL** (push warehouse results back into operational tools), **zero-ETL** (managed replication, e.g. Aurora to Redshift, verify supported sources).

| | ETL | ELT |
|---|---|---|
| Where transforms run | separate engine (Python, Spark, Glue) | inside the warehouse/lakehouse (SQL, dbt, Spark SQL) |
| Raw data kept? | often not | yes, can re-transform later |
| Schema | schema-on-write (validated before load) | often schema-on-read for the raw layer |
| Good when | sensitive data must be cleaned/masked first; heavy non-SQL work (PDF parsing, OCR, embeddings) | elastic warehouse compute; analysts own transforms in SQL |
| Limitations | rigid; a logic change means re-extracting | raw layer costs storage; governance needed for raw sensitive data |

**Theoretical example.** A vendor sends a daily fundamentals CSV with a bug: revenue is in thousands for some companies and in units for others.
- **ETL without raw retention**: the transform step multiplied by 1,000 using the wrong rule for 3 months. To fix it, you must ask the vendor to resend 3 months of files.
- **ELT / medallion**: bronze still has every original file. You fix the rule in the silver transform and rebuild silver and gold for those 3 months from bronze. No vendor involvement, and you can prove what changed.

**Analogy.** ETL is washing and chopping vegetables at the farm before shipping. ELT is shipping them whole to a big kitchen with powerful equipment, and keeping some raw in the fridge in case you want a different recipe later.

**Common traps / misconceptions:** "ELT means no transformation logic in Python" (wrong: parsing documents is still code); keeping raw data forever without retention or access control (bronze may contain PII); letting gold tables read directly from bronze, skipping the cleaning layer.

**What to say:** "For unstructured data like filings, it's really ETL, because parsing PDFs and creating embeddings is Python work. For tabular data I prefer ELT with a medallion layout: **bronze** (raw, immutable, exactly as received), **silver** (cleaned, typed, deduplicated, conformed ids), **gold** (business-level tables like daily consensus or features). Keeping bronze means I can always rebuild silver and gold when logic changes."

### 2.2 Batch vs streaming

**Definition.** **Batch processing** runs a computation over a bounded, finite set of data, usually on a schedule. **Stream processing** runs continuously over an unbounded sequence of events, producing results incrementally within seconds of the events arriving.

**Drill-down.**
- **Bounded vs unbounded data**: a day's price file has an end; a news feed never does.
- **Event time**: when something happened (trade timestamp). **Processing time**: when the system handles it. They differ because of network delays, outages and replays.
- **Windowing** (how a stream is cut into finite pieces to aggregate):
  - **Tumbling**: fixed, non-overlapping (every 5 minutes: 10:00-10:05, 10:05-10:10).
  - **Sliding/hopping**: fixed size, overlapping (10-minute window every 1 minute).
  - **Session**: closes after a gap of inactivity (a burst of news about one company).
- **State**: what the stream processor remembers between events (running counts per company). Must survive failures.
- **Checkpoint**: periodic snapshot of state and input offsets, so the job resumes where it stopped after a crash.
- **Backpressure**: slowing intake when downstream can't keep up.
- **Micro-batch vs continuous**: Spark Structured Streaming typically runs small batches every few seconds; Flink processes event by event.
- **Lambda architecture**: a batch layer (accurate, slow) plus a speed layer (fast, approximate), merged at query time. **Kappa architecture**: one streaming pipeline, and reprocessing means replaying the log.

| | Batch | Streaming |
|---|---|---|
| Latency | minutes to hours | milliseconds to seconds |
| Complexity | low; easy to rerun | higher: state, ordering, late events, exactly-once |
| Failure recovery | rerun the batch | checkpoints + replay from offsets |
| Cost model | pay while the job runs | always-on compute |
| Tools | Spark, Glue, dbt, Airflow, Step Functions | Kafka / Amazon MSK, Kinesis, Flink (Amazon Managed Service for Apache Flink), Spark Structured Streaming |
| FactSet example | end-of-day prices, nightly fundamentals, re-embedding filings | real-time news and 8-K alerts, intraday ticks |

Middle ground: **micro-batch** and **event-driven batch** (an S3 upload triggers a Lambda or Step Function for that one file). For document ingestion, event-driven per file is the sweet spot.

**Theoretical example: counting news per company in 5-minute tumbling windows.**

```
event (event_time, company)     arrives at (processing time)
e1 10:01 AAPL                   10:01
e2 10:03 AAPL                   10:03
e3 10:04 MSFT                   10:04
e4 10:04 AAPL                   10:07   <- delayed 3 minutes
```

- Window 10:00-10:05 by **event time**: AAPL = 3, MSFT = 1. Correct.
- By **processing time**: AAPL = 2 in 10:00-10:05 and 1 in 10:05-10:10. Wrong attribution.
- A streaming engine with a 5-minute **watermark** (2.6) keeps the 10:00-10:05 window open until it has seen event times up to 10:10, so e4 is still counted correctly. A batch job at midnight would simply see all four events and get it right, at the cost of hours of latency.

**Analogy.** Batch is the postman delivering once a day. Streaming is a phone call.

**Common traps / misconceptions:** choosing streaming because it sounds modern when nobody needs second-level latency; aggregating by processing time; forgetting that a stream job runs (and costs) 24/7.

**What to say:** "I start with batch unless the business needs seconds of latency, because streaming costs more to build and operate. A news-alerting feature needs streaming; a research dataset refreshed nightly does not."

### 2.3 Idempotent pipelines

**Definition.** An operation is **idempotent** if applying it several times has the same effect as applying it once. An **idempotent pipeline** step produces the same final output, with no duplicates and no repeated side effects, whether it runs once or many times for the same input.

**Drill-down.**
- **Why it matters**: retries are guaranteed. Airflow retries failed tasks, Lambda retries async invocations, SQS redelivers messages, people rerun jobs by hand, backfills rerun history.
- **Deterministic**: same input → same output. Requires no dependence on "now", random ids, or unordered iteration.
- **Replayable**: you can re-feed old input (from bronze) and rebuild the output.
- **Side effect**: anything outside the output table: sending an email, charging an API quota, publishing an event. Side effects need their own guard (idempotency key, "already done" ledger).

Techniques:
1. **Deterministic outputs keyed by the input**: write to `s3://lake/silver/prices/trade_date=2026-11-20/` and **overwrite** that partition, rather than appending.
2. **Upsert/MERGE** on a natural key instead of plain INSERT (1.7).
3. **Deterministic ids**: id = hash of the natural key or content (`sha256(accession_no + ":" + chunk_index)`), never a random UUID generated at run time. Rewriting a chunk then replaces it.
4. **Parameterise by logical date**, not "now". The job for 2026-11-20 must produce the same output whether it runs on the 21st or a month later.
5. **Idempotency keys for side effects**, recorded in a table or DynamoDB with a conditional write.

| Write pattern | Rerun result | Idempotent? | Typical use |
|---|---|---|---|
| Append | duplicates | no | immutable event logs (with dedupe downstream) |
| Overwrite partition | same partition replaced | yes | daily batch tables in a lake |
| Upsert / MERGE on key | rows replaced by key | yes | dimension tables, corrections |
| Append + dedupe on read | duplicates stored, hidden in views | effectively | high-volume streams |
| Delete-then-insert in one transaction | slice replaced | yes | relational targets |

**Theoretical example.** The daily job for `run_date = 2026-11-20` produces 100,000 price rows. It runs three times (first attempt times out after writing, Airflow retries, then an engineer reruns it).

```
pattern               after run 1   after run 2   after run 3
append                100,000       200,000       300,000    <- counts tripled
overwrite partition   100,000       100,000       100,000
upsert on key         100,000       100,000       100,000
```

Same for chunk ids: with `uuid4()` each rerun of a 10-K creates a second set of 400 chunks in the vector index, so search returns the same paragraph twice. With `sha256(accession_no:chunk_index)` the rerun overwrites the same 400 ids.

**Analogy.** Pressing a lift button five times still calls the lift once. A non-idempotent pipeline is a vending machine that charges you each time you press.

```python
# Idempotent daily partition write with Polars + PyArrow to S3 (overwrite, not append)
import polars as pl
import pyarrow.dataset as ds

def write_prices_for_day(df: pl.DataFrame, run_date: str, root: str) -> None:
    day = df.filter(pl.col("trade_date") == pl.lit(run_date).str.to_date())
    day = day.unique(subset=["security_id", "trade_date"], keep="last")   # dedupe first
    ds.write_dataset(
        day.to_arrow(),
        base_dir=root,                       # e.g. "s3://lake/silver/prices"
        format="parquet",
        partitioning=["trade_date"],
        partitioning_flavor="hive",          # folders like trade_date=2026-11-20/
        existing_data_behavior="delete_matching",   # replace only this partition
    )
```

**Common traps / misconceptions:** `existing_data_behavior="delete_matching"` on plain S3 is not atomic (readers can see a half-written partition). Table formats (Iceberg/Delta) fix that with atomic commits, see section 6.

### 2.4 Incremental processing: watermarks and CDC

**Definition.** **Incremental processing** handles only data that is new or changed since the previous run, instead of recomputing everything. A **high-watermark** is the stored position (max timestamp, id or file) up to which data has been processed. **Change Data Capture (CDC)** captures every insert, update and delete from a source database, usually by reading its transaction log, and delivers them as a stream of change events.

**Drill-down.**
- **Full refresh**: reprocess everything each run. Simple, always correct, cost grows with history.
- **High-watermark extraction**: `WHERE updated_at > :last_watermark`, then save the new max **only after** the output commits. Variants: max sequence id, last S3 object key or modification time, Glue job bookmarks (verify behaviour for your source type).
- **Lookback / overlap window**: re-read a little before the watermark (e.g. 1 hour) to catch late commits. Safe only because writes are idempotent.
- **CDC types**:
  - **Log-based**: read the WAL (Postgres logical replication), binlog (MySQL) or redo log. Captures deletes, low load on the source. Tools: Debezium (into Kafka), AWS DMS.
  - **Trigger-based**: database triggers write changes to an audit table. Easy, but adds write load.
  - **Query-based**: polling with a watermark. Misses hard deletes and intermediate states.
- **A CDC event** typically contains: operation (`c` create, `u` update, `d` delete, `r` snapshot read in Debezium), the row `before` and `after`, the source position (LSN/offset) and a timestamp.
- **Initial snapshot + stream**: CDC tools first copy the whole table, then switch to the log from the exact position the snapshot was taken.
- **Applying CDC**: MERGE the events into the target in log order per key (last change wins); deletes become DELETEs or soft-delete flags.

| | Full refresh | High-watermark | CDC (log-based) |
|---|---|---|---|
| Captures deletes | yes (implicitly) | no | yes |
| Source load | high | medium (queries) | low (reads log) |
| Latency | batch | batch | near real time |
| Complexity | lowest | low | highest (connectors, ordering, schema changes) |
| Use for | small tables, reference data | append-heavy tables with reliable `updated_at` | operational DBs, replication, audit |

**Theoretical example: how a naive watermark loses a row.**

```
10:00:00  run 1 reads rows with updated_at <= 10:00:00, saves watermark = 10:00:00
          meanwhile transaction T started at 09:59:58, sets updated_at = 09:59:58,
          but only COMMITS at 10:00:03
10:15:00  run 2 reads updated_at > 10:00:00  -> T's row (09:59:58) is never read. Lost.
```

Fix: lookback window (run 2 reads `> 09:45:00`), and the upsert makes the overlap harmless. Or use CDC, which reads changes in commit order, so nothing is skipped.

**Analogy.** A watermark is a bookmark in a book. CDC is getting a text message every time someone edits the book, including when they tear a page out (delete).

```python
# Watermark pattern (pseudo-real code with psycopg)
def incremental_extract(conn, state_store):
    last = state_store.get("fundamentals_watermark", "1970-01-01T00:00:00Z")
    rows = conn.execute(
        """SELECT * FROM fundamentals_src
           WHERE updated_at > %s
           ORDER BY updated_at""", (last,)).fetchall()
    if rows:
        write_to_silver(rows)                         # idempotent upsert
        state_store.put("fundamentals_watermark",     # only after success
                        max(r["updated_at"] for r in rows).isoformat())
```

**Common traps / misconceptions (watermarks)**
- Rows updated in the same second as the watermark, or committed late by a long transaction, can be skipped. Use `>=` plus idempotent upsert, or subtract a small safety overlap ("lookback window", e.g. reprocess the last 1 hour). Overlap is safe *because* the writes are idempotent.
- Hard deletes are invisible to `updated_at` watermarks. That's a main reason to use CDC or soft-delete flags.
- Clock skew between servers. Prefer a database-generated sequence or commit timestamp.

### 2.5 Backfills: rerunning history safely

**Definition.** A **backfill** is running a pipeline for historical periods, to populate a new dataset, add a new column, or correct past output after a bug fix, without disturbing current production data.

**Drill-down.**
- **Logical date / data interval**: the period a run is *about* (trade date 2019-03-14), as opposed to when it *runs*. Backfills only work if every task uses the logical date.
- **Backfill vs rerun vs reprocess**: a rerun repeats a failed recent run; a backfill fills a range of past runs; a full reprocess rebuilds a whole table from bronze.
- **Partition-scoped work**: each run reads and writes only its own partition, so runs are independent and can run in parallel.
- **Blue/green (shadow) tables**: build the corrected history in a new table, version or branch, validate, then switch readers atomically (rename, view swap, Iceberg branch fast-forward, Delta table swap).
- **Concurrency control**: Airflow `max_active_runs`, task pools; Step Functions Map `MaxConcurrency`.
- **Reconciliation**: comparing old and new outputs per partition (counts, sums, distinct keys, sampled rows) to prove only the intended change happened.

Safe backfill checklist (say it as a list):
1. **Idempotent, partitioned by logical date**, so rerunning 2019-03-14 overwrites just that partition.
2. **Write to a new location or table version first**, validate, then switch readers. Never overwrite production blind.
3. **Throttle concurrency** so you don't overload sources or the cluster.
4. **Respect source limits**: SEC EDGAR asks for at most 10 requests per second with a descriptive User-Agent (verify the current fair-access policy).
5. **Reconcile** old vs new per partition.
6. **Downstream impact**: notify owners of dashboards, models and indexes; re-trigger downstream jobs in dependency order.
7. **Estimate cost first**: run one partition, measure, multiply.

**Theoretical example: a 30-day idempotent backfill.** A bug in the split-adjustment logic affected 2026-10-01 to 2026-10-30.

```
Step 1  Fix the code. Write output to prices_adj_v2 (shadow), not prices_adj.
Step 2  Run ONE day (2026-10-01). It takes 6 min on the cluster. 30 days x 6 min = 3 h sequentially;
        with max_active_runs = 5 -> about 36 min, within the source/cluster limits.
Step 3  Launch the 30 runs. Day 2026-10-17 fails (spot instance lost).
        Retry just that day: it overwrites only trade_date=2026-10-17 in v2. No duplicates,
        no other day touched. That is the idempotency payoff.
Step 4  Reconcile per day:
          trade_date  rows_v1  rows_v2  sum(close)_v1  sum(close)_v2  changed_rows
          2026-10-01  100,012  100,012  ...            ...            37  (the split stocks)
        Row counts equal, only securities with splits changed -> as expected.
Step 5  Swap: point the view prices_adj at v2 (atomic). Keep v1 for 7 days for rollback.
Step 6  Re-trigger downstream: features for those 30 days, then the model scores.
```

If a reviewer asks "what if you run the whole backfill twice?": the second run overwrites the same 30 partitions with identical data. Safe.

**Analogy.** Reprinting pages 40 to 70 of a book after fixing a typo: print the new pages separately, proofread them against the old ones, then swap them in, and tell anyone who photocopied those pages.

```bash
# Airflow 2.x CLI backfill (Airflow 3 replaced this with scheduler-managed backfills,
# triggered from the UI/API or `airflow backfill create` - verify exact syntax for your version)
airflow dags backfill prices_daily --start-date 2019-01-01 --end-date 2019-12-31
```

**Common traps / misconceptions:** tasks that call `datetime.now()` or "latest file" instead of the logical date (a backfill then processes today's data 30 times); unlimited parallel runs that DDoS your own database; overwriting production before validating; forgetting downstream consumers, so features and embeddings stay built on the old numbers.

### 2.6 Late-arriving data

**Definition.** **Late-arriving data** is data whose event time falls in a period that has already been processed, because it was delayed, corrected or resent. Handling it means deciding how long to wait for it, and how to update results that were already published.

**Drill-down.**
- **Event time vs processing time vs ingestion time**: when it happened, when you processed it, when it landed in your system. Store at least event time and `ingested_at`.
- **Lateness**: processing (or ingestion) time minus event time.
- **Streaming watermark** (different from the high-watermark of 2.4): the stream engine's running estimate "I've probably seen all events up to time T". With `withWatermark("event_time", "10 minutes")`, a window is finalised once the max event time seen is 10 minutes past the window's end; later events for that window are dropped or routed elsewhere.
- **Allowed lateness**: how late an event may be and still update a result.
- **Corrections and restatements**: in finance, late data is often a *new version* of an old fact: an exchange's corrected close, a 10-K/A amendment, a restated revenue figure.
- **Bitemporal data**: store **valid time** (when it was true in the world) and **transaction time** (when we recorded it). Then you can answer both "what was the revenue?" and "what did our database say the revenue was on 2026-03-01?" That second question is point-in-time data, and it's central at FactSet.

| Strategy | How | Good for | Cost |
|---|---|---|---|
| Sliding reprocessing window | every run also reprocesses the last N days | batch data with small, common delays | N× compute per run |
| Streaming watermark + allowed lateness | keep windows open for X minutes | real-time aggregates | state memory grows with X |
| Correction path | late events update results via MERGE in a separate job | rare, very late corrections | extra pipeline |
| Versioned / bitemporal storage | never overwrite; add a new version with `known_from` | audit, point-in-time, backtests | more storage, more complex queries |

**Theoretical example.**

Batch, 3-day sliding window:
```
Nov 20 run: processes Nov 18, 19, 20.  Close for AAA on Nov 20 = 10.00
Nov 21 09:00: exchange sends a correction: AAA Nov 20 close = 10.40
Nov 21 run: processes Nov 19, 20, 21 -> Nov 20 partition overwritten with 10.40. Fixed automatically.
A correction for Nov 10 arriving on Nov 21 is outside the window -> goes to the correction job.
```

Bitemporal row history for that price:
```
security | trade_date | close | known_from        | known_to
AAA      | 2026-11-20 | 10.00 | 2026-11-20 18:00  | 2026-11-21 09:00
AAA      | 2026-11-20 | 10.40 | 2026-11-21 09:00  | (open)
```
A backtest "as of Nov 20 evening" uses 10.00; today's view uses 10.40. Both are correct answers to different questions.

**Code (Spark Structured Streaming watermark).**

```python
from pyspark.sql import functions as F

counts = (news_stream                                   # readStream from Kafka/Kinesis
    .withWatermark("published_at", "10 minutes")        # accept events up to 10 min late
    .groupBy(F.window("published_at", "5 minutes"), "entity_id")
    .count())
```

**Analogy.** A teacher posts exam results but accepts re-marking requests for one week. After that, changes go through a formal appeal (the correction path), and the school keeps a record of both the original and the corrected mark.

**Common traps / misconceptions:** partitioning by ingestion date instead of event date (a late Nov 20 price lands in the Nov 21 partition); overwriting a corrected value with no history (breaks point-in-time reproducibility); setting a huge streaming watermark "to be safe" (state grows without bound).

### 2.7 Exactly-once vs at-least-once

**Definition.** **Delivery semantics** describe how many times a message can be processed when failures happen. **At-most-once**: each message is processed zero or one time (may be lost). **At-least-once**: one or more times (never lost, may be duplicated). **Exactly-once**: the message's effect on the output happens exactly one time.

**Drill-down.**
- **Acknowledgement (ack)**: the consumer telling the broker "done". SQS deletes the message; Kafka consumers **commit an offset**.
- **Where duplicates come from**: the consumer processes a message, then crashes *before* acking, so the broker redelivers. Or a producer retries a send whose first attempt actually succeeded.
- **Where losses come from**: acking *before* processing, then crashing.
- **Idempotent producer** (Kafka): the broker de-duplicates retried sends using producer id and sequence numbers.
- **Kafka transactions**: write output records and commit consumer offsets atomically; consumers with `isolation.level=read_committed` only see committed data. This gives exactly-once for Kafka-to-Kafka pipelines.
- **Checkpointing** (Spark Structured Streaming, Flink): state and source offsets are snapshotted; with a replayable source and an idempotent or transactional sink, results are exactly-once.
- **Effectively-once**: at-least-once delivery + idempotent processing or a dedupe ledger. This is what you can actually guarantee end to end.
- **Outbox pattern**: write the business change and the "event to publish" in the same database transaction, then a relay publishes the outbox. Avoids "DB updated but event lost".

| Semantics | How achieved | Risk | Example |
|---|---|---|---|
| At-most-once | ack before processing | data loss | metrics where a lost point is fine |
| At-least-once | ack after processing, retries | duplicates | SQS + Lambda default |
| Exactly-once (in-system) | Kafka transactions, Flink/Spark checkpoints + transactional sinks | only within those boundaries | Kafka → Flink → Kafka |
| Effectively-once (end to end) | at-least-once + idempotent writes / dedupe keys | needs a stable unique key | filing events → upsert into index |

**What to say:** "End-to-end exactly-once across arbitrary systems isn't really achievable. We build effectively-once: at-least-once delivery plus idempotent processing or deduplication by a key. Kafka transactions and Flink or Spark checkpoints give exactly-once inside their boundary, but the moment you call an external API you're back to idempotency keys."

**Theoretical example: crash timeline.** A consumer handles "new filing 0000320193-26-000106".

```
Order A (ack AFTER processing):    process -> [crash] -> redelivered -> process again -> ack
                                   = processed twice (at-least-once). Harmless if the write is an upsert.
Order B (ack BEFORE processing):   ack -> [crash] -> never redelivered
                                   = processed zero times (at-most-once). The filing is missing.
Order A + upsert keyed by accession_no + chunk_index:
                                   two runs write the same ids -> final state identical (effectively-once).
```

**Analogy.** At-least-once is a courier who keeps re-delivering until you sign, so you may get two copies. Effectively-once is you checking the order number and throwing away the duplicate.

```python
# Effectively-once consumer: SQS (at-least-once) + DynamoDB conditional write as a dedupe ledger
import boto3, hashlib, json
from botocore.exceptions import ClientError

ddb = boto3.client("dynamodb")

def handle(message_body: str) -> None:
    event = json.loads(message_body)
    key = hashlib.sha256(f"{event['accession_no']}:{event['version']}".encode()).hexdigest()
    try:
        ddb.put_item(
            TableName="processed_events",
            Item={"pk": {"S": key}},
            ConditionExpression="attribute_not_exists(pk)")   # fails if already seen
    except ClientError as e:
        if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
            return                                            # duplicate: skip safely
        raise
    process_filing(event)   # should itself be idempotent, in case we crash right here
```

**Common traps / misconceptions:** the crash window in that code: if `process_filing` crashes after the ledger write, the event is marked done but not processed. Better: write the ledger in the same transaction as the output, or mark "done" *after* processing and make processing idempotent. Say this; interviewers love candidates who see the crash window.

### 2.8 Orchestration: Airflow, Step Functions, Dagster, Prefect

**Definition.** **Workflow orchestration** is the automated scheduling, ordering, monitoring and retrying of the steps of a data pipeline, expressed as a dependency graph. An orchestrator **coordinates** work; the heavy processing runs elsewhere (Spark, Glue, ECS, Lambda).

**Drill-down.**

Core concepts (Airflow names, others are similar):
- **DAG** (directed acyclic graph): the pipeline definition: tasks plus dependencies, with no cycles.
- **Task**: one unit of work (run a Glue job, validate a table). **Operator**: a template for a task type. **Sensor**: a task that waits for a condition (file exists).
- **Scheduler**: decides which runs and tasks are due. **Executor**: how tasks are actually run (local, Celery, Kubernetes).
- **Logical date / data interval**: the period a run covers. **Catchup**: whether the scheduler creates runs for past intervals since `start_date`.
- **Retries, timeouts, SLAs/alerts**: failure handling.
- **XCom**: small metadata passed between tasks (an S3 path), not data itself.
- **Assets** (Airflow 3; called datasets in 2.x): data-aware scheduling, "run when this table is updated".

AWS Step Functions concepts: **state machine** (the workflow), **states** (Task, Choice, Parallel, Map, Wait), **Standard** (long-running, exactly-once state transitions, pay per transition) vs **Express** (high-volume, short, at-least-once, pay per duration), **Distributed Map** (fan out over many S3 objects with a concurrency limit).

Dagster: **software-defined assets** (you declare the tables/files and their upstream dependencies; runs are derived), first-class **partitions** and **backfills**. Prefect: **flows** and **tasks** as decorated Python functions, dynamic at run time.

| Tool | Model | Strengths | Watch out for |
|---|---|---|---|
| **Apache Airflow** (self-managed or Amazon MWAA) | DAGs of tasks in Python, scheduled by logical date | Huge ecosystem, standard in data teams, good backfills; Airflow 3 (2025) added DAG versioning, assets, a task SDK (verify details) | XCom is for small metadata; top-level DAG code is parsed often, keep it light |
| **AWS Step Functions** | State machines (Amazon States Language, JSON) | Serverless, native AWS integrations, Distributed Map for massive per-object fan-out; great for event-driven per-document pipelines | Awkward for calendar backfills; large JSON definitions; per-transition cost on Standard |
| **Dagster** | Software-defined assets | Asset lineage, partitions and backfills built in, strong local testing | Smaller ecosystem |
| **Prefect** | Python-native flows/tasks | Very low friction, dynamic workflows | Less asset-oriented |
| **Event-driven (S3 → EventBridge/SQS → Lambda)** | no central DAG | simplest for one-step reactions | hard to see end-to-end status, no backfill tool |

**When not to use an orchestrator:** a single scheduled Lambda (EventBridge Scheduler is enough); sub-second streaming (use a stream processor).

**Theoretical example: what the orchestrator buys you.** DAG `extract → transform → validate → publish`, scheduled 02:00 on weekdays, `retries=3`.

```
Run for 2026-11-20:
  extract   OK (4 min)
  transform FAILED (spot instance reclaimed) -> retry 1 after 5 min -> OK (18 min)
  validate  FAILED: null rate in close = 2.1% > 0.5% threshold -> run stops, alert sent
  publish   NOT RUN -> consumers keep yesterday's good data instead of bad data
Engineer fixes the source issue, clears 'transform' for 2026-11-20 -> transform, validate,
publish rerun for that logical date only. extract is not repeated.
```

Without an orchestrator, a cron script would have published the bad data or failed silently.

**Analogy.** The orchestrator is an air-traffic controller: it decides when each plane takes off and lands, reroutes on problems, and keeps a log, but it doesn't fly the planes.

```python
# Airflow (2.x/3.x TaskFlow style) daily pipeline, parameterised by logical date
from airflow.decorators import dag, task      # in Airflow 3 also available via airflow.sdk
import pendulum

@dag(schedule="0 2 * * 1-5", start_date=pendulum.datetime(2026, 1, 1, tz="UTC"),
     catchup=False, max_active_runs=4, default_args={"retries": 3})
def prices_daily():

    @task
    def extract(ds=None):                 # ds = logical date 'YYYY-MM-DD', injected by Airflow
        return f"s3://lake/bronze/prices/trade_date={ds}/"

    @task
    def transform(path: str, ds=None):
        # submit a Glue/EMR job or run Polars here; return only small metadata
        return f"s3://lake/silver/prices/trade_date={ds}/"

    @task
    def validate(path: str):
        ...                                # fail the run if row count / null checks fail

    validate(transform(extract()))

prices_daily()
```

**Common traps / misconceptions:** using `datetime.now()` inside a task instead of the logical date breaks backfills; passing DataFrames through XCom; one giant task that does everything (can't retry the failed part); no SLA/alerting.

**What to say when asked "which would you pick?":** "On AWS, for an event-driven document pipeline (a filing lands in S3 → parse → extract → embed → index), I'd use Step Functions with SQS buffering, because it's serverless and fans out per document. For calendar-based tabular pipelines with dependencies and backfills, Airflow on MWAA or Dagster. If the team already runs Airflow, I'd use Airflow; consistency beats novelty."

### 2.9 Pipelines Q&A

#### Basic

**Q25. What's the difference between ETL and ELT?**
In ETL you transform data before loading it into the warehouse; in ELT you load raw data first and transform it inside the warehouse or lakehouse. ELT has become common because warehouse compute is elastic and keeping the raw data lets you re-transform when logic changes. For unstructured documents it's effectively ETL, since parsing and embedding happen in Python before anything is queryable.

**Q26. What does idempotent mean for a pipeline?**
It means running the same step twice for the same input gives the same final result, with no duplicates or double side effects. I get it with deterministic output paths per logical date that I overwrite, upserts on natural keys, and deterministic ids derived from content. It matters because retries are guaranteed to happen.

**Q27. Batch or streaming: how do you choose?**
By the latency the business actually needs. If users need data within seconds, like a news or 8-K alert, streaming; if next-morning freshness is fine, like end-of-day prices for research, batch, because it's simpler, cheaper and easier to rerun. Often the answer is event-driven micro-batches, for example processing each filing when it lands in S3.

**Q28. What is an orchestrator for?**
It schedules and sequences pipeline steps, retries failures, tracks run history, and supports backfills. It should coordinate the work, not do it. Heavy compute runs on Spark, Glue, ECS or Lambda, and the orchestrator passes small metadata like S3 paths between steps.

**Q29. What is the medallion architecture?**
It's a layering convention for a lakehouse: bronze holds raw data exactly as received, silver holds cleaned, typed, deduplicated data with conformed identifiers, and gold holds business-ready tables. The main benefit is that bronze is immutable, so when logic changes I can rebuild silver and gold from it without going back to the source.

**Q30. What is the difference between event time and processing time?**
Event time is when something happened in the real world, like the trade timestamp; processing time is when our system handled it. They differ because of delays, outages and replays, so aggregations and partitions should use event time, otherwise late data is counted in the wrong period.

**Q31. What is a DAG in orchestration?**
A directed acyclic graph of tasks: each edge says "this task must finish before that one starts", and there are no cycles. It lets the orchestrator run independent tasks in parallel, retry only the failed one, and rerun a pipeline for a specific logical date.

#### Intermediate

**Q32. How do you do incremental loads safely with a watermark?**
Store the highest `updated_at` or sequence number processed, read rows above it next time, and save the new watermark only after the output has committed. To avoid missing rows that committed late or share a timestamp, I re-read a small overlap window, which is safe because the writes are upserts. Watermarks don't see hard deletes, so for that I use CDC or soft deletes.

**Q33. What is CDC and when would you use it?**
Change Data Capture reads a database's transaction log and emits every insert, update and delete as an event. I'd use it when I need near-real-time replication or have to capture deletes, for example syncing an operational Postgres of company reference data into the lake. Tools are Debezium with Kafka or AWS DMS. It avoids heavy `SELECT *` polling on the source.

**Q34. What is late-arriving data and how do you handle it?**
It's data that shows up after its time period was already processed, like a corrected close price or a 10-K/A amendment. I partition by event time, reprocess a sliding window of recent days every run, and for streaming set an allowed lateness after which corrections go through a separate path. For finance I also keep when we learned it (`ingested_at`), so point-in-time queries stay reproducible.

**Q35. Exactly-once vs at-least-once?**
At-least-once means nothing is lost but duplicates can happen; exactly-once means each event affects the output once. In practice I build at-least-once delivery plus idempotent writes or a dedupe ledger keyed by event id, which gives effectively-once results. Kafka transactions and Spark or Flink checkpointing give exactly-once inside their boundaries, but external side effects still need idempotency keys.

**Q36. Airflow vs Step Functions?**
Airflow is best for calendar-scheduled DAGs with many dependencies and backfills; Step Functions is best for event-driven, serverless workflows on AWS. For "every filing that lands in S3 goes through parse, extract, embed, index", I'd pick Step Functions with Distributed Map or SQS. For "every weekday at 2am rebuild prices, then fundamentals, then features", Airflow.

**Q37. What's the difference between a high-watermark and a streaming watermark?**
A high-watermark is a stored position in a batch pipeline, like the max `updated_at` already processed, used to fetch only new data next run. A streaming watermark is the stream engine's moving estimate of event-time progress, used to decide when a time window can be finalised and how late an event may still be counted. Same word, different jobs.

**Q38. What is a backfill, and how is it different from a rerun?**
A backfill runs the pipeline for a range of past periods, for example to populate a new column for five years or to correct history after a bug fix; a rerun just repeats a recent run that failed. Backfills are bigger and riskier, so they need idempotent, date-partitioned tasks, throttled concurrency, output to a shadow table first, and reconciliation before switching readers.

**Q39. How would you design a backfill of 10 years of daily data?**
First I make sure each daily run is idempotent and parameterised by logical date. Then I run one day, measure time and cost, and extrapolate. I write to a new table version or branch, run with limited concurrency so I don't overload sources, reconcile counts and sums against the old output, and switch readers atomically. Finally I notify and re-trigger downstream consumers in dependency order. If it's large I backfill by month instead of by day to cut per-run overhead.

**Q40. What's the crash window in a dedupe-ledger consumer, and how do you close it?**
If you mark an event "processed" and then crash before finishing the work, the event is lost; if you finish the work and crash before marking it, it's processed twice. You close it by writing the marker and the output in one transaction, or by marking after the work and making the work itself idempotent, so a repeat is harmless. The second option usually works best because it holds across systems.

**Q41. Lambda vs Kappa architecture?**
Lambda runs two paths, a batch layer for accurate history and a streaming layer for fresh approximate results, and merges them at query time; Kappa uses a single streaming pipeline and reprocesses by replaying the event log. Kappa avoids maintaining the same logic twice, but needs a replayable log with enough retention. Today many teams use a lakehouse table that both batch and streaming jobs write to, which blurs the two.

#### Scenario

**Q42. "A nightly job that took 40 minutes now takes 4 hours." Walk me through it.**
I'd first find out *which step* got slower, using the orchestrator's task durations, not guess. Then the usual suspects. (1) **Data volume**: did input grow, or did an incremental job silently become a full load because the watermark was reset? (2) **Data shape**: a new skewed key, like one ticker or one huge filing, making one Spark task run forever. (3) **Small files**: an upstream change producing 100,000 tiny files. (4) **Resource contention**: smaller cluster, spot instances reclaimed, a shared database busy with another job, or throttling from an API. (5) **Plan change**: a join that used to broadcast now shuffles because the "small" table grew past the threshold. I'd check row counts per run, the Spark UI stages, and the input file counts, fix the root cause, and add an alert on duration and input size so it's caught next time. `[your example]`

**Q43. "The pipeline ran twice by accident last night and the dashboard numbers doubled." What's wrong and how do you fix it?**
The load is append-only, so it isn't idempotent. Short term, I remove the duplicate batch (it can be identified by `run_id` or `ingested_at`) and recompute the affected aggregates. Long term, I switch writes to partition overwrite or MERGE on a natural key, add a uniqueness data-quality check that blocks publishing, and set `max_active_runs=1` for that DAG if runs must not overlap.

---

## 3. Pandas

### 3.1 Vectorization vs apply

**Definition.** **Vectorization** means expressing a computation as an operation on whole arrays (columns) so it runs in compiled, optimised code over contiguous memory, instead of a Python-level loop over individual elements. **`apply`** calls a Python function once per element, row or group, which pays Python interpreter overhead each time.

**Drill-down.**
- **Typed contiguous arrays**: a NumPy `float64` column is one block of memory holding 8-byte numbers back to back. Compiled loops (and CPU **SIMD** instructions, which process several numbers per instruction) run over it at hardware speed.
- **Interpreter overhead**: in a Python loop, every element is **boxed** into a Python object, the bytecode is interpreted, types are checked dynamically, and a function call frame is created. That's on the order of tens to hundreds of nanoseconds per element even for trivial work.
- **`apply(axis=1)` is worst**: for every row, pandas builds a whole Series object (with an index) before calling your function, which is far more expensive than the function itself.
- **Variants of "apply"**:

| Method | Called once per | Typical use | Speed |
|---|---|---|---|
| Arithmetic / built-in methods (`+`, `.sum()`, `.str.upper()`, `.dt.year`) | column | almost everything | fastest |
| NumPy ufuncs (`np.log`, `np.where`, `np.select`) | column | math, conditions | fastest |
| `groupby().agg("mean")` / `.transform("mean")` with string names | group, in compiled code | group stats | fast |
| `Series.map(dict)` | element, hashed lookup | code → name lookups | medium |
| `Series.apply(func)` / `.map(func)` | element | complex Python logic | slow |
| `groupby().apply(func)` | group | logic needing the whole group | depends on group count |
| `DataFrame.apply(func, axis=1)`, `iterrows()` | row (builds a Series each time) | last resort | slowest |

**When `apply` is acceptable:** few rows; per-group functions with few groups; logic that is truly non-vectorizable (calling a parser on each document, an LLM on each row). For heavy numeric loops that can't be vectorized, Numba is an option.

**Theoretical example (orders of magnitude, illustrative).** 2 million rows, compute `close * volume`.
- Vectorized: one compiled loop over 2M pairs of numbers → a few milliseconds.
- `Series.apply` on one column: 2M Python calls × about 0.1-1 µs each → roughly 0.2 to 2 seconds.
- `DataFrame.apply(axis=1)`: 2M × (build a row Series + call) at several to tens of µs each → tens of seconds or more.
The work (one multiplication) is identical; the difference is all overhead. Measure on your machine with `%timeit`.

**Analogy.** Vectorized is a dishwasher that washes 50 plates at once. `apply` row by row is washing each plate by hand, and before each plate you also fill a new sink.

```python
import numpy as np
import pandas as pd

n = 2_000_000
df = pd.DataFrame({
    "security_id": np.random.randint(0, 100_000, n),
    "close": np.random.uniform(5, 500, n),
    "volume": np.random.randint(1_000, 5_000_000, n),
})

# Slow: Python function per row
df["dollar_vol_slow"] = df.apply(lambda r: r["close"] * r["volume"], axis=1)

# Fast: one vectorized multiply (typically 100x+ faster)
df["dollar_vol"] = df["close"] * df["volume"]

# Conditional logic: use np.where / np.select, not apply
df["size_bucket"] = np.select(
    [df["dollar_vol"] > 1e9, df["dollar_vol"] > 1e7],
    ["large", "mid"],
    default="small",
)
```

Speed ladder, fastest to slowest: built-in vectorized methods (`.sum()`, `.str.*`, `.dt.*`, arithmetic) > NumPy functions > `groupby().transform("mean")` with a string name > `.map(dict)` > `apply` on a Series > `apply(axis=1)` > `iterrows`.

**Common traps / misconceptions:** `df.apply(func)` with the default axis runs per *column*, not per row (people mix this up); `np.vectorize` is a convenience loop, not real vectorization; `swifter`-style wrappers hide the problem instead of fixing it.

### 3.2 dtypes and memory

**Definition.** A **dtype** (data type) defines how a column's values are stored in memory and which operations apply to it. Choosing the smallest dtype that safely represents the data, and the right representation for strings, reduces memory use and speeds up computation.

**Drill-down.**

Families of dtypes in pandas:
- **NumPy numeric**: `int8/16/32/64`, `uint*`, `float32/64`, `bool`. Fixed width, fast, but classic ints can't hold missing values.
- **Datetime**: `datetime64[ns]` (and `[us]`, `[ms]`, `[s]` resolutions in pandas 2+), timezone-aware `datetime64[ns, UTC]`, `timedelta64`.
- **object**: an array of pointers to arbitrary Python objects. Each string is a separate Python object, so it's large and slow.
- **Pandas extension types**: nullable `Int64`, `Float64`, `boolean` (support `pd.NA`); `string`; `category`.
- **Arrow-backed types** (`ArrowDtype`, e.g. `int64[pyarrow]`, `string[pyarrow]`): Arrow memory, native nulls, compact strings, zero-copy exchange with Polars/DuckDB/Parquet.

How **category** works: the column is split into a small **dictionary** of distinct values (`categories`) and an integer array of **codes** pointing into it. 10 million `exchange` values with 20 distinct exchanges become 10 million `int8` codes plus 20 strings.

**Downcasting**: converting to a smaller type when the value range allows (`int64` → `int32` if all values fit in ±2.1 billion). `pd.to_numeric(..., downcast=...)` chooses the smallest safe type.

| dtype | Bytes per value | Missing values | Use for |
|---|---|---|---|
| int8 / int16 / int32 / int64 | 1 / 2 / 4 / 8 | no (becomes float) | ids, counts |
| Int64 (nullable) | 8 + 1 bit-ish mask | yes (`pd.NA`) | ids with gaps |
| float32 / float64 | 4 / 8 | NaN | ML features / money and reported numbers |
| bool | 1 | no | flags |
| datetime64[ns] | 8 | NaT | timestamps |
| object (str) | 8-byte pointer + a Python string object (often ~50+ bytes) | None/NaN | avoid for large data |
| string[pyarrow] | about the string's length + offsets | yes | text |
| category | code size (1-4 bytes) + dictionary | yes | low-cardinality text |

**Theoretical example (illustrative arithmetic).** 10 million price rows.

```
column       naive dtype      size            better dtype        size
security_id  int64            80 MB           int32               40 MB
close        float64          80 MB           float64 (keep)      80 MB  <- money: keep precision
volume       int64            80 MB           int64 (needs range) 80 MB
exchange     object           ~500+ MB        category (int8)     ~10 MB
ticker       object           ~550+ MB        category or arrow   ~40-60 MB
```

The two string columns were most of the memory. Converting them is the biggest win; shaving numeric columns matters less. (Object-string sizes vary with string length and whether Python shares the objects, so measure with `memory_usage(deep=True)`.)

**Analogy.** Storing every country name in full on each row of a spreadsheet vs writing a two-letter code and keeping one lookup table.

```python
def shrink(df: pd.DataFrame) -> pd.DataFrame:
    out = df.copy()
    for col in out.select_dtypes("integer"):
        out[col] = pd.to_numeric(out[col], downcast="integer")
    for col in out.select_dtypes("float"):
        out[col] = pd.to_numeric(out[col], downcast="float")      # float32: OK for features,
    for col in out.select_dtypes(["object", "string"]):           # NOT for money you report
        if out[col].nunique() / len(out) < 0.5:                   # few distinct values
            out[col] = out[col].astype("category")
    return out

prices = pd.read_parquet("prices.parquet")
print(prices.memory_usage(deep=True).sum() / 1e6, "MB before")
print(shrink(prices).memory_usage(deep=True).sum() / 1e6, "MB after")
```

Notes: pandas 3.0 (released early 2026; verify the version the team uses) makes a pyarrow-backed `str` dtype the default for text when pyarrow is installed. `pd.read_parquet(path, dtype_backend="pyarrow")` gives Arrow types today.

**Common traps / misconceptions:**
- One missing value turns a NumPy `int64` column into `float64` (and big ids lose precision above 2^53). Use `Int64` or Arrow ints.
- `float32` has about 7 significant digits: fine for ML features, not for reported prices, market caps or anything shown to clients.
- `category` on high-cardinality columns (accession numbers) saves nothing and makes concatenation and merges awkward when category sets differ.
- `memory_usage()` without `deep=True` under-reports object columns (it counts only the 8-byte pointers).

### 3.3 Chunked reading

**Definition.** **Chunked (out-of-core) processing** reads a dataset that's too large for memory in fixed-size pieces, processes each piece independently, and combines the partial results into the final answer.

**Drill-down.**
- **Chunk iterator**: `pd.read_csv(..., chunksize=N)` returns an iterator of DataFrames of N rows each, so only one chunk is in memory at a time.
- **Map-reduce shape**: *map* = compute a partial result per chunk; *reduce* = combine partials. This is the same idea Spark uses across machines.
- **Distributive aggregations** combine directly: `SUM`, `COUNT`, `MIN`, `MAX` (sum of chunk sums = total sum).
- **Algebraic aggregations** combine via a few distributive pieces: `MEAN` = total sum / total count; `VARIANCE` from sum, sum of squares and count.
- **Holistic aggregations** need all the data at once: exact `MEDIAN`, exact `COUNT DISTINCT`, percentiles. Options: approximate sketches (t-digest, HyperLogLog), or a tool that spills to disk (DuckDB, Polars streaming).
- **Cross-chunk state**: rolling windows, `LAG`, and dedupe need rows from the previous chunk, so you must carry state over, which is error-prone.

| Approach | Memory | Effort | Handles holistic aggs / windows |
|---|---|---|---|
| Pandas `chunksize` loop | one chunk | you write the combine logic | no (manual) |
| Parquet + column/row-group filters | only selected data | low | yes, if the selection fits |
| Polars lazy + streaming engine | batches | low | mostly |
| DuckDB (spills to disk) | bounded | low (SQL) | yes |
| Spark | distributed | high | yes |

**Theoretical example: why you can't average the averages.** Three chunks of volume values:

```
chunk   values              sum    count   chunk mean
1       10, 20              30     2       15.0
2       30                  30     1       30.0
3       40, 50, 60          150    3       50.0

wrong:  mean of chunk means = (15 + 30 + 50) / 3 = 31.67
right:  total sum / total count = 210 / 6 = 35.0
```

Keep (sum, count) per chunk, then divide once at the end.

**Analogy.** Counting a huge pile of coins by filling one jar at a time, writing down the jar's total, and adding up the notes at the end.

```python
totals = {}
for chunk in pd.read_csv(
        "prices_2010_2026.csv",
        usecols=["security_id", "trade_date", "volume"],     # read only needed columns
        dtype={"security_id": "int32", "volume": "int64"},
        parse_dates=["trade_date"],
        chunksize=1_000_000):
    agg = chunk.groupby("security_id")["volume"].sum()
    for k, v in agg.items():
        totals[k] = totals.get(k, 0) + v
result = pd.Series(totals, name="total_volume")
```

Works for aggregations that combine (sum, count, min, max; mean = sum/count). Does **not** work directly for medians, distinct counts across chunks, or rolling windows that cross chunk borders. At that point, use Polars streaming or DuckDB instead of hand-rolling it.

Better than chunking CSV: **convert once to Parquet**, then read only the columns and row groups you need: `pd.read_parquet(path, columns=[...], filters=[("trade_date", ">=", pd.Timestamp("2026-01-01"))])`.

**Common traps / misconceptions:** averaging chunk averages (above); forgetting that `drop_duplicates` across chunks misses duplicates in different chunks; using `chunksize` on a CSV you'll read many times instead of converting it once to Parquet.

### 3.4 merge and groupby pitfalls

**Definition.** **`merge`** is pandas' database-style join: it combines two DataFrames by matching values in key columns (or the index). **`groupby`** implements **split-apply-combine**: split rows into groups by key, apply a function to each group, and combine the results.

**Drill-down.**

merge:
- **`how`**: `inner`, `left`, `right`, `outer`, `cross` (same meanings as SQL, 1.2).
- **`on` / `left_on` / `right_on`**: key columns; `left_index` / `right_index` to join on the index. `DataFrame.join` is a shortcut for index joins; `pd.concat` stacks frames (not a key-based join).
- **`validate`**: asserts the relationship: `"one_to_one"`, `"one_to_many"`, `"many_to_one"`, `"many_to_many"`. Raises if violated.
- **`indicator=True`**: adds `_merge` with `left_only` / `right_only` / `both`, so you can count unmatched rows.
- **Key semantics**: pandas matches NaN keys to each other (SQL never matches NULL = NULL).

groupby:
- **Split**: hash rows by the key(s). `dropna=True` (default) drops rows whose key is NaN; `sort=True` sorts group keys (costs time).
- **Apply**, four flavours:

| Method | Function receives | Output shape | Example |
|---|---|---|---|
| `agg` / named aggregation | each column of each group | one row per group | avg close per security |
| `transform` | each group's column | same length as input | volume / mean volume of its security |
| `filter` | each group | subset of original rows | keep securities with ≥ 250 days |
| `apply` | each group as a DataFrame | anything | arbitrary logic (slowest) |

- **Combine**: results are glued back together with the group keys as index (or columns with `as_index=False`).

**Theoretical example.**

Split-apply-combine for `prices.groupby("security_id")["volume"].agg("sum")`:

```
input                 split                       apply (sum)     combine
id  volume            id=1: [100, 120]            1 -> 220        id  volume
1   100        ->     id=2: [50]           ->     2 -> 50   ->    1   220
2   50                                                            2   50
1   120
```

With `.transform("sum")` instead, the output keeps 3 rows: [220, 50, 220], aligned with the input, which is what you need for "share of the security's total".

NaN key surprise in merge:

```
left: key [A, NaN]      right: key [NaN, B], val [x, y]
pandas inner merge -> 1 row: (NaN, x)      SQL inner join -> 0 rows
```

**Analogy.** groupby is sorting exam papers into piles by class (split), marking each pile (apply), and writing one summary sheet (combine).


```python
# 1. Protect against accidental many-to-many explosions
merged = prices.merge(securities, on="security_id", how="left",
                      validate="many_to_one",     # raises if securities has duplicate ids
                      indicator=True)             # adds _merge: left_only / both
print(merged["_merge"].value_counts())           # how many prices had no matching security?

# 2. Key dtype mismatch: '000123' (str) vs 123 (int) silently matches nothing
securities["cik"] = securities["cik"].astype(str).str.zfill(10)

# 3. groupby drops NaN keys by default
prices.groupby("sector", dropna=False)["volume"].sum()

# 4. transform keeps the original shape (great for "value minus group mean")
prices["vol_vs_avg"] = prices["volume"] / prices.groupby("security_id")["volume"].transform("mean")

# 5. Named aggregations: readable output columns
summary = prices.groupby("security_id").agg(
    first_date=("trade_date", "min"),
    last_date=("trade_date", "max"),
    avg_close=("close", "mean"),
    n_days=("close", "size"),
)
```

**Common traps / misconceptions:**
- pandas **matches NaN keys to each other in a merge**, unlike SQL where NULL never equals NULL. Drop or fill null keys first.
- Grouping by a categorical column used to output every category, including empty ones (`observed=False`). pandas 3 makes `observed=True` the default (verify); pass it explicitly to be safe.
- `merge` on float keys is fragile (0.1 + 0.2 != 0.3).
- Always check row counts before and after a merge. If they grew unexpectedly, you have duplicate keys.

### 3.5 SettingWithCopyWarning and Copy-on-Write

**Definition.** A **view** is an object that shares memory with another object; a **copy** owns its own data. **Copy-on-Write (CoW)** is a memory model in which any DataFrame or Series derived from another behaves as an independent copy, but the data is physically copied only at the moment one of them is modified. `SettingWithCopyWarning` was pandas' warning, before CoW, that an assignment might be modifying a temporary copy rather than the original.

**Drill-down.**
- **Chained indexing**: two indexing operations in a row, like `df[df.close < 1]["flag"]`. The first returns a new object (view or copy, depending on internals); the second acts on that.
- **Chained assignment**: assigning through chained indexing, `df[mask]["flag"] = 1`. Before CoW the outcome depended on whether step 1 returned a view or a copy, which users couldn't predict, hence the warning.
- **How CoW works**: derived objects initially share the underlying buffers and keep a reference count. On the first write to either object, pandas copies the buffer for the object being written, so the other is untouched. Reads stay free.
- **Benefits**: predictable semantics (a derived object never changes its parent), fewer defensive `.copy()` calls, lower memory for read-only slices and method chains.

| | pandas 1.x / 2.x default | pandas 2.x with CoW enabled | pandas 3.0 |
|---|---|---|---|
| Slice returns | view or copy (unpredictable) | lazy copy | lazy copy |
| `df[mask]["c"] = 1` | maybe modifies df, warns | never modifies df (warning: chained assignment) | never modifies df |
| SettingWithCopyWarning | yes | no | removed |
| How to enable | n/a | `pd.options.mode.copy_on_write = True` | default and only mode |

**Theoretical example.**

```
df   = prices (1,000,000 rows)
sub  = df[df.close < 1]           # 3,000 penny stocks
sub["flag"] = True

Before CoW: sub might be a view or a copy. pandas can't be sure, warns.
            Whether df also got "flag" is an implementation detail.
With CoW:   sub is logically a copy. Writing "flag" materialises sub's own data.
            df is guaranteed unchanged.

Intended change to df?  -> df.loc[df.close < 1, "flag"] = True   (one indexing step)
```

Memory: `col = df["close"]` under CoW costs no copy until someone writes to `col` or `df["close"]`.

**Analogy.** Two people reading the same library book is free. The moment one wants to scribble notes, they get their own photocopy, so the other reader's book stays clean.

```python
# Always correct, in every version: one .loc call on the object you want to change
df.loc[df["close"] < 1, "penny_stock"] = True

# If you want a separate subset, say so explicitly
small = df[df["volume"] < 10_000].copy()
small["flag"] = 1
```

What to say: "I always use a single `.loc[row_mask, col]` assignment and an explicit `.copy()` when I want an independent subset. With Copy-on-Write in pandas 3 that's the only pattern that works, and it also saves memory because slices don't copy until written."

**Common traps / misconceptions:** thinking `.copy()` everywhere is "safe" (it doubles memory); relying on old code that modified a parent through a slice (silently stops working under pandas 3); `inplace=True` does not save memory in most cases and is discouraged.

### 3.6 Time series: resample, rolling, shift, merge_asof

**Definition.** **Time-series data** is a sequence of observations indexed by time. **Resampling** changes the frequency of the series (daily → weekly), **rolling** computes statistics over a moving window of recent observations, **shifting** moves values forward or back in time, and an **as-of merge** joins each row to the most recent row of another table at or before its timestamp.

**Drill-down.**
- **DatetimeIndex** and **frequency/offset aliases**: `"D"` day, `"B"` business day, `"W-FRI"` weeks ending Friday, `"ME"` month end, `"QE"` quarter end, `"h"` hour.
- **Resample**:
  - **Downsampling** (daily → weekly): needs an aggregation (`last`, `sum`, `ohlc`). `label` and `closed` decide which edge names the bucket and which edge is included.
  - **Upsampling** (monthly → daily): creates empty slots; fill with `ffill` (carry forward) or interpolation.
- **Rolling**:
  - **Fixed (count) window** `rolling(20)`: the last 20 observations, whatever dates they have.
  - **Time-based window** `rolling("28D")`: observations within the last 28 days; needs a sorted DatetimeIndex; the number of rows varies.
  - `min_periods`: minimum observations before a value is produced. `center=True` centres the window (uses future data: never in features).
- **Expanding**: window from the start to now (running max for drawdown). **EWM**: exponentially weighted (recent rows count more).
- **shift / diff / pct_change**: `shift(1)` is SQL `LAG`; `diff` = x - shift(x); `pct_change` = x / shift(x) - 1.
- **merge_asof**: the point-in-time join (1.10 P9). `direction="backward"` means "latest at or before"; `tolerance` caps how stale a match can be.
- **Timezones**: `tz_localize` attaches a zone to naive timestamps; `tz_convert` converts between zones. Store UTC.

| Operation | Rows out | Window defined by | Example |
|---|---|---|---|
| `groupby(key)` | one per group | a key value | total volume per security |
| `resample("W-FRI")` | one per time bucket | calendar buckets | weekly closing price |
| `rolling(20)` | one per input row | last N rows | 20-day moving average |
| `rolling("28D")` | one per input row | last T time | 4-week calendar average |
| `expanding()` | one per input row | everything so far | running peak |

**Theoretical example: count window vs time window with a gap.** A stock is suspended for a week.

```
date     close   rolling(3).mean()         rolling("3D").mean()
Nov 3    10      NaN                        10.0   (window Nov 1-3: {10})
Nov 4    11      NaN                        10.5   ({10, 11})
Nov 5    12      11.0  ({10,11,12})         11.0   ({10,11,12})
-- suspended Nov 6 to Nov 12 --
Nov 13   20      14.33 ({11,12,20})         20.0   (window Nov 11-13: {20})
```

`rolling(3)` mixes prices from before and after the suspension; `rolling("3D")` uses only recent calendar days. Neither is "wrong"; you must choose deliberately and document it.

Resample with a holiday: weekly `"W-FRI"` + `last()` for a week where Friday is a holiday returns Thursday's close, labelled with Friday's date. Correct for "closing price of the week", but surprising if someone joins it to Friday data.

**Analogy.** Resampling is turning a daily diary into a weekly summary. Rolling is always looking at "the last 20 entries" while you read through the diary.


```python
px = pd.read_parquet("prices.parquet", columns=["security_id", "trade_date", "close", "volume"])
px = px.sort_values(["security_id", "trade_date"])

# Daily return and 20-trading-day moving average, per security
g = px.groupby("security_id", sort=False)
px["ret"]   = g["close"].pct_change()
px["ma_20"] = g["close"].transform(lambda s: s.rolling(20, min_periods=20).mean())
# (the lambda runs once per group, not per row, so it's acceptable; Polars does this faster)

# Time-based window: last 28 calendar days (needs a DatetimeIndex)
one = px[px.security_id == 4242].set_index("trade_date")
one["ma_28d"] = one["close"].rolling("28D").mean()

# Resample daily to weekly (Friday close) and monthly OHLC-style
weekly  = one["close"].resample("W-FRI").last()
monthly = one.resample("ME").agg({"close": "last", "volume": "sum"})   # "ME" = month end (pandas 2.2+)

# Point-in-time join: latest EPS known on each trade date
eps = pd.read_parquet("eps.parquet")      # security_id, report_date, eps
pit = pd.merge_asof(
    px.sort_values("trade_date"),
    eps.sort_values("report_date"),
    left_on="trade_date", right_on="report_date",
    by="security_id", direction="backward")    # last report on or before trade date
```

**Common traps / misconceptions:**
- `rolling(20)` without `min_periods` returns NaN for the first 19 rows (good), but `min_periods=1` silently gives "moving averages" of 1 to 19 values.
- `pct_change()` on the whole frame without grouping computes a "return" across two different securities at the boundary.
- `merge_asof` requires both sides sorted by the `on` key, otherwise it raises.
- Timezones: store UTC, convert for display. Exchange calendars differ (LSE vs NYSE holidays); don't assume business days are trading days.
- Old frequency aliases (`"M"`, `"H"`) were deprecated in favour of `"ME"`, `"h"` (verify for your pandas version).

### 3.7 Pandas Q&A

#### Basic

**Q44. Why is `apply` slow and what do you use instead?**
`apply` with `axis=1` calls a Python function once per row, so you pay interpreter overhead millions of times. I replace it with vectorized column arithmetic, `np.where` or `np.select` for conditions, `.str` and `.dt` accessors, `.map` with a dict for lookups, and `groupby().transform` for group-wise values. On a few million rows that's usually the difference between minutes and well under a second.

**Q45. How do you reduce a DataFrame's memory?**
Read only the columns you need, then fix the types: downcast integers and floats, turn low-cardinality strings into `category`, and use Arrow-backed strings. I measure with `memory_usage(deep=True)` before and after. For really big data, I stop trying to fit it in Pandas and use Parquet with Polars or DuckDB.

**Q46. What is `category` dtype and when is it a bad idea?**
It stores each distinct value once and replaces the column with small integer codes, which is great for things like exchange, sector or form type. It's a bad idea for high-cardinality columns like accession numbers or free text, where the dictionary is as large as the data, and it can surprise you in groupby and concatenation if the category sets differ.

**Q47. What is vectorization?**
Vectorization is running an operation on a whole array at once in compiled code instead of looping over elements in Python. It's fast because the data sits in contiguous typed memory and there's no interpreter overhead per element. In pandas that means column arithmetic, NumPy functions and built-in methods instead of `apply` or `iterrows`.

**Q48. What's the difference between agg, transform, filter and apply in a groupby?**
`agg` returns one row per group, `transform` returns a result the same length as the input aligned to the original rows, `filter` keeps or drops whole groups, and `apply` runs any function on each group's DataFrame. I use `transform` for things like "volume relative to the security's average", and avoid `apply` when a built-in aggregation exists because it's the slowest.

#### Intermediate

**Q49. How do you process a 50 GB CSV in Pandas on a 16 GB laptop?**
Ideally I don't. I'd convert it once to Parquet with Polars or DuckDB streaming, then query only the columns and rows I need. If it must be Pandas, I read with `chunksize`, `usecols` and explicit dtypes, aggregate each chunk, and combine the partial results, which works for sums and counts but not medians or cross-chunk rolling windows.

**Q50. What is SettingWithCopyWarning and what changed with Copy-on-Write?**
The warning meant pandas couldn't tell if you were modifying the original DataFrame or a temporary copy, typically from chained indexing. With Copy-on-Write, which is the default in pandas 3.0, every derived object behaves like a copy and chained assignment never modifies the parent. So the rule is: one `.loc[mask, col] = value` on the object you mean, and `.copy()` when you want an independent subset.

**Q51. What are common merge mistakes?**
Duplicate keys that silently multiply rows, key dtype mismatches that match nothing, and NaN keys that pandas matches to each other unlike SQL. I use `validate="many_to_one"`, `indicator=True` to count unmatched rows, normalise key types (like zero-padding CIKs to 10 digits), and always assert row counts before and after.

**Q52. How do you compute a 20-day moving average per security in Pandas?**
Sort by security and date, group by security, and apply `rolling(20, min_periods=20).mean()` through `transform`, so the result lines up with the original rows. For a calendar-day window, set a DatetimeIndex and use `rolling("28D")`. I'd also make sure returns are computed within each group, not across the boundary between two securities.

**Q53. Resample vs rolling?**
Resample changes the frequency: it buckets the series into calendar periods and returns one row per period, like weekly closes. Rolling keeps the original frequency and returns one value per row computed over a moving window, like a 20-day moving average. A count-based rolling window uses the last N rows; a time-based one like `"28D"` uses the last N calendar days.

#### Advanced

**Q54. How do you do a point-in-time join in Pandas?**
With `pd.merge_asof`, using `by="security_id"`, `left_on="trade_date"`, `right_on="report_date"`, and `direction="backward"`, so each price gets the latest fundamental reported on or before that day. Both frames must be sorted on the time key. You can add a `tolerance`, like 400 days, so a stale value from years ago isn't carried forward forever.

#### Scenario

**Q55. "A Pandas job on a 64 GB machine crashes with out-of-memory on a 10 GB Parquet file." Why, and what do you do?**
Parquet is compressed, so 10 GB on disk can easily be 30 to 80 GB in memory, especially with object strings, and intermediate copies from merges or `apply` multiply that. I'd read only needed columns with filters, use Arrow-backed or categorical dtypes, and avoid creating multiple full-size intermediates. If it's still too big, I'd move it to Polars lazy with the streaming engine or DuckDB, which spill to disk, or partition the work by date and process one partition at a time.

---

## 4. Polars

### 4.1 What Polars is and why it's faster

**Definition.** **Polars** is a DataFrame library written in Rust, built on the Apache Arrow columnar memory format, with a multi-threaded, vectorized execution engine and a query optimizer. It offers an **eager** API (run each operation immediately) and a **lazy** API (build a query plan, optimise it, then execute).

**Drill-down.**

Building blocks:
- **Apache Arrow columnar format**: a standard in-memory layout where each column is a contiguous buffer plus a validity bitmap for nulls; strings are stored as one data buffer plus offsets. Libraries that speak Arrow (Polars, DuckDB, PyArrow, Spark's pandas UDFs) can share data with little or no copying.
- **Rust core**: compiled, no garbage collector, no Python objects for values.
- **Query engine pipeline** (lazy mode):
  1. **Logical plan**: the tree of operations you wrote (scan → filter → select → group_by).
  2. **Optimizer** rewrites it:
     - **Predicate pushdown**: move filters as early as possible, ideally into the file reader, so rows that fail are never loaded.
     - **Projection pushdown**: read only the columns that are used later.
     - **Slice pushdown**: `head(100)` stops reading after 100 rows when possible.
     - **Common sub-expression elimination**: compute a repeated expression once.
     - **Join ordering and simplification**, type coercion, constant folding.
  3. **Physical plan** and **execution** on a thread pool across all cores.
- **Streaming engine**: processes data in batches (morsels) through the plan, so peak memory stays bounded and data can be larger than RAM.

| | Pandas | Polars |
|---|---|---|
| Implementation | Python + C/Cython over NumPy (Arrow optional) | Rust over Arrow |
| Parallelism | mostly single-threaded | multi-threaded by default |
| Execution | eager only | eager or lazy (optimised) |
| Index | row index (alignment semantics) | no index |
| Missing values | NaN / None / pd.NA depending on dtype | `null` everywhere (NaN is a separate float value) |
| Larger than memory | manual chunking | streaming engine |
| Ecosystem | huge (scikit-learn, statsmodels, plotting) | growing; convert with `to_pandas()` when needed |

**When not to use Polars:** tiny data in a notebook where pandas is already there; code that depends heavily on pandas-only libraries; teams with no appetite for a new API.

**Theoretical example: what the optimizer does.** You write:

```
scan_parquet("prices/*.parquet")        # 40 files, 20 columns, 2 billion rows, 120 GB
  .select(all 20 columns)
  .filter(trade_date == 2026-11-20)
  .group_by("exchange").agg(volume.sum())
```

Naive execution: read 120 GB, then filter, then aggregate.
Optimised plan:
1. Projection pushdown: only `trade_date`, `exchange`, `volume` are needed → read 3 of 20 columns (about 15% of bytes).
2. Predicate pushdown: Parquet row-group statistics say most row groups have `max(trade_date) < 2026-11-20` → skip them without decompressing (6.3 explains how).
3. What remains is maybe tens of MB read and aggregated in parallel on all cores.
Same result, a tiny fraction of the I/O. `lf.explain()` shows the rewritten plan.

**Analogy.** Pandas is a cook who follows the recipe line by line on one stove. Polars lazy is a head chef who reads the whole recipe first, notices you only need half the ingredients, and prepares them on eight stoves at once.

**Common traps / misconceptions:** "Polars is always faster" (on tiny data or Python-UDF-heavy code the gain disappears); benchmarking with a cold S3 cache on one run and a warm local cache on the other; assuming the optimizer can push filters through a `map_elements` (it can't see inside).

### 4.2 Eager vs lazy, and expressions

**Definition.** **Eager** execution runs each DataFrame operation immediately and returns a materialised result. **Lazy** execution records operations into a query plan (a `LazyFrame`) and runs nothing until `collect()` (or `sink_*`), so the optimizer can plan the whole query. An **expression** (`pl.col("close").mean()`) is a composable description of a computation on columns that Polars evaluates inside a **context**.

**Drill-down.**
- **Contexts**, where expressions run:
  - `select(...)`: output only the listed expressions.
  - `with_columns(...)`: add or replace columns, keep the rest.
  - `filter(...)`: boolean expression selects rows.
  - `group_by(...).agg(...)`: expressions evaluated per group.
- **Expression composition**: expressions chain like functions: `pl.col("close").pct_change().rolling_mean(20)`.
- **Window expressions with `.over()`**: `pl.col("volume").mean().over("security_id")` is a group-wise value aligned back to each row (pandas `transform`, SQL `OVER (PARTITION BY ...)`).
- **Parallelism**: independent expressions in one `with_columns` are computed in parallel.
- **Other building blocks**: `join`, `join_asof`, `pl.when().then().otherwise()`, `group_by_dynamic` (time-bucket resampling), `rolling` (time-based windows).

| | Eager (`DataFrame`) | Lazy (`LazyFrame`) |
|---|---|---|
| Entry point | `pl.read_parquet` | `pl.scan_parquet` / `df.lazy()` |
| Runs | immediately | on `collect()` / `sink_parquet()` |
| Optimisation | per operation | whole query (pushdown, CSE, ...) |
| Larger-than-memory | no | yes, with the streaming engine |
| Best for | exploration, small data | pipelines, big files, S3 |

**Theoretical example: expressions run in parallel.**

```
.with_columns(
    ret        = pl.col("close").pct_change().over("security_id"),     # task A
    dollar_vol = pl.col("close") * pl.col("volume"),                    # task B
    is_penny   = pl.col("close") < 1,                                   # task C
)
```

A, B and C don't depend on each other, so Polars hands them to different threads at the same time. In pandas these are three sequential statements, each scanning the data again.


```python
import polars as pl

# Eager: runs immediately (like Pandas)
df = pl.read_parquet("prices.parquet")

# Lazy: builds a plan; nothing runs until .collect()
lf = (
    pl.scan_parquet("s3://lake/silver/prices/**/*.parquet")   # credentials via env/AWS profile
      .filter(pl.col("trade_date") >= pl.date(2026, 1, 1))     # pushed into the Parquet reader
      .select("security_id", "trade_date", "close", "volume")  # only these columns read
      .sort("security_id", "trade_date")
      .with_columns(
          ret=pl.col("close").pct_change().over("security_id"),
          ma_20=pl.col("close").rolling_mean(window_size=20).over("security_id"),
          dollar_vol=pl.col("close") * pl.col("volume"),
      )
      .group_by("security_id")
      .agg(
          avg_ret=pl.col("ret").mean(),
          vol_20d=pl.col("ret").tail(20).std(),
          max_dollar_vol=pl.col("dollar_vol").max(),
      )
)

print(lf.explain())                         # inspect the optimized plan
result = lf.collect()                       # in-memory engine
result = lf.collect(engine="streaming")     # new streaming engine (Polars 1.x); verify version
lf.sink_parquet("features.parquet")         # stream the result straight to disk
```

**Common traps / misconceptions:** calling `.collect()` in the middle of a lazy pipeline "to check" and then continuing eagerly (loses whole-query optimisation); writing long chains of separate `with_columns` calls that depend on each other when one call would do; expecting row order to be preserved after `group_by` (use `maintain_order=True` if you need it).

### 4.3 Pandas → Polars translation

**Definition.** Translating pandas to Polars means replacing index-based, step-by-step operations with column expressions inside contexts. The mental shift: think "which columns, computed how, over which groups" rather than "which rows, then assign".


| Task | Pandas | Polars |
|---|---|---|
| Read Parquet lazily | n/a (`read_parquet` with `columns`/`filters`) | `pl.scan_parquet(path)` |
| Select columns | `df[["a","b"]]` | `df.select("a", "b")` |
| Filter | `df[df.close > 10]` | `df.filter(pl.col("close") > 10)` |
| New column | `df["x"] = df.a * df.b` | `df.with_columns(x=pl.col("a") * pl.col("b"))` |
| Conditional | `np.where(c, a, b)` | `pl.when(c).then(a).otherwise(b)` |
| Group + agg | `df.groupby("k").agg(m=("v","mean"))` | `df.group_by("k").agg(m=pl.col("v").mean())` |
| Group transform | `df.groupby("k")["v"].transform("mean")` | `pl.col("v").mean().over("k")` |
| Rolling per group | `groupby.transform(lambda s: s.rolling(20).mean())` | `pl.col("v").rolling_mean(20).over("k")` |
| Lag | `groupby("k")["v"].shift(1)` | `pl.col("v").shift(1).over("k")` |
| As-of join | `pd.merge_asof(..., by=...)` | `left.join_asof(right, left_on=..., right_on=..., by=...)` |
| Resample weekly | `resample("W-FRI").last()` | `group_by_dynamic("trade_date", every="1w", group_by="security_id")` (check week anchoring; verify) |
| Dedupe | `drop_duplicates(subset, keep="last")` | `unique(subset=..., keep="last", maintain_order=True)` |
| To/from Pandas | | `pl.from_pandas(pdf)`, `df.to_pandas()` |

### 4.4 Common traps / misconceptions

- **No index.** Polars has no row index, so `.loc` habits don't transfer. That's a feature: no index alignment surprises.
- **`null` vs `NaN` are different** in Polars. `null` is missing; `NaN` is a float value. `fill_null` doesn't touch NaN; use `fill_nan` too.
- `rolling_mean(...).over("security_id")` assumes rows are already sorted by date inside each group. Sort first.
- `map_elements` (Python UDF) throws away most of the speed. Look for a native expression first.
- `unique()` does not keep order unless `maintain_order=True`.
- The API moved fast before 1.0 (`groupby` → `group_by`, `with_column` → `with_columns`, `collect(streaming=True)` → `collect(engine="streaming")`). Old blog posts may be wrong.
- Not every operation supports the streaming engine; unsupported parts fall back to in-memory (verify with the current docs).

### 4.5 Polars Q&A

#### Basic

**Q56. Why is Polars usually faster than Pandas?**
Because it's written in Rust on Arrow memory, uses all CPU cores by default, and in lazy mode it optimizes the whole query before running it, pushing filters and column selection into the file reader. Pandas executes each line eagerly, mostly on one core, and strings are often Python objects. On typical group-by and join workloads Polars is often several times faster and uses less memory, but I'd always benchmark on our own data.

**Q57. What's the difference between eager and lazy in Polars?**
Eager runs each operation immediately, like Pandas; lazy builds a query plan with `scan_*` and runs it only on `.collect()`. Lazy lets Polars skip unused columns, filter during the scan, and combine steps, and it unlocks the streaming engine for larger-than-memory data. I use lazy for pipelines and eager for quick interactive exploration.

**Q58. What are predicate pushdown and projection pushdown?**
Predicate pushdown moves filters as close to the data source as possible, ideally into the file reader, so rows that can't match are never loaded; projection pushdown reads only the columns the query actually uses. With Parquet, that means skipping whole row groups using their min/max statistics and reading only the needed column chunks. Polars lazy, DuckDB, Spark and Athena all do this.

#### Intermediate

**Q59. What are Polars expressions?**
They're descriptions of column computations, like `pl.col("close").pct_change().over("security_id")`, that Polars evaluates in Rust and can run in parallel. You compose them inside `select`, `with_columns`, `filter` and `agg`. Thinking in expressions instead of row functions is the main mindset change from Pandas.

**Q60. How does Polars handle data larger than memory?**
With lazy queries and the streaming engine, `collect(engine="streaming")` or `sink_parquet`, which process the data in batches instead of loading it all. Combined with predicate and projection pushdown on Parquet, a laptop can process far more data than its RAM. Operations the streaming engine doesn't support fall back to in-memory, so I check the plan with `explain()`.

**Q61. Polars vs DuckDB: how do you choose?**
They're both fast single-machine columnar engines with optimizers, so the choice is mostly the interface. Polars is a DataFrame API that fits naturally into Python pipelines and feature code; DuckDB is SQL-first, great for ad-hoc analysis, querying S3 Parquet directly, and features like ASOF JOIN. They interoperate through Arrow at almost no cost, so I often use both: DuckDB to query, Polars to transform.

#### Advanced

**Q62. How would you migrate a slow Pandas feature pipeline to Polars?**
I'd profile first to find the slow steps, usually `apply`, group-wise rolling, and big merges. Then I'd rewrite those as a lazy Polars query from `scan_parquet`, translating `groupby.transform` into `over()`, `merge_asof` into `join_asof`, and `np.where` into `when/then/otherwise`. I'd keep the same inputs and outputs, and write a test comparing Pandas and Polars output on a sample, with a tolerance on floats, before switching. Watch for null vs NaN and sorting assumptions.

#### Scenario

**Q63. "Your Polars job is no faster than the Pandas version." What would you check?**
First, whether there's a `map_elements` or Python UDF, which runs row by row and kills the speedup. Second, whether it's eager with `read_csv` and collects early, losing pushdown; I'd switch to `scan_parquet` and one lazy query. Third, whether the bottleneck is actually I/O, like reading many small files from S3, which no DataFrame library fixes; then compaction is the answer. Finally, I'd look at `explain()` to confirm filters are pushed down.

---

## 5. Apache Spark / PySpark, DuckDB, and choosing a tool

This is the section to study hardest if Spark is newer to you. Learn the **mental model** first (5.1 to 5.4). Almost every Spark interview question is answered by "partitions, shuffles, and skew".

### 5.1 The big picture: driver, executors, partitions

**Definition.** **Apache Spark** is a distributed data-processing engine that splits a dataset into **partitions** and processes them in parallel across a cluster. A Spark application has one **driver**, which plans and coordinates the work, and many **executors**, which run **tasks** on partitions and hold data in memory or on local disk.

**Drill-down.**
- **SparkSession**: the entry point in your code (`spark`), living in the driver.
- **Driver**: runs your program's `main`, builds the logical plan, optimizes it, splits it into stages and tasks, schedules tasks on executors, tracks their progress, and collects small results. One per application.
- **Executor**: a JVM process on a worker node with a fixed number of **cores** (task slots) and memory. Runs tasks, stores cached partitions and shuffle files. Lives for the application's lifetime (or is added/removed by dynamic allocation).
- **Partition**: a chunk of rows. The unit of parallelism. When reading files, roughly `spark.sql.files.maxPartitionBytes` (default 128 MB) of input per partition.
- **Task**: the work for one partition in one stage, run on one core.
- **Stage**: a set of tasks that can run without moving data between executors; stages are separated by shuffles (5.3).
- **Job**: everything triggered by one action.
- **Cluster manager**: allocates machines and containers: YARN (EMR on EC2), Kubernetes (EMR on EKS, Spark on K8s), Databricks' own, or standalone.
- **Deploy modes**: *client* (driver runs where you submit, like a notebook) vs *cluster* (driver runs inside the cluster; preferred for production jobs).

| | Driver | Executor |
|---|---|---|
| How many | 1 per application | many |
| Does | planning, scheduling, small results, broadcast creation | actual data processing, caching, shuffle files |
| Fails when | `collect()` of big data, huge broadcast, too many tasks/files to track | skewed or oversized partitions, Python/off-heap memory |
| If it dies | whole application fails | its tasks are retried elsewhere |

**How a job runs, step by step:**
1. Your code calls an action (`write`).
2. Driver builds and optimizes the plan (Catalyst, 5.2) and cuts it into stages at shuffle boundaries.
3. For stage 1, it creates one task per input partition and sends tasks to free executor cores, preferring executors close to the data (locality).
4. Executors run tasks; map-side stages write shuffle files to local disk.
5. When stage 1 finishes, stage 2's tasks fetch their shuffle blocks and run.
6. Failed tasks are retried (default up to 4 attempts) before the job fails.

**Theoretical example: partitions, slots and waves.** Input: 1 TB of Parquet prices.
- Partitions ≈ 1 TB / 128 MB ≈ 8,000 tasks in the first stage.
- Cluster: 10 executors × 4 cores = 40 slots.
- Waves: 8,000 / 40 = 200 waves of tasks. If each task takes 20 s, the stage takes about 200 × 20 s ≈ 67 minutes.
- Double the executors to 20 (80 slots) → 100 waves → about 33 minutes, roughly double the cost per minute but the same total compute. Unless something is skewed: one 40-minute task still means at least 40 minutes, however many executors you add.

**Analogy.** Counting votes in a national election. The driver is the election commission: it plans and adds up totals but never counts ballots itself. Executors are counting centres; cores are the counters; partitions are ballot boxes. Each counter counts one box at a time.

```
           ┌────────────── Driver (your PySpark program) ──────────────┐
           │ builds logical plan → Catalyst optimizer → physical plan  │
           │ splits into Jobs → Stages → Tasks (1 task per partition)  │
           └───────────────┬───────────────────────┬──────────────────┘
                           │                       │
                ┌──────────▼─────────┐   ┌─────────▼──────────┐
                │ Executor 1 (JVM)   │   │ Executor 2 (JVM)   │  ...
                │ 4 cores = 4 tasks  │   │ 4 cores = 4 tasks  │
                │ cache, shuffle     │   │ cache, shuffle     │
                └────────────────────┘   └────────────────────┘
```

**Common traps / misconceptions:** "more executors always means faster" (not if the job is skewed, I/O-bound on a few huge files, or limited by a single-threaded driver step); calling `collect()` / `toPandas()` on large results; having fewer partitions than cores, which leaves the cluster idle.

### 5.2 Transformations, actions, lazy DAG

**Definition.** In Spark, a **transformation** defines a new dataset from an existing one and is **lazy**: it only adds a step to the plan. An **action** asks for a result (to return to the driver or write to storage) and triggers execution of the whole plan. Spark records the plan as a **DAG** (directed acyclic graph) of operations and optimizes it with the **Catalyst optimizer** before running it.

**Drill-down.**
- **Lazy evaluation**: nothing is read or computed until an action. This lets Spark see the whole pipeline and optimise across steps.
- **Lineage**: the recorded chain of transformations that produces a dataset. If a partition is lost, Spark recomputes it from its lineage. This is how Spark is fault-tolerant without replicating data.
- **Catalyst optimizer**, in phases:
  1. **Analysis**: resolve column names and types against the catalog (unresolved → resolved logical plan).
  2. **Logical optimization**: rule-based rewrites: predicate pushdown, column pruning, constant folding, combining filters.
  3. **Physical planning**: choose concrete algorithms (broadcast vs sort-merge join) using cost and statistics.
  4. **Code generation**: **whole-stage codegen** fuses operators of a stage into one generated Java function. (**Tungsten** is the engine work behind compact binary row format, off-heap memory and codegen.)
- **AQE (Adaptive Query Execution)** re-plans at runtime after shuffles, using real sizes (5.5).
- **APIs**: **RDD** (low-level, Java/Python objects, no Catalyst optimisation), **DataFrame** (rows with a schema, optimised by Catalyst; PySpark's main API), **Dataset** (typed DataFrames, Scala/Java only).

| Transformations (lazy) | Actions (trigger a job) |
|---|---|
| `select`, `filter`/`where`, `withColumn`, `drop` | `count()`, `show()`, `take(n)`, `first()` |
| `join`, `groupBy().agg()`, `distinct`, `orderBy` | `collect()`, `toPandas()` |
| `union`, `repartition`, `coalesce` | `write.parquet()/saveAsTable()` |
| window functions | `foreach`, `foreachPartition` |

**Theoretical example: two actions, two reads.**

```python
clean = spark.read.parquet("s3://lake/bronze/prices/").filter("close > 0").dropDuplicates(["security_id","trade_date"])
clean.count()                                          # job 1: reads S3, filters, dedupes
clean.write.parquet("s3://lake/silver/prices/")       # job 2: reads S3 AGAIN, filters, dedupes AGAIN
```

Because transformations are lazy and nothing is cached, the lineage is re-executed for each action. With `clean.cache()` before the first action, job 2 reads from executor memory instead. (Often the better fix: drop the `count()`, or get the count from the written output's metrics.)

What Catalyst does to `spark.read.parquet(...).select("a","b","c", ... 20 cols).filter("trade_date = '2026-11-20'").select("security_id","close")`: the optimized plan shows a scan with `ReadSchema: security_id, close, trade_date` and `PushedFilters: [EqualTo(trade_date, 2026-11-20)]` (plus partition pruning if `trade_date` is a partition column). The 20-column select you wrote disappears.

**Analogy.** Writing a shopping list (transformations) vs actually going to the shop (action). Because Spark reads the whole list first, it plans one efficient route, and skips items you crossed out later.

```python
from pyspark.sql import SparkSession, functions as F, Window

spark = (SparkSession.builder
         .appName("prices-features")
         .config("spark.sql.adaptive.enabled", "true")      # on by default since Spark 3.2
         .getOrCreate())

prices = spark.read.parquet("s3://lake/silver/prices/")        # lazy: reads only metadata
secs   = spark.read.parquet("s3://lake/silver/securities/")

w   = Window.partitionBy("security_id").orderBy("trade_date")
w20 = w.rowsBetween(-19, 0)

features = (prices
    .filter(F.col("trade_date") >= "2025-01-01")               # transformation
    .withColumn("ret", F.col("close") / F.lag("close").over(w) - 1)
    .withColumn("ma_20", F.when(F.count("close").over(w20) == 20,
                                F.avg("close").over(w20)))
    .join(F.broadcast(secs.select("security_id", "sector", "exchange")),
          "security_id")                                       # broadcast small table
)

features.explain(mode="formatted")                             # inspect the plan
(features.write.mode("overwrite")                              # action: now it runs
    .partitionBy("trade_date")
    .parquet("s3://lake/gold/features/"))
```

**Common traps / misconceptions:** thinking `df.filter(...)` "ran" because it returned instantly; debugging with `count()` everywhere (each is a full job); expecting a Python `print` inside a UDF to appear in the driver log (it runs on executors); assuming an error appears at the line that caused it (it appears at the action).

### 5.3 Narrow vs wide transformations (the shuffle)

**Definition.** A **narrow transformation** computes each output partition from exactly one input partition, so no data moves between executors. A **wide transformation** needs rows from many input partitions for each output partition, which forces a **shuffle**: a redistribution of data across the cluster by key, and a new stage.

**Drill-down.**
- **Shuffle write (map side)**: each task in the upstream stage computes, for each row, the target partition (by default `hash(key) mod N`), and writes its rows into N buckets in local shuffle files on disk.
- **Shuffle read (reduce side)**: each downstream task fetches its bucket from every upstream task over the network, then merges/sorts/aggregates.
- **Stage boundary**: every shuffle ends one stage and starts another. The number of stages in the Spark UI ≈ number of shuffles + 1.
- **`spark.sql.shuffle.partitions`** (default 200): N, the number of post-shuffle partitions for DataFrame operations. AQE can **coalesce** them at runtime into fewer, right-sized partitions.
- **Partial (map-side) aggregation**: for `groupBy().sum()`, Spark first sums within each upstream partition, so it shuffles one row per key per partition instead of every row.
- **Why it's expensive**: serialization, disk writes, network transfer, and disk reads. And it's where skew shows up.

| Narrow (no shuffle) | Wide (shuffle) |
|---|---|
| `select`, `filter`, `withColumn`, `cast` | `groupBy().agg()`, `distinct`, `dropDuplicates` |
| `union` | `join` (unless broadcast) |
| `coalesce` (merges partitions locally) | `repartition`, `orderBy`/`sort` |
| `mapInPandas`, row UDFs | window functions with `partitionBy` |
| broadcast join (the big side) | `applyInPandas` per group |

**Theoretical example: a shuffle moving rows between 3 partitions.** `prices.groupBy("ticker").agg(F.sum("volume"))`, 3 input partitions, 3 shuffle partitions, and suppose hash(AAA) mod 3 = 0, hash(BBB) mod 3 = 1, hash(CCC) mod 3 = 2.

```
INPUT (stage 1)               partial agg in each partition     shuffle write: bucket by hash(ticker)
P0: AAA 100, BBB 50, AAA 20   P0: AAA 120, BBB 50                P0 -> b0:{AAA 120}  b1:{BBB 50}
P1: CCC 10, AAA 30            P1: CCC 10,  AAA 30                P1 -> b0:{AAA 30}   b2:{CCC 10}
P2: BBB 70, CCC 5, CCC 15     P2: BBB 70,  CCC 20                P2 -> b1:{BBB 70}   b2:{CCC 20}

                 ===== network: each stage-2 task fetches its bucket from every stage-1 task =====

OUTPUT (stage 2)
R0 fetches b0 from P0,P1    -> AAA 120 + 30  = AAA 150
R1 fetches b1 from P0,P2    -> BBB 50 + 70   = BBB 120
R2 fetches b2 from P1,P2    -> CCC 10 + 20   = CCC 30
```

Notice: thanks to partial aggregation, only 6 small rows crossed the network instead of 8 raw rows. With billions of rows and 100k tickers, that's the difference between shuffling GBs and TBs. And if AAA had 90% of all rows, R0 would get 90% of the work: that's skew (5.5).

**Analogy.** Narrow: each teacher marks their own class's papers. Wide: you need results per *subject* across the whole school, so every teacher must walk to every subject office to drop off papers. That walking is the shuffle, the most expensive thing in Spark.

**Common traps / misconceptions:** an `orderBy` "just for neatness" before a write (a full shuffle and sort); several groupBys on different keys where one would do; leaving 200 shuffle partitions for a 50 TB job (each partition 250 GB → spills, OOM) or for a 50 MB job (200 tiny tasks and files) when AQE is disabled.

### 5.4 Joins: broadcast vs sort-merge (vs shuffle hash)

**Definition.** A **join strategy** is the physical algorithm Spark uses to execute a join. The main ones are the **broadcast hash join** (copy the small table to every executor and join locally), the **sort-merge join** (shuffle and sort both sides by key, then merge), and the **shuffle hash join** (shuffle both sides, then build a hash table per partition).

**Drill-down.**
- **Build side / probe side**: in a hash join, the smaller input is loaded into a hash table (build), and the larger input streams past it looking up keys (probe).
- **Broadcast**: the driver collects the small table and sends a copy to every executor. Threshold `spark.sql.autoBroadcastJoinThreshold` (default 10 MB, based on estimated size); `-1` disables auto-broadcast.
- **Join hints**: `F.broadcast(df)` or SQL `/*+ BROADCAST(s) */`, also `MERGE`, `SHUFFLE_HASH`, `SHUFFLE_REPLICATE_NL`.
- **Non-equi joins** (`a.date BETWEEN b.start AND b.end`) can't hash; Spark uses broadcast nested loop or cartesian joins, which are slow at scale. Rewrite into an equi-join on a bucket (e.g. month) plus a filter if possible.
- **Bucketing**: pre-partitioning and sorting a table by the join key at write time, so later joins on that key can skip the shuffle (works with Hive-style bucketed tables; Delta/Iceberg have their own clustering features).

How each works, step by step:
- **Broadcast hash join**: (1) collect small side to driver, (2) broadcast to executors, (3) each task builds a hash table once per executor and probes it with its partition of the big table. No shuffle of the big side.
- **Sort-merge join**: (1) shuffle both sides by `hash(key) mod N`, (2) sort each partition by key, (3) walk both sorted partitions together like a zipper. Can spill to disk, so it's the robust default.
- **Shuffle hash join**: (1) shuffle both sides, (2) build a hash table from the smaller side per partition, (3) probe. Skips the sort but needs that per-partition hash table to fit in memory.

**Theoretical example (illustrative sizes).** Join 2 billion price rows (about 100 GB) with 100,000 securities (about 10 MB) on 50 executors.
- **Sort-merge**: shuffle about 100 GB of prices *and* the 10 MB of securities across the network, then sort 100 GB. Minutes of shuffle.
- **Broadcast**: send 10 MB × 50 executors = 500 MB over the network once. The 100 GB never moves. Much faster.
- Now join prices (100 GB) with 500 million estimates (30 GB): neither fits in memory per executor, so sort-merge is right. Make it cheaper by filtering both to the needed dates and selecting only needed columns *before* the join.

**Analogy.** Broadcast: photocopy the one-page staff phone list and give one to every office, instead of making every office send all its mail to a central sorting room (the shuffle).


| Strategy | How it works | When Spark picks it | Cost |
|---|---|---|---|
| **Broadcast hash join** | Copy the small table to every executor; each executor joins its partitions locally | Small side under `spark.sql.autoBroadcastJoinThreshold` (default 10 MB) or a `broadcast()` hint; AQE can switch to it at runtime | No shuffle of the big table. Fastest. Small side must fit in executor (and driver) memory |
| **Sort-merge join** | Shuffle both sides by join key, sort each partition, walk them together | Default for two large tables | Two shuffles + sorts. Robust, can spill |
| **Shuffle hash join** | Shuffle both sides, build a hash table per partition from the smaller side | When one side is much smaller per partition (and enabled/preferred) | One shuffle, no sort, needs memory |

FactSet example: joining 2 billion price rows to the 100k-row securities table → broadcast securities. Joining prices to 500 million estimate rows → sort-merge, ideally with both pre-filtered to the needed date range.

**Common traps / misconceptions:** broadcasting something that is "small" on disk but big in memory (Parquet compresses a lot) → executor OOM; joining on columns with different types (string vs bigint) forces casts and can prevent optimizations; NULL join keys all hash to the same partition (skew).

### 5.5 Data skew: salting and AQE skew join

**Definition.** **Data skew** is an uneven distribution of rows across keys, and therefore across partitions, so a few tasks process far more data than the others. The stage can't finish until its slowest task does, so skew turns a parallel job into a mostly serial one.

**Drill-down.**
- **Causes**:
  - **Hot keys**: a few very active entities (one mega-cap ticker with tick data, one company in 40,000 news articles).
  - **Null or default keys**: millions of rows with `entity_id = NULL` or `'UNKNOWN'` all hash to one partition.
  - **Power-law data**: most real-world entity data (news, filings, trades) is naturally long-tailed.
- **Effects**: **stragglers** (one task runs 50x longer), **spill** to disk, executor **OOM**, wasted cluster cost while other cores sit idle.
- **Detection**: Spark UI → Stages → task summary: median task 20 s, max 45 min; one task's shuffle read 100x the median; "199/200 tasks complete" for a long time. Then confirm with `df.groupBy(key).count().orderBy(F.desc("count")).show()`.
- **AQE skew join mechanism**: after the shuffle map stage, Spark knows each shuffle partition's real size. A partition larger than `skewedPartitionFactor` × median *and* above `skewedPartitionThresholdInBytes` is split into several sub-partitions; the matching partition on the other side is **replicated** to each sub-partition. Works for sort-merge (and in recent versions shuffle hash) joins; it does not fix skewed `groupBy` with non-combinable aggregations or a single giant group in `applyInPandas`.
- **Salting mechanism**: append a random "salt" 0..N-1 to the key on the big side so one hot key becomes N different keys spread over N partitions; replicate each row of the small side N times (one per salt) so every salted key still finds its match; join on (key, salt); drop the salt.

| Technique | Fixes | Cost / limitation |
|---|---|---|
| Filter / separately process null or junk keys | null/default-key skew | need to decide what those rows mean |
| Broadcast the small side | skewed joins with a small table | small side must fit in memory |
| AQE skew join | skewed sort-merge joins, automatically | joins only; needs AQE on |
| Salting | any skewed join; skewed aggregations (two-stage) | replicates the small side N times; more code |
| Isolate hot keys (split-and-union) | a handful of known hot keys | handle hot keys with broadcast, the rest normally |

**Theoretical example: salting one hot key.** Join `news` (big) to `entity_calibration` (small) on `entity_id`. Entity E1 has 1,000,000 news rows; every other entity has about 1,000.

```
WITHOUT salting:  hash(E1) -> partition 7.  Task 7 joins 1,000,000 rows; the others ~1,000 each.
                  Task 7 runs ~1000x longer -> the whole stage waits for it.

WITH salting (N = 4):
  big side:   E1 rows get a random salt 0..3  ->  (E1,0) ~250k  (E1,1) ~250k  (E1,2) ~250k  (E1,3) ~250k
  small side: E1's 1 calibration row is copied 4 times -> (E1,0) (E1,1) (E1,2) (E1,3)
  join on (entity_id, salt): the four (E1,salt) keys hash to (probably) four different partitions
  -> four tasks of ~250k rows each, running in parallel. The longest task is ~4x shorter.
  Cost: the small side became 4x bigger (every entity's rows x 4).
```

Pick N from the skew ratio (hot key rows ÷ typical partition rows), and salt only the hot keys if the small side is large.

**Analogy.** A supermarket with 20 checkouts where one customer has 400 items. Salting is splitting that customer's trolley across four checkouts.

**Fixes, in order of preference:**
1. **Filter or handle the bad key**: if the hot key is NULL or a placeholder, drop it or process it separately.
2. **Broadcast** the smaller side, so no shuffle by key happens at all.
3. **AQE skew join** (Spark 3.x, on by default with AQE): Spark detects oversized shuffle partitions at runtime and splits them into smaller sub-partitions, duplicating the matching part of the other side. Config: `spark.sql.adaptive.skewJoin.enabled`, `skewedPartitionFactor`, `skewedPartitionThresholdInBytes` (defaults roughly 5x the median and 256 MB; verify). It handles sort-merge joins, not every skewed operation.
4. **Salting**: add a random number 0..N-1 to the hot key on the big side, replicate the small side N times with each salt value, and join on (key, salt). For aggregations: aggregate by (key, salt) first, then by key.

```python
# Salting a skewed join: big news table vs company-level sentiment calibration table
N = 16
news_salted = news.withColumn("salt", (F.rand(seed=42) * N).cast("int"))
calib_salted = calib.crossJoin(spark.range(N).withColumnRenamed("id", "salt"))
joined = news_salted.join(calib_salted, ["entity_id", "salt"]).drop("salt")

# Two-stage aggregation for a skewed groupBy
partial = (news.withColumn("salt", (F.rand() * N).cast("int"))
               .groupBy("entity_id", "salt").agg(F.count("*").alias("c")))
final = partial.groupBy("entity_id").agg(F.sum("c").alias("article_count"))
```

(For plain `count`/`sum` aggregations Spark already does partial aggregation before the shuffle, so salting matters most for joins and for non-combinable aggregations like `collect_list`.)

**Common traps / misconceptions:** adding executors to a skewed job (the hot task still runs on one core); salting with `rand()` without a seed in a job that may be retried (a recomputed task can assign different salts; a seeded or deterministic salt like `hash(news_id) % N` is safer); forgetting that `NULL` keys never match in an inner join anyway, so you can often just filter them out first.

### 5.6 Caching

**Definition.** **Caching (persisting)** stores a computed DataFrame's partitions in executor memory and/or local disk after the first action that computes them, so later actions reuse them instead of re-executing the lineage from the source.

**Drill-down.**
- **Storage levels**:

| Level | Where | Notes |
|---|---|---|
| `MEMORY_ONLY` | executor memory | partitions that don't fit are recomputed when needed |
| `MEMORY_AND_DISK` | memory, overflow to disk | **default for `DataFrame.cache()`** |
| `DISK_ONLY` | local disk | when memory is tight but recompute is expensive |
| `*_2` variants | replicated on two executors | faster recovery, double space |
| `OFF_HEAP` | off-heap memory | needs off-heap configured |

- **Cache vs checkpoint vs write-and-read**: cache keeps lineage (lost partitions are recomputed); `checkpoint()` saves to reliable storage and **truncates** lineage; writing to Parquet and reading back is the explicit, debuggable version of checkpointing.
- **Eviction**: cached blocks are evicted (LRU) when execution needs memory, so caching too much causes recomputation and spills.

**Theoretical example.** A cleaned prices DataFrame takes 12 minutes to build from S3. Five feature jobs use it.
- Without cache: 5 actions × 12 minutes of rebuilding = 60 minutes of redundant work.
- With cache: 12 minutes once (plus a small cost to store), then the five actions read from memory/disk.
- If the cleaned data is 2 TB and the cluster has 500 GB of executor storage memory, `MEMORY_AND_DISK` spills most of it to local disk; still faster than S3 + recompute, but writing it to Parquet once may be simpler.

**Analogy.** Keeping a chopped-onion bowl on the counter because three dishes need onions, instead of chopping again for each dish. But a counter covered in bowls leaves no room to cook.

- Cache when the same DataFrame is used by **two or more actions** and is expensive to recompute (e.g. a cleaned, filtered prices table used for five different feature calculations).
- `cache()` is lazy: it only fills on the next action. For DataFrames, the default level is `MEMORY_AND_DISK`. `persist(StorageLevel.DISK_ONLY)` etc. for control.
- Always `unpersist()` when done.
- **Don't** cache everything "just in case": it takes memory away from execution (joins, sorts) and causes spills.
- `checkpoint()` / writing to Parquet and re-reading **cuts the lineage**, which helps very long iterative plans.

**Common traps / misconceptions:** calling `cache()` and never triggering an action (nothing is cached); caching a DataFrame used once; never calling `unpersist()` in long notebooks; caching before a filter instead of after.

### 5.7 repartition vs coalesce

**Definition.** **`repartition(n, cols)`** redistributes data into exactly `n` partitions with a full shuffle, optionally hash-partitioned by columns. **`coalesce(n)`** reduces the number of partitions by merging existing ones on the same executors without a shuffle. Both are different from **`partitionBy` on write**, which controls the folder layout of output files, not in-memory partitions.

**Drill-down.**
- **Hash repartitioning**: `repartition(200, "security_id")` puts all rows of a security in the same partition (useful before per-key operations or a partitioned write).
- **Range repartitioning**: `repartitionByRange(200, "trade_date")` gives sorted, non-overlapping ranges (useful for ordered output files).
- **Coalesce mechanism**: merges neighbouring partitions locally; cheap but can be uneven, and it can reduce the parallelism of the *preceding* computation because Spark doesn't add a stage boundary.
- **`df.write.partitionBy("trade_date")`**: one folder per date value on disk. The number of files per folder = the number of in-memory partitions that contain that date. That's why `repartition("trade_date")` before `write.partitionBy("trade_date")` gives about one file per folder.

**Theoretical example.** 6 partitions with row counts [10, 10, 10, 10, 10, 50] on 2 executors.

```
coalesce(3):    merges neighbours on the same executor, no network
                -> e.g. [20, 20, 60]   (fast, but uneven; the 60 task is the straggler)

repartition(3): full shuffle, round-robin / hash
                -> [33, 33, 34]        (balanced, but all 100 rows crossed the network)
```

Use coalesce when you just want fewer output files from already-balanced partitions; repartition when balance or key co-location matters.

**Analogy.** Coalesce is pushing neighbouring desks together. Repartition is reassigning everyone to new rooms from scratch.


| | `repartition(n)` or `repartition(n, "col")` | `coalesce(n)` |
|---|---|---|
| Shuffle? | Yes, full shuffle | No (merges existing partitions locally) |
| Can increase partitions? | Yes | No, only decrease |
| Balance | Even sizes (or co-located by column) | Can be uneven |
| Use for | More parallelism; co-locating by key before a write | Reducing the output file count cheaply at the end |

**Common traps / misconceptions:** `coalesce(1)` before write looks harmless, but Spark may push it upstream so the *whole last stage* runs on one core. If the preceding work is heavy, `repartition(1)` (with a shuffle) can actually be faster. Better still, don't write one file.

**Common traps / misconceptions (repartition/coalesce):** confusing `repartition` with `write.partitionBy`; calling `repartition(n)` with a tiny n on a huge dataset (giant partitions, spills); `repartition` without a column before a partitioned write (every task writes a file into every folder).

### 5.8 The small-files problem

**Definition.** The **small-files problem** is the performance and cost penalty when a dataset is stored as a very large number of files that are much smaller than the optimal size (roughly 128 MB to 1 GB for Parquet). Per-file overhead, not data volume, then dominates read time.

**Drill-down.** Where the per-file overhead comes from:
- **Object store requests**: each file needs at least one GET (often several: Parquet reads the footer first, then column chunks), and listing large prefixes takes many LIST calls. S3 request latency is tens of milliseconds per request, and requests cost money.
- **Metadata**: each Parquet file has a footer with schema and statistics that must be read and parsed. The query planner (or Spark driver) tracks every file.
- **Scheduling**: Spark may create a task per file (or small group of files); thousands of tiny tasks spend more time starting than working.
- **Poor compression and statistics**: tiny files compress worse and have tiny row groups, so predicate pushdown skips less.
- **HDFS** (on-cluster storage): every file costs NameNode memory.
- **Compaction**: rewriting many small files into fewer large ones, ideally sorted by a common filter column.

**Theoretical example (illustrative).** One day of prices for 100,000 securities, about 5 GB.

```
Layout A: partitionBy("trade_date", "security_id")
          -> 100,000 folders x 1 file of ~50 KB = 100,000 files for ONE day
          A 1-year query: 252 days x 100,000 = 25 million files.
          Even at 1,000 parallel file opens of ~20 ms each, just opening them takes ~500 s
          before any data is processed, plus millions of paid requests.

Layout B: partitionBy("trade_date"), ~20 files of 250 MB per day, sorted by security_id
          1-year query: 252 x 20 = 5,040 files. Opening overhead is negligible;
          row-group stats on security_id still let a single-security query skip most data.
```

**Analogy.** Moving house with 10,000 shoe boxes instead of 100 big boxes: the truck isn't fuller, but loading takes forever.

**Causes:** streaming writes every few seconds; `partitionBy("trade_date", "security_id")` (100k securities × days = millions of folders); many Spark tasks each writing a small file into every partition folder.

**Fixes:**
- Aim for files of roughly **128 MB to 1 GB** of Parquet.
- `df.repartition("trade_date").write.partitionBy("trade_date")...` so each date folder gets one or a few files; `maxRecordsPerFile` to cap size.
- Don't partition by high-cardinality columns.
- **Compaction jobs**: Delta `OPTIMIZE`, Iceberg `rewrite_data_files` procedure, or a nightly Spark/Glue job that rewrites a partition.
- AQE partition coalescing reduces small shuffle outputs.

**Common traps / misconceptions:** "partition by everything we filter on" (creates the problem); compacting while writers are still adding files to the same partition on plain S3 (readers may see duplicates; table formats make compaction atomic); treating `coalesce(1)` as the fix (one huge file, one-core write).

### 5.9 UDFs vs built-in functions vs pandas UDFs

**Definition.** A **UDF (user-defined function)** is custom code applied to column values when no built-in function does the job. In PySpark, a **Python UDF** is called once per row in a separate Python process; a **pandas UDF** (vectorized UDF) receives batches of rows as pandas Series, transferred in the Apache Arrow format. **Built-in functions** run inside the JVM and are optimised by Catalyst.

**Drill-down.**
- **Built-in path**: `F.upper`, `F.regexp_extract`, `F.when`... are part of the plan; Catalyst can reorder and push them down, and whole-stage codegen compiles them into the stage's generated code. Data never leaves the JVM.
- **Python UDF path** (per row): executor JVM → serialize row (pickle) → socket → Python worker → your function → pickle result → back to JVM. Catalyst treats the UDF as a black box (no pushdown through it, no codegen). Also: Python workers use memory outside the JVM heap (memoryOverhead).
- **pandas UDF path**: same Python worker, but rows move in Arrow record batches (columnar, near zero-copy into pandas), and your code is vectorized over the Series. Batch size: `spark.sql.execution.arrow.maxRecordsPerBatch` (default 10,000).
- **Kinds of pandas-based functions**:

| API | Input → output | Use for |
|---|---|---|
| `@pandas_udf` Series → Series | column batch → same-length column | vectorized transforms |
| `@pandas_udf` Iterator[Series] → Iterator[Series] | stream of batches | expensive setup once per partition (load a model) |
| `@pandas_udf` Series → scalar (grouped agg) | group column → one value | custom aggregations |
| `groupBy().applyInPandas(f, schema)` | whole group as DataFrame → DataFrame | per-security logic needing all its rows |
| `mapInPandas(f, schema)` | iterator of DataFrames → iterator | batch inference, parsing per partition |

| | Built-in | pandas UDF | Python UDF |
|---|---|---|---|
| Runs in | JVM | Python worker, Arrow batches | Python worker, row by row |
| Catalyst optimisation | full | none inside | none inside |
| Relative speed | fastest | medium | slowest |
| Use when | always if possible | Python libs, vectorizable logic, ML inference | truly row-wise logic, tiny data |

**Theoretical example (illustrative).** Cleaning tickers on 100 million rows.
- Built-in `F.upper(F.trim("ticker"))`: one generated loop in the JVM.
- Python UDF: 100 million round trips of pickle → Python call → pickle. Even at a few microseconds each, that's hundreds of CPU-seconds of pure overhead, spread over executors.
- pandas UDF: 100 million / 10,000 = 10,000 Arrow batches; each batch is one vectorized `str.upper()` call. Overhead per batch, not per row.

**Analogy.** Built-ins are machines already in the factory. A pandas UDF is sending a pallet of parts to an outside workshop and getting the pallet back. A Python UDF is sending each screw to the workshop in its own envelope.

```python
import pandas as pd
from pyspark.sql.functions import pandas_udf, udf
from pyspark.sql.types import DoubleType, StringType

# 1. Best: built-in
df = df.withColumn("ticker_clean", F.upper(F.trim("ticker")))

# 2. Avoid: row-at-a-time Python UDF
@udf(StringType())
def clean_slow(t):
    return t.strip().upper() if t else None

# 3. OK when you need Python logic: pandas UDF on Arrow batches
@pandas_udf(DoubleType())
def winsorize(x: pd.Series) -> pd.Series:
    lo, hi = x.quantile(0.01), x.quantile(0.99)   # note: quantiles per batch, not global!
    return x.clip(lo, hi)

# 4. Grouped map: run arbitrary pandas per group (e.g. per security)
def per_security(pdf: pd.DataFrame) -> pd.DataFrame:
    pdf = pdf.sort_values("trade_date")
    pdf["ma_20"] = pdf["close"].rolling(20, min_periods=20).mean()
    return pdf

out = prices.groupBy("security_id").applyInPandas(
    per_security, schema="security_id long, trade_date date, close double, ma_20 double")
```

Notes: Spark 3.5+ also supports Arrow-optimized regular Python UDFs (`useArrow=True`; verify). `applyInPandas` loads **one whole group into one Python worker's memory**, so a skewed group can OOM it. Calling an LLM or embedding API inside a UDF is possible but think about rate limits, retries and cost per row; usually better done in a separate service with batching.

**Common traps / misconceptions:** pandas UDF quantiles or normalisation computed per *batch* rather than globally (see the `winsorize` comment); loading a model inside a Series→Series pandas UDF (reloaded for every batch; use the Iterator variant); returning a different number of rows from a Series→Series UDF (it must match).

### 5.10 Reading the Spark UI

**Definition.** The **Spark UI** is the web interface (port 4040 on the driver while running; the Spark History Server afterwards; also available from EMR, Glue and Databricks consoles) that shows the jobs, stages, tasks, SQL plans, storage and executors of an application, with timing and I/O metrics.

**Drill-down: key metrics, each defined.**
- **Duration**: wall-clock time of a task. Compare max vs median.
- **Input size / records**: bytes read from the source.
- **Shuffle write**: bytes a task wrote for the next stage. **Shuffle read**: bytes a task fetched from previous stages.
- **Spill (memory) / spill (disk)**: data that didn't fit in execution memory and was written to disk (memory = size before serialization, disk = size on disk). Spill means partitions are too big for the memory available.
- **GC time**: time the JVM spent in garbage collection. More than about 10% of task time suggests memory pressure.
- **Scheduler delay / task deserialization time**: overhead before a task starts; large values suggest too many tiny tasks or a big closure/broadcast.
- **Locality level**: PROCESS_LOCAL / NODE_LOCAL / ANY: how close the task ran to its data.

**Theoretical example: reading three task summaries.**

```
                     min     25th    median   75th    max      shuffle read (max / median)
Stage A (skew):      8 s     15 s    18 s     21 s    44 min   9.8 GB / 95 MB
Stage B (too big):   9 min   10 min  11 min   12 min  13 min   spill disk 4 GB per task
Stage C (too tiny):  0.1 s   0.1 s   0.2 s    0.2 s   0.4 s    40,000 tasks, scheduler delay ~ duration
```

- A: max far above median, and shuffle read 100x the median → **skew** (5.5).
- B: all tasks uniformly slow with spill → partitions too large: raise shuffle partitions or memory.
- C: tens of thousands of tiny tasks → small files or too many shuffle partitions: compact input, let AQE coalesce, lower partitions.


What to look at, in order:
1. **Jobs / SQL tab**: which query or job took the time; the SQL tab shows the physical plan with row counts per operator (did the join really broadcast? did a filter remove what you expected?).
2. **Stages tab**: the slowest stage. Check **shuffle read/write size**, **spill (memory)/spill (disk)** (spill means not enough execution memory), and **input size**.
3. **Task summary metrics** (min / 25th / median / 75th / max): **max far above median = skew**. All tasks equally slow = not enough parallelism or too much data per task.
4. **Executors tab**: **GC time** (high = memory pressure), failed tasks, lost executors (often OOM or spot reclamation).
5. **Storage tab**: what's cached and how much of it actually fits in memory.
6. **Environment tab**: confirm the configs you think you set are actually set.

**Common traps / misconceptions:** looking only at the Jobs tab (the useful detail is in Stages and SQL); reading average task time instead of the max/median spread; forgetting that the UI of a finished job is only in the History Server if event logging was enabled.

### 5.11 Memory tuning basics

**Definition.** **Spark memory tuning** is sizing executors and the driver (cores, heap and overhead memory) and choosing partition sizes so that tasks have enough memory for their joins, aggregations and caches without spilling excessively, running out of memory, or wasting cluster capacity.

**Drill-down: the key terms.**
- **Reserved memory**: about 300 MB of heap set aside for Spark internals.
- **Unified memory** = (heap − reserved) × `spark.memory.fraction` (default 0.6). Shared between:
  - **Execution memory**: buffers for shuffles, joins, sorts, aggregations (per running task).
  - **Storage memory**: cached data and broadcast variables. `spark.memory.storageFraction` (default 0.5) is the part of unified memory protected from eviction.
  - They borrow from each other; execution can evict cached blocks, storage cannot evict execution memory.
- **User memory**: the remaining heap, for your own data structures and UDF objects in the JVM.
- **memoryOverhead**: off-heap, outside the JVM heap: JVM internals, network buffers, and Python workers. Default 10% of executor memory, minimum 384 MB (verify for your platform).
- **Per-task memory**: execution memory is shared among the tasks running concurrently in the executor, so more cores per executor = less memory per task.

**Theoretical example: sizing executors on one node (classic rule of thumb; managed platforms often preconfigure this, verify).** Worker node: 16 vCPU, 128 GB RAM.

```
Leave 1 core and ~8 GB for the OS and node daemons  -> 15 cores, ~120 GB usable
5 cores per executor                                -> 3 executors per node
Memory per executor container: 120 / 3              -> ~40 GB
  of which memoryOverhead (~10%)                    -> ~4 GB
  spark.executor.memory (heap)                      -> ~36 GB
Unified memory: (36 GB - 0.3 GB) x 0.6              -> ~21.4 GB shared by 5 concurrent tasks
                                                       -> ~4 GB execution memory per task (if no cache)
```

If a shuffle partition needs 10 GB to sort or hash, that task spills heavily or fails. Fix by making partitions smaller (more shuffle partitions, AQE), not only by adding memory. For a PySpark job with pandas UDFs, the Python workers live in the ~4 GB overhead, so raise `memoryOverhead` (or reduce the Arrow batch size) when YARN kills containers.


**Executor memory layout (simplified):**
- `spark.executor.memory`: JVM heap. Within it, **unified memory** (`spark.memory.fraction`, default 0.6 of heap minus a reserve) is shared between **execution** (shuffles, joins, sorts, aggregations) and **storage** (cache). Execution can evict cached blocks.
- `spark.executor.memoryOverhead`: off-heap memory for the JVM itself, network buffers, and **Python worker processes**. PySpark jobs with pandas UDFs often die from overhead, not heap. On YARN you see "Container killed ... exceeding memory limits".
- `spark.executor.cores`: commonly 4 to 5 per executor; too many cores per executor causes GC and I/O contention, too few wastes memory overhead.
- **Driver memory**: matters if you `collect()`, `toPandas()` or broadcast large tables. Never collect a big DataFrame to the driver.

**Common OOM causes and fixes:**
| Symptom | Likely cause | Fix |
|---|---|---|
| Driver OOM | `collect()`/`toPandas()` on large data; huge broadcast | Write to S3 instead; `limit`; reduce broadcast |
| One executor OOM, others fine | Skewed partition | Salting / AQE skew join / handle hot key |
| Many executors spill and OOM | Partitions too large | More shuffle partitions; `maxPartitionBytes`; more memory |
| Container killed by YARN | Off-heap/Python memory | Raise `memoryOverhead`; smaller Arrow batch size (`spark.sql.execution.arrow.maxRecordsPerBatch`) |
| High GC time | Too many objects in heap | Fewer cores per executor, more executors; avoid caching unnecessary data |

**Common traps / misconceptions:** "just give it more memory" for every OOM (skew and giant partitions need data fixes); one huge executor per node (GC pauses and HDFS/S3 client contention); setting `spark.executor.memory` close to the node's full RAM and forgetting overhead.

### 5.12 EMR vs Glue vs Databricks

**Definition.** These are three ways to run Spark on AWS. **Amazon EMR** is a managed big-data cluster service where you control the cluster (or use EMR Serverless). **AWS Glue** is a serverless ETL service that runs Spark jobs sized in DPUs and integrates with the Glue Data Catalog. **Databricks** is a third-party lakehouse platform with managed Spark, Delta Lake, notebooks, a governance catalog (Unity Catalog) and an optimised engine (Photon).

**Drill-down.** Key terms: **DPU** (Data Processing Unit, Glue's unit of compute, roughly 4 vCPU and 16 GB; billed per DPU-hour, verify current pricing); **job bookmarks** (Glue's built-in tracking of already-processed input for incremental runs); **EMR Serverless** (submit Spark jobs without managing a cluster); **spot instances** (cheap interruptible EC2 capacity, ideal for EMR task nodes); **Photon** (Databricks' vectorized C++ engine for Spark SQL/DataFrames).

**Theoretical example: picking one.** (a) A 20-minute nightly job converting vendor CSVs to Parquet → Glue: no cluster, catalog integration. (b) A 6-hour weekly backfill over 50 TB with careful tuning → EMR on spot instances, where you control instance types and cost. (c) A data-science team building features and models collaboratively on Delta tables → Databricks.


| | Amazon EMR | AWS Glue | Databricks |
|---|---|---|---|
| What | Managed Hadoop/Spark clusters (EMR on EC2, EMR on EKS, EMR Serverless) | Serverless Spark ETL (+ Data Catalog, crawlers) | Managed lakehouse platform on AWS/Azure/GCP |
| Control | High: instance types, spot, configs | Low: pick worker type and count (DPUs) | Medium-high, plus serverless options |
| Good for | Big, long, tuned workloads; cost control with spot | Simple to medium ETL, catalog integration, incremental via job bookmarks | Teams wanting notebooks, Delta Lake, Unity Catalog, Photon engine, ML tooling |
| Watch out | You own tuning and patching | Less tuning room; cost per DPU-hour for long jobs; startup time | Platform cost; vendor features |

**Common traps / misconceptions:** comparing EMR, Glue and Databricks on list price per hour only (startup time, idle time and engineer time dominate); Glue for long, heavily tuned jobs where you need control; ignoring spot interruption handling on EMR.

### 5.13 DuckDB: the single-machine option

**Definition.** **DuckDB** is an in-process analytical (OLAP) SQL database: a library that runs inside your Python process, with no server, and executes queries with a columnar, vectorized, multi-threaded engine. It queries Parquet, CSV and JSON files directly (local or on S3), and can spill to disk for larger-than-memory workloads.

**Drill-down.**
- **In-process**: like SQLite, it's linked into your program. No network hop, no server to run; results can be returned as pandas, Polars or Arrow with little copying.
- **Vectorized execution**: operators process batches (vectors) of values at a time, not single rows, which suits modern CPUs.
- **Morsel-driven parallelism**: work is split into small chunks (morsels) distributed across threads.
- **Out-of-core**: large sorts, joins and aggregations spill to a temp directory instead of failing (bounded by `memory_limit`).
- **Extensions**: `httpfs` (S3/HTTP), `iceberg`, `delta`, `postgres` scanner, `spatial`, full-text search, `vss` (vector similarity, verify maturity).
- **Concurrency model**: one process can write to a database file at a time; many readers are fine. It's not a multi-user server.

| | DuckDB | SQLite | PostgreSQL | Athena |
|---|---|---|---|---|
| Workload | analytics (OLAP) | transactions (OLTP), embedded | OLTP (+ moderate analytics) | analytics on S3 |
| Storage | columnar | row | row | your files on S3 |
| Deployment | library in your process | library | server | serverless AWS service |
| Scale | one machine | one machine | one primary (+ replicas) | distributed, managed |
| Cost model | your machine | your machine | your server | per TB scanned |

**Theoretical example.** A researcher wants the 20-day moving average for every security over 2026 from 200 GB of Parquet on S3 (2 billion rows). With DuckDB on a 32-core, 128 GB EC2 instance: partition pruning on `trade_date` reads only 2026 folders, projection reads 3 columns, the window function's sort spills to local NVMe if needed. No cluster, no catalog, one Python script. The same in Spark means starting a cluster, configuring it, and paying for idle time.

**Analogy.** SQLite is a pocket notebook for jotting records; DuckDB is a pocket calculator built for crunching big tables; Spark is renting a whole accounting firm.

```python
import duckdb

con = duckdb.connect()
con.sql("INSTALL httpfs; LOAD httpfs;")
con.sql("CREATE SECRET (TYPE s3, PROVIDER credential_chain);")   # use AWS credentials chain

top = con.sql("""
    SELECT security_id, trade_date, close,
           AVG(close) OVER (PARTITION BY security_id ORDER BY trade_date
                            ROWS BETWEEN 19 PRECEDING AND CURRENT ROW) AS ma_20
    FROM read_parquet('s3://lake/silver/prices/trade_date=2026-*/*.parquet',
                      hive_partitioning = true)
    QUALIFY ROW_NUMBER() OVER (PARTITION BY security_id ORDER BY trade_date DESC) = 1
""").pl()             # result as a Polars DataFrame (.df() for Pandas)

# Point-in-time join in one line
con.sql("""
    SELECT p.*, f.value AS eps
    FROM prices p ASOF JOIN eps f
      ON p.security_id = f.security_id AND p.trade_date >= f.report_date
""")
```

**Common traps / misconceptions:** using DuckDB as a shared multi-writer application database; assuming it's "only for small data" (it handles hundreds of GB on one machine); forgetting to set `memory_limit` and `temp_directory` in containers with small memory limits.

### 5.14 Choosing: Pandas vs Polars vs DuckDB vs Spark

**Definition.** Choosing a processing engine means matching the workload's data size, shape (SQL vs DataFrame vs custom Python), latency and operational constraints to the simplest engine that meets them, because every step up (single core → multi-core → cluster) adds cost and operational complexity.

**Drill-down: the decision criteria.**
- **Data size vs one machine**: in-memory (Pandas), larger-than-memory but one machine (Polars streaming, DuckDB spilling), beyond one machine (Spark).
- **Interface**: SQL-shaped work (DuckDB, Spark SQL) vs DataFrame/feature code (Polars, Pandas, PySpark DataFrames).
- **Parallelism**: single core (mostly Pandas) → all cores (Polars, DuckDB) → many machines (Spark).
- **Ecosystem needs**: scikit-learn, statsmodels, plotting expect Pandas/NumPy (Polars converts cheaply via Arrow).
- **Operations**: libraries need nothing; Spark needs a cluster or a managed service, tuning, and monitoring.
- **Team and platform**: if the organisation already runs Databricks or EMR, Spark jobs fit its scheduling, governance and catalog.

**Theoretical example: three workloads, walked through.**
1. *Build features for a model from 3 GB of fundamentals and pass them to scikit-learn.* Fits in memory, needs the ML ecosystem → **Pandas** (or Polars, then `to_pandas()`).
2. *Daily job computing returns, moving averages and joins over 150 GB of Parquet prices.* Too big for comfortable Pandas, fits one big machine with streaming/spilling → **Polars lazy** or **DuckDB** on one large EC2/ECS task.
3. *Reprocess 40 TB of tick data and join it to 5 TB of quotes.* Needs distributed shuffles → **Spark** on EMR/Glue/Databricks.
Decision questions in order: Does it fit on one machine (even with spilling)? Is it SQL-shaped or DataFrame-shaped? Does the team already run a platform? What does a run cost?


| | Pandas | Polars | DuckDB | Spark |
|---|---|---|---|---|
| Sweet-spot data size | up to a few GB in memory | up to tens or hundreds of GB on one machine (streaming) | similar to Polars, SQL-first, spills to disk | hundreds of GB to PBs, many machines |
| Interface | Python DataFrame | Python DataFrame (expressions) | SQL (+ Python relational API) | DataFrame + SQL |
| Parallelism | mostly single core | all cores | all cores | cluster |
| Ops overhead | none | none | none | cluster to run, tune, pay for |
| Best for | ML ecosystem glue, small data, notebooks | fast pipelines on one box | ad-hoc SQL on Parquet/S3, local analytics, tests | huge joins, org-wide lake jobs, streaming |

**What to say:** "I pick the smallest tool that fits. A single large EC2 instance has hundreds of GB of RAM and dozens of cores, and Polars or DuckDB on Parquet handle most datasets up to that size with no cluster to manage. When data is multi-terabyte, needs distributed joins, or the team's platform is already Databricks or EMR, Spark is the right choice. Pandas stays for small data and ML library compatibility."

(The rough data-size boundaries above are rules of thumb, not hard limits. Benchmark on the real workload.)

**Common traps / misconceptions:** choosing Spark because the data "might grow" (start simple, migrate when measured); assuming Pandas scales because the sample fit in memory; mixing engines without a shared format (use Parquet/Arrow so they interoperate).

### 5.15 Spark and DuckDB Q&A

#### Basic

**Q64. What do the driver and executors do?**
The driver runs my PySpark program, builds and optimizes the plan, splits it into tasks, and schedules them; executors are worker processes that run those tasks on partitions and hold cached and shuffle data. The driver should only handle small results. If I `collect()` a big DataFrame, the driver runs out of memory.

**Q65. What's the difference between a transformation and an action?**
Transformations like `filter`, `select` and `join` are lazy: they just add steps to the plan. Actions like `count`, `write` and `collect` trigger execution. Laziness lets the Catalyst optimizer see the whole query and push filters down, prune columns, and choose join strategies before anything runs.

**Q66. What is a partition in Spark?**
A partition is a chunk of the data that one task processes on one core. The number and size of partitions decide parallelism: too few and cores sit idle or tasks run out of memory, too many and scheduling overhead dominates. A common target is about 100 to 200 MB per partition and at least 2 to 3 times as many partitions as cores.

**Q67. What is a shuffle and why is it expensive?**
A shuffle redistributes data across executors by key so that all rows with the same key end up together, which is needed for groupBy, joins, distinct and sorts. It's expensive because data is serialized, written to local disk, sent over the network, and read again. Most Spark tuning comes down to avoiding shuffles or making them smaller.

**Q68. Narrow vs wide transformations?**
Narrow transformations, like filter and withColumn, compute each output partition from one input partition with no data movement. Wide transformations, like groupBy and join, need data from many partitions and so cause a shuffle and a new stage. Stage boundaries in the Spark UI are exactly where the wide transformations are.

**Q69. What are a job, a stage and a task?**
A job is all the work triggered by one action; it's split into stages at every shuffle; and each stage runs one task per partition, each task on one core. So if a job reads 800 partitions and does one groupBy, you get a job with two stages: 800 tasks in the first and, say, 200 in the second.

**Q70. RDD vs DataFrame?**
An RDD is Spark's low-level distributed collection of arbitrary objects, with no schema, so Spark can't optimise inside your functions; a DataFrame is a distributed table with a schema whose operations go through the Catalyst optimizer and code generation. In PySpark, DataFrames are much faster and are the standard API; RDDs are mostly legacy or for rare low-level needs.

#### Intermediate

**Q71. When does Spark use a broadcast join, and when should you force one?**
Spark broadcasts automatically when one side is estimated below `spark.sql.autoBroadcastJoinThreshold`, 10 MB by default, and AQE can switch to broadcast at runtime once it sees actual sizes. I force it with `F.broadcast(df)` when I know the small side is small, like 100k securities joined to billions of price rows, because it avoids shuffling the big table. I'm careful that "small" means small in memory, not compressed on disk.

**Q72. Explain sort-merge join.**
Both tables are shuffled by the join key so matching keys land in the same partition, each partition is sorted, and then Spark walks the two sorted lists together. It's the default for two large tables because it scales and can spill to disk. Its cost is two shuffles plus sorting, so I filter and select columns before the join.

**Q73. repartition vs coalesce?**
`repartition` does a full shuffle and can increase or decrease partitions and balance them, optionally by a column; `coalesce` only decreases partitions by merging them without a shuffle. I use `coalesce` to cut the number of output files cheaply, and `repartition` by the partition column before a partitioned write. `coalesce(1)` can collapse the upstream stage's parallelism, so I avoid it on heavy jobs.

**Q74. When should you cache a DataFrame?**
When the same expensive DataFrame is reused by more than one action, like a cleaned price table feeding several feature computations. Caching is lazy, so it fills on the first action, and I unpersist when done. I don't cache by default, because cached data competes with execution memory and can cause spills.

**Q75. Why avoid Python UDFs, and what's a pandas UDF?**
A Python UDF processes one row at a time and moves every row between the JVM and a Python worker, and Catalyst can't optimize inside it. A pandas UDF moves data in Arrow batches and runs vectorized pandas code, which is much faster. Built-in functions are faster still, so my order is: built-in first, then pandas UDF, and a row UDF only as a last resort.

**Q76. What is AQE?**
Adaptive Query Execution re-optimizes a query at runtime using real statistics from completed shuffle stages. It does three main things: coalesces small shuffle partitions, switches sort-merge joins to broadcast when one side turns out small, and splits skewed partitions in joins. It's on by default since Spark 3.2, and it reduces how often you need to hand-tune `shuffle.partitions`.

**Q77. When would you choose DuckDB over Spark?**
When the data fits on one machine, even if it doesn't fit in memory, and I mainly need SQL over Parquet or CSV, for example ad-hoc analysis over a few hundred GB of price history on S3, or fast tests of pipeline logic. There's no cluster to start, it's very fast on a single node, and it has finance-friendly features like `ASOF JOIN`. Spark wins when the data or the join really needs many machines, or for streaming.

**Q78. What is the Catalyst optimizer?**
Catalyst is Spark SQL's query optimizer. It resolves the plan against the schema, applies rule-based rewrites such as predicate pushdown and column pruning, chooses physical strategies like broadcast versus sort-merge joins using statistics, and generates compiled code for each stage. It's the reason DataFrame code written in Python runs at JVM speed, and the reason Python UDFs, which it can't see into, are slow.

**Q79. Difference between `repartition` and `write.partitionBy`?**
`repartition` changes how rows are distributed across in-memory partitions, with a shuffle; `write.partitionBy` decides the folder layout on storage, one folder per value of the column. They work together: `repartition("trade_date")` followed by `write.partitionBy("trade_date")` gives roughly one file per date folder instead of one file per task per folder.

#### Advanced

**Q80. What is data skew and how do you fix it?**
Skew is when a few keys hold most of the rows, so one task processes a giant partition while the rest sit idle. I spot it in the Spark UI when the max task time or shuffle read is far above the median. Fixes in order: remove or separately handle hot keys like NULL, broadcast the smaller side, rely on AQE skew-join splitting, and if needed salt the key by adding a random suffix on the big side and replicating the small side.

**Q81. How do you fix the small-files problem?**
Write fewer, larger files, roughly 128 MB to 1 GB each, by repartitioning on the partition column before writing and not partitioning on high-cardinality columns. For data that arrives in many small pieces, like streaming or per-document outputs, I run compaction: Delta `OPTIMIZE`, Iceberg `rewrite_data_files`, or a nightly rewrite job. It matters because engines like Athena and Spark spend more time listing and opening small files than reading them.

**Q82. Explain executor memory and memoryOverhead in PySpark.**
Executor memory is the JVM heap, mostly a unified region shared between execution (joins, sorts, shuffles) and storage (cache). memoryOverhead is outside the heap and covers JVM internals, network buffers and the Python worker processes. That last part is why PySpark jobs with pandas UDFs often get killed by YARN even though the heap looks fine. Fixes are raising overhead, reducing Arrow batch size, or using built-in functions.

**Q83. Spark 4: anything notable?**
Spark 4.0, released in 2025, turns on ANSI SQL mode by default, so bad casts and overflows raise errors instead of silently returning NULL, adds a VARIANT type for semi-structured JSON, and improves Spark Connect and the Python Data Source API (verify specifics before quoting). The practical impact is that jobs upgraded from 3.x can start failing on dirty data that used to become NULL, so upgrades need testing.

#### Scenario

**Q84. "One Spark task runs forever while the other 199 finished." What do you do?**
That's almost always skew. I'd open the stage in the Spark UI and compare the slow task's shuffle-read size and record count to the median. Then I'd find the hot key with a quick `groupBy(key).count().orderBy(desc)`: often it's NULL, a default like "UNKNOWN", or one very active ticker. Fixes: filter or separately process the hot key, broadcast the other side if it's small, make sure AQE skew join is on, or salt the key. If it's a `collect_list` or `applyInPandas` on one giant group, I redesign that step, because no setting splits a single group. `[your example]`

**Q85. "A Glue/Spark job writing to S3 produces 400,000 files and Athena queries on it are slow." Fix it.**
The job writes one file per task per partition folder. I'd repartition by the output partition column before writing so each folder gets a few large files, cap size with `maxRecordsPerFile`, and check that we're not partitioning by something high-cardinality like security_id. Then I'd compact the existing data once. If the table is Iceberg or Delta, I'd schedule regular compaction. I'd confirm the improvement with Athena's "data scanned" and runtime.

---

## 6. Storage formats, table formats and the S3 data lake

### 6.1 File formats: CSV, JSON, Parquet, Avro, ORC

**Definition.** A **file format** defines how records are encoded as bytes on disk. **Row-oriented** formats (CSV, JSON, Avro) store each record's fields together; **column-oriented** formats (Parquet, ORC) store each column's values together, which favours analytical reads.

**Drill-down.**
- **CSV**: plain text, one line per row, delimiter-separated. No schema, no types (everything is a string until parsed), quoting and encoding ambiguities, no compression of its own. Universal.
- **JSON / JSON Lines (NDJSON)**: text with nested structures; JSON Lines puts one JSON object per line so files can be split and streamed. Self-describing keys repeated on every record (verbose). Great for APIs, logs, LLM outputs.
- **Avro**: binary, row-oriented, **schema stored with the data** (in the file header) and defined in JSON. Strong **schema evolution** rules (add a field with a default, etc.). Standard for Kafka messages with a schema registry, and for write-heavy landing zones.
- **Parquet**: binary, columnar, with per-column encodings, compression and **min/max statistics**, plus nested types. The default for data lakes and analytics (Spark, Athena, Redshift Spectrum, Snowflake, DuckDB, Polars).
- **ORC**: columnar, similar ideas to Parquet (stripes, indexes, bloom filters), strongest in the Hive ecosystem.
- **Splittable**: whether one big file can be read in parallel by several tasks. Parquet, ORC and Avro are; a single gzip-compressed CSV is not (gzip streams must be read from the start).
- **Schema-on-read vs schema-on-write**: CSV/JSON are interpreted when read (errors appear late); Avro/Parquet carry a schema written at write time.

| | CSV | JSON Lines | Avro | Parquet | ORC |
|---|---|---|---|---|---|
| Layout | row | row | row | column | column |
| Schema | none | implicit | embedded, explicit | embedded | embedded |
| Types | strings | basic JSON types | rich | rich + nested | rich + nested |
| Compression | external (gzip) | external | block-level | per column, very good | per column, very good |
| Splittable | yes if uncompressed | yes if uncompressed | yes | yes | yes |
| Column pruning / pushdown | no | no | no | yes | yes |
| Schema evolution | n/a | loose | strong rules | add/rename columns (engine-dependent) | similar |
| Best for | vendor exchange, small exports | APIs, logs, LLM/document metadata | streaming, Kafka, landing writes | analytics, lake tables | Hive-centric stacks |

**Theoretical example: the same 1 million price rows (illustrative).** As CSV, maybe 60 MB, and `SELECT AVG(close)` must read and parse all 60 MB as text. As Parquet with snappy, maybe 15 MB (dates and tickers compress well), and the query reads only the `close` column, maybe 3 MB, already typed. As JSON Lines, maybe 120 MB because every row repeats `"security_id":`, `"close":`...

**Analogy.** CSV is a handwritten ledger anyone can read. Avro is a printed form with the field labels on the cover page. Parquet is a filing cabinet with one drawer per column, plus a label on each folder saying the smallest and largest value inside.

**Common traps / misconceptions:** "Parquet is always better" (for writing single records frequently or for streaming, Avro or JSON is better; Parquet files are immutable and want big batches); reading CSV without explicit types (leading zeros in CIKs and CUSIPs are lost, `"NA"` becomes null); storing money as float in any format when exact decimals are required (use DECIMAL).

### 6.2 Columnar storage and Parquet internals: row groups and predicate pushdown

**Definition.** **Columnar storage** stores all values of a column contiguously, so a query reads only the columns it needs and similar values compress well. **Predicate pushdown** is pushing a query's filter into the storage reader so it can skip data that cannot match, using metadata such as per-row-group min/max statistics, without reading or decompressing it.

**Drill-down: the Parquet file, top to bottom.**

```
Parquet file
├── Row group 1   (a horizontal slice of rows, e.g. ~128 MB or ~1M rows)
│   ├── Column chunk: security_id   → pages (data pages, optional dictionary page)
│   ├── Column chunk: trade_date    → pages
│   ├── Column chunk: close         → pages
│   └── Column chunk: volume        → pages
├── Row group 2
│   └── ...
└── Footer (file metadata): schema, row-group locations, and for every column chunk:
                            min, max, null_count, encodings, compressed size
```

- **Row group**: a horizontal partition of rows inside the file. The unit of skipping and of parallel reading. Size is set by the writer (PyArrow sets it by row count; Spark/parquet-mr by bytes, commonly 128 MB; verify defaults for your writer version).
- **Column chunk**: one column's data within one row group.
- **Page**: the smallest unit of encoding/compression inside a column chunk (typically about 1 MB). Newer writers can also write a **page index** (column index + offset index) with per-page min/max, allowing finer skipping.
- **Footer**: read first by any reader; it says where everything is and holds the statistics.
- **Encodings** (before compression):
  - **Dictionary encoding**: replace repeated values with small integer ids (exchange, sector, ticker).
  - **RLE (run-length encoding)**: "NYSE × 5,000" instead of 5,000 copies. Works best on sorted data.
  - **Bit-packing**: store small integers in fewer bits.
  - **Delta encoding**: store differences between consecutive values (sorted dates, timestamps, ids).
- **Bloom filters** (optional): a compact probabilistic structure per column chunk answering "is value X definitely not here?", useful for high-cardinality equality filters like `accession_no = '...'`.
- **Projection pushdown** reads only the needed column chunks; **predicate pushdown** skips row groups (or pages) whose min/max can't satisfy the filter; **partition pruning** (6.4) skips whole files/folders before even opening them.

**Theoretical example: predicate pushdown skipping row groups.** A file holds a year of prices, **sorted by trade_date**, in 4 row groups. Query: `WHERE trade_date = '2026-11-20' AND close > 100`, selecting `security_id, close`.

```
Footer statistics (trade_date):
  RG1  min 2026-01-02  max 2026-03-31   -> 2026-11-20 not in range  -> SKIP
  RG2  min 2026-04-01  max 2026-06-30   -> SKIP
  RG3  min 2026-07-01  max 2026-09-30   -> SKIP
  RG4  min 2026-10-01  max 2026-12-31   -> MAY match -> read

In RG4, read only the column chunks for trade_date, security_id, close (3 of, say, 12 columns).
Bytes read ≈ 1/4 of row groups × 3/12 of columns ≈ 6% of the file, before applying the filter row by row.
```

Now the same file **unsorted** (rows in random date order): every row group has min ≈ Jan 2 and max ≈ Dec 31, so **nothing can be skipped**. Same data, same query, 4x more I/O. That's why you **sort (or cluster) data by the columns people filter on** before writing.

**Analogy.** A library where each shelf has a label "books from authors A to D". Looking for "Smith", you skip every shelf whose label range excludes S. If books were shelved randomly, every label would say "A to Z" and you'd search every shelf.

**Code.**

```python
import pyarrow.parquet as pq
import pyarrow.dataset as ds

meta = pq.ParquetFile("prices_2026.parquet").metadata
print(meta.num_row_groups)
rg = meta.row_group(0)
col = rg.column(1)                        # e.g. trade_date
print(col.path_in_schema, col.statistics.min, col.statistics.max, col.compression)

# Reader with pushdown: only needed columns, row groups skipped by statistics
dataset = ds.dataset("s3://lake/silver/prices/", format="parquet", partitioning="hive")
table = dataset.to_table(columns=["security_id", "close"],
                         filter=(ds.field("trade_date") == ds.scalar("2026-11-20")) &
                                (ds.field("close") > 100))   # date type must match the column type
```

**Common traps / misconceptions:** "pushdown means only matching rows are read" (it skips row groups/pages; inside a surviving row group, all values of the chunk are decoded); tiny row groups (stats overhead, poor compression) or huge ones (little skipping, memory pressure); filters wrapped in functions or casts (`CAST(trade_date AS STRING) = ...`) that some engines can't push down.

### 6.3 Compression

**Definition.** **Compression** reduces the number of bytes stored by encoding redundancy more compactly; in Parquet it's applied per page after encoding. The choice of **codec** trades compression ratio against CPU time to compress and decompress.

**Drill-down.**
- **Encoding vs compression**: encoding (dictionary, RLE, delta) uses knowledge of the data type and column; compression (snappy, zstd) is a general-purpose byte-level algorithm applied afterwards. Both stack.
- **Codecs**:

| Codec | Ratio | Speed | Typical use |
|---|---|---|---|
| Snappy | moderate | very fast | Spark/Parquet default for a long time; hot data |
| ZSTD | high (tunable levels) | fast decompression | good modern default for lakes; cold and warm data |
| GZIP | high | slow | legacy, compatibility; avoid for big splittable text files |
| LZ4 | moderate | fastest | latency-sensitive systems |
| Brotli | high | slow to compress | rare in data lakes |

- **Why compression speeds queries**: object storage bandwidth is usually the bottleneck, so reading 3x fewer bytes and spending CPU to decompress is a net win.
- **Cost link**: Athena and similar engines charge per byte scanned (compressed bytes), so compression and columnar layout directly cut the bill.

**Theoretical example.** A 300 GB Parquet price history with snappy might shrink noticeably with zstd (often something like 20-40% smaller; measure on your data). If analysts scan the full history 50 times a month in Athena, every TB saved is saved 50 times a month.

**Analogy.** Vacuum-packing clothes for a move: it takes a little time to pack and unpack, but the truck makes fewer trips.

**Common traps / misconceptions:** gzipping one huge CSV (not splittable, one task reads it all); comparing codecs on random synthetic data (real data with repetition behaves very differently); assuming compression ratio matters more than sorting (sorting first often improves compression more than switching codecs).

### 6.4 Partitioning (by date/exchange) and over-partitioning

**Definition.** **Partitioning** a lake dataset means organising its files into directories by the values of one or more columns (Hive-style `col=value/` folders), so query engines can skip entire directories that don't match a filter (**partition pruning**). **Over-partitioning** is choosing too many or too fine-grained partition columns, producing huge numbers of tiny files and partitions that slow everything down.

**Drill-down.**
- **Hive-style layout**: `s3://lake/silver/prices/trade_date=2026-11-20/part-0001.parquet`. The partition value lives in the path, not in the file.
- **Partition pruning**: the engine lists or looks up only folders matching the WHERE clause on partition columns.
- **Choosing partition columns**: low-to-moderate cardinality, used in most queries' filters, and aligned with how data arrives and is rewritten (so a daily load replaces one partition). For prices: `trade_date` (or `year/month` for less frequently queried data); possibly `exchange` or `region` if most queries filter on it.
- **Sorting/clustering within partitions**: inside each date partition, sort files by `security_id` so row-group statistics allow skipping on security too. **Z-ordering** (Delta) and **Iceberg sort orders / Delta liquid clustering** interleave several columns so filters on any of them skip data.
- **Rule of thumb**: each partition should contain at least hundreds of MB to a few GB; aim for files of 128 MB to 1 GB.
- **Hidden partitioning** (Iceberg): partition by a transform like `day(ts)` without exposing a separate column; users filter on `ts` and still get pruning.

| Partition scheme for 100k securities, 20 years | Partitions | Size each (illustrative) | Verdict |
|---|---|---|---|
| none | 1 | 1 TB total | every query scans everything (unless sorted + stats) |
| `trade_date` | ~5,000 | ~200 MB | good default |
| `year, month` | 240 | ~4 GB | good for history queried by month |
| `trade_date, exchange` | ~5,000 × 60 exchanges | many tiny | probably over-partitioned |
| `trade_date, security_id` | ~500 million | KBs | disastrous |

**Theoretical example.** Query: "average close of NYSE stocks in Nov 2026", on a table partitioned by `trade_date` and sorted by `exchange, security_id` within each partition.

```
Step 1 Partition pruning: only the ~21 trade_date folders for Nov 2026 are listed (out of ~5,000).
Step 2 Row-group skipping: within those files, row groups whose exchange min/max excludes 'NYSE'
       are skipped, because rows are sorted by exchange.
Step 3 Projection: only exchange and close columns are read.
Result: a tiny fraction of 1 TB is scanned.
```

**Analogy.** Filing papers by month is helpful; filing each page in its own folder labelled with the month *and* the customer *and* the page number makes the filing cabinet unusable.

**Common traps / misconceptions:** partitioning by a column nobody filters on; partitioning by `ingested_date` when everyone filters by `trade_date`; forgetting that in Athena/Glue new partitions must be registered (crawler, `MSCK REPAIR TABLE`, `ALTER TABLE ADD PARTITION`, or partition projection), or queries silently miss new data.

### 6.5 Table formats: Iceberg, Delta Lake, Hudi

**Definition.** An **open table format** is a metadata layer on top of data files (usually Parquet) in object storage that makes a set of files behave like a database table, with **ACID transactions**, **snapshots and time travel**, **schema evolution** and efficient row-level updates and deletes.

**Drill-down.**

Why they exist: a plain folder of Parquet files has no transactions. A job that overwrites a partition can leave readers seeing half-old, half-new files; two writers can clobber each other; there's no history; listing millions of S3 objects is slow; and updating one row means rewriting files by hand.

How they work, in general:
1. Data files are **immutable**. A write adds new files (and, for deletes/updates, either rewrites affected files or adds delete files).
2. A **metadata/transaction log** records which files belong to the table at each version (snapshot).
3. A **commit** atomically switches the table's "current version" pointer to the new snapshot, using an atomic operation (a catalog compare-and-swap, or a conditional put of the next log file). Readers always see a complete snapshot.
4. Concurrent writers use **optimistic concurrency**: if two commits conflict, one retries.

Key features, each defined:
- **ACID**: each commit is atomic and isolated (snapshot isolation for readers).
- **Snapshot**: the exact list of data files that make up the table at one point in time.
- **Time travel**: query an older snapshot by version or timestamp, e.g. `FOR TIMESTAMP AS OF` / `VERSION AS OF`. Perfect for reproducing "what did the data say on 2026-03-01" (within retention: old snapshots are eventually expired).
- **Schema evolution**: add, drop, rename, reorder columns or widen types safely. Iceberg tracks columns by **field id**, so renames don't break old files.
- **Partition evolution** (Iceberg): change the partition scheme going forward without rewriting old data.
- **Copy-on-write (CoW) vs merge-on-read (MoR)**: CoW rewrites affected files on update (fast reads, slower writes); MoR writes small delete/log files and merges at read time (fast writes, reads slower until **compaction**).
- **Maintenance**: compaction (rewrite small files), snapshot expiry, orphan-file cleanup, manifest rewrites.

| | Apache Iceberg | Delta Lake | Apache Hudi |
|---|---|---|---|
| Origin | Netflix → Apache | Databricks → Linux Foundation | Uber → Apache |
| Metadata | metadata JSON → manifest lists → manifests (Avro) | `_delta_log/` JSON commits + Parquet checkpoints | timeline in `.hoodie/` |
| Strength | engine-neutral (Spark, Trino, Athena, Flink, Snowflake, DuckDB), hidden partitioning, partition evolution | deep Spark/Databricks integration, Z-order, liquid clustering | upsert-heavy and CDC ingestion, record-level indexes, incremental queries |
| Update style | CoW and MoR (delete files) | CoW, plus deletion vectors | CoW and MoR tables |
| AWS support | Athena (read/write, MERGE), Glue, EMR, Redshift, S3 Tables (managed Iceberg) | EMR, Glue, Athena (read; verify write support) | EMR, Glue, Athena (read) |

(Feature gaps narrow every release: Delta UniForm and similar features let one table be read as Iceberg; verify current support.)

**Theoretical example: snapshots, a failed write, and time travel.**

```
v1  (Mon)  files {A, B}          -> table = A + B
v2  (Tue)  append Tue prices: add C           -> {A, B, C}
v3  (Wed)  MERGE correction: rewrite B as B'  -> {A, B', C}      (CoW)
v4  (Thu)  a job writes D1, D2, then CRASHES before commit
           -> D1, D2 exist on S3 but are NOT in any snapshot. Readers still see v3. Nothing broken.
           -> orphan-file cleanup later deletes D1, D2.

SELECT ... FOR VERSION AS OF 2   -> reads {A, B, C}: the pre-correction numbers (audit / reproduce a backtest)
SELECT ...                       -> reads {A, B', C}
```

Compare with a plain Parquet folder: the Thursday crash would leave D1 and D2 visible to every reader, and the Wednesday correction would have overwritten B with no history.

**Analogy.** A plain folder of files is a whiteboard anyone can erase and scribble on mid-meeting. A table format is a version-controlled document: each save is a complete version, readers always see a finished version, and you can open last Tuesday's version.

**Code (Spark + Iceberg, illustrative).**

```sql
-- Spark SQL with an Iceberg catalog named glue_catalog
CREATE TABLE glue_catalog.silver.prices (
  security_id BIGINT, trade_date DATE, close DECIMAL(18,6), volume BIGINT)
USING iceberg
PARTITIONED BY (days(trade_date));            -- hidden partitioning

MERGE INTO glue_catalog.silver.prices t
USING staging s
ON t.security_id = s.security_id AND t.trade_date = s.trade_date
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

SELECT * FROM glue_catalog.silver.prices TIMESTAMP AS OF '2026-11-01 00:00:00';

CALL glue_catalog.system.rewrite_data_files(table => 'silver.prices');   -- compaction
CALL glue_catalog.system.expire_snapshots(table => 'silver.prices',
                                          older_than => TIMESTAMP '2026-10-01 00:00:00');
```

**Common traps / misconceptions:** "time travel is a backup" (snapshots expire and share files; it's not disaster recovery); never running maintenance (MoR tables slow down, metadata grows); high-frequency tiny commits (thousands of snapshots and small files; batch your commits); mixing writers that bypass the table format (writing Parquet directly into the table folder corrupts its view of the world).

### 6.6 S3 data lake layout and Athena

**Definition.** A **data lake** is a central repository that stores raw and processed data of any format in cheap object storage (S3), with a separate **catalog** describing the datasets and separate **compute engines** to query them. **Amazon Athena** is a serverless, distributed SQL engine (based on Trino/Presto) that queries data in S3 through the Glue Data Catalog and charges by the amount of data scanned.

**Drill-down.**
- **Separation of storage and compute**: data sits in S3; Athena, EMR, Glue, Redshift Spectrum, SageMaker and DuckDB all read the same files.
- **Zones/layers**: `bronze/` (raw, immutable), `silver/` (clean), `gold/` (curated), plus `sandbox/` for experiments and `quarantine/` for records that failed validation.
- **Prefix design**: `s3://<org>-lake-<env>/<layer>/<domain>/<dataset>/<partition>=<value>/file.parquet`. S3 scales request rates per prefix, so date-partitioned prefixes also spread load.
- **Glue Data Catalog**: the metastore holding table definitions (schema, location, format, partitions). Populated by DDL, Glue crawlers, or table-format commits.
- **Partition projection** (Athena): compute partition locations from a pattern in table properties instead of storing millions of partitions in the catalog. Faster planning for highly partitioned tables.
- **CTAS / INSERT INTO** in Athena: write query results as new Parquet/Iceberg tables.
- **Athena cost model**: pay per TB scanned, historically about $5 per TB with a 10 MB minimum per query (verify current pricing); Parquet + compression + partitioning + column pruning reduce scanned bytes, and therefore cost, directly. Provisioned capacity is an alternative for steady workloads.
- **Security**: bucket policies and IAM, SSE-KMS encryption, Lake Formation for table/column/row-level permissions, S3 access logs/CloudTrail.
- **Lifecycle**: S3 lifecycle rules move cold bronze to cheaper storage classes (Infrequent Access, Glacier) and expire temp data.

Example layout:

```
s3://acme-lake-prod/
├── bronze/
│   ├── edgar/filings/ingest_date=2026-11-20/0000320193-26-000106.zip
│   ├── vendor_prices/received_date=2026-11-20/prices_20261120.csv.gz
│   └── transcripts/ingest_date=2026-11-20/<call_id>.json
├── silver/
│   ├── prices/            (Iceberg, partitioned by day(trade_date))
│   ├── filings_text/      (Iceberg, partitioned by month(filed_at), form_type)
│   └── entities/          (Iceberg, SCD2)
├── gold/
│   ├── daily_features/
│   └── doc_chunks/        (chunk text + metadata + embedding ids)
└── quarantine/
```

**Theoretical example: the cost of a careless query (illustrative, verify pricing).** A 2 TB price history stored as gzip CSV: `SELECT AVG(close) WHERE trade_date = '2026-11-20'` scans all 2 TB ≈ $10 at $5/TB, every time. The same data as date-partitioned, sorted Parquet: the engine reads one day's partition and one column, maybe 50 MB ≈ a fraction of a cent. Same answer, thousands of times cheaper and much faster.

**Analogy.** S3 is a huge warehouse, the Glue Catalog is the warehouse's inventory index, and Athena is a team of pickers you pay by the kilo of goods they carry, so you want goods labelled and boxed so they carry as little as possible.

**Common traps / misconceptions:** `SELECT *` in Athena (scans every column); many tiny files (6.4, 5.8); schema in the catalog drifting from actual files (crawler guessed a column as string in one partition and bigint in another); keeping PII in bronze with the same access as gold.

### 6.7 Storage formats Q&A

#### Basic

**Q86. What is columnar storage and why is it good for analytics?**
Columnar storage keeps all values of each column together instead of all fields of each row together. Analytical queries usually touch a few columns across many rows, so the engine reads only those columns, and because similar values sit side by side they compress far better. Row storage is better for reading or updating whole individual records, which is why OLTP databases use it.

**Q87. CSV vs Parquet?**
CSV is plain text with no schema or types, can't skip columns or rows, and is slow and large to scan; Parquet is binary and columnar, carries a schema and types, compresses each column, and stores statistics that let readers skip data. I accept CSV at the edge from vendors, land it in bronze as is, and convert to Parquet for everything downstream.

**Q88. What's the difference between Avro and Parquet, and when do you use each?**
Avro is row-oriented with an embedded schema and strong schema-evolution rules, which makes it ideal for writing records one at a time, like Kafka messages or a streaming landing zone. Parquet is columnar and optimised for reading analytics over many rows. A common pattern is Avro or JSON on the way in, Parquet or Iceberg for storage and query.

**Q89. What is a Parquet row group?**
A row group is a horizontal slice of rows within a Parquet file, inside which each column is stored as a separate column chunk with its own min/max statistics. It's the unit that readers can skip using predicate pushdown and the unit of parallel reading. Very small row groups compress badly; very large ones skip less and need more memory to write.

#### Intermediate

**Q90. Explain predicate pushdown with an example.**
Predicate pushdown means the filter is evaluated by the storage reader using metadata, so data that can't match is never read. For `WHERE trade_date = '2026-11-20'` on Parquet, the reader checks each row group's min and max trade_date in the footer and skips any row group whose range excludes that date. It works best when data is sorted or clustered by the filter column; on randomly ordered data every row group's range covers everything and nothing is skipped.

**Q91. How do you choose partition columns?**
I pick a low-to-moderate cardinality column that most queries filter on and that matches how data is loaded and rewritten, which for prices is the trade date. I aim for partitions of hundreds of MB or more and files of 128 MB to 1 GB, and I handle other filter columns by sorting within partitions rather than partitioning on them. Partitioning by security_id would create millions of tiny files.

**Q92. What problems do Iceberg, Delta and Hudi solve?**
They turn a folder of Parquet files into a real table: atomic commits so readers never see half-written data, snapshots for time travel and reproducibility, safe schema evolution, and efficient MERGE, UPDATE and DELETE. They also keep file-level metadata, so engines don't need to list millions of S3 objects. Without them, overwrites and concurrent writers on S3 can corrupt what readers see.

**Q93. Copy-on-write vs merge-on-read?**
Copy-on-write rewrites every data file touched by an update, so writes are slower but reads are simple and fast; merge-on-read writes small delete or log files and merges them at read time, so writes are fast but reads slow down until compaction. For a nightly batch correction I'd use copy-on-write; for frequent CDC upserts, merge-on-read with scheduled compaction.

#### Advanced

**Q94. How does time travel work, and how would FactSet use it?**
Every commit creates a snapshot, a complete list of the data files in the table at that moment, and old files aren't deleted until the snapshot expires, so querying "as of" a version just reads that snapshot's files. FactSet-style uses are reproducing what a dataset looked like when a client report or model was produced, auditing corrections, and rolling back a bad load. It isn't a backup, though: retention is limited and snapshots share files.

#### Scenario

**Q95. "Athena queries on our filings metadata cost too much and are slow." What do you change?**
First I'd check what's scanned per query in the Athena history. Then the usual fixes: convert JSON or CSV to Parquet or Iceberg with zstd or snappy, partition by the filter everyone uses (filing month, maybe form type), sort within partitions by CIK, compact small files, and make sure queries select only needed columns and filter on partition columns. For repeated dashboard queries I'd materialise a small gold table with CTAS. I'd measure before and after using bytes scanned per query.

---

## 7. Optimizing memory, processing time and cost

### 7.1 The method: measure, find the bottleneck, fix, verify

**Definition.** **Performance optimisation** is the disciplined process of measuring where a workload spends its time, memory or money, identifying the dominant bottleneck, changing the design or configuration to relieve it, and verifying the improvement with the same measurement.

**Drill-down.**
- **Latency**: time for one unit of work (one query, one document). **Throughput**: units per time (documents per hour).
- **Bottleneck types**:
  - **CPU-bound**: cores at 100% (parsing, regex, decompression, Python loops).
  - **I/O-bound**: waiting on disk or S3 reads/writes (many small files, uncompressed CSV).
  - **Network-bound**: shuffles, cross-region transfer, API calls.
  - **Memory-bound**: spills, swapping, GC, OOM kills.
  - **External-rate-bound**: limited by an API's rate limit (SEC EDGAR, LLM tokens per minute).
- **Amdahl's law**: speeding up a part that is 10% of the runtime can save at most 10%. Always attack the biggest part first.
- **Profiling tools**: `cProfile`/`py-spy`/`scalene` (Python), `memray` (Python memory), Spark UI (5.10), `EXPLAIN ANALYZE` (SQL), CloudWatch metrics, AWS Cost Explorer with tags.

**Theoretical example.** A document pipeline takes 10 hours for 100,000 PDFs: download 1 h, parse 2 h, LLM metadata extraction 6 h, embedding 1 h. Making parsing twice as fast saves 1 hour (10%). Batching and parallelising the LLM step within its rate limits, and skipping it for documents whose metadata is already in EDGAR's structured index, could save most of 6 hours. The LLM step is the one to fix.

**Analogy.** A traffic jam: widening the road anywhere except at the bottleneck doesn't help.

**Common traps / misconceptions:** optimising without a baseline; micro-optimising Python when the job waits on S3; adding hardware to a skewed or rate-limited job.

### 7.2 Optimising memory

**Definition.** **Memory optimisation** reduces the peak amount of RAM a job needs, so it fits on smaller (cheaper) machines, avoids spills and out-of-memory failures, and leaves room for parallelism.

**Drill-down: techniques, from biggest win to smallest.**

| Technique | Why it works | Example |
|---|---|---|
| Read less: column projection + filters | data never loaded can't use memory | `scan_parquet().select(3 cols).filter(date)` |
| Process in pieces: streaming, chunks, partitions | peak = one batch, not the whole dataset | Polars streaming, DuckDB spilling, one date at a time |
| Better dtypes | fewer bytes per value | category, Arrow strings, int32 (3.2) |
| Avoid intermediate copies | each copy is a full-size allocation | method chains, CoW, delete unused frames |
| Push work to the engine | engines manage memory better than Python lists | SQL/Polars expressions instead of Python loops |
| Smaller Spark partitions | less memory per task | more shuffle partitions, AQE |
| Generators for documents | one document in memory at a time | `for page in doc:` rather than `list(doc)` |

**Theoretical example.** Embedding 1 million chunks: loading all chunk texts (say 2 KB each = 2 GB) plus all 1,024-dim float32 vectors (4 KB each = 4 GB) in one list needs 6+ GB plus Python overhead. Streaming batches of 256 chunks → embed → write to Parquet/index → discard, needs a few MB at a time. Same output, constant memory.

**Common traps / misconceptions:** `df.copy()` "for safety" everywhere; `list(generator)` on huge inputs; holding the whole PDF bytes, the rendered images and the parsed text of every page at once.

### 7.3 Optimising processing time

**Definition.** **Processing-time optimisation** shortens wall-clock runtime by doing less work (avoiding unnecessary computation and I/O), doing the same work more efficiently (better algorithms, vectorized engines), or doing work in parallel.

**Drill-down.**
1. **Do less**: incremental processing instead of full refresh (2.4); skip unchanged documents via content hashes; predicate/projection pushdown; filter before joins.
2. **Do it smarter**: vectorized/compiled engines instead of Python loops; broadcast joins; pre-aggregations and materialised gold tables; correct indexes.
3. **Do it in parallel**: multiple cores (Polars/DuckDB), processes (`concurrent.futures.ProcessPoolExecutor` for CPU-bound parsing), async I/O (`asyncio` + `httpx` for API-bound steps), fan-out (Step Functions Distributed Map, Spark).
4. **Remove waiting**: fix small files, co-locate compute and data (same region), cache reusable results.

| Workload type | Best parallelism tool in Python |
|---|---|
| CPU-bound (PDF parsing, OCR, regex) | processes (`ProcessPoolExecutor`, Spark tasks, many Lambda/ECS tasks) |
| I/O-bound (S3 downloads, API calls) | `asyncio` or threads, with a concurrency limit |
| Data-parallel tables | Polars/DuckDB (threads in Rust/C++), Spark |

(Python 3.13+ has an experimental free-threaded build without the GIL; verify before relying on it.)

**Theoretical example.** Downloading 1 million EDGAR documents at 10 requests/second (the fair-access limit) takes at least 100,000 seconds ≈ 28 hours, no matter how many machines you use. So the speed-up is not more parallelism but fewer requests: use EDGAR's bulk archives and daily index files where possible, and download only new filings incrementally.

**Common traps / misconceptions:** threads for CPU-bound Python work (the GIL serialises them); unlimited async concurrency (you get throttled or banned); optimising runtime while ignoring that the job now costs 5x more.

### 7.4 Optimising cost

**Definition.** **Cost optimisation** minimises the money spent to meet a workload's requirements, by choosing the right pricing model, right-sizing resources, reducing stored and scanned bytes, and eliminating idle or duplicated work.

**Drill-down: the main levers on AWS (verify current prices before quoting any figure).**

| Lever | How | Typical fit |
|---|---|---|
| Spot instances | spare EC2 capacity at a large discount, can be reclaimed | Spark task nodes, retryable batch jobs |
| Graviton (ARM) instances | often better price-performance | most Python/JVM workloads (check native wheels) |
| Right-sizing | match instance size to measured CPU/memory | over-provisioned clusters |
| Serverless vs provisioned | pay per use vs pay for capacity | spiky (serverless) vs steady (provisioned/reserved) |
| Savings Plans / reserved capacity | commit for a discount | steady baseline usage |
| S3 storage classes + lifecycle | Intelligent-Tiering, IA, Glacier for cold data | old bronze, raw PDFs |
| Bytes scanned | Parquet, compression, partitions, column pruning | Athena, Redshift Spectrum |
| Avoid repeated work | incremental runs, content-hash dedupe, caching | re-embedding unchanged chunks |
| LLM/embedding cost | batch APIs, smaller models for easy tasks, prompt caching, skip duplicates, extract with rules first | metadata extraction, embeddings |
| Data transfer | keep compute in the same region as data; VPC endpoints for S3 | cross-region and NAT gateway charges |

**Theoretical example: deduplicate before you embed.** You plan to embed 40 million chunks from filings. Many 10-K sections repeat boilerplate year over year (legal disclaimers, forward-looking-statement notices). If, say, 25% of chunks are exact duplicates by normalised-text hash, deduplicating first saves 25% of the embedding bill and 25% of vector storage, and also improves retrieval (no five identical hits). Measure the real duplicate rate on a sample before claiming a number.

**Analogy.** Lowering an electricity bill: turn off lights in empty rooms (idle clusters), buy efficient bulbs (Graviton), pay off-peak rates for flexible jobs (spot), and don't heat the same room twice (dedupe).

**Common traps / misconceptions:** saving compute by under-provisioning, then paying more in engineer time and failed runs; forgetting NAT gateway and cross-AZ/region transfer charges; spot for non-retryable or long single-node jobs without checkpointing.

### 7.5 Optimisation Q&A

#### Basic

**Q96. What's the first thing you do when asked to make a pipeline faster or cheaper?**
Measure it: get a baseline of time, memory and cost per step, so I know where the time and money actually go. Then I fix the biggest bottleneck first, because by Amdahl's law speeding up a small step can't help much. Afterwards I re-measure with the same method to prove the gain.

**Q97. CPU-bound vs I/O-bound: why does it matter for Python parallelism?**
CPU-bound work is limited by computation, like PDF parsing or OCR, and in standard CPython the GIL means threads can't run Python code in parallel, so I use multiple processes or distributed workers. I/O-bound work spends its time waiting on S3 or APIs, so threads or asyncio work well, with a concurrency limit. Choosing wrong gives no speed-up at all.

#### Intermediate

**Q98. How do you reduce the memory of a large data job?**
Read less, process in pieces, and store values compactly. Concretely: select only needed columns and filter at the scan, stream or partition the work so only one batch is in memory, use categorical and Arrow types, avoid intermediate copies, and in Spark make partitions smaller. If it still doesn't fit, I move to an engine that spills to disk, like DuckDB or Polars streaming.

#### Advanced

**Q99. Where does money go in a GenAI document pipeline on AWS, and how do you cut it?**
Usually in LLM calls for extraction or summarisation, embeddings, the vector or search cluster, and compute for parsing and OCR. I cut it by not calling the LLM when rules or structured sources already give the answer, deduplicating text before embedding, only reprocessing changed documents, using batch or cheaper models for easy tasks, right-sizing the search cluster, and running parsing on spot or serverless capacity. I'd tag resources per pipeline stage so the cost of each stage is visible.

#### Scenario

**Q100. "Our monthly AWS bill for the data platform doubled." How do you investigate?**
I'd break it down by service and tag in Cost Explorer to find which service and which pipeline grew, then check whether the cause is volume (more data or documents), behaviour (an incremental job became a full reload, a runaway retry loop, a dev cluster left running), or pricing (moved off spot, cross-region transfer, a NAT gateway). Then I'd fix that and add budgets and anomaly alerts, so a cost jump is caught in days, not at month end.

---

## 8. Structured and unstructured data

This is where your RAG experience is strongest. Use it: most candidates know Spark trivia; fewer can explain why a two-column PDF breaks retrieval.

### 8.1 Structured, semi-structured, unstructured; relational vs JSON documents

**Definition.** **Structured data** follows a fixed schema of typed fields (rows and columns in a relational table). **Semi-structured data** carries its own flexible structure through tags or keys, and fields can vary between records (JSON, XML, email headers). **Unstructured data** has no predefined data model and must be interpreted to extract meaning (PDF text, transcripts, news articles, images, audio).

**Drill-down.**
- **Relational model**: tables, typed columns, primary and foreign keys, constraints, joins. Strengths: integrity, ad-hoc querying, transactions.
- **Document model**: each record is a self-contained JSON document, possibly nested (a filing with an array of exhibits). Strengths: flexible schema, data that's naturally read and written as one unit, no joins for nested data.
- **Hybrid**: Postgres `JSONB` columns (binary JSON, indexable with GIN) let you keep core fields relational and variable metadata as JSON.
- **Schema-on-write vs schema-on-read**: relational validates at insert; document stores and lakes often interpret at read time, so bad data is discovered later.
- **The goal for unstructured data**: turn it into **structured metadata + clean text + chunks + embeddings**, all linked by stable ids.

| | Structured | Semi-structured | Unstructured |
|---|---|---|---|
| Schema | fixed, enforced | flexible, self-describing | none |
| FactSet examples | prices, fundamentals, estimates | EDGAR JSON APIs, XBRL facts, email headers, news feed metadata | 10-K text, transcripts, news body, scanned PDFs |
| Query with | SQL | SQL with JSON functions, document DB queries | search, embeddings, LLM extraction |
| Storage | Postgres, warehouse, Parquet | JSONB, DynamoDB/MongoDB, Parquet with nested types | S3 objects + derived text/metadata |

| | Relational (Postgres) | Document (MongoDB / DynamoDB) |
|---|---|---|
| Schema changes | migrations | add fields freely |
| Relationships | joins, foreign keys | embed or reference; joins limited |
| Transactions | full ACID, multi-row | per-document atomicity (multi-document transactions exist with limits) |
| Best when | many relationships, ad-hoc analytics, integrity | access by key, variable shape, one-document reads |

**Theoretical example.** A 10-K filing modelled two ways:

```
Relational:
  filings(filing_id, cik, form_type, filed_at, period_end)
  exhibits(exhibit_id, filing_id FK, exhibit_type, url)
  sections(section_id, filing_id FK, item_code, title, text_uri)

Document:
  { "accession_no": "0000320193-26-000106", "cik": "0000320193", "form": "10-K",
    "filed_at": "2026-10-31", "exhibits": [{"type": "EX-21", "url": "..."}],
    "sections": [{"item": "1A", "title": "Risk Factors", "text_uri": "s3://..."}] }
```

"Show me all 10-Ks with an EX-21 filed in October by tech companies" is a natural SQL join. "Fetch everything about this filing for the UI" is one document read.

**Analogy.** Structured data is a spreadsheet; semi-structured is a stack of forms where each form may have extra boxes; unstructured is a pile of letters you have to read.

**Common traps / misconceptions:** "NoSQL means no schema" (the schema just moves into application code, and you still need validation); storing everything as one JSON blob and then needing to filter and join on its fields.

### 8.2 PDFs: text vs scanned, parsers, OCR, tables, layout-aware parsing

**Definition.** **PDF parsing** is extracting text, structure (headings, paragraphs, lists, tables) and metadata from PDF files. A **text-based (digital) PDF** contains an embedded text layer; a **scanned (image) PDF** contains only page images, so text must be recovered by **OCR (optical character recognition)**. **Layout-aware parsing** uses page geometry and visual layout (often with ML models) to recover reading order and structure, not just raw characters.

**Drill-down.**

What's actually inside a PDF:
- A PDF page is a set of **drawing instructions**: "place glyph X at coordinates (x, y) in font F". There are **no paragraphs, columns, or tables** in the file format, just positioned characters, lines and images.
- Text extraction rebuilds words and lines by grouping nearby glyphs. Columns, tables and reading order must be **inferred** from positions.
- Characters map to Unicode through font tables (ToUnicode maps). If those are missing or broken, extraction returns gibberish even from a digital PDF.

How to tell text vs scanned: extract text per page; if a page returns almost no characters (say under ~20-50) but contains a large image, it's likely scanned; also check for garbled text (low ratio of dictionary words). Mixed documents exist: a digital 10-K with a scanned signature page or exhibit.

Tools, from lightweight to heavy:

| Tool | Approach | Strengths | Limitations |
|---|---|---|---|
| **PyMuPDF** (`pymupdf`, formerly `fitz`) | fast C library (MuPDF) | very fast text, blocks with coordinates, images, rendering pages to images for OCR, basic table finder | layout reasoning is up to you |
| **pdfplumber** (on pdfminer.six) | character-level geometry | precise char/line positions, good rule-based table extraction for ruled tables | slower; struggles with unruled tables and scanned pages |
| **unstructured.io** | partitions documents into typed elements (Title, NarrativeText, ListItem, Table) | many formats (PDF, HTML, email, DOCX), strategies `fast` / `hi_res` (layout model) / `ocr_only` | `hi_res` is heavy; quality varies by document |
| **Docling** (IBM, open source) | layout model + table-structure model, exports Markdown/JSON | strong on reading order and tables, structured document object | heavier CPU/GPU needs (verify current models) |
| **Amazon Textract** | managed OCR + analysis API | OCR for scanned docs, TABLES, FORMS (key-value), LAYOUT, QUERIES features; async jobs for multi-page PDFs | per-page cost; latency; you still post-process |
| **Tesseract** (`pytesseract`) | open-source OCR | free, many languages | lower accuracy on poor scans and complex layouts |
| **Vision LLMs** | send page images to a multimodal model | handles messy layouts, charts, can output Markdown/JSON directly | cost per page, possible hallucination, needs validation |

Tables in PDFs:
- **Ruled (lattice) tables** have drawn lines; line detection works well (pdfplumber, Camelot lattice).
- **Unruled (stream) tables** align columns by whitespace only; harder, and footnote markers, merged header cells, and "(1,234)" negatives cause errors.
- Financial statements spanning pages need header carry-over and row stitching.
- Keep tables as **structured objects** (rows/columns, or Markdown/HTML) and also produce a **text rendering** for embedding; don't let a table be flattened into a word soup.

Layout-aware parsing steps: (1) detect regions (title, paragraph, table, figure, header/footer) per page, (2) determine **reading order** (columns left then right, skip sidebars), (3) classify and group elements, (4) attach structure (heading hierarchy → sections), (5) export with page numbers and bounding boxes for citations.

| | Plain text extraction | Layout-aware parsing | OCR |
|---|---|---|---|
| Input | digital PDF | digital or scanned | page images |
| Output | text stream (order may be wrong) | typed elements in reading order, tables | text (+ boxes, confidences) |
| Speed / cost | fastest, cheapest | slower | slowest, priced per page if managed |
| Use when | simple single-column docs | multi-column, tables, structure matters for chunking | no text layer |

**Theoretical example: why a two-column page breaks retrieval.**

```
Page layout:                         Naive line-by-line extraction:
| Left column          | Right col |  "Revenue grew 12% due to   Risk: supply chain"
| Revenue grew 12% due | Risk:     |  "strong iPhone demand in   disruptions in Asia"
| to strong iPhone     | supply    |  ...
| demand in Q4.        | chain ... |
```

Each extracted line glues half a sentence from column 1 to half a sentence from column 2. Chunks then mix unrelated facts, embeddings get confused, and the LLM may cite "revenue grew due to supply chain disruptions". A layout-aware parser reads the whole left column, then the right one. Similarly, a repeated page header "Apple Inc. | 2026 Form 10-K | 23" inserted every page splits paragraphs and pollutes every chunk; remove lines that repeat on most pages.

**Analogy.** A PDF is a photo of a page with each letter pinned at a position. Plain extraction reads the pins left to right across the whole page; layout-aware parsing first works out where the columns and tables are, like a human reader does.

**Code.**

```python
import pymupdf  # older code: import fitz

def extract_pdf(path: str, min_chars: int = 30) -> list[dict]:
    pages = []
    with pymupdf.open(path) as doc:
        for i, page in enumerate(doc):
            text = page.get_text("text")
            needs_ocr = len(text.strip()) < min_chars and bool(page.get_images())
            pages.append({"page": i + 1, "text": text, "needs_ocr": needs_ocr,
                          # blocks give (x0, y0, x1, y1, text, block_no, type) for layout logic
                          "blocks": page.get_text("blocks")})
    return pages

# Ruled tables with pdfplumber
import pdfplumber
with pdfplumber.open("10k.pdf") as pdf:
    tables = pdf.pages[42].extract_tables()   # list of tables, each a list of rows

# Layout-aware conversion with Docling (API may change; verify)
from docling.document_converter import DocumentConverter
md = DocumentConverter().convert("10k.pdf").document.export_to_markdown()

# Scanned multi-page PDF with Textract (asynchronous job; results paged via get_document_analysis)
import boto3
tx = boto3.client("textract")
job = tx.start_document_analysis(
    DocumentLocation={"S3Object": {"Bucket": "acme-lake-prod", "Name": "bronze/scans/doc.pdf"}},
    FeatureTypes=["TABLES", "LAYOUT"])
```

**Common traps / misconceptions:** running OCR on every page "to be safe" (slow, expensive, and OCR text is worse than the real text layer); trusting extracted numbers from tables without validation (sum of segments vs reported total); losing page numbers (you can't cite sources later); flattening tables into prose; ignoring headers/footers and footnotes.

### 8.3 SEC filings and earnings-call transcripts: what's special

**Definition.** **SEC filings** are regulatory documents that public companies submit to the U.S. Securities and Exchange Commission through **EDGAR**; each submission has a form type, a filer **CIK** (Central Index Key) and a unique **accession number**. **Earnings-call transcripts** are written records of a company's quarterly results call, made of speaker turns from management and analysts.

**Drill-down.**
- **Common forms**: **10-K** (annual report), **10-Q** (quarterly), **8-K** (material current events: results, M&A, executive changes), **DEF 14A** (proxy statement), **S-1** (IPO registration), **20-F / 6-K** (foreign private issuers), **13F** (institutional holdings), **Form 4** (insider trades). Amendments add **/A** (10-K/A).
- **Accession number**: `0000320193-26-000106` = the submitting entity's CIK (often a filing agent, not necessarily the company) - year - sequence. It's the natural unique key for a filing.
- **Structure**: a submission contains a primary document (HTML, sometimes text/PDF) plus exhibits (EX-21 subsidiaries, EX-99 press releases). 10-Ks have standard **Items** (Item 1 Business, Item 1A Risk Factors, Item 7 MD&A, Item 8 Financial Statements), useful as section boundaries for chunking and as metadata.
- **XBRL / Inline XBRL**: financial statement values are tagged with standard concepts (e.g. `us-gaap:Revenues`), contexts (period) and units. Since the iXBRL rollout, values are tagged inside the HTML. SEC's JSON APIs (`data.sec.gov` submissions and company facts) expose filing histories and XBRL facts (verify endpoints and the fair-access rules: declared User-Agent, rate limit).
- **Transcripts**: sections (prepared remarks, Q&A), speakers with names, titles and firms, timestamps. Metadata like "question asked by analyst X from bank Y, answered by CFO" is valuable for retrieval and attribution.

**Theoretical example: using structure instead of LLM guesses.** To get "Apple's FY2025 revenue", don't ask an LLM to read 100 pages: the XBRL fact `us-gaap:RevenueFromContractWithCustomerExcludingAssessedTax` for the FY2025 context gives the number directly, with units. Use the LLM for what isn't structured: "what did management say drove services growth?", answered from MD&A chunks and the transcript Q&A, each cited by accession number, section and page.

**Analogy.** A 10-K is like a government form with standard numbered sections plus attachments; XBRL is the same form with machine-readable labels stuck on every number.

**Common traps / misconceptions:** treating the accession number's CIK as the company's CIK; ignoring amendments and restatements (10-K/A supersedes parts of the original); mixing fiscal and calendar periods (Apple's fiscal year ends in late September); scraping EDGAR faster than its fair-access limits.

### 8.4 Emails: MIME, threads, attachments, signatures, dedupe

**Definition.** An **email** is a message in the Internet Message Format: a set of headers followed by a body, where **MIME (Multipurpose Internet Mail Extensions)** allows the body to contain multiple parts, such as plain text, HTML and attachments, each with its own content type and encoding. **Threading** groups messages into conversations using reply headers.

**Drill-down.**
- **Headers**: `From`, `To`, `Cc`, `Date`, `Subject`, **`Message-ID`** (globally unique id), **`In-Reply-To`** (the id of the message replied to), **`References`** (ids of the whole ancestry chain).
- **MIME structure** is a tree:
  - `multipart/mixed`: body + attachments.
  - `multipart/alternative`: the same content as `text/plain` and `text/html`; pick one.
  - `multipart/related`: HTML plus inline images.
  - Leaf parts have `Content-Type`, `Content-Disposition` (inline/attachment, filename) and **`Content-Transfer-Encoding`** (`base64`, `quoted-printable`) and a **charset**.
- **Threading**: the JWZ algorithm builds threads from `References`/`In-Reply-To`; fall back to normalised subject (strip "Re:", "Fwd:", "AW:") plus participants and time when headers are missing.
- **Quoted replies**: each reply often contains the whole earlier conversation ("On Tue, X wrote:" followed by `>` lines). Strip quoted history so each message contributes only its new text, or you index the same text many times.
- **Signatures and disclaimers**: "--" delimiter, phone numbers, legal disclaimers repeated on every message; remove or tag them (they're noise for retrieval, but signatures can be a source of sender title/company).
- **Attachments**: route by type to the right parser (PDF, XLSX, DOCX, images → OCR); keep the parent-child link (`email_id` → `attachment_id`).
- **Formats**: `.eml` (single RFC 5322 message), `mbox` (many messages in one file), Outlook `.msg` (needs a library such as `extract-msg`), PST archives.
- **Dedupe**:
  - **Exact**: same `Message-ID` (the same email in the sender's Sent folder and every recipient's inbox).
  - **Content hash**: hash of normalised from/to/date/subject/body when Message-IDs are missing or rewritten.
  - **Near-duplicate**: forwards and replies with tiny changes; MinHash or SimHash on shingles.
- **PII and compliance**: emails are full of personal data; access control and redaction are mandatory (section 9.5).

**Theoretical example: a thread and why stripping quotes matters.**

```
M1  Message-ID <a1@x>                                  body: "Q4 guidance looks low."          (10 words)
M2  In-Reply-To <a1@x>  References <a1@x>              body: "Agree, see attached." + quoted M1
M3  In-Reply-To <b2@y>  References <a1@x> <b2@y>       body: "CFO confirmed." + quoted M2 + quoted M1

Thread tree:  M1 ─ M2 ─ M3
Without quote stripping, M1's text is indexed 3 times, M2's twice -> a search for "guidance"
returns three near-identical hits. With stripping: each message's NEW text indexed once,
and the thread_id links them for context.
```

**Analogy.** An email is an envelope (headers) with a bundle inside (MIME parts): a letter in two languages (plain and HTML), plus enclosed documents (attachments).

**Code.**

```python
from email import policy
from email.parser import BytesParser
import hashlib, re

def parse_eml(raw: bytes) -> dict:
    msg = BytesParser(policy=policy.default).parsebytes(raw)
    body_part = msg.get_body(preferencelist=("plain", "html"))
    body = body_part.get_content() if body_part else ""
    new_text = re.split(r"\nOn .+ wrote:\n|\n-----Original Message-----", body, maxsplit=1)[0]
    attachments = [{"filename": p.get_filename(), "type": p.get_content_type(),
                    "bytes": p.get_payload(decode=True)} for p in msg.iter_attachments()]
    refs = (msg.get("References") or "").split()
    return {
        "message_id": msg.get("Message-ID"),
        "in_reply_to": msg.get("In-Reply-To"),
        "thread_root": refs[0] if refs else msg.get("Message-ID"),
        "from": str(msg.get("From")), "date": msg.get("Date"), "subject": msg.get("Subject"),
        "new_text": new_text.strip(),
        "content_hash": hashlib.sha256(new_text.strip().lower().encode()).hexdigest(),
        "attachments": attachments,
    }
```

(The quote-splitting regex is deliberately simple; production code needs patterns for different mail clients and languages.)

**Common traps / misconceptions:** decoding parts with the wrong charset (mojibake); taking the HTML part and keeping tags and tracking pixels; losing attachments' link to their email; trusting the `Date` header's timezone blindly; dedupe by subject alone.

### 8.5 HTML

**Definition.** **HTML extraction** is converting web pages or HTML documents (news articles, EDGAR filings) into clean text and structure by removing markup and boilerplate (navigation, ads, scripts) while preserving meaningful structure such as headings, lists, tables and links.

**Drill-down.**
- **Boilerplate removal**: menus, footers, cookie banners, "related articles". Libraries: **trafilatura** (main-content extraction, metadata such as title, author, date), **readability**-style algorithms, or rule-based cleaning with **BeautifulSoup/lxml**.
- **Structure to keep**: `<h1>`–`<h6>` for section hierarchy (great chunk boundaries), `<table>` (parse with `pandas.read_html` or BeautifulSoup), `<li>`, links.
- **EDGAR HTML** is often generated by filing software: deeply nested `<div>`/`<font>` tags, page breaks as `<hr>`, tables used for layout, and iXBRL tags (`ix:nonFraction`) wrapping numbers; extract the tagged facts separately.
- **Encoding**: respect the declared charset; normalise HTML entities (`&nbsp;`, `&amp;`).

**Theoretical example.** A news page is 180 KB of HTML; the article body is 4 KB of text. Indexing the raw page text means 95% of every chunk is menus and "Subscribe now", and every article looks similar to every other article from the same site. Main-content extraction brings it back to the 4 KB that matters.

**Code.**

```python
import trafilatura
from bs4 import BeautifulSoup

html = open("article.html", encoding="utf-8").read()
text = trafilatura.extract(html, include_tables=True, include_comments=False)

soup = BeautifulSoup(html, "lxml")
for tag in soup(["script", "style", "nav", "footer"]):
    tag.decompose()
headings = [h.get_text(" ", strip=True) for h in soup.find_all(["h1", "h2", "h3"])]
```

**Common traps / misconceptions:** `soup.get_text()` without a separator (words glued together across tags); dropping tables; scraping sites against their terms or robots rules.

### 8.6 Normalization

**Definition.** **Normalization** is transforming extracted values into a consistent canonical form (text encoding, whitespace, dates, numbers, units, currencies, identifiers), so the same thing is always represented the same way and can be compared, deduplicated and searched reliably.

**Drill-down.**
- **Unicode**: apply a normalisation form (NFC or NFKC). NFKC also folds compatibility characters (ligature "ﬁ" → "fi", full-width digits → ASCII), but can change meaning (superscript "²" → "2"), so apply it to search text and keep the original for display.
- **Whitespace and invisible characters**: non-breaking spaces, zero-width spaces, soft hyphens, tabs → normal spaces; collapse runs.
- **Line-break hyphenation**: "manu-\nfacturing" → "manufacturing", but keep real hyphens ("forward-looking").
- **Repeated headers/footers and page numbers**: remove lines that appear on most pages.
- **Dates**: to ISO 8601 (`2026-11-20`); keep fiscal period labels separately (`FY2026 Q1`), and timezones in UTC for timestamps.
- **Numbers in finance**: "(1,234)" means −1,234; "1.2bn", "$1,200 million"; and the **scale** stated once in the table header ("in millions, except per-share data"). Normalise to a value + unit + scale, and keep the original string.
- **Currencies**: ISO 4217 codes (USD, EUR, JPY), and record whether a value has been converted.
- **Identifiers**: CIK zero-padded to 10 digits, tickers uppercased with exchange suffix conventions, ISIN check digits validated.
- **Text for embeddings vs for display**: normalise aggressively for matching/dedupe hashes; keep a faithful version for citations.

**Theoretical example: one value, five spellings.**

```
raw string in source                     context                         normalised
"(1,234)"     table: "in millions"       -> value -1234000000, unit USD, scale 1e6, original "(1,234)"
"$(1.234) billion"                       -> -1234000000 USD
"-1,234.0"    table: "in millions"       -> -1234000000 USD
"1.234 Mrd. €" (German)                  -> 1234000000 EUR   (Mrd. = billion; comma/period swapped)
"1,234"       table: "in thousands"      -> 1234000 USD      <- different number! scale matters
```

**Analogy.** Converting every recipe in a cookbook to the same units (grams, Celsius) before comparing them.

**Common traps / misconceptions:** losing the original value (no way to audit); applying NFKC to identifiers or display text; parsing "1,234" the US way in a European document; normalising dates without the fiscal calendar.

### 8.7 Metadata extraction (company, ticker, date, doc type) with LLMs + Pydantic

**Definition.** **Metadata extraction** is deriving structured attributes about a document (issuer, identifiers, document type, dates, period, people) from its content and context. **LLM-based extraction with Pydantic** prompts a language model to return output matching a declared schema, then validates that output against a Pydantic model so that only well-typed, rule-compliant records enter the pipeline.

**Drill-down.**
- **Sources of metadata, cheapest and most reliable first**:
  1. **Provided metadata**: EDGAR index (CIK, form type, filing date, accession number), vendor feed fields, email headers.
  2. **Deterministic rules**: regex for accession numbers and CIKs, date patterns, form-type headers on the cover page, file paths.
  3. **Lookup / entity resolution**: map names and tickers to a canonical entity id (8.8).
  4. **ML/LLM extraction**: for what the text alone states (fiscal period covered, the companies mentioned in a news article, speaker roles in a transcript, document type of an unlabelled attachment).
- **Structured output**: give the model a JSON Schema (generated from the Pydantic model) via the provider's structured-output / tool-calling feature, so it returns parseable JSON.
- **Pydantic v2 pieces**: `BaseModel` (the schema), field types (`date`, `Literal[...]`, `constr`/pattern), `Field(description=...)` (descriptions double as instructions to the model), `field_validator` / `model_validator` (business rules), `model_validate_json` (parse + validate), `ValidationError` (feed back to the model for a retry).
- **Grounding / evidence**: ask for the supporting quote or page for each field, and verify the quote actually appears in the text. That catches hallucinations cheaply.
- **Confidence and routing**: high-confidence results auto-accepted, low confidence or validation failures go to a human review queue; track field-level accuracy against a labelled sample.
- **Cost control**: send only the relevant part of the document (cover page, first 2 pages, headers), not 100 pages.

| Approach | Accuracy on its domain | Cost | Handles variety | Use for |
|---|---|---|---|---|
| Provided metadata | highest | free | n/a | anything the source already gives you |
| Regex/rules | high when the pattern exists | ~free | low | ids, dates, form headers |
| Classic NER/classifiers | good with training data | low | medium | high-volume, stable tasks |
| LLM + schema + validation | high, needs evaluation | per token | high | messy, varied documents |

**Theoretical example: an unlabelled PDF attachment from an email.**

```
1 Rules: filename "Q3_2026_results.pdf"; cover page regex finds "September 30, 2026" -> candidate period_end.
2 LLM (cover + first page only, ~1,500 tokens) returns:
  {"company_name": "Apple Inc.", "ticker": "AAPL", "doc_type": "earnings_press_release",
   "period_end": "2026-09-27", "evidence": "fourth quarter ended September 27, 2026"}
3 Pydantic validation: types OK; validator checks evidence string appears in the text -> OK.
4 Cross-check: rules said Sept 30, LLM said Sept 27 -> the evidence quote shows 27 (Apple's fiscal
  quarter ends on the last Saturday of September). Accept the LLM value, record the discrepancy.
5 Entity resolution: ("Apple Inc.", "AAPL") -> entity_id E-APPLE (8.8). Store the id, not just the strings.
```

**Analogy.** A library cataloguer: first read the spine label and the publisher's record (provided metadata), then the title page (rules), and only then skim the book to classify it (LLM), writing down the page where each fact was found.

**Code.**

```python
from datetime import date
from typing import Literal, Optional
from pydantic import BaseModel, Field, ValidationError, field_validator

DocType = Literal["10-K", "10-Q", "8-K", "earnings_transcript", "earnings_press_release",
                  "news", "broker_research", "other"]

class DocMetadata(BaseModel):
    company_name: str = Field(description="Legal name of the main issuer the document is about")
    ticker: Optional[str] = Field(None, pattern=r"^[A-Z.\-]{1,10}$")
    cik: Optional[str] = Field(None, pattern=r"^\d{10}$", description="10-digit zero-padded SEC CIK")
    doc_type: DocType
    period_end: Optional[date] = Field(None, description="Fiscal period end the document covers")
    evidence: str = Field(description="Exact quote from the text supporting period_end and doc_type")

    @field_validator("period_end")
    @classmethod
    def not_in_future(cls, v):
        if v and v > date.today():
            raise ValueError("period_end is in the future")
        return v

def extract(text: str, call_llm, max_retries: int = 2) -> DocMetadata | None:
    schema = DocMetadata.model_json_schema()
    prompt = f"Extract metadata as JSON matching this schema.\nSchema: {schema}\n\nDocument:\n{text[:6000]}"
    for _ in range(max_retries + 1):
        raw = call_llm(prompt)                      # provider structured-output call
        try:
            meta = DocMetadata.model_validate_json(raw)
            if meta.evidence not in text:           # grounding check
                raise ValueError("evidence not found in document")
            return meta
        except (ValidationError, ValueError) as e:
            prompt += f"\n\nYour previous answer was invalid: {e}. Return corrected JSON only."
    return None                                     # -> human review queue
```

**Common traps / misconceptions:** asking the LLM for things the source already provides; trusting the ticker string the LLM outputs (tickers are reused and change; resolve to an id); no labelled evaluation set, so nobody knows the accuracy; sending the whole document when the cover page suffices.

### 8.8 Entity resolution: "Apple Inc." / "AAPL" / CIK → one id

**Definition.** **Entity resolution** (record linkage, entity matching) is identifying which records, across or within datasets, refer to the same real-world entity, and linking them to one canonical identifier, despite differences in names, identifiers, formats and errors.

**Drill-down.**

The identifier landscape (know these for FactSet):

| Identifier | Identifies | Format | Notes |
|---|---|---|---|
| Ticker | a listing on an exchange | 1-5+ chars | not unique across exchanges; **reused** and **changed** over time (FB → META in 2022) |
| CUSIP | a security (US/Canada) | 9 chars | licensed; FactSet acquired CUSIP Global Services in 2022 (verify) |
| ISIN | a security, globally | 12 chars: country + national id + check digit | US ISIN embeds the CUSIP (US0378331005 for Apple common stock) |
| SEDOL | a security/listing (UK and international) | 7 chars | |
| CIK | an SEC filer | up to 10 digits | Apple = 0000320193 |
| LEI | a legal entity | 20 chars | global, from GLEIF |
| FIGI | a security/listing | 12 chars | open standard (OpenFIGI) |
| FactSet ids | entities and securities | proprietary | FactSet has its own entity and security identifiers and symbology (verify the exact names before using them) |

**Entity vs security vs listing**: Apple Inc. (the **entity**) issues common stock (a **security**, one ISIN), which trades on NASDAQ as AAPL and on other venues (**listings**, each with its own ticker/SEDOL). News mentions entities; prices belong to listings; filings belong to the filer entity. Mapping must respect this hierarchy.

The resolution pipeline, step by step:
1. **Standardise**: uppercase, strip punctuation, remove legal suffixes (Inc, Corp, PLC, AG, S.A.), normalise "&"/"and", transliterate, zero-pad ids.
2. **Exact identifier match first**: CIK, ISIN, LEI, CUSIP. If a record has a reliable id, it's resolved.
3. **Blocking**: to avoid comparing every pair (n² is impossible for millions of records), only compare records sharing a cheap key (same country + first 3 letters, same phonetic code, or nearest neighbours in an embedding space).
4. **Comparison features** per candidate pair: name similarity (Jaro-Winkler, token-set ratio), embedding similarity, identifier overlap, country/exchange, address, industry, time overlap.
5. **Scoring/classification**: rules, or a model trained on labelled matches (e.g. logistic regression, gradient boosting, or an LLM judge for hard cases).
6. **Clustering**: link pairs above a threshold into clusters (connected components), with checks to stop one bad link merging two big clusters.
7. **Golden record and survivorship**: pick the canonical name and attributes per cluster by source priority and recency.
8. **Time validity**: mappings change (ticker changes, mergers, renames), so store them with `valid_from`/`valid_to` (SCD2, 8.10).
9. **Human review** of the uncertain middle band; feed decisions back as training data.

Context matters for text mentions: "Apple" in a news article about fruit prices is not Apple Inc.; "Meta" in "meta-analysis" is not Meta Platforms. That's **entity linking**: NER finds the mention, then disambiguation uses surrounding context (and an LLM can help).

**Theoretical example.** Records from four sources:

```
r1  EDGAR       "Apple Inc."                 CIK 0000320193
r2  News tag    "AAPL"                        (ticker, as of 2026-11-20, NASDAQ)
r3  Old filing  "APPLE COMPUTER INC"          CIK 0000320193   (name before the 2007 rename)
r4  Vendor      "APPLE INC"                   ISIN US0378331005
r5  Vendor      "Apple Hospitality REIT Inc"  ticker APLE

Step 1 standardise: r1 "APPLE", r3 "APPLE COMPUTER", r4 "APPLE", r5 "APPLE HOSPITALITY REIT"
Step 2 exact ids: r1 + r3 share CIK -> same entity (the rename is a time-valid alias)
                  r4 ISIN -> security master -> issuer = entity with CIK 0000320193 -> joins cluster
                  r2 ticker AAPL on NASDAQ valid on 2026-11-20 -> listing -> same entity
Step 3 fuzzy: r5 name similarity to "APPLE" is high on token overlap, BUT different ticker,
              industry (REIT), no shared ids -> score below threshold -> separate entity.
Result: E-APPLE = {r1, r2, r3, r4}; E-APLE-REIT = {r5}.
```

The trap in this example: a pure fuzzy-name matcher would happily merge r5. Identifiers first, fuzzy matching only to fill gaps, and negative evidence (different industry/ids) matters.

**Analogy.** Recognising that "Bob Smith", "Robert Smith, Jr." and "R. Smith at 12 Oak St" in three phone books are the same person, but "Bob Smith the plumber in another city" is not.

**Code.**

```python
import re
from rapidfuzz import fuzz

SUFFIXES = r"\b(INC|INCORPORATED|CORP|CORPORATION|CO|LTD|PLC|LLC|AG|SA|NV|HOLDINGS?)\b"

def std_name(name: str) -> str:
    n = re.sub(r"[^\w\s&]", " ", name.upper()).replace("&", " AND ")
    return re.sub(r"\s+", " ", re.sub(SUFFIXES, " ", n)).strip()

def name_score(a: str, b: str) -> float:
    return fuzz.token_set_ratio(std_name(a), std_name(b)) / 100

print(std_name("Apple Computer, Inc."), name_score("Apple Inc.", "APPLE INC"))   # APPLE COMPUTER 1.0
print(name_score("Apple Inc.", "Apple Hospitality REIT Inc"))                  # high -> needs other evidence
```

**Common traps / misconceptions:** using the ticker as a permanent key; ignoring time (who was "FB" in 2015 vs today); transitive-closure chains that merge unrelated companies through one bad link; resolving to names instead of ids.

### 8.9 Schema evolution

**Definition.** **Schema evolution** is changing the structure of a dataset over time (adding, removing, renaming or retyping fields) while existing data, producers and consumers keep working. **Compatibility** rules define which changes are safe.

**Drill-down.**
- **Backward compatible**: consumers using the **new** schema can read data written with the **old** schema (e.g. adding an optional field with a default).
- **Forward compatible**: consumers using the **old** schema can read data written with the **new** schema (they ignore unknown fields).
- **Full compatibility**: both.
- **Breaking changes**: renaming a field (without id-based mapping), changing a type incompatibly (string → int), removing a required field, changing meaning silently (revenue in thousands → units).
- **Schema registry** (Confluent Schema Registry, AWS Glue Schema Registry): stores versions of Avro/Protobuf/JSON schemas and rejects incompatible changes at produce time.
- **In table formats**: Iceberg tracks columns by id (safe renames, drops, type widening like int → bigint); Delta supports adding columns and, with column mapping, renames. Plain Parquet folders rely on the reader merging schemas (Spark `mergeSchema`), which is fragile.
- **Schema drift detection**: compare each incoming file's schema with the expected contract and alert/quarantine on differences (9.2).

| Change | Backward | Forward | Safe practice |
|---|---|---|---|
| Add optional column with default | yes | yes | normal evolution |
| Add required column without default | no | yes | add as optional first, backfill |
| Remove column | yes | no (old readers expect it) | deprecate, then remove |
| Rename column | no (unless id-based like Iceberg) | no | add new, dual-write, migrate, drop old |
| Widen type int → bigint | yes | usually no | allowed in table formats |
| Change units/meaning | silently breaks both | | new column with a new name |

**Theoretical example.** A vendor's fundamentals file adds `ebitda_adj`, renames `rev` to `revenue`, and starts sending `shares_out` as "1,234,567" strings.
- `ebitda_adj` (added): fine; contract allows new optional columns; store it.
- `rev` → `revenue` (rename): a naive loader sees `rev` missing (nulls) and an unknown `revenue`; the dashboard shows zero revenue. Contract check catches it; mapping added (`revenue` → `rev` internally) after review.
- `shares_out` as string: type check fails → file quarantined, alert sent, nothing published. Fix the parser to strip commas, reprocess from bronze.

**Analogy.** Adding a new optional box to a paper form is fine; renaming the "Name" box to "Full name" confuses every clerk trained on the old form.

**Common traps / misconceptions:** relying on column *position* in CSVs; letting a Glue crawler silently change a table's types; "schema-on-read means schema doesn't matter".

### 8.10 Data modelling: star schema and SCD Type 2

**Definition.** A **star schema** is a dimensional model with a central **fact table** of measurable events at a declared grain, linked by keys to surrounding **dimension tables** of descriptive attributes. A **slowly changing dimension (SCD)** is a dimension whose attributes change over time; **SCD Type 2** preserves history by adding a new row for each change, with validity dates and a current-row flag.

**Drill-down.**
- **Fact table**: numeric measures (close, volume, revenue) plus foreign keys to dimensions. **Grain**: what one row means ("one security per trading day"). Declare it first; mixing grains causes double counting.
- **Dimension table**: descriptive context (security name, sector, exchange, country; calendar attributes).
- **Surrogate key**: an internal integer key (`security_sk`) used in facts, separate from natural keys (ticker, ISIN) that can change. Required for SCD2, since one security has many dimension rows.
- **Conformed dimension**: one shared dimension used by many fact tables (the same `dim_security` for prices, estimates and holdings).
- **Snowflake schema**: dimensions normalised into sub-dimensions (security → issuer → country). Less redundancy, more joins.
- **SCD types**:

| Type | On change | History | Example use |
|---|---|---|---|
| 0 | never change | original only | IPO date |
| 1 | overwrite | none | fixing a typo in a name |
| 2 | add new row, close old row | full | sector, ticker, name changes; point-in-time analysis |
| 3 | keep "previous value" column | one step | "previous sector" |
| 4 | history in a separate table | full (separate) | very fast-changing attributes |
| 6 | hybrid 1+2+3 | full + current value on each row | reporting convenience |

**Theoretical example: SCD2 for Facebook / Meta.** In September 2018 the GICS reclassification moved Facebook from Information Technology to the new Communication Services sector; in 2021 the company renamed to Meta Platforms, and in June 2022 its ticker changed from FB to META.

```
dim_security (SCD2)
security_sk | security_id | ticker | name             | sector                  | valid_from | valid_to   | is_current
101         | S-META      | FB     | Facebook, Inc.   | Information Technology  | 2012-05-18 | 2018-09-28 | false
102         | S-META      | FB     | Facebook, Inc.   | Communication Services  | 2018-09-28 | 2021-10-28 | false
103         | S-META      | FB     | Meta Platforms   | Communication Services  | 2021-10-28 | 2022-06-09 | false
104         | S-META      | META   | Meta Platforms   | Communication Services  | 2022-06-09 | 9999-12-31 | true
(dates illustrative of the events; verify exact effective dates before quoting)
```

- "Average daily volume of IT-sector stocks in 2017" joins each 2017 price row to row 101: Facebook counts as IT then. Correct point-in-time answer.
- With SCD1 (overwrite), Facebook would be Communication Services forever, and the 2017 IT-sector history would silently change.
- The fact table stores `security_sk` valid at the trade date, or joins on `security_id` with `trade_date >= valid_from AND trade_date < valid_to`.

**Analogy.** SCD1 is editing your address in your phone contacts; SCD2 is a passport stamp history, where every past address stays with the dates you lived there.

**Code (two-step SCD2 in SQL).**

```sql
-- 1. Close current rows whose tracked attributes changed
UPDATE dim_security d
SET    valid_to = s.effective_date, is_current = false
FROM   staging_security s
WHERE  d.security_id = s.security_id AND d.is_current
  AND  (d.ticker, d.name, d.sector) IS DISTINCT FROM (s.ticker, s.name, s.sector);

-- 2. Insert new current rows for changed or new securities
INSERT INTO dim_security (security_id, ticker, name, sector, valid_from, valid_to, is_current)
SELECT s.security_id, s.ticker, s.name, s.sector, s.effective_date, DATE '9999-12-31', true
FROM   staging_security s
LEFT JOIN dim_security d ON d.security_id = s.security_id AND d.is_current
WHERE  d.security_id IS NULL;        -- no current row: new security, or just closed in step 1
-- Run both in one transaction. In Delta/Iceberg this is usually one MERGE with a union trick.
```

**Common traps / misconceptions:** using ticker as the dimension key; overlapping validity ranges (two "current" rows); using `BETWEEN` with inclusive `valid_to` (a row can match two versions on the change date: use half-open `[valid_from, valid_to)`); tracking every attribute in SCD2 (rows explode; only track what analysis needs).

### 8.11 Structured and unstructured data Q&A

#### Basic

**Q101. What's the difference between structured, semi-structured and unstructured data?**
Structured data has a fixed, enforced schema, like a prices table; semi-structured data carries its own flexible structure through keys or tags, like JSON from the EDGAR API or email headers; unstructured data has no data model, like the text of a 10-K or a call transcript. Most of my pipeline work is turning unstructured data into structured metadata plus clean, chunked text with stable ids.

**Q102. How do you tell whether a PDF needs OCR?**
I try to extract the text layer page by page; if a page has almost no characters but contains a large image, it's scanned and needs OCR. I also check for garbled output, which happens with broken font mappings even in digital PDFs. I OCR only the pages that need it, because OCR is slower, costs money with services like Textract, and is less accurate than a real text layer.

**Q103. What is MIME in an email?**
MIME is the standard that lets an email body contain multiple parts with their own content types and encodings, arranged as a tree: for example a `multipart/mixed` message with a `multipart/alternative` part holding plain-text and HTML versions, plus PDF attachments encoded in base64. To parse an email properly you walk that tree, pick one body version, decode each part with the right charset, and route attachments to the right parsers.

**Q104. What is entity resolution?**
It's working out which records refer to the same real-world entity and linking them to one canonical id, for example "Apple Inc.", "APPLE COMPUTER INC", ticker AAPL and CIK 0000320193 all pointing to one entity. I match on reliable identifiers first, then use blocking plus fuzzy and contextual matching for the rest, and keep mappings time-valid because tickers and names change.

**Q105. What is a star schema?**
A dimensional model with a central fact table of measurements at a declared grain, like one row per security per trading day with close and volume, joined to dimension tables of descriptive attributes, like security, date and exchange. It's denormalised for fast, simple analytical queries, and conformed dimensions let many fact tables share the same definitions.

#### Intermediate

**Q106. What is SCD Type 2 and why does it matter in finance?**
SCD Type 2 keeps history in a dimension by closing the old row and inserting a new one with validity dates whenever a tracked attribute changes. In finance it's essential for point-in-time correctness: if a company moved from IT to Communication Services in 2018, a 2017 sector analysis must still count it as IT. Overwriting (Type 1) silently rewrites history and breaks backtests.

**Q107. How do you extract tables from PDFs reliably?**
I pick the method by table type: ruled tables work well with line-based extractors like pdfplumber, while unruled or complex financial tables need a layout-aware parser like Docling or Textract's TABLES feature, or a vision model. Then I validate: numeric parsing with scale and negatives, row and column counts, and accounting checks like segments summing to the total. I store the table as structured data and also as a Markdown rendering for retrieval.

**Q108. Why is reading order a problem in PDFs?**
Because a PDF only stores positioned characters, not paragraphs or columns, so a naive extractor reads straight across a two-column page and interleaves half-sentences from both columns. That ruins chunks and embeddings and can make the LLM combine unrelated facts. Layout-aware parsing detects columns, headers, footers and tables first, then reads in the order a human would.

**Q109. How would you thread and deduplicate a large email archive?**
I build threads from `Message-ID`, `In-Reply-To` and `References` headers, falling back to normalised subject, participants and time when headers are missing. For dedupe, I remove exact copies by Message-ID, since the same email appears in every recipient's mailbox, then by a hash of normalised content, and catch near-duplicates like forwards with MinHash. I also strip quoted history so each message's new text is indexed once.

**Q110. How do you use an LLM for metadata extraction without trusting it blindly?**
I use it only for fields the source doesn't already provide, ask for structured output against a Pydantic schema, validate types and business rules, and require an evidence quote that I check really appears in the document. Failures get one retry with the validation error, then go to a review queue. And I measure field-level accuracy on a labelled sample before and after any prompt or model change.

#### Advanced

**Q111. Why can't you use the ticker as an entity key?**
Because tickers are only unique per exchange and per point in time: they get reused after delistings and they change, like FB becoming META in 2022, and the same company has different tickers on different exchanges. So I key on a permanent internal id and treat tickers as time-valid attributes of a listing, which also keeps the entity, security and listing levels separate.

**Q112. Backward vs forward compatibility in schema evolution?**
Backward compatibility means readers on the new schema can read old data; forward compatibility means readers on the old schema can read new data. Adding an optional field with a default is both; renaming a field is neither unless the format maps columns by id, like Iceberg. For vendor feeds I enforce a contract: additive changes are allowed, anything breaking quarantines the file and alerts.

#### Scenario

**Q113. "Retrieval quality on 10-K questions is poor: answers mix up numbers from different years." What would you look at in the data layer?**
I'd first inspect the chunks the retriever returns for failing questions. Common data-layer causes: tables flattened into text so columns for 2025 and 2024 get mixed, chunks without metadata so the retriever can't filter by fiscal year, headers and footers polluting chunks, two-column reading-order errors, and duplicate boilerplate from many years crowding out the right filing. Fixes are layout-aware parsing, table-aware chunking that keeps headers with rows, metadata like `fiscal_year`, `form_type`, `section` and `accession_no` on every chunk with filters at query time, and dedupe. Then I'd re-run the evaluation set to confirm. `[your example]`

---

## 9. Data quality, lineage, metadata, PII

### 9.1 Data quality and validation (Great Expectations, Pandera, Pydantic)

**Definition.** **Data quality** is the degree to which data is fit for its intended use, usually measured along dimensions such as accuracy, completeness, consistency, timeliness, validity and uniqueness. **Data validation** is the automated checking of data against explicit rules (expectations) at defined points in a pipeline, so that bad data is detected and stopped before it reaches consumers.

**Drill-down.**

Quality dimensions, one line each:
- **Accuracy**: values match reality (the close price equals the exchange's official close).
- **Completeness**: required data is present (every active security has today's price).
- **Consistency**: data agrees across fields and systems (high ≥ low; segment revenues sum to the total).
- **Timeliness / freshness**: data arrives when promised (prices by 18:30 ET).
- **Validity**: values conform to format and domain (ISIN passes its check digit; currency is ISO 4217).
- **Uniqueness**: no unintended duplicates (one row per security per day).

Kinds of checks:
- **Schema checks**: columns, types, nullability.
- **Row-level rules**: ranges (`close > 0`), formats (regex), allowed values.
- **Dataset-level rules**: uniqueness, row counts vs yesterday (volume), null rates, referential integrity (every `security_id` exists in the security master).
- **Statistical / anomaly checks**: distribution shifts (median daily return jumps), sudden drops in document counts.
- **Reconciliation**: totals match the source (rows received = rows loaded; sum of volume matches the vendor's control total).
- **Freshness checks**: latest partition date = expected date.

Where to check: at **ingestion** (quarantine malformed records), **between layers** (bronze → silver gate), and **before publishing** (block the gold table or index swap). Severity levels: *warn* (log and continue) vs *error* (stop and alert).

Tools:

| Tool | Level | Works with | Strengths |
|---|---|---|---|
| **Pydantic** | single record / object | Python objects, API payloads, LLM outputs | strict typing and custom validators at the boundary of your code |
| **Pandera** | DataFrame | pandas, Polars, PySpark (verify current backends) | schemas as code, column checks, statistical checks, good for unit tests |
| **Great Expectations** (GX Core) | dataset | pandas, Spark, SQL databases | large library of expectations, suites, checkpoints, human-readable data docs (API changed in 1.x; verify) |
| **dbt tests** | warehouse tables | SQL warehouses | `unique`, `not_null`, `relationships`, custom SQL tests in the transform layer |
| **Deequ / PyDeequ** | dataset (Spark) | Spark | AWS-originated, scalable constraint checks and profiling |
| **Soda** | dataset | SQL, Spark | checks in a simple YAML-like language |

**Theoretical example: a quality gate catching a bad vendor file.**

```
Expectations for silver.prices, run before publishing 2026-11-20:
  rows today vs 20-day median        expected within ±5%        actual -38%      FAIL
  null rate of close                 expected < 0.1%            actual 0.0%      pass
  (security_id, trade_date) unique   expected 0 dups            actual 0         pass
  high >= low                        expected 100%              actual 100%      pass
  security_id in security master     expected 100%              actual 100%      pass

Action: run marked failed, alert sent, gold tables NOT updated -> consumers keep yesterday's complete data.
Root cause: the vendor delivered only the Americas file; EMEA/APAC arrived 2 hours later.
Rerun after arrival -> all checks pass -> publish. (The pipeline is idempotent, so the rerun is safe.)
```

**Analogy.** Quality checks are airport security: inspect at the entrance (ingestion), at the gate (before publishing), and never let an unchecked bag onto the plane.

**Code (Pandera on a pandas DataFrame).**

```python
import pandera.pandas as pa      # older versions: import pandera as pa
from pandera import Column, Check

prices_schema = pa.DataFrameSchema(
    {
        "security_id": Column(int, Check.gt(0)),
        "trade_date": Column("datetime64[ns]"),
        "high": Column(float, Check.ge(0)),
        "low": Column(float, Check.ge(0)),
        "close": Column(float, Check.gt(0), nullable=False),
        "volume": Column(int, Check.ge(0)),
    },
    checks=[Check(lambda df: (df["high"] >= df["low"]).all(), error="high < low")],
    unique=["security_id", "trade_date"],
    strict=True,                     # unexpected columns fail -> schema drift detected
)

validated = prices_schema.validate(df, lazy=True)   # lazy=True: report all failures at once
```

**Common traps / misconceptions:** checks that only warn and that nobody reads; testing only schemas (a file of valid-looking but wrong numbers passes); thresholds so tight that every holiday fails (use exchange calendars); no quarantine path, so one bad record blocks millions of good ones.

### 9.2 Data contracts

**Definition.** A **data contract** is an explicit, versioned agreement between a data producer and its consumers that specifies a dataset's schema, semantics, quality guarantees, freshness and ownership, and is enforced automatically in the pipeline.

**Drill-down.**
- **Contents**: schema (fields, types, nullability, keys); semantics (units, currency, scale, time zone, definitions such as "close = official exchange close, split-adjusted"); quality rules (9.1); SLAs (delivery time, completeness); owner and support channel; versioning and deprecation policy; access classification (PII, licensed data).
- **Enforcement**: validate at the producer (CI checks on schema changes) and at the consumer's ingestion (quarantine on breach); schema registry for streams.
- **Change management**: additive changes allowed in a minor version; breaking changes need a new major version, a migration window and dual publishing.
- **Contract vs schema**: a schema says the *shape*; a contract also says the *meaning, quality and promises*.

**Theoretical example.** Contract `vendor_prices v2.1`: "close is DECIMAL(18,6) in the listing's trading currency, unadjusted; one row per listing per trading day; delivered by 18:30 ET; null close only when `status = 'SUSPENDED'`." The vendor starts sending adjusted prices without notice. A distribution check on (our adjusted price ÷ vendor close) for securities with recent splits fails, the file is quarantined, and the contract gives you the right owner to call, with a written definition to point to.

**Code (an illustrative contract file, not a specific standard).**

```yaml
dataset: vendor_prices
version: 2.1.0
owner: market-data-team@company.example
grain: one row per listing_id per trade_date
schema:
  - {name: listing_id, type: string, required: true}
  - {name: trade_date, type: date,   required: true}
  - {name: close,      type: decimal(18,6), required: false, description: "unadjusted official close, trading currency"}
  - {name: status,     type: string, allowed: [ACTIVE, SUSPENDED, DELISTED]}
quality:
  - unique: [listing_id, trade_date]
  - rule: "close IS NOT NULL OR status = 'SUSPENDED'"
sla: {delivery_by: "18:30 America/New_York", completeness_pct: 99.5}
```

**Analogy.** An API spec, but for data: you wouldn't change a public API's response fields without versioning; the same applies to a table others depend on.

**Common traps / misconceptions:** contracts written in a wiki and never enforced; contracts that cover the schema but not units and meaning; no owner.

### 9.3 Lineage (OpenLineage)

**Definition.** **Data lineage** is the record of where data came from and how it moved and was transformed, from sources through jobs to the datasets, reports, models and indexes that depend on it. **OpenLineage** is an open standard for emitting lineage events from pipeline tools so that lineage can be collected in one place.

**Drill-down.**
- **Table-level lineage**: dataset A and B → job J → dataset C.
- **Column-level lineage**: `gold.features.ret_20d` derives from `silver.prices.close`. Needed for precise impact analysis and for tracing PII.
- **OpenLineage model**: **run events** (START, COMPLETE, FAIL) describing a **job** run, its **input** and **output datasets**, and **facets** (extensible metadata: schema, row counts, SQL, data quality results, column lineage).
- **Collectors and UIs**: Marquez (the reference implementation), DataHub, and commercial catalogs; integrations exist for Airflow, Spark, dbt and Flink (verify current coverage). AWS offers lineage in its data catalog/governance services (verify current product names).
- **Uses**: **impact analysis** (what breaks if I change this?), **root-cause analysis** (where did this bad number come from?), **compliance** (where does PII flow?), **reproducibility** (which code version and inputs produced this model or index?).
- For GenAI: lineage from an **answer** → chunks → document → accession number → ingestion run lets you cite sources and purge content when it must be removed.

**Theoretical example: impact analysis.** A bug is found in the split-adjustment job for October.

```
silver.prices_adj (bad for Oct)
   ├── gold.daily_features ──► model: factor_scores ──► client screen "Momentum"
   ├── gold.drawdowns      ──► dashboard: risk_overview
   └── gold.doc_chunks? no  (not dependent -> no action)
```

Lineage turns "who might be affected?" from a week of asking around into a query, and gives the order to re-run things in.

**Analogy.** Lineage is the supply-chain record for food: if one farm's lettuce is contaminated, you know exactly which shops and salads to recall.

**Common traps / misconceptions:** lineage drawn by hand (it's out of date the next day); only table-level lineage when the question is about one column; forgetting non-SQL steps (Python, LLM calls) that never emit lineage.

### 9.4 Metadata and catalogs (Glue Data Catalog)

**Definition.** **Metadata** is data about data. A **data catalog** is a searchable inventory of an organisation's datasets with their metadata (schemas, locations, owners, descriptions, classifications, quality and lineage), so people and engines can find, understand and access data. The **AWS Glue Data Catalog** is AWS's managed, Hive-metastore-compatible technical catalog used by Athena, EMR, Glue, Redshift Spectrum and Lake Formation.

**Drill-down.**
- **Technical metadata**: schema, types, partitions, file location and format, statistics.
- **Business metadata**: descriptions, definitions ("adjusted close"), owners, domains, glossary terms.
- **Operational metadata**: freshness, last run, row counts, quality status, usage.
- **Glue Data Catalog concepts**: **databases** (namespaces) containing **tables** (schema + S3 location + format + partitions); **crawlers** infer schemas and partitions from S3 (convenient, but can guess types wrongly); **partition indexes** and Athena **partition projection** for many partitions; Iceberg tables registered in the catalog.
- **Lake Formation**: fine-grained permissions (database, table, column, row, cell level) and tag-based access on top of the catalog.
- **Business catalogs**: DataHub, Amundsen, Unity Catalog (Databricks), Amazon DataZone / SageMaker catalog features (verify names), Collibra, Alation.

**Theoretical example.** An analyst searches "consensus EPS". The catalog shows `gold.consensus_estimates`: owner, a definition ("mean of each analyst's latest estimate, analysts with estimates older than 100 days excluded"), freshness (updated 06:10 today), a quality badge (all checks passed), lineage (from `silver.estimates`), and access ("request via Lake Formation"). Without the catalog, three teams compute three different consensus numbers.

**Common traps / misconceptions:** crawlers run on every load, silently changing schemas; a catalog with no descriptions or owners (a list of table names isn't a catalog); permissions managed per S3 bucket instead of per table.

### 9.5 PII handling

**Definition.** **Personally identifiable information (PII)** is any data that can identify a person directly (name, email, phone, account number) or indirectly when combined with other data (job title + company + city). **PII handling** is the set of controls (discovery, minimisation, masking, encryption, access control, retention and deletion) that protect such data and meet legal obligations such as GDPR and CCPA.

**Drill-down.**
- **Direct identifiers** vs **quasi-identifiers** (combinations that re-identify).
- **Discovery/classification**: Amazon Macie (finds sensitive data in S3), Amazon Comprehend PII detection (text), Microsoft Presidio (open source, NER + patterns), regex for structured patterns.
- **Protection techniques**:

| Technique | What it does | Reversible? | Keeps joinability? | Example |
|---|---|---|---|---|
| Redaction | remove or replace with a placeholder | no | no | "call [PHONE]" in indexed email text |
| Masking | partially hide | no | no | `****-1234` |
| Pseudonymisation / tokenisation | replace with a token; mapping kept in a secure vault | yes (with vault access) | yes | `person_7f3a` consistent across datasets |
| Keyed hashing (HMAC) | one-way hash with a secret key | no | yes (same input → same hash) | dedupe emails by sender without storing the address |
| Encryption | ciphertext; key in KMS | yes (with key) | no (unless deterministic) | SSE-KMS on S3, column encryption |
| Aggregation / generalisation | coarser values | no | partly | age bands, city → country |

- **Minimisation**: don't ingest fields you don't need.
- **Access control**: least privilege, Lake Formation column/row filters, separate buckets/keys for raw PII, audit logs (CloudTrail).
- **Retention and deletion**: data subject requests mean deleting a person's data from **every derived copy**: Parquet tables, search indexes, **vector stores**, caches, LLM fine-tuning sets. Lineage (9.3) and stable document ids make this possible.
- **GenAI-specific risks**: PII inside embeddings and chunks (retrievable by anyone with index access), PII in prompts sent to external model providers, PII in logs of prompts and responses.

**Theoretical example: ingesting client emails into a RAG index.**

```
1 Parse email (8.4) -> headers + new_text + attachments
2 Detect PII: names, emails, phone numbers, account numbers (Presidio/Comprehend + regex)
3 Transform:
    sender email   -> HMAC token (keeps "same sender" analysis, hides the address)
    phone numbers  -> [PHONE] in indexed text
    full raw email -> stays in an encrypted bronze bucket, restricted role only
4 Index only redacted text + metadata (with entitlements: which teams may retrieve it)
5 Deletion request for person P -> lineage finds P's email ids -> delete raw objects, chunks,
  vectors (by deterministic chunk ids), and cached answers.
```

**Analogy.** Handling PII is like handling cash in a bank: count it, keep it in the vault, record who touched it, and never leave it on a desk.

**Code (Presidio, minimal; verify current API).**

```python
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

text = "Hi, it's Priya Sharma, call me on +1 212 555 0100 about the AAPL note."
results = AnalyzerEngine().analyze(text=text, language="en")
print(AnonymizerEngine().anonymize(text=text, analyzer_results=results).text)
# -> "Hi, it's <PERSON>, call me on <PHONE_NUMBER> about the AAPL note."
```

**Common traps / misconceptions:** plain SHA-256 of an email address as "anonymisation" (easily reversed by hashing candidate addresses; use a keyed HMAC or tokenisation); redacting the text but leaving PII in metadata fields or logs; forgetting that vector stores are copies of the data too.

### 9.6 Data quality, lineage and PII Q&A

#### Basic

**Q114. What are the main dimensions of data quality?**
Accuracy, completeness, consistency, timeliness, validity and uniqueness. For a prices table that means: values match the exchange, every active security has a row, high is never below low, data arrives on time, identifiers are valid, and there's one row per security per day. I turn each dimension into automated checks with thresholds.

**Q115. Pydantic vs Pandera vs Great Expectations?**
Pydantic validates individual records or objects in Python, so I use it at boundaries like API payloads and LLM outputs. Pandera validates whole DataFrames against a schema with column and statistical checks, which is great inside pipelines and in unit tests. Great Expectations validates datasets in pandas, Spark or SQL with a large library of expectations and generates human-readable reports, which suits shared quality gates.

#### Intermediate

**Q116. What is a data contract?**
A versioned, enforced agreement between a data producer and its consumers covering schema, meaning (units, currency, definitions), quality rules, freshness SLAs and ownership. It turns "the vendor changed something" from a surprise in production into a quarantined file and an alert. The key difference from a schema is that it also covers meaning and promises, not just shape.

**Q117. What is data lineage and what do you use it for?**
Lineage records how data flows from sources through jobs into downstream tables, models, dashboards and indexes. I use it for impact analysis before changes, root-cause analysis when a number is wrong, tracing PII for compliance and deletion, and reproducibility. With OpenLineage, tools like Airflow and Spark emit run events with their input and output datasets automatically.

#### Advanced

**Q118. How do you handle PII when building a RAG system over emails?**
Minimise and protect before indexing: detect PII with tools like Presidio or Comprehend, redact or tokenise it in the text that gets chunked and embedded, keep raw emails in an encrypted, restricted bronze store, and enforce entitlements at retrieval time so users only retrieve what they're allowed to see. I also keep deterministic ids and lineage from vectors back to source emails, so a deletion request can remove every derived copy, including embeddings, and I avoid logging raw prompts that contain personal data.

#### Scenario

**Q119. "A client reports a wrong revenue number in a screen. How do you find out what happened?"**
I'd follow lineage backwards: from the screen's gold table to the silver fundamentals row, to the bronze source file or filing, comparing the value at each hop to find where it diverged. Typical findings are a scale error (thousands vs millions), a restatement not picked up, a wrong entity mapping, or a parsing error in a table. Then I fix the root cause, reprocess the affected partitions idempotently, add a quality check that would have caught it, and tell the affected consumers. `[your example]`

---

## 10. Choosing databases

### 10.1 Database families

**Definition.** Database families are classes of data stores optimised for different **data models** and **access patterns**: relational, document, key-value, search, vector, graph, time-series and columnar analytical. **Polyglot persistence** is using several of them in one system, each for the workload it fits best.

**Drill-down: each family, with how it works inside.**
- **Relational (PostgreSQL, Aurora, MySQL)**: tables with schemas, SQL, joins, ACID transactions; B-tree indexes, row storage, MVCC. Best general-purpose default. Extensions add JSONB, full-text search, pgvector, TimescaleDB.
- **Document (MongoDB, Amazon DocumentDB)**: JSON-like documents with flexible schema, secondary indexes on fields, queries on nested data.
- **Key-value / wide-column (DynamoDB, Redis, Cassandra)**: access by partition key (+ sort key) with predictable single-digit-millisecond latency at any scale; you design tables around known queries; limited ad-hoc querying. Redis is in-memory (caching, rate limiting, sessions).
- **Search (OpenSearch, Elasticsearch)**: **inverted index** (term → list of documents), BM25 relevance ranking, analyzers (tokenisation, stemming), aggregations/facets, highlighting; also k-NN vector search, so it supports **hybrid search** in one engine.
- **Vector (pgvector, OpenSearch k-NN, Pinecone, Weaviate, Milvus, Qdrant, Amazon S3 Vectors (verify status))**: store embeddings and find nearest neighbours with **approximate nearest neighbour (ANN)** indexes such as HNSW (graph-based) or IVF (clustering-based), often with metadata filtering.
- **Graph (Neo4j, Amazon Neptune)**: nodes and edges with properties; traversals (Cypher, Gremlin, SPARQL) follow relationships without expensive multi-way joins. Fits ownership trees, supply chains, board interlocks, knowledge graphs.
- **Time-series (TimescaleDB, InfluxDB, kdb+, ClickHouse, Amazon Timestream)**: time-partitioned, compressed storage, fast range scans, downsampling and time-window functions. kdb+ is a long-standing choice for tick data in finance.
- **Columnar warehouse (Redshift, Snowflake, BigQuery, ClickHouse; Athena/Trino over a lake)**: column storage, MPP (massively parallel processing), compression, separation of storage and compute (Snowflake, Redshift Serverless/RA3); best for big scans and aggregations.

### 10.2 Decision table with FactSet-style examples

| Need | Access pattern | Best fit | Why | Not ideal |
|---|---|---|---|---|
| Client watchlists, alert rules, entitlements | small reads/writes by user, transactions | **Postgres/Aurora** | ACID, relations, constraints | warehouse (slow small writes) |
| Security master with history | lookups by id, joins, SCD2 | **Postgres** (+ lake copy) | integrity, joins, time-valid queries | document store (relations) |
| Document metadata of 1M filings | fetch by id, flexible fields | **Postgres JSONB** or **DynamoDB** | flexible schema, fast by key | graph |
| High-scale API cache, sessions, rate limits | key lookups, < ms | **Redis / ElastiCache**, DynamoDB | in-memory, predictable latency | relational at very high QPS |
| Keyword search over filings and news | full-text, filters, facets, highlighting | **OpenSearch** | inverted index, BM25, aggregations | Postgres FTS at large scale |
| Semantic search / RAG retrieval | nearest neighbours + metadata filters | **OpenSearch k-NN** (hybrid with BM25), **pgvector** (moderate scale), managed vector DB | ANN indexes; hybrid search | plain relational without vector index |
| Corporate ownership, supply chain, people ↔ boards | multi-hop traversals | **Neptune / Neo4j** | relationships are first-class | deep recursive SQL joins |
| Tick and intraday data | time-range scans, windows, as-of joins | **kdb+, ClickHouse, TimescaleDB** | time-partitioned columnar compression | row-store OLTP |
| 20 years of daily prices and fundamentals for research | scans, aggregations, big joins | **Redshift / Snowflake** or **Iceberg on S3 + Athena/Spark** | columnar MPP, cheap storage | OLTP database |
| Raw PDFs, transcripts, emails | store and retrieve blobs | **S3** | cheap, durable, lifecycle | any database (blobs bloat it) |

**Theoretical example: one feature, four stores.** "Ask a question about Apple's supply-chain risk and get a cited answer."
1. **Postgres** checks the user's entitlements and resolves "Apple" to `E-APPLE`.
2. **OpenSearch** runs hybrid retrieval: BM25 for "supply chain" + k-NN on the question embedding, filtered to `entity_id = E-APPLE`, `form_type IN (10-K, 10-Q, transcript)`, `fiscal_year >= 2024`.
3. **Neptune** (optional) adds related entities: Apple's key suppliers, to widen the search to their filings.
4. **S3** serves the original page images/PDF for the citations the UI shows.
Each store does what it's best at; ids (entity_id, accession_no, chunk_id) tie them together.

**Analogy.** A kitchen has a fridge, a freezer, a spice rack and a pantry. You could store everything in the fridge, but the spices would be hard to find and the frozen food would melt.

**Common traps / misconceptions:** adding a new database for every feature (each one is operational cost: backups, security, on-call); "we need a vector database" when pgvector or OpenSearch already in use is enough at the current scale; using a warehouse as an application backend; DynamoDB without knowing access patterns up front.

### 10.3 Choosing databases Q&A

#### Basic

**Q120. When would you use Postgres vs DynamoDB?**
Postgres when the data is relational, I need joins, ad-hoc queries, constraints and multi-row transactions, like a security master or client entitlements. DynamoDB when access is by known keys at very high scale with predictable low latency and minimal operations, like document-processing status by `doc_id` or per-user session state. With DynamoDB I have to design the table around the queries up front.

**Q121. What is an inverted index?**
It's the core structure of a search engine: a map from each term to the list of documents (and positions) containing it, like the index at the back of a book. A query for "supply chain risk" looks up each term's list and combines them, then ranks documents with a scoring function such as BM25. That's why keyword search is fast over millions of documents.

#### Intermediate

**Q122. Do you need a dedicated vector database for RAG?**
Not necessarily. If the team already runs Postgres or OpenSearch, pgvector or OpenSearch k-NN usually covers moderate scale, with metadata filtering and, in OpenSearch's case, hybrid keyword plus vector search in one place. A dedicated vector database becomes worth it at very large scale, very high query rates, or when you need features the existing stores lack. I'd decide with a benchmark on our data and recall targets, not by default.

**Q123. When is a graph database the right choice?**
When the questions are about relationships several hops deep, like "which companies does this fund own indirectly through subsidiaries?" or "which suppliers are shared by these two companies?" Graph traversals handle those without many self-joins or recursive SQL. For simple one-level relationships a relational table is enough.

#### Advanced

**Q124. Where would you store tick data versus daily prices, and why?**
Tick data is huge and append-only, queried by time range and instrument with as-of joins, so it fits a time-series or columnar engine like kdb+, ClickHouse or TimescaleDB, or Parquet/Iceberg sorted by instrument and time for batch research. Daily prices are much smaller and used everywhere, so I'd keep them in a columnar warehouse or lake table for analytics plus a relational or cached copy of recent data for APIs. The deciding factors are volume, query shape and latency needs.

#### Scenario

**Q125. "Product wants keyword search, semantic search and filters by company and date over 1 million filings, with low latency." What do you pick?**
I'd use OpenSearch as the retrieval store: BM25 on chunk text, a k-NN vector field for embeddings, and keyword/date fields for entity_id, form_type, fiscal_year and filed_at, combined with hybrid search and filters in one query. Raw documents stay on S3, metadata and entitlements in Postgres, and the index is rebuilt idempotently from the gold chunks table. I'd validate with a relevance evaluation set before launch.

---

## 11. Design exercise: ingest 1M SEC filings + transcripts

**The prompt you might get:** "Design a system that ingests 1 million SEC filings and earnings-call transcripts into a clean, searchable, embedding-ready store for an LLM research assistant."

**Definition (what you are designing).** An **ingestion and indexing pipeline** that acquires raw documents, stores them immutably, parses and normalises them, extracts and resolves metadata, splits them into retrieval units (chunks), computes embeddings, and loads everything into query stores, idempotently, incrementally and with quality controls, so that a retrieval system can find and cite the right passages.

### 11.1 Step 0: clarify requirements (ask these out loud)

| Question | Why it changes the design |
|---|---|
| Which forms and history? (10-K/10-Q/8-K only? since when?) | volume, parsers, backfill size |
| Freshness? (new 8-Ks searchable within minutes, or next day?) | event-driven vs nightly batch |
| Query types? (keyword, semantic, filters by company/date/form, numeric facts?) | hybrid search, metadata model, XBRL path |
| Users and entitlements? (internal analysts, clients, licensed transcripts?) | access control in the index |
| Citations required? (page-level, section-level?) | keep page numbers and offsets |
| Languages? | multilingual embeddings, OCR languages |
| Budget and latency targets? | model choice, index sizing |

### 11.2 Step 1: back-of-envelope sizing (assumptions are hypothetical; say them as assumptions)

```
Documents:    700k filings + 300k transcripts = 1M
Avg tokens:   filings ~15k (8-Ks short, 10-Ks 50k+), transcripts ~10k
Total tokens: 700k x 15k + 300k x 10k ≈ 13.5 billion tokens
Chunks:       ~500 tokens each, ~10% overlap -> ≈ 30 million chunks
Vectors:      1,024 dims x 4 bytes (float32) = 4 KB each -> ≈ 120 GB raw
              HNSW in OpenSearch: AWS's sizing guidance is roughly 1.1 x (4 x d + 8 x M) bytes/vector
              (verify) -> ~4.6 KB x 30M ≈ 140 GB of memory per copy, before replicas
              -> quantisation (e.g. int8/fp16, or binary + rescoring) cuts this a lot
Embedding:    13.5B tokens x (current price per 1M tokens; verify) = one-off cost; re-embed only changes
Raw storage:  ~1-2 TB of HTML/PDF on S3 (cheap)
EDGAR fetch:  10 requests/s fair-access limit -> >= ~28 h for 1M single-request fetches;
              use bulk archives / index files for history, incremental daily feeds afterwards
Parsing:      if ~2 CPU-seconds/doc -> ~555 CPU-hours -> ~3 h on 200 parallel workers
```

These numbers decide the design: the vector index is the expensive part, the backfill is rate-limited by the source, and parsing parallelises easily.

### 11.3 Step 2: architecture

```
           ┌──────────────┐  daily index / RSS / vendor feed
 Sources   │ SEC EDGAR    │──────────────┐
           │ Transcripts  │──────────┐   │
           └──────────────┘          ▼   ▼
                               ┌──────────────────┐   EventBridge / SQS (buffer, retries, DLQ)
 Acquire                       │ Fetcher (ECS/λ)  │── rate-limited, idempotent by accession_no / call_id
                               └────────┬─────────┘
                                        ▼
 Bronze (immutable)            s3://lake/bronze/{source}/ingest_date=.../{doc_id}.{html,pdf,json}
                                        │  + manifest row in Postgres/DynamoDB: doc_id, sha256, status
                                        ▼
 Parse & normalise             Step Functions (Distributed Map) → ECS/Fargate or Lambda workers
                               - HTML: structure-aware extraction, iXBRL facts split out
                               - PDF: PyMuPDF; scanned pages → Textract; complex tables → layout parser
                               - Transcripts: speaker turns, sections (prepared remarks / Q&A)
                               - normalise text (8.6), strip headers/footers, keep page numbers
                                        ▼
 Silver                        Iceberg tables: documents, sections, tables, xbrl_facts (+ quality results)
                                        ▼
 Enrich                        metadata: rules + EDGAR index first, LLM + Pydantic for gaps (8.7)
                               entity resolution → entity_id, security ids (8.8)
                                        ▼
 Chunk                         structure-aware chunks with context headers + metadata; content_hash
                                        ▼
 Gold                          Iceberg: doc_chunks(chunk_id, doc_id, text, metadata..., content_hash,
                                                   embedding_model, parser_version)
                                        ▼
 Embed                         batch embedding workers (rate-limited), skip unchanged content_hash
                                        ▼
 Serve                         OpenSearch: BM25 + k-NN (hybrid) + metadata filters + entitlements
                               Postgres: document/entity metadata, entitlements; S3: originals for citations
 Govern (throughout)           Glue Catalog, OpenLineage events, data-quality gates, CloudWatch, cost tags
```

### 11.4 Step 3: walk through each stage (theory first, then the key decision)

1. **Acquisition.** Use EDGAR's daily/quarterly index files and bulk archives for the backfill, and the daily feed for new filings. Each fetch is keyed by **accession number** (transcripts by `call_id`), so a repeated message is a no-op. Rate limiting with a token bucket, declared User-Agent, exponential backoff, and a dead-letter queue (DLQ) for documents that keep failing.
2. **Bronze storage.** Store exactly what was received plus a manifest row (`doc_id`, source URL, `sha256`, size, `ingested_at`, status). Bronze is immutable: every later stage can be rebuilt from it, which is what makes backfills and parser upgrades safe.
3. **Parsing.** Route by type: HTML (the majority of modern EDGAR filings) via structure-aware HTML extraction; PDFs via PyMuPDF with OCR only for pages without a text layer; complex tables via a layout-aware parser. Extract iXBRL facts into a separate `xbrl_facts` table, because numeric questions should be answered from structured facts, not from text chunks. Record `parser_version` on every output.
4. **Normalisation.** Unicode, whitespace, dehyphenation, header/footer removal, numbers with scale and sign, ISO dates (8.6). Keep offsets back to the original for citations.
5. **Metadata and entity resolution.** Take CIK, form type, filing date and period from the EDGAR index (free and authoritative); derive 10-K Item sections by heading patterns; use LLM + Pydantic only for gaps such as transcript speaker roles or unlabelled exhibits; resolve to `entity_id` and securities with time-valid mappings.
6. **Chunking.** **Structure-aware**: split on Items/sections, then paragraphs, to ~300-800 tokens with small overlap; never split a table row from its header; transcripts by speaker turn (merging short turns, keeping question and answer together). Prepend a **context header** to the embedded text: `Apple Inc. | 10-K | FY2025 | Item 7 MD&A | Liquidity and Capital Resources`. Attach metadata: `entity_id`, ticker at filing time, `form_type`, `fiscal_year`, `fiscal_period`, `filed_at`, `section`, `page`, `accession_no`, `source_url`, `entitlement`.
7. **Deterministic ids and change detection.** `chunk_id = sha256(doc_id + section_path + chunk_index)`; `content_hash = sha256(normalised chunk text)`. Re-running the pipeline overwrites the same ids; only chunks whose `content_hash` changed are re-embedded. Amendments (10-K/A) become new documents linked to the original with `amends_doc_id`, and a `is_latest_version` flag for retrieval.
8. **Embedding.** Batch requests, respect rate limits, retries with backoff, and checkpoint progress in the gold table (`embedding_model`, `embedded_at`). Store vectors in the gold layer (Parquet) as well as in the index, so you can rebuild the index without paying to re-embed.
9. **Indexing and serving.** OpenSearch index with text (BM25), vector (HNSW), and keyword/date metadata fields; **hybrid search** combining BM25 and vector scores; filters for entity, form type, dates and entitlements; optional re-ranker. Use **index aliases**: build `chunks_v7` in the background, validate, then switch the alias from `chunks_v6` atomically (blue/green), for new embedding models or chunking changes.
10. **Quality gates** at each layer: parse success rate, share of empty pages, OCR page ratio, chunk length distribution, duplicate-chunk rate, metadata completeness, entity resolution rate, embedding count = chunk count, index document count = gold count. Plus a **retrieval evaluation set** (questions with known supporting passages) run on every pipeline or model change, tracking recall@k.
11. **Observability and cost.** Per-stage metrics (throughput, failures, DLQ depth, lag from filing time to searchable), OpenLineage events, cost tags per stage, alerts on freshness SLA.
12. **Security.** Encryption at rest (KMS) and in transit, least-privilege IAM, entitlements on licensed transcripts enforced in the query, PII handling for any emails (9.5).

### 11.5 Step 4: theoretical example: one filing, end to end

```
t0   EDGAR feed: new 10-K, accession 0000320193-26-000106 -> SQS message
t1   Fetcher: manifest lookup -> not seen -> download -> s3://.../bronze/edgar/.../0000320193-26-000106.zip
     manifest: status=FETCHED, sha256=ab12...
t2   Parser: primary HTML -> 23 sections, 41 tables, 1,240 iXBRL facts; exhibits EX-21, EX-99
     silver.documents row (parser_version=3.2), silver.sections, silver.tables, silver.xbrl_facts
t3   Quality gate: sections found = expected 10-K Items? yes; empty text ratio 0%; facts > 0 -> pass
t4   Enrich: CIK -> entity E-APPLE; fiscal_year 2026 from the EDGAR index period; no LLM call needed
t5   Chunk: 412 chunks, each with context header + metadata; ids deterministic
t6   Embed: 412 new content hashes -> 412 embeddings (batched)
t7   Index: upsert 412 docs into chunks_v6 by chunk_id -> searchable
     Lag from filing to searchable: minutes.

Retry case: the worker crashes at t6 after 200 embeddings. SQS redelivers. Steps t1-t5 find existing
outputs with the same ids and hashes (no-op); t6 embeds only the 212 chunks without an embedding.
No duplicates, no double cost. That is idempotency + change detection in practice.

Amendment case: a 10-K/A arrives a month later -> new doc linked by amends_doc_id; only its chunks
are added; the original's chunks get is_latest_version=false (still searchable for point-in-time).
```

### 11.6 Step 5: what to build first (MVP) and what to say about trade-offs

- **MVP in a few weeks**: 10-K/10-Q/8-K HTML for a few thousand companies, transcripts for the same set, rule-based metadata from EDGAR, structure-aware chunking, one embedding model, OpenSearch hybrid search, an evaluation set of a few hundred questions. Then extend: PDFs/OCR, XBRL numeric tool, more history, entitlements.
- **Trade-offs to mention**: chunk size (precision vs context); hybrid vs vector-only (finance has many exact terms, tickers and numbers, so keyword matters); OpenSearch vs pgvector (scale and hybrid features vs simplicity); LLM metadata (coverage vs cost and accuracy); storing vectors in the lake (extra storage vs cheap index rebuilds).

**Analogy.** It's a library intake process: receive the book and keep the original (bronze), catalogue it (metadata), index each chapter and paragraph (chunks and embeddings), shelve it in the reading room (index), and keep a log of every step so you can redo any book without re-ordering it.

**Common traps / misconceptions:** random UUIDs for chunks (duplicates on every rerun); embedding before deduplicating; no bronze layer (a parser bug means re-downloading a million documents within EDGAR's rate limit); no evaluation set (nobody can tell if a change helped); answering numeric questions from text chunks when XBRL facts exist; one giant Lambda that does everything (can't retry the failed step).

### 11.7 Design exercise Q&A

**Q126. How do you re-embed 30 million chunks with a new embedding model without downtime?**
Blue/green: keep serving from the current index alias while a background job embeds the gold chunks with the new model into a new index, then run the retrieval evaluation set against both, and switch the alias atomically if the new one is better. Because chunk ids are deterministic and the chunks live in the gold table, the new index is built from the same data, and rollback is just pointing the alias back. I'd control cost by batching and by measuring quality on a sample before re-embedding everything.

**Q127. How do you handle amendments and restatements?**
Treat each amendment as a new document linked to the original with an `amends` relationship, add a latest-version flag, and keep the old version for point-in-time questions. Retrieval filters to the latest version by default, but an "as of" query can see what was known at a date. For XBRL facts I keep every reported value with its filing date, so restated numbers don't overwrite history.

**Q128. What would you monitor in production?**
Freshness (lag from filing to searchable), throughput and failure rates per stage, DLQ depth, parse quality metrics like empty-text and OCR ratios, counts reconciled across layers (documents → chunks → embeddings → index documents), embedding and LLM spend per day, and search quality: offline recall@k on the evaluation set and online signals like click-through or thumbs-down. Alerts go on SLA breaches and sudden metric shifts.

**Q129. "The embedding API is throttling and ingestion is falling behind by 6 hours during earnings season." What do you do?**
Short term: make sure we're batching requests, back off and retry with jitter, prioritise the queue so new 8-Ks and transcripts get embedded before backfill work, and skip chunks whose content hash is unchanged. Then: request a higher quota or provisioned throughput, spread load across regions or endpoints if allowed, or use a self-hosted embedding model for bulk work. Keyword search can make new documents searchable immediately with BM25 while their vectors catch up, which keeps the freshness SLA for most queries.

---

## 12. Cheat sheet

**SQL**
- Evaluation order: FROM/JOIN → WHERE → GROUP BY → aggregates → HAVING → window functions → SELECT → DISTINCT → ORDER BY → LIMIT.
- Moving average: `AVG(x) OVER (PARTITION BY id ORDER BY d ROWS BETWEEN 19 PRECEDING AND CURRENT ROW)`, NULL until `COUNT(*) OVER (same) = 20`. Always write the frame: the default is RANGE.
- Latest row per key: `ROW_NUMBER() ... = 1` (or `DISTINCT ON`, `QUALIFY`).
- Point-in-time: `LEFT JOIN LATERAL (... WHERE report_date <= trade_date ORDER BY report_date DESC LIMIT 1)`; pandas `merge_asof`; Polars `join_asof`; DuckDB `ASOF JOIN`.
- Anti-join: `NOT EXISTS` (never `NOT IN` with NULLs). Fan-out: aggregate before joining.
- Index: equality column first, range column second; no functions on indexed columns; check estimated vs actual rows in `EXPLAIN ANALYZE`.
- Pagination: keyset `(filed_at, id) < (:a, :b)`, not OFFSET.
- Upsert: `ON CONFLICT ... DO UPDATE` / `MERGE`; dedupe the batch first.
- Postgres default isolation: Read Committed. Lost update → atomic UPDATE, `FOR UPDATE`, version column, or Serializable + retry.

**Pipelines**
- Idempotent = same result on rerun: overwrite partitions by logical date, MERGE on natural keys, deterministic ids (hash), never `now()`.
- Incremental: watermark + overlap + upsert; CDC when you need deletes or low latency.
- Backfill: idempotent → shadow table → throttle → reconcile → atomic switch → re-trigger downstream.
- Late data: partition by event time, sliding reprocess window, bitemporal "known_from".
- Exactly-once end to end = at-least-once + idempotent writes ("effectively-once").
- Orchestrator coordinates, doesn't compute. Airflow for calendar DAGs; Step Functions for event-driven per-document fan-out.

**Pandas / Polars**
- Vectorize; `apply(axis=1)` is the last resort. `category` for low-cardinality strings; Arrow strings; don't downcast money.
- Copy-on-Write (default in pandas 3): one `.loc[mask, col] = v`; `.copy()` for independent subsets.
- Mean of chunk means ≠ overall mean: keep (sum, count).
- Polars: `scan_parquet` → expressions → `collect(engine="streaming")` / `sink_parquet`; `.over()` = window; no index; null ≠ NaN.

**Spark**
- Driver plans, executors work; task = one partition on one core; stage boundary = shuffle.
- Defaults to remember (verify per version): `shuffle.partitions` 200, `autoBroadcastJoinThreshold` 10 MB, `files.maxPartitionBytes` 128 MB, `memory.fraction` 0.6, overhead ≈ 10% (min 384 MB), AQE on since 3.2.
- Broadcast small tables; sort-merge for big-big; filter and select before joins.
- Skew: max task ≫ median → handle null/hot keys → broadcast → AQE skew join → salting.
- `repartition` = shuffle, can increase; `coalesce` = merge, decrease only, may cut upstream parallelism.
- Small files: target 128 MB–1 GB; repartition by partition column before `partitionBy`; compaction.
- Built-ins > pandas UDF (Arrow batches) > Python UDF (row by row).
- Never `collect()` big data. PySpark OOM kill by YARN → raise memoryOverhead.

**Storage**
- Parquet: row groups → column chunks → pages; footer with min/max; sort by filter columns so pushdown can skip.
- Partition by date (low/moderate cardinality, used in filters); never by security_id.
- Iceberg/Delta/Hudi: atomic commits, snapshots, time travel, schema evolution, MERGE; run compaction and snapshot expiry.
- Athena cost ≈ bytes scanned: Parquet + compression + partitions + no `SELECT *`.

**Unstructured**
- PDF = positioned glyphs; detect scanned pages; OCR only those; layout-aware parsing for columns and tables; keep page numbers.
- SEC: accession number = unique filing key; Items = section boundaries; XBRL for numbers; amendments are new versions.
- Email: MIME tree, Message-ID/In-Reply-To/References threads, strip quoted history, dedupe by Message-ID then hash then MinHash.
- Metadata: provided → rules → lookup → LLM + Pydantic + evidence check → review queue.
- Entity resolution: ids first, then blocking + fuzzy + context; entity ≠ security ≠ listing; tickers are time-valid.
- SCD2 with half-open `[valid_from, valid_to)`; surrogate keys; star schema with declared grain.

**Quality / governance**
- Gates at ingest, between layers, before publish; quarantine, don't drop silently.
- Pydantic (records), Pandera (DataFrames), Great Expectations / dbt tests / Deequ (datasets).
- Contract = schema + meaning + quality + SLA + owner. Lineage via OpenLineage. Catalog = Glue + Lake Formation.
- PII: minimise, redact/tokenise before embedding, keyed HMAC not plain hash, delete from vectors too.

**Databases**
- Postgres default; DynamoDB for key access at scale; OpenSearch for keyword + hybrid; pgvector/OpenSearch before a new vector DB; Neptune/Neo4j for multi-hop relationships; kdb+/ClickHouse/Timescale for ticks; Redshift/Snowflake/Iceberg+Athena for history; S3 for blobs.

---

## 13. Top 15 most likely questions

Practise these until you can answer each in under 90 seconds.

| # | Question | Where | One-line hook to start your answer |
|---|---|---|---|
| 1 | What is a point-in-time join and why does it matter? | Q20, 1.10 P9 | "Attach only what was known at that moment; otherwise backtests have look-ahead bias." |
| 2 | A nightly job went from 40 minutes to 4 hours. What do you do? | Q42 | "Find which step got slower, then check volume, skew, small files, resources and plan changes." |
| 3 | One Spark task runs forever while the rest finished. | Q84, Q80, 5.5 | "That's skew: confirm in the task summary, find the hot key, then broadcast, AQE or salt." |
| 4 | What does idempotent mean, and how do you make a pipeline idempotent? | Q26, Q14, 2.3 | "Same result however many times it runs: overwrite by logical date, MERGE on keys, deterministic ids." |
| 5 | What is a shuffle? Narrow vs wide transformations? | Q67, Q68, 5.3 | "Redistributing rows across executors by key: disk, network and a new stage." |
| 6 | Broadcast join vs sort-merge join? | Q71, Q72, 5.4 | "Broadcast copies the small table to every executor so the big one never moves." |
| 7 | Why Parquet? What is predicate pushdown? | Q87, Q90, 6.2 | "Columnar plus footer statistics: read only the needed columns and skip row groups by min/max." |
| 8 | What do Iceberg/Delta/Hudi add over plain Parquet? | Q92, 6.5 | "Atomic commits, snapshots and time travel, schema evolution, and MERGE on object storage." |
| 9 | Write a 20-day moving average / latest price per security in SQL. | Q12, 1.10 P1-P2 | "Window function with an explicit ROWS frame, NULL until 20 rows." |
| 10 | How do you backfill history safely? | Q39, 2.5 | "Idempotent partitions, shadow table, throttled, reconciled, atomic switch, then downstream." |
| 11 | Exactly-once vs at-least-once? | Q35, 2.7 | "End to end, you build at-least-once plus idempotent writes: effectively-once." |
| 12 | Pandas vs Polars vs DuckDB vs Spark: when do you use each? | Q56, Q77, 5.14 | "The smallest tool that fits: one machine first, Spark when the data or joins need a cluster." |
| 13 | How do you parse PDFs (including scanned ones and tables)? | Q102, Q107, Q108, 8.2 | "Text layer first, OCR only where needed, layout-aware for reading order and tables, keep page numbers." |
| 14 | How do you map "Apple Inc." / "AAPL" / a CIK to one entity? | Q104, Q111, 8.8 | "Identifiers first, then blocking and fuzzy matching with context, time-valid mappings, entity vs listing." |
| 15 | Design: ingest 1M filings and transcripts into a searchable, embedding-ready store. | Section 11, Q126 | "Bronze, parse, normalise, metadata, entity resolution, structure-aware chunks, deterministic ids, hybrid index, evaluation." |

Close any of these with a real story from your own work where you have one: `[your example]`. If you don't, say how you would approach it; don't invent one.
