---
title: Score-Based Diffusion
tags:
  - 机器学习
  - 生成模型
  - 扩散模型
date: 2026-12-05
---

## 前置

- [[machine-learning/generative-model-introduction]]
- [[machine-learning/time-reversal-and-probability-flow]]

# Score-Based Diffusion

扩散模型通过逐步加噪和去噪学习数据分布。先把真实数据不断加入随机噪声，直到接近先验噪声（通常是高斯噪声）；再训练神经网络，学习如何逆转加噪，从噪声中恢复数据。推理时从纯噪声生成样本。

## 概率设置

设 $(\Omega,\mathcal{F},P_0)$ 为概率空间，其中 $\Omega=\mathbb{R}^d$，$
\mathcal{F}=\mathcal{B}(\mathbb{R}^d)$，$P_0$ 是 $\Omega$ 上的概率测度。原始数据 $\mathbf{x}_0\in\Omega$。扩散不断向 $\mathbf{x}_0$ 加入噪声，得到一族概率测度 $\{P_t:t\in[0,T]\}$（离散情形为 $\{P_t:t\in\{0,1,\ldots,T\}\}$）。$P_t$ 是 $t$ 时刻加噪后的数据的分布，$T$ 是最大时间，$P_0$ 是原始数据分布。设 $P_t$ 有密度 $p_t(\mathbf{x})$。

## 正向 SDE

扩散过程都可以用随机微分方程描述 [@song2020score]。正向加噪为

$$
\mathrm{d}\mathbf{x}
=\mathbf{f}(\mathbf{x},t)\,\mathrm{d}t
+\mathbf{G}(\mathbf{x},t)\,\mathrm{d}\mathbf{w}.
\tag{1}
$$

$\mathbf{f}:\mathbb{R}^d\times\mathbb{R}\to\mathbb{R}^d$ 是漂移系数，$\mathbf{G}:\mathbb{R}^d\times\mathbb{R}\to\mathbb{R}^{d\times d}$ 是扩散系数，$\mathrm{d}\mathbf{w}$ 是 $d$ 维标准布朗运动的增量。

## 逆向 SDE

逆向去噪为

$$
\begin{aligned}
\mathrm{d}\mathbf{x}
&=
\Big(
\mathbf{f}(\mathbf{x},t)
-\nabla\cdot[\mathbf{G}\mathbf{G}^\top]
-\mathbf{G}\mathbf{G}^\top\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
\Big)\mathrm{d}t
+\mathbf{G}(\mathbf{x},t)\,\mathrm{d}\mathbf{w}.
\end{aligned}
\tag{2}
$$

$\nabla\cdot$ 作用在方阵上是逐行散度，结果为向量。与正向 SDE 共享边际密度的证明见 [[machine-learning/time-reversal-and-probability-flow]]。

当 $\mathbf{G}(\mathbf{x},t)=g(t)\mathbf{I}$ 时，$\nabla\cdot[g(t)^2\mathbf{I}]=0$，逆向过程简化为

$$
\mathrm{d}\mathbf{x}
=\Big(
\mathbf{f}(\mathbf{x},t)
-g(t)^2\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
\Big)\mathrm{d}t
+g(t)\,\mathrm{d}\mathbf{w}.
\tag{3}
$$

## 条件分数

条件 $\mathbf{y}\in\mathbb{R}^k$ 下的逆向过程为

$$
\begin{aligned}
\mathrm{d}\mathbf{x}
&=
\Big(
\mathbf{f}
-\nabla\cdot[\mathbf{G}\mathbf{G}^\top]
-\mathbf{G}\mathbf{G}^\top\nabla_{\mathbf{x}}\log p_t(\mathbf{x}\mid\mathbf{y})
\Big)\mathrm{d}t
+\mathbf{G}\,\mathrm{d}\mathbf{w}\\
&=
\Big(
\mathbf{f}
-\nabla\cdot[\mathbf{G}\mathbf{G}^\top]
-\mathbf{G}\mathbf{G}^\top
\big(
\nabla_{\mathbf{x}}\log p_t(\mathbf{y}\mid\mathbf{x})
+\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
\big)
\Big)\mathrm{d}t
+\mathbf{G}\,\mathrm{d}\mathbf{w}.
\end{aligned}
\tag{4}
$$

$\nabla_{\mathbf{x}}\log p_t(\mathbf{y}\mid\mathbf{x})$ 是条件分数，$\nabla_{\mathbf{x}}\log p_t(\mathbf{x})$ 是无条件分数。前者可以由网络学习，也可以由先验直接给出。四种引导见 [[machine-learning/conditional-diffusion]]。

