---
title: 概率演化方程
tags:
  - 随机过程
  - 马尔可夫过程
  - 扩散模型
---

## Kolmogorov 主方程

流入 $\mathbf x$ 的概率率减去从 $\mathbf x$ 流出的概率率，得到 **Kolmogorov 主方程**

$$
\partial_t p(\mathbf x,t)
=\int_{\mathbb R^d}
\left[
W(\mathbf x\mid\mathbf x',t)p(\mathbf x',t)
-W(\mathbf x'\mid\mathbf x,t)p(\mathbf x,t)
\right]\mathrm d\mathbf x'.
$$

第一项表示从 $\mathbf x'$ 跃迁到 $\mathbf x$ 对 $p(\mathbf x,t)$ 产生的流入率；第二项表示从 $\mathbf x$ 跃迁到 $\mathbf x'$ 的流出率。二者之差是这对跃迁对 $p(\mathbf x,t)$ 的净贡献；对所有 $\mathbf x'$ 积分后得到 $\mathbf x$ 点概率密度的总变化率。

## Kramers--Moyal 展开

令

$$
\mathbf z:=\mathbf x-\mathbf x'
$$

并定义转移速率函数

$$
w(\mathbf x;\mathbf z,t)
:=W(\mathbf x+\mathbf z\mid\mathbf x,t).
$$

它表示过程从 $\mathbf x$ 出发、跳跃 $\mathbf z$ 到达 $\mathbf x+\mathbf z$ 的速率。

> [!abstract] Kramers--Moyal 展开
> 定义 $n$ 阶 Kramers--Moyal 矩系数
>
> $$
> \mathbf D^{(n)}(\mathbf x,t)
> :=\frac1{n!}
> \int_{\mathbb R^d}\mathbf z^{\otimes n}
> w(\mathbf x;\mathbf z,t)\,\mathrm d\mathbf z.
> $$
>
> 若下述 Taylor 展开及求和、积分与微分的交换合法，则
>
> $$
> \boxed{
> \partial_t p(\mathbf x,t)
> =\sum_{n=1}^{\infty}(-1)^n\nabla^n:
> \left[\mathbf D^{(n)}(\mathbf x,t)p(\mathbf x,t)\right].
> }
> $$
>
> > [!note]- 推导
> > 由 $\mathbf x'=\mathbf x-\mathbf z$，
> >
> > $$
> > \begin{aligned}
> > W(\mathbf x\mid\mathbf x',t)
> > &=W(\mathbf x\mid\mathbf x-\mathbf z,t)
> > =w(\mathbf x-\mathbf z;\mathbf z,t),\\
> > W(\mathbf x'\mid\mathbf x,t)
> > &=W(\mathbf x-\mathbf z\mid\mathbf x,t)
> > =w(\mathbf x;-\mathbf z,t).
> > \end{aligned}
> > $$
> >
> > 因此主方程可以写成
> >
> > $$
> > \begin{aligned}
> > \partial_t p(\mathbf x,t)
> > &=\int
> > \left[
> > w(\mathbf x-\mathbf z;\mathbf z,t)
> > p(\mathbf x-\mathbf z,t)
> > -w(\mathbf x;-\mathbf z,t)p(\mathbf x,t)
> > \right]\mathrm d\mathbf z.
> > \end{aligned}
> > $$
> >
> > 在第二项中作变量替换 $\mathbf z\mapsto-\mathbf z$：
> >
> > $$
> > \int w(\mathbf x;-\mathbf z,t)p(\mathbf x,t)\,\mathrm d\mathbf z
> > =\int w(\mathbf x;\mathbf z,t)p(\mathbf x,t)\,\mathrm d\mathbf z.
> > $$
> >
> > 于是
> >
> > $$
> > \begin{aligned}
> > \partial_t p(\mathbf x,t)
> > ={}&\int w(\mathbf x-\mathbf z;\mathbf z,t)
> > p(\mathbf x-\mathbf z,t)\,\mathrm d\mathbf z\\
> > &-\int w(\mathbf x;\mathbf z,t)p(\mathbf x,t)\,\mathrm d\mathbf z.
> > \end{aligned}
> > $$
> >
> > 记
> >
> > $$
> > \phi(\mathbf x,t;\mathbf z)
> > :=w(\mathbf x;\mathbf z,t)p(\mathbf x,t).
> > $$
> >
> > 对固定 $\mathbf z$，若 $\phi$ 关于 $\mathbf x$ 足够光滑，则在 $\mathbf x$ 处作多元 Taylor 展开：
> >
> > $$
> > \begin{aligned}
> > \phi(\mathbf x-\mathbf z,t;\mathbf z)
> > &=\sum_{n=0}^{\infty}
> > \frac1{n!}(-\mathbf z\cdot\nabla)^n
> > \phi(\mathbf x,t;\mathbf z)\\
> > &=\sum_{n=0}^{\infty}
> > \frac{(-1)^n}{n!}
> > (\mathbf z\cdot\nabla)^n
> > \left[w(\mathbf x;\mathbf z,t)p(\mathbf x,t)\right].
> > \end{aligned}
> > $$
> >
> > 采用张量记号
> >
> > $$
> > (\mathbf z\cdot\nabla)^n
> > :=\mathbf z^{\otimes n}:\nabla^n,
> > $$
> >
> > 其中 $\mathbf z^{\otimes n}$ 是 $n$ 阶张量积，$\nabla^n$ 是 $n$ 阶微分算子张量，冒号表示所有指标的全收缩。
> >
> > 若可交换求和、积分与微分，代回主方程可得
> >
> > $$
> > \begin{aligned}
> > \partial_t p(\mathbf x,t)
> > ={}&\sum_{n=0}^{\infty}\frac{(-1)^n}{n!}\nabla^n:
> > \left[
> > \left(\int \mathbf z^{\otimes n}
> > w(\mathbf x;\mathbf z,t)\,\mathrm d\mathbf z\right)
> > p(\mathbf x,t)
> > \right]\\
> > &-\int w(\mathbf x;\mathbf z,t)p(\mathbf x,t)\,\mathrm d\mathbf z.
> > \end{aligned}
> > $$
> >
> > $n=0$ 项正好是
> >
> > $$
> > \int w(\mathbf x;\mathbf z,t)p(\mathbf x,t)\,\mathrm d\mathbf z,
> > $$
> >
> > 与流出项抵消。因此
> >
> > $$
> > \partial_t p(\mathbf x,t)
> > =\sum_{n=1}^{\infty}\frac{(-1)^n}{n!}\nabla^n:
> > \left[
> > \left(\int\mathbf z^{\otimes n}
> > w(\mathbf x;\mathbf z,t)\,\mathrm d\mathbf z\right)
> > p(\mathbf x,t)
> > \right].
> > $$
> >
> > 代入 $\mathbf D^{(n)}$ 的定义即得结论。

## 局部条件矩

> [!caution] 存疑，未证明，先接受用着
> 该系数与条件增量矩的瞬时极限等价：
>
> $$
> \mathbf D^{(n)}(\mathbf x,t)
> =\frac1{n!}\lim_{\Delta t\to 0}\frac1{\Delta t}
> \mathbb E\!\left[
> (\Delta\mathbf x)^{\otimes n}\mid \mathbf x(t)=\mathbf x
> \right].
> $$

## Fokker--Planck 方程

若 $n\ge3$ 的 Kramers--Moyal 项为零，只保留前两阶，便得到 **Fokker--Planck 方程**

$$
\boxed{
\partial_t p(\mathbf x,t)
=-\nabla\cdot
\left[\mathbf D^{(1)}(\mathbf x,t)p(\mathbf x,t)\right]
+\nabla\nabla:
\left[\mathbf D^{(2)}(\mathbf x,t)p(\mathbf x,t)\right].
}
$$

## Itô SDE 与 Fokker--Planck 系数

考虑 $d$ 维 Itô 随机微分方程

$$
\mathrm d\mathbf X_t
=\mathbf f(\mathbf X_t,t)\,\mathrm dt
+\mathbf G(\mathbf X_t,t)\,\mathrm d\mathbf W_t,
$$

其中 $\mathbf W_t$ 是 $m$ 维标准布朗运动，$\mathbf G$ 是 $d\times m$ 矩阵。令

$$
\mathbf a(\mathbf x,t)
:=\mathbf G(\mathbf x,t)\mathbf G(\mathbf x,t)^\top.
$$

> [!abstract] Itô SDE 的 Kramers--Moyal 系数与 Fokker--Planck 方程
> 二阶矩取
>
> $$
> \mathbf D^{(2)}
> =\frac12\lim_{\Delta t\to 0}\frac1{\Delta t}
> \mathbb E\!\left[
> (\Delta\mathbf x)(\Delta\mathbf x)^\top
> \right].
> $$
>
> 代入 Itô 增量并取极限，得到 $\mathbf D^{(2)}=\frac12\mathbf G\mathbf G^\top$。因此
>
> $$
> \boxed{
> \partial_t p
> =-\nabla\cdot(\mathbf f p)
> +\frac12\nabla\nabla:
> \left[(\mathbf G\mathbf G^\top)p\right].
> }
> $$
>
> > [!note]- 推导
> > 在短时间 $h$ 内，
> >
> > $$
> > \Delta\mathbf X
> > \approx\mathbf f\,h+\mathbf G\,\Delta\mathbf W,
> > \qquad
> > \Delta\mathbf W\sim\mathcal N(0,hI_m),
> > $$
> >
> > 其中系数在 $(\mathbf x,t)$ 处取值。第一局部矩给出
> >
> > $$
> > \mathbf D^{(1)}(\mathbf x,t)
> > =\lim_{h\downarrow0}\frac1h
> > \mathbb E[\Delta\mathbf X\mid X_t=\mathbf x]
> > =\mathbf f(\mathbf x,t).
> > $$
> >
> > 对第二局部矩，
> >
> > $$
> > \mathbf D^{(2)}
> > =\frac12\lim_{h\downarrow0}\frac1h
> > \mathbb E[
> > \Delta\mathbf X(\Delta\mathbf X)^\top
> > \mid X_t=\mathbf x].
> > $$
> >
> > 展开外积：
> >
> > $$
> > \begin{aligned}
> > \Delta\mathbf X(\Delta\mathbf X)^\top
> > ={}&\mathbf f\mathbf f^\top h^2
> > +\mathbf f(\Delta\mathbf W)^\top\mathbf G^\top h\\
> > &+\mathbf G\Delta\mathbf W\,\mathbf f^\top h
> > +\mathbf G(\Delta\mathbf W\Delta\mathbf W^\top)\mathbf G^\top.
> > \end{aligned}
> > $$
> >
> > 利用
> >
> > $$
> > \mathbb E[\Delta\mathbf W]=0,
> > \qquad
> > \mathbb E[\Delta\mathbf W\Delta\mathbf W^\top]=hI_m,
> > $$
> >
> > 得到
> >
> > $$
> > \mathbb E[
> > \Delta\mathbf X(\Delta\mathbf X)^\top
> > \mid X_t=\mathbf x]
> > =\mathbf f\mathbf f^\top h^2
> > +\mathbf G\mathbf G^\top h+o(h).
> > $$
> >
> > 因而
> >
> > $$
> > \begin{aligned}
> > \mathbf D^{(2)}
> > &=\frac12\lim_{h\downarrow0}
> > \left[\mathbf f\mathbf f^\top h
> > +\mathbf G\mathbf G^\top+o(1)\right]\\
> > &=\frac12\mathbf G\mathbf G^\top
> > =\frac12\mathbf a.
> > \end{aligned}
> > $$
> >
> > 代入二阶 Fokker--Planck 方程即得结论。
