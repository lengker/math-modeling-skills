# 概念升维与理论命名指南（Conceptual Framing & Naming）

> **核心定位**：把"普通的题目复述 + 算法流水账"升级为"顶刊级学术叙事"。
> 在美赛（MCM/ICM）中，仅给模型起缩写（如 `CHAMPS`）只是**入门级包装**；真正让论文从 **S/H 奖跃升至 M/F/O 奖** 的关键能力，是把**题目矛盾、隐含变量、实验现象、反直觉指标与新机制**系统性地提炼为**有数学锚定的学术概念**，并编织成贯穿全篇的叙事主线（Golden Thread）。

---

## 一、两赛尺度边界（先看赛道，绝不乱用）

| 维度 | 美赛 MCM/ICM | 国赛 CUMCM |
|---|---|---|
| **是否需要概念升维** | **强烈推荐（核心加分项）** | **克制使用（服务严谨性，忌花哨）** |
| **命名风格** | 学术术语 + 精准隐喻（如 *Variance Gap*、*R-Squared Paradox*、*Survivor's Fog*） | 纯严谨理工/统计术语（如「方差稀释效应」「不对称可辨识性」「静态偏置残差」） |
| **忌讳** | 只有壳子没有公式的空洞"民科造词" | 出现小说/网文感过重的外号（如「星途测不准」「幸存者迷雾」） |
| **数量预算** | 全篇 **1 个主悖论/主矛盾 + 3–6 个核心派生概念** | 全篇 **1–3 个严谨机制术语**即可 |

---

## 二、铁律：三锚定律（The Three-Anchor Law）

**每个自造概念/命名必须同时通过以下三关，缺一不可——否则立即删除，改回平实描述！**

1. **数学锚（Mathematical Anchor）**
   必须对应一个明确的**公式、不等式、统计量、概率分布或几何约束**。
   - ✅ *Variance Gap* $\leftrightarrow$ 评委分 $\sigma_G^2 \approx 0$（窄区间类高斯）vs 粉丝票 $\sigma_V^2 \gg 0$（幂律长尾）。
   - ✅ *Performance Premium* $\leftrightarrow$ $\beta_{i,t} = \bar{v}_{i,t} - \hat{f}(\mathbf{z}_i)$（观测潜票减去静态特征预测基线的残差）。
   - ❌ *"Harmony Quantum Effect"* $\leftrightarrow$ 找不到对应公式或量纲，属于典型 AI 空洞造词。

2. **证据锚（Empirical Anchor）**
   必须绑定至少一个**可核验的图表、定量指标、统计检验或历史案例**。
   - ✅ *"Amplifier vs. Equalizer" Paradigm* $\leftrightarrow$ 跨规则反事实仿真分歧率 $58.5\%$（Fig. 6）+ 争议案例表（Table 2）。
   - ❌ *"Systemic Instability Paradigm"* $\leftrightarrow$ 既没算分歧率也没给对比图。

3. **叙事锚（Narrative Anchor & Golden Thread）**
   概念不能"生完就扔"，必须形成**首尾呼应的闭环**，且**全文固定用同一个词**（不要同义词漂移，见 `de-ai-writing.md` 第 8 类）：
   ```
   Summary Sheet（首次抛出主悖论 + 2–3 个核心概念 + 量化战果）
        ↓
   1.2 Motivation（从数学根因拆解主悖论：如 Variance Gap + Dilution Effect）
        ↓
   Task 1–4 章节标题与结果分析（每个 Task 沉淀 1–2 个现象/机制/指标概念）
        ↓
   Memorandum（用非技术语言复用主悖论与核心隐喻，向决策者讲故事）
        ↓
   Conclusion（回扣主悖论：说明我们的框架如何从数学上化解了它）
   ```

---

## 三、四层概念升维框架（贯穿解题到写作）

不要把命名拖到完稿前最后一小时硬拗，而是在建模推进中按四层逐级提炼：

```
Layer 1: 痛点与矛盾升维  ──→  在 solver 阶段 1 + paper 1.2 Motivation 完成
Layer 2: 现象与结果命名  ──→  在 Task 结果图表产出后完成（从图里挖理论）
Layer 3: 机制对立与指标反转 ─→ 在对比实验 / 特征归因 / 方案设计中完成
Layer 4: 标题与结构映射  ──→  在 Summary / 目录 / Memorandum / Conclusion 闭环
```

