# Lecture 3 · Descriptive Statistics (Part Two) · Covariance & Correlation

> **本讲主线**：L2 只看一个变量。L3 做两件事 —— ① 把一个观测值"换算成标准单位"（**z-score**），回答"这个值到底有多极端"；② 开始看**两个变量之间有没有关系**（**covariance / correlation**）。

**Reading**：Ch 3: 3.3, 3.5
**LO**：算并解释 **Z-scores**；应用 **Chebyshev's theorem** 与 **empirical rule**；用 **Z-score method** 找离群值；算并解释 **covariance**；算并解释 **correlation coefficient**。

---

## 1. Z-Scores（标准分数）

> **Measures of relative location** help us determine **how far a particular value is from the mean**.
> The **z-score** is often called the **standardized value**.

$$\boxed{z_i = \frac{x_i - \bar{x}}{s}}$$

| 符号 | 含义 |
| --- | --- |
| **zᵢ** | the **z-score** for xᵢ |
| **x̄** | the **sample mean** |
| **s** | the **sample standard deviation** |

**读法**：zᵢ = **xᵢ 距离均值 x̄ 有几个标准差**。

> 例：x₁ = 46，x̄ = 44，s = 8
> $$z_1 = \frac{46 - 44}{8} = \mathbf{0.25}$$
> 含义：46 比均值**高 0.25 个标准差**（= 1/4 个标准差）。

### 为什么 z 重要

**因为 z 去掉了单位。** 身高 180 cm 和体重 75 kg 不能比；但 z = 1.2（身高）和 z = 1.8（体重）**能比"哪个更突出"**。

> **z 在整门课出现三次**：L3（描述位置）→ L6（查表算概率）→ L7/L8/L9（抽样与推断）。**同一个 z，只是分母从 σ 变成 σ/√n。**

---

## 2. Chebyshev's Theorem（切比雪夫定理）

> For **any** population with mean **μ** and standard deviation **σ**, and **k > 1**, the percentage of observations that lie within **k standard deviations** of the mean **must be at least**:

$$\boxed{100\left[1 - \frac{1}{k^2}\right]\%}$$

**关键词：For ANY population** —— 这是它最重要的性质。

| **k** | 公式 | 百分比 |
| --- | --- | --- |
| **1.5** | 1 − 1/2.25 | **55.56%** |
| **2** | 1 − 1/4 | **75%** |
| **3** | 1 − 1/9 | **88.89%** |

**⚠️ 是 "at least"（至少）**，不是"等于"。k = 2 时是"**至少 75%**"，可能更多。

### 例题

> 100 个学生，**x̄ = 70，s = 5**。问多少人在 58 到 82 之间？

$$z = \frac{58-70}{5} = -2.4, \qquad z = \frac{82-70}{5} = 2.4$$

$$1 - \frac{1}{2.4^2} \approx 0.826 \;(82.6\%) \qquad 0.826 \times 100 = 82.6 \approx \mathbf{83 \text{ students}}$$

**结论**：**at least 83 students** 分数在 58–82 之间。

**Chebyshev 的定位**：**无条件的保底** —— 不管数据长什么样都成立，但很保守。

---

## 3. Empirical Rule（经验法则）

> When the data are believed to approximate a **symmetric bell-shaped distribution**, the **empirical rule** can be used...

| 区间 | 比例 |
| --- | --- |
| **within ONE σ** | **approximately 68%**（68.3%） |
| **within TWO σ** | **approximately 95%**（95.4%） |
| **within THREE σ** | **almost all**（99.7%） |

### ⭐⭐ Chebyshev vs Empirical Rule（必考对比）

| | **Chebyshev's Theorem** | **Empirical Rule** |
| --- | --- | --- |
| 适用分布 | **ANY** population | 必须 **bell-shaped** |
| k = 2 | **at least 75%** | **approximately 95%** |
| k = 3 | **at least 88.89%** | **almost all（99.7%）** |
| 说法强度 | **至少**（下界、保守） | **大约**（精确估计） |

> **⚠️ 最常考错误：数据不是钟形却用 Empirical Rule。**
> 题目没说 normally distributed / bell-shaped → **只能用 Chebyshev**。

---

## 4. Detecting Outliers using Z-Score

> A data value with a **z-score less than −3 or greater than +3** might be considered an **outlier**.

$$\boxed{|z| > 3 \;\Rightarrow\; \text{possible outlier}}$$

### 例题（复用 L2 的 12 个薪资：x̄ = 5940，s = 165.65）

$$z_{\min} = \frac{5710 - 5940}{165.65} \approx \mathbf{-1.39} \qquad z_{\max} = \frac{6325 - 5940}{165.65} \approx \mathbf{2.32}$$

> Because all the values are within three standard deviations (z-scores within ±3), we conclude that there is **no evidence of outliers**.

