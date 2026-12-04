# Lecture 5 · Discrete Probability Distributions

> **本讲主线**：离散型随机变量的每一个取值都对应一个概率，列成表就是它的**概率分布**。这节课只讲两个"能算出来"的分布：**Binomial（二项）** 和 **Poisson（泊松）**。

**Reading**：Ch 5: 5.1–5.3, 5.5, 5.6
**LO**：建立离散概率分布；算 **expected value / variance / standard deviation**；用 **binomial** 与 **Poisson probability function**；算两者的 E / Var / SD。

> **注**：课件实际也讲了 **5.4（bivariate, covariance, correlation）**，与 L3 内容重叠但用联合分布表处理 —— 建议按 PPT 为准，都看。

---

## 1. Random Variable（随机变量）

> A **random variable** is a **numerical description of the outcome of an experiment**.

**必须养成的习惯**：看到题第一句先写

> **Let x = ______**

把"x 具体代表什么"用英文写清楚（如 *x = the number of cars sold during a day*）。**这一步写不清，后面全错。**

| 类型 | 特征 | 例子 |
| --- | --- | --- |
| **Discrete** | 有限个值，或 0,1,2,… 这样的可数列 | 卖出几辆车 |
| **Continuous** | 区间内任何值 | 身高、时间 |

> **判断口诀**：能一个一个数出来的是 **discrete**；数不出来、要量的（区间里任意值）是 **continuous**。

**硬币例子**：掷两次，x = 正面朝上次数 → (H,H)=2, (H,T)=1, (T,H)=1, (T,T)=0 → **只有 0、1、2 三个值 → discrete**。

> **注意**：(H,T) 和 (T,H) 是**两个不同 outcome**，但 **x 值相同**。这正是后面二项要乘 C(n,x) 的原因。

---

## 2. 建立概率分布（DiCarlo Motors 例）

**原始数据**：观察 300 天，x = 一天卖出的汽车数

| x | 天数 | f(x) |
| --- | --- | --- |
| 0 | 54 | **54/300 = 0.18** |
| 1 | 117 | **0.39** |
| 2 | 72 | **0.24** |
| 3 | 42 | **0.14** |
| 4 | 12 | **0.04** |
| 5 | 3 | **0.01** |
| **合计** | **300** | **1.00** |

**核心思路**：**relative frequency（相对频率）→ probability（概率）**

### 两个必须满足的条件

$$\boxed{0 \le f(x) \le 1 \qquad \text{and} \qquad \sum_x f(x) = 1}$$

**用途一（自查）**：表加起来不等于 1 → 中间某步一定错。
**用途二（考题）**：给表留一个空缺 k，令总和 = 1 反解。

**图形表示**：**bar chart / spike chart** —— 每个 x 上方一根竖线，**高度 = 概率**。

> 对比 L6：**离散画柱子（高度是概率），连续画曲线（面积是概率）。**

---

## 3. Expected Value 与 Variance

### 3.1 Expected Value（期望值）

$$\boxed{E(x) = \mu = \sum_x x \cdot f(x)}$$

**每个值乘上它的概率，再加起来** —— 加权平均。

$$E(x) = 0(0.18) + 1(0.39) + 2(0.24) + 3(0.14) + 4(0.04) + 5(0.01) = \mathbf{1.50}$$

**读法**：长期来看平均每天卖 **1.5 辆**。

> **1.5 辆车现实中不存在，但没关系** —— 期望值是**长期平均**，不必是一个可能取值。

**延伸**：一个月 30 天 → $30 \times 1.50 = \mathbf{45}$ 辆/月。
**期望值可以乘常数**：$E(ax) = a\,E(x)$。

### 3.2 Variance（方差）

$$\boxed{\sigma^2 = Var(x) = \sum_x (x - \mu)^2 f(x)}$$

**四步**：① 算 (x − μ) → ② 平方 → ③ 乘 f(x) → ④ 求和

