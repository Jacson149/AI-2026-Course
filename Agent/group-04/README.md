# 文献检索与研究报告智能体（Baseline + Optimized）

本工程实现两条互相复用相关性任务 Agent 的流程：

- 在线研究任务：主 Agent 通过官方 MCP Python SDK 连接本项目 MCP Server，依次完成多源检索、去重初排、Llama 二次筛选、公开全文下载、PDF 转 Markdown、逐篇总结和跨论文综合报告。指定的 arXiv、Semantic Scholar、OpenAlex 均保留，并增加 Crossref 作为第四来源。
- 优化在线任务：真实多源候选 → BM25+Dense+RRF → BGE → MCP 内覆盖诊断 Agent → 至多一次补充检索 → 原始查询 BGE → Top-k → 同一报告流水线。
- 离线评测：固定 200 条 LitSearch 查询，保留继承的 E0–E7；本轮受控补搜方案作为 E8 独立运行并与 Baseline E1 对比。

## 架构职责

- 主 Agent（`orchestrator.py`）：理解研究任务、规划 MCP 调用、协调逐篇证据抽取和报告合成、记录阶段耗时。
- MCP Server（`mcp_server.py`）：使用官方 `mcp` SDK 暴露检索、Baseline 筛选、Optimized 自适应检索及 PDF 工具。
- 任务 Agent（`llm.py`）：运行本地 Llama，对候选论文做相关性评分；在线与离线共用该接口和评分约束。
- 报告模块（`research_reporting.py`）：按章节/长度分块，从全文或摘要提取结构化证据，生成单篇总结及带真实引用的综合报告。

## 环境

Windows/Anaconda 推荐使用项目固定环境和统一入口：

```powershell
.\run.ps1 -Action Setup
.\run.ps1 -Action Doctor
.\run.ps1 -Action Test
.\run.ps1 -Action Web
```

本轮最简展示要点见 [`docs/improvement_demo.md`](docs/improvement_demo.md)。接手后的优化边界、策略依据和历史决策重放见 [`docs/optimization_takeover.md`](docs/optimization_takeover.md)，课程架构图、Demo 与截图清单见 [`docs/course_delivery.md`](docs/course_delivery.md)。当前接手电脑的实际验证见 [`docs/current_machine_validation.md`](docs/current_machine_validation.md)；前任 RTX 4090 记录仅作为继承实验档案。

```bash
cd literature-agent
./run.sh setup
./run.sh doctor
```

通过 `LLAMA_MODEL_PATH` 指定本地模型，或连接已启动的 OpenAI-compatible 本地服务。系统也会检查项目 `models/`、`/data` 和 Hugging Face 本地缓存。

也可预先启动兼容服务；配置见 `config/model.yaml`：

```bash
LLAMA_MODEL_PATH=/path/to/Meta-Llama-3-8B-Instruct \
  CUDA_VISIBLE_DEVICES=0 python scripts/transformers_server.py --port 8080
./run.sh doctor
```

## 完整在线 Demo

### 在浏览器检索论文

