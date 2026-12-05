---
title: 去噪分数匹配的等价性
tags:
  - 机器学习
  - 生成模型
  - 扩散模型
date: 2026-12-05
---

## 前置

- [[score-based-diffusion]]

# 去噪分数匹配的等价性

分数匹配的训练目标是

$$
\mathbb{E}_{t\sim\mathcal{U}(0,T]}
\left[
\lambda(t)\,
\mathbb{E}_{\mathbf{x}\sim p_t}
\left\|
s_\theta(\mathbf{x},t)-\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
\right\|_2^2
\right].
\tag{1}
$$

去噪分数匹配（DSM）的训练目标是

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
\tag{2}
$$

要说明两者在训练上等价，只要说明最内层期望对 $\theta$ 的导数相同。

> [!abstract] 命题（分数匹配与 DSM 同梯度）
> 固定 $t$。记边际损失与条件损失为
>
> $$
> \begin{aligned}
> L_{\mathrm{SM}}
> &=
> \mathbb{E}_{\mathbf{x}\sim p_t}
> \left[
> \frac12
> \left\|
> s_\theta(\mathbf{x},t)-\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
> \right\|_2^2
> \right],\\
> L_{\mathrm{DSM}}
> &=
> \mathbb{E}_{\mathbf{x}_0\sim p_0,\,\mathbf{x}\sim p_{0t}}
> \left[
> \frac12
> \left\|
> s_\theta(\mathbf{x},t)
> -\nabla_{\mathbf{x}}\log p_{0t}(\mathbf{x}\mid\mathbf{x}_0)
> \right\|_2^2
> \right].
> \end{aligned}
> $$
>
> 则 $\nabla_\theta L_{\mathrm{SM}}=\nabla_\theta L_{\mathrm{DSM}}$。
>
> > [!note]- 证明
> > 展开边际损失：
> >
> > $$
> > \begin{aligned}
> > L_{\mathrm{SM}}
> > &=
> > \mathbb{E}_{\mathbf{x}\sim p_t}
> > \left[
> > \frac12\left\|s_\theta(\mathbf{x},t)\right\|_2^2
> > \right]
> > +
> > \mathbb{E}_{\mathbf{x}\sim p_t}
> > \left[
> > \frac12\left\|\nabla_{\mathbf{x}}\log p_t(\mathbf{x})\right\|_2^2
> > \right]\\
> > &\quad
> > -
> > \mathbb{E}_{\mathbf{x}\sim p_t}
> > \left[
> > \left\langle
> > s_\theta(\mathbf{x},t),
> > \nabla_{\mathbf{x}}\log p_t(\mathbf{x})
> > \right\rangle
> > \right].
> > \end{aligned}
> > \tag{3}
> > $$
> >
> > 第二项不含 $\theta$。交叉项化为
> >
> > $$
> > \begin{aligned}
> > &\mathbb{E}_{\mathbf{x}\sim p_t}
> > \left[
> > \left\langle
> > s_\theta,
> > \nabla_{\mathbf{x}}\log p_t
> > \right\rangle
> > \right]\\
> > &=
> > \int
> > \left\langle
> > s_\theta(\mathbf{x},t),
> > \nabla_{\mathbf{x}}\log p_t(\mathbf{x})
> > \right\rangle
> > p_t(\mathbf{x})\,\mathrm{d}\mathbf{x}\\
> > &=
> > \int
> > \left\langle
> > s_\theta(\mathbf{x},t),
> > \nabla_{\mathbf{x}}p_t(\mathbf{x})
> > \right\rangle
> > \,\mathrm{d}\mathbf{x}\\
> > &=
> > \int
> > \left\langle
> > s_\theta(\mathbf{x},t),
> > \nabla_{\mathbf{x}}
> > \int p_{0t}(\mathbf{x}\mid\mathbf{x}_0)p_0(\mathbf{x}_0)\,\mathrm{d}\mathbf{x}_0
> > \right\rangle
> > \,\mathrm{d}\mathbf{x}\\
> > &=
> > \int\int
> > p_0(\mathbf{x}_0)
> > \left\langle
> > s_\theta(\mathbf{x},t),
> > \nabla_{\mathbf{x}}p_{0t}(\mathbf{x}\mid\mathbf{x}_0)
> > \right\rangle
> > \,\mathrm{d}\mathbf{x}_0\,\mathrm{d}\mathbf{x}\\
> > &=
> > \int\int
> > p_{0t}(\mathbf{x}\mid\mathbf{x}_0)p_0(\mathbf{x}_0)
> > \left\langle
> > s_\theta(\mathbf{x},t),
> > \nabla_{\mathbf{x}}\log p_{0t}(\mathbf{x}\mid\mathbf{x}_0)
> > \right\rangle
> > \,\mathrm{d}\mathbf{x}_0\,\mathrm{d}\mathbf{x}\\
> > &=
> > \mathbb{E}_{\mathbf{x}_0\sim p_0,\,\mathbf{x}\sim p_{0t}}
> > \left[
> > \left\langle
> > s_\theta(\mathbf{x},t),
> > \nabla_{\mathbf{x}}\log p_{0t}(\mathbf{x}\mid\mathbf{x}_0)
> > \right\rangle
> > \right].
> > \end{aligned}
> > $$
> >
> > 条件损失同样展开：
> >
> > $$
> > \begin{aligned}
> > L_{\mathrm{DSM}}
> > &=
> > \mathbb{E}
> > \left[
> > \frac12\left\|s_\theta(\mathbf{x},t)\right\|_2^2
> > \right]
> > +
> > \mathbb{E}
> > \left[
> > \frac12
> > \left\|
> > \nabla_{\mathbf{x}}\log p_{0t}(\mathbf{x}\mid\mathbf{x}_0)
> > \right\|_2^2
> > \right]\\
> > &\quad
> > -
> > \mathbb{E}
> > \left[
> > \left\langle
> > s_\theta(\mathbf{x},t),
> > \nabla_{\mathbf{x}}\log p_{0t}(\mathbf{x}\mid\mathbf{x}_0)
> > \right\rangle
> > \right].
> > \end{aligned}
> > \tag{4}
> > $$
> >
> > 期望取在 $\mathbf{x}_0\sim p_0$、$\mathbf{x}\sim p_{0t}(\cdot\mid\mathbf{x}_0)$。第二项不含 $\theta$。交叉项与式 (3) 的交叉项相同，含 $\theta$ 的 $\frac12\|s_\theta\|_2^2$ 也相同。因此 $\nabla_\theta L_{\mathrm{SM}}=\nabla_\theta L_{\mathrm{DSM}}$。

梯度下降优化式 (1) 等价于优化式 (2)，因为两者的梯度仅相差一个与 $\theta$ 无关的常数。
