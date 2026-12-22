---
title: 条件扩散与引导
tags:
  - 扩散模型
---

## 前置

- [[machine-learning/score-based-diffusion]]
- [[machine-learning/posterior-mean|后验均值]]

## 条件扩散

| 方法 | 是否需要额外的神经网络 | 是否需要额外的训练 |
| --- | --- | --- |
| classifier guidance | 是 | 是 |
| classifier-free guidance | 否 | 是 |
| loss guidance | 否 | 否 |
| model guidance | 是 | 否 |

## 分类器指导

Classifier guidance 用分类器 $c_\theta(\mathbf{x},t,\mathbf{y})$ 学习 $p_t(\mathbf{y}\mid\mathbf{x})$。输入是 $t$ 时刻的含噪数据 $\mathbf{x}_t$ 与时间 $t$，输出是给定 $\mathbf{x}_t$ 时标签为 $\mathbf{y}$ 的概率。条件分数用分类器梯度近似：

$$
\nabla_{\mathbf{x}}\log p_t(\mathbf{y}\mid\mathbf{x})
\approx
\nabla_{\mathbf{x}}\log c_\theta(\mathbf{x},t,\mathbf{y})
\Big|_{\mathbf{x}=\mathbf{x}_t}.
$$

## 无分类器指导

Classifier-free guidance 用同一个网络 $s_\theta(\mathbf{x},t,\mathbf{y})$ 学习条件分数与无条件分数，不再另训分类器。

训练时取丢弃概率 $p_{\mathrm{drop}}\in(0,1)$，以该概率把条件 $\mathbf{y}$ 换成空条件 $\varnothing$：

- 输入为 $\mathbf{y}$ 时，学习 $\nabla_{\mathbf{x}}\log p_t(\mathbf{x}\mid\mathbf{y})$；
- 输入为 $\varnothing$ 时，学习 $\nabla_{\mathbf{x}}\log p_t(\mathbf{x})$。

由贝叶斯公式，引导强度 $\gamma\ge 0$ 给出

$$
\begin{aligned}
\nabla_{\mathbf{x}}\log p_t(\mathbf{x})
+\gamma\nabla_{\mathbf{x}}\log p_t(\mathbf{y}\mid\mathbf{x})
&=
\gamma\nabla_{\mathbf{x}}\log p_t(\mathbf{x}\mid\mathbf{y})
+(1-\gamma)\nabla_{\mathbf{x}}\log p_t(\mathbf{x})\\
&\approx
\gamma s_\theta(\mathbf{x},t,\mathbf{y})
+(1-\gamma)s_\theta(\mathbf{x},t,\varnothing).
\end{aligned}
$$

- $\gamma=0$：无条件生成；
- $\gamma=1$：标准条件生成；
- $\gamma>1$：加强条件约束。

实际常令 $\gamma=1+\omega$（$\omega\ge 0$），采样时的条件分数为

$$
\nabla_{\mathbf{x}}\log p_t(\mathbf{x}\mid\mathbf{y})
=(1+\omega)s_\theta(\mathbf{x},t,\mathbf{y})
-\omega s_\theta(\mathbf{x},t,\varnothing).
$$

## 损失指导

Loss guidance [@song2023loss] 用可微损失 $l(v(\mathbf{x}),\mathbf{y})$ 估计条件分数 $\nabla_{\mathbf{x}}\log p_t(\mathbf{y}\mid\mathbf{x})$，不再训练额外网络。$v$ 是属性映射。条件分数取

$$
\nabla_{\mathbf{x}}\bigl(-l(v(\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]),\mathbf{y})\bigr).
$$

设 $l:\mathbb{R}^k\times\mathbb{R}^k\to\mathbb{R}^+$ 定义在无噪声属性上，$v:\mathbb{R}^d\to\mathbb{R}^k$，$\mathbf{y}\in\mathbb{R}^k$。$v(\mathbf{x}_0)$ 与 $\mathbf{y}$ 越匹配，$l(v(\mathbf{x}_0),\mathbf{y})$ 越小。

$$
p_l(\mathbf{x}_0\mid\mathbf{y})
:=
\frac{
p_0(\mathbf{x}_0)\exp\bigl(-l(v(\mathbf{x}_0),\mathbf{y})\bigr)
}{
Z(\mathbf{y})
},
$$

其中 $Z(\mathbf{y})=\int p_0(\mathbf{x}_0)\exp\bigl(-l(v(\mathbf{x}_0),\mathbf{y})\bigr)\,\mathrm{d}\mathbf{x}_0$。损失设计合理时，$p_l(\mathbf{x}_0\mid\mathbf{y})\approx p_0(\mathbf{x}_0\mid\mathbf{y})$。

条件分数的近似为

