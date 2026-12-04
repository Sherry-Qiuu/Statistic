# Lecture 2 · Descriptive Statistics (Part One) · Location & Variability

> **本讲主线**：一个数不能描述一组数据，至少要两个 —— **中间在哪（Location）**，和 **散得有多开（Variability）**。只看其中一个会得出错误结论。

**Reading**：Ch 3: 3.1, 3.2, 3.4
**LO**：mean / weighted mean / median / geometric mean；percentiles 与 quartiles；IQR / variance / standard deviation / CV；five-number summary；boxplot；outliers。

**配套**：`Lecture 2_Problem Sets.pdf`、`Lecture 2_Data Sets.xlsx`（课程文件夹内）。

---

## 速览：10 个核心度量

| 类别 | 度量 | 英文 |
| --- | --- | --- |
| **Location** | 均值 | **mean** |
| | 加权均值 | **weighted mean** |
| | 几何均值 | **geometric mean** |
| | 中位数 | **median** |
| | 众数 | **mode** |
| | 百分位 / 四分位 | **percentiles / quartiles** |
| **Variability** | 极差 | **range** |
| | 四分位距 | **interquartile range (IQR)** |
| | 方差 / 标准差 | **variance / standard deviation** |
| | 变异系数 | **coefficient of variation (CV)** |

---

## 1. Measures of Location

### 1.1 Mean（均值）

$$\textbf{Sample Mean:}\quad \bar{x} = \frac{\sum x_i}{n} \qquad \textbf{Population Mean:}\quad \mu = \frac{\sum X_i}{N}$$

| | **Sample Mean** | **Population Mean** |
| --- | --- | --- |
| 符号 | **x̄** | **μ** |
| 分母 | **n** | **N** |
| 关系 | **x̄ 是 μ 的 point estimator** | μ 通常未知 |

> 例：46, 54, 42, 46, 32 → x̄ = 220/5 = **44**

### 1.2 Weighted Mean（加权均值）

$$\bar{x} = \frac{\sum w_i x_i}{\sum w_i}$$

**⚠️ 分母是 Σwᵢ，不是 n。**

> 例：五次采购的单价 3.00 / 3.40 / 2.80 / 2.95 / 3.25，重量 1200 / 500 / 2750 / 1000 / 800
> $$\bar{x} = \frac{1200(3.00)+500(3.40)+2750(2.80)+1000(2.95)+800(3.25)}{1200+500+2750+1000+800} \approx \$2.97/\text{kg}$$
>
> 若用简单平均（\$3.08）就错了 —— 买了 2750 kg 的那种最便宜，**对总成本影响最大，必须给它更大权重**。

### 1.3 Geometric Mean（几何均值）

$$\bar{x}_g = \sqrt[n]{(x_1)(x_2)\cdots(x_n)}$$

**是"乘起来开 n 次方"，不是"加起来除以 n"。**

### ⭐ 应用：增长率必须用几何均值

**growth factor（增长因子）** $= 1 + \text{return}/100$（+28.7% → 1.287；−22.1% → **0.779**）

十年增长因子连乘 = **1.334493** → 投资 \$100 变 **\$133.4493**

$$\bar{x}_g = \sqrt[10]{1.334493} = (1.334493)^{1/10} \approx 1.029 \;\Rightarrow\; \text{average annual return} = 2.9\%$$

**⚠️ 关键对比**（课件没明说，但极重要）：

| 方法 | 结果 |
| --- | --- |
| **算术平均**（−22.1 + … + 2.1）/10 | **5.04%** |
| **几何平均** | **2.9%** |

**几何平均才对。** 因为增长率是**乘法关系**：跌 50% 再涨 50%，100 → 50 → 75，**没回到原点**。算术平均会**高估**：

$$\boxed{\text{Geometric mean} \le \text{Arithmetic mean} \quad (\text{仅当所有值相等时取等号})}$$

**只要涉及增长率 / 比率 / 倍数 → 用 geometric mean。**

### 1.4 Median（中位数）

> the value in the **middle of a data set** when the data are arranged in **ascending order**.

- **n 奇** → 正中间那个
- **n 偶** → **中间两个的平均**

> 例：12 个薪资，第 6、7 个是 5890 和 5920 → median = **5905**

**⚠️ 必须排序再找中间。**

### 1.5 Mode（众数）

> the value that **occurs with the greatest frequency**。

| 术语 | 含义 |
| --- | --- |
| **bimodal** | exactly two modes |
| **multimodal** | more than two modes |

> 12 个薪资里 \$5,880 出现两次 → **mode = \$5,880**

**mode 是唯一能用于 categorical data 的中心度量。**

### 1.6 三种"中心"的对比

