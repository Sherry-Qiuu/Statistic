# Lecture 8 · Estimation and Confidence Intervals

> **本讲主线**：点估计只给一个数，但那个数几乎一定不等于真值；所以给它加一个"误差范围"，把"我猜 μ = 82"变成"我 95% 相信 μ 在 78.08 到 85.92 之间"。

**Reading**：Ch 8: 8.1–8.4
**LO**：σ known 时算 ME 与区间；**t distribution**；σ unknown 时算区间；**sample size determination**；**population proportion** 的区间。

---

## 1. 区间估计的通用形式

$$\textbf{Interval Estimate} = \textbf{Point estimate} \pm \textbf{Margin of error}$$

$$\hat{\theta} \pm ME$$

| 估什么 | 区间形式 |
| --- | --- |
| **population mean** | **x̄ ± ME** |
| **population proportion** | **p̄ ± ME** |

**Margin of error (ME)** 由三件事决定：

1. **desired level of confidence**
2. **critical value**（z 或 t）
3. **standard error**

> 正好对应 **ME = z_{α/2} × σ/√n** 的三个零件：**系数 × 标准误**。

---

## 2. Confidence Interval 与 Confidence Level

设 **θ** 是未知总体参数，由样本得到 a、b，使

$$P(a < \theta < b) = 1 - \alpha$$

| 术语 | 英文 | 例子 |
| --- | --- | --- |
| a 到 b | **100(1−α)% confidence interval** | 95% CI |
| 100(1−α)% | **confidence level** = **confidence coefficient** | 95% |
| α | **significance level** | 5% |

$$\alpha = 1 - \text{confidence level}$$

- 95% → **α = 0.05**；99% → **α = 0.01**；90% → **α = 0.10**

**为什么是 α/2**：两条尾巴。95% 中间留下，剩下 5% **平均分给左右**（各 0.025）。

> **忘记除以 2 是本节第一大错误。**

---

## 3. 临界值 z_{α/2}

**critical value**：右尾面积为 **α/2** 时对应的 z 值（等价于左尾面积 1 − α/2）。

### 必须背下来的三个值

| **Confidence Level** | **α** | **α/2** | **z_{α/2}** |
| --- | --- | --- | --- |
| **90%** | 0.10 | 0.05 | **1.645** |
| **95%** | 0.05 | 0.025 | **1.96** |
| **99%** | 0.01 | 0.005 | **2.576** |

> **小坑**：课件表格里 90% 那行写的是 **z₀.₀₅ = 1.645**，下标**永远是右尾面积 α/2**，不是 α。

---

## 4. σ **Known** 的均值区间

$$\boxed{\bar{x} \pm z_{\alpha/2}\,\frac{\sigma}{\sqrt{n}}} \qquad \textbf{Margin of Error} = z_{\alpha/2}\frac{\sigma}{\sqrt{n}}$$

### 上下限与宽度

$$UCL = \bar{x} + z_{\alpha/2}\frac{\sigma}{\sqrt{n}} \qquad LCL = \bar{x} - z_{\alpha/2}\frac{\sigma}{\sqrt{n}}$$

$$\boxed{\textbf{Width} = 2 \times ME}$$

| 缩写 | 全称 | 中文 |
| --- | --- | --- |
| **UCL** | **Upper Confidence Limit** | 置信上限 |
| **LCL** | **Lower Confidence Limit** | 置信下限 |

**⚠️ 题目问"区间有多宽"答 2×ME，不要只写 ME。**

### 例题：Lloyd's Department Store

**已知**：每周抽 n = 100；历史数据 σ = **\$20**（known），总体正态；本周 **x̄ = \$82**。求 95% 的 ME 与 CI。

**Step 1**：95% → α/2 = 0.025 → **z = 1.96**

**Step 2**：$ME = 1.96 \times 20/\sqrt{100} = 1.96 \times 2 = \mathbf{3.92}$

**Step 3**：$82 \pm 3.92 \;\Rightarrow\; \mathbf{(78.08,\ 85.92)}$

### 三种置信水平对比（一定要记）

| 置信水平 | z_{α/2} | ME | 区间 |
| --- | --- | --- | --- |
| **90%** | 1.645 | 82 ± **3.29** | **(78.71, 85.29)** |
| **95%** | 1.96 | 82 ± **3.92** | **(78.08, 85.92)** |
| **99%** | 2.576 | 82 ± **5.15** | **(76.85, 87.15)** |

**规律**：置信水平越高 → z 越大 → 区间**越宽**。

> **置信度 vs 精度 的 trade-off**：想要更"有把握"，就得接受更"模糊"。

### ⭐ 95% 到底怎么解释（最经典的陷阱题）

**✅ 正确**：
> We are **95% confident** that the interval between 78.08 and 85.92 **includes** the population mean.
> **95% of all intervals** constructed this way will contain μ.

