# Lecture 4 · Introduction to Probability

> **本讲主线**：从"数结果"到"算条件"。先用**计数法则**数清样本空间有多大，再用**加法 / 乘法法则**处理"或 / 且"，最后用**贝叶斯定理**把"先验信念 + 新证据"更新成"后验概率"。

**Reading**：Ch 4: 4.1–4.5
**LO**：用 tree diagram / combinations / permutations 数样本点；算 **complement / union / intersection**；算 **conditional probability**；识别 **mutually exclusive** 与 **independent**；读 **joint probability table**；区分 **prior / posterior** 并应用 **Bayes' theorem**。

---

## 速览：本讲四块

| # | 内容 | 英文 |
| --- | --- | --- |
| 1 | 随机实验与计数 | **random experiments, counting rules, assigning probabilities** |
| 2 | 概率的基本关系 | **basic relationships of probability** |
| 3 | 条件概率 | **conditional probability** |
| 4 | 贝叶斯定理 | **Bayes' theorem** |

---

## 1. Random Experiments（随机实验）

> A **random experiment** is a process that generates **well-defined experimental outcomes**.

三个特征：
1. On any single repetition or trial, there is **only one outcome**
2. The outcome is determined **completely by chance**
3. Each experimental outcome is called a **sample point**

> **Sample space**：the set of **all** experimental outcomes。

| Experiment | Sample points | Sample space |
| --- | --- | --- |
| Tossing a coin | Head, Tail | S = {H, T} |
| Rolling a die | 1,2,3,4,5,6 | S = {1,2,3,4,5,6} |
| Play a football game | Win, Lose, Tie | S = {W, L, T} |
| Conduct a sales call | Purchase, No purchase | S = {Purchase, No purchase} |

### Multiple-Step Experiments（多步实验）

掷两次硬币 → 两步实验（第一步第一枚，第二步第二枚）：

$$S = \{HH,\ HT,\ TH,\ TT\}$$

---

## 2. Counting Rules（计数法则）

### 2.1 多步实验

> If an experiment can be described as a sequence of **k steps** with n₁ possible outcomes on the first step, n₂ on the second, and so on, then the **total number of experimental outcomes** is:

$$\boxed{N = (n_1)(n_2)(n_3)\cdots(n_k)}$$

> **例**：掷 6 枚硬币 → $N = 2^6 = \mathbf{64}$

### 2.2 Combinations（组合）—— **顺序不重要**

$$\boxed{C(n,r) = \binom{n}{r} = \frac{n!}{r!\,(n-r)!}}$$

> **例**：从 5 个零件中随机选 **2 个**检测（不管先后）：
> $$C(5,2) = \frac{5!}{2!\,3!} = \frac{120}{2 \times 6} = \mathbf{10}$$

### 2.3 Permutations（排列）—— **顺序重要**

$$\boxed{P(n,r) = \frac{n!}{(n-r)!}}$$

> **例**：同样 5 个零件选 2 个，但**先后顺序有意义**：
> $$P(5,2) = \frac{5!}{3!} = \frac{120}{6} = \mathbf{20}$$

**两者关系**：**每一次选出 r 个，都能有 r! 种排列方式**

$$P(n,r) = C(n,r) \times r! \qquad \text{（例：} 10 \times 2! = 20\text{）}$$

> **判断口诀**：**"顺序/先后/名次"重要 → permutation；"只是挑出来" → combination。**
> 抽奖抽中哪几个人 = 组合；排座位/排名 = 排列。

---

## 3. Assigning Probabilities（赋概率）

### 两条基本要求

$$\boxed{0 \le P(O_i) \le 1 \qquad \text{and} \qquad P(O_1) + P(O_2) + \cdots + P(O_n) = 1}$$

### 三种方法

| 方法 | 英文 | 依据 |
| --- | --- | --- |
| **古典法** | **classical method** | 假定**outcomes 等可能**（掷骰子） |
| **经验法** | **empirical method** | 用**相对频率**（历史数据） |
| **主观法** | **subjective method** | 用**经验或直觉**（无数据时） |

> **经验法**和 L1 的 "relative frequency → probability" 是同一件事；L5 的 `Σf(x)=1` 也和这里的两条要求一致。

---

## 4. Basic Relationships of Probability（基本关系）

### 4.1 Complement（补集）

> The **complement of A** is the event consisting of **all sample points that are NOT in A**, denoted **Aᶜ**.

$$\boxed{P(A) = 1 - P(A^c)}$$

> **用途**：算"至少一个"这类问题时，用补集「一个都没有」通常最省事。

### 4.2 Union（并集）与 Intersection（交集）

