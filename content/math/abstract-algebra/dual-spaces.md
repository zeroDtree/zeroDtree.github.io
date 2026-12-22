---
title: 对偶空间
tags:
  - 抽象代数
---

## 1. 前置

- [[math/abstract-algebra/vector-spaces]]
- [[math/abstract-algebra/topological-vector-spaces]]

## 2. 定义

设 $X$ 为数域 $F$ 上的向量空间。若映射$f:X\rightarrow F$满足

$$
f(ax+by)
= af(x)+bf(y),\quad \forall a,b\in F, \forall x,y\in X
$$

则称 $f$ 为 $X$ 上的线性泛函（Linear Functional）。

称 $X^* := \{f:X\rightarrow F \mid f\text{ 为线性泛函}\}$为 $X$ 的**对偶空间**（Dual Space），也称代数对偶（Algebraic Dual）。

定义加法$(f+g)(x)= f(x)+g(x)$以及数乘$(\lambda f)(x)= \lambda f(x)$

其中$\lambda\in F$.

容易验证$X^*$关于上述运算构成 $F$ 上的向量空间。

设

$$
x\in X,
\qquad
f\in X^*.
$$

称$\langle f,x\rangle := f(x)$称其为**对偶配对**（Dual Pairing）。

设 $\{e_1, e_2, \dots, e_n\}$ 是有限维向量空间 $X$ 的一组基。若 $\{e^1, e^2, \dots, e^n\} \subseteq X^*$ 满足

$$
\langle e^i, e_j \rangle = \delta^i_j, \quad i,j = 1,2,\dots,n
$$

则称 $\{e^1, e^2, \dots, e^n\}$ 为 $\{e_1, e_2, \dots, e_n\}$ 的**对偶基**（Dual Basis）。

设 $X$ 为数域 $F$ 上的拓扑向量空间，$F$ 赋予标准拓扑。

若 $f \in X^*$ 且映射 $f: X \to F$ 连续，则称 $f$ 为**连续线性泛函**（Continuous Linear Functional）。

所有连续线性泛函的集合记为

$$
X' := \{ f \in X^* \mid f \text{ 连续} \}.
$$

称 $X'$ 为 $X$ 的**连续对偶空间**（Continuous Dual Space），也称拓扑对偶。

对 $f,g \in X'$，$\lambda \in F$，沿用代数对偶中的加法与数乘：

$$
(f+g)(x) = f(x)+g(x), \qquad (\lambda f)(x) = \lambda f(x).
$$

连续映射的和与数乘仍连续，故 $f+g,\, \lambda f \in X'$。因此 $X'$ 是 $X^*$ 的线性子空间；赋予上述运算后，$X'$ 也是 $F$ 上的向量空间。

## 3. 性质

> [!theorem] 有限维对偶空间的维数与对偶基的唯一存在性
> 若 $\dim(X) = n$，则 $\dim(X^*) = n$，且对偶基唯一存在。
>
> > [!note]- 证明
> > #### 唯一存在性
> >
> > 设 $\{e_1, e_2, \dots, e_n\}$ 是 $X$ 的一组基。
> > 对任意的 $x \in X$，它可以唯一地表示为：
> >
> > $$
> > x = \sum_{j=1}^n x^j e_j, \quad x^j \in F
> > $$
> >
> > 现在定义 $n$ 个映射 $e^i: X \rightarrow F$ （其中 $i = 1, 2, \dots, n$），其作用是提取向量 $x$ 在基向量 $e_i$ 方向上的系数：
> >
> > $$
> > e^i(x) = e^i\left(\sum_{j=1}^n x^j e_j\right) := x^i
> > $$
> >
> > - **线性验证**：容易验证 $e^i$ 是线性泛函（因为系数的提取是线性的），所以 $e^i \in X^*$。
> > - **对偶性质**：若直接作用于基向量 $e_j$，由于 $e_j = 1 \cdot e_j + \sum_{k \neq j} 0 \cdot e_k$，因此：
> >
> > $$
> > \langle e^i, e_j \rangle = e^i(e_j) = \delta^i_j
> > $$
> >
> > - **唯一性**：假设 $\varphi^i \in X^*$ 也满足 $\langle \varphi^i, e_j \rangle = \delta^i_j$。任取 $x = \sum_{j=1}^n x^j e_j$，由线性性：
> >
> > $$
> > \varphi^i(x) = \varphi^i\left(\sum_{j=1}^n x^j e_j\right) = \sum_{j=1}^n x^j \varphi^i(e_j) = \sum_{j=1}^n x^j \delta^i_j = x^i = e^i(x)
> > $$
> >
> > 上式对任意 $x \in X$ 成立，故 $\varphi^i = e^i$，唯一性成立。
> >
> > #### 基与维数
> >
> > 要证明 $\{e^1, e^2, \dots, e^n\}$ 是 $X^*$ 的一组基，需要证明它们**线性无关**且**张成整个空间**。
> >
> > - **线性无关性**：
> >   设一组组合使得零泛函成立：$\sum_{i=1}^n c_i e^i = 0$（其中 $0$ 是把所有向量映射为 $0$ 的零泛函）。
> >   让这个组合作用于基向量 $e_j$：
> >
> > $$
> > \left(\sum_{i=1}^n c_i e^i\right)(e_j) = 0(e_j) = 0
> > $$
> >
> > 利用对偶性质展开左边：
> >
> > $$
> > \sum_{i=1}^n c_i e^i(e_j) = \sum_{i=1}^n c_i \delta^i_j = c_j = 0
> > $$
> >
> > 因为对所有的 $j=1,\dots,n$ 都有 $c_j = 0$，所以 $\{e^1, e^2, \dots, e^n\}$ 线性无关。
> >
> > - **张成性（Spanning）**：
> >   对任意的 $f \in X^*$ 以及任意的 $x = \sum_{j=1}^n x^j e_j \in X$，由 $f$ 的线性可得：
> >
> > $$
> > f(x) = f\left(\sum_{j=1}^n x^j e_j\right) = \sum_{j=1}^n x^j f(e_j)
> > $$
> >
> > 因为 $x^j = e^j(x)$，代入上式：
> >
> > $$
> > f(x) = \sum_{j=1}^n f(e_j) e^j(x) = \left( \sum_{j=1}^n f(e_j) e^j \right)(x)
> > $$
> >
> > 由于这对象空间中的任意 $x$ 都成立，说明两个泛函相等：
> >
> > $$
> > f = \sum_{j=1}^n f(e_j) e^j
> > $$
> >
> > 这说明任意的 $f \in X^*$ 都可以由 $\{e^1, \dots, e^n\}$ 线性表出（系数就是 $f(e_j)$）。
> >
> > 综上所述，$\{e^1, e^2, \dots, e^n\}$ 是 $X^*$ 的一组基，因此 $\dim(X^*) = n = \dim(X)$。 $\blacksquare$
