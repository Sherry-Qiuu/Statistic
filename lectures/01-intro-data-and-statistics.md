# Lecture 1 · Introduction to Data and Statistics

> **本讲主线**：在算任何数字之前，先搞清楚"数据长什么样"。数据有不同类型（类别 / 数值）、四种测量尺度，而不同类型只能用不同的图表和不同的统计方法。

**Reading**：Ch 1: 1.1–1.6；Ch 2: 2.1–2.5
**LO**：识别 elements / variables / observations；识别 categorical / quantitative / cross-sectional / time-series 及 scale of measurement；区分 population 与 sample；做 inference。

---

## 速览

| 概念 | 英文关键词 | 一句话 |
| --- | --- | --- |
| 数据 | **data** | the facts and figures collected, analyzed, and summarized |
| 元素 | **elements** | the entities on which data are collected（"60 个国家"） |
| 变量 | **variable** | a characteristic of interest for the elements（"5 列"） |
| 观测 | **observation** | the set of measurements for a particular element（"一整行"） |
| 数据集 | **data set** | all the data collected for a particular study |

$$\text{数据总量} = \text{elements 个数} \times \text{variables 个数} \qquad \text{有 } n \text{ 个 elements} \Rightarrow n \text{ 个 observations}$$

> 例：Nations 表 = 60 elements × 5 variables = **300 个数据值**，**60 个 observations**。

**⚠️** observation 是**一整行**，不是一个格子。Armenia 那一个 observation = (Member, 4,267, B+, Stable)。

---

## 1. Statistics 的定义

> **Statistics** is the **art and science of collecting, analyzing, presenting, and interpreting data** to assist in making more effective decisions.

四个动词的顺序就是本课结构：**collect → analyze → present → interpret**。

统计方法为决策提供七件事，最后一条最重要：

> **Conclude and make inferences while assessing the risk of an incorrect conclusion.**
> 任何推断都带风险 —— 这是 L8 置信水平、L9 显著性水平的伏笔。

---

## 2. 四种测量尺度（Scales of Measurement）

四种尺度是**层层递进**的：

$$\text{nominal} \subset \text{ordinal} \subset \text{interval} \subset \text{ratio}$$

| Scale | 中文 | 特征 | 课件例子 |
| --- | --- | --- | --- |
| **Nominal** | 定类 | 标签或名字，只用来识别类别 | WTO Status（Member / Observer） |
| **Ordinal** | 定序 | 有 nominal 性质，**顺序/排名有意义** | Fitch Rating（AAA → F） |
| **Interval** | 定距 | 有 ordinal 性质，**间隔用固定单位**；一定是数值 | 高考分数（Gao Kao） |
| **Ratio** | 定比 | 有 interval 性质，**比值有意义** | 距离、身高、体重、时间 |

### 三步判断法

1. **标签还是数字？** 标签 → nominal / ordinal；数字 → interval / ratio
2. **（标签类）顺序重要吗？** 不重要 → **nominal**；重要 → **ordinal**
3. **（数值类）有 true zero 吗？** 没有 → **interval**；有 → **ratio**

### ⭐ interval vs ratio 的分界线：有没有"真正的零点"

| | **Interval** | **Ratio** |
| --- | --- | --- |
| zero 的含义 | 人为起点，不代表"什么都没有" | 真的什么都没有 |
| 比值有意义吗 | ❌ | ✅ |
| 例子 | 高考分数、摄氏温度 | 身高、体重、时间、距离 |

- 高考 **0 分 ≠ 一点知识都没有** → **750 不是 375 的两倍**（但 750−375 = 375 的**差**有意义）→ **interval**
- 身高 **0 cm = 真的没有身高** → **180 是 90 的两倍** ✅ → **ratio**

### 尺度 ↔ 数据类型（必背）

$$\textbf{Categorical data} \to \textbf{nominal} \text{ 或 } \textbf{ordinal} \qquad \textbf{Quantitative data} \to \textbf{interval} \text{ 或 } \textbf{ratio}$$

---

## 3. 数据的两种分类

### 3.1 Categorical vs Quantitative

| | **Categorical data** | **Quantitative data** |
| --- | --- | --- |
| 是什么 | **labels or names** | **indicate how many or how much**，一定是数值 |
| 算术运算 | ❌ | ✅ **arithmetic operations are meaningful** |
| 分析方法 | **rather limited**（只能 count / proportion） | 更多选择 |
| 尺度 | nominal / ordinal | interval / ratio |

> **"Statistical analyses are rather limited"** 这句话解释了为什么后面几乎所有公式都要求 quantitative data。

### 3.2 Cross-sectional vs Time series

| | **Cross-sectional** | **Time series** |
| --- | --- | --- |
| 收集时点 | **same or approximately the same point in time** | **over several time periods** |
| 例子 | Nations 表（60 国同一时刻） | 美国汽油价格 2015–2021 |
| 回答 | 不同个体之间的差异 | 过去发生了什么 / 趋势 / 预测未来 |

