# Seminar 2 · 参考答案

**主题**：Continuous Probability Distributions & Sampling and Sampling Distributions（L6 + L7）

> 计算采用标准正态分布表（|z| 保留两位小数），灰色小字给精确值。考试写表值即可。

**配套文件**：[`assets/seminar-02-solutions.pdf`](../assets/seminar-02-solutions.pdf)（可打印版）

---

## 记号与工具

$\Phi(z) = P(Z \le z)$ 是累计标准正态概率（查表）。$P(a \le Z \le b) = \Phi(b) - \Phi(a)$；$\Phi(-z) = 1 - \Phi(z)$。

---

## Question 1 · Find Cumulative Probabilities for the Standard Normal Distribution

### （1）已知 z 是标准正态随机变量，求累计概率

**a.** $P(-1.57 \le z \le 0) = \Phi(0) - \Phi(-1.57) = 0.5000 - 0.0582 = \mathbf{0.4418}$

> $\Phi(0) = 0.5000$，$\Phi(-1.57) = 0.0582$；区间"到 0 为止"所以直接相减。精确值 0.4418

**b.** $P(z \ge -0.23) = 1 - \Phi(-0.23) = 1 - 0.4090 = \mathbf{0.5910}$

> 表只给左侧面积，遇到 ≥ 用 1 减。也可用对称性写成 $\Phi(0.23) = 0.5910$。精确值 0.5910

**c.** $P(z < 1.20) = \Phi(1.20) = \mathbf{0.8849}$

**d.** $P(-1.98 \le z \le 0.49) = \Phi(0.49) - \Phi(-1.98) = 0.6879 - 0.0239 = \mathbf{0.6640}$

> 精确值 0.6641

### （2）已知 z 是标准正态随机变量，反查 z

**a.** Area to the left of z is **0.2119** → $\Phi(z) = 0.2119$ → **z = −0.80**

> 直接在表体内部找 0.2119。面积 < 0.5，z 必为负。

**b.** Area to the right of z is **0.6915** → $\Phi(z) = 1 - 0.6915 = 0.3085$ → **z = −0.50**

> 先换成左侧面积再反查。右侧面积 > 0.5，说明 z 在 0 左边。

**c.** Area between −z and z is **0.9030** → tail $= (1-0.9030)/2 = 0.0485$ → $\Phi(z) = 0.9515$ → **z = 1.66**

> "−z 到 z"对称，先把 1 − 0.9030 平均分成两尾。

**d.** Area between −z and z is **0.2052** → tail $= 0.3974$ → $\Phi(z) = 0.6026$ → **z = 0.26**

---

## Question 2 · Normal Distribution

$X$ = repair cost，$X \sim N(\mu = 367,\ \sigma = 88)$；$z = (x-367)/88$

**a.** Cost > \$450?

$$z = \frac{450-367}{88} = \frac{83}{88} = 0.94$$

$$P(X > 450) = 1 - \Phi(0.94) = 1 - 0.8264 = \mathbf{0.1736}$$

> 精确值 0.1728（若用 z = 0.943 查表则约 0.173）

**b.** Cost < \$250?

$$z = \frac{250-367}{88} = \frac{-117}{88} = -1.33 \qquad P(X < 250) = \Phi(-1.33) = \mathbf{0.0918}$$

**c.** Cost between \$250 and \$450?

$$P(250 < X < 450) = \Phi(0.94) - \Phi(-1.33) = 0.8264 - 0.0918 = \mathbf{0.7346}$$

> 也可用 $1 - 0.1736 - 0.0918 = 0.7346$。精确值 0.7354

**d.** Lower 5% 的临界成本？

$$\Phi(z) = 0.05 \;\Rightarrow\; z = -1.645$$

$$x = \mu + z\sigma = 367 + (-1.645)(88) = 367 - 144.76 = \mathbf{\$222.25}$$

> lower 5% 在均值左边，z 是负的。若表只给 −1.64，则 x = 367 − 144.32 = \$222.68。

---

## Question 3 · Sampling Distribution of x̄

$\mu = 17.5$ weeks，$\sigma = 4$ weeks，$n = 50$

**a.** 描述 x̄ 的抽样分布

- **Form**：无论总体分布形状如何，由 **CLT**，$n = 50 \ge 30$ 时 x̄ 的抽样分布**近似正态**
- **Mean**：$\mu_{\bar{x}} = \mu = \mathbf{17.5}$ weeks
- **Standard error**：$\sigma_{\bar{x}} = \sigma/\sqrt{n} = 4/\sqrt{50} = 4/7.0711 = \mathbf{0.5657}$ weeks

$$\Rightarrow\ \bar{x} \sim N(17.5,\ 0.5657)\ \text{（近似）}$$

> **注意分母是 √n，不是 n。**

**b.** 样本均值在总体均值 ±1 周内？

$$16.5 \le \bar{x} \le 18.5 \qquad z = \pm \frac{1}{0.5657} = \pm 1.77$$

$$P = \Phi(1.77) - \Phi(-1.77) = 0.9616 - 0.0384 = \mathbf{0.9232}$$

> $= 2(0.9616) - 1 = 0.9232$。精确值 0.9229

