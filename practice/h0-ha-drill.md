# H₀ / Hₐ 专项练习

> 假设检验里最该先练熟的一步 —— **假设写错，后面 z、p 全废**。
> 本页 16 题，先自己写，再翻答案。

---

## 〇、三步判断法

**Step 1 找出"研究者想证明的那句话"**（不是厂家/现状的说法，是**你这次要证明的**）

**Step 2 它带等号吗？**
- **带**（≥、≤、=）→ 进 **H₀**
- **不带**（>、<、≠）→ 进 **Hₐ**

**Step 3 看 Hₐ 的符号定类型**

| Hₐ | 类型 |
| --- | --- |
| **μ < μ₀** | **One-tailed (Lower-tail)** |
| **μ > μ₀** | **One-tailed (Upper-tail)** |
| **μ ≠ μ₀** | **Two-tailed** |

> **铁律**：等号只能在 H₀ 里；**Hₐ 永远是 <、>、≠ 三种之一**。

---

## 〇.5 关键词对照

| 英文 | 中文 | 通常出现在 |
| --- | --- | --- |
| **at least** / **no less than** | 至少 / 不少于 | **H₀**（配 Ha: <） |
| **at most** / **no more than** | 至多 / 不超过 | **H₀**（配 Ha: >） |
| **equal to** / **is** / **states** | 等于 / 标注为 | **H₀** |
| **more than** / **exceeds** / **greater than** | 超过 | **Hₐ** |
| **less than** / **below** / **fewer than** | 低于 | **Hₐ** |
| **different from** / **differs** / **has changed** / **is not** | 不同 / 有变化 | **Hₐ（双尾）** |
| **suspects** / **doubts** / **wants to know whether** | 怀疑 / 想知道是否 | 后面接的往往是 **Hₐ** |

---

## 一、练习题

### Group A — 基本判断（1–8）

**1.** A manufacturer claims that the mean lifetime of its batteries is **at least 50 hours**. A consumer group suspects that the mean lifetime is less than 50 hours.

**2.** A cereal box label states that the mean content is **500 grams**. A quality inspector suspects the filling machine has gone out of adjustment, in either direction.

**3.** A company claims that its new call-centre system **reduces the average waiting time below** the current level of **8 minutes**.

**4.** A university wants to know whether students' average weekly study hours **differ from** the national average of **15 hours**.

**5.** A production quality standard requires the mean tensile strength of a component to be **no more than 2.5 units**. An engineer tests whether the process is violating this standard.

**6.** A pharmaceutical company claims its painkiller takes effect in **at most 20 minutes** on average. A regulator suspects it actually takes longer.

**7.** A retail chain's historical mean daily sales is **\$12,000**. Management wants to test whether a new marketing campaign **has changed** daily sales.

**8.** A bottled water producer claims each bottle contains **at least 600 ml**. A consumer association tests whether bottles are underfilled.

### Group B — 陷阱：声称到底放 H₀ 还是 Hₐ？（9–12）

**9.** An insurance company's records show a mean claim of **£2,400**. An analyst suspects the average claim **has increased** this year.

**10.** A soft drink plant fills bottles nominally at **330 ml**. The quality control manager wants to detect **any deviation from 330 ml, in either direction**.

**11.** *(proportion)* A candidate received **40%** of the vote last time. A pollster wants to know whether support **has changed**.

**12.** *(proportion)* A company claims **at most 5%** of its products are defective. A major customer suspects the defect rate is **higher**.

### Group C — ⭐同一句声称，两种立场（13–16）

> 同一句 "bulbs last at least 1,000 hours"，谁在检验、想证明什么，决定它进 H₀ 还是 Hₐ。

**13.** A light-bulb maker's **marketing department** wants to **demonstrate** that its bulbs last **longer than the claimed 1,000 hours**, to justify a price increase.

**14.** A **consumer group** tests the same manufacturer's claim of "at least 1,000 hours", wanting evidence that bulbs **fall short**.

**15.** *(proportion)* A hospital claims that **at most 3%** of its patients experience post-surgery complications. An **auditor** wants to prove the rate is **higher**.

**16.** *(proportion)* A school claims that the **proportion** of graduates entering further study is **not 25%**. A **researcher** wants to gather evidence that it **differs from 25%**.

---

<br>

---

## 二、答案