从项目根目录运行 `python scripts/web_server.py`，在浏览器打开
[本地文献工作台](http://127.0.0.1:8765/)。

- 快速检索直接查询学术来源，可浏览标题、摘要和原文链接，所需 Python 包为 `httpx` 和 `PyYAML`。
- Baseline 和 Optimized 使用与命令行相同的模型和检索策略。安装项目依赖并配置模型后即可使用。
- 勾选检索结果中的论文可单独生成报告，需要本地 Llama。报告可以在网页预览，并下载 Markdown 和 Word。
- 检索记录和报告保存在 `reports/runs/`，也可从网页打开已有运行记录。

### 其他电脑安装与启动网页

使用 Python 3.10，在包含 `pyproject.toml` 的项目根目录执行。

**Windows（PowerShell）**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install httpx==0.28.1 PyYAML==6.0.2
.\.venv\Scripts\python.exe -B scripts\web_server.py
```

**macOS / Linux**

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install httpx==0.28.1 PyYAML==6.0.2
./.venv/bin/python -B scripts/web_server.py
```

保持终端打开。快速检索和查看已有实验指标无需模型。[检索主页](http://127.0.0.1:8765/) · [实验指标页](http://127.0.0.1:8765/experiments)

### 命令行检索并生成报告

```bash
./run.sh --mode baseline --task online --query-file examples/research_task.txt --top-k 5
./run.sh --mode optimized --task online --query-file examples/research_task.txt --top-k 5
```

每次运行输出到 `reports/runs/<run-id>/`：

- `tool_calls.jsonl`：主 Agent 计划、MCP 连接、每个工具的实际调用参数/结果/耗时。
- `papers/*/{paper.pdf,fulltext.md,evidence.json,summary.md}`：下载状态、全文、结构化证据和单篇总结。
- `综合研究报告.md`、`综合研究报告.docx`：跨论文综合报告。
- `run_manifest.json`：来源计数、错误、Top-k、文件路径和阶段耗时。

MCP 连接冒烟测试：

```bash
PYTHONPATH=src python scripts/mcp_smoke.py
```

## LitSearch 离线 Baseline

```bash
lit-agent prepare
lit-agent candidates
lit-agent baseline --method bm25
lit-agent baseline --method agent
# 或两组一起运行并生成对比表
lit-agent baseline --method all
```

固定 seed=42；两个方法读取同一份 `data/indexes/top50.jsonl`，任务 Agent不接收 Gold。正式结果位于 `results/baseline_bm25/`、`results/baseline_agent/` 和 `results/comparisons/`。

## 测试

```bash
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 .venv/bin/python -m pytest -q
```

测试覆盖指标、固定划分、稳定去重/排序、长文分块及报告引用校验。关闭外部 pytest 插件自动加载是为了避开共享 `xrag` 环境中与本项目无关的插件依赖冲突。

## 已知环境差异

- 当前可用权重是 Meta-Llama-3-8B-Instruct，而非任务书曾建议的 Llama 3.1 GGUF。
- 原实验机为 V100 32GB；当前接手电脑为 RTX 5060 Ti 8GB，只完成轻量环境、模型定位、单元测试和重放验证。FP16 自动启动路径尚未在 16GB V100 上验证；16GB 环境应将 `config/model.yaml` 指向 llama.cpp 等提供的 4-bit OpenAI-compatible 本地服务。
- Semantic Scholar 公共 API 可能返回 429；系统遵守 `Retry-After` 或按 5/15/45/120 秒长退避，最终失败时记录真实错误，并继续使用 arXiv、OpenAlex、Crossref，不会伪造数据。

完整实测状态见 `PROGRESS.md`。

## 重排序优化实验 E0–E3

```bash
# E2：下载/加载 BGE，读取固定 BM25 Top-50，支持断点续跑
lit-agent rerank-experiment --method e2

# E3：读取 E2 缓存的 Top-15，再调用原 Llama Agent
lit-agent rerank-experiment --method e3

# 生成四组对比、逐查询变化和截断覆盖统计
lit-agent rerank-experiment --method compare
python scripts/analyze_reranking.py
```

配置位于 `config/reranker.yaml`。E2 和 E3 分阶段运行，不要求 BGE 与 Llama 同时驻留 GPU；原 Baseline 结果不会被覆盖。

## 混合检索与决策 Agent 实验 E4–E6

```bash
# 一次性构建 BGE-base-en-v1.5 语料索引
lit-agent hybrid-experiment --stage index

# 冻结测试配置前，在开发集前 10 条完成端到端验证
lit-agent hybrid-experiment --stage dev

# 正式测试：固定 Hybrid Top-50、决策、三组实验与对比
lit-agent hybrid-experiment --stage candidates
lit-agent hybrid-experiment --stage decisions
lit-agent hybrid-experiment --stage e4
lit-agent hybrid-experiment --stage e5
lit-agent hybrid-experiment --stage e6
lit-agent hybrid-experiment --stage compare
python scripts/analyze_hybrid_decisions.py
```

E4–E6 共享 `data/indexes/hybrid_top50.jsonl`。决策 Prompt 与参数保存在 `results/manifests/`；Agent 输入不含 Gold、指标或候选论文 ID。

## E7 继承基线、E8 本轮优化与统一入口

```bash
./run.sh --mode baseline --task offline
./run.sh --mode optimized --task offline
./run.sh --task compare
```

E7 作为继承基线保持不变。本轮统一 Optimized 离线入口写入 `results/e8_controlled_decisions.jsonl` 和 `results/e8_controlled/`，避免已有 E7 检查点导致新策略被跳过。E8 保存决策来源、策略阻断、初始/补充/新增/最终候选、逐查询指标及 E1–E8 对比。资源包校验运行 `python scripts/prepare_data.py`，详细复现步骤见 `REPRODUCE.md`。
