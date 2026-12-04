# Lecture 9 · Hypothesis Tests (Part One)

> **本讲主线**：L8 是"我猜 μ 在某个范围内"（区间估计）。L9 是"我给 μ 一个假设值，然后判断样本数据支不支持这个假设"（假设检验）。**但用的还是同一个 z。**

**Reading**：Ch 9: 9.1–9.3
**LO**：写 one-/two-tailed **H₀** 与 **Hₐ**；识别 **Type I / Type II error**；用 **p-value** 与 **critical value** 两种方法检验 σ known 的均值；解释结果。

---

## 1. Hypothesis Testing 是什么

> **Hypothesis testing** (tests of hypotheses, or tests of significance) is a statistical procedure that enables us to determine **whether a statement about the value of a population parameter should be rejected or not**.

| 术语 | 中文 |
| --- | --- |
| **hypothesis testing / tests of hypotheses / tests of significance** | 假设检验 / 显著性检验（同义） |

**hypotheses 是关于 population parameter 的说法**（μ、σ²、p），**不是关于样本的**。

| 术语 | 符号 | 课件定义 |
| --- | --- | --- |
| **Null Hypothesis** | **H₀** | a **tentative assumption** about a population parameter |
| **Alternative Hypothesis** | **Hₐ** | the **opposite** of what is stated in the null hypothesis |

> **The hypothesis testing procedure uses data from a sample to test the two competing statements indicated by H₀ and Hₐ.**

**必须建立的直觉**：**H₀ 是"默认无罪"，Hₐ 是"需要你去证明的罪名"。** 你**永远不能"证明 H₀ 为真"**，只能说"**证据不足以推翻 H₀**"。

---

## 2. 三种形式（本讲地基）

| | **One-tailed (Lower-tail)** | **One-tailed (Upper-tail)** | **Two-tailed** |
| --- | --- | --- | --- |
| **H₀** | **μ ≥ μ₀** | **μ ≤ μ₀** | **μ = μ₀** |
| **Hₐ** | **μ < μ₀** | **μ > μ₀** | **μ ≠ μ₀** |

### 三条铁律

**① The equality part of the hypotheses always appears in the null hypothesis (H₀).**

> **等号永远在 H₀ 里。** H₀ 一定是 ≥、≤ 或 =；**Hₐ 一定是 <、> 或 ≠（绝不能有等号）**。

**② μ₀ = the hypothesized value of the population mean**

**③ If the sample results support Hₐ, then we reject H₀. Otherwise, we do not reject H₀.**

> ⚠️ 用词：**"do not reject H₀"**，**不是 "accept H₀"**。

### 怎么决定用哪种形式

**路径 A：Hₐ 是"研究假设"（先写 Hₐ）**

> When an attempt is being made to **gather evidence in support of a research hypothesis**, it is often best to **begin with the alternative hypothesis** and make it the conclusion that the researcher **hopes to support**.

> 例：新燃油喷射装置"被认为能跑**超过 24 mpg**" → 你要证明 "> 24"：
> $$H_0: \mu \le 24 \qquad H_a: \mu > 24$$

**路径 B：H₀ 是"要被挑战的现有假设"（先写 H₀）**

> We might begin with a **belief or assumption** that a statement about the value of a population parameter is **true**. We then use a hypothesis test to **challenge the assumption**...

> 例：软饮料标签写 **67.6 fluid ounces**（现状）→ 先假定正确，再去挑战：
> $$H_0: \mu = 67.6 \qquad H_a: \mu \ne 67.6$$

**判断口诀**：**你想证明的那句话 → Hₐ；现状/标签/规格 → H₀。**

### 关键词对照（读题用）

| 英文 | 中文 | 通常出现在 |
| --- | --- | --- |
| **at least** / **no less than** | 至少 / 不少于 | **H₀**（配 Ha: <，下尾） |
| **at most** / **no more than** | 至多 / 不超过 | **H₀**（配 Ha: >，上尾） |
| **equal to** / **is** / **states** | 等于 / 标注为 | **H₀**（配 Ha: ≠，双尾） |
| **more than** / **exceeds** | 超过 | **Hₐ**（上尾） |
| **less than** / **below** | 低于 | **Hₐ**（下尾） |
| **different from** / **differs** / **has changed** / **is not** | 不同 / 有变化 | **Hₐ（双尾）** |
| **suspects** / **doubts** / **wants to know whether** | 怀疑 / 想知道是否 | 后面接的往往是 **Hₐ** |

> **"differ" / "changed" / "is not" / "either direction" → 一定是双尾。**

---

## 3. Type I 与 Type II Errors

| 错误 | 定义 | 中文 |
| --- | --- | --- |
| **Type I error** | **rejecting H₀ when it is true** | **弃真**（H₀ 真却被拒绝） |
| **Type II error** | **accepting H₀ when it is false** | **存伪**（H₀ 假却被接受） |