## 概率流 ODE

概率流 ODE 把带噪声的反向扩散换成没有随机项的常微分方程。轨迹由初值和时间确定，任意时刻的边际分布与原 SDE 一致。沿它积分时不必每步加噪声。扩散逆过程的 ODE 流为

$$
\mathrm{d}\mathbf{x}
=\Big(
\mathbf{f}(\mathbf{x},t)
-\frac12\nabla\cdot[\mathbf{G}\mathbf{G}^\top]
-\frac12\mathbf{G}\mathbf{G}^\top\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
\Big)\mathrm{d}t.
\tag{5}
$$

## 无条件训练

下文默认 $\mathbf{G}(\mathbf{x},t)=g(t)\mathbf{I}$，简写为 $g(t)$。

用 $s_\theta(\mathbf{x},t)$ 逼近无条件分数 $\nabla_{\mathbf{x}}\log p_t(\mathbf{x})$。训练目标是

$$
\mathbb{E}_{t\sim\mathcal{U}(0,T]}
\left[
\lambda(t)\,
\mathbb{E}_{\mathbf{x}\sim p_t}
\left\|
s_\theta(\mathbf{x},t)-\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
\right\|_2^2
\right].
\tag{6}
$$

$\lambda:[0,T]\to\mathbb{R}^+$ 给不同时刻不同权重。真实分数通常不能直接计算。去噪分数匹配 [@vincent2011connection] 用转移密度 $p_{0t}(\mathbf{x}\mid\mathbf{x}_0)$ 写成

$$
\mathbb{E}_{t\sim\mathcal{U}(0,T]}
\Big[
\lambda(t)\,
\mathbb{E}_{\mathbf{x}_0\sim p_0}
\mathbb{E}_{\mathbf{x}\sim p_{0t}}
\left\|
s_\theta(\mathbf{x},t)
-\nabla_{\mathbf{x}}\log p_{0t}(\mathbf{x}\mid\mathbf{x}_0)
\right\|_2^2
\Big].
\tag{7}
$$

梯度下降下，式 (6) 与式 (7) 只差一个与 $\theta$ 无关的常数，见 [[machine-learning/dsm]]。

## 采样

时间区间 $[0,T]$ 等分为 $t_0=0<t_1<\cdots<t_N=T$。逆向步长 $\Delta t=t_{i-1}-t_i=-T/N$。Euler–Maruyama 离散为

$$
\mathbf{x}_{t_{i-1}}
=\mathbf{x}_{t_i}
+\mathbf{f}(\mathbf{x}_{t_i},t_i)\,\Delta t
+\mathbf{G}(\mathbf{x}_{t_i},t_i)\,\Delta\mathbf{w},
\tag{8}
$$

其中 $\Delta\mathbf{w}\sim\mathcal{N}(\mathbf{0},|\Delta t|\mathbf{I})$。

训练：

1. 将 $[0,T]$ 等分为 $t_0=0<t_1<\cdots<t_N=T$。
2. 采样 $\mathbf{x}_0\sim P_0$。
3. 未收敛时：
   - 采样 $i\in\{1,\ldots,N\}$。
   - 由正向 SDE 得到 $\mathbf{x}_{t_i}$。
   - 损失为 $\left\|s_\theta(\mathbf{x}_{t_i},t_i)-\nabla_{\mathbf{x}}\log p_{0t}(\mathbf{x}\mid\mathbf{x}_0)\big|_{\mathbf{x}=\mathbf{x}_{t_i}}\right\|_2^2$。
   - 反向传播并更新参数。

采样：

1. 同样划分时间。
2. 从先验采样 $\mathbf{x}_{t_N}\sim\mathcal{N}(\mathbf{0},\mathbf{I})$。
3. 对 $i=N,N-1,\ldots,1$，用分数网络解逆向 SDE：

$$
\mathbf{x}_{t_{i-1}}
=\mathbf{x}_{t_i}
+\big(
\mathbf{f}(\mathbf{x}_{t_i},t_i)
-g(t_i)^2 s_\theta(\mathbf{x}_{t_i},t_i)
\big)\Delta t
+g(t_i)\,\Delta\mathbf{w},
$$

其中 $\Delta\mathbf{w}\sim\mathcal{N}(\mathbf{0},|\Delta t|\mathbf{I})$，$\Delta t=t_{i-1}-t_i$。

4. 返回 $\mathbf{x}_{t_0}$。
