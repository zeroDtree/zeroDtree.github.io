---
title: 高斯分布
tags:
  - 概率
---

## One-dimensional Gaussian Distribution

$$
p(x) = \mathcal{N}(\mu, \sigma^2) = \frac{1}{\sigma\sqrt{2\pi}}\,
\exp\!\left(-\frac{(x-\mu)^{2}}{2\sigma^{2}}\right),x\in \mathbb{R}, \mu\in \mathbb{R}, \sigma>0
$$

## Multi-dimensional Gaussian Distribution

A random vector is said to be k-variate normally distributed if every linear combination of its k components has a univariate normal distribution.

#### 多维高斯分布的概率密度函数(在能写出概率密度的情况下)

$$
\begin{gathered}
p(\mathbf{x}) = \mathcal{N}(\mathbf{x};\mu, \mathbf{\Sigma}) = \frac{1}{(2\pi)^{d/2}|\mathbf{\Sigma}|^{1/2}}\exp\left(-\frac{1}{2}(\mathbf{x}-\mu)^T\mathbf{\Sigma}^{-1}(\mathbf{x}-\mu)\right)\\
\mathbf{x}\in \mathbb{R}^d, \mu\in \mathbb{R}^d, \mathbf{\Sigma}\in \mathbb{R}^{d \times d}
\end{gathered}
$$

特殊情况 $\Sigma=\sigma^2 I$时，

$$
p(\mathbf{x}) = \mathcal{N}(\mathbf{x};\mu, \sigma^2 I) = \frac{1}{(2\pi)^{d/2}\sigma^d}\exp\left(-\frac{1}{2\sigma^2}\|\mathbf{x}-\mu\|^2\right)
$$

## KL Divergence between two Gaussian Distributions

$$
p_1(\mathbf{x}) = \mathcal{N}(\mathbf{x};\mu_1, \mathbf{\Sigma}_1), p_2(\mathbf{x}) = \mathcal{N}(\mathbf{x};\mu_2, \mathbf{\Sigma}_2), \mathbf{x}\in \mathbb{R}^d
$$

$$
D_{KL}(p_1||p_2) = \frac{1}{2} \left( \log \frac{|\Sigma_2|}{|\Sigma_1|} + \text{Tr}(\Sigma_2^{-1}\Sigma_1) + (\mu_2 - \mu_1)^T\Sigma_2^{-1}(\mu_2 - \mu_1) - d \right)
$$

## Derivative of Gaussian Distribution

Assume $\mathbf{\Sigma}\in \mathbb{R}^{d\times d}$ is an symmetric positive definite matrix, then

$$
\mathcal{N}(\mathbf{x}; \mathbf{\mu}, \mathbf{\Sigma}) = \frac{1}{\sqrt{(2\pi)^d|\mathbf{\Sigma}|}} \exp\left(-\frac{1}{2} (\mathbf{x} - \mathbf{\mu})^T \mathbf{\Sigma}^{-1} (\mathbf{x} - \mathbf{\mu})\right)
$$

If $\mathbf{\Sigma} = \sigma^2 \mathbf{I}$, then

$$
\begin{align*}
\nabla_{x} \ln \mathcal{N}(x; \mu, \sigma^2) &= \nabla_{x} -\frac{1}{2\sigma^2} (\mathbf{x} - \mathbf{\mu})^T (\mathbf{x} - \mathbf{\mu})\\
&= -\frac{1}{\sigma^2} (\mathbf{x} - \mathbf{\mu})
\end{align*}
$$

## 二次型与高斯分布的统计特征

