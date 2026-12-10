<div align="center">

# Benchmarking Chinese Database Question Answering from Source Discovery to Final Answers

<p>
  <strong>English</strong> | <a href="./README_zh.md">简体中文</a>
</p>

<a href="https://huggingface.co/collections/WisdomShell/cdbflow"><img alt="Hugging Face Dataset Collection" src="https://img.shields.io/badge/Hugging%20Face-Dataset%20Collection-FFD21E?logo=huggingface&logoColor=black" /></a>

<a href="https://deepblue666.github.io/">Bo Li</a>, Mingda Wang, Shikun Zhang, Wei Ye

</div>

**CDBFlow** (Chinese Database Question Answering Workflow) is a benchmark for answering Chinese questions over structured data. It evaluates the full task, from finding the relevant databases and tables to running the analysis and explaining the result in Chinese.

---

## 🌟 Overview

A system receives a Chinese question and can inspect the full catalog of database tables. It selects the relevant sources, generates and executes SQL, and uses intermediate results to guide further queries when needed. For requests the available data cannot support, the system explains what evidence is missing.

- **Source discovery across databases.** The benchmark includes single-table, within-database multi-table, and cross-database analyses. Test questions use reference tables held out from training.
- **Executable reference solutions.** Reference SQL, intermediate query results, and Chinese reference answers let researchers check which sources support an analysis and which results a system retrieves or reports.
- **Evidence gaps in unanswerable questions.** The reference annotations identify missing measures, insufficient time coverage or granularity, and missing links between sources.

## 📦 Dataset

The [CDBFlow collection on Hugging Face](https://huggingface.co/collections/WisdomShell/cdbflow) is the entry point for the data release.

| Resource | Count |
| --- | ---: |
| SQLite databases | 14 |
| Tables | 152 |
| Database rows | 7,887,248 |
| Training examples | 40,000 |
| Test questions | 1,000 |

The databases draw on public corporate disclosures and market data collected through AKShare, Alibaba production cluster traces, and Alibaba Cloud Tianchi datasets.

## 🧾 Test Set Format

The test set is distributed as UTF-8 JSON Lines, with one question per line.

| Field | Description |
| --- | --- |
| `id`, `split`, `query` | Stable identifier, split, and original Chinese question |
| `task_type`, `answerable`, `level` | Benchmark task type, answerability, and difficulty |
| `dbs`, `tables` | Sources annotated during task construction |
| `plan` | Logical steps and dependencies recorded during construction |
| `trajectory` | Executable reference SQL and intermediate results, ordered by query step |
| `final_answer` | Chinese reference answer |

Logical steps and SQL queries are recorded separately. A query can implement multiple logical steps, and a reference trajectory may include additional checks for evidence sufficiency.

## 🚀 Quick Start

After downloading `Test_1000.jsonl`, you can read it with standard Python.

```python
import json
from pathlib import Path

with Path("Test_1000.jsonl").open(encoding="utf-8") as f:
    questions = [json.loads(line) for line in f]

example = questions[0]
print(example["query"])
print(example["final_answer"])
```

For evaluation, give the system the question and the database catalog. Use the reference answer to assess the final response and the reference trajectory to inspect the supporting evidence.

## 📖 Citation

```bibtex
@misc{licdbflow,
  title        = {Benchmarking Chinese Database Question Answering from Source Discovery to Final Answers},
  author       = {Li, Bo and Wang, Mingda and Zhang, Shikun and Ye, Wei},
  howpublished = {CDBFlow benchmark},
  url          = {https://github.com/WisdomShell/CDBFolw}
}
```