| 符号 | 名称 | 含义 |
| --- | --- | --- |
| **A ∪ B** | **union** | 属于 A **或** B **或两者**的所有样本点 |
| **A ∩ B** | **intersection** | **同时**属于 A 和 B 的样本点 |

### 4.3 Addition Law（加法法则）

$$\boxed{P(A \cup B) = P(A) + P(B) - P(A \cap B)}$$

**为什么要减**：A∩B 在 P(A) 和 P(B) 里**各算了一次**，多算的那一次要减掉（**double counting**）。

### 4.4 Mutually Exclusive Events（互斥事件）⭐⭐

> Two events are **mutually exclusive** if the events have **no sample points in common**. The intersection of two events must be zero.

$$\boxed{P(A \cap B) = 0 \qquad \Rightarrow \qquad P(A \cup B) = P(A) + P(B)}$$

**中文**：**互斥 = 不可能同时发生**（扔一枚硬币，正面和反面互斥）。

---

## 5. Conditional Probability（条件概率）⭐⭐

> **Conditional Probability** is a probability of an event **given that another related event already occurred**.
> **P(A | B)** reads as **"the probability of A given B"**.

$$\boxed{P(A \mid B) = \frac{P(A \cap B)}{P(B)}} \qquad \boxed{P(B \mid A) = \frac{P(A \cap B)}{P(A)}}$$

**读法**：**竖线右边是"已知条件"（已知的、已知的），它一定是分母。**

| 符号 | 分母 | 直觉 |
| --- | --- | --- |
| **P(A \| B)** | **P(B)** | 已经知道 B 发生了 → 世界缩小到 B 里 |
| **P(B \| A)** | **P(A)** | 已经知道 A 发生了 → 世界缩小到 A 里 |

> **⚠️ 这是全讲第一大坑**：**分母是"竖线右边那个"**。写反了答案立刻不对。
> 记忆：**"given B" → 除以 B。**

---

## 6. Case Problem 1：警察晋升（条件概率实战）

**背景**：某都市警察局 **1200** 名警员，其中 **960 男、240 女**；过去两年 **324 人晋升**，其中 **288 男、36 女**。有女警质疑晋升存在性别差异。

### Step 1 定义事件

| 事件 | 含义 |
| --- | --- |
| **M** | an officer is a **man** |
| **W** | an officer is a **woman** |
| **A** | an officer is **promoted** |
| **Aᶜ** | an officer is **not promoted** |

### Step 2 联合概率（Joint Probability）—— Table 4.4

| | Men | Women | Total |
| --- | --- | --- | --- |
| **Promoted** | **288** | 36 | 324 |
| **Not Promoted** | 672 | 204 | 876 |
| **Total** | 960 | 240 | **1200** |

> **Joint probability** 是两个事件**交集**的概率：

$$P(M \cap A) = \frac{288}{1200} = \mathbf{0.24} \qquad P(W \cap A) = \frac{36}{1200} = \mathbf{0.03}$$

$$P(M \cap A^c) = \frac{672}{1200} = 0.56 \qquad P(W \cap A^c) = \frac{204}{1200} = 0.17$$

### Step 3 边缘概率（Marginal Probability）

> **Marginal probability** 是**单个事件**的概率（边缘分布 = 把另一维度加总）。

$$P(M) = P(M \cap A) + P(M \cap A^c) = 0.24 + 0.56 = \mathbf{0.8}$$

$$P(W) = P(W \cap A) + P(W \cap A^c) = 0.03 + 0.17 = \mathbf{0.2}$$

$$\Rightarrow P(A) = 0.24 + 0.03 = \mathbf{0.27}$$

### Step 4 条件概率（关键结论）

$$P(A \mid M) = \frac{P(A \cap M)}{P(M)} = \frac{0.24}{0.8} = \mathbf{0.3}$$

$$P(A \mid W) = \frac{P(A \cap W)}{P(W)} = \frac{0.03}{0.2} = \mathbf{0.15}$$

> **Conclusion**：the probability of being promoted given that the officer is a **man** is **0.3**；
> given that the officer is a **woman** is **0.15**。

**⭐ 这就是条件概率的全部价值**：整体晋升率是 **0.27**，但**拆开看**是 **男 30% / 女 15%** —— 差了一倍。

> **中文点睛**：**"整体比例"会掩盖"分组差异"**（这就是 Simpson's paradox 的雏形）。只看 0.27 你会以为"差不多公平"。

---

## 7. Independent Events（独立事件）⭐⭐

> **INDEPENDENT EVENTS**: Two events A and B are **independent if**

