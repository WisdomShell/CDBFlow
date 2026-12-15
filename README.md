<div align="center">

# Benchmarking Chinese Database Question Answering from Source Discovery to Final Answers

<p>
  <strong>English</strong> | <a href="./README_zh.md">简体中文</a>
</p>

<a href="https://arxiv.org/abs/2612.17886"><img alt="Paper on arXiv" src="https://img.shields.io/badge/Paper-arXiv-b31b1b?logo=arxiv&logoColor=white" /></a>
<a href="https://huggingface.co/collections/WisdomShell/cdbflow"><img alt="Hugging Face Collection" src="https://img.shields.io/badge/HuggingFace-Collection-FFD21E?logo=huggingface&logoColor=black" /></a>
<a href="#overview"><img alt="Chinese Database QA" src="https://img.shields.io/badge/Task-Chinese%20Database%20QA-purple.svg" /></a>

<strong>arXiv:2612.17886</strong> · <a href="https://arxiv.org/pdf/2612.17886">Full paper (PDF)</a>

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

CDBFlow has been released on Hugging Face. [CDBFlow on Hugging Face](https://huggingface.co/collections/WisdomShell/cdbflow)

| Resource | Use |
| --- | --- |
| SQLite database snapshots | Run SQL queries and reproduce the query results. |
| Training split | Train systems to select data sources, write SQL, and answer questions in Chinese. |
| Test split | Evaluate systems on questions whose reference tables were held out from training. |

| Resource | Count |
| --- | ---: |
| SQLite databases | 14 |
| Tables | 152 |
| Database rows | 7,887,248 |
| Training examples | 40,000 |
| Test questions | 1,000 |

The databases draw on public corporate disclosures and market data collected through AKShare, Alibaba production cluster traces, and Alibaba Cloud Tianchi datasets.

### Dataset Composition

| Dimension | Train (40,000) | Test (1,000) |
| --- | ---: | ---: |
| Single table | 24,565 (61.4%) | 659 (65.9%) |
| Multiple tables in one database | 6,942 (17.4%) | 171 (17.1%) |
| Cross-database | 8,493 (21.2%) | 170 (17.0%) |
| Easy | 8,147 (20.4%) | 200 (20.0%) |
| Medium | 8,183 (20.5%) | 200 (20.0%) |
| Hard | 23,670 (59.2%) | 600 (60.0%) |
| Answerable | 37,600 (94.0%) | 948 (94.8%) |
| Unanswerable | 2,400 (6.0%) | 52 (5.2%) |
| At least two logical steps | 31,853 (79.6%) | 800 (80.0%) |
| Annotated databases / tables | 11 / 110 | 8 / 42 |

The benchmark uses 44 task templates, of which 39 appear in the test set. The table groups questions by source scope, difficulty, and answerability. Unanswerable questions also belong to one of the three source scopes. Logical steps are counted from `plan`.

<details>
<summary>See the distribution across all 39 test task templates</summary>

| `task_type` | Questions |
| --- | ---: |
| `m_window_then_full` | 106 |
| `h_xdb_chain3` | 90 |
| `h_threshold_sensitivity` | 62 |
| `h_driver_diagnosis` | 58 |
| `h_rank_stability` | 57 |
| `e_topn_dim` | 52 |
| `m_lookup_then_recheck` | 44 |
| `e_filter_detail` | 43 |
| `h_pareto` | 43 |
| `h_anomaly_attrib` | 35 |
| `h_cohort_crosscheck` | 35 |
| `m_xdb_two` | 30 |
| `m_segment_gap` | 28 |
| `e_cond_count` | 26 |
| `m_parallel_compare` | 25 |
| `m_year_scoped` | 20 |
| `h_contribution_decomp` | 19 |
| `h_mix_shift` | 19 |
| `m_entity_lookup` | 17 |
| `m_threshold_then_filter` | 17 |
| `m_topk_then_detail` | 16 |
| `e_agg_total` | 14 |
| `e_bucket_dist` | 13 |
| `e_dim_share` | 13 |
| `e_extreme_row` | 13 |
| `r_domain_missing` | 12 |
| `e_time_trend` | 11 |
| `m_parallel_profile` | 11 |
| `r_entity_missing` | 11 |
| `e_count_distinct` | 10 |
| `r_no_join_path` | 10 |
| `r_dim_value_missing` | 8 |
| `r_granularity` | 7 |
| `e_crosstab` | 5 |
| `m_ratio_compose` | 5 |
| `h_funnel` | 4 |
| `m_period_compare` | 4 |
| `r_time_out_of_range` | 4 |
| `m_peak_then_context` | 3 |

</details>

### Worked Example

**Question `test_000085`.** For an SLA review, how are requests with above-median prompt lengths distributed by inference type?

1. Query `cloud_infra.genai_request` to find the median prompt length, **52**.
2. Filter to requests with `prompt_length > 52` and a known inference type, then group and count them. There are **12,979** matching requests.

| Inference type | Requests |
| --- | ---: |
| Text-to-image | 12,033 |
| Image-to-image | 869 |
| Inpainting | 77 |

## 📊 Main Results

The table reports the paper's end-to-end Chinese final-answer scores on the 1,000-question test split. GPT-6.2-Sol grades correctness and completeness against the question and reference answer. Scores are on a 0–100 scale, averaged over five runs per system. Overall is weighted by question count across the three source scopes. The Unanswerable column reports the score on that subset.

| System | Easy | Medium | Hard | Single table | Within-DB multi-table | Cross-DB | Unanswerable | Overall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **General-purpose LLMs** |  |  |  |  |  |  |  |  |
| Qwen3.8-27B | 35.23 | 32.80 | 28.54 | 25.65 | 36.06 | 45.05 | 32.65 | 30.73 |
| DeepSeek-v4.1-flash | 57.73 | 51.93 | 33.46 | 35.93 | 39.68 | 67.95 | 58.77 | 42.01 |
| GPT-6.1-Sol | 66.58 | **67.72** | **47.25** | **46.04** | **57.77** | **88.20** | **89.67** | **55.21** |
| GPT-6-luna | 52.92 | 56.75 | 29.41 | 35.64 | 43.77 | 50.65 | 77.69 | 39.58 |
| **Text-to-SQL methods** |  |  |  |  |  |  |  |  |
| SDE-SQL | 65.87 | 52.99 | 34.76 | 38.16 | 33.73 | 80.66 | 49.90 | 44.63 |
| GBV-SQL | 62.61 | 54.53 | 34.57 | 39.11 | 32.98 | 75.07 | 63.17 | 44.17 |
| BASE-SQL | 64.09 | 58.66 | 37.08 | 39.87 | 44.36 | 76.09 | 58.73 | 46.80 |
| FGCSQL | 63.06 | 57.27 | 35.72 | 38.59 | 43.56 | 74.21 | 63.94 | 45.50 |
| CIR-SQL | **68.74** | 62.29 | 37.60 | 42.49 | 41.23 | 80.71 | 88.06 | 48.77 |

GPT-6.1-Sol leads overall at **55.21**, and CIR-SQL leads the five Text-to-SQL methods at **48.77**. The Hard split has the lowest score for every system.

## 🔍 Diagnostic Analysis

The execution analyses use one archived run per question for each of the five Text-to-SQL methods.

### 1. Dependence between steps in single-table questions

Among 629 answerable single-table questions, **69.0%** have at least one reference-step dependency. The shared execution failure rate rises from **1.0%** with no dependencies to **2.9%** at depth one and **6.9%** at depth two or greater. A shared failure means that at least two methods record zero successful SQL executions for the question.

### 2. Alternative data sources for entity selection

On 35 industry-screening questions involving three databases, replaying the screening query on a substitute table produced the same ordered candidate lists. First-step source coverage was **0.0%** under the annotated-table rule and **97.7%** when the replay-verified substitute counted. The province-screening comparison yielded no verified substitute.

![First-step source coverage using the annotated table and replay-verified substitutes](./figures/figure-02-alternative-sources.png)

### 3. Value retrieval after entity selection

Across 90 three-database questions, **83.6%** of runs passed the complete reference shortlist to the answer generator. Among those runs, **14.4%** failed to reproduce at least one set of reference values. In the figure, the same cases make up **12.0%** of all runs in the three-database group.

![Reference entity list and value coverage in two- and three-database runs](./figures/figure-03-intermediate-values.png)

### 4. Why some cross-database questions are unanswerable

Successful SQL execution and nonempty evidence are more common when a required link is missing than when the requested data are absent. Each row covers ten questions across five methods.

| Evidence gap | Successful SQL | Nonempty input to the answer generator |
| --- | ---: | ---: |
| Missing data | 4.0% | 4.0% |
| Missing link | 78.0% | 68.0% |

### 5. Cross-database scores after difficulty adjustment

For answerable questions under a common difficulty distribution, the lower bound on the cross-database mean exceeds the upper bound on the single-table mean for all nine systems. The smallest conservative gap is **3.04 points**. Staged entity selection and lookup account for **80.0%** of the answerable cross-database group, while the answerable single-table group spans **25** task templates.

## 🧾 Test Set Format

The test set uses UTF-8 JSON Lines, with one question per line.

| Field | Description |
| --- | --- |
| `id`, `split`, `query` | Stable identifier, split, and original Chinese question |
| `task_type`, `answerable`, `level` | Benchmark task type, answerability, and difficulty |
| `dbs`, `tables` | Sources annotated during task construction |
| `plan` | Logical steps and dependencies recorded during construction |
| `trajectory` | Executable reference SQL and intermediate results, ordered by query step |
| `final_answer` | Chinese reference answer |

Logical steps and SQL queries are recorded separately. A query can implement multiple logical steps, and a reference trajectory may include additional checks for evidence sufficiency.

## 🚀 Reading the Test File

If you have a local copy of `Test_1000.jsonl`, you can read it with standard Python.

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
