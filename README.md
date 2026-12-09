# Compliance Copilot: Auditing Software Requirements Against Engineering Standards

An AI-assisted first-pass auditor that checks a Software Requirements Specification (SRS) against
NASA's software engineering standard, **NPR 7150.2D**, and produces structured, cited findings that
an engineer can verify.

Built by Team Aerospace 1A for the **Break Through Tech AI Studio** (Fall 2026), with Challenge
Advisors **Mark Thiessen** and **Dr. Uohna Thiessen** and AI Studio Coach **Sai Duddu**. The
challenge has no host company; it uses NASA's publicly available software standards.

---

### 👥 **Team Members**

| Name          | GitHub Handle  | Contribution |
|---------------|----------------|--------------|
| Sumehra Saif | @sum09fairSaif | Data Access, Data Triage, Pydantic Output Schema, RAG Baseline & Output Contract Review, Tool-Calling Agent, Retries & LLM Caching, Audit Reports, Baseline vs. Agent Evaluation, Documentation |
| Binayak Subedi | @Binayak012   | RAG Retrieval Pipeline, Non-Agentic RAG Baseline Integration, Appendix C Parsing Fix  |
| Essey Tesfamichael Araya | @essey1 | TF-IDF, Initial Output Schema, Error Analysis, Documentation |
| Gabriel Lopez      | @Gabriel-Lopezz           | Data Cleanup and Validation, ChromaDB Storage, Implementing Embedding Model (using Qwen), Documentation |
| Prakriti Gautam     | @0205prakriti           | Data Triage, ChromaDB Retrieval (`retrieve(query, k)`), GitHub Issues & Project Board, Documentation |
| Hemadharshini Sendhilvel | @hemadharshinii-s           | Evaluation & Error Analysis, Performance Analysis, Documentation |
| Yichen Cheng       | @ycheng4-design           |Non-LLM Benchmark Evaluation and Validated Reports, NASA Data Preparation, ChromaDB Retrieval, Documentation|
| Leilt Bereda        | @Leilt-Bereda          | Documentation |

---

## 🎯 **Project Highlights**

- **Turned a 100-clause NASA standard into searchable, citable data:** extracted NPR 7150.2D from
  its PDF, narrowed it to the 16 clauses a requirements document can show evidence for, and indexed
  144 clause and note documents in a ChromaDB vector store.
- **Built three auditing systems:** a non-LLM keyword baseline, a RAG pipeline (retrieval +
  `gpt-4.1-mini` review) and a tool-calling agent. Every answer is checked against the advisor's
  Output Contract with Pydantic and must cite real passages and quote the SRS word for word.
- **Audited all 54 Starhawk requirements:** 17 flagged NEEDS_REVIEW, 39 gaps logged, and JSON and
  Markdown reports where every verdict links to the full text of its clauses (1,724 links, none broken).
- **Evaluated all three systems** on the advisor's answered cases: each scored precision 100%,
  recall 83% and accuracy 86%. The agent used about 5× the LLM requests for the same result, and
  the keyword rules and the LLMs miss different requirements.
- **Made runs repeatable and cheap:** retries plus an answer cache took a 5-requirement agent demo
  from 25 API calls in 84 s to 0 calls in 2 s, with identical verdicts.

---

## 🏗️ **Project Overview**

In safety-critical software (space missions, medical devices, financial systems), every requirement
must be reviewed clause by clause against a compliance standard before code is written. That review
depends on a small group of senior experts and takes weeks. Compliance Copilot aims to produce a
fast, structured first-pass report that any engineer can inspect.

**Goals**

1. **Automate compliance screening:** find likely gaps between software requirements and the
   standard that applies to them.
2. **Ground findings in evidence:** every finding cites the standard clause and the SRS text it is
   based on.
3. **Keep a human in charge:** produce structured output that an engineer can check and decide on,
   not a pass/fail verdict to accept blindly.

**Business relevance**

- **Less manual review effort:** engineers start from a ranked list of requirements to look at,
  instead of reading every requirement against every clause (54 × 100 = 5,400 pairs here).
- **Traceability:** each finding links a requirement to the exact clauses behind it, which is what
  an audit trail needs.
- **Consistent, accountable decisions:** findings come with evidence that can be checked, instead of
  an opaque AI judgement.

