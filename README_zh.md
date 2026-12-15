<div align="center">

# 从数据源定位到最终回答的中文数据库问答评测

<p>
  <a href="./README.md">English</a> | <strong>简体中文</strong>
</p>

<a href="https://arxiv.org/abs/2612.17886"><img alt="论文 · arXiv" src="https://img.shields.io/badge/Paper-arXiv-b31b1b?logo=arxiv&logoColor=white" /></a>
<a href="https://huggingface.co/collections/WisdomShell/cdbflow"><img alt="Hugging Face 数据集合集" src="https://img.shields.io/badge/HuggingFace-Collection-FFD21E?logo=huggingface&logoColor=black" /></a>
<a href="#overview"><img alt="中文数据库问答" src="https://img.shields.io/badge/Task-智能问数-purple.svg" /></a>

<strong>arXiv:2612.17886</strong> · <a href="https://arxiv.org/pdf/2612.17886">论文全文（PDF）</a>

<a href="https://deepblue666.github.io/">Bo Li</a>、Mingda Wang、Shikun Zhang、Wei Ye

</div>

**CDBFlow**（Chinese Database Question Answering Workflow）是一个中文数据库问答基准。它评测系统能否找到相关数据库和表，完成用户要求的分析，并用中文报告结果。

---

## 🌟 概述

系统接收中文问题，可以查阅完整的数据库和表目录，并自行选择所需数据源。随后，系统生成并执行 SQL，必要时根据中间结果继续查询。现有数据无法支持问题时，系统需要说明缺少什么证据。

- **从完整目录自主选源。** 题目覆盖单表、同库多表和跨库分析。测试题使用训练时留出的参考表。
- **可执行的分步参考解法。** 参考 SQL、中间查询结果和中文参考答案支持逐步核查，包括所选数据源是否支持分析，以及系统实际查到了哪些结果、报告了哪些结果。
- **明确标注不可答的原因。** 参考标注说明该题缺少所需指标、时间覆盖或记录粒度不足，或者数据来源之间缺少必要的关联。

## 📦 数据集

