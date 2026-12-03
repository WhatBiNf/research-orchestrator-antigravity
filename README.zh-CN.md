<p align="center">
  <img src="assets/logo.svg" alt="Research Orchestrator Logo" width="110" height="110" />
</p>

<h1 align="center">Research Orchestrator for Antigravity</h1>

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  面向 <strong>Google Antigravity</strong> 的分级轻量化科研多智能体复合插件——专为<strong>环境科学、微生物学与理学实验</strong>打造（亦可轻松改造适配其他学科），兼顾零幻觉科研严谨性与高性价比 Token 控制。
</p>

---

## 核心特性与架构

`research-orchestrator` 将“科研总控 PI（`research-orchestrator`）+ 5 个专职子代理 + 4 个渐进式科研 Skill + 科研诚信总纲”打包为一个标准 Antigravity 插件：

- **零幻觉引用 & 零编造数字**：每条 DOI/PMID/arXiv 标识、每个样本量 `n`、统计检验量、效应量与 `p`/`q` 值都必须可追溯到已核验文献或实际运行脚本输出。
- **Lite / Standard / Deep 三级省 Token 路由**：日常局部改稿与单图绘制默认走极简模式；多环节任务按阶段拆开干净子代理并仅做 1 轮快速审计；仅在显式要求投稿级审查时开启满血红队审计。
- **Python + R 双栈统计绘图 & Word 整理友好型写作**：融合 R（`vegan`、`phyloseq`、`lme4`、`ggplot2`）与 Python（`pandas`、`scipy`、`matplotlib`），输出带视觉自检的高清 PNG + PDF/SVG 双格式图表，以及可直接粘进 Microsoft Word 的标准 Markdown、Unicode 化学式/SI 单位、微生物斜体和同步 `.bib`/`.ris` 文献库。

```mermaid
flowchart TD
    User["科研人员 (User)"] <-->|"澄清范围与模式"| Orch["research-orchestrator (总控 PI, inherit)"]
    Orch -->|"Lite: 单点改稿/单图"| Check["确定性 Python/R 脚本自检"]
    Orch -->|"Standard / Deep: 按阶段拆新子代理"| Sub["专职子代理群"]
    Orch -->|"批量 5+ 篇文献"| WF["run_workflow (并行 JSON Schema)"]

    Sub --> S1["lit-searcher (flash, 按需启动不设检索上限)"]
    Sub --> S2["workspace-finder (flash, 只读 <=3 条合并探针)"]
    Sub --> S3["data-analyst (flash, Python+R + PNG 视觉自检)"]
    Sub --> S5["academic-writer (inherit, Word 友好 Markdown)"]

    S1 --> Ledger["磁盘产物 / 共享账本"]
    S2 --> Ledger
    S3 --> Ledger
    S5 --> Ledger

    Ledger -->|"Standard: 1 轮 flash 快审 | Deep: inherit 红队审计"| S4["research-auditor (严格只读)"]
    S4 -->|"VERDICT: PASS"| Orch
    S4 -->|"REVISE -> 脚本复核 diff (Standard) 或复审 (Deep)"| Orch
```

---

## 插件内置组件

### 1. 6 个 Custom Agents

| 代理名称 | 会话模式 | 默认 `model` | 权限边界与核心职责 |
| :--- | :--- | :--- | :--- |
| **`research-orchestrator`** | `mainAgent: true` | `inherit` | 总控 PI：Lite/Standard/Deep 分级路由、轻量终端检查、调度子代理与防上下文雪球把关 |
| **`academic-writer`** | `main` & `subagent` | `inherit` | Word 粘贴友好型 Markdown IMRaD 写作、GFM 三线表、Unicode 化学式/SI 单位、拉丁学名斜体、`.bib`/`.ris` 同步及单次合并自检 |
| **`data-analyst`** | `main` & `subagent` | `flash` | Python + R 双栈统计建模、微生物群落生态学、PNG + PDF/SVG 双导出及强制 `read_file` 视觉自检（支持草图轻模式；复杂建模可单次提档 `inherit`） |
| **`research-auditor`** | `main` & `subagent` | `flash` | 严格只读审计员（默认 Quick Audit 聚焦 `CRITICAL` 缺陷；显式要求深度审计时可提档 `inherit` 跑完整红队） |
| **`lit-searcher`** | `main` & `subagent` | `flash` | 文献与物种分类学专家（**无篇数或检索次数硬上限**；仅按需启动；沙箱无外网时自动快退至 `search_web` + 本地 PDF） |
| **`workspace-finder`** | 仅 `subagent` | `flash` | 严格只读本地数据/脚本/PDF 索引员（`<= 3` 条合并探针，返回 `<= 120` 行紧凑索引） |

### 2. 4 个按需加载 Skills & 1 份常驻规则

