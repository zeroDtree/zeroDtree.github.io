---
title: 玻尔兹曼分布与高斯分布
tags:
  - 统计物理
  - 概率论
  - 机器学习
date: 2026-12-08
---

## 玻尔兹曼分布

设状态空间为 $\Omega$，其上给定参考测度 $\mu$，状态 $x \in \Omega$ 对应的能量为 $E(x)$。在温度 $T > 0$ 下，若归一化常数有限（$Z < \infty$），系统的热平衡分布为

$$
\mathrm{d}P(x) = \frac{1}{Z} e^{-\beta E(x)}\,\mathrm{d}\mu(x),
\qquad
Z = \int_\Omega e^{-\beta E(x)}\,\mathrm{d}\mu(x),
\qquad
\beta = \frac{1}{k_{\mathrm{B}}T}.
\tag{1}
$$

其中 $e^{-\beta E(x)}$ 称为**玻尔兹曼因子**，$Z$ 称为**配分函数**，$\beta$ 为逆温度，$k_{\mathrm{B}}$ 为玻尔兹曼常数。直观上，能量越低的状态权重越大；温度 $T$ 越低（$\beta$ 越大），概率质量越向能量极小处集中；温度 $T$ 越高（$\beta \to 0$），不同能态的权重差距被抹平，分布越趋于平坦。

参考测度 $\mu$ 的选取决定了分布的具体形式：

- $\mu$ 取**计数测度**时，积分退化为求和，得到离散分布 $P_n = e^{-\beta E_n}/Z$；
- $\mu$ 取 $\mathbb{R}^N$ 上的**勒贝格测度**时，得到状态 $\mathbf{z} \in \mathbb{R}^N$ 的概率密度 $p(\mathbf{z}) = e^{-\beta E(\mathbf{z})}/Z$。

## 二次能量给出高斯

取 $\Omega = \mathbb{R}^N$ 及勒贝格测度，并设能量为对称正定二次型：

$$
E(\mathbf{z}) = \frac{1}{2}\mathbf{z}^\top \Lambda \mathbf{z},
\qquad
\Lambda^\top = \Lambda \succ 0.
\tag{2}
$$

代入 (1)，玻尔兹曼分布的密度为

$$
p(\mathbf{z}) = \frac{1}{Z}\exp\!\left(-\frac{\beta}{2}\mathbf{z}^\top \Lambda \mathbf{z}\right).
\tag{3}
$$