$$
\begin{aligned}
p_t(\mathbf{y}\mid\mathbf{x})
&\approx
p_l\bigl(\mathbf{y}\mid\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\bigr),\\
\nabla_{\mathbf{x}}\log p_t(\mathbf{y}\mid\mathbf{x})
&\approx
\nabla_{\mathbf{x}}\log p_l\bigl(\mathbf{y}\mid\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\bigr)\\
&=
\nabla_{\mathbf{x}}\log
\frac{
p_l\bigl(\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\mid\mathbf{y}\bigr)
\,p_l(\mathbf{y})
}{
p_l\bigl(\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\bigr)
}\\
&=
\nabla_{\mathbf{x}}\log
\frac{
p_l\bigl(\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\bigr)
\exp\bigl(-l(v(\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]),\mathbf{y})\bigr)/Z
}{
p_l\bigl(\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\bigr)
}\\
&=
\nabla_{\mathbf{x}}\bigl(-l(v(\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]),\mathbf{y})\bigr).
\end{aligned}
$$

中间一步用了贝叶斯公式。因此不必再训练网络。

把条件拉回干净样本：

$$
\begin{aligned}
p_t(\mathbf{y}\mid\mathbf{x})
&=
\int p_t(\mathbf{y}\mid\mathbf{x},\mathbf{x}_0)\,p_t(\mathbf{x}_0\mid\mathbf{x})\,\mathrm{d}\mathbf{x}_0\\
&=
\int p_0(\mathbf{y}\mid\mathbf{x}_0)\,p_t(\mathbf{x}_0\mid\mathbf{x})\,\mathrm{d}\mathbf{x}_0\\
&\approx
p_0\bigl(\mathbf{y}\mid\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\bigr)\\
&\approx
p_l\bigl(\mathbf{y}\mid\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\bigr).
\end{aligned}
$$

倒数第二步是在 $\hat{\mathbf{x}}_0=\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]$ 处的一阶泰勒展开。一阶项的后验期望为零，高阶项略去，于是

$$
\int p_0(\mathbf{y}\mid\mathbf{x}_0)\,p_t(\mathbf{x}_0\mid\mathbf{x})\,\mathrm{d}\mathbf{x}_0
\approx
p_0\bigl(\mathbf{y}\mid\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}]\bigr).
$$

前向过程为线性高斯 $\mathbf{x}_t=a_t\mathbf{x}_0+b_t\boldsymbol{\epsilon}$ 时，Tweedie 公式给出

$$
\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}_t]
=
\frac{b_t^2}{a_t}
\nabla_{\mathbf{x}}\log p_t(\mathbf{x})\Big|_{\mathbf{x}=\mathbf{x}_t}
+\frac{1}{a_t}\mathbf{x}_t.
$$

证明见 [[machine-learning/posterior-mean|后验均值]]。DDPM / VP-SDE 取 $a_t=\sqrt{\bar\alpha_t}$、$b_t=\sqrt{1-\bar\alpha_t}$；VE-SDE 取 $a_t=1$、$b_t=\sigma_t$。

采样步骤：

1. 输入当前噪声状态 $\mathbf{x}_t$。
2. 去噪器给出无条件分数 $s_\theta(\mathbf{x}_t,t)$。
3. 由 $\mathbf{x}_t$ 与无条件分数，用 Tweedie 公式得到 $\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}_t]$。
4. 属性映射计算 $v(\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}_t])$。
5. 属性预测与目标 $\mathbf{y}$ 进入损失，对 $\mathbf{x}_t$ 求梯度。
6. 该梯度作为预测的条件分数。
7. 与无条件分数相加，得到预测分数。
8. 采样器用该分数从 $\mathbf{x}_t$ 更新到 $\mathbf{x}_{t-1}$。
9. 令 $\mathbf{x}_t\leftarrow\mathbf{x}_{t-1}$，回到第 1 步。

## 模型指导

Model guidance 用已经在干净数据上训练的模型 $c_\theta(\mathbf{x})$ 提供引导，不必在含噪数据上重新训练。

回归时，$c_\theta(\mathbf{x})$ 预测属性，作用与损失指导里的 $v(\mathbf{x})$ 相同。平方损失为

$$
l(\hat{\mathbf{y}},\mathbf{y})=\|\hat{\mathbf{y}}-\mathbf{y}\|_2^2.
$$

条件分数为

$$
\nabla_{\mathbf{x}}\log p_t(\mathbf{y}\mid\mathbf{x})
\approx
\nabla_{\mathbf{x}}\bigl(-l(c_\theta(\mathbf{x}),\mathbf{y})\bigr)
=
-2\nabla_{\mathbf{x}}
\bigl[
(c_\theta(\mathbf{x})-\mathbf{y})^\top(c_\theta(\mathbf{x})-\mathbf{y})
\bigr].
$$

分类时，$c_\theta(\mathbf{x},\mathbf{y})$ 是类别概率。负对数损失为

$$
l(c_\theta(\mathbf{x}),\mathbf{y})=-\log c_\theta(\mathbf{x},\mathbf{y}),
$$

条件分数为

$$
\nabla_{\mathbf{x}}\log p_t(\mathbf{y}\mid\mathbf{x})
\approx
\nabla_{\mathbf{x}}\log c_\theta(\mathbf{x},\mathbf{y}).
$$

这样可以直接用现成的预训练模型，处理分类和回归两类条件。
