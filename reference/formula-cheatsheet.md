# 公式速查表 · L1–L10

> 考试**随卷提供 formulae sheet**，所以这张表不是用来"背"的，而是用来**快速识别"这题该用哪个"**。
> 用法：扫一眼题目关键词 → 找到对应行 → 确认前提条件 → 用公式。

---

## 0. 符号约定

| 总体（parameter） | 样本（statistic） |
| --- | --- |
| **μ**（mean） | **x̄** |
| **σ**（SD） | **s** |
| **p**（proportion） | **p̄** |
| **N**（size） | **n** |

> **希腊字母 = 总体，罗马字母 = 样本。** 唯一例外：**p** 是罗马字母但表示总体比例。

---

## 1. L1 · 数据与描述

| 概念 | 公式 |
| --- | --- |
| 数据总量 | $\text{elements} \times \text{variables}$ |
| **Relative frequency** | $\dfrac{\text{frequency of the class}}{n}$ |
| **Percent frequency** | relative frequency × 100% |

**必查**：relative frequency 总和 = **1.00**；percent frequency 总和 = **100**。

---

## 2. L2 · 位置与离散

| 概念 | 公式 |
| --- | --- |
| **Sample mean** | $\bar{x} = \dfrac{\sum x_i}{n}$ |
| **Population mean** | $\mu = \dfrac{\sum X_i}{N}$ |
| **Weighted mean** | $\bar{x} = \dfrac{\sum w_i x_i}{\sum w_i}$ |
| **Geometric mean** | $\bar{x}_g = \sqrt[n]{x_1 x_2 \cdots x_n}$ |
| **Location of pth percentile** | $L_p = \dfrac{p}{100}(n+1)$ |
| **IQR** | $IQR = Q_3 - Q_1$ |
| **Population variance** | $\sigma^2 = \dfrac{\sum (x_i-\mu)^2}{N}$ |
| **Sample variance** | $s^2 = \dfrac{\sum (x_i-\bar{x})^2}{n-1}$ |
| **Standard deviation** | $s = \sqrt{s^2}$，$\sigma = \sqrt{\sigma^2}$ |
| **Coefficient of variation** | $CV = \left(\dfrac{s}{\bar{x}} \times 100\right)\%$ |

| 判据 | 公式 |
| --- | --- |
| **Lower Limit**（离群值） | $Q_1 - 1.5(IQR)$ |
| **Upper Limit**（离群值） | $Q_3 + 1.5(IQR)$ |
| **Five-number summary** | Min, Q₁, Q₂, Q₃, Max |

> **Percentile 三步**：① 排序 ② $L_p = \frac{p}{100}(n+1)$ ③ 有小数则插值：$v_k + d\,(v_{k+1}-v_k)$

---

## 3. L3 · z-score 与两个变量

| 概念 | 公式 |
| --- | --- |
| **z-score** | $z_i = \dfrac{x_i - \bar{x}}{s}$ |
| **Chebyshev** | $100\left[1 - \dfrac{1}{k^2}\right]\%$（**任意分布**，at least） |
| **Empirical Rule** | ±1σ **68.3%**；±2σ **95.4%**；±3σ **99.7%**（**仅钟形**） |
| **Population covariance** | $\sigma_{xy} = \dfrac{\sum (x_i-\mu_x)(y_i-\mu_y)}{N}$ |
| **Sample covariance** | $s_{xy} = \dfrac{\sum (x_i-\bar{x})(y_i-\bar{y})}{n-1}$ |
| **Correlation（population）** | $\rho_{xy} = \dfrac{\sigma_{xy}}{\sigma_x\sigma_y}$ |
| **Correlation（sample）** | $r_{xy} = \dfrac{s_{xy}}{s_x s_y}$ |

| 判据 | 阈值 |
| --- | --- |
| **z-score outlier** | $\lvert z \rvert > 3$ |

---

## 3.5 L4 · 概率与贝叶斯

| 概念 | 公式 |
| --- | --- |
| **多步实验计数** | $N = n_1 n_2 \cdots n_k$ |
| **Combinations** | $C(n,r) = \dfrac{n!}{r!\,(n-r)!}$ |
| **Permutations** | $P(n,r) = \dfrac{n!}{(n-r)!} = C(n,r)\times r!$ |
| **Complement** | $P(A) = 1 - P(A^c)$ |
| **Addition law** | $P(A \cup B) = P(A) + P(B) - P(A \cap B)$ |
| **Addition law（互斥）** | $P(A \cup B) = P(A) + P(B)$ |
| **Conditional probability** | $P(A \mid B) = \dfrac{P(A\cap B)}{P(B)}$ |
| **Multiplication law** | $P(A\cap B) = P(A)P(B\mid A)$ |
| **Multiplication law（独立）** | $P(A\cap B) = P(A)P(B)$ |
| **Total probability** | $P(B) = \sum_i P(A_i)P(B\mid A_i)$ |
| **Bayes' theorem** | $P(A_i \mid B) = \dfrac{P(A_i)P(B\mid A_i)}{\sum_j P(A_j)P(B\mid A_j)}$ |