**❌ 错误**：
> ~~"μ 有 95% 的概率落在 78.08 到 85.92 之间"~~

**为什么错**：**μ 是一个固定的数**，它要么在区间里、要么不在。**概率在"区间"上，不在"μ"上。**

> **撒网捕鱼**：鱼（μ）不动，网（区间）每次撒的位置不同。95% 指"**这套撒网方法有 95% 概率网住鱼**"。

---

## 5. 影响区间宽度的因素

### 三个特征

| 变化 | 对 CI 宽度的影响 |
| --- | --- |
| **σ 增大** | **变宽** ↑ |
| **n 增大** | **变窄** ↓ |
| **置信水平提高** | **变宽** ↑ |

### 怎么缩小 ME

$$ME = z_{\alpha/2}\frac{\sigma}{\sqrt{n}}$$

| 方法 | 可行性 |
| --- | --- |
| ① 减小 standard error（减小 σ） | 很难，σ 是客观的 |
| ② **增大 sample size n** | ✅ **最实用**（花钱花时间） |
| ③ 降低 confidence level | ✅ 立刻见效，但**牺牲把握** |

→ 实务中通常是"**加样本量**"，这就引出 sample-size determination。

---

## 6. t Distribution

### 6.1 为什么需要 t

现实中几乎永远**不知道 σ**，只能用 **s** 代替。但 s 本身也是**随机变量**（每次抽样都不同），带来**额外的波动**。所以分布不再标准正态，而是**更胖**（fatter tails）：

- **正态**：已知 σ，只承担一种随机性（x̄）
- **t 分布**：用 s 估 σ，承担**两种**随机性（x̄ 和 s）

### 6.2 四条性质

1. 用在 **σ unknown** 且 **n 较小**时，用 **s** 估计 σ
2. **a family of similar probability distributions**，每一条由 **degrees of freedom** 决定：

$$\boxed{v = n - 1}$$

3. **df 越大，t 越接近 S.N.D**
4. **symmetric**，**mean = 0**

> **标准做法：σ unknown 就用 t**，不要图省事。n 很大时 t 与 z 几乎一样，但用对才不扣分。

### 6.3 查 t 表（只给上尾面积）

$$t_{\alpha/2}\ \text{是使右尾面积为}\ \alpha/2\ \text{的 t 值（df = } n-1\text{）}$$

> 95% CI、n = 70 → df = **69** → 用 **0.025 列** → **t = 1.995**

| Area in upper tail | 0.20 | 0.10 | 0.05 | **0.025** | 0.01 | 0.005 |
| --- | --- | --- | --- | --- | --- | --- |
| **t (df = 69)** | .847 | 1.294 | 1.667 | **1.995** | 2.382 | 2.649 |

> **一定用 α/2 那一列**。95% CI 用 **0.025**，不是 0.05。

### 6.4 查表练习

| 条件 | 答案 | 思路 |
| --- | --- | --- |
| Upper tail 0.025, df = **12** | **2.179** | 直接查 |
| P(t ≥ t_α) = 0.025, df = **30** | **2.042** | 同上，换 df |
| **95%** between two t's, df = **45** | **±2.014** | 中间 95% → 两尾各 2.5% → 查 0.025 → 对称取正负 |
| **Lower** tail 0.05, df = **50** | **−1.676** | 下尾 → 查上尾 → 加负号 |

---

## 7. σ **Unknown** 的均值区间

$$\boxed{\bar{x} \pm t_{v,\alpha/2}\,\frac{s}{\sqrt{n}}} \qquad v = n-1$$

| | σ **known** | σ **unknown** |
| --- | --- | --- |
| 系数 | **z_{α/2}** | **t_{v,α/2}** |
| 分母 | **σ**/√n | **s**/√n |
| 需要 df | 不需要 | **df = n − 1** |

**结构完全一样，只是"z 换 t、σ 换 s、多一个 df" —— 三件事一起变。**

### 例题：信用卡债务

**已知**：n = **70**，x̄ = **\$9312**，s = **\$4007**，σ unknown，求 95% CI

**Step 1**：df = 70 − 1 = **69**；95% → 0.025 列 → **t = 1.995**

**Step 2**：$s/\sqrt{n} = 4007/\sqrt{70} \approx 478.9$

**Step 3**：$9312 \pm 1.995(478.9) = 9312 \pm 955$

$$\boxed{(\$8357,\ \$10267)}$$

**Step 4 解释**：
> We are **95% confident** that the mean credit card balance for **all U.S. households** is **between \$8357 and \$10267**.

**两个细节**：题目给 **s** 就必须用 **t**；n = 70 虽不小，但 σ unknown 时标准做法**仍用 t**。

---