| x | x − μ | (x − μ)² | f(x) | (x − μ)²f(x) |
| --- | --- | --- | --- | --- |
| 0 | −1.50 | 2.25 | .18 | .4050 |
| 1 | −0.50 | .25 | .39 | .0975 |
| 2 | 0.50 | .25 | .24 | .0600 |
| 3 | 1.50 | 2.25 | .14 | .3150 |
| 4 | 2.50 | 6.25 | .04 | .2500 |
| 5 | 3.50 | 12.25 | .01 | .1225 |
| | | | | **1.2500** |

$$\sigma^2 = \mathbf{1.25} \qquad \sigma = \sqrt{1.25} \approx \mathbf{1.118}$$

**为什么平方**：不平方的话 (x−μ)·f(x) 正负**正好抵消**，永远是 0。

> **方差单位是平方单位（辆²），解释时必须用 σ（辆）。**

---

## 4. Bivariate（双变量）· Covariance & Correlation

### 4.1 联合分布（Joint Probability Distribution）

DiCarlo 两门店：x = Saratoga 销量（0–5），y = Geneva 销量（0–3）。300 天除 300 得联合概率表。

- **最右一列** = **marginal distribution of y**
- **最下一行** = **marginal distribution of x**
- **marginal 的含义**：把不关心的变量**求和消掉**

> 底部那行正好是 Case 1 的分布（.18, .39, .24, .14, .04, .01）—— 这是**验证**。

**边缘分布：**
- x (Saratoga)：E(x) = **1.50**，Var(x) = **1.25**
- y (Geneva)：分布 .2867, .3700, .2567, .0867 → E(y) = **1.1435**，Var(y) = **0.8696**

> **Saratoga 卖得更多（1.50 > 1.14），也更不稳定（1.25 > 0.87）。**

### 4.2 总销量 S = x + y

**同一个 S 可由多种 (x, y) 组合得到，必须把概率加起来：**

| S | 组合 | 概率 |
| --- | --- | --- |
| 0 | (0,0) | 0.07 |
| 1 | (0,1)+(1,0) | 0.10 + 0.07 = **0.17** |
| 2 | (0,2)+(1,1)+(2,0) | 0.08+0.12+0.03 = **0.23** |
| … | | |
| 7 | (2,5)+(3,4) | 0.0067+0.0167 = **0.0233** |
| 8 | (3,5) | **0** |

$$E(S) = \mathbf{2.6433} \qquad Var(S) = \mathbf{2.3895}$$

**验证**：$E(S) = E(x) + E(y) = 1.50 + 1.1435 = 2.6435 \approx 2.6433$ ✓

**但方差不能直接加！** $Var(x) + Var(y) = 2.1196 \ne 2.3895$ —— 多出的 0.27 就是 **covariance** 的贡献。

### 4.3 Linear Combination 公式（必背）

设 **w = ax + by**：

$$\boxed{E(w) = a\mu_x + b\mu_y}$$

$$\boxed{Var(w) = a^2Var(x) + b^2Var(y) + 2ab\,Cov(x,y)}$$

| 操作 | 期望 | 方差 |
| --- | --- | --- |
| **加法**（a=b=1） | 直接相加 ✅ | 相加，**但要加 2Cov** |
| **乘常数**（w = ax） | 乘 a ✅ | 乘 **a²**（不是 a） |
| **相减**（w = x − y） | 相减 ✅ | **Var(x) + Var(y) − 2Cov** |

**⚠️ 两个易错点**：**Var(ax) = a²Var(x)**；**方差永远不能相减**。

### 4.4 Covariance 与 Correlation

$$Cov(x,y) = \sigma_{xy} = \frac{Var(S) - Var(x) - Var(y)}{2} = \frac{2.3895 - 0.8696 - 1.25}{2} = \mathbf{0.1350}$$

$$\sigma_x = \sqrt{0.8696} = 0.9325 \qquad \sigma_y = \sqrt{1.25} = 1.1180$$

