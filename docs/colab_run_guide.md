# Running the notebook in Google Colab: a step-by-step guide

This guide is for anyone who wants to run [`notebooks/Aerospace_1A.ipynb`](../notebooks/Aerospace_1A.ipynb)
from start to finish in Google Colab. You don't need to understand the code. Most cells only need
**Run**. This guide lists every place where you have to do something yourself: add a key, upload a
file, change a name, switch a setting, or download results.

The notebook has no cell numbers in Colab, so this guide finds cells by their **headings**. The
headings are shown in bold, exactly as they appear in the notebook. (The number in brackets, such as
[cell 99], counts cells from the top starting at 0, for anyone reading the file outside Colab.)

---

## 1. Quick summary

| You need | Why |
|---|---|
| A Google account | To use Colab |
| An **OpenAI API key** with some credit | The review and the agent call OpenAI's `gpt-4.1-mini` model |
| The file `Starhawk Mission Computer SRS.md` on your computer | The notebook asks you to upload it |
| About **45–60 minutes** | Most of it is waiting for the AI; see the time and cost table in section 8 |

**The one setting to understand is `LLM_CACHE_MODE`** (section 4). It decides whether the notebook
asks the AI again (costs money and gives slightly different answers) or reuses answers that were
saved earlier (free and repeatable).

---

## 2. Before you start

### 2.1 Get the SRS file

Download `Starhawk Mission Computer SRS.md` from the repository's
[`data/`](../data/) folder. Click the file, then the **Download raw file** button.

Don't edit or rename it. The issue #2 cells check the file's fingerprint (hash) and stop with an
error if even one character differs.

### 2.2 Open the notebook in Colab

