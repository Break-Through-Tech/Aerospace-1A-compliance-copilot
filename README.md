# Compliance Copilot: Auditing Software Requirements Against Engineering Standards

An AI-assisted first-pass auditor that checks a Software Requirements Specification (SRS) against
NASA's software engineering standard, **NPR 7150.2D**, and produces structured, cited findings that
an engineer can verify.

Built by Team Aerospace 1A for the Break Through Tech AI Studio, Fall 2026.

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

- Extracted and cleaned **100 SWE requirement clauses** (Sections 3.1–5.5) from the NPR 7150.2D PDF,
  joined them with Appendix C applicability data, and identified **16 clauses an SRS can address**.
- Built a **non-LLM baseline** (keyword rules + TF-IDF retrieval + explicit evidence checks) as
  reusable, tested Python code in [`src/compliance_copilot/`](src/compliance_copilot/).
- Built a **ChromaDB vector store** of 144 documents (100 clause bodies + 44 notes) embedded with
  Qwen3-Embedding-0.6B, with tests that check storage, cosine similarity and repeatable retrieval.
- Built a **RAG pipeline** that retrieves NASA clauses for each requirement and asks an LLM
  (OpenAI `gpt-4.1-mini`) for a review, validated with **Pydantic schemas** and a grounding check
  on every citation and SRS quote.
- Implemented the advisor's **Output Contract v1** as Pydantic models and checked them against the
  Data Card's sample report.
- Built a **tool-calling agent** with three tools (`retrieve_clause`, `check_requirement`,
  `log_gap`); its verdicts are built by code from validated reviews, so every verdict cites the
  clauses it was checked against.
- Added **retries and an LLM answer cache**: a 5-requirement agent demo went from 25 API calls in
  84 s to 0 calls in 2 s when replayed, with identical verdicts.
- Generated **JSON and Markdown audit reports** for all 54 requirements, where every verdict links
  to the full text of the clauses it is based on.
- Added an **evaluation** of the RAG baseline, the agent and the non-LLM baseline on the advisor's
  calibration cases (precision, recall, accuracy, citation groundedness).

---

## 🏗️ **Project Overview**

In safety-critical software (space missions, medical devices, financial systems), every requirement
must be reviewed clause by clause against a compliance standard before code is written. That review
depends on a small group of senior experts and takes weeks. Compliance Copilot aims to produce a
fast, structured first-pass report that any engineer can inspect.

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
| December | Baseline vs. agent evaluation (#21), error analysis (#22), documentation (#23), stretch goals | 🔄 In progress: evaluation (#21) and documentation (#23) done; error analysis (#22) and stretch goals remaining |

---

## 📊 **Data**

| Source | Location | Use |
|--------|----------|-----|
| NASA NPR 7150.2D (PDF) | [notebooks/N_PR_7150_002D_.pdf](notebooks/N_PR_7150_002D_.pdf) | The compliance standard (answer key) |
| NASA-HDBK-2203 §5.09 (SRS guidance) | [data/NASA-HDBK-2203_5.09_SRS.html](data/NASA-HDBK-2203_5.09_SRS.html), a snapshot saved on 2026-11-21 from [swehb.nasa.gov](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification) | Reference guidance for requirement quality |
| Starhawk Mission Computer SRS | [data/Starhawk Mission Computer SRS.md](data/Starhawk%20Mission%20Computer%20SRS.md) | Synthetic SRS to audit (54 numbered requirements, `SFMC-REQ-xxx`) |
| SRS-addressable clauses | [data/processed/](data/processed/) | 16 clauses exported from the notebook (incl. SWE-054/055 for the Data Card's core scope), with a hash manifest |
| Advisor Data Card | [Data Card/](Data%20Card/) | 37 benchmark cases (11 calibration with labels, 26 holdout), Output Contract v1 schema, sample report and validator |

**Preparation steps** (in [Aerospace_1A.ipynb](notebooks/Aerospace_1A.ipynb)):

- Extract clauses with `pdfplumber` and regex, then join Appendix C attributes (applicability by
  software class).
- Tag each clause with a functional category and the action verbs it requires.
- Run QA checks: find clauses that swallowed the next clause (2+ SWE tags), compare body and
  Appendix C counts, and split merged clauses back into separate rows.
- Mark which clauses an SRS can provide evidence for (`direct` / `partial`).

Team observations on the SRS are in [data/initial_srs_observations.md](data/initial_srs_observations.md).

---

## 🧠 **Model Development**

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
both. Only 7
cases have answers, so these are a first indication. Details, failure cases and recommendations:
[docs/rag_baseline_results.md](docs/rag_baseline_results.md).

**Non-LLM baseline on the same 7 cases:** the keyword rules also score precision 100% (5 of 5),
recall 83% (5 of 6) and accuracy 86% (6 of 7), but they miss a different requirement: REQ-035,
whose problem uses no listed phrase. The RAG baseline instead misses REQ-043 ("whenever possible").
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

To be decided, pending Challenge Advisor approval.

---

## 📄 **References**

- NASA, [NPR 7150.2D: NASA Software Engineering Requirements](https://nodis3.gsfc.nasa.gov/npg_img/N_PR_7150_002D_/N_PR_7150_002D_.pdf)
- NASA, [NASA-HDBK-2203 §5.09: SRS – Software Requirements Specification](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification)
- [ChromaDB](https://docs.trychroma.com/), [Pydantic](https://docs.pydantic.dev/), [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B), [OpenAI API](https://platform.openai.com/docs), [Groq](https://console.groq.com/docs)

---

## 🙏 **Acknowledgements**

Thank you to our Challenge Advisor Mark Thiessen, our AI Studio Coach Sai Duddu, and the Break Through Tech AI
Studio team for their guidance and support.