### Layer 1：痛点与矛盾升维（把"题目背景"变成"悖论 / 困境 / 鸿沟"）

**普通写法**：*"Some contestants have low judge scores but many fans, so they win unfairly."*
**升维写法**：用**代表性案例 / 核心冲突**定义主悖论，再拆成 2 个**可量化的数学根因**。

| 命名原型 | 英文模板 | 适用场景 | 示例 |
|---|---|---|---|
| **案例悖论型** | `The "[Case/Entity] Paradox"` | 题目给出极具争议的经典异常案例 | *The "Jerry Rice Paradox"*（低技高流胜出） |
| **指标悖论型** | `The "[Metric] Paradox"` | 两个本应正相关的指标出现反直觉背离 | *The "Efficiency–Resilience Paradox"* |
| **双元困境型** | `The "[A] vs. [B]" Dilemma` | 两种核心价值存在结构性冲突 | *The "Skill vs. Stardom" Dilemma* |
| **结构鸿沟型** | `The [Property] Gap / Mismatch` | 两个输入信号的方差、尺度或熵极度不匹配 | *The Variance Gap*（$\sigma_V^2 \gg \sigma_G^2$） |
| **机制陷阱型** | `The [Verb/Noun] Effect / Trap` | 现有规则导致的系统性扭曲或退化 | *The Dilution Effect*（高熵淹没低熵） |

### Layer 2：现象与结果命名（从图表和数字中"造词立论"）

当代码跑出图表后，**多问一句："这个几何形状或统计不对称性，本质上像物理学、经济学或信息论里的什么现象？"**

| 常见图表/数据特征 | 平庸描述（扣分/平淡） | 升维命名（+ 必须附带的数学解释） |
|---|---|---|
| 未观测潜变量 / 删失数据 | Missing fan vote data | *The "Dark Matter" of [Domain]*（仅能通过外部引力/淘汰观测反演） |
| 早期平稳、后期陡增的曲线 | The curve rises fast after week 4 | *The "Underdog" Surge*（凸性动量跃迁，Rank 为滞后指标、潜变量为领先指标） |
| 强项方差大、弱项方差小 | Winners have wider error bars | *The "Uncertainty Principle" of [Domain]* / *Opacity of Success ("Survivor's Fog")* vs *Transparency of Defeat* |
| 总和为 1 约束下头部挤压中游 | Mid-tier shares stay in a tight range | *The Zero-Sum Squeeze Effect*（单纯形 $\sum v_i = 1$ 形成窄"生存走廊"） |
| 参数过阈值后系统骤变 | Output drops sharply past $x_0$ | *The Tipping-Point Cliff* / *Regime-Shift Threshold* |
| 小扰动被链式放大 | Errors grow over time/hops | *The Cascading Amplification Effect* / *Bullwhip Drift* |

### Layer 3：机制对立范式 + 反直觉指标反转 + 派生指标命名

#### 3.1 二元机制对立范式（Binary Paradigm Contrast）

美赛极常要求对比规则 A 与规则 B、主体 A 与主体 B。**不要只说 "A is better than B"，要把两者的角色提炼成一组对称隐喻**：

| 对比对象 | 对称命名模板 | 示例 |
|---|---|---|
| 百分比制 vs 排名制 | `The "[Role A] vs. [Role B]" Paradigm` | *"Amplifier vs. Equalizer" Paradigm*（百分比 = *Fan Emotion Amplifier*；排名 = *Skill Equalizer*） |
| 评委 vs 粉丝 | `[X]-Aware vs. [Y]-Centric` | *Context-Aware*（评委按行业校准）vs *Persona-Centric*（粉丝看人设） |
| 连续加权 vs 序数映射 | `[Math Property A] vs. [Math Property B]` | *Cardinal Information Preservation* vs *Ordinal Variance Standardization* |
| 规则兜底层 | `Quality High-Pass Filter` / `Safety Valve` | 条件评委拯救机制：技术差距 $|G_1-G_2|>\delta$ 时介入过滤 |
| 算法 + 人工协同 | `Algorithmic Screening + Human Final Judgment` | 先残差去偏净化票池，再由专家行使最终裁量权 |

