---
title: 分布函数的类型及分解
tags:
  - 测度论
---

## 前置

- [[math/measure-theory/mutually-singular-and-lebesgue-decomposition]]

## $\mathbb{R}^d$ 上Borel 测度的类型及分解

- **定义 8.29** 设 $\mu$ 是 $\mathbb{R}^d$ 上的 Borel 测度.
  1.  称 $\mu$ 是离散型测度 (measure of discrete type), 如果存在至多可数集 $A = \{\boldsymbol{x}_1, \boldsymbol{x}_2, \cdots\} \subset \mathbb{R}^d$, 使得 $\mu(A) = \mu(\mathbb{R}^d)$;
  2.  称 $\mu$ 是奇异连续测度 (singular continuous measure), 如果 $\mu\{\boldsymbol{x}\} = 0$ 对任意的 $\boldsymbol{x} \in \mathbb{R}^d$ 都成立, 且 $\mu \perp \lambda$;
  3.  称 $\mu$ 是绝对连续测度 (absolutely continuous measure), 如果 $\mu \ll \lambda$.

- **定义 8.31** 设 $F$ 是 $\mathbb{R}^d$ 上的 d.f., $P_F$ 是 $\mathcal{B}(\mathbb{R}^d)$ 上由 $F$ 诱导的概率测度.
  1. 称 $F$ 是离散型分布函数, 如果 $P_F$ 是离散型测度;
  2. 称 $F$ 是奇异连续分布函数, 如果 $P_F$ 是奇异连续测度;
  3. 称 $F$ 是绝对连续分布函数, 如果 $P_F$ 是绝对连续测度.

1. **定理 8.30** 设 $\mu$ 是 $\mathbb{R}^d$ 上的有限 Borel 测度, 则存在离散型测度 $\mu_d$, 奇异连续测度 $\mu_{sc}$ 及绝对连续测度 $\mu_{ac}$, 使得
   $$\mu = \mu_d + \mu_{sc} + \mu_{ac}$$
   并且这种分解是唯一的.

## 离散型分布

> [!theorem] 离散型分布函数的充要条件与分布列
> **定理 8.32** $F$ 是 $d$ 维离散型分布函数，当且仅当存在至多可数集
>
> $$
> E=\{\boldsymbol{x}_n:n\in I\}\subset\mathbb{R}^d
> $$
>
> （其中各 $\boldsymbol{x}_n$ 两两不同）以及函数 $p:E\to[0,1]$，满足
>
> $$
> \sum_{n\in I}p(\boldsymbol{x}_n)=1,
> $$
>
> 且对任意 $\boldsymbol{x}\in\mathbb{R}^d$，
>
> $$
> F(\boldsymbol{x})
> =\sum_{n\in I}p(\boldsymbol{x}_n)
>   I_{[\boldsymbol{x}_n,\boldsymbol{\infty})}(\boldsymbol{x}).
> \tag{8.24}
> $$
>
> 此时
>
> $$
> p(\boldsymbol{x}_n)=P_F(\{\boldsymbol{x}_n\}),
> $$
>
> 称 $p$ 为 $F$ 的**分布列**（probability mass function）。
>
> > [!note]- 证明
> > 记
> >
> > $$
> > (-\boldsymbol{\infty},\boldsymbol{x}]
> > =\prod_{i=1}^d(-\infty,x_i].
> > $$
> >
> > **“$\Rightarrow$”** 设 $F$ 为离散型分布函数。由定义，存在至多可数集
> > $E=\{\boldsymbol{x}_n:n\in I\}$ 使 $P_F(E)=1$。令
> >
> > $$
> > p(\boldsymbol{x}_n)=P_F(\{\boldsymbol{x}_n\}).
> > $$
> >
> > 由可列可加性，
> >
> > $$
> > \sum_{n\in I}p(\boldsymbol{x}_n)=P_F(E)=1.
> > $$
> >
> > 此外，对任意 $\boldsymbol{x}\in\mathbb{R}^d$，
> >
> > $$
> > \begin{aligned}
> > F(\boldsymbol{x})
> > &=P_F((-\boldsymbol{\infty},\boldsymbol{x}])\\
> > &=P_F((-\boldsymbol{\infty},\boldsymbol{x}]\cap E)\\
> > &=\sum_{n\in I}p(\boldsymbol{x}_n)
> >   I_{[\boldsymbol{x}_n,\boldsymbol{\infty})}(\boldsymbol{x}),
> > \end{aligned}
> > $$
> >
> > 即 (8.24) 成立。
> >
> > **“$\Leftarrow$”** 反之，设 $E$ 与 $p$ 满足定理中的条件。在
> > $(\mathbb{R}^d,\mathcal{B}(\mathbb{R}^d))$ 上定义
> >
> > $$
> > Q=\sum_{n\in I}p(\boldsymbol{x}_n)\delta_{\boldsymbol{x}_n},
> > $$
> >
> > 其中 $\delta_{\boldsymbol{x}_n}$ 是 $\boldsymbol{x}_n$ 处的 Dirac 测度。因为
> > $p\geqslant0$ 且 $\sum_{n\in I}p(\boldsymbol{x}_n)=1$，所以 $Q$ 是概率测度，并且
> >
> > $$
> > \begin{aligned}
> > Q((-\boldsymbol{\infty},\boldsymbol{x}])
> > &=\sum_{n\in I}p(\boldsymbol{x}_n)
> >   \delta_{\boldsymbol{x}_n}((-\boldsymbol{\infty},\boldsymbol{x}])\\
> > &=\sum_{n\in I}p(\boldsymbol{x}_n)
> >   I_{[\boldsymbol{x}_n,\boldsymbol{\infty})}(\boldsymbol{x})\\
> > &=F(\boldsymbol{x}).
> > \end{aligned}
> > $$
> >
> > 因此 $Q$ 与 $P_F$ 有相同的分布函数。由于分布函数唯一确定
> > $\mathbb{R}^d$ 上的 Borel 概率测度，故 $P_F=Q$。于是
> >
> > $$
> > P_F(E)=Q(E)=1,
> > $$
> >
> > 所以 $F$ 是离散型分布函数；同时，对每个 $n\in I$，
> >
> > $$
> > P_F(\{\boldsymbol{x}_n\})=Q(\{\boldsymbol{x}_n\})
> > =p(\boldsymbol{x}_n).
> > \qquad\square
> > $$

