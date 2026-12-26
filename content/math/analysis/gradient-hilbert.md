---
title: 梯度
tags:
  - 数学分析
---

## 前置

- [[math/analysis/frechet-derivative]]
- [[math/abstract-algebra/hilbert-spaces]]

## 梯度（内积空间情形）

设 $H$ 是实 Hilbert 空间，$U \subseteq H$ 为开集，实值函数 $f: U \to \mathbb{R}$ 在 $x_0 \in U$ 处 Fréchet 可微。

此时 Fréchet 导数 $Df(x_0): H \to \mathbb{R}$ 是 $H$ 上的有界线性泛函，因而连续。由[[math/abstract-algebra/hilbert-spaces|Riesz 表示定理]]，存在唯一向量 $\nabla f(x_0) \in H$，使得

$$
Df(x_0)(h) = \langle h, \nabla f(x_0) \rangle, \qquad \forall h \in H.
$$

实内积对称，故 $\langle h, \nabla f(x_0) \rangle = \langle \nabla f(x_0), h \rangle$。

该向量 $\nabla f(x_0)$ 称为 $f$ 在 $x_0$ 处的**梯度**。

> [!proposition] 梯度方向与最大方向导数
> 设 $H$ 为实 Hilbert 空间，$U \subseteq H$ 为开集，$f: U \to \mathbb{R}$ 在 $x_0 \in U$ 处 Fréchet 可微，且 $\nabla f(x_0) \neq 0$。则在所有单位向量 $u \in H$（$\|u\| = 1$）中，方向导数 $D_u f(x_0)$ 在
>
> $$
> u = \frac{\nabla f(x_0)}{\|\nabla f(x_0)\|}
> $$
>
> 处唯一取得最大值 $\|\nabla f(x_0)\|$。
>
> > [!note]- 证明
> > 对任意单位向量 $u \in H$，结合方向导数公式与 Cauchy–Schwarz 不等式，有
> >
> > $$
> > D_u f(x_0) = Df(x_0)(u) = \langle u, \nabla f(x_0) \rangle \le \|\nabla f(x_0)\|\,\|u\| = \|\nabla f(x_0)\|.
> > $$
> >
> > 等号成立当且仅当 $u$ 是 $\nabla f(x_0)$ 的非负实数倍。结合 $\|u\| = 1$ 与 $\nabla f(x_0) \neq 0$，唯一满足条件的单位向量为 $u = \nabla f(x_0) / \|\nabla f(x_0)\|$。
