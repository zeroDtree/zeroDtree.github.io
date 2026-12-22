---
title: 最优传输
tags:
  - 机器学习
  - 最优化
  - 最优传输
date: 2026-12-11
---

## 前置

- [[machine-learning/linear-programming]]
- [[machine-learning/probability-evolution-equation]]

# 最优传输

最优传输（Optimal Transport，OT）在给定源分布 $\mu_0$、目标分布 $\mu_1$ 和非负可测代价 $c(x,y)$ 下，求满足两端边缘约束、期望总代价最小的传输方案。

## 静态最优传输

### 1 前推测度与耦合

设 $T:(E_0,\mathcal E_0)\to(E_1,\mathcal E_1)$ 为可测映射，$\mu_0$ 为概率测度。**前推测度**（pushforward）$T_\#\mu_0$ 定义为

$$
(T_\#\mu_0)(B):=\mu_0\bigl(T^{-1}(B)\bigr),
\qquad B\in\mathcal E_1,
\tag{1}
$$

它仍是概率测度，且对任意非负可测函数 $h$ 满足积分代换

$$
\int_{E_1}h(y)\,\mathrm d(T_\#\mu_0)(y)
=\int_{E_0}h\bigl(T(x)\bigr)\,\mathrm d\mu_0(x).
\tag{2}
$$

设 $\mu_0,\mu_1$ 为 $(\mathbb R^d,\mathcal B(\mathbb R^d))$ 上的概率测度。在乘积空间上记坐标投影 $\mathrm{proj}_0(x,y):=x$、$\mathrm{proj}_1(x,y):=y$。称联合概率测度 $\pi$ 为 $\mu_0,\mu_1$ 的**耦合**（coupling），若

$$
(\mathrm{proj}_0)_\#\pi=\mu_0,
\qquad
(\mathrm{proj}_1)_\#\pi=\mu_1.
\tag{3}
$$

所有耦合构成可行集 $\Pi(\mu_0,\mu_1)$。乘积测度 $\mu_0\otimes\mu_1\in\Pi(\mu_0,\mu_1)$，故 $\Pi(\mu_0,\mu_1)$ 非空。

### 2 Monge 与 Kantorovich 问题

**Monge 问题**求确定性可测映射 $T:\mathbb R^d\to\mathbb R^d$：

$$
\inf_{T:\ T_\#\mu_0=\mu_1}\ 
\int_{\mathbb R^d}c\bigl(x,T(x)\bigr)\,\mathrm d\mu_0(x).
\tag{4}
$$

映射不能分裂质量

**Kantorovich 问题** [@villani2008optimal] 放宽到耦合空间 $\Pi(\mu_0,\mu_1)$，允许质量分裂：

$$
\inf_{\pi\in\Pi(\mu_0,\mu_1)}\ 
\int_{\mathbb R^d\times\mathbb R^d}c(x,y)\,\mathrm d\pi(x,y).
\tag{5}
$$

任意满足 $T_\#\mu_0=\mu_1$ 的映射都可以看作一个耦合：定义 $\Phi(x):=(x,T(x))$ 与 $\pi_T:=\Phi_\#\mu_0$（即 $X_0\sim\mu_0$ 时随机对 $(X_0,T(X_0))$ 的联合分布，质量集中在图像 $y=T(x)$ 上）。由于 $\mathrm{proj}_0\circ\Phi=\mathrm{Id}$、$\mathrm{proj}_1\circ\Phi=T$，有 $(\mathrm{proj}_0)_\#\pi_T=\mu_0$ 且 $(\mathrm{proj}_1)_\#\pi_T=T_\#\mu_0=\mu_1$，故 $\pi_T\in\Pi(\mu_0,\mu_1)$。

对代价函数 $c$ 应用积分代换 (2)，得

$$
\int_{\mathbb R^d\times\mathbb R^d}c(x,y)\,\mathrm d\pi_T(x,y)
=\int_{\mathbb R^d}c\bigl(\Phi(x)\bigr)\,\mathrm d\mu_0(x)
=\int_{\mathbb R^d}c\bigl(x,T(x)\bigr)\,\mathrm d\mu_0(x).
$$

每个可行的 Monge 映射都对应一个等代价的耦合，因此 (5) 是 (4) 的松弛，且可行集恒非空。

取 $c(x,y)=\|x-y\|^2$，定义二阶 Wasserstein 平方代价：

$$
W_2^2(\mu_0,\mu_1)
:=\inf_{\pi\in\Pi(\mu_0,\mu_1)}\ 
\mathbb E_{(X_0,X_1)\sim\pi}\bigl[\|X_1-X_0\|^2\bigr].
\tag{6}
$$

## 离散 OT：标准形 LP 与稀疏顶点

设 $\mu_0=\sum_{i=1}^n a_i\delta_{x_i}$、$\mu_1=\sum_{j=1}^m b_j\delta_{y_j}$，其中 $x_i$ 互异、$y_j$ 互异，$a_i>0$、$b_j>0$，$\sum_i a_i=\sum_j b_j=1$。任意耦合 $\pi\in\Pi(\mu_0,\mu_1)$ 支撑在 $\{x_i\}\times\{y_j\}$ 上，由矩阵 $\Gamma=[\gamma_{ij}]\in\mathbb R_{\ge0}^{n\times m}$（$\gamma_{ij}:=\pi(\{(x_i,y_j)\})$）唯一确定。记代价矩阵 $C_{ij}:=c(x_i,y_j)$，可行集为

$$
\Pi(a,b):=\bigl\{\Gamma\in\mathbb R^{n\times m}:\Gamma\mathbf 1=a,\ \Gamma^\top\mathbf 1=b,\ \Gamma\ge0\bigr\},
\tag{7}
$$

离散 Kantorovich 问题写成

$$
\min_{\Gamma\in\Pi(a,b)}\ 
\sum_{i=1}^n\sum_{j=1}^m C_{ij}\gamma_{ij}.
\tag{8}
$$

问题可以转化为线性规划问题。

## 动态视角：连续性方程与动能下界

静态 OT 只刻画起点与终点的对应关系；动态视角则把传输看作粒子在时间 $t\in[0,1]$ 内沿速度场 $v_t:\mathbb R^d\to\mathbb R^d$ 的连续运动：

$$
\frac{\mathrm d}{\mathrm dt}X_t=v_t(X_t),\qquad X_0\sim\mu_0.
\tag{9}
$$

记从初值 $x_0$ 出发在时刻 $t$ 到达的位置为流映射 $\Phi_t(x_0):=X_t$（满足 $\Phi_0=\mathrm{Id}$）。此时 $X_t$ 的分布为前推测度 $(\Phi_t)_\#\mu_0$；记其概率密度为 $\rho_t$，在 [[machine-learning/probability-evolution-equation]] 的 Fokker–Planck 方程中令扩散项 $G\equiv0$，即得 $\rho_t$ 满足的**连续性方程**：

$$
\partial_t\rho_t+\nabla\cdot(\rho_t v_t)=0,
\qquad
\rho_0=\mu_0,\quad \rho_1=\mu_1.
\tag{10}
$$

当终端满足边值条件 $(\Phi_1)_\#\mu_0=\mu_1$ 时，终点映射 $\Phi_1$ 是一个可行的 Monge 映射，按前文诱导可行耦合 $\pi:=(\mathrm{Id},\Phi_1)_\#\mu_0\in\Pi(\mu_0,\mu_1)$。

> [!proposition] 总动能的 $W_2^2$ 下界
>
> 设光滑速度场 $v_t$ 与密度 $\rho_t$ 满足 (9)–(10)，则该流在 $t\in[0,1]$ 上的总动能满足
>
> $$
> W_2^2(\mu_0,\mu_1)
> \le\int_0^1\mathbb E_{X_t\sim\rho_t}\bigl[\|v_t(X_t)\|^2\bigr]\,\mathrm dt.
> \tag{11}
> $$
>
> > [!note]- 证明
> > 沿轨迹 $X_t=\Phi_t(X_0)$ 有 $X_1-X_0=\int_0^1 v_t(X_t)\,\mathrm dt$。记 $v_t=(v_t^{(1)},\dots,v_t^{(d)})$，对每个分量 $k$ 在 $[0,1]$ 上应用 Cauchy–Schwarz 不等式 $\bigl(\int_0^1 v_t^{(k)}(X_t)\cdot 1\,\mathrm dt\bigr)^2\le\int_0^1\bigl(v_t^{(k)}(X_t)\bigr)^2\,\mathrm dt$，再对 $k=1,\dots,d$ 求和，得
> >
> > $$
> > \|X_1-X_0\|^2
> > =\sum_{k=1}^d\left(\int_0^1 v_t^{(k)}(X_t)\,\mathrm dt\right)^2
> > \le\int_0^1\|v_t(X_t)\|^2\,\mathrm dt.
> > \tag{12}
> > $$
> >
> > 两边对 $X_0\sim\mu_0$ 取期望并交换期望与时间积分（利用 $X_t\sim\rho_t$），得
> >
> > $$
> > \mathbb E\bigl[\|X_1-X_0\|^2\bigr]
> > \le\int_0^1\mathbb E_{X_t\sim\rho_t}\bigl[\|v_t(X_t)\|^2\bigr]\,\mathrm dt.
> > $$
> >
> > 由于 $(X_0,X_1)=(X_0,\Phi_1(X_0))\sim(\mathrm{Id},\Phi_1)_\#\mu_0\in\Pi(\mu_0,\mu_1)$，由 $W_2^2$ 的定义 (6)，左端不小于 $W_2^2(\mu_0,\mu_1)$，从而得 (11)。
