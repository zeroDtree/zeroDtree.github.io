---
title: 扩散的时间步表示
tags:
  - 机器学习
  - 扩散模型
date: 2026-12-06
---

# 扩散的时间步表示

设扩散过程总时间为 $T$，将其离散为 $N$ 个扩散步，对应 $N+1$ 个连续时间点：

$$
0 = t_0 < t_1 < \dots < t_N = T
$$

其中 $\{t_i\}_{i=0}^N$ 表示连续时间。

与之对应的离散时间步定义为：

$$
i \in \{0, 1, \dots, N\}
$$

在扩散模型中，$t_0$ 对应于干净数据分布 $p_0(\mathbf{x}_0)$，因此在训练和采样过程中通常仅考虑：

$$
i \in \{1, \dots, N\}
$$

> [!warning]
> 在工程实现中，为了方便数组存储，通常使用从 0 开始的索引：$\text{idx} = i - 1$
> 因此：
> - `idx = 0` 对应离散时间步 $i=1$，即连续时间 $t_1$
> - `idx = N-1` 对应离散时间步 $i=N$，即连续时间 $t_N$
>
> 但是这样有一个问题，考虑从 $t_a \to t_b$ 的加噪过程，连续时间直接按SDE方程加噪即可，但对于离散时间的扩散，只能从 $\text{idx} = 0 \Longleftrightarrow t_a = t_1$ 开始，无法直接表示 $t_0 \to t_1$ 的过程，需要特殊处理边界。

采取约定：
- `idx = 0` 对应连续时间 $t_0$
- `idx = N-1` 对应连续时间 $t_{N-1}$

这样，对于连续时间的扩散，例如EDM，前向过程可表示为：

$$
\mathbf{x}_b = \mathbf{x}_a + \sqrt{\sigma^2\left(t_b\right) - \sigma^2\left(t_a\right)} \, \boldsymbol{\epsilon}, \quad \boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})
$$

对于离散时间的扩散，例如DDPM，前向过程可表示为：

$$
\{\beta_t\}_{t \in \mathbb{Z}_N}, \beta_0 = 0
$$

$$
\alpha_t = 1 - \beta_t, \alpha_0 = 1
$$

$$
\overline{\alpha}_t = \prod_{s=1}^t \alpha_s
$$

$$
\mathbf{x}_t = \sqrt{\overline{\alpha}} \, \mathbf{x}_0 + \sqrt{1 - \overline{\alpha}} \, \boldsymbol{\epsilon}, \quad \boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})
$$

$$
\mathbf{x}_b = \sqrt{\overline{\alpha}_b / \overline{\alpha}_a} \, \mathbf{x}_a + \sqrt{1 - \overline{\alpha}_b / \overline{\alpha}_a} \, \boldsymbol{\epsilon}, \quad \boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{I})
$$