| # | **H₀** | **Hₐ** | 类型 | 关键线索 |
| --- | --- | --- | --- | --- |
| **1** | **μ ≥ 50** | **μ < 50** | Lower-tail | at least → H₀ |
| **2** | **μ = 500** | **μ ≠ 500** | **Two-tailed** | 出问题可能高也可能低 |
| **3** | **μ ≥ 8** | **μ < 8** | Lower-tail | reduces below |
| **4** | **μ = 15** | **μ ≠ 15** | **Two-tailed** | differ from |
| **5** | **μ ≤ 2.5** | **μ > 2.5** | Upper-tail | 标准是"不超过"，检测超标 |
| **6** | **μ ≤ 20** | **μ > 20** | Upper-tail | at most → H₀ |
| **7** | **μ = 12,000** | **μ ≠ 12,000** | **Two-tailed** | has changed |
| **8** | **μ ≥ 600** | **μ < 600** | Lower-tail | at least → H₀ |
| **9** | **μ ≤ 2,400** | **μ > 2,400** | Upper-tail | has increased |
| **10** | **μ = 330** | **μ ≠ 330** | **Two-tailed** | "either direction" |
| **11** | **p = 0.40** | **p ≠ 0.40** | **Two-tailed** | has changed |
| **12** | **p ≤ 0.05** | **p > 0.05** | Upper-tail | at most → H₀ |
| **13** | **μ ≤ 1,000** | **μ > 1,000** | Upper-tail | ⭐ 想**证明**更长 |
| **14** | **μ ≥ 1,000** | **μ < 1,000** | Lower-tail | ⭐ 想**证明**更短 |
| **15** | **p ≤ 0.03** | **p > 0.03** | Upper-tail | 想证明更高 |
| **16** | **p = 0.25** | **p ≠ 0.25** | **Two-tailed** | differs from |

---

## 三、容易错的几题

**第 2 题 ⚠️**
很多人写成 **Hₐ: μ < 500**，因为"可能是灌少了"。但题目说 **"in either direction"** → **必须双尾**。
**判断依据**：**你知不知道"偏哪边"**？知道 → 单尾；不知道 → **双尾**。

**第 5 题 ⚠️**
"**no more than 2.5**" 是**规则（标准）**，所以进 **H₀: μ ≤ 2.5**。工程师想抓的是"**超标**" → **Hₐ: μ > 2.5**。
**这一类：合规检查 → 合规是 H₀，违规是 Hₐ。**

**第 9 题 ⚠️**
"记录显示 2,400" 是**历史事实（现状）** → **H₀: μ ≤ 2,400**。分析师怀疑"**涨了**" → **Hₐ: μ > 2,400**。
（也可写成 H₀: μ = 2,400；**单尾时写 ≤ 更规范**，因为要覆盖整个参数空间。）

**第 10 题 ⚠️**
**"any deviation" / "either direction" / "has changed"** 是**双尾的信号词**。看到就写 ≠。

**第 13、14 题 ⭐⭐（最重要的一对）**

同一句声称（"at least 1,000 hours"），两个答案完全相反：

| | 谁 | 想证明什么 | H₀ | Hₐ |
| --- | --- | --- | --- | --- |
| **13** | 厂家市场部 | 灯泡**比 1,000 还耐用** | **μ ≤ 1,000** | **μ > 1,000** |
| **14** | 消费者协会 | 灯泡**撑不到 1,000** | **μ ≥ 1,000** | **μ < 1,000** |

**这说明 L9 最重要的一条原则**：

> make it [the alternative] the conclusion that **the researcher hopes to support**

**所以判断 H₀/Hₐ 的真正依据，不是"谁在声称"，而是"这次你想证明什么"。**

**第 15、16 题**
和 12、11 结构一样，只是把 **μ 换成 p**。比例和均值的**假设写法完全相同**。

---

## 四、三个必须记住的判断要领

**① 先问"想证明什么"，再问"谁在说"**

| 场景 | 声称去哪 |
| --- | --- |
| 别人/厂家/现状在声称，我要**质疑** | 声称 → **H₀** |
| 我要**证明**某个结论（研究假设） | 该结论 → **Hₐ** |

**② 看到 "different / changed / not equal / either direction" → 立刻双尾**

**③ 等号永远不离开 H₀**

写完检查一遍：**你的 Hₐ 里有等号吗？有就错了。**
