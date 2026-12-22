---
title: 联合高斯
tags:
  - 概率
---

## 前置

- [[machine-learning/gaussian-distribution]]

## 性质

> [!proposition] 联合高斯分布的条件分布
> 设联合多元高斯分布的随机向量 $x = \begin{bmatrix} x_a \\ x_b \end{bmatrix}$，其均值向量 $\mu = \begin{bmatrix} \mu_a \\ \mu_b \end{bmatrix}$，协方差矩阵 $\Sigma = \begin{bmatrix} \Sigma_{aa} & \Sigma_{ab} \\ \Sigma_{ba} & \Sigma_{bb} \end{bmatrix}$。则在给定 $x_b$ 的条件下，$x_a$ 的条件分布 $p(x_a \mid x_b) = \mathcal{N}(\mu_{a \mid b}, \Sigma_{a \mid b})$ 仍然是高斯分布，其均值与协方差公式为：
>
> - 条件均值：$\mu_{a \mid b} = \mu_a + \Sigma_{ab} \Sigma_{bb}^{-1} (x_b - \mu_b)$
> - 条件协方差：$\Sigma_{a \mid b} = \Sigma_{aa} - \Sigma_{ab} \Sigma_{bb}^{-1} \Sigma_{ba}$
>
> > [!note]- 证明
> > 将 $x_a$ 分解为两部分：一部分与 $x_b$ 线性相关，另一部分 $\hat{x}_a$ 与 $x_b$ 完全独立（不相关）。
> > 构造一个新变量：
> >
> > $$\hat{x}_a = x_a - A x_b$$
> >
> > 我们要通过选择合适的矩阵 $A$，使得 $\hat{x}_a$ 和 $x_b$ 的协方差为 0（对于高斯分布，不相关即意味着独立）。
> >
> > 计算 $\hat{x}_a$ 与 $x_b$ 的协方差：
> >
> > $$\text{Cov}(\hat{x}_a, x_b) = \text{Cov}(x_a - A x_b, x_b) = \text{Cov}(x_a, x_b) - A \, \text{Cov}(x_b, x_b)$$
> >
> > 根据已知的联合协方差矩阵块：
> >
> > - $\text{Cov}(x_a, x_b) = \Sigma_{ab}$
> > - $\text{Cov}(x_b, x_b) = \Sigma_{bb}$
> >
> > 代入上式并令其等于 0：
> >
> > $$\Sigma_{ab} - A \Sigma_{bb} = 0 \implies A = \Sigma_{ab} \Sigma_{bb}^{-1}$$
> >
> > 所以，我们成功构造了独立变量：
> >
> > $$\hat{x}_a = x_a - \Sigma_{ab} \Sigma_{bb}^{-1} x_b$$
> >
> > 接下来计算 $\hat{x}_a$ 的均值与方差
> > 由于 $\hat{x}_a$ 是高斯随机变量的线性组合，它本身也是高斯分布。我们直接计算其均值和方差：
> >
> > - 均值：
> >
> >   $$\mu_{\hat{x}_a} = \mathbb{E}[x_a - \Sigma_{ab} \Sigma_{bb}^{-1} x_b] = \mu_a - \Sigma_{ab} \Sigma_{bb}^{-1} \mu_b$$
> >
> > - 方差：
> >
> >   $$\Sigma_{\hat{x}_a} = \text{Cov}(x_a - A x_b, x_a - A x_b)$$
> >
> >   展开后利用 $\text{Cov}(\hat{x}_a, x_b) = 0$，可简化为：
> >
> >   $$\Sigma_{\hat{x}_a} = \text{Cov}(x_a, x_a) - A \, \text{Cov}(x_b, x_a) = \Sigma_{aa} - \Sigma_{ab} \Sigma_{bb}^{-1} \Sigma_{ba}$$
> >
> > 根据构造，我们可以把 $x_a$ 写回成：
> >
> > $$x_a = \hat{x}_a + \Sigma_{ab} \Sigma_{bb}^{-1} x_b$$
> >
> > 当给定 $x_b$ 的具体观测值时：
> >
> > 1. 因为 $\hat{x}_a$ 与 $x_b$ 独立，所以给定 $x_b$ 不会改变 $\hat{x}_a$ 的分布。
> > 2. 此时公式中的 $x_b$ 变成了一个常数。
> >
> > 因此，在给定 $x_b$ 的条件下，$x_a$ 的均值和方差为：
> >
> > - 条件均值：
> >
> >   $$\mu_{a \mid b} = \mathbb{E}[x_a \mid x_b] = \mathbb{E}[\hat{x}_a] + \Sigma_{ab} \Sigma_{bb}^{-1} x_b = \mu_a + \Sigma_{ab} \Sigma_{bb}^{-1} (x_b - \mu_b)$$
> >
> > - 条件协方差（常数不影响方差）：
> >
> >   $$\Sigma_{a \mid b} = \text{Var}(x_a \mid x_b) = \text{Var}(\hat{x}_a) = \Sigma_{aa} - \Sigma_{ab} \Sigma_{bb}^{-1} \Sigma_{ba}$$
> >
> > Q.E.D.