## 8. Sample-Size Determination

从 ME 定义反解 n：

$$ME = z_{\alpha/2}\frac{\sigma}{\sqrt{n}} \;\Longrightarrow\; \boxed{n = \frac{(z_{\alpha/2})^2\,\sigma^2}{ME^2}}$$

**注意分子是 σ²（方差）而不是 σ。**

### 例题：金属棒

**已知**：σ = **1.8 mm**；原来 n = 9 时 99% CI 是 194.65–197.75（半宽 ±1.55，太宽）；要求 99% 置信、**半宽不超过 0.50 mm**。

**Step 1**：**ME = 0.50**，**σ = 1.8**，99% → **z₀.₀₀₅ = 2.576**

**Step 2**

$$n = \frac{(2.576)^2(1.8)^2}{(0.5)^2} = \frac{21.50}{0.25} = \mathbf{85.996}$$

**Step 3 向上取整**

$$\boxed{n = 86}$$

**⚠️ 必须向上取整（round up），不能四舍五入。**

**理由**：85.996 表示"**至少**要 85.996 个"。取 85 就**不够**，ME 会**超过** 0.50。**只要小数部分不是 0，就进一位**（85.001 也要 86）。

---

## 9. Population Proportion 的区间（Large Samples）

$$\boxed{\bar{p} \pm z_{\alpha/2}\sqrt{\frac{\bar{p}(1-\bar{p})}{n}}}$$

| 零件 | 含义 |
| --- | --- |
| **p̄** | sample proportion |
| **√(p̄(1−p̄)/n)** | **standard error of the proportion** |
| **z_{α/2}** | 标准正态临界值（**这里永远用 z，没有 t**） |

**前提条件**：

$$\boxed{n\bar{p} \ge 5 \quad \text{and} \quad n(1-\bar{p}) \ge 5}$$

满足后 p̄ 的抽样分布才能用正态近似。

> **注意用 p̄ 而不是 p！** 因为 p 未知，只能用样本比例 p̄ 去检验条件 —— 这是和 L7 的细微差别。

**比例的区间估计没有"σ unknown 版"** —— 因为标准误里根本没有 σ。

---

## 10. 决策树（做题第一步）

```
Can the population standard deviation σ be assumed known?
        │
   ┌────┴────┐
  Yes        No
   │          │
   ▼          ▼
x̄ ± z_{α/2}·σ/√n     用 s 估计 σ → x̄ ± t_{α/2}·s/√n
```

**做题第一步只问一句**：**题目给的是 σ 还是 s？**
- 给 **σ** → **z**
- 给 **s**（或只给样本数据）→ **t**，并算 **df = n − 1**

---

## 关键公式（课件 Key Formulas）

| 场景 | 公式 |
| --- | --- |
| **Mean, σ known** | $\bar{x} \pm z_{\alpha/2}\dfrac{\sigma}{\sqrt{n}}$ |
| **Mean, σ unknown** | $\bar{x} \pm t_{v,\alpha/2}\dfrac{s}{\sqrt{n}}$，**v = n − 1** |
| **Proportion** | $\bar{p} \pm z_{\alpha/2}\sqrt{\dfrac{\bar{p}(1-\bar{p})}{n}}$ |
| **Sample size (mean)** | $n = \dfrac{(z_{\alpha/2})^2\sigma^2}{ME^2}$ |

---

## 易错点

1. **z 的下标用 α 而不是 α/2** —— 95% → **1.96**，不是 1.645。
2. **σ unknown 时用了 z** —— 给 **s** 就用 **t**，并写出 df。
3. **忘记算 df** —— t 和 df 是**一对**。
4. **查 t 表用错列** —— 95% CI → **0.025** 列。
5. **样本量没有向上取整** —— 85.996 → **86**。
6. **把 "95% confident" 说成 "95% probability that μ is in the interval"** —— 概率在**区间**上。

---

## 考试怎么考

| LO | 题型 |
| --- | --- |
| LO 1 | 给 x̄、σ、n、置信水平 → 求 ME 和 CI |
| LO 2 | 概念题：t 分布性质、df、为什么比正态胖 |
| LO 3 | 给 x̄、s、n → 用 t 求 CI（**最主流大题**） |
| LO 4 | 给定 ME 反求 n（注意向上取整） |
| LO 5 | 给 p̄、n → 求比例 CI（先验 np̄ ≥ 5） |

### 万能四步模板

```
1. 判断：给 σ 还是 s → 决定 z 还是 t
2. 找临界值：确定置信水平 → α/2 → 查表（t 要 df = n−1）
3. 算 ME = 临界值 × 标准误
4. 写区间 + 一句解释 "We are __% confident that ... lies between __ and __"
```

> **别忘最后那句解释** —— 解释部分常常单独给分。