#### 3.2 反直觉指标反转法（Counter-Intuitive Reframing）★ 高分绝技

新手跑出"低 $R^2$、不显著的 $p$ 值、或者性能不如预期"时，第一反应是慌张换模型硬刷指标。**高水平队伍会先检查：这个"不好看"的数字，是否恰恰揭示了更深刻的本质？**

> **经典案例：The "R-Squared Paradox"（可预测性即偏见）**
> - **实验事实**：用完全相同的静态身份特征（年龄、行业、姓名、舞伴）预测评委分得 $R_J^2 = 0.21$，预测粉丝票得 $R_F^2 = 0.84$。
> - **平庸反应**：*"Our judge model failed with low $R^2 = 0.21$."*
> - **反直觉反转**：
>   - **低 $R_J^2 = 0.21$ 并非失败，而是评委公正的证据**——静态标签预测不了评委分，说明评委看的是舞台上的动态表现（*Performance-Driven*）。
>   - **高 $R_F^2 = 0.84$ 暴露了系统性身份偏置**——音乐尚未响起，84% 的人气方差已被静态出身锁定（*Profile-Bias* / *"census of fame"*）。
>   - **金句收束**：*"Judges vote for performance, while fans vote for persona."*

> **适用前提（防狡辩红线）**：只有当**业务逻辑和数学方向严格支持**时才能反转！若是预测明日股价 $R^2 = 0.21$，那就是预测力不足，绝不能强行说成"市场公正"（除非结合有效市场假说并给出对照基准验证）。

#### 3.3 自定义核心指标命名（把"残差/差值/加权分"升维为可解释概念）

| 原始数学量 | 乏味叫法 | 高辨识度命名（带精准定义） |
|---|---|---|
| $\beta_{i,t} = \bar{v}_{i,t} - \hat{f}(\mathbf{z}_i)$ | residual（残差） | **Performance Premium**（表现溢价：超越先天基线的增量支持） |
| 静态特征预测值 $\hat{f}(\mathbf{z}_i)$ | predicted score | **Baseline Fame / Ascribed Status**（先天基线 / 先赋地位） |
| $VI_{\text{Name}}^{(F)} - VI_{\text{Name}}^{(J)}$ | importance gap | **Fame Premium / Traffic Effect**（名气溢价 / 流量效应） |
| $CI_i = 1 - \frac{\text{Var}(v_i)}{\max_k \text{Var}(v_k)}$ | normalized variance | **Certainty Index (CI)**（确定性指数） |
| $\frac{1}{T}\sum \mathbb{I}(E_{A,t} \neq E_{B,t})$ | mismatch ratio | **Systemic Divergence Indicator**（系统分歧指标） |

### Layer 4：章节标题升维模板（让目录本身就在讲故事）

评委扫读 `Contents` 的 10 秒内就能判断论文水平。将平庸标题改为 **`[动作/框架] : [核心概念/隐喻]`** 的双段式结构：

| 章节 | 平庸目录标题 ❌ | 升维目录标题 ✅ |
|---|---|---|
| 引言动机 | `1.2 Problem Analysis` | `1.2 Motivation: The Statistical Paradox of "Skill vs. Stardom"` |
| 数据清洗 | `3 Data Preprocessing` | `3 Domain-Informed Data Preprocessing and Exploratory Analysis` |
| 潜变量任务 | `4 Model 1: Bayesian Model` | `4 Task 1: Reconstructing Latent Vote Distributions via Bayesian Inference` |
| 结果分析 | `4.3 Results of Model 1` | `4.3 Spatio-Temporal Dynamics and the "Uncertainty Principle"` |
| 对比任务 | `5 Model 2: Rule Comparison` | `5.2 Systemic Divergence: The "Amplifier vs. Equalizer" Paradigm` |
| 归因任务 | `6.2 Feature Importance` | `6.2 The "R-Squared Paradox": Predictability as Bias` |
| 机制设计 | `7 Model 3: New Scoring System` | `7 Task 4: Designing a Fair Play System via Bias-Correction (BCM)` |