CDBFlow 已在 Hugging Face 发布。 [CDBFlow 数据集合集](https://huggingface.co/collections/WisdomShell/cdbflow)

| 资源 | 用途 |
| --- | --- |
| SQLite 数据库快照 | 执行 SQL 并复现查询结果。 |
| 训练集 | 训练系统选择数据源、编写 SQL 并用中文回答问题。 |
| 测试集 | 评测系统在训练阶段留出的参考表上的问答表现。 |

| 资源 | 数量 |
| --- | ---: |
| SQLite 数据库 | 14 |
| 数据表 | 152 |
| 数据记录 | 7,887,248 |
| 训练样本 | 40,000 |
| 测试题 | 1,000 |

底表数据来自通过 AKShare 获取的企业公开披露和市场数据、阿里巴巴生产集群追踪数据，以及阿里云天池数据集。

### 题目分布

| 维度 | 训练集（40,000 题） | 测试集（1,000 题） |
| --- | ---: | ---: |
| 单表 | 24,565 (61.4%) | 659 (65.9%) |
| 同库多表 | 6,942 (17.4%) | 171 (17.1%) |
| 跨库 | 8,493 (21.2%) | 170 (17.0%) |
| 简单 | 8,147 (20.4%) | 200 (20.0%) |
| 中等 | 8,183 (20.5%) | 200 (20.0%) |
| 困难 | 23,670 (59.2%) | 600 (60.0%) |
| 可答 | 37,600 (94.0%) | 948 (94.8%) |
| 不可答 | 2,400 (6.0%) | 52 (5.2%) |
| 至少两个逻辑步骤 | 31,853 (79.6%) | 800 (80.0%) |
| 标注涉及的数据库 / 数据表 | 11 / 110 | 8 / 42 |

构造阶段使用了 44 种任务模板，其中 39 种出现在测试集中。题目按来源范围、难度和可答性统计。不可答题也属于三类来源范围之一。逻辑步骤数按 `plan` 统计。

<details>
<summary>查看测试集 39 种任务模板的分布</summary>

| `task_type` | 题目数 |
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

### 分步样例

**测试题 `test_000085`。** 用于 SLA 复盘时，提示词长度高于中位数的请求，按推理类型如何分布？

1. 查询 `cloud_infra.genai_request`，算出提示词长度的中位数 **52**。
2. 筛选 `prompt_length > 52` 且推理类型有值的请求，然后按推理类型分组计数。满足条件的请求共 **12,979** 条。

| 推理类型 | 请求数 |
| --- | ---: |
| 文生图 | 12,033 |
| 图生图 | 869 |
| 局部重绘 | 77 |

## 📊 主结果

下表复现论文中 1,000 道测试题的端到端中文终答得分。GPT-6.2-Sol 对照题目和参考答案判断正确性与完整性。得分范围为 0–100，每个系统取五次运行的平均值。总体得分按三种来源范围的题目数加权，不可答列单独报告该子集的得分。

| 系统 | 简单 | 中等 | 困难 | 单表 | 同库多表 | 跨库 | 不可答 | 总体 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **通用语言模型** |  |  |  |  |  |  |  |  |
| Qwen3.8-27B | 35.23 | 32.80 | 28.54 | 25.65 | 36.06 | 45.05 | 32.65 | 30.73 |
| DeepSeek-v4.1-flash | 57.73 | 51.93 | 33.46 | 35.93 | 39.68 | 67.95 | 58.77 | 42.01 |
| GPT-6.1-Sol | 66.58 | **67.72** | **47.25** | **46.04** | **57.77** | **88.20** | **89.67** | **55.21** |
| GPT-6-luna | 52.92 | 56.75 | 29.41 | 35.64 | 43.77 | 50.65 | 77.69 | 39.58 |
| **Text-to-SQL 方法** |  |  |  |  |  |  |  |  |
| SDE-SQL | 65.87 | 52.99 | 34.76 | 38.16 | 33.73 | 80.66 | 49.90 | 44.63 |
| GBV-SQL | 62.61 | 54.53 | 34.57 | 39.11 | 32.98 | 75.07 | 63.17 | 44.17 |
| BASE-SQL | 64.09 | 58.66 | 37.08 | 39.87 | 44.36 | 76.09 | 58.73 | 46.80 |
| FGCSQL | 63.06 | 57.27 | 35.72 | 38.59 | 43.56 | 74.21 | 63.94 | 45.50 |
| CIR-SQL | **68.74** | 62.29 | 37.60 | 42.49 | 41.23 | 80.71 | 88.06 | 48.77 |

GPT-6.1-Sol 的总体得分最高，为 **55.21**。在五个 Text-to-SQL 方法中，CIR-SQL 的总体得分最高，为 **48.77**。九个系统在困难题上的得分均低于各自的简单题和中等题得分。

## 🔍 诊断分析

执行分析使用五个 Text-to-SQL 方法在每道题上的一份存档运行记录。

### 1. 单表题也有多步依赖

在 629 道可答单表题中，**69.0%** 的参考解法包含步骤依赖。无依赖、一层依赖、两层及以上依赖题目的共同执行失败率分别为 **1.0%**、**2.9%** 和 **6.9%**。同一道题上，至少两个方法都未成功执行任何 SQL，记作一次共同执行失败。

### 2. 筛选实体时能否使用替代数据源

在 35 道按行业筛选的三库题上，重放筛选 SQL 后，替代表得到的候选名单及其顺序与参考表一致。只计标注表时，首步来源覆盖率为 **0.0%**。计入经重放验证的替代表后，覆盖率为 **97.7%**。按注册省份筛选的对照组未找到经验证的替代表。

![按标注表和经重放验证的替代表统计首步来源覆盖率](./figures/figure-02-alternative-sources.png)

### 3. 找到正确实体后能否取齐数值

在 90 道三库题上，**83.6%** 的运行把完整参考名单传给了终答生成模块。在这些运行中，**14.4%** 仍有至少一组参考数值无法复现。图中相同的案例占该组三库题全部运行的 **12.0%**。

![两库和三库运行的参考实体名单与数值覆盖情况](./figures/figure-03-intermediate-values.png)

### 4. 跨库题为何不可答

缺少必要关联时，SQL 执行成功和获得非空证据都比缺少所需数据时更常见。每行统计 10 道题在 5 个方法上的运行。

| 证据缺口 | SQL 执行成功 | 终答生成模块获得非空输入 |
| --- | ---: | ---: |
| 缺少数据 | 4.0% | 4.0% |
| 缺少关联 | 78.0% | 68.0% |

### 5. 对齐难度后，跨库题的得分差异

只考察可答题并采用共同的难度分布时，九个系统的跨库题平均分下界仍高于单表题平均分上界。最保守的分差为 **3.04 分**。可答跨库题中，**80.0%** 是分阶段筛选实体并取数的任务。可答单表题则覆盖 **25** 种任务模板。

## 🧾 测试集格式

测试集采用 UTF-8 编码的 JSONL 格式，每行一道题。

| 字段 | 含义 |
| --- | --- |
| `id`、`split`、`query` | 题号、数据划分和原始中文题面 |
| `task_type`、`answerable`、`level` | 任务类型、可答性和难度 |
| `dbs`、`tables` | 构造时标注的数据来源 |
| `plan` | 构造时标注的逻辑步骤和依赖关系 |
| `trajectory` | 按查询顺序记录的参考 SQL 和中间结果 |
| `final_answer` | 中文参考答案 |

逻辑步骤和 SQL 查询分开记录。一条 SQL 可以完成多个逻辑步骤。参考轨迹也可能包含进一步核查证据是否充足的查询。

## 🚀 读取测试文件

如已在本地保存 `Test_1000.jsonl`，可以用 Python 标准库读取。

```python
import json
from pathlib import Path

with Path("Test_1000.jsonl").open(encoding="utf-8") as f:
    questions = [json.loads(line) for line in f]

example = questions[0]
print(example["query"])
print(example["final_answer"])
```

评测时，把问题和数据库目录提供给系统。用参考答案评估最终回复，用参考轨迹核查回复所依据的查询结果。

## 📖 引用

```bibtex
@misc{licdbflow,
  title        = {Benchmarking Chinese Database Question Answering from Source Discovery to Final Answers},
  author       = {Li, Bo and Wang, Mingda and Zhang, Shikun and Ye, Wei},
  howpublished = {CDBFlow benchmark},
  url          = {https://github.com/WisdomShell/CDBFolw}
}
```