$$\boxed{P(A \mid B) = P(A) \qquad \text{or} \qquad P(B \mid A) = P(B)}$$

> **Otherwise, the events are dependent.**

**含义**：**知道 B 发生，不改变 A 的概率** —— 也就是"**互不影响**"。

> **例**：掷硬币得 H（P = 0.5）与掷骰子得 6（P = 1/6）：
> P(H | 6) = P(H) = 0.5 → **独立**

### ⭐⭐⭐ 互斥（mutually exclusive）vs 独立（independent）—— **最容易混**

| | **Mutually Exclusive** | **Independent** |
| --- | --- | --- |
| 定义 | **不能同时发生** | **互不影响** |
| 数学 | **P(A ∩ B) = 0** | **P(A ∩ B) = P(A)P(B)** |
| 加法 | P(A∪B) = P(A) + P(B) | P(A∪B) = P(A)+P(B)−P(A)P(B) |
| 例子 | 硬币正面 / 反面 | 硬币正面 / 骰子六点 |

**⚠️ 关键洞察**：**两个概率都大于 0 的事件，不可能同时既互斥又独立。**

**为什么？** 互斥 ⇒ P(A∩B) = 0；独立 ⇒ P(A∩B) = P(A)P(B) > 0。**矛盾。**

> 直觉：**互斥的两个事件其实"高度相关"** —— 一个发生，另一个**绝对不发生**（概率变成 0）。这是最强的"影响"，怎么会独立？

---

## 8. Multiplication Law（乘法法则）

> **Multiplication law** is used to compute the probability of the **intersection** of two events.

$$\boxed{P(A \cap B) = P(B)\cdot P(A \mid B) = P(A)\cdot P(B \mid A)}$$

**Independent Events 特例**：

$$\boxed{P(A \cap B) = P(A)P(B)}$$

> ***Note**: if P(A ∩ B) = P(A)P(B), then A and B are independent.*

**用法对照**：

| 已知什么 | 求什么 | 用什么 |
| --- | --- | --- |
| P(A)、P(B\|A) | P(A∩B) | **multiplication law** |
| P(A∩B)、P(B) | P(A\|B) | **conditional probability 定义** |
| P(A)、P(B)、已知独立 | P(A∩B) | **P(A)P(B)** |

> **条件概率公式和乘法法则是同一个式子的两种变形**：
> $$P(A \mid B) = \frac{P(A\cap B)}{P(B)} \iff P(A\cap B) = P(B)P(A \mid B)$$
> 前者"**已知交集求条件**"，后者"**已知条件求交集**"。

---

## 9. Bayes' Theorem（贝叶斯定理）⭐⭐

### 9.1 核心逻辑：三步更新

> Bayes' Theorem provides a means to calculate **posterior probabilities**.
>
> 1. 从 **prior probability** 开始（对感兴趣的特定事件的初始信念）
> 2. 然后从 sample、special report、product test 拿到 **new information**
> 3. 给定额外信息，把 prior **更新**成 revised probabilities，即 **posterior probabilities**

$$\textbf{prior probability} \;+\; \textbf{new information} \;\Longrightarrow\; \textbf{posterior probability}$$

| 术语 | 中文 | 符号直觉 |
| --- | --- | --- |
| **prior probability** | 先验概率 | **P(Aᵢ)** |
| **conditional probability**（新信息） | 似然 | **P(B \| Aᵢ)** |
| **posterior probability** | 后验概率 | **P(Aᵢ \| B)** |

### 9.2 从条件概率推出来（课件第 30 页的推导，值得自己走一遍）

**第 1 步** 条件概率定义：

$$P(A_1 \mid B) = \frac{P(A_1 \cap B)}{P(B)}$$

**第 2 步** 分子用乘法法则展开：

$$P(A_1 \cap B) = P(A_1)P(B \mid A_1)$$

**第 3 步** 分母用**全概率公式（Total Probability）**：因为 B 只能由 A₁ 或 A₂ 产生：

$$P(B) = P(A_1 \cap B) + P(A_2 \cap B) = P(A_1)P(B\mid A_1) + P(A_2)P(B\mid A_2)$$

**第 4 步** 合起来就是贝叶斯：

$$\boxed{P(A_1 \mid B) = \frac{P(A_1)P(B\mid A_1)}{P(A_1)P(B\mid A_1) + P(A_2)P(B\mid A_2)}}$$

> **⭐ 一句话记住贝叶斯结构**：
> $$\text{posterior} = \frac{\text{一路（某 Aᵢ）走到 B 的分量}}{\text{所有路径走到 B 的分量之和}}$$
> **分子是"其中一条路径"，分母是"全部路径"** —— 所以后验概率**必然加起来等于 1**。

