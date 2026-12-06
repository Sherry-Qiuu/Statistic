# Lecture 10 · Hypothesis Tests (Part Two)

> **本讲主线**：L9 的检验假设 σ 已知 → 用 **z**。L10 补上两个现实情形：**σ 未知 → 用 t**（df = n−1），以及 **比例 p 的检验 → 用 z 但分母换成 p₀**。**流程一模一样，只是换统计量。**

**Reading**：Ch 9: 9.4–9.6
**LO 1**：σ **unknown** 时检验均值（one-/two-tailed），用 **p-value** 与 **critical value** 两种方法
**LO 2**：检验 **population proportion**（large sample），用两种方法

---

## 0. 先看这张决策图（最重要的一页）

```
                        Hypothesis Testing
                  ┌────────────┴────────────┐
     Tests of the Population Mean μ     Tests of the Population Proportion p
              │                                  │
    ┌─────────┴─────────┐              If np₀ ≥ 5 and n(1−p₀) ≥ 5:
σ is known            σ is unknown              ↓
    ↓                      ↓               Normal distribution
Normal distribution   t-distribution            ↓
    ↓                      ↓          z = (p̄ − p₀) / √[p₀(1−p₀)/n]
z = (x̄ − μ₀)/(σ/√n)   t = (x̄ − μ₀)/(s/√n)
```

> **三条线索，考场先问自己**：
> 1. **检验的是 μ 还是 p？** → 决定用均值公式还是比例公式
> 2. **（μ 的情形）题目给的是 σ 还是 s？** → 给 σ 用 **z**（L9），给 s 用 **t**（本讲）
> 3. **（p 的情形）检查 np₀ ≥ 5 且 n(1−p₀) ≥ 5** → 满足才能用正态近似

---

## 1. Hypothesis Tests for μ：σ **Unknown**

### 1.1 检验统计量

$$\boxed{t = \frac{\bar{x} - \mu_0}{s/\sqrt{n}}}$$

> **We should use the student t-distribution with the n − 1 degrees of freedom.**

| 对比 | L9（σ known） | **L10（σ unknown）** |
| --- | --- | --- |
| 统计量 | **z** | **t** |
| 分母 | **σ**/√n | **s**/√n |
| 分布 | Normal | **t-distribution** |
| 自由度 | 不需要 | **df = n − 1** |

**结构完全一样，只是"z 换 t、σ 换 s、多一个 df"。**

### 1.2 三种形式与拒绝规则（Summary，必背）

| | **Lower Tail Test** | **Upper Tail Test** | **Two-Tailed Test** |
| --- | --- | --- | --- |
| **H₀** | μ ≥ μ₀ | μ ≤ μ₀ | μ = μ₀ |
| **Hₐ** | μ < μ₀ | μ > μ₀ | μ ≠ μ₀ |
| **Test Statistic** | $t = \dfrac{\bar{x}-\mu_0}{s/\sqrt{n}}$ | 同左 | 同左 |
| **p-Value Approach** | **Reject H₀ if p-value ≤ α** | 同左 | 同左 |
| **Critical Value Approach** | **t ≤ −t_α** | **t ≥ t_α** | **t ≤ −t_{α/2}** 或 **t ≥ t_{α/2}** |

> **df = n − 1**，查 t 表时**一定要用这一个自由度**。

---

## 2. Problem 1：车速（p-value 法，单尾）

**题目**：交警在某路段取样测车速，用来检验 $H_0: \mu \le 65$ km/h。**H₀ 被拒绝的地点就是最适合设测速点的地方**。Location F 上 **n = 64** 辆车，**x̄ = 66.2 km/h**，**s = 4.2 km/h**，**α = 0.05**。用 **p-value approach** 检验。

### 解

**Step 1 假设**（检验"是否超速" → 上尾）

$$H_0: \mu \le 65 \qquad H_a: \mu > 65$$

**Step 2** $\alpha = 0.05$

**Step 3 统计量**（σ 未知 → t）

$$t = \frac{\bar{x} - \mu_0}{s/\sqrt{n}} = \frac{66.2 - 65}{4.2/\sqrt{64}} \approx \mathbf{2.286}$$

**Step 4 估计 p 值**：$t = 2.286$，**df = 63**

查表得：t = 2.387 对应上尾 **0.01**，t = 1.998 对应上尾 **0.025**，而 2.286 落在两者之间：

$$\boxed{0.01 < p\text{-value} < 0.025}$$

**Step 5 判断**：因为 $p\text{-value} < \alpha = 0.05$ → **reject H₀**

**Conclusion**：
> We are 95% confident to say that the **mean speed of vehicles at Location F is greater than 65 km/h**.

