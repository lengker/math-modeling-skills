# Math Modeling Skills

> 数学建模竞赛完整工具链：从拿到赛题到交出论文，一条龙解决。

覆盖 **国赛 CUMCM（A/B/C）** 和 **美赛 MCM/ICM（A-F）** 全部题型。

规则和模板基于 **150+ 篇获奖论文**（国赛一等 + 美赛 O/F/M 奖，2018-2026）的系统分析提炼。

---

## 两个 Skill

### `math-modeling-solver` — 解题

拿到题目不知道怎么下手？solver 帮你五步走到代码。

| 功能 | 能力 |
|------|------|
| 问题拆解 | 自动判定 12 种数学本质类型（预测/优化/机理/网络科学/生态/博弈...），含文献检索关键词生成 |
| 文献检索 | 阶段1.5：拆题后搜文献（硬上限5次搜索/5-8篇即停），中英文各半，标注期刊含金量，可跳过 |
| 模型匹配 | 95+ 场景决策矩阵，每个场景给出首选模型 + 备选 + 边界条件 + 文献支撑 |
| Cookbook | 8 本算法手册（优化/ML/评价/机理/统计/网络/聚类/博弈论） |
| 代码模板 | 22 个 Python + 7 个 MATLAB 可运行模板，含问题适配注释 |
| Playbook | 12 本完整例题走通（国赛 9 + 美赛 3），拆题到代码全流程 |
| 美赛专项 | 从模型命名升级到**四层概念升维**、Memo/Letter 框架、Our Work 流程图、删失反演（Dirichlet+Sigmoid+HMC）与反事实仿真 |

### `math-modeling-paper` — 写作

建模做完了不会写论文？paper 帮你从空白页到排版完成。

| 功能 | 能力 |
|------|------|
| 概念升维 | **四层概念升维与理论命名**（主悖论/现象/机制对立/反直觉指标反转/自定义指标）+ **三锚定律**（数学锚+证据锚+叙事锚）+ A–F 题概念词典 |
| 结构模板 | 国赛/美赛双赛道标准结构（含 COMAP ≤25 页硬规与文末独立 AI 报告页码隔离） |
| 摘要指导 | 中英双语模板 + 获奖实例 |
| 文献查阅 | 检索策略（含硬上限警告）、期刊含金量分级（SCI Q1-Q4 + 中文核心）、引用格式速查（GB/T 7714/APA/IEEE）、参数溯源 |
| 题型策略 | A/B/C/D/E/F 六题型差异化写作策略 |
| 模型检验 | 灵敏度分析/误差分析/鲁棒性检验方法论 |
| 图表代码 | 六种流程图风格 + 数据图/伪代码规范 + 附录要求 |
| 句式库 | 中英双语学术句式，按章节组织 |
| Memo/Letter | 美赛 B-F 题一页 Memo/Letter 格式模板 |
| 去 AI 味 | 八类 AI 写作痕迹识别 + 真实感注入 + 英文专项 + **真概念升维 vs 伪高大上边界协议** |
| 自审框架 | 四轮系统性自审（论证逻辑→章节结构→表述质量→格式规范），含 Claim-Evidence、**Concept-Anchor 锚定**与**方法/口径/实体事实核查** |
| 英文润色 | 中→英三阶段转换 + 动词强度校准 + 句长控制 + Results/Discussion 分离 + 沙漏结构 |
| 图表策略 | Figure Contract（做图前定论证逻辑）+ 发表级 matplotlib 配置 + PDF/PNG 双格式导出 + **多模态视觉审图闭环** |
| 排版检查 | LaTeX/Word 检查清单 |

---

## 安装

### 方式一：`npx skills add`（推荐）

```bash
# 安装全部两个 skill（推荐全局 -g）
npx skills add lengker/math-modeling-skills --skill '*'

# 或单独安装
npx skills add lengker/math-modeling-skills --skill math-modeling-solver
npx skills add lengker/math-modeling-skills --skill math-modeling-paper
```

### 方式二：手动安装（支持 Antigravity / Codex / Claude Code）

```bash
# 1. 克隆到临时目录
git clone https://github.com/lengker/math-modeling-skills.git /tmp/math-modeling-skills

# 2. 复制两个 skill 到你的全局 skills 目录（按所用工具二选一或多端软链接）：
#   - Antigravity 全局：~/.gemini/config/skills/（推荐先放 ~/.agents/skills/ 再软链接）
#   - Codex 全局：~/.codex/skills/
#   - Claude Code 全局：~/.claude/skills/
mkdir -p ~/.gemini/config/skills
cp -r /tmp/math-modeling-skills/skills/math-modeling-solver ~/.gemini/config/skills/
cp -r /tmp/math-modeling-skills/skills/math-modeling-paper ~/.gemini/config/skills/

# 3. 清理
rm -rf /tmp/math-modeling-skills
```

> **为什么不能直接 clone 到 skills 根目录？** 各 Agent 只会扫描 `<skills-root>/<name>/SKILL.md`（一层目录），且**请务必将 `math-modeling-solver` 与 `math-modeling-paper` 并列放在同一 `skills/` 目录**，以保证跨 skill 相对引用（`literature-review.md`、`conceptual-framing.md`）生效。

---

## 工作流