### 9.3 一般形式（n 个互斥事件）

$$\boxed{P(A_i \mid B) = \frac{P(A_i)P(B\mid A_i)}{\sum_{j=1}^{n} P(A_j)P(B\mid A_j)}}$$

> where the events Aᵢ are **mutually exclusive** and their union forms the **entire sample space**；
> **P(Aᵢ)** 是 prior probabilities；**P(Aᵢ|B)** 是 posterior probability。

---

## 10. Case Problem 2：两个供应商 + 不良品

### 10.1 设定

| 项目 | 值 |
| --- | --- |
| **A₁** = part from supplier 1 | **prior：P(A₁) = 0.65** |
| **A₂** = part from supplier 2 | **prior：P(A₂) = 0.35** |
| **G** = part is good | P(G\|A₁) = **0.98**，P(G\|A₂) = **0.95** |
| **B** = part is bad | **P(B\|A₁) = 0.02**，**P(B\|A₂) = 0.05** |

**新信息**：机器因为处理了一个 **bad part** 而停机 → **已知 B 发生了**。

**问题**：在"零件是坏品"的前提下，它来自哪个供应商？

$$P(A_1 \mid B) = ? \qquad P(A_2 \mid B) = ?$$

### 10.2 计算

$$P(A_1 \mid B) = \frac{P(A_1)P(B\mid A_1)}{P(A_1)P(B\mid A_1) + P(A_2)P(B\mid A_2)} = \frac{0.65 \times 0.02}{0.65 \times 0.02 + 0.35 \times 0.05} = \frac{0.013}{0.0305} = \mathbf{0.4262}$$

$$P(A_2 \mid B) = \frac{P(A_2)P(B\mid A_2)}{0.0305} = \frac{0.0175}{0.0305} = \mathbf{0.5738}$$

**检查**：**0.4262 + 0.5738 = 1.0000** ✅（后验概率必然加总为 1）

### 10.3 ⭐⭐⭐ 这里最该讲的一点

| | 先验 P(Aᵢ) | 后验 P(Aᵢ \| B) | 变化 |
| --- | --- | --- | --- |
| **Supplier 1** | **0.65** | **0.4262** | **↓ 降了** |
| **Supplier 2** | **0.35** | **0.5738** | **↑ 升了** |

**为什么？**

> **因为 supplier 2 的不良率更高（5% vs 2%）。**
> 现在你**观察到一个坏品**，这个证据**指向"更可能来自不良率高的那家"**，所以 supplier 2 的嫌疑上升，supplier 1 下降。

**这就是贝叶斯的威力**：
**新证据的"方向"由 P(B|Aᵢ) 的相对大小决定，不是由 P(Aᵢ) 的大小决定。**

**常见误解**：以为"供应商 1 占 65%，所以坏品 65% 来自它" —— **错**。那只是先验，**新信息会改变它**。

### 10.4 表格法（Table 4.7）⭐ **考试就用这张表**

| (1) **Events** Aᵢ | (2) **Prior** P(Aᵢ) | (3) **Conditional** P(B \| Aᵢ) | (4) **Joint** P(Aᵢ ∩ B) | (5) **Posterior** P(Aᵢ \| B) |
| --- | --- | --- | --- | --- |
| A₁ | .65 | .02 | **.0130** | .0130/.0305 = **.4262** |
| A₂ | .35 | .05 | **.0175** | .0175/.0305 = **.5738** |
| **Total** | **1.00** | | **P(B) = .0305** | **1.0000** |

**四步法**（可直接背）：

```
Step 1  找出互斥事件 Aᵢ、prior P(Aᵢ)、conditional P(B|Aᵢ)     ← 前 3 列
Step 2  joint: P(Aᵢ ∩ B) = P(Aᵢ) × P(B|Aᵢ)                   ← 第 4 列
Step 3  把 joint 全加起来得到 P(B)                             ← 分母
Step 4  posterior: P(Aᵢ|B) = P(Aᵢ ∩ B) / P(B)                 ← 第 5 列
```

> **这张表的关键好处**：**分母只算一次（第 3 步）**，然后**每个后验就是"自己的联合概率 ÷ 那个分母"**。比反复写长公式快且不易错。

---

## 11. Key Formulas（课件 Key Concepts and Formulas）

