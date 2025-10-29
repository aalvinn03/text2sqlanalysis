# Agentic LLMs for Text-to-SQL (text2sqlanalysis)

A research project evaluating whether an **agentic, multi-step LLM workflow** improves **Text2SQL** performance compared to a traditional **single-pass** LLM approach. Instead of generating a SQL query once, our agentic method iteratively **generates, verifies, executes, and refines** SQL queries, similar to how a human engineer debugs query errors.

> **TL;DR:** The agentic workflow substantially boosts **execution accuracy** on the Spider benchmark compared to single-pass generation.

---

## ✨ Key Findings

| Evaluation Metric        | Agentic Approach | Single-Pass LLM |
|-------------------------|-----------------|-----------------|
| **Execution Accuracy**  | **61%**         | 41%             |
| **Exact Match Accuracy**| 25%             | 26%             |

While the exact-match rates are similar, the agentic system **produces correct executable SQL far more often**, especially for complex multi-table queries.

---

## 📁 Repository Structure

```
text2sqlanalysis/
├─ exec_eval.py                 # Computes execution accuracy across predicted SQL queries
├─ evaluation.py                # Supporting evaluation utilities for Spider/Text2SQL setup
├─ text2sql_results.csv         # Main prediction outputs (for evaluation)
├─ text2sql_results_fewshot.csv # Few-shot variation outputs (optional)
├─ ProcessResults.ipynb         # Notebook for summarizing and visualizing results
├─ Untitled.ipynb               # Scratch notebook (for experimentation / notes)
└─ spider_data/
   └─ README.txt                # Information on how to organize local Spider databases
```

---

## 🧠 Method Overview

### Agentic Pipeline Workflow
1. **Natural Language Understanding** — Determine required tables, attributes, and join logic.
2. **Initial SQL Generation** — Produce first-pass SQL using GPT.
3. **Syntax Checking** — Detect malformed SQL and propose fixes.
4. **Schema Validation** — Ensure columns and tables exist within the target database schema.
5. **Execution Testing** — Run SQL on SQLite using the Spider database(s).
6. **Iterative Refinement** — Use execution errors to produce improved SQL.

This feedback loop **repeats up to 3 iterations** or until the query runs successfully.

### Baseline Comparison
The baseline method produces SQL **in a single generation step** with no error-driven correction.

---

## ⚙️ Setup Instructions

### 1. Clone Repository
```bash
git clone https://github.com/aalvinn03/text2sqlanalysis.git
cd text2sqlanalysis
```

### 2. Create Environment
```bash
python -m venv .venv
source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -U pip
```

### 3. Prepare Spider Dataset
Download the **Spider** benchmark SQLite databases, then place them under:

```
./spider_data/databases/
```

Refer to:
```
spider_data/README.txt
```
for organization notes.

---

## ▶️ Running Evaluation

`exec_eval.py` evaluates predicted SQL queries by executing them against the Spider databases.

```bash
python exec_eval.py   --db-root ./spider_data/databases   --predictions ./text2sql_results.csv   --split dev   --timeout 30
```

To evaluate few-shot results:
```bash
--predictions ./text2sql_results_fewshot.csv
```

---

## 📈 Results Visualization

Use:
```
ProcessResults.ipynb
```

---

## 📝 Notes for Reproducibility

- Use **temperature = 0** for deterministic agent reasoning behavior.
- Limit token lengths to reduce hallucination.
- Propagate **error messages** between refinement steps.

---