> [!lemma] 二次型与高斯分布的统计特征
> 若 $D$ 维随机变量 $\mathbf{x}$ 的概率密度指数项可写为关于 $\mathbf{x}$ 的标准二次型
>
> $$
> p(\mathbf{x}) \propto \exp\!\left(-\frac{1}{2}\!\left[\mathbf{x}^\top\mathbf{A}\mathbf{x} - 2\mathbf{b}^\top\mathbf{x} + c\right]\right),
> $$
>
> 其中 $\mathbf{A}$ 为对称正定矩阵，$c$ 为与 $\mathbf{x}$ 无关的常数，则 $\mathbf{x} \sim \mathcal{N}(\mathbf{x}; \boldsymbol{\mu}, \boldsymbol{\Sigma})$，且其协方差矩阵与均值满足
>
> $$
> \boldsymbol{\Sigma} = \mathbf{A}^{-1},
> \qquad
> \boldsymbol{\mu} = \mathbf{A}^{-1}\mathbf{b}.
> $$
>
> > [!note]- 证明
> > $D$ 维多元高斯分布 $\mathcal{N}(\mathbf{x}; \boldsymbol{\mu}, \boldsymbol{\Sigma})$ 的概率密度满足
> >
> > $$
> > p(\mathbf{x}) \propto \exp\!\left(-\frac{1}{2}(\mathbf{x} - \boldsymbol{\mu})^\top\boldsymbol{\Sigma}^{-1}(\mathbf{x} - \boldsymbol{\mu})\right).
> > $$
> >
> > 将指数中的二次型展开：
> >
> > $$
> > \begin{aligned}
> > -\frac{1}{2}(\mathbf{x} - \boldsymbol{\mu})^\top\boldsymbol{\Sigma}^{-1}(\mathbf{x} - \boldsymbol{\mu})
> > &= -\frac{1}{2}\!\left[
> > \mathbf{x}^\top\boldsymbol{\Sigma}^{-1}\mathbf{x}
> > - \mathbf{x}^\top\boldsymbol{\Sigma}^{-1}\boldsymbol{\mu}
> > - \boldsymbol{\mu}^\top\boldsymbol{\Sigma}^{-1}\mathbf{x}
> > + \boldsymbol{\mu}^\top\boldsymbol{\Sigma}^{-1}\boldsymbol{\mu}
> > \right].
> > \end{aligned}
> > $$
> >
> > 由于精度矩阵 $\boldsymbol{\Sigma}^{-1}$ 对称，中间两项互为转置且均为标量，故彼此相等：
> >
> > $$
> > \mathbf{x}^\top\boldsymbol{\Sigma}^{-1}\boldsymbol{\mu} = \boldsymbol{\mu}^\top\boldsymbol{\Sigma}^{-1}\mathbf{x} = (\boldsymbol{\Sigma}^{-1}\boldsymbol{\mu})^\top\mathbf{x}.
> > $$
> >
> > 整理可得
> >
> > $$
> > -\frac{1}{2}(\mathbf{x} - \boldsymbol{\mu})^\top\boldsymbol{\Sigma}^{-1}(\mathbf{x} - \boldsymbol{\mu})
> > = -\frac{1}{2}\!\left[
> > \mathbf{x}^\top\boldsymbol{\Sigma}^{-1}\mathbf{x}
> > - 2(\boldsymbol{\Sigma}^{-1}\boldsymbol{\mu})^\top\mathbf{x}
> > + \boldsymbol{\mu}^\top\boldsymbol{\Sigma}^{-1}\boldsymbol{\mu}
> > \right].
> > $$
> >
> > 与标准形式 $-\frac{1}{2}\!\left[\mathbf{x}^\top\mathbf{A}\mathbf{x} - 2\mathbf{b}^\top\mathbf{x} + c\right]$ 逐项比对系数：
> >
> > - **二次项：** $\mathbf{A} = \boldsymbol{\Sigma}^{-1} \implies \boldsymbol{\Sigma} = \mathbf{A}^{-1}$；
> > - **一次项：** $\mathbf{b} = \boldsymbol{\Sigma}^{-1}\boldsymbol{\mu} \implies \boldsymbol{\mu} = \boldsymbol{\Sigma}\mathbf{b} = \mathbf{A}^{-1}\mathbf{b}$。$\square$