$$\boxed{Corr(x,y) = \rho_{xy} = \frac{\sigma_{xy}}{\sigma_x\sigma_y} = \frac{0.1350}{(0.9325)(1.1180)} = 0.1295}$$

**结论**：a **very weak positive linear relationship** between the two dealerships.

| | **Covariance** | **Correlation** |
| --- | --- | --- |
| 范围 | **无界** | **−1 到 +1** |
| 单位 | **有单位** | **无单位** |
| 用途 | 塞进方差公式 | **判断强弱** |

---

## 5. Binomial Distribution（二项分布）

### 5.1 四个性质（必须逐条检查）

| # | 英文 | 中文 |
| --- | --- | --- |
| 1 | a sequence of **n identical trials** | n 次相同试验 |
| 2 | **Two outcomes: success and failure** | 每次只有两个结果 |
| 3 | **p** and **1 − p** **do not change** from trial to trial | 概率不变 |
| 4 | The trials are **independent** | 相互独立 |

> 满足 2–4 的过程叫 **Bernoulli process**。关注点是"**n 次试验中成功的次数 x**" → **discrete**。

**⚠️ 考试必做：拿到题先逐条对照这四句话。少一条就不能用二项。**

### 5.2 概率函数

$$\boxed{f(x) = \binom{n}{x} p^x (1-p)^{n-x}} \qquad \binom{n}{x} = \frac{n!}{x!\,(n-x)!}$$

**公式为什么长这样**：

$$f(x) = \underbrace{\binom{n}{x}}_{\text{①有多少种排列}} \times \underbrace{p^x(1-p)^{n-x}}_{\text{②每一种排列的概率}}$$

### 5.3 例题：Decathlon（n = 3，p = 0.30，求恰好 2 人购买）

**Step 1 验证四性质** ✅ 全部满足

**Step 2 列出所有"2 成功"的排列**：(S,S,F)、(S,F,S)、(F,S,S)，每种概率都是 $(0.30)^2(0.70) = 0.063$

> ⚠️ 课件特意标注：**(0.063 is NOT the final answer)** —— 那只是**一种**排列。

**Step 3 乘排列数**

$$\binom{3}{2} = 3 \qquad f(2) = 3 \times 0.063 = \mathbf{0.189}$$

**完整分布**：x = 0 → .343；1 → .441；**2 → .189**；3 → .027（合计 1.000 ✓）

### 5.4 期望与方差（必背）

$$\boxed{E(x) = \mu = np} \qquad \boxed{Var(x) = \sigma^2 = np(1-p)} \qquad \boxed{\sigma = \sqrt{np(1-p)}}$$

> n = 3, p = 0.3 → E = 0.9，Var = 0.63，σ ≈ 0.794

> **跨课联系**：**np(1−p)** 在 L6 用来判断"能否正态近似（np ≥ 5 且 n(1−p) ≥ 5）"，在 L7 出现在 **p̄ 的标准误**里。

---

## 6. Poisson Distribution（泊松分布）

### 6.1 它解决什么

> The **Poisson probability distribution** gives the probability of a given number of events occurring in a **fixed interval of time or space**.

**常用场景**：**random arrivals in waiting line situations** —— 一小时内到洗车店的车、10 英里公路需修补次数、100 英里管道泄漏点。

**两个性质**：
1. 任意两个**等长区间**内发生的概率**相同**
2. 任一区间的发生/不发生，**与其他区间独立**

### 6.2 概率函数

$$\boxed{f(x) = \frac{\mu^x e^{-\mu}}{x!}}$$

| 符号 | 含义 |
| --- | --- |
| **x** | 区间内的发生次数 |
| **f(x)** | 发生 x 次的概率 |
| **μ** | 该区间的**平均**发生次数 |
| **e** | ≈ 2.71828 |

**⭐ 最重要性质：**

$$\boxed{\sigma^2 = \mu \quad \text{（variance is equal to the mean）}}$$

**泊松只有一个参数 μ**，知道均值就知道方差和标准差（σ = √μ）。

