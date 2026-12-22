---
title: 线性高斯扩散
tags:
  - 扩散模型
---

## 线性 SDE 的显式解

先看一维或逐坐标共享标量系数的线性 Itô SDE：

$$
\mathrm dX_t
=[\alpha(t)X_t+\gamma(t)]\,\mathrm dt
+[\beta(t)X_t+\delta(t)]\,\mathrm dW_t.
$$

定义随机基本解

$$
\Phi_{t,t_0}
:=
\exp\!\left(
\int_{t_0}^t
\left[\alpha(s)-\frac12\beta(s)^2\right]\mathrm ds
+\int_{t_0}^t\beta(s)\,\mathrm dW_s
\right).
$$

由 Itô 乘积公式，

$$
\begin{aligned}
X_t
=\Phi_{t,t_0}\Bigg[
X_{t_0}
&+\int_{t_0}^t
\Phi_{s,t_0}^{-1}
[\gamma(s)-\beta(s)\delta(s)]\,\mathrm ds\\
&+\int_{t_0}^t
\Phi_{s,t_0}^{-1}\delta(s)\,\mathrm dW_s
\Bigg].
\end{aligned}
$$

当 $\beta\equiv\gamma\equiv0$ 时，随机乘性项消失，过程成为扩散模型最常用的**加性线性高斯 SDE**。下文统一讨论

$$
\boxed{
\mathrm d\mathbf X_t
=f(t)\mathbf X_t\,\mathrm dt
+g(t)\,\mathrm d\mathbf W_t
}.
$$

## 从 SDE 到扰动核

$$
a_t
:=\exp\!\left(\int_0^tf(s)\,\mathrm ds\right),
\qquad
b_t^2
:=
a_t^2\int_0^t\frac{g(s)^2}{a_s^2}\,\mathrm ds.
$$

则

$$
\mathbf X_t
=a_t\mathbf X_0+b_t\boldsymbol\epsilon,
\qquad
\boldsymbol\epsilon\sim\mathcal N(\mathbf0,\mathbf I).
$$

变常数公式给出 $\mathbf X_t=a_t\mathbf X_0+a_t\int_0^t a_s^{-1}g(s)\,\mathrm d\mathbf W_s$。第二项是零均值高斯，方差系数即 $b_t^2$。

## 从扰动核到 SDE