1. Go to [colab.research.google.com](https://colab.research.google.com) → **File → Open notebook → GitHub**.
2. Paste `https://github.com/Break-Through-Tech/Aerospace-1A-compliance-copilot` and choose
   `notebooks/Aerospace_1A.ipynb`.
3. **File → Save a copy in Drive**, so your changes (for example, a new run name) are kept.

### 2.3 Turn on the GPU

**Runtime → Change runtime type → T4 GPU → Save.**

Without a GPU the notebook still works, but building the search index takes much longer, and the
"rebuild check" in **Checking that search results are repeatable (issue #24)** is skipped.

### 2.4 Add your API key as a Colab secret

1. Click the **key icon** (🔑, "Secrets") in Colab's left sidebar.
2. **Add new secret**. Name: `OPENAI_API_KEY` (exactly this). Value: your key, which starts with `sk-`.
3. Switch on **Notebook access** for it.

Never paste the key into a cell: the notebook is shared, and a key in a cell gets saved with it.

> **Groq instead of OpenAI?** It's possible (add a `GROQ_API_KEY` secret and set
> `LLM_PROVIDER = "groq"`; see section 3), but **not recommended**: the free Groq tier's
> tokens-per-minute limit is too small for these prompts, and the saved answers in the cache are for
> the OpenAI model, so none of them would be reused.

### 2.5 Bring in the saved results and answers (recommended)

Opening the notebook from GitHub gives Colab **only the notebook**, not the repository's
`notebooks/results/` folder. That folder holds the saved runs, the reports and **the LLM cache**
(hundreds of saved AI answers). Without it:

- every AI request is paid for again, including the 25 demo requests and the full report;
- the cells that compare against saved runs (for example the "reference" row in the evaluation)
  can't find them unless you make those runs yourself.

To copy them in, add a new code cell **at the very top** of the notebook (**+ Code**) and run it
once per session:

```python
# Copy the repository's saved results and LLM cache into this Colab session (existing files are kept)
!git clone --depth 1 -q https://github.com/Break-Through-Tech/Aerospace-1A-compliance-copilot.git /content/repo
!cp -rn /content/repo/notebooks/results /content/
!ls /content/results
```

You should see `llm_cache`, `reports`, `issue2_baseline` and several `rag_baseline_v1...` files.

> **Important:** with the saved results in place, some cells will stop with
> **`FileExistsError: ... already exists`**. That's on purpose: they refuse to overwrite a saved run.
> Section 5 says what to do at each one.

---

## 3. Settings you may need to change

Each one is a line near the top of a cell. Change the text in quotes, then run that cell.

| Setting | Where (heading) | Default | When to change it |
|---|---|---|---|
| `LLM_PROVIDER` | The API client cell (the one with `read_secret`) under **Implementing Pydantic Output Schema; Enforcing Structured Verdicts and Citations** [cell 73] | `"openai"` | Only to use Groq (not recommended) |
| `LLM_CACHE_MODE` | **Reliable, cached LLM calls (issue #19)** [cell 75] | `"use"` | See section 4 |
| `UPDATE_EXPECTED` | **Checking that search results are repeatable (issue #24)** [cell 87] | `False` | **Leave it `False`.** `True` overwrites the saved search results; only for a deliberate change to the documents or model. |
| `ISSUE2_CLAUSE_SCOPE` | **Baseline Model — issue #2**, *1. Runtime and configuration* [cell 41] | `"srs_addressable"` | **Leave it.** The evaluation (section 5.5) reads the `srs_addressable` results. |
| `RUN_NAME` | **Running the review on all 54 requirements and saving the run** [cell 99] | `"rag_baseline_v1"` | To save a **new** run without overwriting an old one, e.g. `"rag_baseline_v2"` |
| `RUN_A`, `RUN_B` | **Comparing two runs: how many answers changed?** [cell 101] | `v1`, `v1_rerun` | Set them to the two run names you want to compare |
| `EVAL_RUN_NAME` | **Evaluating a saved run against the advisor's answers** [cell 103] | `"rag_baseline_v1"` | Set it to the run you want to score |
| `EVAL_TAG` | **Running both systems on the 7 calibration requirements** [cell 154] | `"issue21_v1"` | When `issue21_v1` files already exist, e.g. `"issue21_v2"` |

Names you shouldn't change unless you know why: `REVIEW_MODEL`, `REVIEW_TEMPERATURE`, `REVIEW_SEED`
(they keep runs comparable), and the requirement ID lists (`DEMO_REQUIREMENT_IDS`,
`AGENT_SAMPLE_IDS`), which were chosen from the advisor's Data Card.

---

## 4. `LLM_CACHE_MODE`: use, refresh or off

Every answer the AI gives is saved in `results/llm_cache/`, named after the exact question that was
asked. `LLM_CACHE_MODE` says what to do with those saved answers:

| Mode | What happens | Costs money? | Use it when |
|---|---|---|---|
| `"use"` (default) | A question asked before is answered from the saved file. A new question goes to the AI, and its answer is saved. | Only for new questions | Almost always: demos, reports, re-running after a disconnect |
| `"off"` | Every question goes to the AI. Nothing is read from or saved to the cache. | Yes, every request | **Measuring how much answers vary**, e.g. making two runs to compare (section 5.3) |
| `"refresh"` | Every question goes to the AI, and the new answer **replaces** the saved one. | Yes, every request | Only when you deliberately want to replace the saved answers |

**How to change it:** add a new code cell just before the cell you're about to run, containing for
example:

```python
LLM_CACHE_MODE = "off"
```

Run it, run your cell, then set it back with `LLM_CACHE_MODE = "use"`. (Or edit the line in
**Reliable, cached LLM calls (issue #19)** and re-run that cell.)

**The rule to remember:** if two runs are meant to show whether the AI gives the same answer twice,
**both** must be made with `"off"`. Otherwise the second run just replays the first, and the
comparison shows a fake 100% match.

Two cells change the mode by themselves and put it back afterwards, so you don't need to:
**Before and after: running the agent twice** (uses `"refresh"`, then `"use"`) and **Running both
systems on the 7 calibration requirements** (uses `"off"`).

---

## 5. Section by section

Run the cells **in order, from the top**. Most cells use variables from earlier cells, so skipping
one causes `NameError` or `RuntimeError: Run the earlier notebook cells first` further down.
**Runtime → Run all** works, but it stops at the file upload (section 5.1) and at any cell that
refuses to overwrite (see below), so it's easier to run section by section.

### 5.1 September milestones (clauses and the keyword baseline)

| Heading | What you do |
|---|---|
| **Importing the necessary packages…** | Nothing. Installs a library. |
| **Loading the required datasets and documents…** | Nothing. Downloads the NPR 7150.2D PDF from NASA. If it fails, NASA's site is down; try again later. |
| The cell with `files.upload()`, a few cells below **Cleaning up page-break leftovers and rebuilding Table 1** [cell 34] | **A "Choose Files" button appears under the cell. Upload `Starhawk Mission Computer SRS.md`** (section 2.1). The cell waits until you do. |
| The cell that saves `baseline_results.csv` [cell 38] | Your browser downloads `baseline_results.csv`. If it asks, **allow downloads** for colab.research.google.com. |

### 5.2 Issue #2: non-LLM baseline

| Heading | What you do |
|---|---|
| **Baseline Model — issue #2, first two tasks** and its 7 numbered parts | Nothing; leave `ISSUE2_CLAUSE_SCOPE = "srs_addressable"`. Part 2 stops with an error if the PDF or SRS differs from the reviewed copy; re-download the PDF cell, or upload the unedited SRS. Part 7 saves `results/issue2_baseline/srs_addressable/`, which the evaluation needs later. |

### 5.3 October milestones (search and the RAG review)

| Heading | What you do |
|---|---|
| **Vector Store with ChromaDB** and the cells under it | Nothing. Downloads the embedding model (about 1 GB) and builds the search index. A few minutes on a GPU. |
| The API client cell with `LLM_PROVIDER` [cell 73] | Nothing, if you added `OPENAI_API_KEY` (section 2.4). A `SecretNotFoundError` / `NotebookAccessError`, or a later **401** error, means the key is missing, misspelled, not allowed **Notebook access**, or out of credit. |
| **Reliable, cached LLM calls (issue #19)** | Nothing. It sets `LLM_CACHE_MODE = "use"` and creates `results/llm_cache/`. |
| **Checking that search results are repeatable (issue #24)** | Nothing. Leave `UPDATE_EXPECTED = False`. It should report no **CHANGED** results; "near-tie swaps" are fine. |
| **Review one requirement** → **Checking the 5 demo requirements against the Output Contract** | Nothing. A handful of AI calls. |
| **Running the review on all 54 requirements and saving the run** [cell 99] | **Decide:** <br>• You copied in the saved results (2.5) and just want to carry on: the cell stops with `FileExistsError` because `rag_baseline_v1` exists. **That's fine; skip it and continue.** <br>• You want a new run: set `RUN_NAME` to a new name (e.g. `"rag_baseline_v2"`). About 54–60 AI calls, about 6 minutes. <br>• You want two runs to **compare**: set `LLM_CACHE_MODE = "off"` first, run with one name (e.g. `"rag_baseline_v2"`), change `RUN_NAME` (e.g. `"rag_baseline_v2_rerun"`) and run again, then set the mode back to `"use"`. <br>If the run stops partway (disconnect, rate limits), just run the cell again: it continues where it stopped. |
| **Comparing two runs: how many answers changed?** [cell 101] | Set `RUN_A` and `RUN_B` to the two run names. No AI calls. |
| **Evaluating a saved run against the advisor's answers** [cell 103] | Set `EVAL_RUN_NAME` to the run to score. No AI calls. |

### 5.4 November milestones (agent, cache, reports)

| Heading | What you do |
|---|---|
| **Agent Architecture & Tools (issue #17)** → **Testing each tool on its own** | Nothing. 1–3 AI calls. |
| **Tool-Calling Agent (issue #18)** → **Testing that agent mistakes are handled** | Nothing. A scripted stand-in plays the agent, but the review inside still asks the real AI (a few calls). |
| **End-to-end test on the 5 demo requirements** | Nothing. About 20–35 AI calls, a few minutes. Ends with "All issue #18 end-to-end checks passed". |
| **API Reliability and Caching (issue #19)** → **Testing retries and the cache** | Nothing. No real AI calls. |
| **Before and after: running the agent twice** | Nothing, but know that it **replaces** the 5 demo requirements' saved answers (it runs in `"refresh"` mode first, about 25 AI calls), then replays them for free. It ends with a before/after table. |
| **Sample report: the 5 demo requirements** | Nothing. Replays from the cache (just filled by the cell above), so few or no AI calls. Saves `results/reports/audit_report_demo.json` and `.md`. |
| **Sample report: all 54 requirements** | Nothing, but it's the **expensive** one: about 250 AI requests and about 15 minutes when nothing is cached. If it stops partway, **run it again**: what was done replays from the cache for free. Saves `results/reports/audit_report_full.json` and `.md`. |

### 5.5 December milestones (evaluation, issue #21)

| Heading | What you do |
|---|---|
| **The benchmark: format and coverage** → **Testing the scoring without the API** | Nothing. No AI calls. The test ends with "Scoring checks passed". |
| **Running both systems on the 7 calibration requirements** [cell 154] | Nothing the first time: about 45 AI calls, a few minutes, always with the cache off (it sets that itself). If it stops with `FileExistsError`, that evaluation was already saved: **set `EVAL_TAG` to a new name** (e.g. `"issue21_v2"`) to make a new one, or skip it to reuse the saved one. Keep the same `EVAL_TAG` in all the cells below. |
| **Adding the non-LLM baseline (issue #2 phrase screen)** | Nothing. Needs the issue #2 results (section 5.2). `FileNotFoundError` means the issue #2 cells weren't run in this session and the saved results weren't copied in (2.5). |
| **The citation sheet for the team to mark** | **Download `results/<EVAL_TAG>_citation_sheet.csv`** (section 6) and give it to the team to mark (section 7). |
| **Comparison table** and **Comparison chart** | Nothing. Run them once now ("not marked yet"), and **again after** the marked sheet is uploaded. The chart is saved as `results/<EVAL_TAG>_comparison.png`. |

---

## 6. Download your results before you close Colab

**Everything the notebook saves lives in the Colab session, not in GitHub or Drive.** When the
session ends (you close it, it's idle for a while, or **Runtime → Disconnect and delete runtime**),
the files are gone. Download them first.

**The simplest way: zip the whole `results` folder.** Add a code cell at the end and run:

```python
import shutil                       # zips folders
from google.colab import files      # sends a file to your browser

zip_path = shutil.make_archive("results", "zip", root_dir=".", base_dir="results")  # results.zip, with everything inside results/
files.download(zip_path)            # your browser downloads results.zip
```

Then, in your copy of the repository on your computer:

1. Unzip `results.zip` **into `notebooks/`**, so its contents land in `notebooks/results/`.
2. If asked about existing files, choose **Replace**. A same-named cache file holds the answer to
   the same question.
3. **Don't delete** anything in `notebooks/results/llm_cache/` that isn't in the zip. Extra saved
   answers do no harm, and losing them means paying for those requests again.
4. Run `git status` to check what changed, then commit. Include the new `llm_cache` files, so the
   next person can replay your run for free.

Single files can also be downloaded from Colab's **Files** panel (📁 in the left sidebar): right-click a
file → **Download**.

---

## 7. Marking the citation sheet (team task)

The evaluation measures whether each cited NASA clause really supports the finding it is attached to.
Code can't judge that, so people do.

1. Open `<EVAL_TAG>_citation_sheet.csv` in Google Sheets or Excel. **Don't open
   `<EVAL_TAG>_citation_key.csv`**: it says which system wrote each row, and the marking is meant
   to be blind.
2. For each row, read the finding and the clause text, and fill in the `supports` column with one of:
   - **YES**: the clause backs up this finding.
   - **PARTLY**: it's related but doesn't clearly back it up.
   - **NO**: it doesn't back it up.

   Put your name in `marked_by`, and anything useful in `notes`. Rows can be split between people;
   a blank `supports` just counts as "not marked yet". Anything other than YES / PARTLY / NO is
   refused when the sheet is scored.
3. Save it as **CSV** with the name `<EVAL_TAG>_citation_sheet_marked.csv` (for example
   `issue21_v1_citation_sheet_marked.csv`).
4. In Colab, upload it to the `results` folder (Files panel 📁 → right-click `results` → **Upload**),
   then re-run **Comparison table** and **Comparison chart**. If the Colab session has ended, copy
   the saved results back in first (section 2.5), then run the notebook down to those cells.

---

## 8. Time and cost at a glance

Approximate, for one full run from the top with nothing cached. With the saved cache copied in
(section 2.5), most of these drop to zero.

| Part | AI requests | Time |
|---|---|---|
| September and issue #2 cells | 0 | a few minutes |
| Building the search index | 0 | a few minutes on a GPU |
| Review checks and the 5 demo requirements | about 10 | 1–2 minutes |
| All 54 requirements (one run) | about 55–60 | about 6 minutes |
| Agent tests and the 5-requirement end-to-end test | about 25–35 | a few minutes |
| Cache before/after (`"refresh"`) | about 25 | a few minutes |
| Full 54-requirement audit report | about 250 | about 15 minutes |
| Evaluation (#21) | about 45 | a few minutes |

---

## 9. When something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `FileExistsError: ... already exists` | The cell refuses to overwrite a saved run or evaluation. | Skip the cell to reuse the saved one, or give it a new name (`RUN_NAME` or `EVAL_TAG`). |
| `FileNotFoundError: ... not found. Run ... first` | An earlier step's file is missing. | Run the cell the message names, or copy in the saved results (2.5). |
| `NameError: name '...' is not defined` or `Run the earlier notebook cells first` | A cell above wasn't run in this session. | Run the notebook from the top (after a restart everything must be run again). |
| `Upstream ... differs from the reviewed snapshot` | The PDF or SRS isn't the expected file. | Re-run the PDF download cell; upload the unedited SRS from `data/`. |
| `SecretNotFoundError`, `NotebookAccessError`, or **401** / "invalid API key" | The API key is missing or wrong. | Check section 2.4: exact name `OPENAI_API_KEY`, Notebook access on, key has credit. |
| Long pauses, or "rate limit" messages | The API is asking the notebook to slow down. | Wait. The notebook retries by itself (up to 6 tries per request, waiting up to 60 s). |
| **429 insufficient_quota** | Your OpenAI account is out of credit. | Add credit, then re-run the cell. The 54-requirement run and the full report continue where they stopped. |
| Colab disconnects, or "You cannot currently connect to a GPU" | Free Colab limits. | Reconnect (or wait and try later), run from the top, and re-run the interrupted cell: finished work replays from the cache. Download results often (section 6). |
| Everything is very slow | No GPU. | Section 2.3. |
| `AssertionError` in **Before and after: running the agent twice** | The replayed run made API calls. | Re-run that cell on its own; if it fails again, report it with the printed output. |