### ⭐⭐⭐ L2 的 IQR 法与 L3 的 z 法会给出**不同答案**

| 方法 | 结论 |
| --- | --- |
| **L2：IQR Method**（上限 6276.25） | **6325 是 outlier** ✅ |
| **L3：Z-score Method**（$\lvert z \rvert > 3$） | **没有 outlier** ❌（z = 2.32 < 3） |

**同一个数据、两种方法、结论不一样。这不是错，是本质区别：**

| | **IQR Method** | **Z-score Method** |
| --- | --- | --- |
| 基于 | **Q₁, Q₃, IQR**（位置量） | **x̄, s**（全部数据） |
| 灵敏度 | **更敏感**（易判为离群） | **更保守**（难判为离群） |
| 阈值 | Q ± **1.5 IQR** | \|z\| > **3** |

**为什么 z 法不敏感？** 因为 **s 被 6325 自己拉大了** —— 极值同时抬高分子（x−x̄）和分母（s），**z 会自我压制**。

> **答题要求**：题目指定方法就按指定写；若问"有没有离群值"，**答案取决于方法** —— 写清你用了哪种并给出判据。

---

## 5. Covariance（协方差）

> **Covariance: it is a measure of the linear relationship between two variables.**

$$\textbf{Population:}\quad \sigma_{xy} = \frac{\sum_{i=1}^{N}(x_i - \mu_x)(y_i - \mu_y)}{N}$$

$$\textbf{Sample:}\quad s_{xy} = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{n - 1}$$

> ***Note**: this formula **pairs each xᵢ with yᵢ**.* —— **x 和 y 必须配对相乘，配错行就全错。**

**分母规律同 L2**：population 用 **N**，sample 用 **n − 1**。

### 例题：Electronics（10 周广告数 x 与销售额 y）

**Step 1：两个均值**

$$\bar{x} = \frac{30}{10} = 3 \qquad \bar{y} = \frac{510}{10} = 51$$

**Step 2：计算表**（考试模板）

| xᵢ | yᵢ | xᵢ − x̄ | yᵢ − ȳ | (xᵢ − x̄)(yᵢ − ȳ) |
| --- | --- | --- | --- | --- |
| 2 | 50 | −1 | −1 | 1 |
| 5 | 57 | 2 | 6 | 12 |
| 1 | 41 | −2 | −10 | 20 |
| 3 | 54 | 0 | 3 | 0 |
| 4 | 54 | 1 | 3 | 3 |
| 1 | 38 | −2 | −13 | 26 |
| 5 | 63 | 2 | 12 | 24 |
| 3 | 48 | 0 | −3 | 0 |
| 4 | 59 | 1 | 8 | 8 |
| 2 | 46 | −1 | −5 | 5 |
| **Σ** | | **0** | **0** | **99** |

**两个自查点**：Σ(xᵢ − x̄) = **0**，Σ(yᵢ − ȳ) = **0**。不等于 0 → 均值算错。

**Step 3：**

$$s_{xy} = \frac{99}{10 - 1} = \frac{99}{9} = \mathbf{11}$$

> **Interpretation**：There is a **positive linear relationship** between commercials and sales volume.

### 怎么读符号

| **s_xy** | 含义 |
| --- | --- |
| **positive (+)** | **positive linear relation**：x 增大时 y 线性增大 |
| **negative (−)** | **negative linear relation**：x 增大时 y 线性**减小** |
| **≈ 0** | **NO linear relation** |

**⚠️ s_xy = 11 只说明"是正的"，不能说明"关系强不强"。**

### ⭐⭐ 协方差的致命缺陷

> The covariance value ranges from **−∞ to +∞**，**depends on the units of measurement** for x and y.
> The values of covariance **cannot be used to fully compare how strong or weak** the relationship is.

**身高-体重例子（同一组人）：**

| 用 **cm** | | 用 **m** | |
| --- | --- | --- | --- |
| x₁ = 166, 180, 155 | | x₂ = 1.66, 1.80, 1.55 | |
| **s_{x₁y} = 192** | | **s_{x₂y} = 1.92** |

**同一批人、同一个关系，只因为单位从 cm 换成 m，协方差从 192 变成 1.92（差 100 倍）。**

$$\boxed{\text{Covariance 有单位} \Rightarrow \text{不能跨数据比较强弱，只能看符号}}$$

**这就是 correlation 存在的唯一理由。**

---

## 6. Correlation Coefficient（相关系数）

> The **correlation coefficient** is a measure of the **strength of a linear relation** between two variables which are **not affected by the units of measurement**.
> We introduce the **Pearson product moment correlation coefficient**.

$$\textbf{Sample:}\quad r_{xy} = \frac{s_{xy}}{s_x s_y} \qquad \textbf{Population:}\quad \rho_{xy} = \frac{\sigma_{xy}}{\sigma_x \sigma_y}$$