> [!abstract] 扰动核对应的线性 SDE 系数
> 给定 $a_0=1$、$b_0=0$ 以及 $a_t>0$、$b_t\ge0$，希望
>
> $$
> p_{0t}(\mathbf x_t\mid\mathbf x_0)
> =\mathcal N(\mathbf x_t;a_t\mathbf x_0,b_t^2\mathbf I)
> $$
>
> 来自从 $\mathbf X_0$ 出发的某个加性线性 SDE。由 $a_t=\exp(\int_0^t f)$ 与 $b_t^2=a_t^2\int_0^t g^2/a_s^2\,\mathrm ds$ 求导，得到
>
> $$
> \boxed{
> f(t)=\frac{a_t'}{a_t}
> },
> \qquad
> \boxed{
> g(t)^2
> =(b_t^2)'
> -2\frac{a_t'}{a_t}b_t^2
> =a_t^2
> \left(\frac{b_t^2}{a_t^2}\right)'
> }.
> $$
>
> 指定 $p_t(\mathbf x_t\mid\mathbf x_0)$ 等价于指定线性 SDE 系数 $f(t)$ 与 $g(t)$。

## 完美遗忘与有限终点

若希望有限 $T$ 时精确满足

$$
\mathbf X_T\mid\mathbf X_0
\sim\mathcal N(\mathbf0,\sigma_{\mathrm{prior}}^2\mathbf I)
$$

且与 $\mathbf X_0$ 无关，就需要

$$
a_T=0,
\qquad
b_T^2=\sigma_{\mathrm{prior}}^2.
$$

> [!abstract] 有限终点的完美遗忘需要奇异收缩
> 由 $a_t=\exp(\int_0^t f(s)\,\mathrm ds)$，$a_T=0$ 等价于
>
> $$
> \int_0^T f(s)\,\mathrm ds=-\infty.
> $$
>
> 扩散系数
>
> $$
> g(t)^2=(b_t^2)'-2f(t)b_t^2.
> $$
>
> 当 $t\to T$ 且 $a_t\to0$ 时，$f(t)=a_t'/a_t\to-\infty$。为维持 $b_T^2=\sigma_{\mathrm{prior}}^2>0$，有 $g(t)^2\to\infty$。
>
> 有限 $T$ 内同时要求 $a_T=0$ 与 $b_T^2=\sigma_{\mathrm{prior}}^2>0$，必然导致积分等于 $-\infty$ 且 $g(t)\to\infty$。
>
> 有限 $T$ 只能近似完全忘记。VP-SDE / DDPM 中 $a_T=\sqrt{\bar\alpha_T}\approx0$，但严格不为零；实际取足够小的信号系数，而不是 $a_T=0$。

## 任意两时刻之间的逆向高斯核

设

$$
p(\mathbf x_t\mid\mathbf x_0)
=\mathcal N(\mathbf x_t;a_t\mathbf x_0,b_t^2\mathbf I)
$$

来自上述相容 Markov 过程。在 $0<t<s\le T$ 下，记

$$
a_{s\mid t}:=\frac{a_s}{a_t},
\qquad
b_{s\mid t}^2
:=b_s^2-a_{s\mid t}^2b_t^2.
$$

于是

$$
p(\mathbf x_s\mid\mathbf x_t)
=\mathcal N(
\mathbf x_s;
a_{s\mid t}\mathbf x_t,
b_{s\mid t}^2\mathbf I).
$$

> [!abstract] 任意两时刻之间的逆向高斯核
>
> $$
> \boxed{
> p(\mathbf x_t\mid\mathbf x_s,\mathbf x_0)
> =\mathcal N\!\left(
> \mathbf x_t;
> \boldsymbol\mu_{t\mid s},
> b_{t\mid s}^2\mathbf I
> \right)
> }
> $$
>
> 其中
>
> $$
> b_{t\mid s}^2
> =\frac{b_{s\mid t}^2b_t^2}{b_s^2},
> \qquad
> \boldsymbol\mu_{t\mid s}
> =
> \frac{a_{s\mid t}b_t^2}{b_s^2}\mathbf x_s
> +
> \frac{a_tb_{s\mid t}^2}{b_s^2}\mathbf x_0.
> $$
>
> > [!note]- 推导
> > 由马尔可夫性和贝叶斯公式，
> >
> > $$
> > p(\mathbf x_t\mid\mathbf x_s,\mathbf x_0)
> > \propto
> > p(\mathbf x_s\mid\mathbf x_t)
> > p(\mathbf x_t\mid\mathbf x_0).
> > $$
> >
> > 剔除与 $\mathbf x_t$ 无关的常数后，负二倍对数密度中的二次型为
> >
> > $$
> > \frac{\|\mathbf x_s-a_{s\mid t}\mathbf x_t\|^2}
> > {b_{s\mid t}^2}
> > +
> > \frac{\|\mathbf x_t-a_t\mathbf x_0\|^2}
> > {b_t^2}.
> > $$
> >
> > 精度矩阵和一次项分别为
> >
> > $$
> > \left(
> > \frac{a_{s\mid t}^2}{b_{s\mid t}^2}
> > +\frac1{b_t^2}
> > \right)\mathbf I
> > =
> > \frac{b_s^2}{b_{s\mid t}^2b_t^2}\mathbf I,
> > $$
> >
> > $$
> > \frac{a_{s\mid t}}{b_{s\mid t}^2}\mathbf x_s
> > +\frac{a_t}{b_t^2}\mathbf x_0.
> > $$
> >
> > 配方即得上述均值和方差。该结论不依赖 $a_t^2+b_t^2=1$；当 $s=t$ 时退化为 [[machine-learning/posterior-mean|后验均值]] 中的 Tweedie 公式。
