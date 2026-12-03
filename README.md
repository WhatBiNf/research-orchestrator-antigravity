# Research Orchestrator

面向**环境科学、微生物学与理学实验**的 Antigravity 复合科研多智能体插件，覆盖科研全流程：

- **询问澄清（Ask）**：`research-orchestrator`（总控 PI，支持轻量本地命令检查与任务调度）
- **学术搜索（Search）**：`lit-searcher`（深度集成官方 `scientific-literature` 插件技能与 `map-ncbi-taxonomy`）
- **本地寻址（Find）**：`workspace-finder`（严格只读，快速索引实验数据、脚本、笔记与 PDF）
- **数据分析与可视化（Analyze & Plot）**：`data-analyst`（Python + R 双栈统计建模、群落生态学与出版级图表，强制视觉自检）
- **独立红队审计（Audit）**：`research-auditor`（严格只读 + 集成 `citation-checker` / `citation-check-viewer`，把关引文、统计、数值与科学表达）
- **论文写作（Write）**：`academic-writer`（Word 整理友好型 Markdown、三线表格式、Unicode 化学式/SI 单位、纯文本参考文献 + `.bib`/`.ris`）

## 快速启动

```bash
# 1. 以科研总控作为主代理启动 CLI
agy --agent research-orchestrator

# 2. 校验插件完整性
agy plugin validate --strict ~/.gemini/config/plugins/research-orchestrator

# 3. 查看已注册的代理
agy agents --output-format json
```

在 Antigravity 2.0 桌面端中，新建对话时可直接从 Agent 选择器选取 **research-orchestrator**（或任一 `mainAgent: true` 专职代理）；也可以在会话内通过 `/agents` 切换。

## 模型指派策略（方案 A）

| 代理 | 主/子代理权限 | 默认 `model` 层级 | 说明 |
| :--- | :--- | :--- | :--- |
| `research-orchestrator` | `mainAgent: true` / `subagent: false` | `inherit` | 使用你在 `/model` 或界面中当前选择的模型（可与原生 `Orchestrator` Planner/Executor 叠加） |
| `lit-searcher` | `mainAgent: true` / `subagent: true` | `flash` | 文献检索与分类学核对默认走快速模型；复杂综述可临时指定 `Model="inherit"` |
| `workspace-finder` | `mainAgent: false` / `subagent: true` | `flash` | 专职后台只读寻址，不污染主代理列表 |
| `data-analyst` | `mainAgent: true` / `subagent: true` | `inherit` | 继承主会话强推理模型完成 Python/R 建模与出图自检 |
| `research-auditor` | `mainAgent: true` / `subagent: true` | `inherit` | 继承主会话强推理模型执行独立红队审计 |
| `academic-writer` | `mainAgent: true` / `subagent: true` | `inherit` | 继承主会话强推理模型撰写规范学术文稿 |

## 共享研究账本约定

所有科研过程产物默认按课题存放在当前工作区 `research_artifacts/<topic-slug>/` 下：
- `00_brief.md`：研究问题、假设、实验设计与格式约定
- `01_evidence_ledger.md`：已核实文献证据账本（DOI/PMID/URL、分类学 ID、原句摘录）
- `02_local_inventory.md`：本地数据集 schema、脚本、PDF 与实验记录索引
- `03_analysis/`：可复现 Python/R 脚本、统计汇总表（CSV）、出版级图表（PNG + PDF/SVG）
- `04_audit_report.md`：独立审计报告（`PASS` / `REVISE`）
- `05_manuscript/`：Word 友好型 Markdown 文稿、纯文本参考文献、`references.bib` / `references.ris`

## 配套插件

建议保持官方 **Scientific Literature** 插件处于启用状态，以解锁 OpenAlex、PubMed、Europe PMC、bioRxiv、arXiv、NCBI Taxonomy、PDF 解析与引文事实验证等底层能力。
