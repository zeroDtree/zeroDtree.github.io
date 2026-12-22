---
title: 扩散与流匹配
tags:
  - 机器学习
  - 生成模型
  - 流匹配
  - 扩散模型
date: 2026-12-05
---

## 前置

- [[machine-learning/flow-matching]]
- [[machine-learning/score-based-diffusion]]
- [[machine-learning/posterior-mean|后验均值]]

# 扩散与流匹配

扩散时刻 $t=0$ 为干净数据、$t=T$ 为先验噪声；流匹配时刻 $t=0$ 为先验、$t=1$ 为数据。扩散时刻 $t$ 对应流匹配时刻 $1-t$。

## 从扩散到流匹配

线性 SDE 的前向过程可重参数化为

$$
\mathbf{x}_t
=a_t\mathbf{x}_0+b_t\boldsymbol{\epsilon},
\qquad
\boldsymbol{\epsilon}\sim\mathcal{N}(\mathbf{0},\mathbf{I}).
\tag{1}
$$

流匹配的 $0$ 时刻对应先验高斯、$1$ 时刻对应目标分布，因而对应扩散的逆过程。条件连续归一化流为

$$
\phi_t(\mathbf{x}\mid\mathbf{x}_1)
=a_{1-t}\mathbf{x}_1+b_{1-t}\mathbf{x}.
\tag{2}
$$

这里的 $t$ 是流匹配时间。对照 $\psi_t(\mathbf{x}\mid\mathbf{x}_1)=\mu_t(\mathbf{x}_1)+\sigma_t(\mathbf{x}_1)\mathbf{x}$，条件向量场为

$$
\mathbf{v}_t(\mathbf{x}\mid\mathbf{x}_1)
=\frac{\mathrm{d}a_{1-t}}{\mathrm{d}t}\mathbf{x}_1
+\frac{\mathrm{d}b_{1-t}}{\mathrm{d}t}
\frac{\mathbf{x}-a_{1-t}\mathbf{x}_1}{b_{1-t}}.
\tag{3}
$$

训练收敛且无近似误差时，该连续归一化流诱导的分布族与原扩散反向 SDE 诱导的分布族一致，向量场与 [[machine-learning/time-reversal-and-probability-flow]] 的概率流 ODE

$$
\mathrm{d}\mathbf{x}
=\left(
\mathbf{f}(\mathbf{x},t)
-\frac12 g^2(t)\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
\right)\mathrm{d}t
\tag{4}
$$

一致，也与 Lipman 等人构造的向量场一致。对 VE-SDE，

$$
\mathbf{u}_t(\mathbf{x}\mid\mathbf{x}_1)
=-\frac{\sigma'_{1-t}}{\sigma_{1-t}}
(\mathbf{x}-\mathbf{x}_1).
\tag{5}
$$

## 从流匹配到扩散

扩散的 $0$ 时刻对应真实数据、$1$ 时刻对应先验噪声。设前向过程为线性高斯

$$
\mathbf{x}_t
=a_t\mathbf{x}_0+b_t\boldsymbol{\epsilon},
\qquad
\boldsymbol{\epsilon}\sim\mathcal{N}(\mathbf{0},\mathbf{I}),
\tag{6}
$$

对应 SDE $\mathrm{d}\mathbf{x}=f(t)\mathbf{x}\,\mathrm{d}t+g(t)\,\mathrm{d}\mathbf{w}$。[[machine-learning/time-reversal-and-probability-flow]] 的逆向概率流 ODE 为

$$
\mathrm{d}\mathbf{x}
=\bigl(
f(t)\mathbf{x}
-\tfrac12 g^2(t)\nabla\log p_t(\mathbf{x})
\bigr)\mathrm{d}t.
\tag{7}
$$

由 [[machine-learning/linear-gaussian-diffusion]]，$f(t)a_t=a_t'$，故 $f(t)=a_t'/a_t$。又

$$
a_t^2\int_0^t\frac{g(s)^2}{a_s^2}\,\mathrm{d}s
=b_t^2,
$$

因而

$$
\begin{aligned}
g^2(t)
&=
a_t^2\left(\frac{b_t^2}{a_t^2}\right)'
=
a_t^2
\frac{2b_t b_t'a_t^2-2a_t a_t'b_t^2}{a_t^4}
=
2b_t
\left(
b_t'-b_t\frac{a_t'}{a_t}
\right).
\end{aligned}
\tag{8}
$$

