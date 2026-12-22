---
title: 函数空间
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/vector-spaces]]
- [[math/abstract-algebra/topological-vector-spaces]]

## 定义

### 广义全函数空间

设 $S$ 为任意非空集合，$F$ 为任意域。定义

$$
\mathcal{F}(S, F) := \{ f \mid f: S \to F \}
$$

为从 $S$ 到 $F$ 的全体函数之集合，称为**广义全函数空间**。

在 $\mathcal{F}(S, F)$ 上定义**逐点**（Pointwise）加法与数乘：

$$
(f+g)(s) := f(s) + g(s), \qquad (\lambda f)(s) := \lambda f(s),
$$

其中 $f,g \in \mathcal{F}(S,F)$，$\lambda \in F$，$s \in S$。式中 $f(s)+g(s)$ 与 $\lambda f(s)$ 均为域 $F$ 内的运算；$S$ 中的 $s$ 只起指标作用，不要求 $S$ 本身带有加法、乘法或拓扑结构。因此，$F$ 的域结构经逐点运算自然地传递到函数集合上。

容易验证 $\mathcal{F}(S,F)$ 满足向量空间公理：

- **加法交换群**：零元为 $0(s) := 0_F$，逆元为 $(-f)(s) := -f(s)$；
- **数乘分配律**：$(a+b)f = af + bf$，$a(f+g) = af + ag$；
- **结合律与单位元**：$(ab)f = a(bf)$，$1_F f = f$。

故 $\mathcal{F}(S,F)$ 构成 $F$ 上的向量空间。

### 连续函数空间

设 $S$ 为拓扑空间，$F$ 为拓扑域（通常 $F = \mathbb{R}$ 或 $F = \mathbb{C}$，赋予标准拓扑）。定义

$$
C(S, F) := \{ f \in \mathcal{F}(S, F) \mid f \text{ 在 } S \text{ 上连续} \}
$$

为从 $S$ 到 $F$ 的全体连续函数之集合，称为**连续函数空间**。

> [!proposition] 连续函数空间是线性子空间
> $C(S,F)$ 是 $\mathcal{F}(S,F)$ 的线性子空间。
>
> > [!note]- 证明
> > 要证 $C(S,F)$ 构成 $F$ 上的向量空间，只需证其对逐点加法和数乘封闭。设 $f,g \in C(S,F)$，$\lambda \in F$。
> >
> > **加法封闭性.** 拓扑域 $F$ 上的加法 $\mu_+: F \times F \to F$ 连续。由 $f,g$ 连续，对角映射 $h: S \to F \times F$，$s \mapsto (f(s), g(s))$ 连续（积拓扑下各分量连续则积映射连续）。于是
> >
> > $$
> > f+g = \mu_+ \circ h
> > $$
> >
> > 为连续映射的复合，故 $f+g \in C(S,F)$。
> >
> > **数乘封闭性.** 拓扑域 $F$ 上的乘法 $\mu_\cdot: F \times F \to F$ 连续。映射 $k: S \to F \times F$，$s \mapsto (\lambda, f(s))$ 连续。于是
> >
> > $$
> > \lambda f = \mu_\cdot \circ k
> > $$
> >
> > 为连续映射的复合，故 $\lambda f \in C(S,F)$。
> >
> > 综上，$C(S,F)$ 对逐点运算封闭，是 $\mathcal{F}(S,F)$ 的线性子空间，从而也是 $F$ 上的向量空间。 $\blacksquare$

### 紧支撑连续函数空间

设 $S$ 为拓扑空间，$F$ 为拓扑域。对 $f \in C(S,F)$，定义其**支撑集**为

$$
\operatorname{supp}(f) := \overline{\{ s \in S \mid f(s) \neq 0 \}}.
$$

定义

$$
C_c(S, F) := \{ f \in C(S, F) \mid \operatorname{supp}(f) \text{ 为紧集} \}
$$

为**紧支撑连续函数空间**（Continuous Functions with Compact Support）。

> [!proposition] 紧支撑连续函数空间是线性子空间
> $C_c(S,F)$ 是 $C(S,F)$ 的线性子空间。
>
> > [!note]- 证明
> > 设 $f,g \in C_c(S,F)$，$\lambda \in F$。$C(S,F)$ 已对逐点运算封闭，故 $f+g,\,\lambda f \in C(S,F)$；只需证二者仍具紧支撑。
> >
> > **加法封闭性**
> >
> > 若 $(f+g)(s) \neq 0$，则 $f(s)$ 与 $g(s)$ 不能同时为零，故
> >
> > $$
> > \{ s \in S \mid (f+g)(s) \neq 0 \} \subseteq \{ s \mid f(s) \neq 0 \} \cup \{ s \mid g(s) \neq 0 \}.
> > $$
> >
> > 取闭包。闭包保持包含关系，且 $\overline{A \cup B} = \bar{A} \cup \bar{B}$，得
> >
> > $$
> > \operatorname{supp}(f+g) \subseteq \operatorname{supp}(f) \cup \operatorname{supp}(g).
> > $$
> >
> > 由 $f,g \in C_c(S,F)$，$\operatorname{supp}(f)$ 与 $\operatorname{supp}(g)$ 均为紧集，其有限并仍紧。又 $\operatorname{supp}(f+g)$ 按定义闭，且为紧集的闭子集，故仍紧。因此 $f+g \in C_c(S,F)$。
> >
> > **数乘封闭性**
> >
> > **若 $\lambda = 0$**：$\lambda f$ 为恒零函数，$\operatorname{supp}(\lambda f) = \emptyset$ 为紧集。
> >
> > **若 $\lambda \neq 0$**：域中无零因子，故 $(\lambda f)(s) \neq 0 \iff f(s) \neq 0$，从而
> >
> > $$
> > \operatorname{supp}(\lambda f) = \operatorname{supp}(f),
> > $$
> >
> > 为紧集。
> >
> > 综上，$\lambda f \in C_c(S,F)$。故 $C_c(S,F)$ 对逐点加法和数乘封闭，是 $C(S,F)$（从而也是 $\mathcal{F}(S,F)$）的线性子空间。 $\blacksquare$
