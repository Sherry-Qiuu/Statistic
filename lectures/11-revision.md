# Lecture 11 · Revision and Preparation for Final Exam

> **本讲主线**：不是新知识，而是**考试说明书 + 五道样题**。这五道题正好对应 Section B 的五道大题主题，是全课**最接近真题**的材料。

**Reading**：无（复习课）
**内容**：① Final Exam Briefing ② Guidance on Preparation ③ **5 道样题 + 完整解答**

---

## 一、考试关键信息（务必记牢）

| 项目 | 内容 |
| --- | --- |
| **Exam Date/Duration** | **2027 January 6, 9:30am – 11:30am（Two Hours）** |
| **Section A** | **10 MCQs（30 marks）** |
| | 每题 **4 个选项（A/B/C/D）**，**只有 ONE correct answer** |
| | 答对 **3 分**；答错 **ZERO mark** |
| **Section B** | **5 Big Numerical Questions（70 marks）** |
| | 每题有 **3–5 个 sub-questions** |
| | **Assessed contents cover topics from Lecture 2 to 10** |
| **Full mark** | **100 = 30 + 70** |
| **Weighting** | Final exam 占**总成绩 100%**（total score = final exam score） |
| **Pass** | **≥ 40**；< 40 需 summer **resit** |

> **⭐ 最重要的一句**：**"Assessed contents cover topics from Lecture 2 to 10"**
> → **Lecture 1（数据与图表）不在考试范围内**。它是背景知识，但不会直接考。

### 考场规则

- **One INDEPENDENT written test**；对**个人学术不端零容忍**
- **除 approved calculator 外，不允许任何数字设备**
- 需带：**student ID card、pencils（2B or HB）、eraser、pens、calculator**
- **Section A 答案全部转到 MCQ Answer Card（用铅笔涂圈）**
- **Section B 答案全部写在 Answer Booklet**
- **Formulae Sheet and Probability Distributions Table（Appendix）随卷提供** —— 与 Moodle 上的 Mock Exams 一致
- **提前 10–15 分钟到场**；仔细核对**考试时间与地点**

### 计算器（同前）

允许：Aurora HC133 / Casio HS-5D / Deli-DL1654 / Sharp EL-233；Aurora AX-582 / **Casio FX82 ES plus A** / FX83 / FX85 / FX350 / Sharp EL-531 / Texas BA II+ / TI-30。

**使用未批准计算器 → zero mark + academic misconduct + 没收计算器。**

---

## 二、Section B 五大主题（第 13 页）

| # | 主题 | 对应讲义 |
| --- | --- | --- |
| **1** | **Descriptive Statistics: Numerical Measures** | [02](02-descriptive-statistics-part-1.md) · [03](03-descriptive-statistics-part-2.md) |
| **2** | **Conditional Probability and Bayes' Theorem** | [04](04-introduction-to-probability.md) |
| **3** | **Discrete and Continuous Probability Distributions** | [05](05-discrete-probability-distributions.md) · [06](06-continuous-probability-distributions.md) |
| **4** | **Sampling Distributions and Interval Estimations** | [07](07-sampling-and-sampling-distributions.md) · [08](08-confidence-interval-estimation.md) |
| **5** | **Hypothesis Tests about Mean and Proportion** | [09](09-hypothesis-tests-part-1.md) · [10](10-hypothesis-tests-part-2.md) |

> **注意第 13 页只列了 5 个主题，正好对应 Section B 的 5 道大题。**
> **所以 Section B 的题号与主题基本是一一对应的（Q11–Q15）。**

---

## 三、五道样题全解

### Q1. Numerical Measures of Location and Variability

#### Q1(a) 求 80th percentile

**数据**：15, 20, 22, 18, 25, 19, 30, 32, 26, 16（n = 10）

**Step 1** 升序排列：

| Value | 15 | 16 | 18 | 19 | 20 | 22 | 25 | 26 | 30 | 32 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Position** | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |

**Step 2** 位置：

$$L_{80} = \frac{80}{100}(10+1) = \mathbf{8.8}$$

