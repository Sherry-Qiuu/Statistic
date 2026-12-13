# BUSIF043 · Introduction to Statistics 1 — 双语讲义

> University of Nottingham Ningbo China (UNNC) · Nottingham University Business School China
> 2026–27 Autumn Semester · Module Convenor: Dr. Hong Zhang

本仓库把课堂 PPT（含 SOLUTIONS 版）整理成**中英双语讲义**：中文讲解概念，英文标注课件原词，方便在英文考试中直接对号入座。

---

## 一、课程速览（来自 Module Briefing）

| 项目 | 内容 |
| --- | --- |
| **Module** | Introduction to Statistics 1 |
| **Code** | **BUSIF043**（10 credits） |
| **Assessment** | **Final Exam 100%**（无作业、无期中） |
| **Exam** | **2027 January 6, 9:30–11:30am（2 小时）**<br>Section A **10 道 MCQ（30 分，每题 3 分）** + Section B **5 道计算大题（70 分）**<br>**考 L2–L10 的内容（L1 不在范围内）** |
| **Pass mark** | **40 / 100**（低于 40 需参加 summer resit） |
| **公式与表格** | **Formulae sheet 与概率分布表随卷提供**，不需要默写公式 |
| **Calculator** | 仅限 **approved list**（如 Casio FX-82 系列）；使用未批准计算器 → **zero mark + academic misconduct** |
| **教材** | Camm et al. (2024) *Statistics for Business & Economics*, 15th ed., Cengage |

> 公式表是发的，所以考的是 **"看到题知道该用哪个公式"**，不是背公式。讲义里的公式请当作"识别清单"来记。

---

## 二、讲义目录

### 讲义（按课堂顺序）

| Lecture | 主题 | 讲义 |
| --- | --- | --- |
| 1 | Introduction to Data and Statistics · Data Visualization | [01 · 数据与统计入门](lectures/01-intro-data-and-statistics.md) |
| 2 | Descriptive Statistics (Part One) · Location & Variability | [02 · 描述统计（一）](lectures/02-descriptive-statistics-part-1.md) |
| 3 | Descriptive Statistics (Part Two) · Covariance & Correlation | [03 · 描述统计（二）](lectures/03-descriptive-statistics-part-2.md) |
| 4 | Conditional Probability and Bayes' Theorem | [04 · 概率与贝叶斯](lectures/04-introduction-to-probability.md) |
| 5 | Discrete Probability Distributions | [05 · 离散概率分布](lectures/05-discrete-probability-distributions.md) |
| 6 | Continuous Probability Distributions | [06 · 连续概率分布](lectures/06-continuous-probability-distributions.md) |
| 7 | Sampling and Sampling Distributions | [07 · 抽样与抽样分布](lectures/07-sampling-and-sampling-distributions.md) |
| 8 | Estimation and Confidence Intervals | [08 · 置信区间估计](lectures/08-confidence-interval-estimation.md) |
| 9 | Hypothesis Tests (Part One) | [09 · 假设检验（一）](lectures/09-hypothesis-tests-part-1.md) |
| 10 | Hypothesis Tests (Part Two) | [10 · 假设检验（二）](lectures/10-hypothesis-tests-part-2.md) |
| 11 | Revision and Preparation for Final Exam | [11 · 复习与考试准备](lectures/11-revision.md) |

### 工具与练习

| 文件 | 内容 |
| --- | --- |
| [reference/module-briefing.md](reference/module-briefing.md) | 课程说明会整理：考核结构、时间表、计算器清单、Do / Don't |
| [reference/formula-cheatsheet.md](reference/formula-cheatsheet.md) | **公式速查表**：L1–L10 全部核心公式一页打包 |
| [practice/h0-ha-drill.md](practice/h0-ha-drill.md) | **H₀ / Hₐ 专项练习**：16 题 + 答案 + 关键词对照 |
| [seminar/seminar-02-solutions.md](seminar/seminar-02-solutions.md) | Seminar 2 参考答案（连续分布 + 抽样分布） |

---

## 三、这套讲义怎么用

