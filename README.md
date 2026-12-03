# Research Orchestrator (`v1.1.0`)

面向**环境科学、微生物学与理学实验**的 Antigravity 分级轻量化科研多智能体插件，在保留**零幻觉引用 + 零编造数字**底线的前提下，通过 **Lite / Standard / Deep 三级路由** 与 **模型分层（Light Recommended）** 大幅降低日常科研任务的 Token 与高档模型配额消耗。

## 核心角色与模型分层

| 代理 | 主/子代理 | 默认 `model` | 职责与轻量化策略 |
| :--- | :--- | :--- | :--- |
| `research-orchestrator` | `main` | `inherit` | 总控 PI：分级路由、轻量终端检查、调度与防上下文膨胀把关 |
| `academic-writer` | `main` / `sub` | `inherit` | Word 友好型 Markdown 写作、三线表、Unicode 化学式/单位、`.bib`/`.ris`（单次合并脚本自检） |
| `data-analyst` | `main` / `sub` | `flash` | Python + R 双栈统计建模与出版级绘图（支持草图轻模式；复杂建模可单次提档 `inherit`） |
| `research-auditor` | `main` / `sub` | `flash` | 独立只读审计（默认 Quick Audit 只查 `CRITICAL`；投稿级 Deep 审计可提档 `inherit`） |
| `lit-searcher` | `main` / `sub` | `flash` | 文献检索与分类学核对（**无篇数/检索次数硬上限**；仅按需触发；沙箱断网快退至 `search_web`） |
| `workspace-finder` | `sub` only | `flash` | 本地数据集/脚本/PDF 只读寻址（≤ 3 条合并探针命令，返回 ≤ 120 行紧凑索引） |

## 三级任务模式（默认从轻）

1. **Lite（日常默认）**：改写段落、核对单个数据表、绘制单张图。主控直接处理或只派 1 个子代理，跑确定性 Python/R 脚本自检，**不自动拉起文献检索或审计代理**。
2. **Standard（多环节科研任务）**：如“分析 + 草图 + 文稿重构”。只派真正需要的子代理，**按阶段拆开新子代理**（算表与画图各自干净上下文，避免单代理滚到 50 万 tokens），收尾只跑 **1 轮 `flash` Quick Audit** + 修复后脚本复核 diff。
3. **Deep（投稿终审级，需显式触发）**：在提示词中明确说 **“深度模式 / 投稿级 / 深度审计”** 时开启——全套文献核验 + `Model="inherit"` 红队 `research-auditor`（最多 2 轮至 `VERDICT: PASS`）。

## 快速启动

```bash
# 以科研总控启动 CLI
agy --agent research-orchestrator

# 检查插件与已注册代理
agy plugin list
agy agents
```

在 Antigravity 2.0 桌面端新建对话时选择 **research-orchestrator**，或会话内输入 `/agents` 切换。

## Git 源码开发与版本迭代工作流

本插件源码托管于本 Git 仓库（`v1.0.0` → `v1.1.0`），日常修改与发布闭环如下：

```bash
cd /Users/wangbin/project/PluginsAndSkills/research-orchestrator-antigravity

# 1. 修改 agents/、skills/、rules/ 或 plugin.json，并更新 CHANGELOG.md
# 2. 严格校验（必须 0 error / 0 warning）
agy plugin validate --strict .

# 3. Git 提交并打版本 tag
git add .
git commit -m "chore: describe your change"
git tag -a v1.1.x -m "Release v1.1.x"

# 4. 同步安装到 Antigravity 全局插件目录生效
agy plugin install .
```

## 配套插件

建议保持官方 **Scientific Literature** 插件启用，以配合 `lit-searcher`（OpenAlex/PubMed/EuropePMC/bioRxiv/arXiv/`map-ncbi-taxonomy`）与 `research-auditor`（`citation-checker`/`citation-check-viewer`）。