若随机向量 $\boldsymbol{X}$ 的分布函数 $F$ 是离散型的，则称
$\boldsymbol{X}$ 为**离散型随机向量**；当 $d=1$ 时，也称其为离散型随机变量。
由定义，存在至多可数集
$E=\{\boldsymbol{x}_n:n\in I\}\subseteq\mathbb{R}^d$，使得
$P\{\boldsymbol{X}\in E\}=1$。令

$$
p(\boldsymbol{x}_n)
=P\{\boldsymbol{X}=\boldsymbol{x}_n\},
\qquad n\in I,
$$

则称 $p$ 为 $\boldsymbol{X}$ 的（联合）分布列。此时 $\boldsymbol{X}$ 的分布
$P_{\boldsymbol{X}}=P\circ\boldsymbol{X}^{-1}$ 可写为

$$
P_{\boldsymbol{X}}
=\sum_{n\in I}p(\boldsymbol{x}_n)\delta_{\boldsymbol{x}_n}.
$$

对任意 Borel 可测函数 $g:\mathbb{R}^d\to\mathbb{R}$，若
$g(\boldsymbol{X})$ 可积，则

$$
\operatorname{E}[g(\boldsymbol{X})]
=\sum_{n\in I}
g(\boldsymbol{x}_n)p(\boldsymbol{x}_n).
$$


## 绝对连续分布

### 定理 8.33（绝对连续分布与密度）