**Scope:** the tool judges whether each requirement is clearly written, verifiable and traceable
against NPR 7150.2D's requirement-quality clauses. It does not judge whether the flight software
itself complies.

The project has two stages:

1. **Non-agentic baseline:** a deterministic retrieval pipeline that finds relevant standard clauses
   and judges each requirement, with every verdict citing a clause ID.
2. **Tool-calling LLM agent:** an agent with `retrieve_clause`, `check_requirement` and `log_gap`
   tools that runs the audit and writes JSON and Markdown audit reports.

See [Challenge-Project-Overview.md](Challenge-Project-Overview.md) for the full brief, success
criteria and milestones.

### Progress

| Month | Milestone | Status |
|-------|-----------|--------|
| September | Data access, clause extraction, triage, non-LLM baseline | ✅ Done |
| October | Chroma vector store, RAG pipeline, Pydantic schema enforcement, Output Contract v1 review | ✅ Done |
| November | Tool-calling agent (#17, #18), retries and caching (#19), JSON/Markdown reports (#20) | ✅ Done |
| December | Baseline vs. agent evaluation (#21), error analysis (#22), documentation (#23), stretch goals | ✅ Evaluation (#21) and documentation (#23) done; a full error analysis (#22) and the stretch goals were not reached (see Next Steps) |

---

## 📊 **Data Exploration**

### Datasets

All inputs are text documents, not tables of numbers. There is no training data: the systems
retrieve and review, they don't learn from labelled examples.

| Source | Location | Use |
|--------|----------|-----|
| NASA NPR 7150.2D (PDF) | [notebooks/N_PR_7150_002D_.pdf](notebooks/N_PR_7150_002D_.pdf) | The compliance standard (answer key) |
| NASA-HDBK-2203 §5.09 (SRS guidance) | [data/NASA-HDBK-2203_5.09_SRS.html](data/NASA-HDBK-2203_5.09_SRS.html), a snapshot saved on 2026-11-21 from [swehb.nasa.gov](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification) | Reference guidance for requirement quality |
| Starhawk Mission Computer SRS | [data/Starhawk Mission Computer SRS.md](data/Starhawk%20Mission%20Computer%20SRS.md) | Synthetic SRS to audit (54 numbered requirements, `SFMC-REQ-xxx`) |
| SRS-addressable clauses | [data/processed/](data/processed/) | 16 clauses exported from the notebook (incl. SWE-054/055 for the Data Card's core scope), with a hash manifest |
| Advisor Data Card | [Data Card/](Data%20Card/) | 37 benchmark cases (11 calibration with labels, 26 holdout), Output Contract v1 schema, sample report and validator |

**Structure:** each NPR clause has a SWE ID, clause number, section, text, notes and Appendix C
applicability. The SRS has 54 numbered requirements (`SFMC-REQ-001` to `054`) in 12 sections, plus
2 unnumbered "shall" statements that we flag. Each benchmark case has an ID, a scope, the IDs it
targets and, for calibration cases, the expected outcome and issue code.

### Preprocessing and assumptions

In [Aerospace_1A.ipynb](notebooks/Aerospace_1A.ipynb):

- Extract clauses with `pdfplumber` and regex, then join Appendix C attributes (applicability by
  software class).
- Clean the text: remove page-break leftovers (headers, footers, page numbers) and split clauses
  that swallowed the next one (2+ SWE tags), then check the counts against Appendix C.
- Tag each clause with a functional category and the action verbs it requires.
- Mark which clauses an SRS can provide evidence for (`direct` / `partial`).
- Record a SHA-256 fingerprint of every input file, so a run can show exactly which data it used.

**Assumptions:** the SRS is synthetic, so findings are about its wording, not a real mission; the
Handbook is a saved snapshot (2026-11-21), so later website edits don't change results; and the
advisor's labelled cases are treated as the answer key.

### Insights

**1. Most of the standard can't be checked from a requirements document.** Only 16 of the 100
clauses can be backed by evidence in an SRS (3 directly, 13 partly); the rest are about process,
such as planning, testing and configuration management. The advisor's Data Card narrows this
further to 6 core §4.1 clauses. Searching all 100 would mostly return irrelevant clauses, so the
LLM review searches the 6 core clauses and the SRS-writing guidance.

![Bar chart: 100 NPR 7150.2D clauses, 16 an SRS can give evidence for, and 6 core clauses](docs/images/eda_clause_scope.png)

**2. Vague wording is common and spread across the whole SRS.** 17 of the 54 requirements (31%)
contain a phrase from our vague-wording list, such as "quickly", "reasonably close" or "whenever
possible". Every section except §9 Constraints has at least one, and §4 Emergency Operation has the
most (3 of 5), where vague wording matters most. This is why a simple keyword baseline is a strong
first pass, and why the problems worth an LLM are the ones without a telltale phrase.

![Stacked bar chart of the 54 requirements by SRS section, showing how many contain a vague phrase](docs/images/eda_srs_sections.png)

**3. Very few answers are available to score against.** The advisor's benchmark has 37 cases, but
only 11 come with answers, and just 7 of those are single-requirement cases that all three systems
can be scored on. With 7 cases, one case moves a score by about 15 percentage points, so the
results below are a first indication, not proof.

![Stacked bar chart of the 37 benchmark cases by scope, split into calibration and holdout](docs/images/eda_benchmark.png)

Team observations on the SRS are in [data/initial_srs_observations.md](data/initial_srs_observations.md).
The charts are drawn from files in this repository: the clause export, the Starhawk SRS, the issue
#2 screening results and the Data Card.

---

## 🧠 **Model Development**

No model was trained or fine-tuned. The systems combine retrieval, a pre-trained embedding model
and a pre-trained LLM, with rules and checks written in code.

### Why these methods and tools

| Choice | Why |
|--------|-----|
| A **non-LLM baseline first** (keyword rules + TF-IDF) | Free, instant and gives the same answer every run, so it sets the bar the LLM systems must beat |
| **RAG** instead of asking the LLM directly | The LLM only sees the actual NASA passages, so it can cite them instead of recalling the standard from memory |
| **Qwen3-Embedding-0.6B** | Small enough for a free Colab GPU (or a CPU), open weights, strong on retrieval benchmarks |
| **ChromaDB** (in memory, cosine distance) | Needs no server or account, and is rebuilt from the data on every run, so it can't go stale |
| **OpenAI `gpt-4.1-mini`**, temperature 0, fixed seed | Low cost per call, reliable structured output, and settings chosen to make runs as repeatable as possible |
| **Pydantic** schemas for the Output Contract | Rejects malformed or invented fields automatically, so every saved answer matches the advisor's format |
| A **tool-calling agent** whose verdicts are built by code | Tests whether letting an LLM plan its own steps helps, without letting it write the verdict or invent gaps |
| An **answer cache** | API results vary between runs and cost money; replaying saved answers makes demos and reports repeatable for free |

### 1. Non-LLM baseline (September)

- **18 keyword rules** flag ambiguous wording in requirements.
- **TF-IDF retrieval** fitted on the 16 SRS-addressable clauses returns up to 3 candidate clauses per
  requirement, ranked by cosine similarity.
- **Evidence checks** for 7 provisions (SWE-034, 050, 052, 053, 157, 184, 210) return `Meets`,
  `Partial`, `Gap` or `REVIEW`.

Details, rules and limits: [docs/baseline.md](docs/baseline.md). Short notebook:
[TF_IDF_Baseline_Model.ipynb](notebooks/TF_IDF_Baseline_Model.ipynb).

### 2. Vector store and RAG (October)

- Each clause and note becomes a document tagged with SWE ID, clause ID, section and category.
- Documents are embedded with **Qwen3-Embedding-0.6B** (GPU when available, otherwise CPU, which is
  slower) and stored in an in-memory **ChromaDB** collection using cosine distance.
- `retrieve_unique_clauses()` returns the top-k different clauses, so a clause can't fill several
  places through its notes.
- The first LLM loop asked for `COMPLIANT` / `NON_COMPLIANT` verdicts. It was replaced by the
  Output Contract review below and removed from the notebook (see git history before `3e50cae`).

### 3. Output Contract v1 review (the non-agentic RAG baseline)

- Pydantic models (`SRSEvidence`, `NASAReference`, `QualityIssue`, `SWELink`, `RequirementReview`)
  match the advisor's contract, reject fields that aren't in it, and enforce its cross-field rules.
- Each requirement review sends the LLM the full SRS, the 5 most relevant NASA-HDBK-2203 §5.09
  passages (sections 1 and 3), and the six core NPR §4.1 clauses (SWE-050, 051, 184, 053, 054,
  055) ranked by relevance.
- Every answer is validated against `RequirementReview` and checked for grounding: citations must
  come from the passages sent (or the Handbook section one level above one), and SRS quotes must
  appear word for word in the SRS.
- A failed answer is retried up to 3 times; after that the requirement is marked "Not assessed"
  (`UNDETERMINED`) and the run continues.
- Fixed settings (OpenAI `gpt-4.1-mini-2025-04-14`, temperature 0, seed 42). Every LLM call is
  logged with the model fingerprint, tokens used and outcome.
- A full run saves all 54 reviews to `results/<run name>.jsonl` and can resume if interrupted. A
  comparison cell reports how many decisions change between two runs.

### 4. Tool-calling agent (November, #17 and #18)

- Three tools, each with strict Pydantic input and output schemas, called through `call_tool()`:
  - `retrieve_clause`: the requirement's text plus the ranked NPR clauses and Handbook passages
    (no LLM call).
  - `check_requirement`: runs the unchanged baseline review above, so the comparison with the
    baseline shows only what the agent adds.
  - `log_gap`: copies the quality issues from the validated review into the gap log. It takes no
    gap text from the agent.
- Tools take a requirement ID, not text, so the agent can't change or invent a requirement.
- An LLM planner (same model, temperature 0, seed 42) decides which tools to call, for up to 8 turns.
  Guards stop it from checking a different requirement or checking twice, and code finishes any step
  it skips.
- The `RequirementVerdict` is built by code from the validated review, never written by the agent.
- Architecture diagram and design decisions: [docs/agent_architecture.md](docs/agent_architecture.md).

### 5. API reliability and caching (#19)

- Every LLM request goes through `ReliableCachedClient`. It retries rate limits, timeouts, connection
  errors and server errors up to 6 times, waiting 2 s and doubling up to 60 s, and follows the API's
  `Retry-After` when given.
- Every answer is saved in `notebooks/results/llm_cache/`, named by a SHA-256 fingerprint of the
  exact request. `LLM_CACHE_MODE` controls it: `"use"` (default: replay saved answers), `"refresh"`
  (ask again and overwrite) or `"off"` (ask the API, don't touch the cache).
- The cache is committed, so the saved runs and reports can be replayed without new API calls.
- `api_usage_summary()` reports API calls, cache hits, retries, waiting time, latency and tokens.

### 6. Audit reports (#20)

- `build_audit_report()` turns the agent's verdicts into an `AuditReport` (metadata, summary,
  verdicts, cited clauses); `write_audit_report()` saves it as JSON and Markdown in
  `notebooks/results/reports/`.
- The Markdown report has summary counts (verdict, issue code, severity), one section per
  requirement, a gap list, and an appendix with the full text of every cited clause. Every verdict
  links to its clauses (e.g. `#npr-4-1-2`), and the writer checks that no link is broken.
- Verdicts use the Output Contract labels (`ACCEPTABLE`, `NEEDS_REVIEW`, `UNDETERMINED`,
  `NOT_ASSESSED`). They judge whether a requirement is clearly written and traceable, not whether
  the flight software complies.

### 7. Evaluation (#21)

- Scores three systems on the advisor's 7 answered requirement cases: the RAG baseline, the agent,
  and the non-LLM baseline (the September keyword rules).
- Metrics: precision, recall, accuracy and citation groundedness. Groundedness is measured
  automatically (citations come from the passages sent; quotes match the SRS word for word) and
  by the team, who mark a blind sheet saying whether each cited clause supports its finding.
- Both LLM systems run fresh with the cache off, so the agent can't replay the baseline's answers.
- Results are saved as `notebooks/results/issue21_v1_*` (records, citation sheet, table and chart).
  The team's marked citation sheet, from an earlier run, is
  `notebooks/results/issue21_earlier_run_citations_team_marked.csv`.

---

## 💻 **Code Highlights**

**Main notebook: [notebooks/Aerospace_1A.ipynb](notebooks/Aerospace_1A.ipynb)**

| Function / class | What it does |
|------------------|--------------|
| `retrieve()`, `retrieve_handbook()`, `retrieve_unique_clauses()` | Search the Chroma vector store for the NPR clauses and Handbook passages closest to a requirement |
| `RequirementReview` (and the other Pydantic models) | The advisor's Output Contract as code; an answer that doesn't fit is rejected |
| `review_requirement_safely()` | The RAG baseline: retrieve passages, ask the LLM, validate the answer, check its grounding, retry up to 3 times, otherwise mark it "Not assessed" |
| `find_grounding_problems()` | Checks that every citation comes from the passages sent and every SRS quote appears word for word |
| `ReliableCachedClient` | Wraps every LLM call with retries (rate limits, timeouts) and the answer cache; `api_usage_summary()` reports calls, cache hits and tokens |
| `retrieve_clause()`, `check_requirement()`, `log_gap()`, `call_tool()` | The agent's three tools and the dispatcher that validates every tool call's input and output |
| `run_agent()` | The agent loop: the LLM planner picks tools for up to 8 turns; code builds the final verdict |
| `build_audit_report()`, `write_audit_report()` | Turn verdicts into the JSON and Markdown audit reports and check that no clause link is broken |
| `score_system()`, `score_support()` | Score each system's labels against the advisor's answers (precision, recall, accuracy, groundedness) and the team's citation marks |
| `prepare_issue2_repository()`, `run_issue2_benchmark()` | Yichen's non-LLM benchmark run, which writes a full Output Contract `report.json` that passes the advisor's validator |

**Python package: [src/compliance_copilot/](src/compliance_copilot/)** (tested in [tests/](tests/))

| File | What it does |
|------|--------------|
| `data.py` | Loads and validates the inputs (SRS parsing, clause table checks, file hashes) |
| `baseline.py` | The keyword rules (`keyword_findings()`) and the evidence checks (`EvidenceBaseline`) |
| `retrieval.py` | `ClauseRetriever`: TF-IDF retrieval of candidate clauses |
| `pipeline.py` | `run_baseline()`: runs the whole non-LLM baseline and saves its outputs |
| `evaluation.py` | Validates a labelled benchmark and scores predictions and retrieval against it |
| `vector_store.py` | `VectorStore`: the same Chroma search as the notebook, as a reusable class |

**Scripts:** [scripts/run_baseline.py](scripts/run_baseline.py) runs the non-LLM baseline from the
command line; [scripts/import_clauses.py](scripts/import_clauses.py) imports the clause export.

---

## 📈 **Results & Key Findings**

**Baseline pipeline** (Starhawk SRS, `top_k=3`):

- 54 requirements × 16 clauses → 64 candidate pairs; 17 requirements have no lexical match.
- Keyword rules flag 17 requirements.
- Document checks: 4 gaps, 3 partial-evidence results, 9 reviews.

These are pipeline counts, not accuracy. TF-IDF misses related words (for example,
`authenticate` vs. `authentication`) and abstract NASA wording.

**Vector store:** all 144 documents, metadata and embeddings verified; similarity scores match an
independent cosine calculation, and repeated queries return identical results.

**Output Contract review (non-agentic RAG baseline, 2026-11-28):** on the advisor's 7 calibration
requirement cases, precision 100% (5 of 5) and recall 83% (5 of 6); 87–91% of answers had all
citations grounded; across two runs the verdict was the same for all 52 requirements assessed in
both. Only 7 cases have answers, so these are a first indication. Details, failure cases and recommendations:
[docs/rag_baseline_results.md](docs/rag_baseline_results.md).

**Non-LLM baseline on the same 7 cases:** the keyword rules also score precision 100% (5 of 5),
recall 83% (5 of 6) and accuracy 86% (6 of 7), but they miss a different requirement: REQ-035,
whose problem uses no listed phrase. The RAG baseline and the agent instead miss REQ-043 ("whenever
possible"), which they marked ACCEPTABLE.
The phrase list was written for this SRS, so the rules would likely miss more on a new document.

**Caching (#19):** running the agent on 5 demo requirements took 25 API calls and 84.2 s; replaying
it from the cache took 0 API calls and 1.7 s, with identical verdicts. Without the cache, repeated
runs gave different gap and citation counts despite temperature 0 and a fixed seed.

**Full audit report (#20, 2026-12-01):** all 54 requirements: 36 ACCEPTABLE, 17 NEEDS_REVIEW and
1 NOT_ASSESSED (REQ-030). 39 gaps: 38 quality issues (most often `UNDEFINED_TERM` and
`ALLOCATION_UNCLEAR`, 9 each), 28 of them needing stakeholder input, plus REQ-030. All 1,724
clause links resolve. See [audit_report_full.md](notebooks/results/reports/audit_report_full.md)
and the 5-requirement [demo report](notebooks/results/reports/audit_report_demo.md).

**Baseline vs. agent vs. non-LLM baseline (#21, 2026-12-09):** on the 7 answered cases, all three
systems score precision 100% (5 of 5), recall 83% (5 of 6) and accuracy 86% (6 of 7). Automatic
groundedness: baseline 100% (7 of 7 answers), agent 88% (7 of 8), phrase screen 100% (5 of 5, true
by construction). The agent used 34 LLM requests and 116,861 prompt tokens, against the baseline's
7 and 44,736, for the same accuracy. See the
[table](notebooks/results/issue21_v1_comparison.csv) and
[chart](notebooks/results/issue21_v1_comparison.png).

![Bar chart comparing the RAG baseline, agent and non-LLM phrase screen on precision, recall, accuracy and automatic groundedness](notebooks/results/issue21_v1_comparison.png)

**Team-checked citations:** two team members marked all 33 citations from an earlier evaluation
run: 23 YES, 10 PARTLY and 0 NO. All 10 phrase-screen citations were YES; of the 23 LLM
citations, 13 were YES and 10 PARTLY. That run's key wasn't kept, so the baseline and agent can't
be separated, and the committed run's LLM findings differ (it ran with the cache off), so its
table shows "not marked yet". On 10 rows marked by both team members, they agreed on 6.

---

## 💬 **Discussion and Reflection**

**What worked**

- **Grounding checks in code.** Because every answer had to cite passages it was actually sent and
  quote the SRS word for word, invented citations were caught and retried instead of reaching the
  report. In the team's check, none of the 33 citations was judged unsupported.
- **A simple baseline.** The keyword rules matched the LLM systems' precision, recall and accuracy
  on the answered cases, for free and with the same answer every run. Vague wording is the most
  common problem in this SRS (see Data Exploration), and that is exactly what keywords catch.
- **The cache.** It turned slow, costly runs that changed every time into instant, identical
  replays, which made the demo and the reports dependable.

**What didn't work, and why**

- **The agent added cost, not accuracy.** It scored the same as the RAG baseline with about 5× the
  LLM requests and 2.6× the prompt tokens. That is expected from its design: its
  `check_requirement` tool runs the same baseline review, so the agent can only change which steps
  run, not the judgement itself.
- **Each approach has a blind spot.** The keyword rules miss REQ-035, whose problem (how "always"
  interacts with safety inhibits) uses no listed phrase. The LLM systems miss REQ-043, reading
  "whenever possible" as acceptable. Flagging a requirement when *either* system flags it would
  catch all 6, but that combination wasn't tested separately.
- **The LLM isn't fully repeatable.** Even at temperature 0 with a fixed seed, repeated runs gave
  different gap and citation counts, so a fair comparison needs fresh runs with the cache off.
- **Too few labelled cases.** With 7 scorable cases, one case moves a score by about 15 points, so
  the three systems can't be told apart with confidence.

**Challenges and lessons**

- The advisor's Data Card (benchmark and Output Contract) arrived midway through the project, so we
  built the evaluation in parallel and aligned it when it landed.
- API rate limits and Colab session limits made repeated runs slow; this is what led to the retries
  and the cache.
- Results files must be saved together with the run that made them. The team's citation marks
  couldn't be split by system because that run's key file wasn't kept.
- More complex isn't automatically better, and one metric isn't enough: precision, recall,
  accuracy and groundedness each showed something the others missed.

---

## 👩🏽‍💻 **Setup and Installation**

### Baseline (local, no API key)

Requires Python 3.9+.

```sh
git clone https://github.com/Break-Through-Tech/Aerospace-1A-compliance-copilot.git
cd Aerospace-1A-compliance-copilot
python -m pip install -r requirements-dev.txt   # includes PyTorch for the vector search: a large download
python scripts/run_baseline.py        # writes results to output/baseline/
python -m pytest -q                   # runs the test suite
```

To evaluate against a labeled benchmark CSV:

```sh
python scripts/run_baseline.py --benchmark data/benchmark.csv --split test
```

### Main notebook (Google Colab)

1. Open [notebooks/Aerospace_1A.ipynb](notebooks/Aerospace_1A.ipynb) in Colab.
2. Set **Runtime → Change runtime type → T4 GPU** (recommended: the embedding model also runs on a CPU,
   but much more slowly).
3. Add your OpenAI API key as a Colab secret named `OPENAI_API_KEY`. To use Groq instead, set
   `LLM_PROVIDER = "groq"` in the API client cell and add a `GROQ_API_KEY` secret.
4. Run all cells in order. The September cells extract clauses; the October cells build the vector
   store and run the RAG pipeline; the November cells build the agent, the cache and the reports;
   the December cells run the evaluation.

**Step-by-step guide:** [docs/colab_run_guide.md](docs/colab_run_guide.md) lists everything you
have to do by hand: the API key, the file upload, copying in the saved results and cache, which
names to change, when to switch `LLM_CACHE_MODE`, downloading results and marking the citation sheet.

A full run over all 54 requirements takes about 6 minutes with OpenAI. The free Groq tier's
tokens-per-minute limit is too small for these prompts.

**API cost and the cache.** With the default `LLM_CACHE_MODE = "use"`, requests already in
`notebooks/results/llm_cache/` are replayed for free. Uncached work costs API calls: about 250 for
the full 54-requirement report, and about 45 for the evaluation (#21), which always runs with the
cache off. To measure run-to-run variation (comparing two runs), set `LLM_CACHE_MODE = "off"` first;
otherwise the second run replays the first and matches it by construction.

### Repository layout

```
├── Data Card/             Advisor benchmark, Output Contract v1 schema, sample report, validator
├── data/                  Starhawk SRS, team observations, processed clause export
├── docs/                  baseline.md (non-LLM baseline), rag_baseline_results.md (RAG results),
│                          agent_architecture.md (agent tools and design), colab_run_guide.md (how to run the notebook)
├── notebooks/             Main notebook, TF-IDF baseline notebook, NPR 7150.2D PDF
│   └── results/           Saved runs and evaluations, llm_cache/ (saved LLM answers), reports/ (audit reports)
├── scripts/               run_baseline.py, import_clauses.py
├── src/compliance_copilot/  Baseline package (data, retrieval, pipeline, evaluation) and vector_store (Chroma search)
└── tests/                 pytest suite
```

---

## 🚀 **Next Steps**

- Mark the citation sheet for the committed #21 run, so team-checked support can be compared
  between the baseline and the agent.
- Error analysis (#22).
- Fix the grounding failures and define the issue codes in the prompt, then re-run and re-measure
  (see [docs/rag_baseline_results.md](docs/rag_baseline_results.md)).
- Ask the advisor to score the 26 holdout cases.
- Have the LLM pipeline write an Output Contract `report.json` too (#25 was closed using the
  non-LLM benchmark report, which passes `validate_report.py`).
- Stretch goals: a LangGraph multi-agent version, or applying the approach to another standard.

---

## 📝 **License**

No open-source license has been granted, so all rights are reserved by the authors by default.
Using or redistributing this code requires permission from the team and the Challenge Advisors.
NPR 7150.2D and NASA-HDBK-2203 are public NASA documents, and the Starhawk SRS and Data Card were
provided by the Challenge Advisors for this project.

---

## 📄 **References**

- NASA, [NPR 7150.2D: NASA Software Engineering Requirements](https://nodis3.gsfc.nasa.gov/npg_img/N_PR_7150_002D_/N_PR_7150_002D_.pdf)
- NASA, [NASA-HDBK-2203 §5.09: SRS – Software Requirements Specification](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification)
- [ChromaDB](https://docs.trychroma.com/), [Pydantic](https://docs.pydantic.dev/), [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B), [OpenAI API](https://platform.openai.com/docs), [Groq](https://console.groq.com/docs)

---

## 🙏 **Acknowledgements**

Thank you to our Challenge Advisor Mark Thiessen, our AI Studio Coach Sai Duddu, and the Break Through Tech AI
Studio team for their guidance and support.