### 完整对照表（必须会画）

|  | **H₀ is TRUE** | **H₀ is FALSE** |
| --- | --- | --- |
| **Do not reject H₀** | **Correct decision**（1 − α） | **Type II error**（**β**） |
| **Reject H₀** | **Type I error**（**α** = **significance level**） | **Correct decision**（**1 − β** = **power of the test**） |

| 符号 | 名称 |
| --- | --- |
| **α** | **the level of significance**（显著性水平） |
| **β** | Type II error 的概率 |
| **1 − β** | **the power of the test**（检验功效） |

### 为什么说 "do not reject" 而不是 "accept"

> **It is difficult to control for the probability of making a Type II error.**
> Statisticians avoid the risk of making a Type II error by using **"do not reject H₀"** rather than **"accept H₀"**.

**β 很难控制** —— 它取决于"真实 μ 到底偏离多少"，而你不知道真实值。所以"**不拒绝 ≠ 接受**"：前者是"**证据不够**"，后者是"**我认定它为真**"。

> **考试写法**：**"we do not reject H₀"** ✅ ／ **"we accept H₀"** ❌

### 刑事审判类比

| | 内容 |
| --- | --- |
| **H₀** | **The woman/man is innocent**（无辜 = 默认假设） |
| **Hₐ** | **The woman/man is guilty** |

| 情形 | 真相 | 判决 | 错误 |
| --- | --- | --- | --- |
| **Case One** | 无辜（H₀ 真） | 判**有罪**（reject H₀） | **Type I**：冤枉好人 |
| **Case Two** | 有罪（H₀ 假） | 判**无罪**（accept H₀） | **Type II**：放走坏人 |

**价值**：法律体系宁可"放走坏人"也不愿"冤枉好人" → **α 设得很小**。统计检验完全一样：**只严格控制 Type I error**。

### α 与 β 的权衡

$$\alpha \downarrow \Rightarrow \beta \uparrow \qquad \alpha \uparrow \Rightarrow \beta \downarrow$$

**唯一能同时降低两者的办法：增大样本量 n。** 这也解释了为什么考试只给 α，从不给 β。

---

## 4. 检验统计量

$$\boxed{z = \frac{\bar{x} - \mu_0}{\sigma/\sqrt{n}}}$$

| 分子 | **x̄ − μ₀** | 用**假设值 μ₀** |
| --- | --- | --- |
| 分母 | **σ/√n** | **standard error of the mean**（L7 学过） |
| 前提 | **σ is known** | L9 的限定条件（σ unknown 在 L10） |

> **含义**：观测到的 x̄ **距离假设的 μ₀ 有几个标准误**。
> z 接近 0 → 样本和假设很吻合 → **不拒绝**；|z| 很大 → **可能拒绝**。

---

## 5. Critical Value Approach（临界值法）

### 三种情形的拒绝规则

| 情形 | **H₀ / Hₐ** | **Rejection Rule** |
| --- | --- | --- |
| **Scenario 1: Lower-Tailed** | μ ≥ μ₀ / μ < μ₀ | **Reject H₀ if z ≤ −z_α** |
| **Scenario 2: Upper-Tailed** | μ ≤ μ₀ / μ > μ₀ | **Reject H₀ if z ≥ z_α** |
| **Scenario 3: Two-Tailed** | μ = μ₀ / μ ≠ μ₀ | **Reject H₀ if z ≥ z_{α/2} or z ≤ −z_{α/2}** |

**三句话记住**：

- **Hₐ 有 "<"** → 拒绝区在**左** → 比 **−z_α**
- **Hₐ 有 ">"** → 拒绝区在**右** → 比 **+z_α**
- **Hₐ 有 "≠"** → **两边都比** → **±z_{α/2}**

### 为什么双尾要除以 2

| | 拒绝区面积 |
| --- | --- |
| **单尾** | 整块 **α** 在一边 |
| **双尾** | **α/2** 左 + **α/2** 右 |

- α = 0.05 **单尾** → **z₀.₀₅ = 1.645**
- α = 0.05 **双尾** → **z₀.₀₂₅ = 1.96**

> **这是 L9 第一大坑**：同一道题，双尾和单尾临界值不一样。**先确定单/双尾，再查表。**

### 临界值表

| **α** | **−z_α**（下尾） | **+z_α**（上尾） |
| --- | --- | --- |
| **10%** | −1.2816 | 1.2816 |
| **5%** | −1.6449 | 1.6449 |
| **2.5%** | −1.96 | 1.96 |
| **1%** | −2.3263 | 2.3263 |
| **0.5%** | −2.5758 | 2.5758 |

> **这就是 L8 的 z_{α/2} 表**，只是从"置信度"角度换成"显著性"角度。95% CI ↔ α = 0.05 ↔ z₀.₀₂₅ = 1.96。