由 [[machine-learning/gaussian-distribution#二次型与高斯分布的统计特征|二次型与高斯分布的对应关系]]（取 $\mathbf{A} = \beta\Lambda$、$\mathbf{b} = \mathbf{0}$），这正是零均值多元高斯分布 $\mathcal{N}(\mathbf{0}, \Sigma)$，其精度矩阵为 $\Sigma^{-1} = \beta\Lambda$，协方差矩阵与配分函数分别为

$$
\Sigma = (\beta\Lambda)^{-1} = k_{\mathrm{B}}T\,\Lambda^{-1},
\qquad
Z = \left(\frac{2\pi}{\beta}\right)^{N/2} (\det\Lambda)^{-1/2}.
\tag{4}
$$

> [!note]- 推导：正交对角化与配分函数
> 由于 $\Lambda$ 对称正定，存在正交矩阵 $Q$（$Q^\top Q = I_N$）将其对角化：
>
> $$
> \Lambda = Q \operatorname{diag}(\lambda_1, \dots, \lambda_N) Q^\top,
> \qquad
> \lambda_i > 0.
> $$
>
> 作正交坐标变换 $\tilde{\mathbf{z}} = Q^\top \mathbf{z}$。因 $|\det Q| = 1$，勒贝格测度保持不变（$\mathrm{d}\mathbf{z} = \mathrm{d}\tilde{\mathbf{z}}$），能量化为各坐标的平方和：
>
> $$
> E(\mathbf{z}) = \frac{1}{2}\sum_{i=1}^N \lambda_i \tilde{z}_i^2.
> $$
>
> 玻尔兹曼因子随之分解为 $N$ 个一维高斯核的乘积：
>
> $$
> \exp\!\left(-\frac{\beta}{2}\mathbf{z}^\top \Lambda \mathbf{z}\right)
> = \prod_{i=1}^N \exp\!\left(-\frac{\beta\lambda_i}{2}\tilde{z}_i^2\right).
> $$
>
> 因此在对角化坐标下，各分量 $\tilde{z}_i$ 相互独立，且分别服从一维高斯分布：
>
> $$
> \tilde{z}_i \sim \mathcal{N}\!\left(0,\; \frac{1}{\beta\lambda_i}\right).
> \tag{5}
> $$
>
> 利用高斯积分 $\int_{-\infty}^{\infty} e^{-\frac{1}{2}a u^2}\,\mathrm{d}u = \sqrt{2\pi/a}$（$a > 0$），可得配分函数
>
> $$
> Z
> = \int_{\mathbb{R}^N} \prod_{i=1}^N \exp\!\left(-\frac{\beta\lambda_i}{2}\tilde{z}_i^2\right)\,\mathrm{d}\tilde{\mathbf{z}}
> = \prod_{i=1}^N \sqrt{\frac{2\pi}{\beta\lambda_i}}
> = \left(\frac{2\pi}{\beta}\right)^{N/2} (\det\Lambda)^{-1/2}.
> $$
>
> 代回 (3) 并对照多元高斯密度 $\mathcal{N}(\mathbf{z}; \mathbf{0}, \Sigma) = (2\pi)^{-N/2}(\det\Sigma)^{-1/2}\exp\!\left(-\frac{1}{2}\mathbf{z}^\top \Sigma^{-1}\mathbf{z}\right)$，即得 $\Sigma = (\beta\Lambda)^{-1} = k_{\mathrm{B}}T\,\Lambda^{-1}$。

## 均分定理

> [!proposition] 能量均分定理
> 对正定二次能量 $E(\mathbf{z}) = \frac{1}{2}\mathbf{z}^\top \Lambda \mathbf{z}$（$\mathbf{z} \in \mathbb{R}^N$），系统在温度 $T$ 下的平均能量为
>
> $$
> \langle E\rangle = \frac{N}{2} k_{\mathrm{B}}T.
> \tag{6}
> $$
>
> 即每个二次自由度平均分得 $\frac{1}{2}k_{\mathrm{B}}T$ 的能量，且结果与各模态的特征值 $\lambda_i$ 无关。
>
> > [!note]- 推导
> > 在上一节的对角化坐标 $\tilde{\mathbf{z}} = Q^\top \mathbf{z}$ 下，由 (5) 知 $\tilde{z}_i \sim \mathcal{N}\bigl(0, (\beta\lambda_i)^{-1}\bigr)$，故各独立分量的二阶矩为
> >
> > $$
> > \langle \tilde{z}_i^2\rangle = \frac{1}{\beta\lambda_i} = \frac{k_{\mathrm{B}}T}{\lambda_i}.
> > $$
> >
> > 于是平均能量为
> >
> > $$
> > \langle E\rangle
> > = \frac{1}{2}\sum_{i=1}^N \lambda_i \langle \tilde{z}_i^2\rangle
> > = \frac{1}{2}\sum_{i=1}^N \lambda_i \cdot \frac{k_{\mathrm{B}}T}{\lambda_i}
> > = \frac{N}{2}k_{\mathrm{B}}T.
> > $$

## 附：softmax 与能量模型

**softmax** 正是 (1) 在计数测度下的离散玻尔兹曼分布：令能量为负得分 $E_n = -s_n$，并取无量纲温度（即 $k_{\mathrm{B}} = 1$，$\beta = 1/T$），即得

$$
P_n = \frac{e^{s_n / T}}{\sum_m e^{s_m / T}} = \frac{e^{-\beta E_n}}{Z}.
\tag{7}
$$

其中温度 $T$ 直接调控分布的尖锐程度：$T \to 0^+$ 时概率质量集中到最大得分项（唯一极大时退化为 $\arg\max$）；$T \to \infty$ 时趋于均匀分布。

**能量模型**（Energy-Based Models，见 [[machine-learning/generative-model-introduction]]）将高维分布直接参数化为 $p_\theta(\mathbf{x}) = e^{-E_\theta(\mathbf{x})} / Z_\theta$，其训练困难在于高维配分函数 $Z_\theta = \int e^{-E_\theta(\mathbf{x})}\,\mathrm{d}\mathbf{x}$ 通常难以计算。注意到对数密度关于数据 $\mathbf{x}$ 的梯度（score）满足

$$
\nabla_{\mathbf{x}}\log p_\theta(\mathbf{x})
= \nabla_{\mathbf{x}}\bigl(-E_\theta(\mathbf{x}) - \log Z_\theta\bigr)
= -\nabla_{\mathbf{x}} E_\theta(\mathbf{x}),
\tag{8}
$$

由于 $Z_\theta$ 与 $\mathbf{x}$ 无关，求导后自然消去。基于分数的扩散模型（见 [[machine-learning/score-based-diffusion]]）正是利用这一性质，直接学习 $\nabla_{\mathbf{x}}\log p_t(\mathbf{x})$，从而绕开了配分函数的计算。