**Step 3** 插值（8.8 在第 8 位 26 与第 9 位 30 之间，小数部分 0.8）：

$$26 + 0.8(30 - 26) = \mathbf{29.2}$$

> **80th percentile = 29.2**

#### Q1(b) 求 Q₁、Q₃，并找出 outliers

**数据**（12 个起薪，已排序）：5710, 5755, 5850, 5880, 5880, 5890, 5920, 5940, 5950, 6050, 6130, 6325

$$L_{25} = \frac{25}{100}(12+1) = 3.25 \;\Rightarrow\; Q_1 = 5850 + 0.25(5880-5850) = \mathbf{5857.5}$$

$$L_{75} = \frac{75}{100}(12+1) = 9.75 \;\Rightarrow\; Q_3 = 5950 + 0.75(6050-5950) = \mathbf{6025}$$

$$IQR = Q_3 - Q_1 = 6025 - 5857.5 = \mathbf{167.5}$$

**离群值判据**：

$$\text{Lower Limit} = 5857.5 - 1.5(167.5) = \mathbf{5606.25}$$

$$\text{Upper Limit} = 6025 + 1.5(167.5) = \mathbf{6276.25}$$

> **没有任何薪资 < 5606.25**；**只有 6325 > 6276.25** → **6325 是 outlier**

---

### Q2. Covariance and Correlation Coefficient

**数据**（10 周广告数 x 与销售额 y）：

| xᵢ | 2 | 5 | 1 | 3 | 4 | 1 | 5 | 3 | 4 | 2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| yᵢ | 50 | 57 | 41 | 54 | 54 | 38 | 63 | 48 | 59 | 46 |

**Step 1 两个均值**

$$\bar{x} = \frac{30}{10} = \mathbf{3} \qquad \bar{y} = \frac{510}{10} = \mathbf{51}$$

**Step 2 计算表**

| xᵢ | yᵢ | xᵢ − x̄ | yᵢ − ȳ | (xᵢ − x̄)(yᵢ − ȳ) | (xᵢ − x̄)² | (yᵢ − ȳ)² |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 50 | −1 | −1 | 1 | 1 | 1 |
| 5 | 57 | 2 | 6 | 12 | 4 | 36 |
| 1 | 41 | −2 | −10 | 20 | 4 | 100 |
| 3 | 54 | 0 | 3 | 0 | 0 | 9 |
| 4 | 54 | 1 | 3 | 3 | 1 | 9 |
| 1 | 38 | −2 | −13 | 26 | 4 | 169 |
| 5 | 63 | 2 | 12 | 24 | 4 | 144 |
| 3 | 48 | 0 | −3 | 0 | 0 | 9 |
| 4 | 59 | 1 | 8 | 8 | 1 | 64 |
| 2 | 46 | −1 | −5 | 5 | 1 | 25 |
| **Σ** | | **0** | **0** | **99** | **20** | **566** |

**Step 3 三个统计量**

$$s_{xy} = \frac{99}{10-1} = \mathbf{11}$$

$$s_x = \sqrt{\frac{20}{9}} \approx \mathbf{1.49} \qquad s_y = \sqrt{\frac{566}{9}} \approx \mathbf{7.93}$$

$$r_{xy} = \frac{11}{(1.49)(7.93)} \approx \mathbf{0.93}$$

**Interpretation**：**很强的正线性关系**（strong positive linear association）。r 在 −1 与 +1 之间，越接近 +1 越强。

> **⚠️ 记得写** **correlation ≠ causation**。

---

### Q3. Application of Bayes' Theorem（垃圾邮件过滤）

**设定**：
- **P(spam) = 0.10**（1 in every 10 messages is spam），**P(ham) = 0.90**
- **Table 1**：P(word | **spam**)
- **Table 2**：P(word | **ham**)

| Word | **P(w \| spam)** | **P(w \| ham)** |
| --- | --- | --- |
| shipping! | 0.051 | 0.0015 |
| today! | 0.045 | 0.0022 |
| here! | 0.034 | 0.0022 |
| **available** | **0.014** | **0.0041** |
| **fingertips!** | **0.014** | **0.0011** |