| 判据 | 条件 |
| --- | --- |
| **互斥（mutually exclusive）** | $P(A\cap B) = 0$ |
| **独立（independent）** | $P(A\mid B) = P(A)$，即 $P(A\cap B)=P(A)P(B)$ |

> **贝叶斯表格四步**：① prior + conditional ② joint = prior × conditional ③ 分母 = Σ joint ④ posterior = joint ÷ 分母。
> **后验必须相加 = 1**（用来验算）。

---

## 4. L5 · 离散分布

| 概念 | 公式 |
| --- | --- |
| **E(x)**（一般离散） | $E(x) = \mu = \sum x\,f(x)$ |
| **Var(x)**（一般离散） | $\sigma^2 = \sum (x-\mu)^2 f(x)$ |
| **Binomial f(x)** | $\dbinom{n}{x} p^x (1-p)^{n-x}$ |
| **Binomial E / Var / SD** | $np$ / $np(1-p)$ / $\sqrt{np(1-p)}$ |
| **Poisson f(x)** | $\dfrac{\mu^x e^{-\mu}}{x!}$ |
| **Poisson E / Var / SD** | $\mu$ / $\mu$ / $\sqrt{\mu}$ |
| **Linear combination** $w = ax+by$ | $E(w) = a\mu_x + b\mu_y$ |
| | $Var(w) = a^2\sigma_x^2 + b^2\sigma_y^2 + 2ab\,\sigma_{xy}$ |

---

## 5. L5/L6 · 连续性修正表

| 离散问法 | 连续化 |
| --- | --- |
| **x = 5** | **4.5 < x < 5.5** |
| **x > 5** | **x > 5.5** |
| **x ≥ 5** | **x > 4.5** |
| **x < 5** | **x < 4.5** |
| **x ≤ 5** | **x < 5.5** |

> **含它 → 向外扩 0.5；不含它 → 向内缩 0.5；等于 → 两边扩。**

---

## 6. L6 · 正态分布

| 概念 | 公式 / 值 |
| --- | --- |
| **z 变换** | $z = \dfrac{x - \mu}{\sigma}$ |
| **标准正态** | $Z \sim N(0,1)$ |
| **二项 → 正态条件** | $np \ge 5$ **且** $n(1-p) \ge 5$ |
| **二项近似的 μ 与 σ** | $\mu = np$，$\sigma = \sqrt{np(1-p)}$ |

### 查表口诀

| 问法 | 做法 |
| --- | --- |
| $P(z \le a)$ | 直接查 |
| $P(z \ge a)$ | $1 - \Phi(a)$ |
| $P(a \le z \le b)$ | $\Phi(b) - \Phi(a)$ |

---

## 7. L7 · 抽样分布

| 概念 | 公式 |
| --- | --- |
| **E(x̄)** | $\mu$ |
| **σ_x̄**（无限 / n/N ≤ 0.05） | $\dfrac{\sigma}{\sqrt{n}}$ |
| **σ_x̄**（有限且 n/N > 0.05） | $\sqrt{\dfrac{N-n}{N-1}}\left(\dfrac{\sigma}{\sqrt{n}}\right)$ |
| **z for x̄** | $\dfrac{\bar{x}-\mu}{\sigma/\sqrt{n}}$ |
| **E(p̄)** | $p$ |
| **σ_p̄**（不修正 / 修正） | $\sqrt{\dfrac{p(1-p)}{n}}$ ／ $\sqrt{\dfrac{N-n}{N-1}}\sqrt{\dfrac{p(1-p)}{n}}$ |
| **z for p̄** | $\dfrac{\bar{p}-p}{\sqrt{p(1-p)/n}}$ |

| 判据 | 条件 |
| --- | --- |
| **x̄ 能否正态** | 总体正态 → 任意 n；否则 **n ≥ 30**（严重偏斜要 **50**） |
| **p̄ 能否正态** | $np \ge 5$ **且** $n(1-p) \ge 5$ |
| **要不要修正因子** | 看 $n/N$ 是否 **> 0.05** |

---

## 8. L8 · 置信区间

| 场景 | 公式 |
| --- | --- |
| **Mean, σ known** | $\bar{x} \pm z_{\alpha/2}\dfrac{\sigma}{\sqrt{n}}$ |
| **Mean, σ unknown** | $\bar{x} \pm t_{v,\alpha/2}\dfrac{s}{\sqrt{n}}$，$v = n-1$ |
| **Proportion** | $\bar{p} \pm z_{\alpha/2}\sqrt{\dfrac{\bar{p}(1-\bar{p})}{n}}$ |
| **Sample size（mean）** | $n = \dfrac{(z_{\alpha/2})^2\sigma^2}{ME^2}$（**向上取整**） |
| **Width** | $2 \times ME$ |