### 图形

```
        ┌─────────┐
   Reject H₀ │ Do Not Reject H₀
   ░░░░░░░░░│█████████████████
  ──────────┴──────────────── z
        -z_α      0
```

z 落在**阴影区（rejection region）**就拒绝，落在中间就保留。

---

## 6. P-Value Approach（p 值法）

### 三种情形的 p 值

| 情形 | **p-value** |
| --- | --- |
| **Lower-Tailed** | **P(z ≤ 观测到的 z)** |
| **Upper-Tailed** | **P(z ≥ 观测到的 z)** |
| **Two-Tailed** | **2 × P(z ≥ z_obs)** 或 **2 × P(z ≤ z_obs)** |

### p 值的含义

> **p-value = 假设 H₀ 为真的情况下，出现"现在这么极端（或更极端）"的样本结果的概率。**

| **p-value** | 含义 |
| --- | --- |
| **很小（如 0.001）** | H₀ 为真时几乎抽不到这么极端的样本 → **H₀ 可疑** → **拒绝** |
| **很大（如 0.45）** | H₀ 为真时抽到这种样本很常见 → **没有理由怀疑** → **不拒绝** |

$$\boxed{\textbf{Reject H}_0\ \textbf{if}\ \textbf{p-value} \le \alpha}$$

**判断口诀：p 比 α 小 → 拒绝。**

> **The smaller the p-value, the stronger the evidence against H₀.**

### 两种方法的关系

| | **Critical Value** | **P-Value** |
| --- | --- | --- |
| 比什么 | **z** vs **临界值** | **p** vs **α** |
| 结论 | **完全一致**（数学等价） | **完全一致** |
| 用什么表 | Table 2（critical values） | Table 1（cumulative） |
| 优点 | 直观、适合画图 | 一个数表述证据强度 |

> 因为 p 就是"你的 z 对应的尾部面积"，临界值就是"α 对应的 z"。**题目指定用哪种就用哪种**；没指定时 critical value 中间步骤多，过程分更好拿。

---

## 7. 三个例题全解

### 例题 1：猫粮袋重（下尾检验）

**题目**：μ = 60 oz，σ = 5 oz；公司**声称每袋至少 60 oz**；n = 100，x̄ = **59**；**α = 0.05**。

**(a) 假设**（"at least 60" 是公司声称 = 现状 → H₀）

$$H_0: \mu \ge 60 \qquad H_a: \mu < 60 \quad \Rightarrow \text{lower-tailed}$$

**(b) 检验**

$$\text{because } \sigma = 5 \text{ is known} \Rightarrow \textbf{z-statistics}$$

$$-z_{0.05} = \mathbf{-1.6449}$$

$$z = \frac{59 - 60}{5/\sqrt{100}} = \frac{-1}{0.5} = \mathbf{-2}$$

$$-2 < -1.6449 \;\Rightarrow\; \text{reject } H_0$$

**Conclusion**：
> We find **statistical evidence** that the mean weight of cat food per bag is **less than 60 ounces** at a **5% significance level**.

**结论句模板**：
> We find statistical evidence that **[parameter] is [greater/less/not equal] than [value]** at a **[x]% significance level**.

### 例题 2：钻孔直径（双尾检验）

**题目**：μ = 2 inches，σ = 0.06；n = 9，x̄ = **1.95**；α = 0.05。

**为什么双尾**：
> the **diameter could be either too large or too small** → **two-tailed test**

$$H_0: \mu = 2.0 \qquad H_a: \mu \ne 2.0$$

$$z = \frac{1.95 - 2.0}{0.06/\sqrt{9}} = \frac{-0.05}{0.02} = \mathbf{-2.50}$$

$$-z_{0.025} = \mathbf{-1.96} \qquad -2.50 < -1.96 \;\Rightarrow\; \textbf{reject } H_0$$

**结论**：the drilling machine **requires adjustment**。

> **⚠️ 这里用的是 z₀.₀₂₅ = 1.96，不是 1.645 —— 因为双尾。**

### 例题 3：同样的猫粮数据，改双尾 + p 值法

**题目**：厂家声称 **average weight = 60**；质检怀疑 **might not be equal**；α = 0.05；n = 100，x̄ = 59，σ = 5。

$$H_0: \mu = 60 \qquad H_a: \mu \ne 60$$

$$z = \frac{59-60}{5/\sqrt{100}} = \mathbf{-2}$$

$$P\text{-value} = 2 \times P(Z \le -2) = 2 \times 0.0228 = \mathbf{0.0456}$$

$$0.0456 < 0.05 \;\Rightarrow\; \textbf{reject } H_0$$

### ⭐⭐⭐ 例题 1 与例题 3 的对比（本讲最有价值的一点）