**判断口诀**：**看"行"代表什么** —— 行是不同个体 → cross-sectional；行是不同时间 → time series。

---

## 4. Descriptive vs Inferential Statistics

| | **Descriptive statistics** | **Inferential statistics** |
| --- | --- | --- |
| 做什么 | **summarize** 已有数据 | 用样本 **make estimates and test hypotheses** about population |
| 形式 | **tabular / graphical / numerical** | estimation、hypothesis testing |
| 本课范围 | L1–L3 | L7–L10 |

### 四个术语

| 英文 | 中文 |
| --- | --- |
| **Population** | 总体：the set of **all elements of interest** |
| **Sample** | 样本：a **subset of the population** |
| **Statistical inference** | 用样本数据估计/检验总体 |
| **Census** | 普查：收集**整个总体**的数据 |
| **Sample survey** | 抽样调查 |

**为什么不能普查**：because of **time, cost, and other considerations**。

### Parameter vs Statistic（L1 的核心符号表）

| | **Population Parameters** | **Sample Statistics** |
| --- | --- | --- |
| Mean | **μ** | **x̄** |
| Standard deviation | **σ** | **s** |
| Proportion | **p** | **p̄** |
| Size | **N** | **n** |

> 规律：**希腊字母 = 总体，罗马字母 = 样本**。唯一例外是 **p**（总体比例也是罗马字母，样本是 p̄）。

**箭头方向**：永远是 **sample → population**。因为**样本已知，总体未知**。

---

## 5. Data Visualization

### 5.1 Frequency Distribution

> A **frequency distribution** is a **tabular summary** showing the **number (frequency)** of observations in each of several **nonoverlapping categories or classes**.

**关键词**：**nonoverlapping** —— 一个观测只能落在一个类别里。

$$\textbf{Relative frequency of a class} = \frac{\text{Frequency of the class}}{n} \qquad \textbf{Percent frequency} = \text{Relative frequency} \times 100\%$$

**两条必查**：relative frequency 总和 = **1.00**；percent frequency 总和 = **100**。

> 例：50 杯饮料，Coca-Cola 19 → relative = 19/50 = **.38**，percent = **38%**。

### 5.2 六种图形

| # | 英文 | 用于 | 关键特征 |
| --- | --- | --- | --- |
| 1 | **Bar chart** | **categorical** / frequency data | **bars are separated**（柱子有间隙） |
| 2 | **Pie chart** | categorical，relative / percent frequency | 圆形占比 |
| 3 | **Histogram** | **quantitative**（分组数值） | **no natural separation**（柱子无间隙） |
| 4 | **Crosstabulation** | **两个变量** | 行列双向 |
| 5 | **Side-by-side bar chart** | crosstab 的 **frequency data** | 多组柱子并排 |
| 6 | **Stacked bar chart** | crosstab 的 **column percentage data** | 一根柱子切成彩段 |

### ⭐ Bar chart vs Histogram（经典选择题）

| | **Bar chart** | **Histogram** |
| --- | --- | --- |
| 柱间 | **有间隙** | **无间隙** |
| 数据 | **categorical** | **quantitative** |
| 横轴 | 类别名 | 数值区间 |

**为什么重要**：**间隙 = "这些类别彼此独立、可调换顺序"；无间隙 = "连续数值，顺序固定"。** 图形本身就在告诉你数据类型。

### 5.3 ⭐ Row % vs Column %（最易错）

想看哪个变量的分布，就让它**加起来等于 100%**：

| 你想说 | 用哪个 |
| --- | --- |
| "Good 餐厅里有一半吃便宜餐" | **Row %**（固定质量） |
| "便宜餐厅里有一半是 Good" | **Column %**（固定价格） |

**⚠️** 用错会让结论完全反过来。

---

## 易错点

1. **Bar chart 与 Histogram 混淆** —— 只看柱间有没有间隙。
2. **Interval 与 Ratio 混淆** —— 只看有没有**真零点**。
3. **observation 当成一个数字** —— observation = 一整行。
4. **Population 与 Sample 说反** —— population 全部，sample 子集。
5. **Parameter 与 Statistic 符号混用** —— μ, σ, N vs x̄, s, n。
6. **Row % 与 Column % 选错** —— 问"要固定哪个变量去比较另一个"。
7. **忘记做总和检验** —— freq 加总 = n，relative = 1.00，percent = 100。

---

## 考试怎么考

**Section A（10 道 MCQ，30 分）最常出 L1**：

| LO | 题型 |
| --- | --- |
| LO 1 | 给一张表问 "how many elements / variables / observations / data values?" |
| LO 2 | 给一个变量问 **scale of measurement**；判断 cross-sectional / time series |
| LO 3 | 算 relative frequency / percent frequency |
| LO 4 | 辨别 population / sample、census / sample survey |
| LO 6 | 判断某句话是 descriptive 还是 inferential |

L1 大约贡献 **3–6 分**，但都是"记住就会"的送分题，**性价比极高**。