#### （1）出现 "available" 时，是 spam 的概率？

$$P(\text{spam} \mid \text{available}) = \frac{(0.10)(0.014)}{(0.10)(0.014) + (0.90)(0.0041)} = \frac{0.0014}{0.0014 + 0.00369} = \mathbf{0.275}$$

#### （2）出现 "fingertips!" 时，是 spam 的概率？

$$P(\text{spam} \mid \text{fingertips!}) = \frac{(0.10)(0.014)}{(0.10)(0.014) + (0.90)(0.0011)} = \frac{0.0014}{0.0014 + 0.00099} = \mathbf{0.586}$$

#### （3）哪个词是更强的 spam 指标？为什么？

> **A message that includes the word *fingertips!* is more likely to be spam.**
>
> 因为 $P(\text{spam} \mid \text{fingertips!}) > P(\text{spam} \mid \text{available})$。
>
> **原因**：两个词在 spam 里出现频率**相同**（都是 0.014），但 **"available" 在正常邮件（ham）里出现得更频繁**（0.0041 vs 0.0011）。
> 所以 "available" 的**区分度更低**（discriminative power 更小）—— 它更常见于合法邮件，因此更难据此判断是 spam。

> **⭐⭐ 这题的考点不是算，而是"为什么"**：
> **先验相同时，后验的大小完全由「似然比」决定** —— 也就是 $P(w\mid spam)$ 与 $P(w\mid ham)$ 的对比。
> **"available" 的似然比 = 0.014/0.0041 ≈ 3.4；"fingertips!" 的 = 0.014/0.0011 ≈ 12.7** —— 后者强 3.7 倍。

---

### Q4. Confidence Interval Estimate for μ（σ unknown）

**数据**：42 餐的消费（香港中档餐厅），总体正态，**σ unknown**

$$\sum x_i = \$1371.72 \qquad \sum (x_i - \bar{x})^2 = 1910.98 \qquad n = 42$$

#### (a) 95% 的 margin of error

**Step 1 样本均值**

$$\bar{x} = \frac{\sum x_i}{n} = \frac{1371.72}{42} = \mathbf{\$32.66}$$

**Step 2 样本标准差**

$$s = \sqrt{\frac{\sum (x_i-\bar{x})^2}{n-1}} = \sqrt{\frac{1910.98}{41}} \approx \mathbf{6.827}$$

**Step 3 查 t**（df = 41，α/2 = 0.025）

$$t_{41,0.025} = \mathbf{2.02}$$

**Step 4 算 ME**

$$ME = t_{v,\alpha/2}\cdot\frac{s}{\sqrt{n}} = 2.02 \times \frac{6.827}{\sqrt{42}} = 2.02 \times 1.0535 = \mathbf{2.13}$$

#### (b) 95% 置信区间

$$\bar{x} \pm ME = 32.66 \pm 2.13 \;\Rightarrow\; \mathbf{(\$30.53,\ \$34.79)}$$

> **The 95% confidence interval of the population mean meal costs is between \$30.53 and \$34.79.**
> **解读**：We are 95% confident that the interval **includes** the population mean.（不是"μ 有 95% 概率落在里面"）

---

### Q5. Hypothesis Test About μ（σ known）

**背景**：某研究报道本科生信用卡平均余额 **\$3,173**。现在要检验**是否已继续上升**。已知 **σ = \$1,000**，样本 **n = 180**，**x̄ = \$3,325**，**α = 5%**。

#### (a) 假设

**"是否有上升" → 上尾检验**：

$$\boxed{H_0: \mu \le 3173 \qquad H_a: \mu > 3173}$$

#### (b) p-value

**σ known → z 检验**：

$$z = \frac{\bar{x} - \mu_0}{\sigma/\sqrt{n}} = \frac{3325 - 3173}{1000/\sqrt{180}} = \frac{152}{74.54} = \mathbf{2.04}$$

$$p\text{-value} = P(z \ge 2.04) = \mathbf{0.0207}$$