**同一批数据（n=100, x̄=59, σ=5），z = −2 完全相同，但"证据强度"不一样：**

| | **例题 1** | **例题 3** |
| --- | --- | --- |
| 假设 | **Hₐ: μ < 60**（单尾） | **Hₐ: μ ≠ 60**（双尾） |
| 临界值 | **−1.6449** | **−1.96** |
| p 值 | **0.0228** | **2 × 0.0228 = 0.0456** |
| 结论 | reject H₀ | reject H₀ |

**结论一样，但 p 值差一倍！**

> 因为**双尾要求"两边都要解释"** —— 同样的 z = −2，在双尾下证据被平摊到两边，**p 翻倍，更难拒绝 H₀**。
>
> **这就是"假设写错方向"致命的原因**：本该单尾却做双尾 → p 翻倍 → **可能从"拒绝"变成"不拒绝"**。

---

## 8. 检验的五个步骤

| Step | **Critical Values Approach** | **P-Value Approach** |
| --- | --- | --- |
| **1** | **Develop H₀ and Hₐ** | 同左 |
| **2** | **Specify the level of significance** | 同左 |
| **3** | **Compute the test statistic** | 同左 |
| **4** | **Use α to determine the critical value and rejection rule** | **Use the test statistic to compute the p-value** |
| **5** | **Use the test statistic and rejection rule to decide** | **Reject H₀ if p-value ≤ α** |

**前三步完全一样，只有第 4、5 步分叉。**

---

## 9. Summary（Table 9.2）

| | **Lower Tail Test** | **Upper Tail Test** | **Two-Tailed Test** |
| --- | --- | --- | --- |
| **Hypotheses** | H₀: μ ≥ μ₀ / Hₐ: μ < μ₀ | H₀: μ ≤ μ₀ / Hₐ: μ > μ₀ | H₀: μ = μ₀ / Hₐ: μ ≠ μ₀ |
| **Test Statistic** | $z = (\bar{x}-\mu_0)/(\sigma/\sqrt{n})$ | 同左 | 同左 |
| **Rejection: p-Value** | Reject if p-value ≤ α | 同左 | 同左 |
| **Rejection: Critical Value** | **z ≤ −z_α** | **z ≥ z_α** | **z ≤ −z_{α/2} or z ≥ z_{α/2}** |

---

## 易错点

1. **等号写进 Hₐ** —— Hₐ 里绝不能出现 =、≥、≤。
2. **单/双尾判断错** —— "different / changed / either direction" → 双尾。
3. **双尾忘除 2** —— α = 0.05 双尾查 **z₀.₀₂₅ = 1.96**。
4. **p 值忘乘 2** —— 双尾 p = 2 × 单尾面积。
5. **说 "accept H₀"** —— 必须 "do not reject H₀"。
6. **α 与 p 搞反** —— α 是你事先定的，p 是数据算出来的；**p ≤ α → reject**。
7. **Type I / II 记反** —— I = 弃真（α）；II = 存伪（β）。
8. **忘记检查 σ 是否已知** —— 给 **s** 是 L10 的 **t** 检验。

---

## 考试怎么考

| LO | 题型 | 位置 |
| --- | --- | --- |
| LO 1 | 给情景问 **H₀ / Hₐ 怎么写** | **Section A 高频** |
| LO 2 | 判断"哪种错误更严重" / "Type I 概率是多少" | Section A |
| LO 3 | **完整检验流程** | **Section B 必考大题** |
| LO 3 | 用 **p-value** 判断并解释含义 | Section B 小题 |
| LO 4 | 英文结论句 | 大题最后 |

**约 10–15 分**，完整假设检验大题是 Section B 标准题型。

### 标准答题模板

```
Step 1  H₀: μ ≥ 60 ;  Hₐ: μ < 60
Step 2  α = 0.05
Step 3  z = (x̄ − μ₀)/(σ/√n) = (59−60)/(5/√100) = −2
Step 4  Critical value: −z_0.05 = −1.6449
        Rejection rule: reject H₀ if z ≤ −1.6449
Step 5  Since −2 < −1.6449, we reject H₀.
Conclusion: There is statistical evidence that μ < 60 at the 5% level.
```

---

## 与 L8 的关系：同一枚硬币的两面

```
L8  区间：x̄ ± z_{α/2}·σ/√n        →  μ 大概在哪个范围
              ↕ 数学上等价
L9  检验：z = (x̄ − μ₀)/(σ/√n)     →  μ 是不是等于 μ₀
```

**⭐ 一个很有用的等价关系**：

> **μ₀ 落在 95% 置信区间之外 ⟺ 双尾检验在 α = 0.05 下拒绝 H₀**

验证例题 3：95% CI = 59 ± 1.96(0.5) = **(58.02, 59.98)**；μ₀ = 60 在区间外 → 拒绝 H₀ ✅ 完全一致。
