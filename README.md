# Is the AI Doctor Lying? Counterfactual Tests of LLM Explanations in Hospital Readmission Prediction

High-Risk Project — AI in Health Care (UT Austin MSDSO).

We ask a local LLM (Qwen 2.5 via Ollama) to predict 30-day hospital readmission for diabetic patients
(UCI *Diabetes 130-US Hospitals*, 1999–2008) and to explain its prediction. We then test whether those
explanations are **faithful**: changing the factor the LLM says matters most should change its prediction more
than changing a factor it did not mention. XGBoost + SHAP serve as the referee, and a counterfactual sex/race flip
probes fairness.

## How to run (Windows, VS Code)
1. Install [Ollama](https://ollama.com) and pull the model: `ollama pull qwen2.5:14b`
2. `pip install -r requirements.txt` (inside your environment)
3. Open `readmission_llm_faithfulness.ipynb` in VS Code and **Run All**.
   The dataset downloads automatically into `data/`. If the download fails, get `diabetic_data.csv` from
   https://archive.ics.uci.edu/dataset/296 and place it in `data/`.
4. Outputs: figures in `figures/` (PNG for slides, PDF for LaTeX) and tables in `outputs/`.

All LLM responses (≈2,100 calls, temperature 0, fixed seed) are stored in `outputs/llm_cache.jsonl`, keyed by model
and exact prompt. With the cache present, the notebook reproduces every number and figure without querying the model.

Hardware used: AMD Radeon RX 7900 XTX (24 GB), Ryzen 7 5800X3D, 32 GB RAM, Windows; `qwen2.5:14b` via Ollama (~6 s per call).

## Research questions
- **RQ1** How well does a local LLM predict readmission (zero-shot, few-shot, SHAP-guided) vs. XGBoost / logistic regression?
- **RQ2** Are the LLM's stated reasons faithful under counterfactual edits (cited factor vs. SHAP-top factor vs. random control)?
- **RQ3** Do the factors the LLM cites agree with SHAP feature importance?
- **RQ4** Does flipping only sex or race change the LLM's risk estimate?

## Repository structure
```
readmission_llm_faithfulness.ipynb   # full pipeline (executed, with outputs)
outputs/                             # result tables, summary.json, case studies, llm_cache.jsonl
figures/                             # all figures (PNG for slides, PDF for LaTeX)
report/                              # ACM-format report (PDF) and LaTeX source
requirements.txt
```
The raw dataset is not redistributed here; the notebook downloads it from UCI into `data/`.

## AI use
An AI assistant was used as a brainstorming, coding and drafting aid. All experiments were run locally by the author, who reviewed the code, results and text and is responsible for the analysis.