> **⭐ 这个例题的价值**：**t 表不能给出精确 p 值，只能给"落在哪个区间"**。考试常要求写成 `0.01 < p-value < 0.025` 这种形式 —— **这是完全正确的答案**，不要因为"没有精确值"而慌。

---

## 3. Problem 2：Serrano Toys（双尾，两种方法都做）

**题目**：市场总监**预期**今年最重要的玩具每家零售店平均需求 **40 units**。抽 **n = 25** 家零售店，得 **x̄ = 37.4**，**s = 11.79**，**α = 0.05**。

$$H_0: \mu = 40 \qquad H_a: \mu \ne 40$$

### 3.1 p-value 法

$$t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}} = \frac{37.4 - 40}{11.79/\sqrt{25}} \approx \mathbf{-1.103} \qquad df = 24$$

查 t 表（df = 24）：

| Area in upper tail | 0.20 | 0.10 | 0.05 | 0.025 | 0.01 | 0.005 |
| --- | --- | --- | --- | --- | --- | --- |
| **t Value (df = 24)** | **0.857** | **1.318** | 1.711 | 2.064 | 2.492 | 2.797 |

|t| = 1.103 落在 **0.857 与 1.318 之间** → 单尾面积在 0.10 ~ 0.20 之间。因为**双尾要乘 2**：

$$\boxed{0.20 < p\text{-value} < 0.40}$$

Excel 精确值：$p = 2 \times P(t \le -1.103) = \text{T.DIST.2T}(1.103, 24) \approx \mathbf{0.281}$

### 3.2 critical value 法

双尾、df = 24、α = 0.05 → 查 **0.025 列**：

$$\pm t_{0.025} = \pm \mathbf{2.064}$$

$$t = -1.103 > -2.064 \;\Rightarrow\; \textbf{cannot reject } H_0$$

**Conclusion**：
> **H₀ cannot be rejected**, and Serrano should **continue its production planning** based on an expected demand of **40 toys per retail store**.

> **⭐ 两种方法结论必然一致**：p = 0.281 > 0.05 ↔ t = −1.103 落在 ±2.064 之间。✅

---

## 4. Problem 3：Singapore Changi 机场（critical value 法，单尾）

**题目**：商务旅行杂志要给国际机场按**平均评分**分级（0–10 分）。**平均评分 > 7 的机场被评为 superior service airport**。在**新加坡樟宜机场**抽 **n = 60** 位商务旅客，得 **x̄ = 7.25**，**s = 1.052**。**α = 0.05**。问：能否被评为 superior？

**假设**（"超过 7 才算" → 上尾）：

$$H_0: \mu \le 7 \qquad H_a: \mu > 7$$

**统计量**：

$$t = \frac{7.25 - 7}{1.052/\sqrt{60}} \approx \mathbf{1.84} \qquad df = 59$$

**临界值**（df = 59，0.05 列）：

| Area in Upper Tail | .20 | .10 | **.05** | .025 | .01 | .005 |
| --- | --- | --- | --- | --- | --- | --- |
| **t Value (59 df)** | .848 | 1.296 | **1.671** | 2.001 | 2.391 | 2.662 |

$$t = 1.84 > 1.671 \;\Rightarrow\; \textbf{reject } H_0$$

**Conclusion**：
> Singapore Changi Airport **should be classified as a superior service airport**.

> **注意**：n = 60 已经不小，**但 σ 未知，依然用 t**（t₀.₀₅ = 1.671 vs z₀.₀₅ = 1.645，差别不大但必须写对）。

---

## 5. Hypothesis Test About a Population **Proportion**

### 5.1 三个形式

用 **p₀** 表示假设的比例：

| | **Lower-tailed** | **Upper-tailed** | **Two-tailed** |
| --- | --- | --- | --- |
| **H₀** | **p ≥ p₀** | **p ≤ p₀** | **p = p₀** |
| **Hₐ** | **p < p₀** | **p > p₀** | **p ≠ p₀** |

> 写法规则和 L9 **完全一样**：等号只在 H₀。

### 5.2 正态近似条件

$$\boxed{np_0 \ge 5 \quad \text{and} \quad n(1-p_0) \ge 5}$$

满足后，$\bar{p}$ 的抽样分布可用正态近似，$\sigma_{\bar p} = \sqrt{p_0(1-p_0)/n}$。

### 5.3 检验统计量（⭐⭐ 最容易错的地方）

$$\boxed{z = \frac{\bar{p} - p_0}{\sqrt{\frac{p_0(1-p_0)}{n}}}}$$

> **⚠️⚠️ 分母用的是 p₀（假设值），不是 p̄（样本值）！**

**这正是和 L8 置信区间公式的关键区别**：