### 临界值表

| 置信水平 | α | α/2 | **z_{α/2}** |
| --- | --- | --- | --- |
| **90%** | 0.10 | 0.05 | **1.645** |
| **95%** | 0.05 | 0.025 | **1.96** |
| **99%** | 0.01 | 0.005 | **2.576** |

---

## 9. L9 · 假设检验（σ known）

$$z = \frac{\bar{x} - \mu_0}{\sigma/\sqrt{n}}$$

| | **Lower Tail** | **Upper Tail** | **Two-Tailed** |
| --- | --- | --- | --- |
| **H₀** | μ ≥ μ₀ | μ ≤ μ₀ | μ = μ₀ |
| **Hₐ** | μ < μ₀ | μ > μ₀ | μ ≠ μ₀ |
| **Critical Value 判据** | $z \le -z_\alpha$ | $z \ge z_\alpha$ | $z \le -z_{\alpha/2}$ 或 $z \ge z_{\alpha/2}$ |
| **p-Value 判据** | $p \le \alpha$ | $p \le \alpha$ | $p \le \alpha$ |
| **p 值本身** | $P(z \le z_{obs})$ | $P(z \ge z_{obs})$ | $2 \times P(z \le z_{obs})$ |

### 临界值对照

| α | 单尾 ±z_α | 双尾 ±z_{α/2} |
| --- | --- | --- |
| **10%** | 1.2816 | 1.6449 |
| **5%** | 1.6449 | 1.96 |
| **2.5%** | 1.96 | 2.2414 |
| **1%** | 2.3263 | 2.5758 |

---

## 10. L10 · 假设检验（σ unknown / 比例）

| 检验对象 | 统计量 | 分布 | 前提 |
| --- | --- | --- | --- |
| **Mean, σ unknown** | $t = \dfrac{\bar{x}-\mu_0}{s/\sqrt{n}}$ | **t，df = n − 1** | — |
| **Proportion** | $z = \dfrac{\bar{p}-p_0}{\sqrt{p_0(1-p_0)/n}}$ | **Normal** | $np_0 \ge 5$ 且 $n(1-p_0) \ge 5$ |

### 拒绝规则（两种检验相同结构）

| | **Lower Tail** | **Upper Tail** | **Two-Tailed** |
| --- | --- | --- | --- |
| **H₀** | ≥ | ≤ | = |
| **Critical Value** | $t \le -t_\alpha$ ／ $z \le -z_\alpha$ | $t \ge t_\alpha$ ／ $z \ge z_\alpha$ | $\pm t_{\alpha/2}$ ／ $\pm z_{\alpha/2}$ |
| **p-Value** | $p \le \alpha$ | $p \le \alpha$ | $p \le \alpha$ |

> **⚠️ 比例检验的分母用 p₀（假设值），不是 p̄。** 这是与 L8 置信区间公式的唯一区别。
> **CI**：$\bar{p} \pm z\sqrt{\bar{p}(1-\bar{p})/n}$（用 p̄）
> **Test**：$z = (\bar{p}-p_0)/\sqrt{p_0(1-p_0)/n}$（用 p₀）

> **t 表通常只给 p 值区间**（如 `0.01 < p < 0.025`），这是正确写法。

---

## 11. 一张图决定用哪个公式

```
问：单个值 x 的概率？
    → z = (x − μ)/σ，查表                       （L6）

问：样本均值 x̄ 的概率？
    → z = (x̄ − μ)/(σ/√n)，先查 n/N 要不要修正     （L7）

问：样本比例 p̄ 的概率？
    → 先验 np ≥ 5 且 n(1−p) ≥ 5
    → z = (p̄ − p)/√[p(1−p)/n]                    （L7）

问：估计 μ 的区间？
    → 给 σ？z。给 s？t（df = n−1）               （L8）

问：估计 p 的区间？
    → p̄ ± z√[p̄(1−p̄)/n]                          （L8）

问：给 ME 反求 n？
    → n = (z_{α/2})²σ²/ME²，向上取整              （L8）

问：μ 是否等于某值？
    → 给 σ：z = (x̄ − μ₀)/(σ/√n)                  （L9）
    → 给 s：t = (x̄ − μ₀)/(s/√n)，df = n−1        （L10）

问：p 是否等于某值？
    → 先验 np₀ ≥ 5 且 n(1−p₀) ≥ 5
    → z = (p̄ − p₀)/√[p₀(1−p₀)/n]                （L10）
```