| | **Mean** | **Median** | **Mode** |
| --- | --- | --- | --- |
| 用全部数据 | ✅ | ❌ | ❌ |
| 受离群值影响 | **很大** | **很小** | 可能 |
| 何时用 | 数据对称 | **有离群值/偏斜** | 类别数据 |

$$\boxed{\text{Mean} > \text{Median} \Rightarrow \text{右偏（right-skewed）} \qquad \text{Mean} < \text{Median} \Rightarrow \text{左偏}}$$

> 同一组薪资：Mean = **5940**，Median = **5905** → **右偏**（6325 把均值往上拉）。

### 1.7 Percentiles（百分位数）

**定义**：第 p 百分位数是有 **p% 的数据 ≤ 它**的那个值。

#### 三步法

**Step 1** Arrange the data in **ascending order**（编号 1…n）

**Step 2** 算位置

$$\boxed{L_p = \frac{p}{100}(n + 1)}$$

**Step 3** 取值

- **L_p 是整数** → 直接取该位置
- **L_p 有小数** → 在相邻两位之间**按小数比例插值**

> **例（n = 10）**：15, 16, 18, 19, 20, 22, 25, 26, 30, 32，求 **80th percentile**
> $$L_{80} = \frac{80}{100}(11) = \mathbf{8.8}$$
> $$26 + 0.8(30 - 26) = \mathbf{29.2}$$

**⚠️ L_p 是"第几个"，不是"值"。** 这是全场最常混的一步。

### 1.8 Quartiles（四分位数）

| 符号 | 名称 | 等于 |
| --- | --- | --- |
| **Q₁** | **first quartile** | **25th percentile** |
| **Q₂** | **second quartile** | **50th percentile** = **median** |
| **Q₃** | **third quartile** | **75th percentile** |

> 12 个薪资：
> $$L_{25} = 3.25 \Rightarrow Q_1 = 5850 + 0.25(5880-5850) = \mathbf{5857.5}$$
> $$L_{75} = 9.75 \Rightarrow Q_3 = 5950 + 0.75(6050-5950) = \mathbf{6025}$$
> $$Q_2 = \text{median} = \mathbf{5905}$$

---

## 2. Measures of Variability

### 2.1 Range（极差）

$$\textbf{Range} = \text{Largest} - \text{Smallest} = 6325 - 5710 = \mathbf{615}$$

**课件批评**：range 对 extreme values 过于敏感 → **a poor choice**。

### 2.2 Interquartile Range（IQR）

$$\textbf{IQR} = Q_3 - Q_1 = 6025 - 5857.5 = \mathbf{167.5}$$

**IQR 只描述"中间 50% 的跨度"** → **不会被端点影响**。

| | Range | **IQR** |
| --- | --- | --- |
| 用多少数据 | 2 个端点 | **中间 50%** |
| 抗离群值 | ❌ | ✅ |
| 本例 | 615 | **167.5** |

### 2.3 Variance（方差）

$$\textbf{Population Variance:}\quad \sigma^2 = \frac{\sum (x_i - \mu)^2}{N} \qquad \textbf{Sample Variance:}\quad s^2 = \frac{\sum (x_i - \bar{x})^2}{n - 1}$$

#### ⭐ 为什么 sample 是 n − 1？

| | 用 **n** | 用 **n − 1** |
| --- | --- | --- |
| 何时 | 你**知道** μ | 你用 **x̄ 估计** μ |
| 问题 | — | x̄ 自己"贴近"数据 → 离均差偏小 → **低估** |
| 结果 | — | **修正低估**（分母小 → 商大） |

> **你用 x̄ 代替 μ，就损失了一个自由度（degree of freedom），所以除 n−1。**

**计算模板**（数据 46, 54, 42, 46, 32，x̄ = 44）：

| xᵢ | xᵢ − x̄ | (xᵢ − x̄)² |
| --- | --- | --- |
| 46 | 2 | 4 |
| 54 | 10 | 100 |
| 42 | −2 | 4 |
| 46 | 2 | 4 |
| 32 | −12 | 144 |
| **Σ** | **0** ← 必查 | **256** |

$$s^2 = \frac{256}{5-1} = \mathbf{64}$$

**自查技巧**：**未平方的离均差加起来一定 = 0**。不等于 0 → x̄ 算错了。

### 2.4 Standard Deviation（标准差）

$$s = \sqrt{s^2} = \sqrt{64} = \mathbf{8}$$

**为什么要有标准差**：方差单位是 **(students)²**（不可解释），标准差是 **students**（原单位，可比）。

$$\boxed{\text{方差 = 平方单位（不可解释）} \qquad \text{标准差 = 原单位（可解释）}}$$

> 报告结果报 **s**，不报 s²；但计算时先求 s² 再开根。

### 2.5 Coefficient of Variation（变异系数）

$$\textbf{CV} = \left(\frac{\text{Standard Deviation}}{\text{Mean}} \times 100\right)\% = \left(\frac{8}{44}\times 100\right)\% = \mathbf{18.2\%}$$