> [!theorem] 绝对连续分布与密度
> 设 $F$ 是 $\mathbb{R}^d$ 上的分布函数，$P_F$ 是由 $F$ 诱导的概率测度，
> $\lambda$ 是 $\mathbb{R}^d$ 上的 Lebesgue 测度。则下列条件等价：
>
> 1. $F$ 是绝对连续分布函数，即 $P_F\ll\lambda$；
> 2. 存在非负的 Lebesgue 可积函数 $f$，使得对任意
>    $\boldsymbol{x}\in\mathbb{R}^d$，
>
>    $$
>    F(\boldsymbol{x})
>    =\int_{(-\boldsymbol{\infty},\boldsymbol{x}]}
>      f(\boldsymbol{t})\,\mathrm{d}\boldsymbol{t}.
>    \tag{8.25}
>    $$
>
> 这里
>
> $$
> (-\boldsymbol{\infty},\boldsymbol{x}]
> =\prod_{i=1}^d(-\infty,x_i].
> $$
>
> 函数 $f$ 称为 $F$ 的**密度函数**（density function）。等价地，
>
> $$
> P_F(A)=\int_A f\,\mathrm{d}\lambda,
> \qquad A\in\mathcal{B}(\mathbb{R}^d),
> \tag{8.26}
> $$
>
> 即
>
> $$
> f=\frac{\mathrm{d}P_F}{\mathrm{d}\lambda}
> \qquad(\lambda\text{-a.e.}).
> $$
>
> 因此，密度函数本质上是概率测度 $P_F$ 关于 Lebesgue 测度的
> Radon–Nikodým 导数。它满足
>
> $$
> f\geqslant0\quad(\lambda\text{-a.e.}),
> \qquad
> \int_{\mathbb{R}^d}f\,\mathrm{d}\lambda=1,
> $$
>
> 并且只在 $\lambda$-几乎处处相等的意义下唯一。
>
> > [!note]- 证明
> > 由 Radon–Nikodým 定理，$P_F\ll\lambda$ 当且仅当存在非负可积函数
> > $f$，使得式 (8.26) 成立。取
> > $A=(-\boldsymbol{\infty},\boldsymbol{x}]$，便有
> >
> > $$
> > F(\boldsymbol{x})
> > =P_F((-\boldsymbol{\infty},\boldsymbol{x}])
> > =\int_{(-\boldsymbol{\infty},\boldsymbol{x}]}
> >  f(\boldsymbol{t})\,\mathrm{d}\boldsymbol{t},
> > $$
> >
> > 即得式 (8.25)。反之，若式 (8.25) 成立，定义
> > $\nu(A)=\int_A f\,\mathrm{d}\lambda$，则 $\nu$ 与 $P_F$ 在所有
> > 左下矩形 $(-\boldsymbol{\infty},\boldsymbol{x}]$ 上取值相同。
> > 由有限 Borel 测度的唯一性，$\nu=P_F$，故 $P_F\ll\lambda$。$\square$

### 积分公式

由式 (8.26)，$P_F=f\cdot\lambda$。直接应用
[[math/measure-theory/signed-measures|定理 8.3]] 可得：对任意 Borel 可测函数 $g$，
只要相应积分有定义，就有

$$
\int_A g\,\mathrm{d}P_F
=\int_A gf\,\mathrm{d}\lambda,
\qquad A\in\mathcal{B}(\mathbb{R}^d).
$$

### 随机向量的期望公式

若随机向量 $\boldsymbol{X}:\Omega\to\mathbb{R}^d$ 的分布
$P_{\boldsymbol{X}}$ 绝对连续，则称 $\boldsymbol{X}$ 为**绝对连续随机向量**，
并称

$$
f_{\boldsymbol{X}}
=\frac{\mathrm{d}P_{\boldsymbol{X}}}{\mathrm{d}\lambda}
$$

为 $\boldsymbol{X}$ 的（联合）密度函数。

设 $g:\mathbb{R}^d\to\overline{\mathbb{R}}$ 为 Borel 可测函数。若$g(\boldsymbol{X})$ 积分存在，则

$$
\begin{aligned}
\operatorname{E}[g(\boldsymbol{X})]
&=\int_{\Omega}g(\boldsymbol{X}(\omega))\,\mathrm{d}P(\omega)\\
&=\int_{\mathbb{R}^d}g(\boldsymbol{x})\,
  \mathrm{d}P_{\boldsymbol{X}}(\boldsymbol{x})\\
&=\int_{\mathbb{R}^d}g(\boldsymbol{x})
  f_{\boldsymbol{X}}(\boldsymbol{x})\,\mathrm{d}\boldsymbol{x}.
\end{aligned}
$$

### 分布列与 Radon-Nikodým 导数

严格地说，这里的“计数测度”应取为集中在 $E$ 上的计数测度

$$
\nu_E=\sum_{n\in I}\delta_{\boldsymbol{x}_n},
\qquad
\nu_E(A)=\#(A\cap E),
\quad A\in\mathcal{B}(\mathbb{R}^d).
$$

由于 $E$ 至多可数，$\nu_E$ 是 $\sigma$-有限测度。将 $p$ 在
$\mathbb{R}^d\setminus E$ 上补充定义为 $0$，则对任意
$A\in\mathcal{B}(\mathbb{R}^d)$，

$$
\begin{aligned}
P_F(A)
&=\sum_{\boldsymbol{x}_n\in A}p(\boldsymbol{x}_n)\\
&=\int_A p(\boldsymbol{u})\,\mathrm{d}\nu_E(\boldsymbol{u}).
\end{aligned}
$$

因此 $P_F\ll\nu_E$，且

$$
\frac{\mathrm{d}P_F}{\mathrm{d}\nu_E}=p
\qquad \nu_E\text{-a.e.}
$$

因此，分布列是离散概率测度关于计数测度的 Radon-Nikodým 导数。
