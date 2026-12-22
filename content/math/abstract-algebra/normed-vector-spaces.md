---
title: 向量空间(赋范向量空间)
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/vector-spaces]]
- [[math/abstract-algebra/fields-with-absolute-value]]
- [[math/point-set-topology/metric-spaces]]

## 赋范线性空间

设 $(F,|\cdot|)$ 是一个[[math/abstract-algebra/fields-with-absolute-value|带绝对值的域]]，$V$ 是 $F$ 上的向量空间。若映射

$$
\|\cdot\|:V\to [0,+\infty)
$$

满足对任意 $v,w\in V$ 与 $a\in F$：

- 正定性：$\|v\|=0 \iff v=0$；
- 绝对齐次性：$\|av\|=|a|\|v\|$；
- 三角不等式：$\|v+w\|\leq \|v\|+\|w\|$；

则称 $\|\cdot\|$ 为 $V$ 上的**范数**，称 $(V,\|\cdot\|)$ 为**赋范线性空间**。

如果 $V$ 上由范数诱导的度量是完备的，则称 $V$ 是 **Banach 空间**。

### 赋范线性空间的性质

1. 范数可以诱导度量 $d(v,w)=\|v-w\|$
2. 赋范线性空间都是度量空间

## 有界线性算子

> [!definition] 有界线性算子与算子范数
> 设 $(X,\|\cdot\|_X)$ 与 $(Y,\|\cdot\|_Y)$ 是同一个[[math/abstract-algebra/fields-with-absolute-value|带绝对值的域]] $(F,|\cdot|)$ 上的赋范线性空间。若线性映射 $L:X\to Y$ 满足：存在常数 $M\ge 0$，使得对任意 $x\in X$ 均有
>
> $$
> \|L(x)\|_Y \le M\|x\|_X,
> $$
>
> 则称 $L$ 为**有界线性算子**（bounded linear operator）。所有从 $X$ 到 $Y$ 的有界线性算子构成的集合记作 $\mathcal{B}(X,Y)$。
>
> 对 $L\in\mathcal{B}(X,Y)$，称
>
> $$
> \|L\| := \inf\{\,M\ge 0 \mid \|L(x)\|_Y \le M\|x\|_X,\ \forall x\in X\,\} = \sup_{x\neq 0}\frac{\|L(x)\|_Y}{\|x\|_X}
> $$
>
> 为 $L$ 的**算子范数**（$X=\{0\}$ 时约定 $\|L\|=0$）。

按逐点加法 $(L_1+L_2)(x)=L_1(x)+L_2(x)$ 与数乘 $(aL)(x)=aL(x)$，$\mathcal{B}(X,Y)$ 配备算子范数后仍是 $(F,|\cdot|)$ 上的赋范线性空间，且对任意 $x\in X$ 满足 $\|L(x)\|_Y \le \|L\|\,\|x\|_X$。当 $F=\mathbb{R}$ 或 $\mathbb{C}$ 且 $X\neq\{0\}$ 时，算子范数亦等价于

$$
\|L\| = \sup_{\|x\|_X=1}\|L(x)\|_Y = \sup_{\|x\|_X\le 1}\|L(x)\|_Y.
$$

> [!proposition] 有界性与连续性的等价
> 设 $X,Y$ 为 $\mathbb{R}$ 或 $\mathbb{C}$ 上的赋范线性空间，$L:X\to Y$ 为线性映射。则下列四条等价：
>
> 1. $L$ 是有界线性算子；
> 2. $L$ 在 $X$ 上一致连续；
> 3. $L$ 在 $X$ 上连续；
> 4. $L$ 在 $0$ 处连续。
>
> > [!note]- 证明
> > $(1)\implies(2)$：存在 $M\ge 0$ 使 $\|L(x)\|_Y\le M\|x\|_X$。对任意 $x,y\in X$，
> >
> > $$
> > \|L(x)-L(y)\|_Y = \|L(x-y)\|_Y \le M\|x-y\|_X,
> > $$
> >
> > 故 $L$ 在 $X$ 上一致连续。
> >
> > $(2)\implies(3)\implies(4)$：显然。
> >
> > $(4)\implies(1)$：由 $L$ 在 $0$ 处连续，取 $\varepsilon=1$，存在 $\delta>0$，使得当 $\|z\|_X<\delta$ 时有 $\|L(z)\|_Y<1$。对任意 $x\in X\setminus\{0\}$，令 $z=\dfrac{\delta}{2\|x\|_X}x$，则 $\|z\|_X=\dfrac{\delta}{2}<\delta$，于是
> >
> > $$
> > \frac{\delta}{2\|x\|_X}\|L(x)\|_Y = \|L(z)\|_Y < 1,
> > $$
> >
> > 即 $\|L(x)\|_Y \le \dfrac{2}{\delta}\|x\|_X$。当 $x=0$ 时该不等式显然也成立，故 $L$ 有界。