**读法**：样本标准差是样本均值的 **18.2%**。

**CV 的真正用途**：**跨数据集比较**。s 有单位，不能比身高(cm) 和体重(kg)；**CV 无单位**，可以比"谁相对波动更大"。

> 金融里：CV 越大 = 相对波动越大 = **风险越高**。

---

## 3. Five-Number Summary

| 顺序 | 五数 | 本例 |
| --- | --- | --- |
| 1 | **Minimum** | 5710 |
| 2 | **First quartile (Q₁)** | 5857.5 |
| 3 | **Median (Q₂)** | 5905 |
| 4 | **Third quartile (Q₃)** | 6025 |
| 5 | **Maximum** | 6325 |

**为什么是这 5 个**：**全部基于位置，全部抗离群值**（没有 mean，没有 s）。

> **五数概括 = "抗离群值"版本的描述统计。** 怀疑有极端值或分布偏斜时，用它代替 mean ± sd。

---

## 4. Outliers · IQR Method

$$\boxed{\textbf{Lower Limit} = Q_1 - 1.5(\text{IQR}) = 5857.5 - 1.5(167.5) = 5606.25}$$

$$\boxed{\textbf{Upper Limit} = Q_3 + 1.5(\text{IQR}) = 6025 + 1.5(167.5) = 6276.25}$$

> **判定**：**less than the lower limit** 或 **greater than the upper limit** → **data outlier**
>
> 本例：无薪资 < 5606.25；**6325 > 6276.25 → 6325 是 outlier** ✅

**为什么 1.5 倍**：经验法则。对正态数据，约 0.7% 落在 1.5 IQR 之外。

---

## 5. Boxplot

| 图上位置 | 代表 | 本例 |
| --- | --- | --- |
| 箱体下边 | **1st Quartile (Q₁)** | 5857.5 |
| 箱内横线 | **Median** | 5905 |
| 箱体上边 | **3rd Quartile (Q₃)** | 6025 |
| 下须末端 | **Minimum** | 5710 |
| 上须末端 | **Maximum**（非离群的最大值） | **6130** |
| 单独的点 | **Data Outlier** | 6325 |
| 箱内 × | **Mean** | 5940 |

### ⭐⭐ 关键细节

**存在离群值时，whisker 末端 ≠ 数据最大值！**

本例上须只到 **6130**，因为 **6325 被判为 outlier**，单独画成一个点。

> 选择题陷阱："According to the boxplot, what is the maximum value?" —— 要看清问的是**数据最大值**（6325）还是 **whisker 末端**（6130）。

### 用 boxplot 一眼看形状

| 样子 | 说明 |
| --- | --- |
| 中位数居中，两须等长 | **symmetric** |
| 中位数偏下，上须长 | **right-skewed** ← 本例 |
| 中位数偏上，下须长 | **left-skewed** |
| 有单独的点 | 有 **outlier** |

---

## 易错点

1. **忘记先排序** 就算 median / percentile / quartile。
2. **把 L_p（位置）当成值** —— L₈₀ = 8.8，还要再插值。
3. **插值比例用错** —— 0.8 是"从第 8 位走向第 9 位的比例"：`v₈ + 0.8(v₉ − v₈)`。
4. **sample variance 除以 n** —— 必须 **n − 1**。
5. **离均差没平方就相加** —— 一定得 0，所以要平方。
6. **CV 忘记乘 100** —— 是 **%**，不是 0.182。
7. **判断离群值用 range** —— 必须用 **Q ± 1.5 IQR**。
8. **以为 whisker 末端 = 数据最大值** —— 有离群值时不是。

---

## 考试怎么考

| LO | 题型 | 位置 |
| --- | --- | --- |
| LO 1 | 算 mean / weighted / median / geometric mean | A 或 B |
| LO 2 | 算 percentile / Q₁ Q₂ Q₃（三步法必须写全） | **B 常见** |
| LO 3 | 算 IQR / s² / s / CV（写计算表） | **B 常见** |
| LO 4 | 写 five-number summary | A / B |
| LO 5 | 读 boxplot / 判断偏斜 | **A 高频** |
| LO 6 | 用 1.5 IQR 判离群值 | A / B |

**约 8–12 分**，是 Section B 里**最容易拿满分**的一类题（步骤固定、不需要抽象理解）。

### 做题模板

```
Step 1  排序，标 position 1..n
Step 2  求 Q1, Q2, Q3：L_p = (p/100)(n+1)，再插值
Step 3  IQR = Q3 − Q1
Step 4  Lower = Q1 − 1.5(IQR)，Upper = Q3 + 1.5(IQR)
Step 5  逐个判断离群值
Step 6  Five-number summary: Min, Q1, Q2, Q3, Max
Step 7  画 / 读 boxplot
```