> **考试问"方差"答 μ；问"标准差"答 √μ。别写反。**

### 6.3 泊松是二项的极限

当 **n → ∞、p → 0、且 np = μ 保持有限**时，二项分布收敛于泊松。

**直觉**：**n 很大、每次成功概率极小**（如"某城市一天出车祸"）。**实用判断：n ≥ 20 且 p ≤ 0.05** 时，常用泊松代替二项。

### 6.4 例题：UNNC 复印机（μ = 2，5 分钟内超过 2 人来）

**Step 1** 到达独立、速率恒定 → 泊松，**μ = 2**

**Step 2** 把"超过 2 个"转补事件

$$P(x > 2) = 1 - P(x \le 2) = 1 - f(0) - f(1) - f(2)$$

> **为什么用补事件**："超过 2" 包括 3, 4, 5, …，**无穷多个**算不完。

**Step 3**

$$f(0) = \frac{e^{-2}2^0}{0!} \approx 0.135 \quad f(1) \approx 0.271 \quad f(2) \approx 0.271$$

**Step 4**

$$P(x > 2) = 1 - 0.135 - 0.271 - 0.271 = \mathbf{0.323}$$

**注意 0! = 1**（不是 0，也不是没定义）。

---

## 关键公式（课件 Key Formulas）

| 概念 | 公式 |
| --- | --- |
| **E(x)** 离散 | $E(x) = \mu = \sum x f(x)$ |
| **Var(x)** 离散 | $\sigma^2 = \sum (x-\mu)^2 f(x)$ |
| **Cov(x,y)** | $\sigma_{xy} = \sum\sum (x-\mu_x)(y-\mu_y) f(x,y)$ |
| **Corr(x,y)** | $\rho = Cov(x,y)/(\sigma_x\sigma_y)$ |
| **E(w)**, w = ax + by | $a\mu_x + b\mu_y$ |
| **Var(w)**, w = ax + by | $a^2\sigma_x^2 + b^2\sigma_y^2 + 2ab\sigma_{xy}$ |
| **Binomial f(x)** | $\binom{n}{x}p^x(1-p)^{n-x}$ |
| **Binomial E / Var / σ** | $np$ / $np(1-p)$ / $\sqrt{np(1-p)}$ |
| **Poisson f(x)** | $\mu^x e^{-\mu}/x!$ |

---

## 易错点

1. **概率加起来不等于 1** —— 做完表一定加一遍。
2. **方差公式漏乘 f(x)** —— 必须**乘概率**再求和。
3. **方差用了 x̄ 而不是 μ** —— 这里 E(x) 和 μ 是同一个数。
4. **二项忘记乘 C(n,x)** —— 只算了排列中的一种。
5. **泊松方差当成 √μ** —— **σ² = μ**，**σ = √μ**。
6. **"超过"没转补事件** —— $P(x>k) = 1 - P(x \le k)$，**从 0 加到 k**（最常漏 f(0)）。
7. **Var(x − y) 写成 Var(x) − Var(y)** —— 是 **Var(x) + Var(y) − 2Cov**。
8. **Var(ax) 写成 a·Var(x)** —— 是 **a²Var(x)**。

---

## 考试怎么考

| LO | 题型 |
| --- | --- |
| LO 1 | 频数表 → 概率分布表；检查 Σf(x) = 1 |
| LO 2 | 给分布表算 E / Var / σ（要写计算表） |
| LO 3 | 判断是否二项 → 用 f(x) 算某个 x |
| LO 4 | 算 np、np(1−p)、√np(1−p) |
| LO 5 | 泊松 f(x)，常配 more than / at least |
| LO 6 | 泊松的 μ 与 σ²（方差 = 均值） |

### 快速判别

| | **Binomial** | **Poisson** |
| --- | --- | --- |
| 参数 | **n, p** | **μ**（唯一） |
| 场景 | **固定 n 次试验** | **固定时间内** |
| 均值 | **np** | **μ** |
| 方差 | **np(1−p)** | **μ** |