| 数据 | 符号 | 字母 |
| --- | --- | --- |
| **Sample** | **r** | Lowercase **Roman** letter |
| **Population** | **ρ**（rho） | Lowercase **Greek** letter |

### 例题：Electronics 的 r

$$s_x = \sqrt{\frac{20}{9}} \approx 1.49 \qquad s_y = \sqrt{\frac{566}{9}} \approx 7.93$$

$$r_{xy} = \frac{11}{(1.49)(7.93)} = \mathbf{0.93}$$

> **很强的正线性关系（strong positive linear relationship）**。

### 五条性质（必背）

1. **always between −1 and +1** —— 永远在 −1 到 +1 之间
2. **the sign matches the direction** —— 符号 = 方向
3. **the closer to +1, the stronger the positive** linear association
4. **the closer to −1, the stronger the negative** linear association
5. **the closer to 0, the weaker the linear** association

**粗判标准**：|r| < 0.3 弱、0.3–0.7 中等、> 0.7 强。

### Perfect Positive Linear Relationship（r = 1）

| xᵢ | yᵢ | xᵢ − x̄ | (xᵢ − x̄)² | yᵢ − ȳ | (yᵢ − ȳ)² | (xᵢ − x̄)(yᵢ − ȳ) |
| --- | --- | --- | --- | --- | --- | --- |
| 5 | 10 | −5 | 25 | −20 | 400 | 100 |
| 10 | 30 | 0 | 0 | 0 | 0 | 0 |
| 15 | 50 | 5 | 25 | 20 | 400 | 100 |
| **Σ** | | **0** | **50** | **0** | **800** | **200** |

$$s_x = \sqrt{\frac{50}{2}} = 5 \qquad s_y = \sqrt{\frac{800}{2}} = 20 \qquad s_{xy} = \frac{200}{2} = 100$$

$$r_{xy} = \frac{100}{(5)(20)} = \mathbf{1} \quad \text{（perfect positive）}$$

---

## 关键公式（课件 Key Formulas）

| 概念 | 公式 |
| --- | --- |
| **Population Covariance** | $\sigma_{xy} = \dfrac{\sum(x_i-\mu_x)(y_i-\mu_y)}{N}$ |
| **Sample Covariance** | $s_{xy} = \dfrac{\sum(x_i-\bar{x})(y_i-\bar{y})}{n-1}$ |
| **Correlation (Population)** | $\rho_{xy} = \dfrac{\sigma_{xy}}{\sigma_x\sigma_y}$ |
| **Correlation (Sample)** | $r_{xy} = \dfrac{s_{xy}}{s_x s_y}$ |

**理解**：$r$ 就是**用两个标准差把协方差标准化**，把单位除掉，只剩 [−1, +1] 的尺度。

---

## 易错点

1. **用 Empirical Rule 却没检查分布** —— 非钟形只能用 **Chebyshev**。
2. **z-score 用了 σ 而不是 s** —— sample data 用 **s**。
3. **以为 IQR 法和 z 法结论一定一致** —— 不一定（本例就是反例）。
4. **协方差分母用 n** —— **s_xy 除以 n − 1**。
5. **x 和 y 配对错位** —— 第 i 个 x 必须配第 i 个 y。
6. **说"协方差 192 > 1.92，所以关系更强"** —— **绝对错**，只能看符号。
7. **用 r 判断因果** —— **correlation ≠ causation**，商科必考。
8. **以为 r 能衡量任何关系** —— r **只衡量线性**。y = x² 时 r 可能接近 0，但不是"没关系"。

---

## 考试怎么考

| LO | 题型 | 位置 |
| --- | --- | --- |
| LO 1 | 给 x̄, s, xᵢ 算 z 并解释"几个标准差" | A / B |
| LO 2 | Chebyshev 求"至少多少比例" / 判断该用哪种 | **A 高频** |
| LO 3 | 用 \|z\| > 3 判断离群值 | A |
| LO 4 | 算 **s_xy**（要写完整计算表） | **B 常见** |
| LO 5 | 算 **r_xy** 并解释方向 + 强度 | **B 常见** |

**约 8–12 分**。covariance/correlation 的计算题最易失分（一张 10 行 × 5 列的大表，表格一乱全废）。

### 做题模板

```
Step 1  算 x̄ 和 ȳ
Step 2  列表：xᵢ | yᵢ | (xᵢ−x̄) | (yᵢ−ȳ) | (xᵢ−x̄)(yᵢ−ȳ)
Step 3  检查 Σ(xᵢ−x̄)=0，Σ(yᵢ−ȳ)=0
Step 4  s_xy = Σ(xᵢ−x̄)(yᵢ−ȳ) / (n−1)
Step 5  s_x, s_y = √[Σ(·)²/(n−1)]
Step 6  r = s_xy / (s_x·s_y)
Step 7  解释：sign → 方向；|r| → 强度；注明 correlation ≠ causation
```
