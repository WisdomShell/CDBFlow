<div align="center">

# 从数据源定位到最终回答的中文数据库问答评测

<p>
  <a href="./README.md">English</a> | <strong>简体中文</strong>
</p>

<a href="https://huggingface.co/collections/WisdomShell/cdbflow"><img alt="Hugging Face 数据集合" src="https://img.shields.io/badge/Hugging%20Face-Dataset%20Collection-FFD21E?logo=huggingface&logoColor=black" /></a>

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

数据发布入口为 [Hugging Face 上的 CDBFlow 集合](https://huggingface.co/collections/WisdomShell/cdbflow)。

| 资源 | 数量 |
| --- | ---: |
| SQLite 数据库 | 14 |
| 数据表 | 152 |
| 数据记录 | 7,887,248 |
| 训练样本 | 40,000 |
| 测试题 | 1,000 |

底表数据来自通过 AKShare 获取的企业公开披露和市场数据、阿里巴巴生产集群追踪数据，以及阿里云天池数据集。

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

## 🚀 快速开始

下载 `Test_1000.jsonl` 后，可以直接用 Python 标准库读取。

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
