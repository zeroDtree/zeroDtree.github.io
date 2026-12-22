---
title: Banach 代数上的级数
tags:
  - 数学分析
---

## 前置

- [[math/analysis/series-on-normed-vector-spaces]]
- [[math/abstract-algebra/algebras]]
- [[math/analysis/standard-series]]

## Banach 代数中的乘法估计

若$A$ 是一个赋范线性空间，同时带有一个乘法，并满足

$$
\|ab\|\leq \|a\|\|b\|,\qquad a,b\in A.
$$

则称$A$ 是 $F$ 上的**赋范代数**。

若 $A$ 作为赋范线性空间是完备的，则称 $A$ 为 **Banach 代数**。

Banach 代数首先是 Banach 空间，因此 $A$ 中一般级数的收敛性仍按 [[math/analysis/series-on-normed-vector-spaces]] 定义。额外的乘法结构使得可以讨论形如

$$
\sum_{n=0}^{\infty}a^n,\qquad
\sum_{n=0}^{\infty}\frac{a^n}{n!},\qquad
\sum_{n=0}^{\infty}c_n a^n
$$

这样的级数。

## 乘法连续性

> [!proposition] 赋范代数中乘法的连续性
> 在赋范代数中，乘法关于范数极限连续。若 $a_n\to a$，$b_n\to b$，则
>
> $$
> a_n b_n\to ab.
> $$
>
> > [!note]- 证明
> > $$
> > a_n b_n-ab
> > =(a_n-a)b_n+a(b_n-b).
> > $$
> >
> > 于是
> >
> > $$
> > \|a_n b_n-ab\|
> > \leq
> > \|a_n-a\|\|b_n\|+\|a\|\|b_n-b\|.
> > $$
> >
> > 知右端趋于 $0$。
> >
> > 这个性质常用于把有限恒等式传到无穷级数的极限中，例如 Neumann 级数的证明。

## 幂

若 $A$ 是含幺代数，单位元记为 $1$，则对 $a\in A$ 定义

$$
a^0=1,\qquad a^{n+1}=a^n a,\quad n\geq 0.
$$

由乘法结合律可知，$a^n$ 良定义。

> [!lemma] 含幺 Banach 代数中幂的范数估计
> 在含幺 Banach 代数中通常约定 $\|1\|=1$。在此约定下，由次可乘性可得：
>
> $$
> \|a^n\|\leq \|a\|^n,\qquad n\geq 0.
> $$
>
> > [!note]- 证明
> > $n=0$ 时，$\|a^0\|=\|1\|=1=\|a\|^0$。对 $n\geq 1$，由归纳法：
> >
> > $$
> > \|a^{n+1}\|=\|a^n a\|\leq \|a^n\|\|a\|\leq \|a\|^{n+1}.
> > $$

## 幂级数

设 $A$ 是含幺 Banach 代数，且 $\|1\|=1$。对 $a\in A$，$\{c_n\}_{n\geq 0}\subset F$，称

$$
\sum_{n=0}^{\infty}c_n a^n
$$

为 $A$ 中由 $a$ 代入的**幂级数**。

> [!proposition] Banach 代数幂级数的绝对收敛判别
> 若标量非负级数
>
> $$
> \sum_{n=0}^{\infty}|c_n|\|a\|^n
> $$
>
> 收敛，则 $\sum_{n=0}^{\infty}c_n a^n$ 在 $A$ 中绝对收敛，从而收敛。
>
> > [!note]- 证明
> > $$
> > \|c_n a^n\|
> > =
> > |c_n|\|a^n\|
> > \leq
> > |c_n|\|a\|^n.
> > $$
> >
> > 由非负级数的比较判别知
> >
> > $$
> > \sum_{n=0}^{\infty}\|c_n a^n\|<+\infty.
> > $$
> >
> > 因为 $A$ 是 Banach 空间，绝对收敛推出收敛。

## Neumann 级数