- **`skills/research-workflow/SKILL.md`**：`run_workflow` 动态 Python 编排模板（多角度并行文献检索、批量 PDF 结构化抽取与交叉审计）。
- **`skills/data-viz-standards/SKILL.md`**：*ES&T* / *Water Research* / *ISME J* / *Microbiome* 期刊级绘图规范（Python + R 起手模板与 6 项视觉自检清单）。
- **`skills/audit-checklist/SKILL.md`**：双模式审计清单（Quick Audit vs Full Red-Team Audit），覆盖引文真实性、伪重复、`<LOD`、微生物成分数据 CLR/PERMANOVA+`betadisper`/FDR 与全链路数字对账。
- **`skills/paper-writing/SKILL.md`**：IMRaD 叙事结构、Word 排版规范（Unicode 离子与单位、斜体规范）、同步文献清单及审稿 Rebuttal 矩阵模板。
- **`rules/AGENTS.md`**：精简常驻科研诚信规则（零幻觉引用、零编造数字、按需磁盘交接、分级审计策略 A）。

---

## 分级防耗 Token 策略（审计策略 A）

| 任务级别 | 适用场景 | 子代理与审计行为 |
| :--- | :--- | :--- |
| **`Lite`（日常默认）** | 润色段落、核对单表、画一张图 | 直接处理或只派 1 个专职代理 + 确定性 Python/R 脚本自检；**不拉起**文献搜索、寻址或审计代理 |
| **`Standard`（多环节任务）** | 数据拆解 + 草图 + 正文重构 | 仅派必需子代理，且**按阶段拆开新子代理**（算表与画图各自干净上下文，禁止单代理滚雪球）；收尾只跑 **1 轮 `flash` Quick Audit**（`CRITICAL` 级），修完后用确定性脚本复核 diff，不再从零二审 |
| **`Deep`（显式开启）** | 用户明确说出 **“深度模式 / 投稿级 / 深度审计”** | 全套文献核查 + 投稿级图件 + `Model="inherit"` 满血红队审计（最多 2 轮直至 `VERDICT: PASS`） |

---

## 如何安装到 Antigravity

### 方式 1：通过 CLI 直接从 GitHub 一键安装（最推荐）

```bash
# （可选）安装前先在线校验插件完整性
agy plugin validate https://github.com/WhatBiNf/research-orchestrator-antigravity

# 安装到全局目录 ~/.gemini/config/plugins/
agy plugin install https://github.com/WhatBiNf/research-orchestrator-antigravity
```

安装完成后会自动写入共享配置目录，**Antigravity CLI（`agy`）、Antigravity 2.0 桌面端与 IDE 扩展会立即可用**。

### 方式 2：克隆到本地后安装（CLI 或 `/plugin` 界面导入）

```bash
git clone https://github.com/WhatBiNf/research-orchestrator-antigravity.git
agy plugin install ./research-orchestrator-antigravity
```

或在 Antigravity CLI / 桌面端会话中输入 `/plugin` → 选择 **`+ Install from local directory...`**，选中本地克隆的文件夹即可。

### 方式 3：项目级团队共享

将插件目录（不含 `.git` 与 `.gitignore`）放入项目仓库的 `<your-project>/.agents/plugins/research-orchestrator/` 并提交，团队成员打开项目即可自动加载。

### 查看、更新与卸载

```bash
# 查看已安装插件与主代理列表
agy plugin list
agy agents

# 更新至 GitHub 最新版本
agy plugin install https://github.com/WhatBiNf/research-orchestrator-antigravity

# 卸载插件
agy plugin uninstall research-orchestrator
```

### 强烈建议搭配官方插件

安装 Antigravity 官方 **Scientific Literature** 插件后，`lit-searcher` 与 `research-auditor` 会自动继承 OpenAlex、PubMed、Europe PMC、bioRxiv、arXiv、`map-ncbi-taxonomy`、`paper-processing` 与 `citation-checker` 全部学术工具：

```bash
agy plugin install scientific-literature@antigravity-plugins-official
```

---

## 快速上手

1. **CLI 启动**：
   ```bash
   agy --agent research-orchestrator
   ```
   *(也可在普通会话中随时输入 `/agents` 切换主代理。)*
2. **Antigravity 2.0 桌面端**：
   新建对话后在 Agent 选择器选中 **`research-orchestrator`**，或直接点击插件卡片上的 3 条快捷引导语。
3. **与原生双模型模式叠加**：
   配合 `/model` 中的 **`Orchestrator`**（强 Planner + 快 Executor）使用，实现跨代理分工 + 单代理内部双阶段省配额。

**常用示例**：
- *Lite*：`把这段 Results 润色成可直接粘进 Word 的 Markdown，并写个脚本核对正文数字与 tables/stats.csv 是否一致。`
- *Standard*：`用 R (vegan PERMANOVA + betadisper) 分析当前目录的群落与理化数据，输出草图 PNG+PDF 并做 1 轮快速审计。`
- *Deep*：`对 drafts/manuscript.md 启动深度审计（投稿级），核验所有引文、统计方法与图表数字一致性。`

---

## 二次定制与本地开发

- **迁移到其他学科**：只需修改 `skills/data-viz-standards/SKILL.md`、`skills/audit-checklist/SKILL.md` 与 `skills/paper-writing/SKILL.md` 中的领域规范即可。
- **调整子代理模型档位**：修改对应 `agents/*.md` 头部的 `model:`（支持 `flash`、`inherit`、`pro`、`flash_lite`）。
- **提交前严格校验**：
  ```bash
  agy plugin validate --strict .
  ```

---

## 开源协议

基于 [MIT License](LICENSE) 开源。