| | 用什么 | 公式 |
| --- | --- | --- |
| **L8 置信区间** | **p̄**（样本比例） | $\bar{p} \pm z\sqrt{\dfrac{\bar{p}(1-\bar{p})}{n}}$ |
| **L10 假设检验** | **p₀**（假设比例） | $z = \dfrac{\bar{p}-p_0}{\sqrt{\dfrac{p_0(1-p_0)}{n}}}$ |

**为什么？** 因为检验是在"**假设 H₀ 为真**"的前提下算标准误 —— **H₀ 说 p = p₀**，所以用 p₀。

### 5.4 拒绝规则（Summary）

| | **Lower Tail Test** | **Upper Tail Test** | **Two-Tailed Test** |
| --- | --- | --- | --- |
| **H₀** | p ≥ p₀ | p ≤ p₀ | p = p₀ |
| **Hₐ** | p < p₀ | p > p₀ | p ≠ p₀ |
| **Test Statistic** | $z = \dfrac{\bar{p}-p_0}{\sqrt{p_0(1-p_0)/n}}$ | 同左 | 同左 |
| **p-Value** | **p-value ≤ α** | 同左 | 同左 |
| **Critical Value** | **z ≤ −z_α** | **z ≥ z_α** | **z ≤ −z_{α/2}** 或 **z ≥ z_{α/2}** |

> **比例检验只用 z，没有 t 版本** —— 因为标准误里没有 σ。

---

## 6. Problem 4：Pine Creek Golf Course（比例，上尾）

**题目**：为吸引女球手，Pine Creek 做了促销。一个月后想确认**女球手比例是否上升**。管理层设定 **α = 0.05**。抽 **n = 400** 名球手，其中 **100 名是女性**。

### 解

**Step 1 假设**（"是否上升" → 上尾）

$$H_0: p \le 0.20 \qquad H_a: p > 0.20$$

**Step 2 样本比例**

$$\bar{p} = \frac{100}{400} = \mathbf{0.25}$$

**Step 3 检查正态近似条件**

$$np_0 = 400 \times 0.20 = 80 > 5 \qquad n(1-p_0) = 400 \times 0.80 = 320 > 5 \;\checkmark$$

> 课件用的是 $np = 400 \times 0.25 = 100$、$n(1-p) = 400\times0.75 = 300$（即用 p̄ 检验）。**这里两种写法都满足条件**，但**规范做法是用 p₀**（因为检验基于 H₀ 假设）。

**Step 4 统计量**

$$z = \frac{\bar{p} - p_0}{\sqrt{\dfrac{p_0(1-p_0)}{n}}} = \frac{0.25 - 0.20}{\sqrt{\dfrac{0.20(1-0.20)}{400}}} = \frac{0.05}{0.02} = \mathbf{2.50}$$

### 6.1 p-value 法

$$p\text{-value} = P(z \ge 2.50) = 1 - P(z < 2.50) = 1 - 0.9938 = \mathbf{0.0062}$$

$$0.0062 < 0.05 \;\Rightarrow\; \textbf{reject } H_0$$

### 6.2 critical value 法

$$z_{0.05} = \mathbf{1.645} \qquad z = 2.50 > 1.645 \;\Rightarrow\; \textbf{reject } H_0$$

**Conclusion**：
> We **reject H₀** and conclude that the **special promotion increases the proportion of women players** at Pine Creek Golf Course.

> **两种方法一致**：p = 0.0062 < 0.05 ↔ z = 2.50 > 1.645 ✅

---

## 7. Steps of Hypothesis Testing（五步法）

| Step | **Critical Values Approach** | **P-Value Approach** |
| --- | --- | --- |
| **1** | **Develop H₀ and Hₐ** | 同左 |
| **2** | **Specify the level of significance** | 同左 |
| **3** | **Collect the sample data and compute the test statistic** | 同左 |
| **4** | **Use α to determine the critical value and the rejection rule** | **Use the test statistic to compute the p-value** |
| **5** | **Use the test statistic and the rejection rule to decide** | **Reject H₀ if p-value ≤ α** |

> **前三步永远一样，第 4–5 步分叉。** 这套流程从 L9 一直用到 L10，考试照这个写。

---

## 8. 四道例题横向对比（很有用）

| | Problem 1 | Problem 2 | Problem 3 | Problem 4 |
| --- | --- | --- | --- | --- |
| 检验什么 | **μ** | **μ** | **μ** | **p** |
| 类型 | 上尾 | **双尾** | 上尾 | 上尾 |
| n | 64 | 25 | 60 | 400 |
| 统计量 | **t = 2.286** | **t = −1.103** | **t = 1.84** | **z = 2.50** |
| df | 63 | 24 | 59 | — |
| 临界值 | — | **±2.064** | **1.671** | **1.645** |
| p 值 | **0.01 ~ 0.025** | **0.281（0.20~0.40）** | — | **0.0062** |
| 结论 | **reject** | **cannot reject** | **reject** | **reject** |