| 概念 | 公式 |
| --- | --- |
| **Combinations** | $C(n,r) = \dfrac{n!}{r!(n-r)!}$ |
| **Permutations** | $P(n,r) = \dfrac{n!}{(n-r)!}$ |
| **Complement** | $P(A) = 1 - P(A^c)$ |
| **Addition law** | $P(A \cup B) = P(A) + P(B) - P(A \cap B)$ |
| **Addition law（互斥）** | $P(A \cup B) = P(A) + P(B)$ |
| **Conditional probability** | $P(A \mid B) = \dfrac{P(A \cap B)}{P(B)}$，$P(B\mid A) = \dfrac{P(A\cap B)}{P(A)}$ |
| **Multiplication law** | $P(A\cap B) = P(A)P(B\mid A) = P(B)P(A\mid B)$ |
| **Multiplication law（独立）** | $P(A\cap B) = P(A)P(B)$ |
| **Bayes' theorem** | $P(A_i \mid B) = \dfrac{P(A_i)P(B\mid A_i)}{\sum_j P(A_j)P(B\mid A_j)}$ |

---

## 易错点

1. **条件概率分母写反** —— **P(A|B) 除以 P(B)**。竖线右边是分母。
2. **把互斥和独立混为一谈** —— **互斥看"能不能同时发生"，独立看"是否互相影响"**；两者非零概率时**不可能同时成立**。
3. **加法法则漏减 P(A∩B)** —— 不减就重复计算了交集。
4. **乘法法则里混进独立假设** —— 只有**已知独立**时才能写 P(A)P(B)；否则要用条件概率。
5. **贝叶斯分母漏掉某一项** —— 分母是**全部路径之和**（全概率），漏一项后验就不等于 1。
6. **把先验当成答案** —— 0.65 只是先验，**有新信息后必须更新**。
7. **组合和排列搞混** — "顺序重要吗？" 重要 → 排列。
8. **忘记用补集** —— "至少一个"类问题用 $1 - P(\text{一个都没有})$ 最快。

---

## 考试怎么考

| LO | 题型 | 位置 |
| --- | --- | --- |
| LO 1 | 算组合/排列/多步实验的结果数 | **Section A** |
| LO 2 | 用 complement / addition law 算 P(A∪B) | Section A |
| LO 3 | 给一张 2×2 表算**条件概率**（如警察例子） | **Section A/B 高频** |
| LO 4 | 判断互斥 / 独立 | **Section A 概念题** |
| LO 5 | 读 joint probability table、算 marginal | Section A/B |
| LO 6 | **贝叶斯后验概率**（表格法） | **Section B 常见** |

**这一章的价值主要在 Section A（选择题）**，以及 Section B 里可能出现的"给表格求条件概率 / 后验概率"小题。

### 做题模板

**条件概率题**

```
Step 1  定义事件（用英文写清楚，如 M = an officer is a man）
Step 2  把 2×2 表填好（频数 or 概率）
Step 3  先算 joint：P(A ∩ B) = 交集的格子 / 总数
Step 4  再算 conditional：P(A|B) = P(A ∩ B) / P(B)
Step 5  用一句话解释结论
```

**贝叶斯题**

```
Step 1  列出互斥事件 A₁, A₂ 与 prior P(Aᵢ)
Step 2  列出 conditional P(B|Aᵢ)
Step 3  joint = prior × conditional
Step 4  分母 = Σ joint
Step 5  posterior = 各自 joint ÷ 分母
Step 6  检查：后验相加 = 1
```

---

## 与前后章的联系

```
L3  covariance / correlation   ← 两个变量"有没有关系"
      ↓
L4  概率 / 条件概率 / 贝叶斯    ← 你现在在这里（关系的"概率语言"）
      ↓
L5  离散分布：binomial, Poisson ← 用 Σf(x)=1 和独立试验
      ↓
L6  连续分布：normal
```

**三条承接线**：

1. **"互斥 + 完备"的事件组** → 全概率公式 → **L5 的 binomial 就是"每次试验只有两个互斥结果"**。
2. **"independent trials"** → **L5 二项分布的四个条件之一**就是 trials are independent；**P(A∩B)=P(A)P(B)** 正是它成立时的乘法法则。
3. **before / after 的更新思维** → **L9 假设检验的 p-value** 本质也是"在 H₀ 下看到这个证据有多不可能"，和贝叶斯是两种学派的同一件事。

> **额外补充（课件没做，但很自然）**：用警察那张表求 $P(M \mid A)$ —— 即"已知晋升了，是男性的概率"：
> $$P(M \mid A) = \frac{P(M \cap A)}{P(A)} = \frac{0.24}{0.27} \approx 0.889$$
> 这就是一次**贝叶斯更新**：prior P(M) = 0.8 → 已知"晋升"这个新信息 → posterior ≈ 0.889。
> **"晋升"这个证据让"男性"的概率从 80% 升到 89%** —— 正好呼应 Case 2 的逻辑。