#### (c) 5% 显著性水平下的结论

$$\boxed{0.0207 < 0.05 \;\Rightarrow\; \text{reject } H_0}$$

**Conclusion**：
> The current population mean credit card balance for undergraduate students **has increased** compared to the previous all-time high of **\$3,173**.

---

## 四、这五道题在考什么（横向看）

| 题 | 主题 | 关键技能 | 易错点 |
| --- | --- | --- | --- |
| **Q1** | 位置 + 离散 | percentile 三步法 + IQR 判离群值 | 忘记排序 / L_p 当值 |
| **Q2** | covariance / correlation | 列计算表 + r = s_xy/(sₓs_y) | 分母用 n / 配对错位 |
| **Q3** | Bayes | 先验 × 似然 ÷ 全概率 | 分母漏一项 |
| **Q4** | CI（σ unknown） | **用 t，df = n−1** | 用了 z / 忘记开根号 |
| **Q5** | 检验（σ known） | z + p 值 | 单双尾判错 / 结论句写 accept |

> **⭐ 注意 Q4 和 Q5 的对称性**：
> - **Q4 用 t**（σ unknown，**估计**）
> - **Q5 用 z**（σ known，**检验**）
> **一道估计、一道检验，正好把 L8/L9/L10 的分工全考了。**

---

## 五、考前准备建议（课件第 10–12 页）

### 官方 6 条（第 12 页）

1. **Finish 4 sets of mock exams and self-review the solutions**
2. **Complete the problem sets for Lecture 11**
3. **Re-attempt weekly lecture and seminar questions**
4. **Complete all the self-practice exercises on Moodle**
5. **Review lecture slides and relevant readings**
6. **Use Hong's final office contact hours** —— **December 16, 1:30–4:30 PM, PB 117**

### Revision Tips（第 11 页）

- **Don't get yourself too stressed**
- **Focus on your revision**
- **Set up a good revision plan**
- **Effective time management**
- **Form a small study group**
- **Start your revision ASAP**
- **Avoid last minute cramming**

---

## 六、答题规范（会直接影响得分）

### Section A（MCQ Answer Card）

- **Write down student ID on the answer sheet and fill in with the circle**
- **Transfer ALL the answers to Section A ONLY in the area from 1. to 5.**（注意答题卡上的区域限制）
- **Each Q has ONLY ONE answer choice**
- **Use eraser to clear the wrong answer choice**
- **用铅笔（PENCIL）涂卡**，并**在考试结束前填好所有必要信息**
- **自己负责带铅笔**

### Section B（Answer Booklet）

- **MUST write down ALL the answers on the provided answer booklet**
- **Clearly write down the question number** 在封面和答题页内
- **按 Q11 到 Q15 的正确顺序写**，写在左侧栏（或标清题号）
- **You are highly recommended to display the specific computational steps and solutions, and FINAL answers to sub-questions**
- **Highlight final answers**；equations and numbers **should be simplified and finalized**

> **⭐ 最后一条最重要**：**写出计算步骤 + 标出最终答案**。
> 步骤分是真实存在的 —— **只写答案不写过程，很容易拿不到过程分**。

---

## 七、考前 7 天清单

| 优先级 | 做什么 |
| --- | --- |
| **① 最高** | **4 套 mock exams 完整掐时间做**（每套 2 小时），做完对答案 |
| **②** | **本讲 5 道样题自己重做一遍**（不看书） |
| **③** | 把**公式速查表**过一遍，重点是"看到题该用哪个" |
| **④** | 重做 Seminar 1–3 的题 |
| **⑤** | 重看各讲末尾的"易错点" |
| **⑥** | 确认**计算器合规**、**带齐文具**、**查清考场时间地点** |

---

## 八、一句话收尾

> **Section B 的五道大题就是这五个主题**：
> **描述统计 → 概率与贝叶斯 → 概率分布 → 抽样与区间 → 假设检验**。
> **每道题都是"公式 + 表格 + 一句英文结论"的结构。把结构背下来，比背公式更有用。**

**Best luck to your exams!** 🎄