**c.** 样本均值在 ±1/2 周内？

$$17.0 \le \bar{x} \le 18.0 \qquad z = \pm \frac{0.5}{0.5657} = \pm 0.88$$

$$P = \Phi(0.88) - \Phi(-0.88) = 0.8106 - 0.1894 = \mathbf{0.6212}$$

> $= 2(0.8106) - 1 = 0.6212$。精确值 0.6232

---

## Question 4 · Normal Approximation to the Binomial

$n = 50$，每题四个选项，$p = 0.75$，使用 **continuity correction factor (0.5)**。

**关键公式**：$\mu = np$，$\sigma = \sqrt{np(1-p)}$

### （a）$P(X \ge 43)$

$$\mu = 50(0.75) = 37.5 \qquad \sigma = \sqrt{50(0.75)(0.25)} = \sqrt{9.375} = 3.0619$$

**修正**：$X \ge 43 \to X \ge 42.5$

$$z = \frac{42.5-37.5}{3.0619} = 1.63 \qquad P = 1 - 0.9484 = \mathbf{0.0516} \approx \mathbf{5.16\%}$$

> 精确二项概率 0.0453（4.53%），近似值偏高一点，可接受。

### （b）$P(35 \le X \le 39)$

**修正**：$35 \le X \le 39 \to 34.5 \le X \le 39.5$

$$z_1 = \frac{34.5-37.5}{3.0619} = -0.98 \qquad z_2 = \frac{39.5-37.5}{3.0619} = 0.65$$

$$P = \Phi(0.65) - \Phi(-0.98) = 0.7422 - 0.1635 = \mathbf{0.5787} \approx \mathbf{57.87\%}$$

> 精确二项概率 0.5747（57.47%）。

### （c）$P(X \ge 30)$

**修正**：$X \ge 30 \to X \ge 29.5$

$$z = \frac{29.5-37.5}{3.0619} = -2.61 \qquad P = 1 - 0.0045 = \mathbf{0.9955} \approx \mathbf{99.55\%}$$

> 精确二项概率 0.9937（99.37%）。

### （d）纯猜（p = 0.25），$P(X \ge 30)$

$$\mu = 50(0.25) = 12.5 \qquad \sigma = \sqrt{50(0.25)(0.75)} = 3.0619$$

$$z = \frac{29.5-12.5}{3.0619} = 5.55 \qquad P = 1 - \Phi(5.55) \approx \mathbf{0.0000}$$

> 精确二项概率 ≈ $1.6 \times 10^{-7}$。**结论：不听课靠猜基本不可能及格。**

---

## 答案速查

| Question | Part | Final answer |
| --- | --- | --- |
| **Q1 (1)** | a | $P(-1.57 \le z \le 0) = 0.4418$ |
| | b | $P(z \ge -0.23) = 0.5910$ |
| | c | $P(z < 1.20) = 0.8849$ |
| | d | $P(-1.98 \le z \le 0.49) = 0.6640$ |
| **Q1 (2)** | a | $z = -0.80$ |
| | b | $z = -0.50$ |
| | c | $z = 1.66$（between −1.66 and 1.66） |
| | d | $z = 0.26$（between −0.26 and 0.26） |
| **Q2** | a | $P(X > \$450) = 0.1736$ |
| | b | $P(X < \$250) = 0.0918$ |
| | c | $P(\$250 < X < \$450) = 0.7346$ |
| | d | $x = \$222.25$（5th percentile） |
| **Q3** | a | $\bar{x} \sim N(17.5,\ 0.5657)$；$\sigma_{\bar{x}} = 0.5657$ |
| | b | $P(16.5 \le \bar{x} \le 18.5) = 0.9232$ |
| | c | $P(17.0 \le \bar{x} \le 18.0) = 0.6212$ |
| **Q4** | a | $P(X \ge 43) \approx 5.16\%$ |
| | b | $P(35 \le X \le 39) \approx 57.87\%$ |
| | c | $P(X \ge 30) \approx 99.55\%$ |
| | d | $P(X \ge 30 \mid p=0.25) \approx 0.0000$ |

---

## 要点与易错点

**1. 查表方向**
标准正态表给的是 $\Phi(z)$ = 左侧累计面积。遇到「≥」用 1 − Φ；「区间」用两个累计值相减；「between −z and z」先把 α 平分成两尾。

**2. 反查 z**
先判断正负号：左侧面积 < 0.5 → z < 0；> 0.5 → z > 0。**这一步最容易漏改符号。**

**3. Standard error**
$\sigma_{\bar{x}} = \sigma/\sqrt{n}$，**不是 σ/n，也不是 σ**。

**4. CLT 的适用**
总体分布未知时，$n \ge 30$ 就可认为 x̄ 近似正态。本题 n = 50。

**5. Continuity correction**
X ≥ k 改成 X ≥ k − 0.5；X ≤ k 改成 X ≤ k + 0.5；区间 a ≤ X ≤ b 改成 a − 0.5 到 b + 0.5。**少加这一项是最常见的失分点。**

**6. Percentile**
「lower 5%」是求 **x** 而不是 z：先由 $\Phi(z) = 0.05$ 得 $z = -1.645$，再代回 $x = \mu + z\sigma$。