---

## 四、A–F 题专属概念词典（跨学科灵感库）

> 借用成熟学科的经典概念时，**必须确保数学结构真正同构**，切勿生搬硬套。

| 题型 | 领域 | 常用高质感概念与跨学科借喻（附数学对应） |
|---|---|---|
| **A 题** | 连续/物理 | *Damping Threshold*（阻尼阈值）、*Phase Transition*（相变临界点）、*Thermal/Energy Bottleneck*（热/能瓶颈）、*Asymptotic Equilibrium*（渐近均衡）、*Hysteresis Loop*（滞后回线）、*Sensitivity Regime*（敏感区） |
| **B 题** | 离散/组合 | *Combinatorial Bottleneck*（组合瓶颈）、*Safety Valve*（安全阀）、*High-Pass / Low-Pass Filter*（滤波效应）、*Greedy Myopia*（贪心短视）、*Buffer Evaporation*（缓冲蒸发）、*Pareto Frontier Trade-off*（帕累托权衡） |
| **C 题** | 数据洞察 | *Dark Matter / Censored Signal*（暗数据/删失信号）、*Variance Gap & Dilution Effect*（方差鸿沟与稀释效应）、*R-Squared Paradox*（$R^2$ 悖论）、*Survivor's Fog*（幸存者迷雾）、*Performance Premium*（表现溢价）、*Data Dominance*（数据主导：似然覆盖先验）、*Profile-Bias*（画像偏置） |
| **D 题** | 网络/运筹 | *Cascading Fragility*（级联脆弱性）、*Critical Bridge / Chokepoint*（关键咽喉）、*Redundancy Dividend*（冗余红利）、*Congestion Phase Transition*（拥堵相变）、*Load-Shedding Resilience*（卸载韧性）、*Braess-like Paradox*（类布雷斯悖论） |
| **E 题** | 生态/环境 | *Carrying-Capacity Cliff*（承载力悬崖）、*Ecological Debt*（生态债务）、*Trophic Cascade*（营养级联）、*Regime Shift / Irreversibility*（不可逆稳态跃迁）、*Resilience Corridor*（韧性走廊）、*Carbon-Equity Gap*（碳公平鸿沟） |
| **F 题** | 宏观政策 | *Matthew Effect*（马太效应/累积优势）、*IIA Restoration*（无关选项独立性恢复）、*Tragedy of the Commons*（公地悲剧）、*Incentive Compatibility*（激励相容）、*Ascribed vs. Achieved Status*（先赋 vs 自致地位）、*Policy Leakage*（政策泄漏）、*Vertical Mobility*（纵向流动性） |

---

## 五、完整实战复盘：2026 MCM Problem C（M 奖论文匿名案例）

以某篇 2026 MCM Problem C（真人秀投票公平性，*Dancing with the Stars*）获奖论文为例，展示 **1 个主悖论 + 6 个核心概念** 如何把 4 个独立子任务织成一张网：

| 层次 | 概念名称 | 数学锚（公式/指标） | 证据锚（图/表/数） | 出现位置（叙事回响） |
|---|---|---|---|---|
| **主悖论** | *The "Jerry Rice Paradox"* | 低 $G_{i,t}$ + 极高 $\bar{v}_{i,t}$ 胜出 | S2 Jerry Rice、S27 Bobby Bones | Summary → 1.1 → 5.3 → 10 |
| **数学根因** | *Variance Gap & Dilution Effect* | $\sigma_G^2 \approx 0$ vs $\sigma_V^2 \gg 0 \Rightarrow \sigma_{\text{total}}^2 \approx \sigma_V^2$ | 1.2 + 5.2 方差分解 | 1.2 → 2.1 → 5.2 → Memo |
| **潜变量** | *"Dark Matter" & Uncertainty Principle ("Survivor's Fog")* | $CI_i = 1 - \frac{\text{Var}(v_i)}{\max_k \text{Var}(v_k)}$；胜者开下界 vs 败者紧上界 | Fig. 5 热力图 + PPC $98.7\%$ | Summary → 4.3.2 → 9.1 → Memo |
| **机制对比** | *"Amplifier vs. Equalizer" Paradigm* | $U_{PM}$（基数加权）vs $U_{RM}$（序数截断 $[1,N]$） | 分歧率 $58.5\%$（Fig. 6） | Summary → 5.2 → Memo → 10 |
| **指标反转** | *The "R-Squared Paradox"* | $R_J^2 = 0.21$ vs $R_F^2 = 0.84$；置换重要性 $VI_j$ | Fig. 7 哑铃+象限图 | Summary → 6.2 → 6.4 → Memo |
| **创新指标** | *Performance Premium & Matthew Effect Circuit Breaker* | $\beta_{i,t} = \bar{v}_{i,t} - \hat{f}(\mathbf{z}_i)$；$U^{\text{new}} = 0.5 g^{\text{norm}} + 0.5 v^{\text{corr}}$ | 高技低名夺冠 $17.6\% \to 35.3\%$ | Summary → 7.2 → 7.3 → Memo |

