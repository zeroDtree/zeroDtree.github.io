---
title: 损失指导的流匹配
tags:
  - 机器学习
  - 生成模型
  - 流匹配
date: 2026-12-06
---

## 前置

- [[machine-learning/flow-matching]]
- [[machine-learning/conditional-diffusion]]

# 损失指导的流匹配

Loss-Guidance Flow Matching (LGFM) 是对标准流匹配的扩展，通过引入损失函数指导，使生成过程能够优化特定的目标函数。

根据连续性方程 [@villani2008optimal]，概率密度的时间演化满足：

$$
\frac{\mathrm{d}}{\mathrm{d} t} p_t(\mathbf{x}_t) + \operatorname{div}\left(p_t(\mathbf{x}_t) \mathbf{v}_t(\mathbf{x}_t)\right) = 0
$$

通过变量替换，可以得到等价形式 [@ben2022matching]：

$$
\frac{\mathrm{d}}{\mathrm{d} t} \ln\left(p_t\left(\phi_t\left(\mathbf{x}_0\right)\right)\right) + \operatorname{div} \mathbf{v}_t\left(\phi_t\left(\mathbf{x}_0\right)\right) = 0
\tag{1}
$$

考虑包含损失指导项的向量场：

$$
\begin{aligned}
\mathbf{v}_t\left(\phi_t\left(\mathbf{x}_0\right)\right) := \frac{\mathrm{d} \phi_t\left(\mathbf{x}_0\right)}{\mathrm{d} t} &= \mathbf{u}_t\left(\phi_t\left(\mathbf{x}_0\right)\right) - \nabla_{\phi_t\left(\mathbf{x}_0\right)} l\left(\phi_t\left(\mathbf{x}_0\right), \mathbf{x}_1\right) \\
\phi_0\left(\mathbf{x}_0\right) &= \mathbf{x}_0
\end{aligned}
$$

其中 $u$ 为无条件向量场。

$$
\ln\left(p_1\left(\phi_1\left(\mathbf{x}_0\right)\right)\right) - \ln\left(p_0\left(\phi_0\left(\mathbf{x}_0\right)\right)\right) = -\int_0^1 \operatorname{div} \mathbf{v}_t\left(\phi_t\left(\mathbf{x}_0\right)\right) \mathrm{d} t
$$

$$
\begin{aligned}
p_1\left(\phi_1\left(\mathbf{x}_0\right)\right)
&= p_0\left(\phi_0\left(\mathbf{x}_0\right)\right) e^{-\int_0^1 \operatorname{div} \mathbf{v}_t\left(\phi_t\left(\mathbf{x}_0\right)\right) \mathrm{d} t} \\
&= p_0\left(\phi_0\left(\mathbf{x}_0\right)\right) e^{-\int_0^1 \operatorname{div} \mathbf{u}_t\left(\phi_t\left(\mathbf{x}_0\right)\right) \mathrm{d} t} \, e^{-\int_0^1 \operatorname{div}\left(-\nabla_{\phi_t\left(\mathbf{x}_0\right)} l\left(\phi_t\left(\mathbf{x}_0\right), \mathbf{x}_1\right)\right) \mathrm{d} t} \\
&= p_1^u\left(\phi_1\left(\mathbf{x}_0\right)\right) e^{\int_0^1 \operatorname{div} \nabla_{\phi_t\left(\mathbf{x}_0\right)} l\left(\phi_t\left(\mathbf{x}_0\right), \mathbf{x}_1\right) \mathrm{d} t} \\
&= p_1^u\left(\phi_1\left(\mathbf{x}_0\right)\right) e^{\int_0^1 \Delta_{\phi_t\left(\mathbf{x}_0\right)} l\left(\phi_t\left(\mathbf{x}_0\right), \mathbf{x}_1\right) \mathrm{d} t}
\end{aligned}
\tag{2}
$$

其中 $\Delta$ 为拉普拉斯算子，$p_1^u\left(\phi_1\left(\mathbf{x}_0\right)\right)$ 为在无条件向量场 $\mathbf{u}$ 的作用下的 $p_1$，称 $-\nabla l\left(\phi_t\left(\mathbf{x}_0\right), \mathbf{x}_1\right)$ 为损失指导向量场（Loss-Guidance Vector Feild）或指导向量场（Guidance Vector Feild）。从式 (2) 可以看出，条件分数场会放大在损失函数景观为谷底的路径（对应着拉普拉斯散度大于0），抑制在损失函数景观为峰顶的路径（对应着拉普拉斯散度小于0）。

> [!definition] 梯度与拉普拉斯算子
> 对标量场 $f(\mathbf{x}): \mathbb{R}^d \mapsto \mathbb{R}$，其梯度定义为：
>
> $$
> \left(\frac{\partial}{\partial x_1} f, \frac{\partial}{\partial x_2} f, \dots, \frac{\partial}{\partial x_d} f\right)^T
> $$
>
> 拉普拉斯算子定义为梯度的散度：
>
> $$
> \begin{aligned}
> \Delta f &= \nabla \cdot (\nabla f) \\
> &= \sum_{i=1}^{d} \frac{\partial^2}{\partial x_i^2} f
> \end{aligned}
> $$

$\frac{\partial^2}{\partial x_i^2} f$ 表示 $f$ 在 $x_i$ 方向上的曲率（沿该方向的凹凸程度）。拉普拉斯是各方向曲率的总和，所以它测量了函数在该点处总体的“凹凸程度”。