> **记住 Problem 2**：它是本讲**唯一"不拒绝"**的例题 —— 考试里"不拒绝"的答案往往更容易写错结论句（要写 *cannot be rejected* / *do not reject*，**不能说 accept**）。

---

## 9. Key Formulas 汇总

| 场景 | 检验统计量 | 分布 / df |
| --- | --- | --- |
| **Mean, σ known**（L9） | $z = \dfrac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}$ | Normal |
| **Mean, σ unknown**（L10） | $t = \dfrac{\bar{x}-\mu_0}{s/\sqrt{n}}$ | **t，df = n − 1** |
| **Proportion**（L10） | $z = \dfrac{\bar{p}-p_0}{\sqrt{p_0(1-p_0)/n}}$ | Normal（需 $np_0\ge5$ 且 $n(1-p_0)\ge5$） |

---

## 易错点

1. **σ unknown 却用 z** —— 题目给 **s** 就必须用 **t**，并写出 **df = n − 1**。
2. **忘记 df** —— t 和 df 是一对。
3. **双尾查错列** —— α = 0.05 双尾 → 查 **0.025** 列。
4. **比例检验分母用了 p̄** —— 必须用 **p₀**（这是本讲最可能丢分的地方）。
5. **以为 t 表能给精确 p 值** —— 一般只能给区间（如 `0.01 < p < 0.025`），**这是正确写法**。
6. **双尾 p 值忘乘 2**。
7. **结论句写成 "accept H₀"** —— 必须 "**cannot reject / do not reject**"。
8. **比例检验去查 t 表** —— 比例**只用 z**。

---

## 考试怎么考

| LO | 题型 | 位置 |
| --- | --- | --- |
| **LO 1** | σ unknown 的均值检验（给 x̄、s、n） | **Section B 必考大题** |
| **LO 1** | 概念题：什么时候用 t 而不是 z | Section A |
| **LO 2** | 比例的假设检验（给 x、n、p₀） | **Section B 常见** |
| **LO 2** | 检查 np₀ ≥ 5 且 n(1−p₀) ≥ 5 | Section A |

**这是整门课最后一次新课，也是 Section B 最容易出完整检验大题的地方 —— 大约 10–15 分。**

### 万能答题模板

```
Step 1  H₀: μ ≤ 7  ;  Hₐ: μ > 7            （等号只在 H₀）
Step 2  α = 0.05
Step 3  t = (x̄ − μ₀)/(s/√n) = (7.25−7)/(1.052/√60) ≈ 1.84, df = 59
Step 4  Critical value: t₀.₀₅ = 1.671     （或 p-value ≈ 0.03）
Step 5  Since 1.84 > 1.671, we reject H₀.
Conclusion: There is statistical evidence that μ > 7 at the 5% level.
```

**比例题只需把 Step 3 换成 z 公式、Step 4 换成 z 临界值。**

---

## 与 L9 的关系：一张表看懂升级

| | **L9** | **L10** |
| --- | --- | --- |
| 均值检验 | **σ known → z** | **σ unknown → t（df = n−1）** |
| 比例检验 | — | **p → z（分母 p₀）** |
| 方法 | critical value / p-value | 同样两种 |
| 流程 | 五步 | **同样五步** |

> **结论**：**L10 不是新知识，而是 L9 的三次"换壳"** —— 换统计量（z→t）、换分布（normal→t）、换参数（μ→p）。**流程一步没变。**

---

## 前后呼应：整门课的终点

```
L2  n − 1 自由度            ← 在这里第一次出现
      ↓
L6  normal distribution + z
      ↓
L7  sampling distribution：SE = σ/√n
      ↓
L8  置信区间：x̄ ± z·SE ／ x̄ ± t·SE
      ↓
L9  假设检验（一）：σ known → z
      ↓
L10 假设检验（二）：σ unknown → t；比例 → z     ← 你现在在这里
      ↓
L11 Revision
```

**三条线在这里全部收束**：

1. **z**：L3（描述）→ L6（查表）→ L7（抽样）→ L8（区间）→ L9（检验）→ **L10（比例检验）**
2. **t 与 n−1**：L2（sample variance）→ L8（t 分布）→ **L10（t 检验，df = n−1）**
3. **np(1−p)**：L5（binomial variance）→ L6（正态近似条件）→ L7（p̄ 的标准误）→ **L10（比例检验的分母）**

> **考试前最后一件事**：把这五讲（L6–L10）的公式放在一起看一遍，**你会发现它们只是同一套符号在不同场景下的排列**。