> **关键防雷启示（M 奖冲 F/O 奖的最后一步）**：
> 概念包装极其精彩，但切忌让概念跑在数据和事实前面！务必在完稿前核对：
> 1. **概念与指标口径严格一致**：例如 PPC $98.7\%$ 是「模拟复现历史淘汰顺序的比例」，在 Summary 中不要为了修辞写成「恢复了 98.7% 的缺失指标」；
> 2. **方法声明与正文实现一致**：若 1.4 写了 *SHAP Value Analysis*，Task 3 就不能只跑 *Permutation Importance*；
> 3. **命名案例与原始 CSV 一一核对**：凡是正文点名的争议人物、赛季、年份或地区，必须用代码从官方数据集查实，绝不凭 LLM 记忆跨季张冠李戴；
> 4. **克制引号与破折号**：每造一个新概念仅在首次引入时加引号与定义，后文直接作为正式术语使用，避免全篇密布双引号与 `—`（em dash）。

---

## 六、真概念升维 vs 伪高大上（与 `de-ai-writing.md` 的边界协议）

| 特征 | ✅ 真概念升维（保留并强化） | ❌ 伪高大上 / AI 腔（必须删除） |
|---|---|---|
| **数学支撑** | 有明确公式、不等式或统计指标锚定 | 纯形容词/玄学名词，删掉后不损失任何信息 |
| **首次出现** | 立即跟精准定义 + 数值/图表引用 | 突然抛出，既不解释也不量化 |
| **数量密度** | 全篇 1 主悖论 + 3–6 核心概念 | 每段造 3 个新词，通篇大词轰炸 |
| **术语稳定** | 全文固定叫 *Performance Premium* | 在 *Skill Bonus / Talent Delta / Merit Surplus* 间乱跳 |
| **举例** | *"The R-Squared Paradox: $R_J^2=0.21$ reflects performance-driven judging, whereas $R_F^2=0.84$ indicates profile-bias."* | *"Crucially, our groundbreaking framework sheds remarkable light on the holistic nexus of paradigm-shifting synergy."* |

---

## 七、快速自检：Concept Map（概念地图表）

在 `math-modeling-solver` 阶段 4 传给 `math-modeling-paper` 前，以及 `paper` 第一轮自审时，填写此表：

```markdown
| # | 概念名称（英文） | 层级 | 数学锚（公式/指标） | 证据锚（图/表/数值） | 贯穿章节 |
|---|---|---|---|---|---|
| 1 | The "[X] Paradox" | L1 主悖论 | ... | ... | Summary / 1.2 / 5 / Memo / 10 |
| 2 | ... | L2 现象 | ... | ... | ... |
| 3 | ... | L3 机制/指标 | ... | ... | ... |
```

- [ ] 全篇核心概念总数控制在 **4–7 个**（不过载、不稀薄）？
- [ ] 每个概念的「数学锚」和「证据锚」均已填实（无空白）？
- [ ] 主悖论在 **Summary、Introduction、对应 Task、Memo（如有）、Conclusion** 至少出现 3 处且口径一致？
- [ ] 国赛论文已自动剥离花哨隐喻，仅保留严谨学术术语？