> [!theorem] Neumann 级数
> 设 $A$ 是含幺 Banach 代数，且 $\|1\|=1$。若 $a\in A$ 且 $\|a\|<1$，则级数
>
> $$
> \sum_{n=0}^{\infty}a^n
> $$
>
> 收敛。其和记为
>
> $$
> s=\sum_{n=0}^{\infty}a^n.
> $$
>
> 并且
>
> $$
> (1-a)s=s(1-a)=1.
> $$
>
> 因此 $1-a$ 可逆，且
>
> $$
> (1-a)^{-1}=\sum_{n=0}^{\infty}a^n.
> $$
>
> > [!note]- 证明
> > 由于
> >
> > $$
> > \|a^n\|\leq \|a\|^n
> > $$
> >
> > 且几何级数 $\sum_{n=0}^{\infty}\|a\|^n$ 收敛，所以 $\sum a^n$ 绝对收敛，从而在 $A$ 中收敛。
> >
> > 设部分和
> >
> > $$
> > s_N=\sum_{n=0}^{N}a^n.
> > $$
> >
> > 有限等比恒等式给出
> >
> > $$
> > (1-a)s_N=s_N(1-a)=1-a^{N+1}.
> > $$
> >
> > 因为
> >
> > $$
> > \|a^{N+1}\|\leq \|a\|^{N+1}\to 0,
> > $$
> >
> > 所以 $a^{N+1}\to 0$。令 $N\to\infty$，利用乘法关于范数极限的连续性，得到
> >
> > $$
> > (1-a)s=s(1-a)=1.
> > $$
> >
> > 故 $s=(1-a)^{-1}$。

## 指数级数

下面默认 $A$ 是实或复含幺 Banach 代数，且 $\|1\|=1$。对任意 $a\in A$，定义

$$
\exp(a)=e^a:=\sum_{n=0}^{\infty}\frac{a^n}{n!}.
$$

该级数总是收敛。因为

$$
\left\|\frac{a^n}{n!}\right\|
\leq
\frac{\|a\|^n}{n!},
$$

而实数级数

$$
\sum_{n=0}^{\infty}\frac{\|a\|^n}{n!}
$$

由 [[math/analysis/standard-series|指数级数的收敛性]] 可知收敛，所以 $\sum \frac{a^n}{n!}$ 在 $A$ 中绝对收敛，从而收敛。

因此指数函数可以在任意实或复 Banach 代数中由级数定义。

## Euler 公式

> [!proposition] Banach 代数中的 Euler 公式
> 设 $A$ 是复含幺 Banach 代数，且 $\|1\|=1$。对任意 $t\in\mathbb{R}$，有
>
> $$
> e^{it1}=\cos t\cdot 1+i\sin t\cdot 1,
> $$
>
> 其中 $\sin t$ 与 $\cos t$ 按 [[math/analysis/standard-series|正弦级数与余弦级数]] 定义。
>
> > [!note]- 证明
> > 由指数级数定义，
> >
> > $$
> > e^{it1}
> > =
> > \sum_{n=0}^{\infty}\frac{(it1)^n}{n!}.
> > $$
> >
> > 由于 $1$ 是单位元，且 $i$ 是标量，所以
> >
> > $$
> > (it1)^n=i^n t^n 1.
> > $$
> >
> > 因此
> >
> > $$
> > e^{it1}
> > =
> > \sum_{n=0}^{\infty}\frac{i^n t^n}{n!}1.
> > $$
> >
> > 该级数绝对收敛，所以可以把偶数项与奇数项分开：
> >
> > $$
> > \begin{aligned}
> > e^{it1}
> > &=
> > \sum_{k=0}^{\infty}\frac{i^{2k}t^{2k}}{(2k)!}1
> > +
> > \sum_{k=0}^{\infty}\frac{i^{2k+1}t^{2k+1}}{(2k+1)!}1\\
> > &=
> > \sum_{k=0}^{\infty}(-1)^k\frac{t^{2k}}{(2k)!}1
> > +
> > i\sum_{k=0}^{\infty}(-1)^k\frac{t^{2k+1}}{(2k+1)!}1\\
> > &=
> > \cos t\cdot 1+i\sin t\cdot 1.
> > \end{aligned}
> > $$
> >
> > 这就是 Banach 代数语境下的 Euler 公式。特别地，当 $A=\mathbb{C}$ 且 $1=1_{\mathbb{C}}$ 时，得到通常的公式
> >
> > $$
> > e^{it}=\cos t+i\sin t.
> > $$
## 小结

赋范向量空间上的级数只需要加法和范数；Banach 代数上的级数还可以使用乘法。次可乘性

$$
\|ab\|\leq \|a\|\|b\|
$$

使得代数中的幂级数可以被标量级数控制，而 Banach 完备性保证绝对收敛的代数值级数确实在代数中收敛。