于是

$$
\mathrm{d}\mathbf{x}
=
\left(
\frac{a_t'}{a_t}\mathbf{x}
-b_t
\left(
b_t'-b_t\frac{a_t'}{a_t}
\right)
\nabla\log p_t(\mathbf{x})
\right)\mathrm{d}t.
\tag{9}
$$

流匹配的 $0$ 时刻是标准高斯、$1$ 时刻是真实数据。设条件归一化流为

$$
\phi(\mathbf{x}\mid\mathbf{x}_1)
=a_t\mathbf{x}_1+b_t\boldsymbol{\epsilon}.
\tag{10}
$$

存在一个扩散过程与它有相同的概率流：以扩散时间 $t$ 写

$$
\mathbf{x}_t
=a_{1-t}\mathbf{x}_0+b_{1-t}\boldsymbol{\epsilon},
\tag{11}
$$

对应的概率流为

$$
\mathbf{v}_{1-t}(\mathbf{x})
=
\frac{a'_{1-t}}{a_{1-t}}\mathbf{x}
-b_{1-t}
\left(
b'_{1-t}
-b_{1-t}\frac{a'_{1-t}}{a_{1-t}}
\right)
\nabla\log p_t(\mathbf{x}).
\tag{12}
$$

最优传输流匹配取 $a_t=t$、$b_t=1-t$，因而 $a_{1-t}=b_t$、$b_{1-t}=a_t$，

$$
\mathrm{d}\mathbf{x}
=
\left(
\frac{b_t'}{b_t}\mathbf{x}
-a_t
\left(
a_t'-a_t\frac{b_t'}{b_t}
\right)
\nabla\log p_t(\mathbf{x})
\right)\mathrm{d}t.
\tag{13}
$$

由式 (12) 移项，扩散时刻 $t$ 的分数场为

$$
\nabla\log p_t(\mathbf{x})
=
\frac{
a_{1-t}\mathbf{v}_{1-t}(\mathbf{x})
-a'_{1-t}\mathbf{x}
}{
-b_{1-t}
\bigl(
b'_{1-t}a_{1-t}
-b_{1-t}a'_{1-t}
\bigr)
}.
\tag{14}
$$

流匹配的 $t$ 时刻对应扩散的 $1-t$ 时刻，故流匹配时刻的分数场为

$$
\nabla\log p_t(\mathbf{x})
=
\frac{
a_t\mathbf{v}_t(\mathbf{x})
-a_t'\mathbf{x}
}{
-b_t
\bigl(
b_t'a_t-b_t a_t'
\bigr)
}.
\tag{15}
$$

扩散过程 $\mathbf{x}_t=a_{1-t}\mathbf{x}_0+b_{1-t}\boldsymbol{\epsilon}$ 的后验均值（[[machine-learning/posterior-mean|后验均值]]）为

$$
\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}_t]
=
\frac{b_{1-t}^2}{a_{1-t}}
\nabla\log p_t(\mathbf{x}_t)
+\frac{1}{a_{1-t}}\mathbf{x}_t.
\tag{16}
$$

因此流匹配时刻的后验均值为

$$
\begin{aligned}
\mathbb{E}[\mathbf{x}_1\mid\mathbf{x}_t]
&=
\frac{b_t^2}{a_t}
\nabla\log p_t(\mathbf{x}_t)
+\frac{1}{a_t}\mathbf{x}_t\\
&=
\frac{
b_t
\bigl(
a_t\mathbf{v}_t(\mathbf{x}_t)-a_t'\mathbf{x}_t
\bigr)
}{
-a_t
\bigl(
b_t'a_t-b_t a_t'
\bigr)
}
+\frac{1}{a_t}\mathbf{x}_t.
\end{aligned}
\tag{17}
$$

最优传输流匹配 $a_t=t$、$b_t=1-t$ 时，

$$
\begin{aligned}
\mathbb{E}[\mathbf{x}_1\mid\mathbf{x}_t]
&=
\frac{1-t}{t}
\bigl(
t\mathbf{v}_t(\mathbf{x}_t)-\mathbf{x}_t
\bigr)
+\frac{1}{t}\mathbf{x}_t\\
&=
\mathbf{x}_t+(1-t)\mathbf{v}_t(\mathbf{x}_t).
\end{aligned}
\tag{18}
$$
