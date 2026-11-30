# 04 - RAG and Vector Databases (Core Topic)

Role: Python AI/ML Engineer - GenAI & LLM Systems (via Precision Technologies, end client FactSet)
Running example domain: SEC filings (10-K, 10-Q, 8-K), earnings-call transcripts, broker research, news, fundamentals tables.
Anchor question used throughout: **"What did Apple's CFO say about gross margin guidance in Q3 2025?"**

How to use this file:
- Each section follows the same structure: **1. Definition** (say it word for word) -> **2. Drill-down** (key terms, internals step by step, types, comparison tables, when to use / not, pros and limitations) -> **3. Theoretical example** (worked by hand, with an analogy) -> **4. Code** (only after the theory) -> **5. Common traps and misconceptions** -> **6. Q&A**.
- Start with the **Glossary** - every important term in one line.
- Q&A numbering runs through the whole file (Q1 ... Q126). Inside each section they are grouped Basic / Intermediate / Advanced / Scenario.
- Answers are written the way you should **say** them: direct first sentence, then why, then a short example.
- `[your example]` = drop in a real story from your own platforms. Never invent numbers about your own work.
- "verify" = a fact that changes often (prices, limits, defaults). Check before quoting it as exact.

---

## Table of Contents

- [Glossary](#glossary)
- [A. RAG Basics](#a-rag-basics)
- [B. Chunking](#b-chunking)
- [C. Embeddings](#c-embeddings)
- [D. Vector Indexes (ANN algorithms)](#d-vector-indexes-ann-algorithms)
- [E. Vector Databases](#e-vector-databases)
- [F. Search Quality: Hybrid, Rerankers, Query Transformations](#f-search-quality-hybrid-rerankers-query-transformations)
- [G. Advanced RAG](#g-advanced-rag)
- [H. Evaluation](#h-evaluation)
- [I. Production Concerns](#i-production-concerns)
- [J. Design Exercise: Earnings-Call and Filings Assistant](#j-design-exercise-earnings-call-and-filings-assistant)
- [Cheat Sheet](#cheat-sheet)
- [Top 20 Most Likely Questions](#top-20-most-likely-questions)

---

## Glossary

One line per term, grouped by area. These are the definitions to say word for word.

**RAG fundamentals**
- **RAG (Retrieval-Augmented Generation)** - grounding an LLM's answer in passages retrieved at query time from an external corpus.
- **Corpus** - the full set of documents the system can search.
- **Chunk** - a small, self-contained piece of a document that is embedded and retrieved as one unit.
- **Retriever** - the component that returns the most relevant chunks for a query.
- **Generator** - the LLM that writes the answer from the query plus retrieved context.
- **Parametric memory** - knowledge stored in model weights; fixed at training time.
- **Non-parametric memory** - knowledge in an external, updatable index that the model reads at query time.
- **Knowledge cutoff** - the date after which the model has no training data.
- **Context window** - the maximum number of tokens a model can process in one call.
- **Grounding** - every claim in the answer is supported by the supplied sources.
- **Citation** - a link from an answer claim to the exact source chunk, page, or span.
- **Hallucination** - fluent output that is not supported by the sources or by facts.
- **Top-k** - the number of results a retrieval stage returns.
- **Golden set** - a curated set of questions with known relevant documents and/or reference answers, used for evaluation.

**Parsing and chunking**
- **Parsing** - converting raw files (PDF, HTML, XBRL) into clean text plus structure (headings, tables, speakers).
- **XBRL / iXBRL** - machine-readable tagging of financial-statement facts inside SEC filings.
- **Fixed-size chunking** - cutting every N tokens, optionally with overlap.
- **Overlap** - tokens repeated between consecutive chunks to protect boundary sentences.
- **Recursive chunking** - splitting on a hierarchy of separators (paragraph, line, sentence, word) until chunks fit.
- **Semantic chunking** - placing chunk boundaries where embedding similarity between neighboring sentences drops.
- **Structure-aware chunking** - chunking along the document's own structure (filing Items, headings, speaker turns).
- **Table-aware chunking** - keeping tables intact or splitting them by rows while repeating headers, captions, and units.
- **Parent-child (small-to-big) retrieval** - match on small child chunks, return their larger parent section to the LLM.
- **Late chunking** - embed the whole document first, then pool token embeddings per chunk span.
- **Contextual retrieval** - prepend an LLM-written situating context to each chunk before embedding and keyword indexing.
- **Breadcrumb** - the heading path of a chunk, e.g. "10-K > Item 7 MD&A > Gross Margin".
- **Chunk metadata** - structured fields on each chunk (ticker, period, doc type, speaker, entitlements) used for filters and citations.

**Embeddings**
- **Embedding** - a dense vector that represents the meaning of text so similar meanings are close together.
- **Embedding model / encoder** - the neural network that produces embeddings.
- **Bi-encoder** - embeds query and document separately; similarity is computed afterwards.
- **Contrastive learning** - training that pulls matching pairs together and pushes non-matching pairs apart.
- **Hard negative** - a training example that looks relevant but is wrong.
- **Pooling** - combining token vectors into one vector (mean, CLS, last token).
- **Cosine similarity** - dot product divided by the product of vector lengths; measures angle.
- **Dot product (inner product)** - sum of element-wise products; equals cosine for unit vectors.
- **L2 (Euclidean) distance** - straight-line distance between vectors.
- **Normalization** - scaling a vector to length 1.
- **MTEB** - public benchmark leaderboard for embedding models.
- **Matryoshka embedding (MRL)** - an embedding whose leading dimensions form valid smaller embeddings.
- **Scalar quantization (int8)** - storing each dimension in 8 bits.
- **Binary quantization** - storing each dimension as 1 bit and comparing with Hamming distance.
- **Rescoring** - re-ranking compressed-index candidates using full-precision vectors.
- **Asymmetric retrieval** - short queries vs long passages, handled with query/passage prefixes or input types.
- **Multilingual embedding** - a model that maps many languages into one shared vector space.

**Vector indexes**
- **kNN (exact search)** - compare the query with every vector; returns the true nearest neighbors.
- **ANN (approximate nearest neighbor)** - uses an index to return very likely nearest neighbors much faster.
- **ANN recall@k** - overlap between ANN top-k and exact top-k.
- **Flat index** - no index structure; brute-force scan.
- **IVF (inverted file index)** - k-means clusters; search only the nearest `nprobe` of `nlist` clusters.
- **HNSW** - multi-layer proximity graph searched greedily from sparse upper layers to the dense bottom layer.
- **M / efConstruction / efSearch** - HNSW links per node / build-time candidate list / query-time candidate list.
- **PQ (product quantization)** - split vectors into sub-vectors and replace each with a 1-byte codebook ID.
- **IVF-PQ** - IVF clustering combined with PQ-compressed vectors.
- **DiskANN (Vamana)** - SSD-resident graph index with compressed vectors in RAM.
- **ScaNN** - Google's ANN using partitioning plus anisotropic quantization.
- **LSH** - locality-sensitive hashing; similar vectors collide in hash buckets.

**Vector databases**
- **Vector database** - a system that stores vectors, metadata, and payloads and serves filtered similarity search with CRUD, durability, and scaling.
- **Collection / index** - a named set of vectors with one dimension, metric, and index configuration.
- **Namespace / partition** - a physically separate subset of a collection, often per tenant.
- **Multi-tenancy** - serving many isolated customers from one system.
- **Shard / replica** - a horizontal slice of data / a copy of a shard.
- **Segment** - an immutable unit of index data that is merged over time.
- **Upsert** - insert or overwrite by ID.
- **Tombstone** - a deleted record that is skipped but not yet physically removed.
- **Compaction** - physically removing tombstones and merging segments.
- **Refresh interval** - delay before new writes become searchable.
- **Eventual consistency** - reads may briefly miss the latest writes.
- **Alias** - a stable name pointing to a physical index; enables atomic blue-green swaps.
- **Blue-green re-index** - build a new index in parallel and atomically switch traffic to it.
- **Pre-filter / post-filter** - apply metadata filters before / after vector search.
- **Filtered ANN** - an ANN search that respects filters during traversal.
- **Selectivity** - the fraction of records matching a filter.
- **pgvector** - Postgres extension for vector types and HNSW/IVFFlat indexes.
- **OpenSearch k-NN** - OpenSearch's vector search (FAISS/Lucene engines) alongside BM25.
- **Amazon S3 Vectors** - vector storage and query built into S3, optimized for low cost.
- **Bedrock Knowledge Bases** - AWS managed RAG pipeline (ingest, chunk, embed, store, retrieve, generate).

**Search quality**
- **BM25** - lexical ranking by term frequency, inverse document frequency, and length normalization.
- **TF / IDF** - term frequency in a document / rarity of a term in the corpus.
- **Inverted index** - map from term to the documents containing it.
- **Dense retrieval** - retrieval by embedding similarity.
- **Hybrid search** - combining lexical and dense retrieval.
- **RRF (Reciprocal Rank Fusion)** - fused score = sum over lists of 1 / (k + rank), k usually 60.
- **SPLADE (learned sparse)** - a neural model that outputs weighted, expanded vocabulary terms for an inverted index.
- **Reranker / cross-encoder** - a model that reads query and candidate together to score relevance.
- **ColBERT (late interaction)** - per-token embeddings scored with MaxSim.
- **Query rewriting** - turning a conversational question into a standalone search query.
- **Multi-query** - generating several query paraphrases and fusing their results.
- **HyDE** - embedding a hypothetical answer instead of the question.
- **Query decomposition** - splitting a complex question into sub-questions.
- **Self-query** - extracting structured filters (ticker, period, doc type) from a natural-language question.
- **MMR** - Maximal Marginal Relevance; selects results that are relevant and non-redundant.
- **Lost in the middle** - LLMs under-use information placed in the middle of long contexts.
- **Context compression** - trimming retrieved text to the parts relevant to the query.

**Advanced RAG**
- **Agentic RAG** - an LLM agent that plans and calls retrieval and other tools in a loop.
- **Corrective RAG (CRAG)** - RAG with a retrieval evaluator that triggers corrective actions on weak results.
- **Self-RAG** - a model trained to decide when to retrieve and to critique its own output with reflection tokens.
- **GraphRAG** - retrieval over an entity-relationship graph and community summaries.
- **Knowledge graph** - entities as nodes and typed relationships as edges.
- **Text-to-SQL** - an LLM converts a question into a SQL query over structured data.
- **Semantic layer** - curated views and metric definitions that make data safe and clear to query.
- **Router** - a component that sends each question to the right pipeline.
- **Multimodal RAG** - RAG over images, charts, and scanned pages as well as text.
- **Prompt caching** - reusing a repeated prompt prefix to cut cost and latency.
- **Semantic cache** - reusing answers for semantically similar past questions.

**Evaluation**
- **Recall@K** - fraction of all relevant items that appear in the top K.
- **Precision@K** - fraction of the top K that are relevant.
- **Hit rate@K** - fraction of queries with at least one relevant item in the top K.
- **MRR** - mean over queries of 1 / rank of the first relevant item.
- **nDCG@K** - ranking quality with graded relevance and a logarithmic position discount, normalized by the ideal ranking.
- **Faithfulness / groundedness** - fraction of answer claims supported by the retrieved context.
- **Answer relevance** - how well the answer addresses the question.
- **Context precision** - whether relevant chunks are ranked high in the retrieved context.
- **Context recall** - whether the retrieved context contains everything needed for the reference answer.
- **RAGAS** - open-source library of RAG evaluation metrics, mostly LLM-judged.
- **LLM-as-judge** - using an LLM to grade outputs against criteria or references.
- **A/B test** - randomized comparison of two system variants on live traffic.
- **Regression test (for RAG)** - a fixed eval suite run in CI that blocks changes which lower quality.

**Production**
- **Latency budget** - the per-stage allocation of the end-to-end response-time target.
- **TTFT** - time to first token of a streamed LLM response.
- **Entitlements** - the content rights a user or client has licensed (e.g. which broker research they may read).
- **Document-level security** - enforcing per-document access rules inside the search engine.
- **PII** - personally identifiable information that must be detected, masked, or excluded.
- **Freshness SLO** - target time from source publication to searchable.
- **Observability / tracing** - recording every stage's inputs, outputs, scores, and latency per request.

---

## A. RAG Basics

### A.1 Definition

> **Retrieval-Augmented Generation (RAG)** is an architecture in which a language model's answer is conditioned on passages retrieved at query time from an external knowledge source, so that the output is grounded in - and can cite - information the model was not trained on or that changes over time.

Say it shorter: "RAG = search first, then let the LLM answer only from what was found, with citations."

### A.2 Drill-down

#### Overview and analogy

**RAG (Retrieval-Augmented Generation)** = before the LLM answers, you look up the relevant passages from your own documents and paste them into the prompt, then tell the model "answer only from these, and cite them".

**Analogy: an open-book exam.** The LLM is a smart student who studied up to a certain date (its training cutoff). A closed-book exam forces it to answer from memory, so it guesses when it does not know. RAG hands it the right pages of the textbook first. The student still has to read and reason, but now it can quote the page number.

Why RAG exists (the three reasons to say in an interview):
1. **Knowledge cutoff / freshness** - the model does not know yesterday's earnings call. Retrieval gives it today's data without retraining.
2. **Private / licensed data** - FactSet's broker research, transcripts, and client documents were never in the training data, and must not be.
3. **Citations and auditability** - in finance, an answer without a source is useless. RAG lets you point to "AAPL Q3 FY2025 earnings call, CFO remarks, paragraph 14".

Bonus reasons: cheaper than fine-tuning to add knowledge, easy to delete data (remove from index vs. un-train a model), and you can enforce entitlements at retrieval time.

#### The pipeline

```
OFFLINE (indexing)                                  ONLINE (query time)
-------------------                                 -------------------
ingest  -> parse -> chunk -> embed -> index         query -> (rewrite / extract filters)
 (S3,     (PDF,     (split   (text    (vector DB           -> retrieve (dense + BM25, filtered)
 EDGAR,   HTML,     into     -> vector) + metadata)        -> fuse (RRF)
 feeds)   tables)   passages)                              -> rerank (cross-encoder)
                                                           -> build prompt (top 5-10 chunks)
                                                           -> generate (LLM)
                                                           -> cite + verify grounding
```

- **Ingest**: pull from sources (EDGAR, transcript feeds, research PDFs), dedupe, version.
- **Parse**: PDF/HTML -> clean text + structure (headings, tables, speaker turns). Parsing quality is the #1 hidden cause of bad RAG.
- **Chunk**: split into retrievable units (e.g. 300-800 tokens) with metadata (ticker, fiscal period, doc type, speaker, section).
- **Embed**: turn each chunk into a vector.
- **Index**: store vectors + metadata + text in a vector store with an ANN index.
- **Retrieve**: embed the query, find nearest chunks, apply filters.
- **Rerank**: re-score the top 50-100 with a slower, more accurate model; keep the top 5-10.
- **Generate**: prompt the LLM with the question + chunks + instructions.
- **Cite**: return source IDs and verify that claims map to retrieved text.

#### Key terms (each with a one-line definition)

| Term | Definition |
|---|---|
| Corpus | The full collection of documents the system can search (all filings, transcripts, research). |
| Chunk | A small, self-contained piece of a document that is embedded and retrieved as one unit. |
| Retriever | The component that, given a query, returns the most relevant chunks (dense, keyword, or hybrid). |
| Generator | The LLM that writes the answer from the query plus retrieved context. |
| Parametric memory | Knowledge stored inside the model's weights from training - fixed at the training cutoff. |
| Non-parametric memory | Knowledge stored outside the model (an index) that can be updated, deleted, and permissioned at any time. RAG adds this. |
| Knowledge cutoff | The date after which the model has seen no training data. |
| Context window | The maximum tokens the LLM can read in one call (prompt + retrieved chunks + answer). |
| Grounding | The property that every claim in the answer is supported by the supplied context. |
| Faithfulness | How well the answer sticks to the context (no unsupported claims). |
| Citation | A pointer from an answer claim to the exact source chunk (doc, page, span). |
| Top-k | How many results a retrieval step returns. |
| Candidate set | The wide first-stage result list (e.g. 100) that a reranker narrows down. |

#### How it works internally, step by step (online path)

1. **Query understanding** - normalize the question, resolve entities ("Apple" -> company ID / AAPL), resolve time ("Q3 2025" -> Apple fiscal Q3 2025, quarter ending late June 2025), detect intent (narrative vs numeric), rewrite follow-ups into standalone queries.
2. **Candidate generation** - run dense (vector) and keyword (BM25) search in parallel, with metadata filters (ticker, period, doc type, entitlements). Get ~50-100 candidates.
3. **Fusion** - merge the two ranked lists (RRF).
4. **Reranking** - a cross-encoder re-scores each (query, chunk) pair; keep top 5-10.
5. **Context assembly** - dedupe, expand to parent sections if needed, order best-first, fit a token budget, attach chunk IDs.
6. **Generation** - prompt with instructions: answer only from context, cite IDs, say "not found" if absent.
7. **Post-processing** - validate citations, check numbers against sources, attach links/highlights, log everything for evaluation.

#### Types and variants

| Variant | What changes | Typical use |
|---|---|---|
| Naive RAG | Embed query -> top-k -> stuff into prompt | Prototypes |
| Advanced RAG | Adds pre-retrieval (query rewrite, filter extraction) and post-retrieval (rerank, compression) steps | Most production systems |
| Modular RAG | Pipeline built from swappable modules (router, retrievers, rerankers, verifiers) | Platforms serving many use cases |
| Agentic RAG | LLM plans and calls retrieval/tools in a loop | Multi-hop, comparison, research questions |
| GraphRAG | Retrieves from an entity-relationship graph and community summaries | Relationship and "whole-corpus" questions |
| Structured RAG / text-to-SQL | Retrieval is a database query | Numbers in tables (fundamentals) |

#### Comparison with related approaches

| Approach | Adds new knowledge? | Fresh data? | Citations? | Per-user permissions? | Cost profile | Best for |
|---|---|---|---|---|---|---|
| Prompt only (no retrieval) | No | No | No | No | Cheapest | General reasoning, writing |
| RAG | Yes | Yes (re-index) | Yes | Yes (filter at retrieval) | Index + retrieval + tokens | Private, changing, citable knowledge |
| Fine-tuning | Weakly, and hard to update | No (retrain) | No | No | Training + hosting | Style, format, narrow skills |
| Long-context stuffing | Yes, per call | Yes | Possible | Only if you pick docs per user | High tokens per query | Deep reading of a few known docs |
| Tool / SQL calls | Yes (structured) | Yes | Yes (query + rows) | Yes (DB security) | Cheap per query | Exact numbers |

#### When to use RAG / when not

Use it when: the knowledge is private, licensed, large, changing, or must be cited; when different users may see different documents.
Do not use it (alone) when: the answer is an exact number in a database (use SQL/API), the task is pure reasoning or writing with no external facts, or the whole source fits in context and is the same for every user (just pass it).

#### Advantages and limitations

- **Advantages**: fresh without retraining; citations and auditability; deletion and entitlements are enforceable; cheaper than fine-tuning for knowledge; model-agnostic (swap LLMs).
- **Limitations**: quality is capped by retrieval (if the right chunk is not retrieved, the answer cannot be right); added latency (retrieval + rerank); many moving parts to evaluate; weak at aggregation ("average margin across 500 companies") and arithmetic; chunking can destroy context.

### A.3 Theoretical example (worked, step by step)

Question: **"What did Apple's CFO say about gross margin guidance in Q3 2025?"**

Corpus (illustrative chunks, not real quotes):

```
c1  AAPL | Q3 FY2025 call | CFO | "We expect gross margin between 45.5% and 46.5% for the September quarter."
c2  AAPL | Q3 FY2024 call | CFO | "We expect gross margin between 45.5% and 46.5% for the September quarter."
c3  DELL | Q3 FY2025 call | CFO | "We expect gross margin to be roughly flat sequentially."
c4  AAPL | Q3 FY2025 call | CEO | "Services set an all-time revenue record."
```

Step 1 - query understanding: `ticker=AAPL, fiscal_year=2025, fiscal_quarter=3, doc_type=transcript, speaker_role=CFO, topic="gross margin guidance"`.

Step 2 - what happens **without** filters: dense similarity to "gross margin guidance" (made-up but realistic scores):
`c1 0.86, c2 0.86, c3 0.79, c4 0.41`. c1 and c2 tie - their text is identical - so the model might quote the 2024 call. c3 is close too.

Step 3 - **with** filters: only c1 and c4 survive. c1 scores 0.86, c4 0.41. The reranker gives c1 0.97, c4 0.08. Keep c1.

Step 4 - prompt:
```
Answer only from the context. Cite [id]. If not present, say so.
[c1] AAPL Q3 FY2025 earnings call, CFO: "We expect gross margin between 45.5% and 46.5% ..."
Question: What did Apple's CFO say about gross margin guidance in Q3 2025?
```

Step 5 - answer: "On the Q3 FY2025 call, the CFO guided September-quarter gross margin to 45.5%-46.5% [c1]."

Step 6 - validation: the numbers 45.5 and 46.5 appear in c1, c1 is AAPL / Q3 FY2025 / CFO, so it passes.

**Lesson**: the hard part was not "finding similar text" - it was choosing the **right company and period** among near-identical text. That is why metadata and query understanding matter more than the vector DB brand.

**Everyday analogy**: a reference librarian. You ask "what did Apple's CFO say last summer about margins?" A bad librarian brings any book about margins. A good one first walks to the Apple shelf, the 2025 section, the earnings-call binder, the CFO's pages (filters), then reads the candidates closely (rerank) and hands you one page with a bookmark (citation).

### A.4 Code: Naive RAG in ~40 lines (runnable)

```python
# pip install sentence-transformers numpy
import numpy as np
from sentence_transformers import SentenceTransformer

docs = [
    {"id": "AAPL-Q3FY25-call-p14", "ticker": "AAPL", "text":
     "CFO: We expect gross margin to be between 45.5% and 46.5% for the September quarter."},
    {"id": "AAPL-Q3FY25-call-p09", "ticker": "AAPL", "text":
     "CEO: Services revenue reached an all-time record this quarter."},
    {"id": "MSFT-Q4FY25-call-p05", "ticker": "MSFT", "text":
     "CFO: Azure growth was driven by AI infrastructure demand."},
]  # illustrative text, not real quotes

model = SentenceTransformer("BAAI/bge-small-en-v1.5")      # 384-dim, small, CPU-friendly

def embed(texts):
    return model.encode(texts, normalize_embeddings=True)  # unit vectors -> dot == cosine

doc_vecs = embed([d["text"] for d in docs])                 # OFFLINE: embed + "index"

def retrieve(query, k=2, ticker=None):
    q = embed([query])[0]
    scores = doc_vecs @ q                                   # brute-force cosine
    order = np.argsort(-scores)
    hits = [docs[i] | {"score": float(scores[i])} for i in order
            if ticker is None or docs[i]["ticker"] == ticker]
    return hits[:k]

def build_prompt(query, hits):
    ctx = "\n".join(f"[{h['id']}] {h['text']}" for h in hits)
    return (f"Answer ONLY from the context. Cite sources like [id]. "
            f"If the answer is not in the context, say you don't know.\n\n"
            f"Context:\n{ctx}\n\nQuestion: {query}\nAnswer:")

def call_llm(prompt):          # plug in Bedrock Converse / OpenAI / etc.
    return "<LLM answer here>"

q = "What did Apple's CFO say about gross margin guidance?"
hits = retrieve(q, k=2, ticker="AAPL")
print(build_prompt(q, hits))
print(call_llm(build_prompt(q, hits)))
```

What makes this "naive": no structure-aware parsing, no hybrid search, no reranker, no query understanding (it did not extract "Q3 2025"), no grounding check. Every later section fixes one of these.

### A.5 Common traps and misconceptions

- Thinking RAG is "just a vector DB". Most failures are in **parsing, chunking, filters, and evaluation**, not the index.
- No "I don't know" path -> the model fills gaps with plausible numbers. Deadly for financial data.
- Ignoring **fiscal vs calendar periods**: Apple's fiscal Q3 2025 ends late June 2025. "Q3 2025" is ambiguous; resolve it explicitly.
- Stuffing 30 chunks into context "to be safe" -> more noise, higher cost, lost-in-the-middle.
- No metadata -> you cannot filter by ticker/period/doc type, so semantically similar text from the wrong company wins.
- Treating numbers in tables like prose (see G and Scenario questions).

### A.6 Q&A

#### Basic

**Q1. What is RAG and why would FactSet use it instead of just calling an LLM?**
RAG retrieves relevant passages from your own corpus and grounds the LLM's answer in them. FactSet needs it for three reasons: the model does not know last night's earnings call (freshness), the content is licensed and private (transcripts, broker research), and every answer needs a citation an analyst can click. Example: for "What did Apple's CFO say about gross margin guidance in Q3 2025?" I retrieve the CFO's remarks from that specific call and the answer cites the paragraph.

**Q2. Walk me through the RAG pipeline end to end.**
Offline: ingest, parse, chunk, embed, index. Online: understand the query, retrieve, rerank, generate, cite. In practice I add a query-understanding step that extracts filters (ticker AAPL, fiscal period, doc type = transcript, speaker role = CFO) before retrieval, and a grounding check after generation. The pieces that move quality the most are parsing, chunking with metadata, hybrid retrieval, and reranking.

**Q3. RAG vs fine-tuning - when do you use which?**
RAG adds knowledge; fine-tuning changes behavior. If the problem is "the model does not know our data or it changes daily", use RAG. If the problem is "the model knows enough but the output style, format, or a narrow task skill is wrong", fine-tune (or better prompting first). They combine well: fine-tune a small model to follow citation format, and still use RAG for facts. Fine-tuning facts in is also bad for deletion and entitlements - you cannot "un-train" one client's document.

**Q4. What are the main failure modes of RAG?**
Two buckets: retrieval failures and generation failures. Retrieval: right doc not indexed, bad parsing, chunk split the answer, wrong company/period retrieved, missing filters, top-k too small. Generation: model ignores context, merges facts from two chunks wrongly, invents numbers, or fails to say "I don't know". I diagnose by checking first whether the gold chunk was in the retrieved set - that tells me which bucket I am in.

**Q5. What is the difference between parametric and non-parametric memory?**
Parametric memory is what the model learned into its weights during training; non-parametric memory is an external store, like a vector index, that the model reads at query time. Parametric memory is frozen at the training cutoff, cannot be permissioned per user, and cannot be cleanly deleted. Non-parametric memory can be updated in minutes, filtered per user's entitlements, and cited. RAG is the technique of adding non-parametric memory to an LLM.

**Q6. What does "grounding" mean, and how is it different from "relevance"?**
Grounding means every claim in the answer is supported by the provided sources; relevance means the answer addresses the question. An answer can be relevant but ungrounded ("Apple guided 47%" when the source says 45.5-46.5%), or grounded but irrelevant (quoting a true but unrelated sentence). In evaluation I measure them separately: faithfulness or groundedness for the first, answer relevance for the second.

#### Intermediate

**Q7. How do you decide top-k?**
Retrieve wide, then rerank narrow. Typically retrieve 50-100 candidates with hybrid search, rerank, and pass 5-10 chunks to the LLM. The first k is tuned for recall (Recall@50), the final k for precision and token budget. I tune both on a golden set: increase final k until answer quality stops improving or starts dropping.

**Q8. Why does parsing matter so much?**
Because the retriever can only find what the parser preserved. A 10-K PDF parsed badly turns a table into a stream of numbers with no headers, merges two columns, or drops footnotes. Then no embedding model can recover "Q3 gross margin = 46.5%". I use layout-aware parsers (e.g. Textract, unstructured, Docling, or Bedrock Data Automation - verify current options), keep tables as structured objects, and for SEC filings prefer the HTML/iXBRL source over the PDF because XBRL already tags the numbers.

**Q9. How do you make the model say "I don't know"?**
Three layers: instruction, threshold, and verification. Instruction: "if the context does not contain the answer, say so". Threshold: if the best reranker score is below a calibrated cutoff, skip generation and return "no supporting source found". Verification: a post-check that every number and claim in the answer appears in a cited chunk. In finance a confident wrong number is worse than no answer.

#### Advanced

**Q10. What is the difference between "retrieve-then-generate" and agentic RAG?**
Classic RAG retrieves once with the user's question. Agentic RAG lets the LLM decide what to retrieve, from which tool, and whether to retrieve again. For "Compare Apple's and Microsoft's gross margin guidance over the last 4 quarters", an agent decomposes into 8 sub-queries or one SQL query plus transcript lookups. More capable, but slower, costlier, and harder to evaluate - so I route only complex questions to the agent path. (Details in section G.)

**Q11. Where do you put the citations and how do you guarantee they are real?**
The model cites chunk IDs that I gave it, never URLs it invents. I put IDs in brackets in the context, require the same IDs in the answer, then validate: any cited ID not in the retrieved set is stripped, and any sentence with a number must cite a chunk that contains that number. The UI resolves IDs to document, page, and highlighted span.

#### Scenario

**Q12. A PM says "the bot answered a question about Apple using Microsoft's call". What happened and how do you fix it?**
Most likely retrieval had no company filter, so semantically similar CFO-speak from another company outranked Apple's. Fix: extract entities in a query-understanding step (ticker = AAPL via an entity resolver, not just string match), apply it as a metadata pre-filter, and add a check that every cited chunk's ticker matches the requested ticker. Then add this case to the regression set so it never comes back.

---

## B. Chunking

### B.1 Definition

> **Chunking** is the process of segmenting documents into smaller, self-contained retrieval units that are embedded and indexed separately, chosen to balance retrieval precision (small, focused units) against contextual completeness (enough surrounding information to be understood and answered from).

### B.2 Drill-down

#### Overview and analogy

**Chunking** = cutting documents into pieces small enough to retrieve precisely, but big enough to make sense on their own.

**Analogy: index cards from a textbook.** If each card holds one word, you find exact matches but lose meaning. If each card holds a whole chapter, you always "find" the right card but it is full of irrelevant text and costs a lot to read. Good chunking = one idea per card, with the chapter title written at the top.

The main strategies:

| Strategy | How it works | Good for | Weakness |
|---|---|---|---|
| Fixed size + overlap | Every N tokens, overlap M (e.g. 512 / 64) | Baseline, uniform text | Cuts mid-sentence, mid-table |
| Recursive | Split on `\n\n`, then `\n`, then `. `, then space until under size | General prose | Still structure-blind |
| Sentence / semantic | Split at sentences; merge neighbors while embedding similarity stays high, cut where topic shifts | Long narrative (MD&A, transcripts) | Extra embedding cost; uneven sizes |
| Structure / heading-aware | Use document tree: 10-K Item 7 > subsection > paragraph; transcript speaker turns | SEC filings, transcripts | Needs a good parser |
| Table-aware | Keep each table (or row group) whole; repeat headers; add caption + units | Financial statements, KPI tables | Wide tables blow token budgets |
| Parent-child (small-to-big) | Embed small child chunks (sentences/paragraphs); return the larger parent section to the LLM | Precise match + full context | More storage, two-hop lookup |
| Late chunking | Run a long-context embedding model over the whole doc first, then pool token embeddings per chunk | Chunks that depend on context ("it", "the company") | Needs long-context embedder that exposes token embeddings |
| Contextual retrieval | LLM writes a 1-2 sentence context for each chunk ("This is from Apple's Q3 FY2025 call, CFO guidance section...") and you prepend it before embedding and BM25 indexing | Chunks that lose meaning out of context | LLM cost at ingest (use prompt caching) |

For earnings-call transcripts, the natural unit is the **speaker turn** (with Q&A pairs kept together: analyst question + executive answer). For 10-Ks, the natural unit is **Item -> subsection -> paragraph**, plus tables as their own chunks.

**Chunk size trade-off**: small chunks (100-300 tokens) = precise matching, but lose context; large (800-1500) = more context, but the embedding becomes a blurry average of several topics and you pay more tokens. A common starting range is 300-800 tokens with 10-20% overlap, then tune on your eval set.

**Metadata on every chunk** (this is what makes financial RAG work):
`doc_id, chunk_id, ticker, company_id (entity ID, not name), doc_type (10-K/10-Q/transcript/research), fiscal_year, fiscal_quarter, period_end_date, filing_date, section (e.g. "Item 7 MD&A"), speaker, speaker_role (CFO), page, char_span, source_url, entitlement_tags, version, embedding_model`.

#### Key terms

| Term | Definition |
|---|---|
| Chunk size | Length of a chunk, ideally measured in the embedder's tokens (not characters). |
| Overlap | Tokens repeated between consecutive chunks so boundary sentences appear in both. |
| Separator hierarchy | Ordered list of split points (section > paragraph > line > sentence > word) used by recursive chunking. |
| Boundary | The point where one chunk ends; a "bad boundary" cuts an idea, table, or Q&A pair in half. |
| Semantic breakpoint | A position where embedding similarity between adjacent sentences drops, signalling a topic change. |
| Parent / child | Large unit returned to the LLM / small unit used for matching, linked by `parent_id`. |
| Breadcrumb | The heading path for a chunk, e.g. "10-K FY2025 > Item 7 MD&A > Gross Margin". |
| Contextual prefix | A short situating text prepended to a chunk before indexing (contextual retrieval). |
| Late chunking | Embedding the whole document first, then pooling token embeddings per chunk span. |
| Chunk metadata | Structured fields stored with the chunk (ticker, period, section, speaker, entitlements) used for filters and citations. |

#### How the main methods work internally

**Fixed-size with overlap** - (1) tokenize the document; (2) take tokens [0, N); (3) next chunk starts at N - overlap; (4) repeat. Simple and predictable, but it cuts wherever the count lands.

**Recursive** - (1) try to split on the coarsest separator (`\n\n`); (2) any piece still above the size limit is split again on the next separator (`\n`, then `. `, then space); (3) small neighbors are merged back up to the limit. Respects paragraphs when it can.

**Semantic** - (1) split into sentences; (2) embed each; (3) compute cosine between neighbors; (4) put a breakpoint where similarity drops below a threshold (e.g. the 90th percentile of distances); (5) enforce min/max sizes.

**Structure-aware** - (1) parse into a tree (filing Items, headings, paragraphs, tables; transcript sections, speaker turns); (2) chunk at node boundaries; (3) attach the breadcrumb and metadata; (4) sub-split only nodes that are too big.

**Parent-child** - (1) create parents (sections); (2) split each into children (paragraphs or sentences); (3) embed only children; (4) at query time, retrieve children, map to parents, dedupe, return parents.

**Contextual retrieval** - (1) for each chunk, give an LLM the whole document and the chunk; (2) ask for 1-2 sentences situating it; (3) index `prefix + chunk` for both embedding and BM25; (4) show only the original chunk to the user.

**Late chunking** - (1) run a long-context embedder over the whole document; (2) get one vector per token, each influenced by the whole document; (3) mean-pool the token vectors inside each chunk's span.

#### Comparison: three ways of adding context to chunks

| | Parent-child | Contextual retrieval | Late chunking |
|---|---|---|---|
| Where context goes | Into the **LLM prompt** (bigger text returned) | Into the **index** (text prefix) | Into the **vector** (pooled tokens) |
| Helps BM25? | No | Yes | No |
| Ingest cost | Low | One LLM call per chunk (cache the doc) | One long embedding pass per doc |
| Query cost | More prompt tokens | None extra | None extra |
| Needs special model? | No | Any LLM | Long-context embedder exposing token outputs |

#### Choosing a size: the trade-off

| Smaller chunks (100-300 tokens) | Larger chunks (800-1500 tokens) |
|---|---|
| Sharper embeddings, precise matches | Embedding is an average of several ideas (blurry) |
| Less noise in the prompt | More context per hit |
| Risk: answer split across chunks, pronouns lose their referent | Risk: fewer distinct hits fit the token budget |
| More vectors (memory, cost) | Fewer vectors |

#### When to use which

- Clean structure available (filings, transcripts, HTML) -> **structure-aware first**, then recursive inside large nodes.
- Unstructured long text (news, research prose) -> recursive, A/B test semantic.
- Tables -> **table-aware** (or better, structured storage + SQL).
- Facts need surrounding context -> parent-child.
- Chunks full of "it", "the company", "this quarter" -> contextual retrieval or late chunking.

#### Advantages and limitations (summary)

Structure-aware chunking gives the best boundaries but depends on parser quality. Fixed-size is robust and simple but blind. Semantic adapts to content but costs embeddings and can produce odd sizes. Context-adding methods fix "orphaned" chunks at extra ingest or prompt cost.

### B.3 Theoretical example: one transcript passage chunked three ways

Passage (illustrative):

```
Analyst: Can you talk about gross margin for the September quarter, and how tariffs factor in?
CFO: Sure. We expect gross margin between 45.5% and 46.5%. That includes an estimated
impact from tariffs. Services margins remain strong.
Analyst: Thanks. And on capital return?
CFO: We continue to target net cash neutral over time.
```

Query: "Apple CFO gross margin guidance September quarter tariffs".

**Way 1 - fixed size, roughly 20 words, no overlap**
```
F1: "Analyst: Can you talk about gross margin for the September quarter, and how tariffs factor in? CFO: Sure. We"
F2: "expect gross margin between 45.5% and 46.5%. That includes an estimated impact from tariffs. Services margins remain"
F3: "strong. Analyst: Thanks. And on capital return? CFO: We continue to target net cash neutral over time."
```
F1 matches the query best (it contains the analyst's words) but holds no answer. F2 has the numbers but has lost "CFO" and "September quarter". F3 mixes two topics.

**Way 2 - sentence chunks (one sentence each)**
`S3 = "We expect gross margin between 45.5% and 46.5%."` - precise, but which company, which quarter, who said it? Nothing in the text. A filter-less search can retrieve this from any company.

**Way 3 - structure-aware (Q&A pair per chunk + metadata)**
```
P1 [AAPL | Q3 FY2025 call | Q&A | CFO]:
   Analyst question on September-quarter gross margin and tariffs + CFO answer (45.5%-46.5%, includes tariff impact).
P2 [AAPL | Q3 FY2025 call | Q&A | CFO]:
   Analyst question on capital return + CFO answer.
```
P1 contains both the question vocabulary and the answer, one topic only, with metadata for filters.

| | Matches query? | Contains answer? | Self-contained? | Single topic? |
|---|---|---|---|---|
| Fixed 20 words | F1 yes | F1 no, F2 yes | No | No (F3) |
| Sentence | S3 partly | Yes | **No** | Yes |
| Structure-aware | **Yes** | **Yes** | **Yes** | **Yes** |

**Chunk count arithmetic**: a 10-K of ~60,000 tokens, chunk size 500, overlap 50 -> stride 450 -> about 60,000 / 450 = ~134 chunks. With 1,000-token chunks: ~67. Double the chunks = double the vectors, but each one is sharper.

**Analogy**: cutting a newspaper into clippings. Cut every 10 cm (fixed size) and headlines get separated from their stories. Cut per sentence and each clipping is meaningless alone. Cut per article and keep the headline and date on each clipping (structure-aware + metadata) and you can file and find them.

### B.4 Code: recursive, table-aware, parent-child, and contextual chunks

```python
import re, uuid

def recursive_split(text, max_chars=1500, seps=("\n\n", "\n", ". ", " ")):
    """Split on the coarsest separator that keeps pieces under max_chars."""
    if len(text) <= max_chars:
        return [text]
    for sep in seps:
        parts = text.split(sep)
        if len(parts) == 1:
            continue
        chunks, buf = [], ""
        for p in parts:
            piece = p + sep
            if len(buf) + len(piece) > max_chars and buf:
                chunks.append(buf.strip()); buf = ""
            buf += piece
        if buf.strip():
            chunks.append(buf.strip())
        # recurse on anything still too long
        out = []
        for c in chunks:
            out.extend(recursive_split(c, max_chars, seps) if len(c) > max_chars else [c])
        return out
    return [text[i:i + max_chars] for i in range(0, len(text), max_chars)]

def table_to_chunks(caption, header, rows, units, rows_per_chunk=10, meta=None):
    """Table-aware: each chunk repeats caption + units + header so it stands alone."""
    head = "| " + " | ".join(header) + " |\n|" + "---|" * len(header)
    for i in range(0, len(rows), rows_per_chunk):
        body = "\n".join("| " + " | ".join(map(str, r)) + " |" for r in rows[i:i + rows_per_chunk])
        yield {"text": f"{caption} ({units})\n{head}\n{body}",
               "chunk_type": "table", **(meta or {})}

def parent_child(section_text, meta, child_chars=400):
    """Small-to-big: embed children, return parent at query time."""
    parent_id = str(uuid.uuid4())
    parent = {"id": parent_id, "text": section_text, "level": "parent", **meta}
    children = [{"id": str(uuid.uuid4()), "parent_id": parent_id, "text": c,
                 "level": "child", **meta}
                for c in recursive_split(section_text, max_chars=child_chars)]
    return parent, children

def contextualize(chunk_text, doc_meta):
    """Contextual retrieval: prepend a short situating context (normally LLM-generated,
    here templated from metadata - cheap version that already helps a lot)."""
    ctx = (f"Source: {doc_meta['company']} ({doc_meta['ticker']}) {doc_meta['doc_type']}, "
           f"fiscal {doc_meta['fiscal_period']}, section: {doc_meta['section']}, "
           f"speaker: {doc_meta.get('speaker', 'n/a')}.")
    return ctx + "\n" + chunk_text   # embed AND BM25-index this string; display original

# example
meta = {"ticker": "AAPL", "company": "Apple Inc.", "doc_type": "earnings call",
        "fiscal_period": "Q3 FY2025", "section": "Prepared remarks", "speaker": "CFO"}
parent, kids = parent_child("We expect gross margin to be between ... " * 20, meta)
print(len(kids), "children ->", parent["id"])
print(contextualize(kids[0]["text"], meta)[:160])
for c in table_to_chunks("Condensed Consolidated Statements of Operations", ["Line item", "Q3 FY25", "Q3 FY24"],
                         [["Net sales", "x", "y"], ["Gross margin", "x", "y"]], "USD millions", meta=meta):
    print(c["text"])
```

LLM-generated contextual retrieval (Anthropic's published method, Sept 2024): for each chunk, send `<document>{whole doc}</document><chunk>{chunk}</chunk>` and ask for a short context that situates it. Prompt caching the document makes this affordable because the whole document is reused across all its chunks. Anthropic reported large reductions in retrieval failures when combining contextual embeddings + contextual BM25 + reranking - quote it as "their reported results", and measure on your own data.

**Late chunking** in one sentence: embed the full document once with a long-context model, then average the token embeddings inside each chunk's span, so every chunk vector "saw" the whole document (Jina AI, 2024).

### B.5 Common traps and misconceptions

- Splitting a table across chunks so the header ("Q3 FY25", "USD millions") is in one chunk and the numbers in another.
- Splitting an analyst question from the executive's answer in a transcript.
- Overlap that is too large -> near-duplicate chunks crowd out the top-k (use MMR or dedupe).
- Measuring chunk size in characters when your embedder truncates at a token limit (silent truncation = lost text).
- Forgetting to store `char_span` / page -> cannot highlight citations.
- Changing the chunker without re-running eval - chunking is a hyperparameter, version it.
- Embedding the contextual prefix but displaying it to the user as if it were source text.

### B.6 Q&A

#### Basic

**Q13. Why do we chunk at all? Why not embed the whole document?**
Because one vector for a 100-page 10-K is an average of everything, so it matches nothing precisely, and you could not fit it in the prompt anyway. Chunking gives precise retrieval and lets you send only the relevant 2-5 pages to the LLM. Also most embedding models have input limits (often 512 to 8k tokens), and quality degrades well before that limit.

**Q14. What chunk size do you start with?**
I start around 400-600 tokens with ~10-15% overlap for prose, then tune on a golden set. Small chunks for fact lookup ("what was the guidance range"), larger or parent-child for "explain the drivers" questions. For transcripts I chunk by speaker turn; for filings by section and paragraph; tables separately.

**Q15. What is chunk overlap for, and what's the downside?**
Overlap keeps a sentence that straddles a boundary present in both chunks so the answer is not cut in half. Downside: more chunks, more storage, and near-duplicates that waste top-k slots. Structure-aware chunking reduces the need for overlap because you cut at natural boundaries.

**Q16. What is the difference between fixed-size and recursive chunking?**
Fixed-size chunking cuts every N tokens regardless of content; recursive chunking tries natural separators from coarse to fine - paragraphs, then lines, then sentences - and only cuts mid-sentence as a last resort. Both enforce a maximum size, but recursive respects text structure, so fewer ideas get split. Fixed-size is fine as a baseline or for uniform text; recursive is the better general default.

**Q17. What is the difference between parent-child retrieval and contextual retrieval?**
Both fix chunks that lack context, but in different places. Parent-child puts context in the prompt: match on a small child, return its larger parent. Contextual retrieval puts context in the index: prepend an LLM-written situating sentence to each chunk before embedding and BM25. Parent-child costs prompt tokens at query time; contextual retrieval costs LLM calls at ingest, and it also improves keyword search. They can be combined.

#### Intermediate

**Q18. Explain parent-child (small-to-big) retrieval.**
You index small chunks for precise matching, but give the LLM the bigger parent for context. Example: the child sentence "we expect gross margin between 45.5% and 46.5%" matches the query precisely; the parent is the whole CFO guidance block including revenue and opex guidance, which the LLM needs to answer completely. Implementation: store `parent_id` on each child; after retrieval, dedupe by parent and fetch parents from a doc store.

**Q19. How do you chunk an earnings-call transcript?**
By speaker turn, with metadata for speaker name and role, and I keep each analyst question with the management answer. Prepared remarks are long, so I sub-split CFO remarks by paragraph but keep the speaker label and call header in each chunk. Metadata: ticker, fiscal quarter, call date, section (prepared remarks vs Q&A), speaker_role. That lets me filter "CFO, Q&A section, AAPL, Q3 FY2025" before vector search.

**Q20. How do you chunk a 10-K?**
Follow the filing structure: Items (1, 1A Risk Factors, 7 MD&A, 8 Financial Statements), then subsections and paragraphs. Each chunk carries `section` metadata and a breadcrumb like "10-K FY2025 > Item 7 MD&A > Gross Margin". Financial statement tables go through the table path (or better, come from XBRL facts into SQL). I prefer parsing the HTML/iXBRL from EDGAR over PDFs because headings and tables survive.

**Q21. What is semantic chunking and is it worth it?**
Semantic chunking cuts where meaning shifts: embed each sentence, and start a new chunk when similarity between neighbors drops below a threshold. It helps on long unstructured narrative. But it costs extra embeddings and results vary; when documents have real structure (filings, transcripts), structure-aware chunking usually beats it. I treat it as an option to A/B on the eval set, not a default.

#### Advanced

**Q22. What is contextual retrieval and why does it help?**
You prepend a short, document-aware context to each chunk before embedding and BM25 indexing. A chunk like "It increased 200 basis points year over year" is useless alone; with "Apple Q3 FY2025 call, CFO, discussing Services gross margin" prepended, both dense and keyword search can find it. Cost is one LLM call per chunk at ingest, made cheaper with prompt caching on the parent document. Anthropic reported big drops in retrieval failure with it; I would validate on our own golden set.

**Q23. What is late chunking and how is it different from contextual retrieval?**
Late chunking gives each chunk context by embedding the whole document first and pooling token embeddings per chunk span, with no LLM call. Contextual retrieval adds context as text, generated by an LLM. Late chunking is cheaper at ingest but needs a long-context embedding model that exposes token-level outputs and only helps dense retrieval; contextual retrieval also helps BM25 and is model-agnostic.

**Q24. How do you handle tables when chunking?**
Never split a table without repeating its header, caption, units, and period. Small tables become one chunk; large ones are split by row groups with the header repeated, or converted to "row sentences" ("Apple, Q3 FY2025, Gross margin, 46.x%, USD"). But for numeric questions, the real answer is to store the table as structured data and query it with SQL - retrieval of a table chunk is a fallback, not the primary path.

#### Scenario

**Q25. Users say "answers for transcript Q&A questions are missing the actual answer". What do you check?**
I check whether the chunker separated the analyst's question from management's answer. The query "what did the CFO say about China demand" matches the analyst's question chunk (which contains "China demand") but the answer is in the next chunk. Fix: chunk Q&A as question+answer pairs, or use parent-child so retrieving either returns the pair. Verify with retrieval metrics before and after.

**Q26. You changed chunk size from 512 to 1024 and answer quality got worse even though Recall@10 went up. Why?**
Bigger chunks make recall look better because each chunk covers more text, but each chunk is now a blurrier embedding and brings more noise into the prompt. Recall@K is not comparable across chunk sizes unless you measure at the "answer span found" level and hold the token budget fixed. I would compare at equal context tokens, look at faithfulness and answer correctness, and probably move to parent-child: small chunks for matching, larger parents for context.

---

## C. Embeddings

### C.1 Definition

> An **embedding** is a dense, fixed-length vector of real numbers produced by a trained encoder model that maps a piece of text (or an image) into a continuous vector space in which geometric closeness - typically cosine similarity - reflects semantic similarity.

> An **embedding model** (for retrieval) is a neural encoder trained, usually with contrastive learning, so that a query and the passages that answer it are mapped close together and unrelated passages far apart.

### C.2 Drill-down

#### Overview and analogy

An **embedding** is a list of numbers (a vector) that places a piece of text on a "map of meaning" so that texts with similar meaning land close together.

**2-D analogy: a city map.** Imagine every sentence is a pin on a map. "Gross margin guidance" and "expected margin outlook" land in the same neighborhood. "Share buyback" is a few streets away. "Weather in Paris" is in another city. A real embedding is the same idea with 384-3072 dimensions instead of 2, which lets it encode many "directions" of meaning at once (topic, sentiment, entity, tense...).

```
     ^ "profitability"
     |   * "gross margin guidance"
     |   * "margin outlook for Sept quarter"
     |
     |              * "share repurchase"
     +-------------------------------> "capital allocation"
                            * "dividend increase"
```

**Similarity measures:**
- **Cosine similarity** = angle between vectors (ignores length). Range -1..1.
- **Dot product** = cosine x |a| x |b|. Same as cosine if vectors are **normalized** to length 1.
- **L2 (Euclidean) distance** = straight-line distance. For unit vectors, `||a-b||^2 = 2 - 2*cos(a,b)`, so the ranking is identical to cosine.
- Rule: use the metric the model was trained with. If you normalize, all three give the same ranking, and dot product is fastest.

**Model landscape (late 2026 - verify current versions and prices):**

| Family | Examples | Notes |
|---|---|---|
| OpenAI | text-embedding-3-small (1536-d), text-embedding-3-large (3072-d) | `dimensions` parameter = Matryoshka truncation; ~8k token input |
| Cohere | Embed v3 (1024-d), Embed v4 | v4 multimodal (text + images), Matryoshka sizes, int8/binary output types; on Bedrock |
| Amazon | Titan Text Embeddings V2 (1024/512/256), Nova multimodal embeddings (verify) | Native on Bedrock, stays in AWS account boundary |
| Open source | BGE (bge-large-en-v1.5, BGE-M3), E5 (multilingual-e5), GTE, Nomic, Qwen3-Embedding, Jina | Self-host on SageMaker/GPU; BGE-M3 does dense + sparse + multi-vector |
| Domain | Voyage finance/law models (verify), fine-tuned in-house | Can win on financial jargon |

Choose by: quality on **your** eval set (MTEB is only a starting point), max input length, dimensions (memory cost), languages, latency, price, data residency (Bedrock/VPC), and license.

**Matryoshka embeddings (MRL)**: the model is trained so the first 256 dims are already a good embedding, the first 512 better, etc. You can truncate 3072 -> 1024 and **re-normalize**, cutting memory 3x with a small quality loss. Common pattern: search with short vectors, rescore with full ones.

**Quantization**: store vectors with fewer bits.
- float32: 4 bytes/dim (1024-d = 4 KB/vector).
- float16 / bfloat16: 2 bytes/dim, nearly lossless.
- int8 (scalar quantization): 1 byte/dim, 4x smaller, small recall loss.
- binary: 1 bit/dim, 32x smaller, compare with Hamming distance; big recall loss unless you **oversample + rescore** with float vectors.

**Multilingual**: use a multilingual model (multilingual-e5, BGE-M3, Cohere multilingual, Titan V2 supports many languages) so a Japanese filing and an English question share one space. Test cross-lingual retrieval explicitly.

**Fine-tuning embeddings**: train on (query, positive chunk, hard negative) triples from your domain, using contrastive loss (e.g. MultipleNegativesRankingLoss). Hard negatives in finance: same company, wrong quarter; same metric, wrong company.

**Re-embedding on model change**: vectors from two different models are **not comparable**. Changing the model = re-embed the whole corpus into a new index, then switch (blue-green). Always store `embedding_model` + version on each record.

#### Key terms

| Term | Definition |
|---|---|
| Dimension (d) | Number of values in the vector (e.g. 384, 768, 1024, 1536, 3072). |
| Dense vector | Every dimension has a (usually non-zero) value; meaning is spread across all of them. |
| Sparse vector | Most dimensions are zero; non-zero ones correspond to vocabulary terms (BM25, SPLADE). |
| Multi-vector | One vector per token (ColBERT, ColPali); scored by late interaction (MaxSim). |
| Encoder | A transformer that reads text and outputs contextual token vectors. |
| Pooling | Turning token vectors into one vector: mean pooling, CLS token, or last-token pooling. |
| Bi-encoder | Query and document are embedded independently; similarity is computed afterwards. |
| Contrastive learning | Training that pulls matching (query, passage) pairs together and pushes non-matching pairs apart. |
| In-batch negatives | Using the other passages in a training batch as negatives for each query. |
| Hard negative | A negative that looks relevant but is wrong (same company, wrong quarter). |
| Cosine similarity | Dot product of two vectors divided by the product of their lengths; measures angle. |
| L2 norm | Length of a vector, sqrt(sum of squares). |
| Normalization | Dividing a vector by its L2 norm so its length is 1. |
| MTEB | Massive Text Embedding Benchmark - public leaderboard across many tasks and languages. |
| Matryoshka (MRL) | Training so that prefixes of the vector (first 256, 512, ...) are themselves good embeddings. |
| Quantization | Storing each dimension with fewer bits (float16, int8, 1-bit binary). |
| Asymmetric retrieval | Short queries vs long passages; models use query/passage prefixes or input types to handle it. |

#### How an embedding is produced, step by step

1. **Tokenize**: "gross margin guidance" -> subword tokens.
2. **Encode**: a transformer turns each token into a contextual vector (e.g. 1024-d), where each token "sees" the others through attention.
3. **Pool**: combine token vectors into one (mean of all tokens, or the special CLS/last token).
4. **(Optional) project / truncate**: some models project to a target size; Matryoshka models allow truncation.
5. **Normalize**: scale to length 1 so cosine = dot product.

#### How a retrieval embedder is trained, step by step

1. Collect pairs: (question, passage that answers it) - from search logs, QA datasets, or synthetic questions.
2. In each batch of B pairs, each query has 1 positive and B-1 in-batch negatives (+ mined hard negatives).
3. Compute similarity of the query with every passage in the batch.
4. Apply a contrastive loss (InfoNCE / MultipleNegativesRankingLoss): softmax over similarities, maximize the probability of the positive.
5. Repeat: matching pairs drift together, others apart - this is what makes "closeness = relevance".

#### Similarity metrics compared

| Metric | Formula | Range | Sensitive to length? | Note |
|---|---|---|---|---|
| Cosine | a.b / (\|a\| \|b\|) | -1..1 | No | Angle only; the usual choice for text |
| Dot (inner product) | sum a_i b_i | unbounded | Yes | Equals cosine if normalized; fastest |
| L2 (Euclidean) | sqrt(sum (a_i - b_i)^2) | 0..inf | Yes | For unit vectors: L2^2 = 2 - 2cos |

#### Representation types compared

| | Dense | Sparse (BM25 / SPLADE) | Multi-vector (ColBERT) |
|---|---|---|---|
| Captures | Meaning, paraphrase | Exact terms (+ learned expansion for SPLADE) | Token-level meaning |
| Weak at | Rare tokens, IDs, numbers | Synonyms (BM25) | Storage size |
| Index | ANN (HNSW, IVF) | Inverted index | Specialized (PLAID) or multi-vector support |
| Storage | 1 vector / chunk | Few non-zeros / chunk | 1 vector / token (large) |

#### Model selection criteria (in order)

1. Retrieval quality on **your** golden set (MTEB is a shortlist, not a decision).
2. Max input tokens vs your chunk size.
3. Dimensions -> memory and latency.
4. Languages needed.
5. Deployment: managed API vs Bedrock (in AWS boundary) vs self-hosted; data residency.
6. Cost per million tokens and throughput limits.
7. License and long-term availability (model deprecation forces re-embedding).

#### When to use bigger vs smaller vectors

Bigger (1536-3072) when quality matters most and the corpus is modest. Smaller / truncated (256-768) or quantized when the corpus is huge, latency is tight, or you rescore with full vectors anyway.

#### Advantages and limitations of embeddings

- **Advantages**: capture paraphrase and meaning; language-agnostic with multilingual models; one fixed-size representation per chunk; fast ANN search.
- **Limitations**: weak on exact identifiers, numbers, dates, negation ("did not raise guidance" ~ "raised guidance"); a single vector compresses a whole chunk (information loss); model-specific spaces (no mixing); domain shift on financial jargon.

### C.3 Theoretical example: cosine, dot, and L2 by hand on 3-d vectors

Pretend 3 dimensions mean `[profitability, guidance/outlook, capital-return]`.

```
q  = [1, 2, 2]     "margin guidance"           |q|  = sqrt(1+4+4)  = 3
d1 = [2, 1, 2]     "gross margin outlook"      |d1| = sqrt(4+1+4)  = 3
d2 = [0, 0, 3]     "buyback plans"             |d2| = 3
d3 = [2, -2, 1]    "unrelated text"            |d3| = sqrt(4+4+1)  = 3
```

| | q . d | cosine = dot / (3 x 3) | L2 distance |
|---|---|---|---|
| d1 | 1x2 + 2x1 + 2x2 = **8** | 8/9 = **0.889** | \|[-1, 1, 0]\| = sqrt(2) = **1.414** |
| d2 | 0 + 0 + 6 = **6** | 6/9 = **0.667** | \|[1, 2, -1]\| = sqrt(6) = **2.449** |
| d3 | 2 - 4 + 2 = **0** | 0/9 = **0.000** | \|[-1, 4, 1]\| = sqrt(18) = **4.243** |

All three metrics give the same order (d1 > d2 > d3) **because all vectors have the same length**. Check the identity on d1: L2^2 = 2 = |q|^2 + |d1|^2 - 2 q.d1 = 9 + 9 - 16 = 2. Correct.

Now add an un-normalized vector that points the **same direction** as d1 but is twice as long: `d4 = [4, 2, 4]`.
- dot(q, d4) = 4 + 4 + 8 = **16** (twice d1's) -> dot product says d4 is "more relevant".
- cosine(q, d4) = 16 / (3 x 6) = **0.889** (same as d1) -> cosine says they are equally relevant.
- Lesson: if you use dot product on un-normalized vectors, longer vectors win regardless of meaning. Normalize.

**Matryoshka truncation example**: keep only the first 2 dims. q' = [1, 2], d1' = [2, 1]: cosine = (2 + 2) / (sqrt5 x sqrt5) = 4/5 = **0.80** (was 0.889). Truncation keeps the rough ranking at lower cost; you must re-normalize the truncated vectors.

**Binary quantization example**: sign of each value -> bit. q -> [1,1,1], d1 -> [1,1,1], d3 -> [1,0,1]. Hamming(q, d1) = 0, Hamming(q, d3) = 1. Rough ranking survives with 1 bit per dimension; rescoring with the full floats restores precision.

**Memory arithmetic**: 1 million chunks x 1024 dims:
float32 = 4 bytes x 1024 x 1M = **4.1 GB**; float16 = 2.0 GB; int8 = 1.0 GB; binary = 128 bytes x 1M = **128 MB**.

**Analogy**: GPS coordinates for meaning. Two cafes on the same street have close coordinates even if their names share no letters. Cosine asks "are they in the same direction from the city center?"; L2 asks "how far apart are the pins?". If every pin is the same distance from the center (normalized), both questions give the same answer.

### C.4 Code: similarity, normalization, Matryoshka, binary quantization, batching

```python
import numpy as np
rng = np.random.default_rng(0)

a = np.array([3.0, 4.0]); b = np.array([6.0, 8.0]); c = np.array([4.0, -3.0])
cos = lambda x, y: x @ y / (np.linalg.norm(x) * np.linalg.norm(y))
print("cos(a,b)", cos(a, b), "dot", a @ b, "L2", np.linalg.norm(a - b))  # cos=1 but L2 != 0
print("cos(a,c)", cos(a, c))                                            # 0 -> orthogonal

def normalize(X): return X / np.linalg.norm(X, axis=-1, keepdims=True)

# --- Matryoshka truncation: truncate THEN re-normalize ---
full = normalize(rng.normal(size=(10_000, 1024)).astype(np.float32))
short = normalize(full[:, :256])               # 4x less memory

# --- binary quantization + rescoring ---
def to_binary(X): return np.packbits(X > 0, axis=1)          # 1024 dims -> 128 bytes
def hamming(qb, DB): return np.unpackbits(qb ^ DB, axis=1).sum(axis=1)

db_bin = to_binary(full)
q = normalize(full[42] + 0.1 * rng.normal(size=1024))
cand = np.argsort(hamming(to_binary(q[None]), db_bin))[:100]  # oversample 10x
final = cand[np.argsort(-(full[cand] @ q))][:10]             # rescore with float32
print("top1 =", final[0])                                     # expect 42

# --- batching embedding calls (pattern for any API) ---
def batched(items, n):
    for i in range(0, len(items), n):
        yield items[i:i + n]

def embed_corpus(texts, embed_fn, batch_size=96):
    out = []
    for batch in batched(texts, batch_size):
        out.extend(embed_fn(batch))            # add retry with exponential backoff on 429s
    return np.array(out)
```

Production batching notes: respect per-request input limits (count of texts and tokens), retry with backoff and jitter on throttling, run batches concurrently up to the rate limit, cache by `hash(text + model_version)` so re-runs skip unchanged chunks, and for big backfills use batch APIs (OpenAI Batch, Bedrock batch inference - verify embedding support) for lower price.

### C.5 Common traps and misconceptions

- Mixing vectors from two models (or two versions) in one index - results become silently random.
- Forgetting the model's **query vs document prefixes** (E5 wants `query: ` / `passage: `; some BGE versions want an instruction on queries; Cohere uses `input_type=search_query` vs `search_document`). Missing them can noticeably hurt recall.
- Truncating Matryoshka vectors without re-normalizing.
- Using L2 in the index but feeding non-normalized vectors from a model trained for cosine.
- Silent truncation of long chunks at the embedder's token limit.
- Assuming embeddings understand numbers. "Gross margin 46.5%" vs "45.5%" are almost identical vectors. Embeddings find the **passage**; the LLM or SQL must handle the **number**.
- Choosing a model by MTEB leaderboard alone without testing on financial queries.

### C.6 Q&A

#### Basic

**Q27. What is an embedding?**
An embedding is a fixed-length vector that represents the meaning of a text, so that similar meanings are close in vector space. It is produced by a neural encoder trained so that a question and its answer passage end up near each other. Example: "margin outlook" and "gross margin guidance" have high cosine similarity even with no shared words.

**Q28. Cosine vs dot product vs L2 - which do you use?**
Use what the model was trained for; if vectors are normalized, all three give the same ranking. Cosine ignores vector length; dot product includes it; L2 measures distance. For unit vectors, L2 squared equals 2 minus 2 times cosine, so ranking is identical. I normalize at write and query time and use inner product because it is cheapest.

**Q29. Why normalize embeddings?**
So that similarity depends only on direction (meaning), not length, and so dot product equals cosine. Some models output vectors whose length correlates with text length or frequency, which can bias results. Also many indexes (and binary/int8 quantization schemes) assume normalized input.

**Q30. What is the difference between dense, sparse, and multi-vector representations?**
Dense embeddings put a chunk's meaning into one vector of a few hundred to a few thousand non-zero numbers; sparse representations use vocabulary-sized vectors with mostly zeros, one weight per term (BM25, SPLADE); multi-vector representations keep one vector per token (ColBERT) and score with late interaction. Dense is best for paraphrase, sparse for exact terms and IDs, multi-vector for fine-grained matching at higher storage cost. In finance I usually combine dense and sparse in hybrid search.

**Q31. How are retrieval embedding models trained?**
With contrastive learning on (query, relevant passage) pairs: in each batch the model is rewarded for scoring the true passage higher than all the other passages, which serve as negatives. The common loss is InfoNCE, called MultipleNegativesRankingLoss in sentence-transformers, often with mined hard negatives. That training objective is exactly why "close in vector space" ends up meaning "relevant to the query".

#### Intermediate

**Q32. How do you choose an embedding model for FactSet content?**
I build a small golden set of real analyst queries with labeled relevant chunks, then compare 3-5 candidates on Recall@K and nDCG@10, plus latency, cost, max input length, and deployment constraints. Candidates would be something like Titan V2 or Cohere on Bedrock (stays in the AWS boundary), OpenAI text-embedding-3, and an open model like BGE or Qwen3-Embedding self-hosted. I also test hard cases: same company different quarter, and tickers vs company names.

**Q33. What are Matryoshka embeddings and why do they matter?**
They are trained so that the first N dimensions are a valid smaller embedding. So you can store 256 or 512 dims instead of 3072, cutting memory and speeding search, and still optionally rescore with full vectors. With OpenAI you pass `dimensions=`; Cohere v4 and Titan V2 also offer smaller sizes. Always re-normalize after truncating.

**Q34. Explain int8 and binary quantization of embeddings.**
They compress each dimension from 32 bits to 8 bits or 1 bit. int8 gives 4x memory savings with small recall loss; binary gives 32x and uses fast Hamming distance, but loses more accuracy, so you oversample (take top 100-200 by Hamming) and rescore with float vectors kept on disk. At 100M chunks x 1024 dims, that is the difference between ~400 GB in RAM and ~13 GB.

**Q35. What are query and document prefixes / input types?**
Many retrieval models are asymmetric: they expect a marker saying whether the text is a query or a passage. E5 uses `query:` and `passage:`, Cohere uses `input_type`, some BGE models use a query instruction. Forgetting them is a common silent bug that lowers recall. I wrap the embedder in one function that applies the right prefix so callers cannot get it wrong.

#### Advanced

**Q36. When and how would you fine-tune an embedding model?**
When a general model misses domain distinctions on my eval set, for example mixing up "net interest margin" and "gross margin", or ranking the wrong quarter. I would build (query, positive, hard-negative) triples - from click logs, analyst-labeled data, or synthetic questions generated per chunk - and fine-tune with a contrastive loss like MultipleNegativesRankingLoss in sentence-transformers. Then compare on a held-out set; and remember it forces a full re-embed.

**Q37. What happens when you upgrade the embedding model?**
You must re-embed the entire corpus, because vectors from different models live in different spaces. Plan: build a new index in parallel (blue-green), backfill with batch jobs, dual-write new documents to both, run eval and shadow traffic, then flip an alias. Keep the old index until rollback is no longer needed. Store `embedding_model` and version on every vector so mixing is detectable.

**Q38. Do embeddings understand numbers and dates?**
Poorly. "Revenue grew 5%" and "revenue grew 15%" embed almost the same; "Q3 2024" and "Q3 2025" also look similar. So I never rely on vector similarity for numbers or periods: periods and tickers become metadata filters, numbers come from structured data or are checked by the LLM against the retrieved text. Embeddings find the right passage; filters and SQL get the exact fact.

#### Scenario

**Q39. Retrieval quality dropped suddenly after a deployment, with no index changes. What do you check?**
First, whether the query-side embedding changed: model version, missing query prefix, normalization flag, or a tokenizer/library upgrade. A query embedded with a different model than the documents is a classic silent failure. I would compare the embedding of a fixed canary query before and after (cosine should be ~1.0), and run the golden-set retrieval eval in CI so this gets caught before deploy.

**Q40. Analysts ask in English about Japanese and German filings. How do you handle it?**
Use a multilingual embedding model so all languages share one vector space, and evaluate cross-lingual retrieval directly. Alternatives: translate documents at ingest (costly but helps BM25 and display) or translate queries. For keyword search, multilingual BM25 needs per-language analyzers, so hybrid search across languages needs care. The answer should cite the original-language source plus a translation.

---

## D. Vector Indexes (ANN algorithms)

### D.1 Definition

> A **vector index** is a data structure that organizes vectors so that nearest-neighbor queries can be answered without comparing the query against every stored vector. An **approximate nearest neighbor (ANN)** index returns vectors that are very likely, but not guaranteed, to be the true nearest neighbors, trading a small loss of recall for orders-of-magnitude lower latency and cost.

### D.2 Drill-down

#### Overview and analogy

Finding the nearest vectors exactly means comparing the query with **every** vector. That is fine for 100k vectors, too slow for 100M. **ANN (approximate nearest neighbor)** indexes trade a little accuracy (recall) for huge speed.

The three things you always trade: **recall vs latency vs memory** (plus build time and update-friendliness).

**Pictures in words:**

- **Flat / brute force** - *Checking every house in the city.* Exact (recall = 1.0), no build time, O(N x d) per query. Great under ~1M vectors, for filtered subsets, and as the ground truth when measuring other indexes.

- **IVF (Inverted File)** - *Split the city into neighborhoods.* Run k-means to create `nlist` cluster centers. Each vector lives in its nearest neighborhood. At query time, find the `nprobe` closest neighborhood centers and only search inside those. Bigger `nprobe` = more neighborhoods visited = higher recall, slower. Rule of thumb: `nlist` ~ sqrt(N) to 4*sqrt(N); `nprobe` 1-10% of nlist. Needs training; clusters drift if data distribution changes.

- **HNSW (Hierarchical Navigable Small World)** - *Highways, main roads, and side streets.* A multi-layer graph: the top layer has few nodes with long "highway" links; lower layers are denser; layer 0 has every vector. Search starts at the top, greedily moves toward the query, drops down a layer, repeats. Parameters:
  - `M` - links per node (e.g. 16-64). Higher = better recall, more memory.
  - `efConstruction` - how many candidates are considered while building (e.g. 100-400). Higher = better graph, slower build.
  - `efSearch` (`ef`) - size of the candidate list at query time (must be >= k). Higher = better recall, slower query. **The main runtime knob.**
  HNSW gives excellent recall/latency, supports incremental inserts, but is memory-hungry (full vectors + graph in RAM) and deletes are awkward (tombstones).

- **PQ (Product Quantization)** - *Describe each house with a short code instead of a full address.* Split each vector into `m` sub-vectors; for each sub-space learn 256 centroids; store each sub-vector as a 1-byte centroid ID. A 1024-d float32 vector (4096 bytes) becomes 64 bytes with m=64: 64x smaller. Distances are approximated with lookup tables. Lossy, so usually followed by rescoring.

- **IVF-PQ** - neighborhoods + short codes. The classic billion-scale combo (FAISS, Milvus). Often with a refine step using full vectors.

- **DiskANN (Vamana)** - *A road map stored in the garage, a pocket sketch in your hand.* A single-layer graph designed to live on SSD; compressed (PQ) vectors in RAM guide the walk; full vectors on disk for final rescoring. Billion-scale on one machine with modest RAM. Used in Azure Cosmos DB/SQL, Milvus, and pgvectorscale's StreamingDiskANN (verify current product list).

- **ScaNN (Google)** - partition (like IVF) + **anisotropic quantization** (quantization that preserves the inner-product ranking that matters most) + rescoring. Very fast on CPU; available in Vertex AI Vector Search and AlloyDB.

| Index | Recall | Latency | Memory | Updates | Use when |
|---|---|---|---|---|---|
| Flat | 1.0 | O(N) | full vectors | trivial | < ~1M, filtered subsets, ground truth |
| IVF-Flat | 0.9-0.99 (nprobe) | low | full vectors + centroids | ok, retrain on drift | medium-large, cheap build |
| HNSW | 0.95-0.99+ (ef) | very low | full vectors + graph (highest) | incremental insert; deletes = tombstones | default for <~100M with RAM budget |
| IVF-PQ | 0.7-0.95 (+refine) | low | tiny | ok | very large, memory-bound |
| DiskANN | 0.95+ | low (SSD) | small RAM | supported (fresh variants) | billion-scale, cost-bound |
| ScaNN | 0.95+ | very low | medium | batch-oriented | GCP stack, high QPS |

(Recall ranges are typical and data-dependent - measure on your data.)

**Memory estimate for HNSW**: roughly `N x (d x bytes_per_dim + M x 2 x 4 bytes)` plus overhead. For 10M vectors, 1024-d float32, M=16: vectors = 40 GB, graph ~ 1.3 GB -> ~ 42 GB+. Same with int8: ~ 11-12 GB.

**How to tune (the process to describe)**:
1. Compute exact top-k with a flat index on a sample of real queries -> ground truth.
2. Sweep `efSearch` (or `nprobe`) and plot recall@10 vs p95 latency.
3. Pick the smallest value meeting the recall target (e.g. 0.95-0.98) at your latency SLO.
4. Only raise `M` / `efConstruction` if you cannot reach the target by raising ef.
5. Re-check after data grows, after quantization, and **with your real filters on**.

#### Key terms

| Term | Definition |
|---|---|
| kNN (exact) | Return the true k closest vectors by scanning all of them. |
| ANN | Return approximately the k closest, using an index to skip most vectors. |
| ANN recall@k | Fraction of the true top-k (from exact search) that the ANN index returned. Not the same as retrieval-quality recall against human labels. |
| Centroid | The center point of a cluster, learned by k-means (IVF). |
| nlist / nprobe | IVF: number of clusters built / number of clusters searched per query. |
| Proximity graph | Graph where each vector links to nearby vectors; search walks the links. |
| Greedy search | Repeatedly move to the neighbor closest to the query until no neighbor is closer. |
| Entry point | Node where a graph search starts (HNSW: a node in the top layer). |
| M | HNSW: max links per node per layer (layer 0 often allows 2M). |
| efConstruction / efSearch | HNSW: candidate-list size while building / while querying. |
| Codebook | PQ: the 256 learned centroids for one sub-space. |
| ADC | Asymmetric Distance Computation: query stays full precision, database vectors are codes; distances via lookup tables. |
| Rescoring / refine | Re-ranking ANN candidates with exact distances on full-precision vectors. |
| Tombstone | A deleted vector marked as "skip" but not yet physically removed. |

#### How the main indexes work internally

**HNSW insert (build)**
1. Draw a random top layer for the new node (exponentially fewer nodes on higher layers - like a skip list).
2. From the entry point, greedily descend through layers above the node's layer.
3. On each layer from the node's layer down to 0, run a search with `efConstruction` candidates and connect the node to the best M neighbors (with a heuristic that prefers diverse directions).
4. Prune neighbors' link lists if they exceed M.

**HNSW search**
1. Start at the entry point on the top layer.
2. Greedy hop to whichever neighbor is closer to the query; stop when none is closer.
3. Use that node as the entry for the next layer down; repeat.
4. On layer 0, run a best-first search keeping a candidate list of size `efSearch`.
5. Return the best k from that list.

**IVF build and search**
1. Build: run k-means on a training sample -> `nlist` centroids; assign each vector to its nearest centroid's list.
2. Search: compare query with all centroids; pick the `nprobe` closest; scan only those lists; return top k.

**PQ encode and search**
1. Split each d-dim vector into m sub-vectors of d/m dims.
2. For each sub-space, run k-means with 256 centroids (the codebook).
3. Replace each sub-vector with its centroid ID (1 byte): vector = m bytes.
4. At query time, precompute a table of distances from each query sub-vector to all 256 centroids (m x 256 table).
5. Distance to any database vector = sum of m table lookups. Very fast, approximate.

#### Families of ANN indexes compared

| Family | Examples | Idea | Strength | Weakness |
|---|---|---|---|---|
| Tree | KD-tree, Annoy | Recursive space partitioning | Simple, low dims | Breaks down in high dimensions |
| Hashing | LSH | Similar vectors collide in hash buckets | Theory guarantees, streaming | Needs many tables for good recall |
| Clustering | IVF | Search only nearby clusters | Cheap memory, simple | Boundary misses, needs training |
| Graph | HNSW, Vamana/DiskANN, NSG | Walk a neighbor graph | Best recall/latency | Memory, delete handling |
| Quantization | PQ, SQ (int8), BQ (binary), ScaNN AVQ | Compress vectors | Huge memory savings | Lossy - needs rescoring |
| Combined | IVF-PQ, HNSW+SQ, DiskANN (graph + PQ) | Mix the above | Scale + speed | More knobs |

#### When to use / when not

- **Flat**: < ~1M vectors, or a heavily filtered subset, or as ground truth. Not for large unfiltered corpora.
- **HNSW**: default for interactive search when vectors + graph fit in RAM. Not ideal with very heavy delete churn or tight RAM.
- **IVF / IVF-PQ**: very large, mostly batch-loaded data; memory-bound. Not ideal when data distribution shifts a lot without retraining.
- **DiskANN**: hundreds of millions to billions of vectors with limited RAM. Slightly higher latency than in-RAM.
- **Quantization**: always consider int8 at scale; binary + rescoring when memory dominates.

#### Advantages and limitations (summary)

ANN makes million-to-billion scale search interactive. Limitations: approximate (recall < 1), parameters must be tuned per dataset, filters interact badly with some indexes, memory can dominate cost, and builds can take hours at scale.

### D.3 Theoretical examples

**Example 1 - walking an HNSW search through the layers**

```
Layer 2 (highway):      E -------------------- H
                                               |
Layer 1 (main roads):   E ------ C ----------- H ------ K
                                               |
Layer 0 (all streets):  A - B - C - D - F - G - H - I - J - K - L
                                                    ^ query Q is closest to I, then J
```

1. Layer 2: start at entry E. Neighbor H is closer to Q than E -> move to H. H has no closer neighbor on this layer -> stop.
2. Layer 1: start at H. Neighbors C and K. K is not closer than H -> stay at H.
3. Layer 0: start at H with efSearch = 4. Explore H's neighbors G and I; I is closer -> expand I: neighbors H, J; J is close too -> expand J: K. Candidate list = {I, J, H, K}.
4. Return top k = 2: **I, J**. We touched ~7 nodes instead of all 11. At 100M nodes, that is a few thousand distance computations instead of 100 million.

If efSearch were 1, we might stop at a local optimum and miss J -> lower recall. That is why efSearch is the recall knob.

**Example 2 - IVF missing a neighbor at a cluster boundary**

```
Cluster 1 centroid (0, 0)      Cluster 2 centroid (10, 0)
  vectors: a(1,0) b(4.9,0)       vectors: c(5.1,0) d(9,0)
Query q = (5.0, 0.5)
```
- Distance q -> centroid1 = sqrt(25 + 0.25) = 5.02; q -> centroid2 = 5.02. Tied; say the tie-break picks cluster 1.
- With nprobe = 1 we search {a, b}: best is b (distance 0.51). Correct answer would be b or c (c is 0.51 too) - here we got lucky, but if c were at (5.05, 0.4) it would be the true nearest and we would miss it.
- With nprobe = 2 we search both clusters and find it. Lesson: nprobe trades speed for boundary recall.

**Example 3 - PQ compression**

Vector v = [0.9, 0.1, 0.4, 0.8], m = 2 sub-vectors: [0.9, 0.1] and [0.4, 0.8].
Codebook 1 (pretend 4 centroids instead of 256): {0:[0,0], 1:[1,0], 2:[0,1], 3:[1,1]} -> [0.9, 0.1] closest to centroid 1.
Codebook 2: same -> [0.4, 0.8] closest to centroid 2.
Stored code: **[1, 2]** - 2 small integers instead of 4 floats. The reconstruction [1, 0, 0, 1] is approximate, which is why PQ candidates are rescored with the original vectors.

**Example 4 - why exact search is too slow at scale**

100M vectors x 1024 dims = ~1.0 x 10^11 multiply-adds per query. At an optimistic ~10^11 per second on a CPU core with SIMD, that is on the order of a second or more per query per core (and reading ~400 GB of vectors is memory-bandwidth-bound) - versus a few milliseconds with HNSW.

**Analogy**: finding the nearest coffee shop. Flat = check every shop in the country. IVF = only check shops in the nearest few postal codes. HNSW = take the highway toward the right city, then main roads, then side streets. PQ = describe each shop by a short code ("downtown-north") instead of its exact address.

### D.4 Code: compare Flat, IVF, HNSW, IVF-PQ in FAISS with recall

```python
# pip install faiss-cpu numpy
import time, numpy as np, faiss

d, N, nq, k = 384, 200_000, 500, 10
rng = np.random.default_rng(0)
xb = rng.normal(size=(N, d)).astype("float32"); faiss.normalize_L2(xb)
xq = rng.normal(size=(nq, d)).astype("float32"); faiss.normalize_L2(xq)

flat = faiss.IndexFlatIP(d); flat.add(xb)
_, gt = flat.search(xq, k)                                   # exact ground truth

def recall(I): return np.mean([len(set(I[i]) & set(gt[i])) / k for i in range(nq)])

def bench(name, index):
    t = time.perf_counter(); _, I = index.search(xq, k)
    ms = (time.perf_counter() - t) * 1000 / nq
    print(f"{name:28s} recall@10={recall(I):.3f}  {ms:.3f} ms/query")

# IVF
nlist = int(4 * np.sqrt(N))
ivf = faiss.IndexIVFFlat(faiss.IndexFlatIP(d), d, nlist, faiss.METRIC_INNER_PRODUCT)
ivf.train(xb); ivf.add(xb)
for nprobe in (1, 8, 32):
    ivf.nprobe = nprobe; bench(f"IVF nlist={nlist} nprobe={nprobe}", ivf)

# HNSW
hnsw = faiss.IndexHNSWFlat(d, 32, faiss.METRIC_INNER_PRODUCT)   # M=32
hnsw.hnsw.efConstruction = 200; hnsw.add(xb)
for ef in (16, 64, 256):
    hnsw.hnsw.efSearch = ef; bench(f"HNSW M=32 efSearch={ef}", hnsw)

# IVF-PQ: 384 dims -> 48 sub-vectors x 8 bits = 48 bytes/vector (vs 1536)
ivfpq = faiss.IndexIVFPQ(faiss.IndexFlatIP(d), d, nlist, 48, 8, faiss.METRIC_INNER_PRODUCT)
ivfpq.train(xb); ivfpq.add(xb); ivfpq.nprobe = 32
bench("IVF-PQ m=48 nprobe=32", ivfpq)
```

Note: random Gaussian data is the hardest case for ANN (no cluster structure), so recall numbers here look worse than on real embeddings. Always benchmark on your own vectors and queries.

### D.5 Common traps and misconceptions

- Reporting latency without recall (any index is fast at recall 0.5).
- Tuning on random/synthetic queries instead of real query logs.
- Forgetting that filters change everything: HNSW tuned to 0.98 recall unfiltered can collapse under a selective filter (see E).
- Building IVF on a small early sample, then the corpus grows 10x and clusters are unbalanced.
- Not budgeting RAM for HNSW graph + vectors + OS cache; swapping kills latency.
- Expecting HNSW deletes to free memory immediately (they are tombstones until compaction/rebuild).
- Comparing efSearch values across libraries as if they mean the same thing (defaults and semantics differ slightly).

### D.6 Q&A

#### Basic

**Q41. What is approximate nearest neighbor search and why do we need it?**
ANN finds vectors that are almost certainly among the nearest without comparing against all of them. Exact search costs N x d operations per query; at 100M x 1024 that is ~100 billion multiply-adds per query, too slow for interactive use. ANN indexes like HNSW or IVF get 95-99% of the true neighbors in milliseconds. We measure the "almost" as recall against exact search.

**Q42. Explain HNSW simply.**
HNSW is a layered graph, like highways on top and side streets at the bottom. You enter at the top layer, greedily hop to the neighbor closest to the query, and when you cannot improve, drop a layer and continue with more local links, until layer 0 where you collect the best `efSearch` candidates. `M` controls how many links each node has, `efConstruction` the build quality, and `efSearch` the query-time recall/latency trade-off.

**Q43. Explain IVF simply.**
IVF clusters vectors into `nlist` groups with k-means and searches only the `nprobe` clusters whose centers are closest to the query. It is like checking only the few neighborhoods nearest to an address. More probes = higher recall, slower. It needs a training step and is cheaper on memory than HNSW, but recall drops when the true neighbor sits just across a cluster boundary.

**Q44. What is the difference between kNN and ANN, and what does "recall" mean for an ANN index?**
kNN is exact: it scans everything and returns the true k nearest vectors; ANN uses an index to examine a small fraction and returns approximately the k nearest. ANN recall@k is the fraction of the exact top-k that the ANN search returned - for example 0.97 means 97% overlap with brute force. This is different from retrieval recall in RAG evaluation, which measures whether the relevant documents, labeled by humans, were retrieved.

**Q45. What are the main families of ANN indexes?**
Trees, hashing, clustering, graphs, and quantization. Trees like KD-trees break down in high dimensions; LSH hashes similar vectors into the same buckets; IVF clusters and searches nearby clusters; graph indexes like HNSW and DiskANN walk neighbor links and give the best recall-latency trade-off; quantization methods like PQ, int8, and binary compress vectors and are usually combined with the others. Most production systems use HNSW or IVF, often with quantization.

#### Intermediate

**Q46. HNSW vs IVF - when do you pick which?**
HNSW is my default when the data fits in RAM and I need low latency with high recall and incremental inserts. IVF (especially IVF-PQ) when memory is the constraint or the dataset is huge and mostly batch-updated. HNSW builds slower and uses more memory; IVF needs training and periodic retraining as data drifts. For really large, cost-sensitive corpora I would consider DiskANN or quantized HNSW.

**Q47. What does Product Quantization do?**
PQ compresses each vector by splitting it into m sub-vectors and replacing each with the ID of its nearest centroid from a 256-entry codebook, so each sub-vector costs 1 byte. A 1024-d float32 vector goes from 4 KB to 64 bytes with m=64. Distances are computed with precomputed lookup tables, which is fast. It is lossy, so you usually retrieve more candidates and rescore with full-precision vectors.

**Q48. How do you tune HNSW?**
Measure, do not guess. I compute exact neighbors for a sample of real queries with a flat index, then sweep `efSearch` and plot recall@10 against p95 latency, and pick the smallest ef that meets the recall target. If even large ef cannot reach the target, I rebuild with higher `M` or `efConstruction`. Then I re-run the sweep with production filters on, because filtering changes the picture.

**Q49. Estimate memory for an HNSW index of 50M vectors at 768 dims.**
Vectors: 50M x 768 x 4 bytes = ~154 GB in float32. Graph: roughly M x 2 x 4 bytes per node at layer 0; with M=16 that is ~128 bytes x 50M = ~6.4 GB, plus upper layers and overhead. So ~160 GB+, which pushes me to float16 (~77 GB), int8 (~38 GB), or binary + rescoring, or a disk-based index like DiskANN.

#### Advanced

**Q50. What is DiskANN and when does it matter?**
DiskANN is a graph index (Vamana) designed to keep full vectors on SSD and only compressed PQ codes in RAM. The search walks the graph using the compressed codes, then reads a few full vectors from disk to rescore. It makes billion-scale search possible on a single machine with modest RAM, at somewhat higher latency than all-in-RAM HNSW. It matters when RAM cost dominates - which, for 100M+ chunks, it often does.

**Q51. What is ScaNN's key idea?**
ScaNN uses anisotropic vector quantization: when compressing vectors, it penalizes errors that change the inner product ranking more than errors that do not, so quantization preserves what matters for maximum inner product search. Combined with partitioning and a rescoring step, it is very fast on CPU. You would see it in Vertex AI Vector Search and AlloyDB.

**Q52. Why does recall measured offline differ from what you see in production?**
Because offline sweeps often use unfiltered search on a static snapshot. In production you have selective metadata filters, a growing corpus, deletes (tombstones), quantization, and different query distribution. So I measure ANN recall on sampled production queries with their real filters, periodically, against an exact brute-force run on the filtered subset.

#### Scenario

**Q53. p95 latency doubled after the corpus grew from 20M to 60M vectors. What do you do?**
First check if the index still fits in RAM - swapping or page-cache misses is the most common cause. Then options: quantize (int8 or binary with rescoring), shard by a natural partition key (doc type, year, or tenant), reduce dimensions via Matryoshka, lower efSearch if recall headroom allows, or move to a disk-based index. And for ticker-filtered queries, routing into a per-company partition turns a 60M search into a tiny one.

---

## E. Vector Databases

### E.1 Definition

> A **vector database** is a data management system that stores embeddings together with their metadata and source payload, maintains ANN indexes over them, and serves similarity queries with filtering, create/update/delete operations, durability, access control, and horizontal scaling.

> **Metadata filtering** is restricting a similarity search to records whose structured attributes satisfy a predicate (e.g. `ticker = 'AAPL' AND fiscal_year = 2025`). **Multi-tenancy** is serving many isolated customers (tenants) from one system while guaranteeing that each sees only its own or entitled data.

### E.2 Drill-down

#### Overview and analogy

An index (HNSW, IVF) is an **algorithm**. A vector database is the **whole warehouse around it**: storage, persistence, metadata filters, CRUD, replication, sharding, access control, backups, monitoring, and often hybrid keyword search.

**Analogy: a library.** FAISS is a brilliant shelving system you build yourself. A vector database is the whole library with a front desk (API), a catalog (metadata), membership cards (auth/tenants), a returns desk (deletes/updates), and branches (shards/replicas).

#### Comparison table (2026; verify limits and features before quoting)

| Option | Type | Strengths | Watch-outs | Pick when |
|---|---|---|---|---|
| **pgvector** (Postgres, RDS/Aurora) | Extension | SQL + joins + transactions + vectors in one place; HNSW and IVFFlat; halfvec/bit/sparsevec; iterative index scans (0.8+) for filtered queries | Single-node scale limits (tens of millions comfortable with tuning); HNSW build memory | You already run Postgres; need joins with fundamentals/entitlement tables; up to ~tens of M vectors |
| **OpenSearch k-NN** (AWS managed / Serverless) | Search engine | BM25 + vectors in one engine; hybrid search pipelines (normalization, RRF); efficient filtering; document-level security; FAISS/Lucene engines; disk-based/quantized modes | Cluster ops and tuning; Serverless cost floor (OCUs) | Need hybrid search, enterprise security, AWS-native, large scale |
| **Pinecone** | Managed SaaS | Serverless, zero ops, namespaces, metadata filters, sparse+dense, integrated rerank | Data leaves your VPC (check private options), vendor lock-in, eventual consistency | Fast start, small team, no infra |
| **Weaviate** | OSS + cloud | Built-in hybrid (alpha), native multi-tenancy, modules for embedding/rerank | Ops if self-hosted | Many tenants, hybrid out of the box |
| **Qdrant** | OSS (Rust) + cloud | Filterable HNSW with payload indexes, strong filtering, quantization (scalar/binary/PQ), hybrid via Query API + RRF | Self-host ops | Heavy metadata filtering, performance per dollar |
| **Milvus / Zilliz** | OSS distributed + cloud | Billion-scale, many index types (HNSW, IVF-PQ, DiskANN, GPU), partition keys | Operationally heavy (many components) | Very large scale, dedicated platform team |
| **Chroma** | OSS embedded + cloud | Simplest dev experience | Not my pick for large multi-tenant prod | Prototypes, notebooks, small apps |
| **FAISS** | Library | Fastest building blocks, GPU, every index type | No persistence/server/filters/CRUD by itself | Research, embedded in your own service, offline batch |
| **LanceDB** | Embedded, columnar on S3 | Serverless-ish, data on object storage, versioning, FTS + vectors | Younger ecosystem | Cheap storage-first, multimodal data lakes |
| **Amazon S3 Vectors** | Object-store-native vectors | Very low storage cost, no servers, metadata filters, integrates with Bedrock KB and OpenSearch | Higher per-query latency than in-RAM indexes (sub-second class), fewer query features (verify limits) | Large, cold or infrequently queried corpora; archive tier |
| **Bedrock Knowledge Bases** | Managed RAG pipeline | Ingestion, parsing, chunking (fixed/hierarchical/semantic/custom Lambda), embedding, vector store, Retrieve / RetrieveAndGenerate, metadata filters, rerank, citations | Less control over each step; store choices limited to supported backends | Quick, AWS-native RAG; teams without a retrieval specialist |

**How to choose (say it as a decision process):**
1. Scale (vectors now and in 2 years) and QPS.
2. Filtering needs - how selective, how many fields, need for entitlements.
3. Hybrid search need (in finance: yes - tickers, product names, exact terms).
4. Where the data must live (VPC, region, compliance).
5. Update pattern (append-only filings vs constantly changing news).
6. Team ops capacity and existing stack (FactSet-style shop on AWS: OpenSearch or Aurora pgvector are natural defaults; S3 Vectors for cold tiers).
7. Cost: RAM-resident vs disk/object-store.

#### Metadata filtering: pre vs post filter

- **Post-filter**: run ANN for top-k, then drop results that fail the filter. Problem: if `ticker = 'AAPL'` matches 0.01% of chunks, the top 40 ANN candidates probably contain zero Apple chunks -> **"filtered HNSW returns too few (or zero) results"**.
- **Pre-filter (exact)**: apply the filter first, then brute-force search the matching subset. Perfect recall; fast when the subset is small (Apple's ~10-50k chunks is trivial); slow when the filter matches most of the corpus.
- **Filter-aware ANN (in-traversal filtering)**: the graph walk skips non-matching nodes but keeps traversing until it finds k matches. Examples: Qdrant filterable HNSW (adds extra links per payload index value, falls back to exact search for low-cardinality filters), OpenSearch efficient filtering (switches to exact search when the filtered set is small), pgvector iterative index scans (`hnsw.iterative_scan`), Weaviate ACORN (verify).
- **Partitioning**: put a very common filter key into the physical layout - per-tenant namespaces, Milvus partition keys, Postgres partitions by ticker range or doc_type, separate indexes per doc type.

The good engines estimate filter cardinality and choose: **small subset -> exact; large subset -> filtered ANN**.

#### Multi-tenancy and namespaces

Options from strongest to weakest isolation: separate index/collection per tenant -> namespace/partition per tenant (Pinecone namespaces, Weaviate tenants, Qdrant `is_tenant` payload index, Milvus partition key) -> shared index with a mandatory `tenant_id` filter. For FactSet-style **entitlements** (client A licensed broker X's research, client B did not), the content is shared but access differs, so the pattern is shared index + entitlement tags on every chunk + a mandatory server-side filter built from the user's entitlements (never from the prompt).

#### Index refresh, deletes, consistency

- **Upserts with deterministic IDs**: `chunk_id = hash(doc_id, version, chunk_index)` so re-ingesting is idempotent.
- **Deletes**: HNSW deletes are usually **tombstones** (marked deleted, skipped at search, still occupying memory and sometimes hurting graph quality) until compaction / vacuum / segment merge.
- **Document revisions** (10-K/A amendment, corrected transcript): delete **all** chunks by `doc_id` then insert the new set, or keep `version` + `is_current` and filter on `is_current = true`. Never rely on upsert alone - if the new version has fewer chunks, the old tail chunks become orphans.
- **Near-real-time refresh**: e.g. OpenSearch makes writes searchable after a refresh (default ~1s, often raised to 30s+ during bulk loads). Some managed services are eventually consistent - a write can take seconds to show.
- **Full re-index** (new embedding model, new chunker): **blue-green** - build `chunks_v2` in parallel, backfill, dual-write live updates, evaluate, flip an alias, keep `v1` for rollback.
- **Consistency**: decide what you need. A vector store usually is not your system of record; keep the source of truth (S3 + a catalog table) and treat the index as a rebuildable derived view.

#### Key terms

| Term | Definition |
|---|---|
| Collection / index | A named set of vectors sharing one dimension, metric, and index config (like a table). |
| Payload / metadata | Structured fields stored with each vector (ticker, period, entitlements, text). |
| Namespace / partition | A sub-division of a collection, physically separated, usually one per tenant or key value. |
| Shard | A horizontal slice of the data on one node; queries fan out to shards and merge. |
| Replica | A copy of a shard for availability and read throughput. |
| Segment | An immutable chunk of index data (Lucene/OpenSearch, Milvus); new writes create new segments that are later merged. |
| Upsert | Insert if new, overwrite if the ID exists. |
| Tombstone | Marker meaning "deleted" - skipped at query time, removed later. |
| Compaction / merge / vacuum | Background process that physically removes tombstones and merges segments. |
| Refresh interval | Delay before newly written data becomes searchable (near-real-time engines). |
| Eventual consistency | Reads may briefly not reflect the latest writes. |
| Alias | A stable name pointing to a physical index; switching it makes blue-green swaps atomic. |
| Pre-filter / post-filter | Apply the filter before vs after the vector search. |
| Selectivity | Fraction of records matching a filter (AAPL = maybe 0.02% of the corpus = highly selective). |

#### How a vector database works internally

**Write path**: (1) API receives vectors + payload -> (2) write-ahead log for durability -> (3) buffered in memory / a growing segment -> (4) index built for the segment (HNSW graph or IVF lists) -> (5) payload indexes updated (B-tree, inverted, keyword) -> (6) background merges combine segments and drop tombstones.

**Read path**: (1) router sends the query to relevant shards/partitions -> (2) each shard estimates filter selectivity and chooses exact scan vs filtered ANN -> (3) each shard returns its local top-k -> (4) coordinator merges into a global top-k -> (5) payload/text fetched -> (6) optional rerank.

#### Types of vector stores compared

| Type | Examples | Pros | Cons |
|---|---|---|---|
| Purpose-built vector DB | Pinecone, Qdrant, Weaviate, Milvus | Best filtering + vector features, scale | Another system to run or pay for |
| Extension to an existing DB | pgvector (Postgres), Atlas Vector Search, Redis | One system, SQL joins, transactions | Scale and tuning limits |
| Search engine with vectors | OpenSearch, Elasticsearch, Vespa | Mature BM25 + vectors + security in one | Cluster tuning complexity |
| Library | FAISS, hnswlib, ScaNN, Annoy | Fastest, full control | No DB features |
| Embedded / file-based | Chroma (local), LanceDB | Zero-ops, data on disk/S3 | Limited concurrency/ops features |
| Object-store native | Amazon S3 Vectors | Cheapest storage, huge scale | Higher latency, fewer features |
| Managed RAG pipeline | Bedrock Knowledge Bases | End-to-end managed | Less control |

#### Pre-filter vs post-filter vs filtered ANN compared

| | Post-filter | Pre-filter (exact on subset) | Filtered ANN (in-traversal) | Partitioning |
|---|---|---|---|---|
| How | ANN top-N, then drop non-matching | Filter, then brute-force subset | Graph walk only counts matching nodes | Separate physical index per key |
| Recall | Bad for selective filters | Perfect | Good, degrades for very selective filters | Perfect within partition |
| Speed | Fast | Fast for small subsets, slow for large | Fast | Fastest |
| Best when | Filter matches most data | Filter matches few records | Medium selectivity | A key is in almost every query (tenant, ticker, doc type) |

#### When to choose what (decision rules)

- Already on Postgres, < ~tens of millions of vectors, need joins -> **pgvector** (Aurora/RDS).
- Need hybrid BM25 + vector + enterprise security on AWS -> **OpenSearch**.
- Heavy, complex filters -> **Qdrant** or OpenSearch with efficient filtering.
- Billion-scale with a platform team -> **Milvus** or DiskANN-based options.
- Cold archive at minimum cost -> **S3 Vectors** (tier with a hot index).
- Fast managed prototype on AWS -> **Bedrock Knowledge Bases**.
- Notebook / prototype -> Chroma or FAISS.

#### Advantages and limitations (summary)

Vector DBs add the operational features a raw index lacks (CRUD, filters, durability, scaling, security). Limitations: filtering and deletes interact with ANN in non-obvious ways, consistency is often eventual, RAM cost grows with corpus, and they should not be the system of record.

### E.3 Theoretical examples

**Example 1 - why post-filtering returns zero results**

- Corpus: 100,000,000 chunks. Apple chunks: 20,000 -> selectivity 0.02% (0.0002).
- HNSW post-filter: graph search collects efSearch = 100 candidates nearest to "gross margin guidance" across all companies.
- Expected Apple chunks among those 100, if similarity were independent of company: 100 x 0.0002 = **0.02**. Even accounting for Apple chunks being somewhat more similar, you very likely get **zero**.
- Pre-filter exact: filter to 20,000 Apple chunks, compute 20,000 x 1024 = ~20M multiply-adds -> about **a few milliseconds**. Perfect recall.
- Lesson: for very selective filters, brute force on the subset is both correct and fast. Good engines detect this automatically.

**Example 2 - filtered graph traversal getting stuck**

```
Layer 0 neighborhood:  [M]-[M]-[A]-[M]-[M]-[M]-[A]     M = Microsoft chunk, A = Apple chunk
```
If the search may only step onto A nodes, it cannot cross the M nodes between the two As - the filtered subgraph is **disconnected**. Fixes: traverse through non-matching nodes but only collect matching ones (filter-aware/iterative search), add extra links per filter value at build time (Qdrant), or partition.

**Example 3 - orphan chunks after an upsert**

- Transcript v1 (raw) -> 10 chunks: IDs `T#0 ... T#9`.
- Corrected v2 -> 8 chunks: upsert `T#0 ... T#7`.
- `T#8` and `T#9` from v1 are **still in the index** and still searchable -> users see stale text.
- Fix: delete all chunks with `doc_id = T` (or mark `is_current = false`) before inserting v2, in one job, and verify chunk counts.

**Example 4 - blue-green re-index timeline**

```
t0  alias "chunks" -> v1 (serving)
t1  create v2, start backfill from S3 source of truth; dual-write new docs to v1 and v2
t2  backfill done; compare counts; run golden-set eval on v2; shadow 5% of queries
t3  atomically swap alias "chunks" -> v2
t4  keep v1 for N days for rollback; then delete
```

**Analogy**: a warehouse. The ANN index is the shelving system. The database adds a front desk (API), labels on every box (metadata), staff badges (tenants/entitlements), a returns process (deletes and tombstones), extra warehouses (shards), and a way to open a new warehouse and switch the street address overnight (alias swap).

### E.4 Code: pgvector with filters, iterative scan, and an alias swap

```sql
-- Postgres + pgvector (0.8+ for iterative scans)
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE chunks (
  chunk_id        text PRIMARY KEY,
  doc_id          text NOT NULL,
  ticker          text NOT NULL,
  doc_type        text NOT NULL,          -- 'transcript' | '10-K' | '10-Q' | 'research'
  fiscal_year     int,
  fiscal_quarter  int,
  speaker_role    text,
  entitlements    text[] NOT NULL,        -- e.g. {'public'} or {'broker:XYZ'}
  is_current      boolean DEFAULT true,
  content         text NOT NULL,
  embedding       vector(1024) NOT NULL
);

CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 128);
CREATE INDEX ON chunks (ticker, fiscal_year, fiscal_quarter);
CREATE INDEX ON chunks USING gin (entitlements);

SET hnsw.ef_search = 100;
SET hnsw.iterative_scan = relaxed_order;   -- keep scanning until LIMIT is satisfied under filters

SELECT chunk_id, content, 1 - (embedding <=> $1) AS cosine_sim
FROM chunks
WHERE ticker = 'AAPL' AND fiscal_year = 2025 AND fiscal_quarter = 3
  AND doc_type = 'transcript' AND is_current
  AND entitlements && $2::text[]          -- user's entitlements, injected server-side
ORDER BY embedding <=> $1
LIMIT 20;
```

With a highly selective `WHERE`, the Postgres planner may skip the HNSW index and use the B-tree, then sort exactly - which is the right call for a small subset. Check with `EXPLAIN ANALYZE`.

```python
# Blue-green index swap with OpenSearch aliases (pip install opensearch-py)
from opensearchpy import OpenSearch
os_client = OpenSearch(hosts=[{"host": "localhost", "port": 9200}])

def swap_alias(alias="chunks", old="chunks_v1", new="chunks_v2"):
    os_client.indices.update_aliases(body={"actions": [
        {"remove": {"index": old, "alias": alias}},
        {"add":    {"index": new, "alias": alias}},
    ]})   # atomic: readers see either v1 or v2, never neither
```

### E.5 Common traps and misconceptions

- Post-filtering with a small candidate pool -> empty results for selective filters.
- Filtering entitlements **after** the LLM sees the chunks (data leak) instead of in the retrieval query.
- Using company **names** as filters instead of a resolved entity ID (Alphabet vs Google, ticker changes like FB -> META).
- Upserting a revised document without deleting orphaned chunks.
- Treating the vector DB as the system of record - no way to rebuild.
- Choosing a DB from a benchmark blog instead of your filters, scale, and ops constraints.
- Not load-testing with concurrent writes (bulk ingest of earnings season) and reads at the same time.

### E.6 Q&A

#### Basic

**Q54. What is the difference between FAISS and a vector database?**
FAISS is a library of indexing algorithms; a vector database is a service that adds persistence, CRUD, metadata filtering, replication, sharding, security, and APIs on top of such indexes. With FAISS alone I would have to build updates, deletes, filters, and durability myself. FAISS is great embedded inside a service or for offline work; for a multi-user product I want a database.

**Q55. What is metadata filtering and why is it critical for financial RAG?**
It restricts search to chunks matching structured fields like ticker, fiscal period, doc type, or speaker role. In finance, semantic similarity alone cannot tell Apple's Q3 2025 CFO remarks from Apple's Q3 2024 or Dell's CFO remarks - they sound alike. Filters turn "find similar text" into "find similar text from exactly this company, period, and document".

**Q56. pgvector vs OpenSearch - how do you choose?**
pgvector if I already run Postgres, scale is up to tens of millions of vectors, and I want SQL joins with relational data like fundamentals, entitlements, or company master tables in one transaction. OpenSearch if I need strong BM25 + vector hybrid search, larger scale, document-level security, and search features like highlighting and aggregations. For FactSet-style content, hybrid search matters a lot, which pushes toward OpenSearch, with pgvector a good fit for smaller structured-plus-text use cases.

**Q57. What is a tombstone in a vector index, and why does compaction matter?**
A tombstone is a marker that says a vector is deleted; the record is skipped at query time but still physically present until compaction. Graph indexes like HNSW cannot cheaply remove a node because other nodes link through it. With heavy update churn, tombstones waste memory, slow queries, and can reduce recall, so compaction, segment merging, or periodic rebuilds are needed. I monitor the deleted-to-live ratio and schedule rebuilds when it grows.

**Q58. What is the difference between using a namespace and using a metadata filter for tenant isolation?**
A namespace or partition physically separates each tenant's vectors, so a query only ever touches that tenant's data; a metadata filter keeps all tenants in one index and relies on a `tenant_id` predicate at query time. Namespaces give stronger isolation, predictable latency, and easy per-tenant deletion, but there are limits on how many you can have. Filters scale to millions of tenants and allow cross-tenant shared content, but a missing filter is a data leak. For shared licensed content with per-client entitlements, filters with server-side enforcement are the natural fit.

#### Intermediate

**Q59. Explain pre-filtering vs post-filtering.**
Post-filtering runs ANN first and removes non-matching results, which can leave you with too few results; pre-filtering restricts to matching items first, then searches. Pre-filter is exact and great for small subsets, but brute-forcing a large subset is slow. Modern engines do filter-aware traversal and pick a strategy by estimated cardinality: exact search when the filter is selective, filtered HNSW when it is broad.

**Q60. Why does filtered HNSW sometimes return fewer than k results?**
Because the graph search only explores `efSearch` candidates; if the filter removes most of them, fewer than k survive. Worse, when the filter is very selective, matching nodes are disconnected in the graph, so traversal cannot reach them. Fixes: raise ef or use iterative scanning (pgvector 0.8+), use an engine with filter-aware HNSW (Qdrant, OpenSearch efficient filtering), fall back to exact search for small subsets, or partition by the filter key.

**Q61. How do you design multi-tenancy in a vector store?**
Pick isolation by risk and tenant count: separate indexes for a few large or highly regulated tenants, namespaces/partitions for many medium tenants, and a mandatory tenant filter in a shared index for many small ones. The tenant filter is injected server-side from the authenticated identity, never from user input. For shared licensed content with per-client rights, I use entitlement tags plus a server-side filter.

**Q62. How do you handle document updates and deletes in the index?**
Deterministic chunk IDs, delete-by-doc_id before inserting a new version, and periodic compaction. HNSW deletes are tombstones, so heavy churn degrades memory and recall until a rebuild or merge. For amended filings, I keep versions and an `is_current` flag so we can still answer "what did the original 10-K say" when needed.

#### Advanced

**Q63. How do you re-index 100M chunks without downtime?**
Blue-green: build a new index from the source of truth in parallel, dual-write new documents to both, verify counts and run the golden-set eval plus shadow traffic, then atomically flip an alias, keeping the old index for rollback. Backfill with a batch pipeline (Step Functions or Spark/Glue, batch embedding) and checkpointing so it is resumable. Budget for double storage during the transition.

**Q64. When would you use Amazon S3 Vectors or Bedrock Knowledge Bases?**
S3 Vectors when the corpus is huge and queried infrequently, so cheap storage matters more than tens-of-milliseconds latency - for example 20 years of archived filings, with hot recent years in OpenSearch. Bedrock Knowledge Bases when I want a managed ingest-chunk-embed-retrieve pipeline quickly, with metadata filters, reranking, and citations, and the team does not need fine control. For a core product like FactSet's, I would likely want custom parsing and retrieval control, maybe using KB for internal tools. Verify current limits and latency.

**Q65. What consistency guarantees do vector databases give and does it matter?**
Many are eventually consistent or near-real-time: a write becomes searchable after a refresh interval or replication delay. It matters for breaking news or a just-released earnings call - users expect it within seconds or minutes. I set freshness SLOs, monitor "time from source publish to searchable", and for read-your-writes needs, query the primary or wait for the refresh.

#### Scenario

**Q66. Index refresh is causing stale results - users still see the old version of a corrected transcript. How do you debug?**
I trace the document through the pipeline: was the correction ingested, were the old chunks deleted, did the index refresh, and is a cache serving the old answer. Most common culprit: upsert by chunk ID when the new version has fewer chunks, so old tail chunks survive as orphans. Second: a semantic or response cache keyed on the query, not invalidated on document change. Fix with delete-by-doc_id, version filters, cache keys that include a corpus version, and a freshness monitor.

**Q67. A query filtered to a small company returns zero results, but the company's documents are indexed. Why?**
Classic post-filter or filtered-HNSW starvation: the ANN candidate pool contains no chunks from that company, so filtering leaves nothing. I would confirm by running exact search on the filtered subset. Fix: enable the engine's filter-aware or iterative search, force exact search when the filter cardinality is small, or partition by company. Also check entity resolution - maybe the filter used a ticker that changed.

---

## F. Search Quality: Hybrid, Rerankers, Query Transformations

### F.1 Definition

> **Lexical retrieval (BM25)** ranks documents by exact term overlap with the query, weighted by term rarity and normalized for document length. **Dense retrieval** ranks by embedding similarity. **Hybrid search** runs both and fuses their ranked lists. A **reranker** is a second-stage model that re-scores a small candidate set by reading the query and each candidate together. **Query transformation** rewrites the user's question into one or more better search queries or structured filters before retrieval.

### F.2 Drill-down

#### Overview and analogy

**Keyword search (BM25)** = *the index at the back of a book.* It finds exact words, rewards rare words (IDF), rewards repeated words but with diminishing returns (k1), and adjusts for long documents (b).

BM25 score for query terms q in document D:

```
score(D, Q) = sum over q in Q of  IDF(q) * f(q,D) * (k1 + 1) / ( f(q,D) + k1 * (1 - b + b * |D| / avgdl) )
   f(q,D) = term frequency, |D| = doc length, avgdl = average doc length
   typical k1 = 1.2-2.0, b = 0.75
```

**Dense (vector) search** = *a librarian who understands what you mean.* Finds paraphrases ("margin outlook" ~ "gross margin guidance") but is weak on exact tokens: tickers (AAPL), CUSIPs, product names (Vision Pro), rare acronyms (CoWoS, NIM), and numbers.

**Hybrid search** = ask both and merge. In finance, hybrid is almost always better than either alone because questions mix concepts ("guidance", "outlook") with exact identifiers ("AAPL", "Q3 FY2025", "iPhone 16").

**Fusion** - how to merge two ranked lists whose scores are not comparable (BM25 is unbounded, cosine is -1..1):
- **Score normalization** (min-max or z-score) then weighted sum: `alpha * dense + (1 - alpha) * bm25`. Needs tuning; sensitive to score distributions.
- **RRF (Reciprocal Rank Fusion)**: uses only ranks, no tuning of score scales.

```
RRF(d) = sum over each ranked list i of  1 / (k + rank_i(d))       k = 60 by convention
```

(A worked RRF example is in F.3 below.)

**Sparse embeddings (SPLADE, BGE-M3 sparse)** = a neural model outputs a weighted bag of words, **including expansion terms** not in the text (a chunk about "gross margin" also gets weight on "profitability"). Stored in an inverted index like BM25, but learned. Good middle ground: keyword-precise plus some semantics.

**Rerankers** = *a second, careful reader.*
- **Bi-encoder** (embedding model): encodes query and document separately -> fast, pre-computable, less accurate.
- **Cross-encoder** (reranker): reads query and document **together** in one forward pass -> sees word-level interactions, much more accurate, but must run per (query, doc) pair at query time, so only on the top 20-100.
- Options: Cohere Rerank (3.5 on Bedrock), Amazon Rerank (Bedrock), bge-reranker-v2-m3 / bge-reranker-large (self-host), Jina, Voyage rerank, or an LLM as a listwise reranker (slow/expensive). Verify current versions.
- **ColBERT (late interaction)**: keeps one vector per token and scores with MaxSim - between bi- and cross-encoder in cost and quality.

**Query transformations**:
- **Query rewriting** - turn a chatty follow-up ("what about last year?") into a standalone query using chat history ("Apple gross margin guidance Q3 FY2024").
- **Multi-query** - generate 3-5 paraphrases, retrieve for each, fuse with RRF. Improves recall for vague questions.
- **HyDE (Hypothetical Document Embeddings)** - LLM writes a fake answer passage; embed **that** instead of the question, because a fake answer looks more like real answers than a question does. Risk: hallucinated specifics bias retrieval; never show the fake passage.
- **Query decomposition** - split "Compare Apple's and Microsoft's capex guidance for FY2026" into per-company sub-questions; retrieve separately; combine.
- **Step-back prompting** - ask a more general question first ("What drives Apple's gross margin?") to fetch background.
- **Self-query / filter extraction** - an LLM (or rules + entity resolver) extracts structured filters from the question: `{ticker: AAPL, fiscal_year: 2025, fiscal_quarter: 3, doc_type: transcript, speaker_role: CFO, topic: "gross margin guidance"}`. **The single biggest win for financial RAG.**

**MMR (Maximal Marginal Relevance)** - pick results that are relevant **and** different from ones already picked:

```
MMR = argmax over d not in S of [ lambda * sim(d, q) - (1 - lambda) * max over s in S of sim(d, s) ]
```

lambda = 1 -> pure relevance; lambda ~ 0.5-0.7 is typical. Fixes "top 5 are the same paragraph from 5 overlapping chunks or 5 syndicated copies of one news story".

**Lost in the middle** (Liu et al., 2023): LLMs use information at the beginning and end of a long context better than the middle. Mitigation: fewer, better chunks (rerank), put the strongest chunks first (and/or last), and keep context tight. Newer long-context models are better at this but still benefit - verify per model with a needle test.

**Context compression** - shrink retrieved text before generation: extractive (keep only sentences relevant to the query, e.g. with the reranker or an LLM), abstractive (summarize - risky for numbers), or token-pruning methods like LLMLingua. In finance, prefer extractive so numbers are never paraphrased.

#### Key terms

| Term | Definition |
|---|---|
| Term frequency (TF) | How many times a query term appears in a document. |
| Inverse document frequency (IDF) | How rare a term is across the corpus; rare terms carry more weight. |
| Inverted index | Map from each term to the list of documents containing it (posting list). |
| k1 / b | BM25 knobs: TF saturation / document-length normalization. |
| Fusion | Combining several ranked lists into one. |
| RRF | Reciprocal Rank Fusion: sum of 1/(k + rank) across lists. |
| Convex combination | Weighted sum of normalized scores: alpha x dense + (1 - alpha) x sparse. |
| Learned sparse | A neural model produces term weights (with expansion), e.g. SPLADE. |
| Cross-encoder | Transformer that takes "[query] [SEP] [document]" as one input and outputs a relevance score. |
| Late interaction | Per-token vectors for query and document; score = sum over query tokens of max similarity (ColBERT). |
| Query rewriting | Turning a conversational or vague question into a standalone search query. |
| Multi-query | Several paraphrases of the query, retrieved separately and fused. |
| HyDE | Embed an LLM-written hypothetical answer instead of the question. |
| Decomposition | Splitting a complex question into sub-questions. |
| Self-query | LLM extracts structured filters (ticker, year, doc type) from the question. |
| MMR | Maximal Marginal Relevance: re-selection balancing relevance and novelty. |
| Lost in the middle | LLMs under-use information placed in the middle of long contexts. |
| Context compression | Reducing retrieved text to the parts relevant to the query before generation. |

#### How the retrieval funnel works internally

```
1M-100M chunks
   |  metadata pre-filter (ticker, period, doc type, entitlements)
   v
~20k-2M eligible
   |  BM25 top-50  ||  dense top-50      (parallel, cheap, recall-oriented)
   v
~80 unique candidates after RRF
   |  cross-encoder rerank (expensive, precision-oriented)
   v
top 5-10  -> MMR / dedupe -> order best-first -> LLM
```

Each stage is cheaper per item than the next and narrows the set - like a hiring funnel: CV keyword screen, phone screen, on-site interview.

#### Retrieval types compared

| | BM25 (lexical) | Dense (bi-encoder) | Learned sparse (SPLADE) | Late interaction (ColBERT) | Cross-encoder (rerank) |
|---|---|---|---|---|---|
| Matches | Exact terms | Meaning | Terms + expansions | Token-level meaning | Full joint reading |
| Strong at | Tickers, IDs, rare jargon | Paraphrase | Both, moderately | Precise matching | Precision |
| Weak at | Synonyms | IDs, numbers, negation | Needs model | Storage | Speed (cannot index) |
| Cost per query | Very low | Low | Low-medium | Medium | High (per pair) |
| Role | First stage | First stage | First stage | First stage or rerank | Second stage only |

#### Fusion methods compared

| | RRF | Normalized weighted sum |
|---|---|---|
| Uses | Ranks only | Scores (after min-max or z-score) |
| Tuning | Almost none (k = 60) | Alpha must be tuned |
| Robust to score scale differences | Yes | Only after normalization |
| Can exploit score confidence | No | Yes |

#### Query transformations compared

| Technique | Fixes | Extra cost | Risk |
|---|---|---|---|
| Rewriting (with chat history) | Follow-ups like "what about last year?" | 1 small LLM call | Drops user intent if done badly |
| Multi-query | Vague questions, vocabulary mismatch | 1 LLM call + N retrievals | Latency, noise |
| HyDE | Question looks unlike documents | 1 LLM call | Hallucinated specifics bias retrieval |
| Decomposition | Multi-part / comparison questions | 1 LLM call + N retrievals | Over-splitting simple questions |
| Step-back | Needs background concepts | 1 LLM call + 1 retrieval | Off-topic context |
| Self-query (filters) | Wrong company / period | 1 structured-output call | Wrong filter = zero or wrong results (validate) |

#### When to use / when not

- Hybrid: almost always for financial text. Skip only if the corpus has no identifiers and evaluation shows no gain.
- Reranker: almost always when precision matters; skip only for ultra-low-latency autocomplete.
- Query transformations: route - apply self-query to every question, multi-query/HyDE/decomposition only when a classifier says the question is vague or complex.
- MMR: when duplicates or overlapping chunks crowd results.

#### Advantages and limitations (summary)

Hybrid + rerank is the most reliable quality upgrade over naive dense RAG. Limitations: every stage adds latency and cost, rerankers have input-length limits, LLM-based query transformations can introduce errors, and all of it must be measured on a golden set to prove it helps.

### F.3 Theoretical examples

**Example 1 - BM25 by hand (why rare words matter)**

Corpus N = 4 chunks. Using IDF = ln( (N - n + 0.5) / (n + 0.5) + 1 ), where n = chunks containing the term:
- "CoWoS" appears in 1 chunk: IDF = ln( 3.5 / 1.5 + 1 ) = ln(3.33) = **1.20**
- "margin" appears in 3 chunks: IDF = ln( 1.5 / 3.5 + 1 ) = ln(1.43) = **0.36**
A match on the rare word is worth more than 3x a match on the common one.

TF saturation with k1 = 1.2 (ignore length, b = 0): TF part = f x 2.2 / (f + 1.2)
- f = 1 -> 1.00; f = 5 -> 1.77; f = 10 -> 1.96. Ten mentions are not ten times better than one - repetition saturates.

**Example 2 - RRF on two ranked lists (k = 60)**

| Doc | BM25 rank | Dense rank | RRF score |
|---|---|---|---|
| A | 1 | 3 | 1/61 + 1/63 = 0.01639 + 0.01587 = **0.03226** |
| B | 2 | 1 | 1/62 + 1/61 = 0.01613 + 0.01639 = **0.03252** |
| C | - | 2 | 1/62 = **0.01613** |
| D | 3 | - | 1/63 = **0.01587** |

Final order: **B, A, C, D**. B wins because it is near the top of both lists. Note how small k would amplify rank-1 positions; k = 60 smooths so that agreement between lists matters more than a single first place.

**Example 3 - MMR selection (lambda = 0.7)**

Candidates with relevance to the query: A = 0.90, B = 0.88, C = 0.75. Similarities: sim(A, B) = 0.95 (near-duplicate), sim(A, C) = 0.30.
- Pick 1: A (highest relevance).
- Pick 2: score(B) = 0.7 x 0.88 - 0.3 x 0.95 = 0.616 - 0.285 = **0.331**; score(C) = 0.7 x 0.75 - 0.3 x 0.30 = 0.525 - 0.090 = **0.435** -> **C** is picked over the duplicate B.

**Example 4 - cross-encoder vs bi-encoder on negation**

Query: "Did Apple raise gross margin guidance?" Chunk X: "We are not raising our gross margin guidance." Chunk Y: "We are raising our outlook for gross margin."
A bi-encoder may score X and Y nearly the same (same words, similar meaning space). A cross-encoder reads query and chunk together and can learn that "not raising" answers the question negatively while Y is the affirmative evidence; both are relevant, but it ranks the one that actually addresses the question precisely - and the LLM then reads the negation. This is why rerankers improve precision on subtle phrasing.

**Example 5 - self-query extraction**

"What did Apple's CFO say about gross margin guidance in Q3 2025?" ->
```
{ "company_id": "<Apple entity id>", "ticker": "AAPL", "doc_type": "earnings_call",
  "fiscal_year": 2025, "fiscal_quarter": 3, "speaker_role": "CFO",
  "semantic_query": "gross margin guidance" }
```
Then validate: ticker exists in the security master; fiscal Q3 2025 is a valid Apple fiscal period; if the user meant calendar Q3, ask or state the assumption.

**Analogy**: a hiring funnel. BM25 is the keyword CV screen (finds "Python", misses "Py developer"); dense is a recruiter who understands synonyms; fusion merges both shortlists; the reranker is the on-site interview - expensive, so only for the shortlist; MMR makes sure you do not hire five clones.

### F.4 Code: BM25 + dense hybrid with RRF, cross-encoder rerank, MMR, self-query

```python
# pip install rank_bm25 sentence-transformers numpy pydantic
import re, numpy as np
from rank_bm25 import BM25Okapi
from sentence_transformers import SentenceTransformer, CrossEncoder
from pydantic import BaseModel

chunks = [
    "AAPL Q3 FY2025 call. CFO: We expect gross margin between 45.5% and 46.5%.",
    "AAPL Q3 FY2025 call. CEO: iPhone revenue grew year over year.",
    "AAPL Q3 FY2024 call. CFO: We expect gross margin between 45.5% and 46.5%.",
    "DELL Q3 FY2025 call. CFO: We expect gross margin to be roughly flat.",
]  # illustrative
tok = lambda s: re.findall(r"[a-z0-9.%]+", s.lower())
bm25 = BM25Okapi([tok(c) for c in chunks])
emb = SentenceTransformer("BAAI/bge-small-en-v1.5")
C = emb.encode(chunks, normalize_embeddings=True)
reranker = CrossEncoder("BAAI/bge-reranker-base")          # cross-encoder

def rrf(rank_lists, k=60):
    scores = {}
    for ranks in rank_lists:
        for r, doc in enumerate(ranks, start=1):
            scores[doc] = scores.get(doc, 0.0) + 1.0 / (k + r)
    return sorted(scores, key=scores.get, reverse=True)

def mmr(qv, cand, lam=0.7, top=3):
    selected = []
    while cand and len(selected) < top:
        best = max(cand, key=lambda i: lam * C[i] @ qv
                   - (1 - lam) * max((C[i] @ C[s] for s in selected), default=0))
        selected.append(best); cand = [c for c in cand if c != best]
    return selected

class QueryFilters(BaseModel):           # self-query output schema (LLM fills this via structured output)
    ticker: str | None = None
    fiscal_year: int | None = None
    fiscal_quarter: int | None = None
    speaker_role: str | None = None
    topic: str

def extract_filters(q: str) -> QueryFilters:   # stand-in for an LLM call + entity resolver
    return QueryFilters(ticker="AAPL", fiscal_year=2025, fiscal_quarter=3,
                        speaker_role="CFO", topic="gross margin guidance")

def search(q, k=3):
    f = extract_filters(q)
    allowed = [i for i, c in enumerate(chunks)                    # pre-filter (metadata stand-in)
               if c.startswith(f.ticker) and f"Q{f.fiscal_quarter} FY{f.fiscal_year}" in c]
    bm = sorted(allowed, key=lambda i: -bm25.get_scores(tok(f.topic))[i])
    qv = emb.encode([f.topic], normalize_embeddings=True)[0]
    dn = sorted(allowed, key=lambda i: -(C[i] @ qv))
    fused = rrf([bm, dn])[:50]                                    # hybrid candidates
    ce = reranker.predict([(q, chunks[i]) for i in fused])        # rerank
    reranked = [fused[i] for i in np.argsort(-ce)]
    return [chunks[i] for i in mmr(qv, reranked, top=k)]          # diversify

print(search("What did Apple's CFO say about gross margin guidance in Q3 2025?"))
```

Note how the FY2024 chunk has **identical text** to the FY2025 one - only the metadata filter separates them. That is the financial-RAG lesson in one example.

### F.5 Common traps and misconceptions

- Weighted-sum fusion with raw, un-normalized BM25 and cosine scores.
- Reranking only the top 5 (the reranker can only reorder what you give it; give it 30-100).
- Using a reranker with a short max length and silently truncating long chunks.
- HyDE inventing a specific number and then retrieving passages that match the invented number.
- Multi-query/decomposition on every query - 3-5x retrieval cost and latency for simple lookups. Route.
- Letting the LLM produce a free-text ticker filter without validating against a security master ("Apple" -> AAPL, but "Meta" -> META, not MSFT; ADRs, share classes GOOG/GOOGL, delisted tickers).
- BM25 tokenizer that splits "10-K" or "45.5%" badly or lowercases tickers that collide with words (e.g. "NOW", "ALL", "IT").

### F.6 Q&A

#### Basic

**Q68. What is BM25?**
BM25 is a keyword ranking function: it scores a document by how often query terms appear, weighted by how rare they are across the corpus, with saturation so repeating a word has diminishing returns and normalization so long documents are not favored. Parameters k1 (~1.2-2.0) controls saturation and b (~0.75) length normalization. It is fast, explainable, and excellent for exact identifiers like tickers and product names.

**Q69. Why use hybrid search instead of only vector search?**
Because dense and keyword search fail differently, and finance queries need both. Dense handles paraphrase ("outlook" vs "guidance"); BM25 handles exact tokens like "AAPL", "CoWoS", "Vision Pro", or a CUSIP, which embeddings often blur. Fusing them almost always beats either alone on our kind of data - I would show that on the golden set rather than assume it.

**Q70. What is a reranker and why does it help?**
A reranker is a cross-encoder that reads the query and a candidate passage together and outputs a relevance score. Because it sees word-level interactions, it is much more accurate than comparing two independently computed embeddings, but too slow to run on the whole corpus. So: retrieve 50-100 cheaply, rerank, keep the top 5-10. It is usually the single biggest precision boost for the cost.

**Q71. What is the difference between lexical, dense, and learned sparse retrieval?**
Lexical retrieval like BM25 matches exact terms through an inverted index; dense retrieval matches meaning by comparing embeddings; learned sparse retrieval like SPLADE uses a neural model to produce term weights, including expansion terms, but still stores them in an inverted index. Lexical wins on tickers and rare jargon, dense on paraphrase, learned sparse sits in between. In practice I fuse lexical or learned sparse with dense in a hybrid.

**Q72. What is the difference between query rewriting, multi-query, HyDE, and query decomposition?**
All four change the query before retrieval, but for different problems. Rewriting makes a conversational follow-up standalone. Multi-query generates several paraphrases and fuses the results to fight vocabulary mismatch. HyDE embeds a hypothetical answer because answers look more like documents than questions do. Decomposition splits a multi-part question into sub-questions, each retrieved separately. I route between them, because each one adds an LLM call and latency.

#### Intermediate

**Q73. Explain Reciprocal Rank Fusion with the formula.**
RRF scores each document as the sum over result lists of 1 / (k + rank), with k = 60 by convention. It uses only ranks, so you do not need to normalize incompatible scores like BM25 and cosine. Example: a doc ranked 1st in BM25 and 3rd in dense gets 1/61 + 1/63 = 0.0323; a doc only in one list at rank 2 gets 0.0161. Items that appear high in both lists win.

**Q74. Cross-encoder vs bi-encoder?**
A bi-encoder embeds query and document separately, so document vectors are precomputed and search is fast; a cross-encoder processes them jointly, so it is more accurate but must run at query time per pair. Bi-encoders are for recall over millions; cross-encoders for precision over the top tens. ColBERT-style late interaction is in between: per-token vectors precomputed, MaxSim scoring at query time.

**Q75. What is self-query retrieval and why is it so important here?**
Self-query means extracting structured filters from the natural-language question and applying them as metadata filters, leaving only the topic for semantic search. For "What did Apple's CFO say about gross margin guidance in Q3 2025?", I extract ticker AAPL, fiscal Q3 2025, doc type transcript, speaker role CFO, topic "gross margin guidance". Without it, Apple's 2024 call or Dell's call can outrank the right chunk because the wording is nearly identical. I validate extracted fields against a security master and fiscal calendar.

**Q76. What is HyDE and when would you use it?**
HyDE has the LLM write a hypothetical answer passage and embeds that instead of the raw question, because an answer-shaped text is closer in embedding space to real answer passages. It helps when queries are short or phrased very differently from documents. Downsides: an extra LLM call, and the fake passage may contain wrong specifics that bias retrieval - so I would combine it with the original query via RRF and never show the hypothetical text.

**Q77. What is MMR and when do you need it?**
MMR picks results that are relevant to the query but not redundant with results already chosen, controlled by lambda. I need it when overlapping chunks or syndicated news copies fill the top-k with the same content. In financial news, the same press release appears in many feeds - MMR or upstream dedupe makes room for different evidence.

#### Advanced

**Q78. What are sparse embeddings like SPLADE?**
SPLADE is a learned sparse model: it maps text to weights over the vocabulary, including expansion terms not literally present, and the result goes into an inverted index like BM25. You get keyword precision plus some learned semantics and term expansion. It is a strong replacement for or complement to BM25 in hybrid search; BGE-M3 produces dense and sparse outputs from one model. Trade-off: more index size and a model to run at ingest and query time.

**Q79. Explain "lost in the middle" and how you design around it.**
LLMs tend to use information at the start and end of a long prompt better than in the middle, shown by Liu et al. in 2023. So stuffing 30 chunks hides the key one. I rerank and send only the top 5-10, order the most relevant first, keep each chunk tight, and test with needle-style evaluations on the specific model, since newer models vary.

**Q80. How would you do query decomposition for a comparison question?**
I have an LLM (or rules) split the question into independent sub-queries with their own filters, run them in parallel, then synthesize. "Compare Apple's and Microsoft's gross margin commentary over the last two quarters" becomes four filtered retrievals (2 companies x 2 quarters). Each sub-answer is grounded separately, then a final step compares. If the question is really numeric, I route the numbers part to SQL instead.

**Q81. How do you choose between context compression approaches for financial text?**
Prefer extractive compression - selecting relevant sentences verbatim - because abstractive summaries can alter numbers, units, or periods. I use the reranker or a sentence-level scorer to keep only sentences relevant to the query, while preserving the table header or speaker label that gives them meaning. Compression is mostly a cost and latency tool; I verify it does not lower faithfulness on the eval set.

#### Scenario

**Q82. Searches for "NOW" (ServiceNow's ticker) return generic text about "now". Fix?**
Tickers that collide with common words break both BM25 and embeddings. Fix at query understanding: entity-resolve "NOW" to ServiceNow's company ID using a security master and context, then apply it as a filter instead of a search term. In BM25, index tickers in a dedicated keyword field (case-sensitive, not analyzed) separate from the text field. Add these collisions ("ALL", "IT", "ON", "KEY") to the regression set.

**Q83. Recall@10 is good but answers are still bad. Where do you look?**
If the right chunk is in the top 10 but answers are wrong, the problem is after retrieval: ranking within the 10, context assembly, or generation. I check: is the gold chunk at position 8 (lost in the middle, or cut by a final top-5), are near-duplicates or wrong-period chunks also present and confusing the model, is the chunk missing its table header or speaker label, and is the prompt forcing citations and allowing "I don't know". Then measure faithfulness and answer correctness separately from retrieval, add a reranker, tighten filters, and use parent-child for context.

---

## G. Advanced RAG

### G.1 Definition

> **Advanced RAG** refers to architectures that go beyond a single retrieve-then-generate pass - adding planning and tool use (agentic RAG), self-checks on retrieval and output (corrective RAG, Self-RAG), structured knowledge (GraphRAG, text-to-SQL), non-text modalities (multimodal RAG), and caching - to handle multi-hop, numeric, corpus-wide, and visual questions reliably.

Sub-definitions to say word for word:
- **Agentic RAG**: an LLM agent that decides when, where, and how often to retrieve, using retrieval and other tools in a reasoning loop.
- **Corrective RAG (CRAG)**: RAG with a retrieval evaluator that grades retrieved documents and triggers corrective actions (re-query, other sources) when they are weak.
- **Self-RAG**: a model trained to decide on-demand retrieval and to critique its own generations for relevance and support using reflection tokens.
- **GraphRAG**: retrieval over a knowledge graph of entities and relationships (and, in Microsoft's version, hierarchical community summaries) instead of, or in addition to, text chunks.
- **Text-to-SQL**: an LLM translates a natural-language question into a SQL query over structured data; the database computes the exact answer.
- **Multimodal RAG**: retrieval and generation over non-text content such as charts, tables-as-images, and scanned pages.

### G.2 Drill-down

#### Overview and analogy

- **Agentic RAG** - *a research analyst instead of a search box.* The LLM gets tools (vector search, SQL over fundamentals, a filings API, a calculator) and decides which to call, how many times, and when it has enough. Good for multi-step questions; costs more latency and needs guardrails (max steps, tool allowlists, budgets).
- **Corrective RAG (CRAG)** - *check your sources before you write.* A lightweight evaluator grades retrieved chunks as correct / ambiguous / incorrect. If they are weak, the system rewrites the query, widens filters, or uses another source (for public data, maybe web/news search) before generating.
- **Self-RAG** - *a writer who asks "do I need to look this up?" and "is this sentence supported?".* The model (trained with reflection tokens, Asai et al. 2023) decides when to retrieve and critiques its own output for relevance and support. In practice, teams approximate it with prompts: "decide if retrieval is needed", then a separate groundedness check.
- **GraphRAG / knowledge graphs** - *a map of who is connected to whom.* Extract entities (companies, executives, products, suppliers) and relations (supplies, competes with, acquired) into a graph. Microsoft's GraphRAG also clusters the graph into communities (Leiden) and pre-summarizes them, so it can answer "global" questions ("What are the main themes across semiconductor earnings calls this quarter?") that plain top-k chunk retrieval cannot. Costs a lot of LLM calls at ingest. For finance, a curated graph (FactSet-style supply chain, ownership, people data) often beats an LLM-extracted one.
- **RAG over tables and numbers** - **the critical one for financial data.** Embeddings do not do arithmetic or exact lookup. If the answer is a number that lives in a structured table (revenue, EPS, gross margin by quarter), the right path is **structured query**: text-to-SQL or a metrics/fundamentals API, with the LLM only planning the query and explaining the result. RAG is for **narrative**: "what did the CFO say about the drivers", "what risks were added to the 10-K". Most real questions need both: "Gross margin was X% (from the fundamentals database) and the CFO attributed it to Y (from the transcript)."
- **Multimodal RAG** - charts and scanned tables in broker research PDFs. Options: (1) at ingest, run a vision model to convert charts to text descriptions + extracted data series and index those; (2) embed page images directly with a multimodal embedder (Cohere Embed v4, Titan/Nova multimodal, ColPali-style multi-vector page retrieval) and send the retrieved page image to a vision LLM at answer time. Option 1 is cheaper at query time and searchable by BM25; option 2 keeps visual detail.
- **Long context vs RAG** - long-context models (hundreds of thousands to ~1M tokens) can read a whole 10-K. But for a corpus of millions of documents you still need retrieval; long context is slower and more expensive per query, cannot enforce entitlements by itself, and still degrades on details buried in huge contexts. Best combination: RAG to select the right **documents**, then long context to read them fully (fewer chunking artifacts).
- **Caching** - layers: embedding cache (hash of text + model), retrieval-result cache, **prompt caching** of large static prefixes (system prompt, a document being asked many questions), and response/semantic cache. Semantic caching ("similar question -> reuse answer") is **dangerous in finance**: "Q3 2025" vs "Q3 2024" are semantically near-identical. Key caches on extracted filters + corpus version, and invalidate on document updates.

#### Key terms

| Term | Definition |
|---|---|
| Tool | A function the LLM can call (search, SQL, calculator, filings API) with typed arguments. |
| ReAct loop | Reason -> Act (call a tool) -> Observe (read result) -> repeat until done. |
| Router | A classifier (rules or LLM) that sends each question to the right pipeline. |
| Multi-hop question | Needs facts from several sources chained together. |
| Retrieval evaluator | Model that scores whether retrieved documents can answer the question. |
| Reflection tokens | Special tokens in Self-RAG: Retrieve, IsRel, IsSup, IsUse. |
| Knowledge graph | Nodes (entities) + typed edges (relations), e.g. (TSMC)-[SUPPLIES]->(Apple). |
| Community detection | Grouping densely connected nodes (Leiden algorithm in GraphRAG). |
| Local vs global search | GraphRAG: entity-centric neighborhood retrieval vs map-reduce over community summaries. |
| Semantic layer | Curated views + metric definitions that text-to-SQL queries against. |
| Execution accuracy | Text-to-SQL metric: does the generated SQL return the same result as the gold SQL. |
| Prompt caching | Provider-side reuse of a repeated prompt prefix to cut cost and latency. |
| Semantic cache | Reusing an answer for a new question whose embedding is close to a cached question. |

#### How each works internally

**Agentic RAG (ReAct)**: (1) LLM reads the question and tool descriptions; (2) emits a tool call, e.g. `search_transcripts(ticker="AAPL", period="Q3 FY2025", query="gross margin")`; (3) system runs it, returns results; (4) LLM decides: answer, or call another tool (SQL for the number, search for a peer); (5) stop at an answer or the step/budget limit.

**Corrective RAG**: (1) retrieve; (2) evaluator grades each document correct / ambiguous / incorrect; (3) correct -> refine (keep relevant strips) and generate; incorrect -> rewrite query and search another source; ambiguous -> combine both; (4) generate.

**Self-RAG**: (1) model emits [Retrieve] or not; (2) if yes, retrieves several passages; (3) for each, generates a candidate segment and critiques it with [IsRel], [IsSup], [IsUse]; (4) picks the best-supported segment; (5) continues.

**GraphRAG (Microsoft-style) indexing**: (1) chunk documents; (2) LLM extracts entities and relationships per chunk; (3) merge into a graph; (4) run community detection (Leiden) at several levels; (5) LLM writes a summary per community. **Query**: local search = find relevant entities, pull their neighbors, relationships, and source chunks; global search = map the question over community summaries, then reduce into one answer.

**Text-to-SQL**: (1) retrieve relevant schema/metric definitions and example queries; (2) LLM writes SQL; (3) parse and validate (read-only, allowed tables, limits); (4) execute under the user's permissions; (5) LLM explains the result, showing the SQL.

**Multimodal**: ingest-time captioning (vision model converts chart -> text + data points) or query-time visual retrieval (page-image embeddings, then a vision LLM reads the retrieved page).

#### Variants compared

| | Classic RAG | Agentic | Corrective | Self-RAG | GraphRAG | Text-to-SQL |
|---|---|---|---|---|---|---|
| Retrieval calls | 1 | Many, LLM-chosen | 1-2 | Adaptive | Graph + chunks | 1 SQL query |
| Strength | Simple, fast | Multi-hop, tool mixing | Robust to bad retrieval | Adaptive, self-checking | Relationships, global themes | Exact numbers, aggregations |
| Weakness | Single shot | Latency, cost, loops | Extra evaluator call | Needs trained model | Expensive ingest, noisy extraction | Schema complexity, SQL errors |
| Use for | Lookups | "Compare / research" | High-stakes lookups | Mixed chat | Supply chain, themes | Fundamentals |

#### RAG vs text-to-SQL for financial data

| Question | Right path | Why |
|---|---|---|
| "What was Apple's revenue in Q3 FY2025?" | SQL / fundamentals API | Exact typed value, period-aligned |
| "Average gross margin of S&P 500 tech companies last year" | SQL | Aggregation across many rows - RAG cannot aggregate |
| "What did the CFO say drove gross margin?" | RAG | Narrative in a transcript |
| "Which risk factors were added to the latest 10-K?" | RAG (+ diff between versions) | Text comparison |
| "Gross margin was X; why did it fall?" | **Both** | Number from SQL, explanation from RAG |

#### Long context vs RAG

| | Long context | RAG |
|---|---|---|
| Corpus size | Up to the window (hundreds of thousands to ~1M tokens) | Unbounded |
| Cost per query | High (pay for all tokens; prompt caching helps) | Low (only top chunks) |
| Latency | Higher | Lower |
| Entitlements | Only if you choose docs per user | Enforced in retrieval filters |
| Precision on buried details | Degrades on very long inputs (verify per model) | Depends on retrieval |
| Best combo | RAG picks documents -> long context reads them fully | |

#### When to use / when not (summary)

Use agentic RAG for complex, multi-step questions - not for simple lookups. Use CRAG-style checks when wrong answers are costly. Use GraphRAG for relationship or corpus-wide questions - not for single-document facts. Use text-to-SQL for numbers that exist in structured form - not for narrative. Use multimodal when charts carry information that text does not.

#### Advantages and limitations (summary)

Advanced patterns unlock question types naive RAG cannot answer. Limitations: more latency, cost, and components; harder evaluation (multi-step traces); new failure modes (wrong tool, wrong SQL, extraction noise, agent loops).

### G.3 Theoretical examples

**Example 1 - routing a mixed question**

"What was Apple's gross margin in Q3 FY2025, and what did the CFO say drove it?"

```
Router -> intent = numeric + narrative -> route = BOTH
 |
 |-- SQL path:  SELECT value FROM fundamentals
 |              WHERE ticker='AAPL' AND fiscal_year=2025 AND fiscal_quarter=3
 |              AND metric='gross_margin_pct'                       -> 46.x%  (row id F-123)
 |
 |-- RAG path:  filters {AAPL, Q3 FY2025, transcript, CFO}, query "gross margin drivers"
 |              -> chunk c1 "...driven by mix toward Services, partly offset by ..."   (chunk c1)
 v
Generator: "Gross margin was 46.x% [F-123]. The CFO attributed it to ... [c1]."
Validator: number 46.x appears in F-123; claim text supported by c1 -> pass.
```
(Values are placeholders.)

**Example 2 - multi-hop question that needs a graph or an agent**

"Did any of Apple's major chip suppliers mention weaker smartphone demand on their latest call?"
1. Hop 1 (graph or supply-chain dataset): Apple -> suppliers = {S1, S2, S3}.
2. Hop 2 (RAG per supplier): latest call, query "smartphone demand weakness", filtered by each supplier's ticker.
3. Synthesize with citations per supplier. A single vector search for the whole question would return generic smartphone articles; the graph supplies the entity list, RAG supplies the evidence.

**Example 3 - corrective RAG decision**

Query "Apple CFO gross margin Q3 2025". Retrieved: 3 chunks, reranker scores 0.21, 0.18, 0.15 (all below the 0.5 threshold) -> evaluator says "incorrect". Diagnosis: the filter used calendar Q3 2025, which maps to Apple fiscal Q4. Corrective action: re-query with the fiscal-calendar mapping -> new top score 0.93 -> generate. Without the correction, the model would answer from weak evidence or hallucinate.

**Analogy**: classic RAG is asking a librarian one question. Agentic RAG is hiring a research assistant who can go to several archives, run spreadsheets, and come back. Text-to-SQL is asking the accounting department for the exact figure instead of searching memos for it. GraphRAG is consulting the org chart and supplier map before searching.

### G.4 Code: router between text-to-SQL and RAG, with a corrective retry

```python
# Routing sketch - the LLM calls are stubbed so the control flow runs as-is.
import sqlite3, re

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE fundamentals (ticker TEXT, fiscal_year INT, fiscal_quarter INT, metric TEXT, value REAL, unit TEXT)")
db.executemany("INSERT INTO fundamentals VALUES (?,?,?,?,?,?)", [
    ("AAPL", 2025, 3, "gross_margin_pct", 46.0, "%"),     # illustrative value
    ("AAPL", 2025, 2, "gross_margin_pct", 47.0, "%"),     # illustrative value
])

ALLOWED_TABLES = {"fundamentals"}

def classify(question):                       # stand-in for an LLM classifier / structured output
    numeric = re.search(r"\b(what was|how much|value of|compare .* (margin|revenue|eps))\b", question.lower())
    narrative = re.search(r"\b(say|said|comment|explain|why|guidance|risk)\b", question.lower())
    if numeric and narrative: return "both"
    return "sql" if numeric else "rag"

def text_to_sql(question):                    # stand-in for LLM generating SQL from a schema prompt
    return ("SELECT fiscal_quarter, value, unit FROM fundamentals "
            "WHERE ticker='AAPL' AND fiscal_year=2025 AND metric='gross_margin_pct' ORDER BY fiscal_quarter")

def safe_sql(sql):
    s = sql.strip().lower()
    assert s.startswith("select"), "read-only"
    assert not re.search(r"\b(insert|update|delete|drop|alter|attach|pragma)\b", s), "no DDL/DML"
    tables = set(re.findall(r"\bfrom\s+(\w+)|\bjoin\s+(\w+)", s)[0]) - {""}
    assert tables <= ALLOWED_TABLES, f"table not allowed: {tables}"
    return sql + " LIMIT 1000" if "limit" not in s else sql

def rag_answer(question, attempt=0):
    hits = [{"id": "AAPL-Q3FY25-call-p14", "score": 0.82, "text": "CFO: ...gross margin guidance..."}]
    if max(h["score"] for h in hits) < 0.5 and attempt == 0:     # corrective step
        return rag_answer(question + " (earnings call CFO prepared remarks)", attempt=1)
    return {"evidence": hits}

def answer(question):
    route = classify(question)
    out = {"route": route}
    if route in ("sql", "both"):
        out["table"] = db.execute(safe_sql(text_to_sql(question))).fetchall()
    if route in ("rag", "both"):
        out["narrative"] = rag_answer(question)
    return out          # final LLM step writes the answer from table + evidence, citing both

print(answer("What was Apple's gross margin in FY2025 Q3 and what did the CFO say about guidance?"))
```

Production text-to-SQL guardrails: read-only DB role, query only curated views (a semantic layer with metric definitions like "gross_margin_pct"), schema + example queries in the prompt, parse and validate with a SQL parser (e.g. sqlglot) rather than regex, row and time limits, entitlement filters enforced by the database (row-level security), and show the SQL + result table to the user for transparency.

### G.5 Common traps and misconceptions

- Using vector search to answer "What was Apple's revenue in Q3 FY2025?" - the model may grab a nearby number from the wrong period or a different segment.
- Letting the LLM do arithmetic in its head (growth rates, margins) - use a calculator tool or SQL.
- Mixing up fiscal and calendar quarters, GAAP vs non-GAAP, units (millions vs billions), and restated vs as-reported figures.
- Agent loops with no step limit or cost budget.
- GraphRAG for everything - expensive ingest, and many questions are simple lookups.
- Semantic cache returning last year's answer for this year's question.
- "We'll just use a 1M-token context" for a multi-million-document corpus.

### G.6 Q&A

#### Basic

**Q84. What is agentic RAG?**
Agentic RAG gives the LLM retrieval and data tools and lets it plan multiple steps: decide what to search, check results, search again, call SQL or a calculator, then answer. It handles multi-hop questions like "Which of Apple's top suppliers mentioned lower iPhone build orders on their last call?" The cost is latency, unpredictability, and harder evaluation, so I cap steps and budget and route only complex queries to it.

**Q85. Should numbers come from RAG or from SQL?**
From structured data whenever the number exists in a structured source. Fundamentals, estimates, and XBRL facts are exact, typed, and period-aligned in a database; retrieving a text chunk and letting the LLM pick a number risks wrong period, segment, or unit. RAG is for what people said and why. The best answers combine both: the number from SQL, the explanation from the transcript, both cited.

**Q86. Long context or RAG?**
Both - RAG to choose which documents, long context to read them well. You cannot put millions of documents in a prompt, and long context costs more per query, is slower, and does not enforce entitlements. But once I have narrowed to Apple's Q3 FY2025 call and 10-Q, sending the full relevant sections avoids chunking artifacts. I decide by measuring quality, cost, and latency on the eval set.

**Q87. What is the difference between agentic RAG, corrective RAG, and Self-RAG?**
They add intelligence at different points. Agentic RAG puts an LLM in control of a loop of tool calls, deciding what to retrieve and when to stop. Corrective RAG keeps the pipeline fixed but adds a retrieval evaluator that triggers re-querying or other sources when retrieved documents are weak. Self-RAG trains the generator itself to decide when to retrieve and to grade whether its own sentences are supported. In production I usually build agentic routing plus a CRAG-style evaluator, and approximate Self-RAG with a separate groundedness check.

**Q88. What is the difference between GraphRAG and standard vector RAG?**
Vector RAG retrieves text chunks by similarity; GraphRAG retrieves over entities and their relationships, and Microsoft's version also uses pre-computed community summaries. Vector RAG is best for "find the passage that says X". GraphRAG is better for relationship questions - who supplies whom, which executives moved - and for global questions about themes across the whole corpus, which top-k chunk retrieval cannot cover. GraphRAG costs far more to build and maintain, so I use it only where those question types matter.

#### Intermediate

**Q89. What is corrective RAG?**
CRAG adds a retrieval-quality check before generation: an evaluator scores the retrieved chunks, and if they look irrelevant or ambiguous, the system corrects course - rewrites the query, relaxes or fixes filters, tries another index or source - before answering. In practice I implement the evaluator with reranker scores and a small LLM judge, with one or two retries max, and fall back to "I could not find a source" rather than generating from weak evidence.

**Q90. What is Self-RAG?**
Self-RAG (Asai et al., 2023) trains a model to emit reflection tokens that decide whether to retrieve, whether retrieved passages are relevant, and whether each generated segment is supported. The production takeaway is the pattern rather than the specific model: adaptive retrieval (skip retrieval for "hi" or formatting requests) and a per-claim support check after generation.

**Q91. How would you build text-to-SQL safely over fundamentals data?**
Give the LLM a small, curated semantic layer, not raw tables: views with clear names, metric definitions, units, and fiscal calendar logic, plus example question-SQL pairs. Validate the generated SQL with a parser, run under a read-only role with row-level security for entitlements, enforce limits and timeouts, and show the SQL and result. Evaluate with execution accuracy on a golden set of question-to-result pairs.

**Q92. How would you handle charts and images in broker research PDFs?**
Two options, and I would test both. At ingest, a vision LLM converts each chart into a description plus extracted data points, indexed as text with a link to the page image - cheap at query time and searchable. Or embed page images with a multimodal model or ColPali-style retriever and pass retrieved page images to a vision model at answer time - keeps visual detail but costs more per query. Either way, cite the page and show the image.

#### Advanced

**Q93. When is GraphRAG worth it?**
When questions are about relationships or the whole corpus rather than a passage: supply-chain exposure, "who are Nvidia's customers that mentioned capex cuts", or "summarize the main themes across all bank earnings calls this quarter". Plain top-k retrieval cannot answer global questions well. But LLM-extracted graphs are expensive to build and noisy; in finance I would first use curated relationship data (supply chain, ownership, people) as the graph and add LLM extraction selectively.

**Q94. What caching would you put in a financial RAG system?**
Embedding cache keyed by text hash plus model version; retrieval cache keyed by normalized filters plus query plus index version; LLM prompt caching for stable prefixes like system prompts and documents being questioned repeatedly; and answer caching only for exact normalized queries with short TTLs, invalidated on corpus updates. I avoid pure semantic caching because "Q3 2025" and "Q3 2024" look identical to embeddings - cache keys must include the extracted entity and period.

#### Scenario

**Q95. Users say answers are wrong for questions about numbers in tables. How do you fix it?**
I first classify the errors: wrong period, wrong segment, unit errors, misread table, or arithmetic. The usual root causes are tables parsed into flat text without headers, chunks that split headers from values, and the LLM doing math. Fixes in order: route numeric questions to structured data (fundamentals DB or XBRL facts via text-to-SQL); for tables that only exist in documents, parse them as structured tables, store them with captions, units, and periods, and serialize them as Markdown or JSON in context; use a calculator tool for derived numbers; and add a post-check that every number in the answer appears in a cited source. Then build a numeric golden set and track exact-match accuracy.

**Q96. The agent takes 25 seconds and sometimes loops. What do you do?**
Add hard limits (max tool calls, max tokens, wall-clock timeout), and route simple questions to a fast single-shot path so only complex ones hit the agent. Parallelize independent sub-queries, cache tool results within a session, use a smaller model for planning and tool selection, and stream partial progress to the user. Trace every step so loops are visible, and add a "no new information since last step -> stop" rule.

---

## H. Evaluation

### H.1 Definition

> **RAG evaluation** is the systematic measurement of a retrieval-augmented system at two levels: **retrieval quality** (did we fetch the right evidence, and rank it high?) and **generation quality** (is the answer correct, faithful to the evidence, and relevant to the question?), measured offline on a labeled golden dataset and online with user signals and controlled experiments.

### H.2 Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Relevance label (qrel) | A judgment that document d is relevant (binary) or how relevant (graded 0-3) to query q. |
| Golden dataset | Curated questions with labeled relevant chunks and/or reference answers. |
| Recall@K | (relevant items in top K) / (all relevant items for the query). |
| Precision@K | (relevant items in top K) / K. |
| Hit rate@K | 1 if at least one relevant item is in the top K, else 0; averaged over queries. |
| Reciprocal rank (RR) | 1 / rank of the first relevant item (0 if none). MRR = mean RR over queries. |
| DCG@K | Sum over positions i of gain_i / log2(i + 1). |
| nDCG@K | DCG / ideal DCG (the DCG of the perfect ordering); range 0-1. |
| Faithfulness / groundedness | Fraction of answer claims supported by the retrieved context. |
| Answer relevance | Whether the answer addresses the question asked. |
| Answer correctness | Agreement with a reference answer (facts, numbers). |
| Context precision | Whether relevant chunks appear high in the retrieved context (rank-aware). |
| Context recall | Fraction of reference-answer statements that can be attributed to the retrieved context. |
| LLM-as-judge | An LLM grading an output against a rubric or reference. |
| Online metric | Measured on live traffic: thumbs up/down, citation clicks, copy events, reformulation rate. |

#### The two levels and what they diagnose

| Level | Metrics | Diagnoses |
|---|---|---|
| Retrieval | Recall@K, Precision@K, Hit rate, MRR, nDCG | Parsing, chunking, embedding, filters, hybrid, reranker |
| Generation | Faithfulness, answer relevance, correctness, citation accuracy | Prompting, context assembly, model choice, grounding checks |
| End-to-end | Task success, human preference, online feedback | Whether users are actually helped |

**Diagnostic rule**: if retrieval recall is low, fix retrieval first - no prompt can recover a missing chunk. If recall is high but answers are wrong, look at ranking, context assembly, and generation.

#### Retrieval metrics compared

| Metric | Order-aware? | Graded relevance? | Answers the question |
|---|---|---|---|
| Hit rate@K | No | No | "Did we get at least one right chunk?" |
| Recall@K | No | No | "Did we get all the needed chunks?" (key for multi-chunk answers) |
| Precision@K | No | No | "How much noise did we send?" |
| MRR | Yes (first hit only) | No | "How high is the first right chunk?" (single-answer lookups) |
| nDCG@K | Yes (all positions) | Yes | "How good is the whole ranking?" (rerankers, graded labels) |

#### Building a golden dataset, step by step

1. **Collect real questions**: query logs, analyst interviews, support tickets. Stratify: lookups, comparisons, numeric, multi-hop, "not answerable", per doc type.
2. **Label evidence**: for each question, the chunk IDs (or document + span) that contain the answer; graded if possible (3 = directly answers, 1 = related).
3. **Write reference answers** for a subset, including exact numbers and periods.
4. **Add hard cases**: same text in different quarters, ticker collisions, amended filings, questions with no answer in the corpus.
5. **Synthetic expansion**: an LLM generates questions from sampled chunks - cheap coverage, but review a sample, and do not let synthetic questions dominate (they are easier and more literal than real ones).
6. **Version it**: store with the corpus snapshot; labels tie to doc IDs and spans, not to chunk IDs that change when the chunker changes.
7. **Size**: a few hundred well-labeled questions catches most regressions; grow over time with every production failure.

#### Generation metrics: how they are computed

- **Faithfulness**: (1) split the answer into atomic claims; (2) for each claim, ask a judge "is this supported by the context?"; (3) score = supported / total.
- **Answer relevance**: generate questions from the answer and compare with the original question (RAGAS-style), or judge directly.
- **Context precision**: for each relevant chunk position k, precision@k; average them (rank-aware).
- **Context recall**: split the reference answer into statements; fraction attributable to the retrieved context.
- **Numeric exact match** (finance-specific): extract numbers + units + periods from the answer; compare with the reference.

#### RAGAS and similar tools

RAGAS is an open-source library implementing faithfulness, answer/response relevancy, context precision, context recall, and more, mostly with LLM judges. Alternatives and complements: DeepEval, TruLens, Arize Phoenix, LangSmith evaluators, Bedrock model/RAG evaluation (verify current features). Treat their scores as **relative** signals for comparing versions, calibrated against human labels - not absolute truth.

#### LLM-as-judge pitfalls

| Pitfall | What happens | Mitigation |
|---|---|---|
| Position bias | Prefers the first (or second) answer in pairwise comparisons | Swap order, average both |
| Verbosity bias | Prefers longer answers | Rubric that penalizes padding; length-controlled comparisons |
| Self-preference | Prefers outputs from its own model family | Use a different judge model; human calibration |
| Weak at numbers | Misses "46.5%" vs "45.6%" | Deterministic numeric checks, not the judge |
| Rubric drift | Scores change when the judge model is updated | Pin judge model version; re-calibrate |
| Non-determinism | Same input, different score | Temperature 0, multiple samples, report variance |
| No ground truth | Judges plausibility, not correctness | Use references where possible |

Calibrate: have humans label ~100-200 items, measure judge agreement (e.g. Cohen's kappa or simple agreement rate), fix the rubric until agreement is acceptable.

#### Online evaluation

- **Explicit feedback**: thumbs up/down, "report wrong number" button with a reason code.
- **Implicit**: citation click-through, copy-to-clipboard, query reformulation within 60 seconds (a sign of failure), session abandonment.
- **A/B tests**: randomize users (not queries, to avoid inconsistent experience) between variants; pre-define the primary metric and guardrails (latency p95, cost per query, "no answer" rate); run long enough for significance; watch novelty effects.
- **Interleaving** (for ranking changes): merge results from A and B into one list and see which side's results get clicked - more sensitive than A/B for retrieval.

#### Regression tests in CI

Run the golden set on every change to the chunker, embedder, index settings, prompts, or model: retrieval metrics + generation metrics + deterministic checks (citations valid, numbers match, entitlement-leak tests). Block the merge if a metric drops beyond a tolerance. Keep a smaller "smoke" set for every PR and the full set nightly.

#### When to use which metric (summary)

Single-fact lookups -> hit rate@K and MRR. Multi-chunk answers -> Recall@K. Reranker tuning -> nDCG@10. Generation -> faithfulness + numeric exact match + answer relevance. Product decisions -> online A/B.

#### Advantages and limitations

Offline metrics are cheap, repeatable, and catch regressions, but only cover what the golden set contains. LLM-judged metrics scale but are biased and noisy. Online metrics reflect real value but are slow, noisy, and confounded. Use all three.

### H.3 Theoretical example: computing the metrics by hand

Four queries, K = 5. Binary relevance.

```
Q1  relevant = {d2, d7}       ranking = d5, d2, d9, d7, d1
Q2  relevant = {d3}           ranking = d3, d8, d1, d6, d4
Q3  relevant = {d4, d6, d8}   ranking = d1, d2, d3, d4, d5
Q4  relevant = {d9}           ranking = d1, d2, d3, d4, d5
```

| Query | Hits in top 5 (ranks) | Recall@5 | Precision@5 | Hit@5 | RR |
|---|---|---|---|---|---|
| Q1 | d2 (2), d7 (4) | 2/2 = 1.00 | 2/5 = 0.40 | 1 | 1/2 = 0.50 |
| Q2 | d3 (1) | 1/1 = 1.00 | 1/5 = 0.20 | 1 | 1/1 = 1.00 |
| Q3 | d4 (4) | 1/3 = 0.33 | 1/5 = 0.20 | 1 | 1/4 = 0.25 |
| Q4 | none | 0.00 | 0.00 | 0 | 0.00 |
| **Mean** | | **0.583** | **0.200** | **0.75** | **MRR = 0.4375** |

**nDCG@5 (binary gains)**, discount = 1 / log2(rank + 1): rank1 = 1.000, rank2 = 0.631, rank3 = 0.500, rank4 = 0.431, rank5 = 0.387.
- Q1: DCG = 0.631 (rank 2) + 0.431 (rank 4) = 1.062. Ideal (both at ranks 1, 2) = 1 + 0.631 = 1.631. nDCG = **0.651**.
- Q2: relevant at rank 1 -> DCG = IDCG = 1 -> nDCG = **1.000**.
- Q3: DCG = 0.431. Ideal (3 relevant at ranks 1-3) = 1 + 0.631 + 0.5 = 2.131. nDCG = **0.202**.
- Q4: **0**.
- Mean nDCG@5 = (0.651 + 1 + 0.202 + 0) / 4 = **0.463**.

What the numbers tell you: hit rate 0.75 looks fine, but Recall@5 = 0.58 shows multi-chunk questions (Q3) are missing evidence, and Q4 is a total miss - go look at Q4's parsing/filters.

**Graded nDCG** (gain = 2^rel - 1): ranking returns grades [1, 3, 0]. DCG = 1/1 + 7/1.585 = 1 + 4.417 = 5.417. Ideal [3, 1, 0] = 7/1 + 1/1.585 = 7.631. nDCG = **0.71** - the best chunk was at rank 2 instead of 1; a reranker should fix this.

**Faithfulness**: answer = "Gross margin guidance was 45.5%-46.5% [c1]. That includes tariff costs [c1]. Services margin hit a record [c1]. Guidance was raised from last quarter [c1]." Context supports the first three; the fourth is not in c1. Faithfulness = 3/4 = **0.75**, and the unsupported claim is exactly the kind of thing to strip.

**Context precision (rank-aware)**: retrieved [relevant, irrelevant, relevant]. Precision@1 = 1/1, precision@3 = 2/3. Average over relevant positions = (1 + 0.667) / 2 = **0.833**.

**Context recall**: the reference answer has 4 statements; 3 are attributable to the retrieved chunks -> **0.75**.

**Analogy**: grading a research assistant. Retrieval metrics grade the stack of papers they brought you (did they bring the right ones, and put the best on top?). Generation metrics grade the memo they wrote (is every sentence backed by a paper, does it answer what you asked?). A/B tests ask whether the boss actually prefers their memos.

### H.4 Code: retrieval metrics and a regression gate

```python
import math

def recall_at_k(ranked, relevant, k):    return len(set(ranked[:k]) & relevant) / len(relevant)
def precision_at_k(ranked, relevant, k): return len(set(ranked[:k]) & relevant) / k
def hit_at_k(ranked, relevant, k):       return float(bool(set(ranked[:k]) & relevant))
def rr(ranked, relevant):
    return next((1 / (i + 1) for i, d in enumerate(ranked) if d in relevant), 0.0)
def ndcg_at_k(ranked, grades, k):          # grades: {doc: relevance 0-3}
    dcg = sum((2 ** grades.get(d, 0) - 1) / math.log2(i + 2) for i, d in enumerate(ranked[:k]))
    ideal = sorted(grades.values(), reverse=True)[:k]
    idcg = sum((2 ** g - 1) / math.log2(i + 2) for i, g in enumerate(ideal))
    return dcg / idcg if idcg else 0.0

golden = [  # the worked example above
    (["d5", "d2", "d9", "d7", "d1"], {"d2", "d7"}),
    (["d3", "d8", "d1", "d6", "d4"], {"d3"}),
    (["d1", "d2", "d3", "d4", "d5"], {"d4", "d6", "d8"}),
    (["d1", "d2", "d3", "d4", "d5"], {"d9"}),
]
mean = lambda xs: sum(xs) / len(xs)
print("Recall@5", round(mean([recall_at_k(r, s, 5) for r, s in golden]), 3))       # 0.583
print("MRR     ", round(mean([rr(r, s) for r, s in golden]), 4))                   # 0.4375
print("nDCG@5  ", round(mean([ndcg_at_k(r, {d: 1 for d in s}, 5) for r, s in golden]), 3))  # 0.463

# CI regression gate (pytest): fail the build if quality drops beyond tolerance
BASELINE = {"recall@10": 0.0, "faithfulness": 0.0}   # [your baseline numbers from the last release]
def test_no_regression(current={"recall@10": 0.0, "faithfulness": 0.0}, tol=0.02):
    for m, base in BASELINE.items():
        assert current[m] >= base - tol, f"{m} regressed: {current[m]:.3f} < {base:.3f}"
```

Faithfulness judge prompt (sketch): "Here is CONTEXT and a CLAIM. Answer SUPPORTED, NOT_SUPPORTED, or CONTRADICTED. A claim with a number is SUPPORTED only if the same number, unit, and period appear in the context." Combine with a deterministic number-matching check.

### H.5 Common traps and misconceptions

- "Recall@10 is 0.95 so retrieval is solved" - on which questions? Easy synthetic ones? With filters on?
- Labels keyed to chunk IDs, so changing the chunker invalidates the whole golden set. Key labels to document + character span.
- Comparing Recall@K across different chunk sizes (bigger chunks inflate it).
- Trusting LLM-judge scores as absolute truth without human calibration.
- Measuring only averages - a 1% overall gain can hide a 10% loss on numeric questions. Slice by question type and doc type.
- No "unanswerable" questions in the set, so the system is never tested on saying "I don't know".
- A/B testing by query instead of by user, or stopping the test as soon as it looks significant (peeking).
- Not evaluating entitlement leaks - a quality metric can go up because the system read documents the user should not see.

### H.6 Q&A

#### Basic

**Q97. What is the difference between Recall@K and Precision@K?**
Recall@K is the share of all relevant documents that made it into the top K; Precision@K is the share of the top K that is relevant. Recall answers "did we miss evidence?", precision answers "how much noise did we send?". For RAG, first-stage retrieval is tuned for recall, because the reranker and LLM can ignore noise but cannot recover missing evidence; the final context is tuned for precision. Example: 2 of 2 relevant chunks in a top 5 gives recall 1.0 and precision 0.4.

**Q98. What is MRR and when is it the right metric?**
MRR, mean reciprocal rank, averages 1 over the rank of the first relevant result across queries. It fits single-answer lookups, like "what was the guidance range", where the first correct chunk is what matters. It ignores everything after the first hit, so for questions that need several chunks I use Recall@K or nDCG.

**Q99. What is nDCG and why is it better than MRR for rankers?**
nDCG sums the relevance of each result discounted by log2 of its position, then divides by the score of the ideal ordering, giving a value from 0 to 1. Unlike MRR, it considers every position and supports graded relevance, so a perfect chunk at rank 1 counts more than a partially relevant one. That makes it the standard metric for tuning a reranker. Example: grades [1, 3, 0] give nDCG of about 0.71, because the best chunk sits at rank 2.

**Q100. What is the difference between faithfulness and answer correctness?**
Faithfulness measures whether the answer is supported by the retrieved context; correctness measures whether it matches the truth or a reference answer. If retrieval brought the wrong quarter's transcript, the answer can be perfectly faithful and still wrong. So I track both, plus retrieval metrics to find out which stage failed.

#### Intermediate

**Q101. How would you build a golden dataset for FactSet content?**
Start from real analyst questions, stratified by type: single lookups, comparisons, numeric, multi-hop, and unanswerable. For each, label the supporting document spans and write reference answers with exact numbers and periods, ideally with domain experts. Add hard cases such as identical guidance language across quarters, ticker collisions, and amended filings. Expand with reviewed synthetic questions, version it with the corpus snapshot, and add every production failure to it. [your example of how you built one]

**Q102. What does RAGAS measure, and how far do you trust it?**
RAGAS provides LLM-judged metrics: faithfulness, answer relevancy, context precision, and context recall, plus others. I trust it for relative comparisons between versions on the same data, after checking agreement with a human-labeled sample. I do not trust it for numbers - a judge can miss 45.6% vs 46.5% - so I add deterministic numeric checks.

**Q103. What are the pitfalls of LLM-as-judge?**
Position bias, verbosity bias, self-preference for its own model family, weakness at numeric precision, non-determinism, and drift when the judge model changes. Mitigations: swap order in pairwise comparisons, use clear rubrics with examples, pin the judge version, use a different model family than the generator, calibrate against human labels, and use code-based checks wherever a fact is checkable.

**Q104. How do you run an A/B test for a RAG change?**
Randomize at user level, define one primary metric up front, such as thumbs-up rate or task success, plus guardrails like p95 latency, cost per query, and no-answer rate. Compute the sample size needed, run for full weekly cycles - and in finance, be aware of earnings season changing traffic - and do not stop early on a peek. For pure ranking changes, interleaving is more sensitive and needs less traffic.

#### Advanced

**Q105. How do you put RAG evaluation into CI/CD?**
Treat the golden set like unit tests. Every PR touching prompts, chunking, embedding, index config, or model runs a fast smoke set; nightly runs the full set. Each run reports retrieval metrics, generation metrics, deterministic checks (valid citations, numeric match, entitlement-leak tests), latency, and cost, and the merge is blocked if any metric drops beyond a tolerance versus the stored baseline. Results are stored per version so we can see trends.

**Q106. How do you evaluate when you have no labels yet?**
Bootstrap: generate synthetic questions from sampled chunks, so the source chunk is the label, and use them for retrieval metrics while having experts label a small real-question set in parallel. Use LLM-judged faithfulness and relevance for generation, calibrated on a few dozen human-graded examples. Then use online signals - reformulations, thumbs down, citation clicks - to mine the failures that become the next labeled examples.

#### Scenario

**Q107. Recall@10 is good but answers are still bad. Walk me through the diagnosis.**
I check, in order: where in the top 10 the gold chunk sits (if it is rank 9 and we pass the top 5, it never reaches the LLM); whether conflicting chunks are also retrieved, like the wrong quarter with identical wording; whether the chunk has the context needed - table headers, units, speaker; then generation - faithfulness, the prompt's citation and "don't know" rules, and model choice. Also check that the golden set reflects real questions, because good Recall@10 on easy synthetic questions means little. Fixes are usually a reranker, stricter filters, parent-child context, and better prompts.

**Q108. Online thumbs-down rate jumped after a release, but offline metrics did not change. Why?**
The golden set is not covering what changed in real traffic, or the release changed something offline eval does not measure - latency, formatting, citation rendering, or freshness. I would slice feedback by question type and doc type, read the thumbs-down sessions, check whether traffic shifted (earnings season brings new-quarter questions about data that may not be indexed yet), and add the failing cases to the golden set.

---

## I. Production Concerns

### I.1 Definition

> **Productionizing RAG** means operating the pipeline under real constraints: a **latency budget** across stages, a **cost per query** target, **grounded and cited answers** with controls against hallucination, **access control** that enforces each user's document entitlements at retrieval time, protection of **PII**, a **freshness** guarantee from source publication to searchable, and **observability** that lets you trace and debug every answer.

> **Entitlement-aware retrieval** is retrieval in which the set of documents eligible for a query is restricted, inside the search engine, to those the authenticated user is licensed or authorized to see - before any content reaches the LLM.

### I.2 Drill-down

#### Key terms

| Term | Definition |
|---|---|
| p50 / p95 / p99 | Latency percentiles - the time under which 50/95/99% of requests finish. |
| TTFT | Time to first token of the streamed answer - what users feel as "responsiveness". |
| Latency budget | Allocation of the end-to-end target across stages. |
| Early binding (ACL) | Entitlement tags stored on chunks at index time and used as a query filter. |
| Late binding (ACL) | Permissions checked against the source system after retrieval. |
| Document-level security (DLS) | Search-engine feature that restricts which documents a role can see. |
| PII redaction | Detecting and masking personal data (names, emails, account numbers) at ingest or output. |
| Freshness lag | Time from source publication to being searchable. |
| Trace / span | A record of one request across all stages / one stage within it. |
| Guardrail | A check that blocks or modifies unsafe or ungrounded inputs/outputs. |

#### Latency budget (typical interactive target ~2-4 s to full answer, < 1 s to first token; verify per model)

| Stage | Typical range | Levers |
|---|---|---|
| Auth + entitlement lookup | 5-20 ms | Cache entitlements per session |
| Query understanding (small LLM or rules) | 100-400 ms | Small fast model, rules for common patterns, run in parallel with embedding of raw query |
| Query embedding | 10-50 ms | Self-hosted or nearby endpoint, cache |
| Hybrid retrieval (BM25 + ANN, parallel) | 20-100 ms | Filters, partitioning, quantization, efSearch |
| Rerank top 50 | 50-300 ms | Fewer candidates, smaller reranker, GPU |
| LLM time to first token | 300-1000 ms | Smaller model, shorter prompt, prompt caching |
| LLM generation (300 tokens) | 1-4 s | Streaming, concise answers |
| Post-checks (citations, numbers) | 10-200 ms | Deterministic checks first; LLM check async or sampled |

#### Cost model per query

`cost = embedding(query) + retrieval infra (amortized) + rerank(candidates) + LLM input tokens x price_in + LLM output tokens x price_out (+ query-understanding LLM call + judge/verification calls)`.
The LLM tokens usually dominate. Levers: fewer, tighter chunks; smaller models for routing and extraction; prompt caching for stable prefixes; route simple questions to cheaper paths; cache exact repeated questions keyed by filters and corpus version.

#### Citations and grounding - mechanisms

1. Give each chunk an ID in the context; require IDs in the answer.
2. Validate: every cited ID must exist in the retrieved set; every sentence with a number must cite a chunk containing that number (normalized: "46.5%" = "46.5 percent").
3. Render citations as links to the document, page, and highlighted span.
4. Optional: quote-first prompting ("first extract the exact supporting quotes, then answer").

#### Hallucination reduction - layered techniques

| Layer | Technique |
|---|---|
| Retrieval | Better recall/precision, filters, reranking - most hallucinations start with missing evidence |
| Prompt | "Answer only from context", "say you don't know", require citations, quote-first |
| Abstention | Skip generation when the top reranker score is below a calibrated threshold |
| Structured data | Numbers from SQL/APIs, arithmetic with a calculator tool |
| Verification | Claim-level groundedness check (NLI model or LLM judge), numeric matching; strip or flag unsupported sentences |
| Model | Lower temperature; models with better instruction-following; managed checks (e.g. Bedrock Guardrails contextual grounding - verify) |
| UX | Show sources; let users report errors |

#### Access control and entitlements (very relevant to FactSet)

FactSet-style content has mixed rights: public filings (everyone), licensed transcripts and broker research (only clients who subscribe, sometimes only specific brokers' research), and client-uploaded documents (only that client, sometimes only certain users).

| Pattern | How | Pros | Cons |
|---|---|---|---|
| Early binding (filter in index) | Each chunk carries `entitlement_tags`; query adds `tags IN user_entitlements` | Fast, correct top-k, no leaks into the LLM | Re-tag chunks when rights change |
| Late binding (post-check) | Retrieve, then check each doc against the entitlement service | Always current permissions | Results starvation (most hits removed), extra latency |
| Hybrid | Early-binding filter on coarse tags + late check on fine-grained or recently changed rights | Correct and current | More complex |
| Physical separation | Separate index per client for client-uploaded content | Strong isolation, easy delete | Many indexes |

Non-negotiables: the filter is built **server-side from the authenticated identity**, never from the prompt or the LLM; filter **before** the LLM sees anything; caches are keyed by entitlement set; logs and traces do not leak restricted text to people without rights; test with "entitlement-leak" cases in CI (user without broker X asks about broker X's report -> must get nothing).

#### PII

Earnings calls and filings are mostly public, but broker research, client notes, and uploads can contain personal data. Detect at ingest (Amazon Comprehend PII detection, Presidio, regexes for account numbers), decide per field to mask, drop, or restrict; redact in logs; apply retention and deletion rules (deletion must remove chunks, vectors, caches, and eval copies).

#### Freshness

Define an SLO, e.g. "a new earnings-call transcript is searchable within N minutes of publication" [your number]. Event-driven ingestion (S3 event / SNS / SQS -> parse -> chunk -> embed -> upsert), prioritized queues during earnings season, monitoring of lag per source, and a fallback message when the latest document is not yet indexed ("the Q3 call transcript is not available yet").

#### Observability

Per request, trace: user/tenant (hashed), raw and rewritten query, extracted filters, retrieved IDs with scores per stage, reranker scores, final context IDs, prompt version, model version, token counts, latency per stage, answer, citations, validation results, and user feedback. Dashboards: p95 latency per stage, cost per query, no-answer rate, groundedness pass rate, thumbs-down rate, freshness lag. Tools: OpenTelemetry, CloudWatch/X-Ray, LangSmith, Langfuse, Arize Phoenix (verify).

#### When to invest in what (summary)

Entitlements and grounding checks are day-one requirements in finance. Latency and cost optimization come after quality is measured. Observability must exist before the first user - you cannot debug a RAG answer you did not trace.

#### Advantages and limitations of the layered approach

Layers catch different failures and degrade gracefully. Each layer adds latency and cost, and verification models have their own error rate - so measure each layer's precision and recall on labeled failures.

### I.3 Theoretical examples

**Example 1 - a latency budget that fits 2.5 s (illustrative)**

```
auth + entitlements          10 ms
query understanding         250 ms  ---+ in parallel with raw-query embedding (30 ms)
hybrid retrieval             60 ms
rerank 40 candidates        150 ms
LLM TTFT                    600 ms   -> first token at ~1.1 s
generation 250 tokens      1200 ms   -> full answer at ~2.3 s
citation + number checks     50 ms   (run on the stream / at end)
total                      ~2.35 s
```

**Example 2 - cost per query (prices are placeholders - verify current pricing)**

Assume 8 chunks x 600 tokens + 800 tokens of instructions + question = 5,600 input tokens; 300 output tokens. At an assumed $3 per 1M input and $15 per 1M output: 5,600 x 3 / 1M = $0.0168; 300 x 15 / 1M = $0.0045. Rerank 40 docs, assumed ~$0.002 per search. Total ~ **$0.023** per query. At 1M queries/month ~ $23k/month. Cut chunks to 5 -> input ~3,800 tokens -> ~ $0.0114 -> saves ~ a quarter of LLM input cost. This is why reranking well (so fewer chunks suffice) also saves money.

**Example 3 - entitlement filter**

```
User U: client = C42, entitlements = {public, transcripts, broker:B1}
Chunks retrieved by similarity (before filter):
  r1  broker:B2 research on Apple margins     -> NOT allowed
  r2  transcripts  AAPL Q3 FY2025 CFO           -> allowed
  r3  broker:B1 research on Apple margins     -> allowed
  r4  client:C17 uploaded note on Apple         -> NOT allowed
```
Early binding: the query itself carries `entitlement_tags && {public, transcripts, broker:B1, client:C42}`, so r1 and r4 are never candidates and the top-k is filled with allowed content. Late binding only: retrieve top 4, drop r1 and r4 -> only 2 left (starvation), and r1/r4 passed through the service layer (risk).

**Analogy**: a bank vault with safe-deposit boxes. The librarian (retriever) must only open the boxes your key fits - checking your key at the door (early binding) - not open every box and then hide what you should not have seen (late binding, after the LLM has already read it).

### I.4 Code: server-side entitlement filter and citation validator

```python
import re

def build_filter(user):  # user comes from the verified auth token, never from the prompt
    tags = {"public"} | set(user["licensed_tags"]) | {f"client:{user['client_id']}"}
    return {"bool": {"filter": [{"terms": {"entitlement_tags": sorted(tags)}},
                                {"term": {"is_current": True}}]}}

NUM = re.compile(r"\d+(?:\.\d+)?")

def validate_answer(answer, retrieved):          # retrieved: {chunk_id: text}
    problems = []
    for sent in re.split(r"(?<=[.!?])\s+", answer):
        ids = re.findall(r"\[([\w\-]+)\]", sent)
        bad = [i for i in ids if i not in retrieved]
        if bad:
            problems.append(("unknown citation", sent, bad))
        nums = NUM.findall(re.sub(r"\[[\w\-]+\]", "", sent))
        if nums and not ids:
            problems.append(("number without citation", sent, nums))
        for n in nums:
            if ids and not any(n in retrieved.get(i, "") for i in ids):
                problems.append(("number not in cited source", sent, n))
    return problems

ctx = {"AAPL-Q3FY25-call-p14": "CFO: We expect gross margin between 45.5% and 46.5%."}
print(validate_answer("Guidance was 45.5% to 46.5% [AAPL-Q3FY25-call-p14]. It was raised to 47% [x1].", ctx))
```

### I.5 Common traps and misconceptions

- Filtering entitlements after generation or in the UI ("we hide the citation") - the LLM already used the restricted text.
- Letting the LLM produce filter values that control access.
- Semantic/response caches shared across users with different entitlements.
- Logging full prompts with restricted content into a widely readable log system.
- Optimizing latency before measuring quality; cutting the reranker to save 150 ms and losing the precision that let you send fewer chunks.
- No abstention path - the system always answers.
- Measuring average latency instead of p95/p99 (rerank and LLM tails dominate).
- Freshness measured from ingestion start, not from source publication.

### I.6 Q&A

#### Basic

**Q109. What is the difference between early-binding and late-binding access control in RAG?**
Early binding stores entitlement tags on each chunk at index time and applies them as a filter in the search query; late binding retrieves first and then checks each result against the permission service. Early binding is fast and returns a full top-k of allowed content; late binding always reflects the latest permissions but can starve results and adds latency. I use early binding as the main mechanism, with a late check for fine-grained or recently changed rights.

**Q110. How do you reduce hallucinations in a RAG system?**
In layers: improve retrieval so the evidence is actually there; instruct the model to answer only from context, cite, and say "I don't know"; abstain when retrieval confidence is low; take numbers from structured sources; and verify the output with claim-level groundedness and numeric checks, stripping or flagging unsupported sentences. Then monitor the groundedness pass rate in production.

**Q111. What would you log for each RAG request?**
Everything needed to replay and debug: the original and rewritten query, extracted filters, retrieved chunk IDs and scores per stage, reranker scores, the final context, prompt and model versions, token counts, per-stage latency, the answer, citations, validation results, and user feedback - with user IDs hashed and restricted content protected. Without per-stage retrieval scores you cannot tell a retrieval failure from a generation failure.

#### Intermediate

**Q112. Break down the latency of a RAG request and how you would cut it.**
The LLM dominates: time to first token plus generation is usually well over half. Then reranking, query understanding, retrieval, and embedding. To cut it: stream tokens, use a smaller model where quality allows, shorten the prompt with better reranking, use prompt caching for stable prefixes, run query understanding in parallel with embedding, run BM25 and dense in parallel, and lower reranker candidates. I always look at p95 per stage, not averages.

**Q113. How do you make citations trustworthy?**
The model can only cite IDs from the context I provide; I validate every cited ID against the retrieved set; any sentence containing a number must cite a chunk that contains that number, after normalizing formats; and the UI links each citation to the exact highlighted span. Unsupported sentences are removed or flagged. I measure citation precision on the golden set.

**Q114. How do you keep the index fresh during earnings season?**
Event-driven ingestion with a priority queue - new transcripts and filings first, backfills later - autoscaled parsing and embedding workers, idempotent upserts with delete-by-doc_id for corrections, and a freshness SLO measured from source publication time to searchable, with alerts. The assistant should also know what is not indexed yet and say so, rather than answering from last quarter.

#### Advanced

**Q115. How would you design entitlements for broker research at FactSet scale?**
Each research chunk carries tags like `broker:<id>` and `product:<id>`; the user's entitlement set comes from the entitlement service at login and is cached for the session. The search query always includes a server-side terms filter on those tags, enforced in the engine, ideally with document-level security as a second layer. When a client's license changes, update the tag mapping, not the chunks - so tags should represent the content's rights groups, and the mapping from users to groups lives outside the index. Caches are keyed by entitlement set. CI includes leak tests per rights group.

**Q116. How do you handle PII and the right to delete?**
Detect PII at ingest with tools like Comprehend or Presidio plus custom patterns, and choose per type to mask, drop, or restrict access. Keep lineage from source document to chunks, vectors, caches, eval sets, and logs, so a deletion request removes all derived copies - including re-running deletes on indexes during blue-green rebuilds. Redact PII from logs and traces by default.

#### Scenario

**Q117. A client reports seeing a snippet from a broker report they do not license. What do you do?**
Treat it as a security incident: confirm and contain first - disable the affected path or cache - then trace the request. Likely causes: a missing or wrong entitlement tag on ingested chunks, a cache shared across entitlement sets, a fallback path that skipped the filter, or a late-binding check bypassed on error. Fix the root cause, re-tag and verify the affected documents, add leak tests for that rights group to CI, and follow the incident and client-notification process.

**Q118. Costs doubled this month with the same traffic. Where do you look?**
Token counts per request, first: did a prompt change, a larger top-k, parent-child expansion, or chat history inflate input tokens? Then the model mix - did routing start sending simple questions to the big model or the agent path? Then retries and loops in agents, cache hit rates, and reranker candidate counts. The per-stage cost dashboard should show it directly; then fix with routing, a tighter context, and prompt caching.

---

## J. Design Exercise: Earnings-Call and Filings Assistant

**Prompt**: "Design a RAG assistant over 20 years of earnings-call transcripts and filings for 10,000 companies."

### J.1 Definition (the problem in one paragraph you can say)

> The system is an **entitlement-aware, citation-first question-answering service** for financial analysts: it answers narrative questions from transcripts and filings using hybrid retrieval with company/period filters, answers numeric questions from structured fundamentals, combines both for mixed questions, refuses when evidence is missing, and keeps new documents searchable within minutes of publication.

How to run the interview (say this structure out loud): **requirements -> estimates -> high-level architecture -> deep dives (ingest, retrieval, generation, numbers, entitlements) -> evaluation -> trade-offs and scaling.**

### J.2 Drill-down

#### Requirements

Functional:
- Questions like "What did Apple's CFO say about gross margin guidance in Q3 2025?", "How has Nvidia's commentary on data-center supply changed over the last 4 calls?", "Which semiconductor companies mentioned tariffs in their latest 10-Q risk factors?".
- Citations to document, page/paragraph, speaker; links to source.
- Filters: company, period, doc type, speaker, sector.
- Numeric answers from fundamentals; comparisons; multi-turn follow-ups.

Non-functional:
- Correctness and grounding above all; abstain rather than guess.
- p95 time to first token around 1 s, full answer within a few seconds [confirm with interviewer].
- Freshness: new transcripts searchable within minutes [confirm].
- Entitlements enforced at retrieval; audit logs.
- Cost per query within budget; availability targets of the parent product.

#### Back-of-envelope estimates (state assumptions; all numbers are estimates)

| Item | Assumption | Result |
|---|---|---|
| Transcripts | 10,000 companies x 4 calls/yr x 20 yrs (upper bound) | 800,000 transcripts |
| Transcript size | ~9,000 words ~ 12,000 tokens | 800k x 12k = **~9.6B tokens** |
| Filings | 1 annual (~80k tokens) + 3 quarterly (~30k each) per company-year | 170k tokens x 10k x 20 = **~34B tokens** |
| Total text | | **~44B tokens** (~175 GB raw text at ~4 chars/token) |
| Chunks | 512-token chunks, ~460-token stride | 44B / 460 = **~95M -> plan for ~100M chunks** |
| Vectors, float32, 1024-d | 4 KB each | 100M x 4 KB = **~410 GB** |
| float16 / int8 / binary | 2 KB / 1 KB / 128 B | **~205 GB / ~102 GB / ~13 GB** |
| HNSW graph (M = 16) | ~2M x 4 bytes = 128 B/vector at layer 0 + upper layers | **~13-15 GB** |
| Per company | 100M / 10k | **~10k chunks per company** on average |
| One-time embedding cost | 44B tokens x [price per 1M tokens] - e.g. at an assumed $0.02-0.13 per 1M | **~$0.9k-$5.7k** (verify prices) |
| Query load | e.g. 20k users x 20 queries/day = 400k/day | **~5 QPS average, ~50 QPS peak** in earnings season (assumption) |
| Daily ingest | Earnings-season peak, ~1,000 calls/day + filings | **tens of millions of tokens/day** - small next to the backfill |

Key insight to say: **most queries name a company**, and a company has ~10k chunks, so a filtered exact search is trivial. ANN at full scale is only needed for **cross-company** queries ("which companies mentioned X"), and those usually have sector/date filters too.

Second insight: the **backfill** (44B tokens to parse, chunk, embed) is the big batch job; **query traffic is modest**; the **LLM** dominates cost and latency, not the vector DB.

#### High-level architecture

```
SOURCES                     INGESTION (event-driven + batch backfill)                       STORES
EDGAR (HTML/iXBRL) --+      S3 raw (versioned) -> parse (layout/table aware;                 S3: raw + parsed JSON (source of truth)
Transcript feed -----+-->   XBRL facts -> SQL) -> chunk (speaker turns, filing Items,        OpenSearch: BM25 + k-NN (HNSW, fp16/int8),
Research PDFs -------+      tables) -> metadata + entitlement tags -> contextual prefix       hot tier = last ~3 years
                            -> embed (batch) -> upsert (delete-by-doc_id on revisions)       S3 Vectors / disk-mode: cold tier, older years
                            Orchestrated with Step Functions / SQS workers;                   Aurora/Redshift: fundamentals, XBRL facts,
                            DLQ + idempotent IDs                                              security master, fiscal calendars

QUERY PATH
client -> API gateway (auth) -> orchestrator
   1. entitlement set from entitlement service (cached)
   2. query understanding: entity resolution (security master), fiscal-period resolution,
      intent (narrative / numeric / both / cross-company), rewrite with chat history
   3. router:
        numeric  -> text-to-SQL over semantic layer (read-only, row-level security)
        narrative-> hybrid retrieval (BM25 + dense, pre-filtered by company/period/doc/entitlements)
                    -> RRF -> cross-encoder rerank -> parent expansion -> MMR
        complex  -> agent with tools (search, SQL, calculator), step + cost limits
   4. generator LLM (citations required, abstain rule), streaming
   5. validators: citation IDs, numbers vs sources, entitlement re-check
   6. response + citations + trace -> observability + feedback store -> eval pipeline
```

#### Component choices and why

| Decision | Choice | Why | Alternative |
|---|---|---|---|
| Source for filings | EDGAR HTML/iXBRL, not PDF | Headings and tables survive; XBRL gives exact numbers | PDF + layout parser for non-SEC docs |
| Numbers | XBRL/fundamentals in SQL | Exact, period-aligned, aggregatable | Table chunks as fallback |
| Chunking | Speaker turns + Q&A pairs; filing Items -> paragraphs; tables separate; parent-child | Matches how questions are asked | Recursive fixed-size baseline |
| Context | Metadata-templated prefix (company, period, section, speaker); LLM prefix only where eval proves value | ~100M chunks makes per-chunk LLM calls expensive | Full contextual retrieval |
| Embedding | Bedrock-hosted or self-hosted model chosen on golden set; 1024-d or Matryoshka-truncated | Data stays in AWS boundary; memory budget | Larger dims for quality |
| Index | OpenSearch hybrid (BM25 + HNSW, fp16 or int8), partitioned by doc type and time tier | Hybrid + DLS + AWS-native | pgvector for a smaller scope; Qdrant/Milvus |
| Cold data | S3 Vectors or disk-optimized mode for older years | Cuts RAM cost; older years queried less | Keep all hot |
| Filters | Company ID, fiscal period, doc type, speaker role, sector, entitlement tags | The biggest quality lever | - |
| Rerank | Cross-encoder on top ~50 | Precision, fewer chunks to LLM | LLM reranker (slower) |
| Generation | Mid-size model for most; larger for complex/agent path | Cost vs quality | One big model |
| Verification | Deterministic numeric + citation checks; sampled LLM groundedness check | Cheap, catches the costly errors | Full LLM check on every answer |

#### Trade-offs to discuss

| Trade-off | Option A | Option B | My default |
|---|---|---|---|
| Recall vs memory | float32 HNSW, all in RAM | int8/binary + rescoring, tiered storage | Quantized + rescoring; measure the recall loss |
| One index vs partitioned | Simpler ops | Faster filtered queries, per-tier cost | Partition by doc type and time tier; company as a filter |
| Contextual retrieval cost | LLM prefix per chunk | Metadata template | Template first; LLM prefix for transcripts if eval proves it |
| Latency vs quality | Skip rerank / query rewrite | Full pipeline | Full pipeline, with a fast path for simple lookups |
| Freshness vs cost | Real-time streaming | Micro-batches | Event-driven micro-batches with priority for new calls |
| Long context vs chunks | Send whole transcript sections | Top-k chunks | Top-k, expand to parent section for "explain" questions |

#### When this design would change

- Mostly numeric questions -> invest in text-to-SQL and the semantic layer first.
- Much smaller corpus (e.g. 500 companies, 5 years) -> pgvector on Aurora may be enough.
- Many client-uploaded private docs -> per-client partitions and stronger isolation.
- Heavy "themes across the market" questions -> add GraphRAG-style community summaries or precomputed topic aggregates.

### J.3 Theoretical example: one query through the whole system

"What did Apple's CFO say about gross margin guidance in Q3 2025, and how does it compare with the prior quarter?"

1. **Auth**: user U, entitlements {public, transcripts}.
2. **Understanding**: company = Apple (AAPL); "Q3 2025" -> Apple fiscal Q3 2025 (state the fiscal assumption in the answer); "prior quarter" -> fiscal Q2 2025; speaker_role = CFO; intent = narrative + comparison.
3. **Router**: decomposition into 2 sub-queries (Q3 and Q2), each a filtered hybrid retrieval. Possibly a SQL call for the reported gross margin of each quarter if the user wants actuals.
4. **Retrieval**: filter -> ~2 transcripts x ~100 chunks each = ~200 eligible chunks -> exact dense scoring + BM25 -> RRF -> top 20 each.
5. **Rerank**: cross-encoder picks the CFO guidance chunk for each quarter (scores e.g. 0.95, 0.93).
6. **Context**: 2-4 chunks, parent-expanded to the full guidance paragraph, labeled with IDs.
7. **Generation**: "In the Q3 FY2025 call the CFO guided gross margin to X%-Y% [c12]. In Q2 FY2025 the guidance was A%-B% [c7]. The CFO cited ... [c12]." (placeholders)
8. **Validation**: each number appears in its cited chunk; both chunks are AAPL, CFO, correct quarters; entitlements are consistent.
9. **Trace + feedback** logged; if the user clicks thumbs-down with "wrong quarter", the case enters the golden set.

**Analogy**: a well-run research desk. A clerk files every document with labels (ingestion), a junior pulls the right folders (filtered retrieval), a senior picks the best pages (rerank), the analyst writes a note with footnotes (generation), and compliance checks the footnotes and the client's subscription (validation and entitlements).

### J.4 Code: the estimate as a script (change the assumptions live in the interview)

```python
companies, years = 10_000, 20
transcripts = companies * 4 * years
tok_transcript = 12_000
tok_filings_per_company_year = 80_000 + 3 * 30_000
total_tokens = transcripts * tok_transcript + companies * years * tok_filings_per_company_year
chunk, stride = 512, 460
chunks = total_tokens / stride
dims = 1024
gb = lambda b: b / 1e9
print(f"tokens  {total_tokens/1e9:.1f} B")
print(f"chunks  {chunks/1e6:.0f} M  (~{chunks/companies:,.0f} per company)")
for name, bytes_per_dim in [("fp32", 4), ("fp16", 2), ("int8", 1), ("binary", 1/8)]:
    print(f"{name:6s} vectors {gb(chunks*dims*bytes_per_dim):7.1f} GB")
print(f"HNSW graph (M=16) ~{gb(chunks*16*2*4):.1f} GB")
for price in (0.02, 0.13):                       # $ per 1M tokens - assumptions, verify
    print(f"embed cost @ ${price}/1M tokens: ${total_tokens/1e6*price:,.0f}")
```

### J.5 Common traps and misconceptions in the design interview

- Jumping to "Pinecone + GPT" without requirements or estimates.
- Ignoring fiscal calendars, amended filings, and ticker changes.
- Answering numeric questions from text chunks.
- Forgetting entitlements until the interviewer asks.
- Designing for huge QPS when the real challenge is the backfill, data quality, and correctness.
- No evaluation plan - say how you would know it works.
- Over-engineering (GraphRAG + agents everywhere) for questions that are mostly filtered lookups.

### J.6 Q&A

#### Basic

**Q119. How many chunks and how much memory would this system need?**
About 44 billion tokens of text, so roughly 100 million chunks at around 500 tokens each. At 1024 dimensions that is about 410 GB in float32, 205 GB in float16, about 100 GB in int8, or about 13 GB binary, plus roughly 13-15 GB for an HNSW graph with M of 16. So I would quantize, tier older years to cheaper storage, and rescore with higher precision. These are estimates - I would state the assumptions and adjust them.

**Q120. What is the most important design decision here?**
Using metadata - company, fiscal period, doc type, speaker - as hard filters resolved by a query-understanding step, and sending numeric questions to structured data. The corpus is full of nearly identical language across quarters and companies, so semantic similarity alone picks the wrong document. Once filters are right, a company's roughly 10,000 chunks can be searched exactly.

#### Intermediate

**Q121. How do you handle the initial backfill of 20 years of documents?**
As a resumable batch pipeline from S3: parse, chunk, and embed in parallel workers, with Step Functions or Spark/Glue for orchestration, idempotent chunk IDs, checkpoints, a dead-letter queue for parse failures, and batch embedding APIs or self-hosted GPUs for throughput and price. I would load the most recent years first so the product is useful early, validate counts and sample quality per year, and run the golden set before opening each tier.

**Q122. How would you shard or partition the index?**
By doc type and time tier, with company as a filter rather than a shard key. Hot recent years go in OpenSearch with HNSW, cold years go in a disk-based or S3 Vectors tier, and the router only queries the tiers that the period filter needs. Company-filtered queries are small enough for exact search; cross-company queries use ANN with sector and date filters.

#### Advanced

**Q123. How do you answer "How has Nvidia's data-center commentary changed over the last 8 quarters?"**
Decompose by quarter: 8 filtered retrievals in parallel for data-center commentary from management, each reranked to the top 2-3 chunks; then summarize each quarter with citations, and finally compare the summaries. Precomputed per-call summaries by topic can make this faster and cheaper. If the question involves reported numbers, pull data-center revenue from fundamentals via SQL and show it next to the commentary.

**Q124. What would you change to cut cost by 50% without hurting quality?**
Measure first, then: route simple lookups to a smaller model; reduce context to fewer, better chunks with stronger reranking; use prompt caching for system prompts and repeated documents; cache exact repeated queries keyed by filters, entitlements, and corpus version; quantize vectors and tier cold data; and use templated chunk context instead of LLM-generated prefixes where eval shows no loss. Validate each step on the golden set and in an A/B test.

#### Scenario

**Q125. After launch, analysts say answers about the latest quarter are often missing or use last quarter. Diagnose.**
Freshness or period resolution. Check the freshness lag - is the new transcript indexed yet - and whether the query-understanding step maps "latest quarter" correctly per company, since fiscal calendars differ. Check caches keyed without corpus version, and whether the ranker favors the older call because it has more related chunks. Fixes: a freshness SLO with monitoring, "latest" resolved from a company filings calendar, cache invalidation on new documents, a recency boost or explicit period filter, and a clear message when the newest document is not yet available.

**Q126. The interviewer says: "Budget is tight, no OpenSearch cluster." What now?**
Use Aurora PostgreSQL with pgvector for recent years and S3 Vectors for the archive, with Postgres full-text search or a sparse model for the keyword side and RRF in the application. Company-filtered queries hit B-tree indexes and exact or iterative HNSW scans; cross-company queries run on HNSW over halfvec or quantized vectors. I would accept somewhat weaker hybrid search and higher archive latency, and measure the impact on the golden set.

---

## Cheat Sheet

**Definitions to say word for word**
- **RAG**: grounding an LLM's answer in passages retrieved at query time from an external corpus, so it can use fresh, private data and cite it.
- **Embedding**: a dense vector from a trained encoder where geometric closeness reflects semantic similarity.
- **ANN index**: a structure that finds approximately nearest vectors without scanning all of them, trading a little recall for large speed gains.
- **Vector database**: stores vectors + metadata + payloads and serves filtered similarity search with CRUD, durability, security, and scaling.
- **Hybrid search**: lexical (BM25) + dense retrieval fused into one ranking, typically with RRF.
- **Reranker**: a cross-encoder that reads query and candidate together to re-score the top candidates.
- **Faithfulness**: the fraction of answer claims supported by the retrieved context.

**Pipeline**: ingest -> parse -> chunk (+ metadata) -> embed -> index || query understanding (entities, fiscal period, intent) -> filtered hybrid retrieval -> RRF -> rerank -> context assembly -> generate with citations -> validate -> log.

**Formulas**
- Cosine = a.b / (|a| |b|); for unit vectors, L2^2 = 2 - 2cos.
- BM25 term = IDF x f(k1 + 1) / (f + k1(1 - b + b|D|/avgdl)), k1 ~1.2-2.0, b ~0.75.
- RRF(d) = sum 1 / (60 + rank_i(d)).
- MMR = argmax [lambda x sim(d, q) - (1 - lambda) x max sim(d, selected)].
- Recall@K = relevant in top K / all relevant. Precision@K = relevant in top K / K. MRR = mean of 1/first-relevant-rank. nDCG = DCG / IDCG, DCG = sum gain / log2(rank + 1).

**Numbers to remember (verify exact values before quoting)**
- 1024-d float32 = 4 KB per vector; int8 = 1 KB; binary = 128 B. 1M vectors fp32 ~ 4 GB.
- HNSW: M 16-64, efConstruction 100-400, efSearch >= k (tune for recall ~0.95-0.98). Graph ~ M x 2 x 4 bytes per vector at layer 0.
- IVF: nlist ~ sqrt(N) to 4 sqrt(N); nprobe ~1-10% of nlist.
- PQ: m bytes per vector (e.g. 1024-d -> 64 B with m = 64).
- Chunks: start at 400-600 tokens, 10-15% overlap, tune on eval. Retrieve 50-100, rerank, send 5-10.
- OpenAI text-embedding-3-small 1536-d, -large 3072-d (Matryoshka `dimensions`). Titan V2 1024/512/256. Cohere Embed v3 1024-d; v4 multimodal with Matryoshka sizes.

**Index picker**: < 1M or filtered subset -> flat; in-RAM interactive -> HNSW; memory-bound huge -> IVF-PQ or DiskANN; always consider int8/binary + rescoring at scale.

**DB picker**: Postgres shop, < tens of M, joins -> pgvector. Hybrid + security on AWS -> OpenSearch. Heavy filters -> Qdrant/OpenSearch efficient filtering. Billion-scale -> Milvus/DiskANN. Cold archive -> S3 Vectors. Fast managed -> Bedrock Knowledge Bases. Prototype -> Chroma/FAISS.

**Filtering rule**: selective filter -> exact search on the subset; broad filter -> filtered ANN; filter in nearly every query -> partition by it. Never post-filter with a small candidate pool.

**Financial-RAG rules**
1. Resolve company to an entity ID and the period to a fiscal calendar before searching.
2. Numbers come from structured data (XBRL/fundamentals via SQL); text comes from RAG; mixed questions use both.
3. Tables keep headers, units, and periods; never let the LLM do arithmetic in its head.
4. Entitlements are a server-side filter in the retrieval query, before the LLM sees anything.
5. Cite chunk IDs; validate every number against its cited source; abstain when evidence is weak.
6. Deletes: delete by doc_id for revisions; re-embed with blue-green alias swaps on model change.
7. Evaluate retrieval and generation separately; golden set in CI; slice by question type.

**Diagnosis tree**
- Wrong company/period -> filters / query understanding.
- Right doc never retrieved -> parsing, chunking, embedding prefixes, hybrid, top-k.
- Retrieved but answer wrong -> ranking position, conflicting chunks, missing context (headers/speaker), prompt, model.
- Stale -> freshness lag, orphan chunks, caches, refresh interval.
- Zero results with filters -> filtered-HNSW starvation; use exact/iterative/filter-aware search.
- Slow -> RAM/swapping, rerank candidates, LLM tokens, sequential stages.

---

## Top 20 Most Likely Questions

1. **What is RAG and why use it instead of fine-tuning?** RAG adds fresh, private, citable knowledge at query time; fine-tuning changes behavior and is poor for facts that change or need deletion and per-user permissions. (Section A)
2. **Walk me through your RAG pipeline end to end.** Ingest, parse, chunk with metadata, embed, index; then query understanding, filtered hybrid retrieval, RRF, rerank, generate with citations, validate, log. Name where quality is won: parsing, filters, rerank. (A)
3. **How do you chunk documents, and how do you choose chunk size?** Structure-aware first (speaker turns, filing Items, tables separate), recursive inside large nodes, 400-600 tokens to start, parent-child for context; tune on the golden set. (B)
4. **What is an embedding, and cosine vs dot vs L2?** A dense meaning vector; with normalized vectors all three rank the same, and the dot product is cheapest. Walk the 3-d example. (C)
5. **How do you choose an embedding model?** Golden-set Recall@K/nDCG across 3-5 candidates, plus input length, dimensions, languages, deployment boundary, cost; MTEB only to shortlist. (C)
6. **Explain HNSW and its parameters.** A layered proximity graph; greedy descent from the top layer; M = links, efConstruction = build quality, efSearch = query recall knob. (D)
7. **HNSW vs IVF vs PQ - when do you use which?** HNSW for in-RAM low latency; IVF for cheaper memory and batch data; PQ/IVF-PQ or DiskANN when memory dominates; quantize + rescore at scale. (D)
8. **How would you choose a vector database?** By scale, filtering needs, hybrid need, data residency, update pattern, ops capacity, cost; on AWS, OpenSearch or Aurora pgvector by default, S3 Vectors for cold data. (E)
9. **Pre-filter vs post-filter, and why can filtered search return zero results?** Post-filtering a small ANN pool starves selective filters; use exact search on small subsets, filter-aware or iterative ANN, or partitioning. Do the 0.02% x 100 = 0.02 arithmetic. (E)
10. **How do you handle updates, deletes, and re-indexing?** Deterministic IDs, delete-by-doc_id for revisions (orphan chunks), tombstones and compaction, blue-green rebuild with an alias swap. (E)
11. **What is hybrid search, and how does RRF work?** BM25 + dense fused by sum 1/(60 + rank); explain with the two-list example; why finance needs BM25 for tickers and jargon. (F)
12. **What is a reranker, and bi-encoder vs cross-encoder?** A cross-encoder reads query and document jointly - more accurate, too slow for the full corpus - so retrieve 50-100 and rerank to 5-10. (F)
13. **How do you make sure you retrieve the right company and quarter?** Self-query extraction validated against a security master and fiscal calendar, applied as hard filters; plus a post-check that citations match. (F)
14. **How do you answer questions about numbers in tables?** Route to structured data (XBRL/fundamentals via text-to-SQL); table-aware chunking only as a fallback; a calculator for derived values; validate numbers against sources. (G)
15. **What is agentic RAG, and when would you use it?** An LLM plans tool calls in a loop for multi-hop or comparison questions; cap steps and cost; route simple lookups to the fast path. (G)
16. **How do you evaluate a RAG system?** Separate retrieval (Recall@K, MRR, nDCG) from generation (faithfulness, relevance, numeric exact match), on a golden set in CI, plus online feedback and A/B tests. Compute a metric by hand if asked. (H)
17. **Recall@10 is good but answers are bad - what do you do?** The gold chunk's position, conflicting chunks, missing context, then the prompt and model; add rerank, filters, parent-child; check that the golden set is realistic. (H)
18. **How do you reduce hallucinations and guarantee citations?** Retrieval quality, an abstain threshold, "answer only from context", cited IDs validated, numbers matched to sources, unsupported claims stripped. (I)
19. **How do you enforce document entitlements?** Entitlement tags on chunks, a server-side filter from the authenticated identity inside the search query, caches keyed by entitlement set, leak tests in CI; never filter after the LLM. (I)
20. **Design a RAG assistant over 20 years of transcripts and filings for 10,000 companies.** Requirements, then estimates (~44B tokens, ~100M chunks, ~410 GB fp32 or ~100 GB int8), architecture (event-driven ingest, OpenSearch hybrid hot tier + cold tier, SQL for numbers, router, rerank, validators), and trade-offs. Key insight: company-filtered queries cover only ~10k chunks each. (J)