```
拿到赛题
  |
  v
math-modeling-solver
  |-- 阶段1: 拆题分析（12 种问题类型判定 + 检索关键词生成）
  |-- 阶段1.5: 文献检索（硬上限5次搜索，中英文各半，找到5-8篇即停，可跳过）
  |-- 阶段2: 模型匹配（查决策矩阵 + 文献支撑 + 加载 Cookbook）
  |-- 阶段3: 算法展开 + 代码生成（加载模板填入参数）
  |-- 阶段4: 论文衔接 -> 输出 [PAPER_READY] 草稿片段
  |
  v
math-modeling-paper
  |-- Step 0: 检测 [PAPER_READY] 信号
  |-- Step 1: 确定比赛类型和写作阶段
  |-- Step 2: 加载对应指南（含文献综述写作）
  |-- Step 3: 逐章写作指导
  |
  v
交卷
```

---

## 文件结构

```
math-modeling-skills/
|-- README.md
|-- skills/
    |-- math-modeling-paper/
    |   |-- SKILL.md
    |   |-- references/
    |       |-- abstract-writing.md        (摘要模板 + 获奖实例)
    |       |-- common-phrases.md          (中英学术句式库)
    |       |-- conceptual-framing.md      (概念升维与理论命名：四层框架 + 三锚定律 + A-F 词典)
    |       |-- cumcm-guide.md             (国赛各章节写法)
    |       |-- de-ai-writing.md           (去 AI 味 + 真概念 vs 伪高大上边界)
    |       |-- figure-and-code-guide.md   (图表/代码/伪代码规范 + 多模态视觉审图)
    |       |-- literature-review.md       (文献检索 + 综述写作 + 引用格式)
    |       |-- mcm-icm-guide.md           (美赛各章节写法 + COMAP 25页/AI报告规范)
    |       |-- memo-writing.md            (美赛 Memo/Letter，含近年 C 题)
    |       |-- model-validation.md        (模型检验方法大全 + 贝叶斯/MCMC 诊断)
    |       |-- problem-type-strategies.md (A-F 题型策略)
    |       |-- self-review-framework.md   (四轮自审 + 概念锚定 + 方法/口径/实体核查)
    |-- math-modeling-solver/
        |-- SKILL.md
        |-- references/
            |-- problem-decomposition.md     (拆题方法论)
            |-- model-selection-matrix.md    (95+ 场景决策矩阵)
            |-- paper-bridge.md              (论文衔接规则)
            |-- mcm-specific-guide.md        (美赛专项指南)
            |-- cookbook-optimization.md     (优化：GA/PSO/SA/LP/DP)
            |-- cookbook-ml.md               (ML：XGBoost/RF/SVM/NN)
            |-- cookbook-evaluation.md       (评价：TOPSIS/AHP/熵权/模糊)
            |-- cookbook-mechanistic.md      (机理：热传导/ODE/几何/光学)
            |-- cookbook-statistical.md      (统计：假设检验/ANOVA/蒙特卡洛)
            |-- cookbook-network.md           (图论：网络流/最短路径/中心性)
            |-- cookbook-clustering.md        (聚类：层次/K-Means/DBSCAN/GMM)
            |-- cookbook-game-theory.md       (博弈：Nash/演化/Stackelberg)
            |-- code-templates/              (29 个可运行模板)
            |-- playbooks/                   (12 本端到端例题)
```

---

## 搭配 Skill

| Skill | 用途 |
|-------|------|
| `nature-figure` | 科研级图表 |
| `nature-polishing` | 美赛英文润色 |
| `xlsx` | 数据清洗分析 |
| `docx` | Word 排版输出 |
| `pdf` | PDF 合并导出 |

---

## 更新亮点（v1.5.0）

- **新增 `conceptual-framing.md`（概念升维与理论命名体系）**：从单纯给模型起缩写升级为「痛点悖论 → 现象命名 → 机制对立/反直觉指标反转/自定义指标 → 目录与全篇闭环」四层框架，配套「三锚定律」（数学锚 + 证据锚 + 叙事锚）、A–F 题专属概念词典、国赛/美赛尺度边界与 2026 MCM C 题实战复盘（已脱敏）。
- **打通双 Skill 概念与日志闭环**：`solver` 阶段 1 新增核心数学矛盾/主悖论雏形提炼，阶段 4 新增 `Concept Map` 与 AI 使用日志传递给 `paper`；`de-ai-writing.md` 新增「真概念 vs 伪高大上」护城河协议。
- **新增 M→F/O 防扣分核查与现代 C 题方法补齐**：`self-review-framework.md` 新增概念-数学锚定检查及「方法声明/指标口径/符号记号/CSV 实体/配图拼写」五项一致性核查；补齐贝叶斯/MCMC 诊断（$\hat{R}/n_{\text{eff}}/\text{PPC}/\text{LOO-IC}$）、Dirichlet+Sigmoid 软松弛 HMC、反事实仿真、残差去偏与反直觉 $R^2$ 解读。
- **修复多处内部矛盾与过期规范**：统一 COMAP 25 页上限（含 Appendix）及 `Report on Use of AI` 置末不计页数规则；修复摘要 Keywords、缩进/字体、C 题 Memo 频率、`solver` frontmatter 计数（8 Cookbook / 12 Playbook）、七步结构笔误及 `README` 安装链接与多端部署说明。

---
