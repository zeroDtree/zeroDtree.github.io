---
title: 多维切比雪夫不等式
tags:
  - 机器学习
  - 概率论
date: 2026-12-06
---

# 多维切比雪夫不等式

设 $A \in \mathbb{R}^{d \times d}$ 为半正定矩阵，$\Sigma := \mathbb{E}\left[(\mathbf{x} - E[\mathbf{x}]) (\mathbf{x} - \mathbb{E}[\mathbf{x}])^T\right]$，则有

$$
\mathbb{P}\left((\mathbf{x} - \mathbb{E}[\mathbf{x}])^T A (\mathbf{x} - \mathbb{E}[\mathbf{x}]) \ge c\right) \le \frac{\operatorname{tr}(A \Sigma)}{c}
\tag{1}
$$

> [!note]- 证明
> 令 $y := (\mathbf{x} - \mathbb{E}[\mathbf{x}])^T A (\mathbf{x} - \mathbb{E}[\mathbf{x}])$。
>
> $$
> \begin{aligned}
> \mathbb{P}(y \ge c) \le \frac{\mathbb{E}[y]}{c}
> &= \frac{\mathbb{E}\left[\operatorname{tr}(y)\right]}{c} \\
> &= \frac{\operatorname{tr}\left(\mathbb{E}[y]\right)}{c} \\
> &= \frac{\operatorname{tr}\left((\mathbf{x} - \mathbb{E}[\mathbf{x}])^T A (\mathbf{x} - \mathbb{E}[\mathbf{x}])\right)}{c} \\
> &= \frac{\operatorname{tr}(A \Sigma)}{c}
> \end{aligned}
> $$
>
> $$
> \begin{aligned}
> \mathbb{P}\left(\|\mathbf{x} - \mathbb{E}[\mathbf{x}]\| \ge c\right)
> &= \mathbb{P}\left(\|\mathbf{x} - \mathbb{E}[\mathbf{x}]\|^2 \ge c^2\right) \\
> &= \mathbb{P}\left((\mathbf{x} - \mathbb{E}[\mathbf{x}])^T I (\mathbf{x} - \mathbb{E}[\mathbf{x}]) \ge c^2\right) \\
> &\le \frac{\operatorname{tr}(I \Sigma)}{c^2}
> \end{aligned}
> $$

若 $\mathbf{x} \sim \mathcal{N}(\boldsymbol{\mu}, \sigma \mathbf{I})$，则：

$$
\mathbb{P}\left(\|\mathbf{x} - \boldsymbol{\mu}\| \ge c\right) \le \frac{d \sigma^2}{c^2}
\tag{2}
$$