**1. 先读"本讲主线"，再看正文。**
每个讲义开头都有一句主线总结，那是最重要的东西；正文是支撑它的细节。

**2. 英文关键词用粗体标出，中文是解释。**
考试是英文卷，所以**认得出英文术语**比记住中文更重要。看到 `standard error` 要能立刻反应"σ/√n"，而不是先翻译成中文。

**3. 每讲末尾的"易错点"值得优先看。**
那些是最高频的失分位置，通常 3–8 条，考前扫一遍性价比最高。

**4. 配合 4 套 mock exam papers 使用。**
Moodle 上 Oct 19 起提供 **4 sets of mock exam papers and solutions**。**看懂 ≠ 会做**——模拟卷是唯一能暴露"看懂了但做不出来"的工具。

---

## 四、学习路线（前后依赖）

```
L1  数据与图表
     ↓ 判断数据类型（categorical / quantitative）
L2  描述统计（一）：mean, s, IQR, boxplot      ← n−1 自由度在此出现
     ↓
L3  描述统计（二）：z-score, Chebyshev, covariance, correlation
     ↓
L4  概率与贝叶斯：条件概率 → 全概率 → 后验更新
     ↓
L5  离散分布：binomial, Poisson               ← np(1−p) 在此出现
     ↓
L6  连续分布：normal, z 查表                  ← empirical rule 在此兑现
     ↓
L7  抽样分布：x̄ 的分布，SE = σ/√n
     ↓
L8  置信区间：x̄ ± z·SE
     ↓
L9  假设检验：z = (x̄ − μ₀)/SE                ← 同一个 z，换成判断用途
     ↓
L10 假设检验（二）：σ unknown → t、比例检验、两总体
```

**三条最重要的纵向线索：**

1. **z 出现三次**：L3（描述位置）→ L6（查表算概率）→ L7/L8/L9（抽样与推断）。**分母从 σ 变成 σ/√n，逻辑不变。**
2. **n − 1 出现三次**：L2（sample variance）→ L3（s_xy）→ L8/L10（t 分布 df）。**同一个自由度概念。**
3. **np(1−p) 出现三次**：L5（binomial variance）→ L6（正态近似条件）→ L7（p̄ 的标准误）。

---

## 五、说明

- **L1–L11 已全部整理完毕**（L11 是复习课，含考试说明 + 5 道样题全解）。
- 讲义中的例题数字均与课件（SOLUTIONS 版）核对过；如与你的 PPT 版本有差异，**以你手上的 PPT 为准**。
- 少数课件页面存在排版笔误（例如 L2 的 Key Formulas 页把 Population Mean 写成了 x̄），讲义中已按数学上正确的形式写出，并在对应位置注明。

---

## 六、考前必读

**Section B 的五道大题 = 五个主题**（课件第 13 页）：

| # | 主题 | 对应讲义 |
| --- | --- | --- |
| 1 | **Descriptive Statistics: Numerical Measures** | [02](lectures/02-descriptive-statistics-part-1.md) · [03](lectures/03-descriptive-statistics-part-2.md) |
| 2 | **Conditional Probability and Bayes' Theorem** | [04](lectures/04-introduction-to-probability.md) |
| 3 | **Discrete and Continuous Probability Distributions** | [05](lectures/05-discrete-probability-distributions.md) · [06](lectures/06-continuous-probability-distributions.md) |
| 4 | **Sampling Distributions and Interval Estimations** | [07](lectures/07-sampling-and-sampling-distributions.md) · [08](lectures/08-confidence-interval-estimation.md) |
| 5 | **Hypothesis Tests about Mean and Proportion** | [09](lectures/09-hypothesis-tests-part-1.md) · [10](lectures/10-hypothesis-tests-part-2.md) |

**另有**：[H₀/Hₐ 专项练习](practice/h0-ha-drill.md) · [公式速查表](reference/formula-cheatsheet.md) · [考试说明整理](reference/module-briefing.md)

---

## 七、License / 使用范围

个人学习整理，非官方教材。内容基于课堂 PPT 与 Camm et al. (2024) 教材，版权归原作者与出版社所有，仅供复习参考。

---

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
