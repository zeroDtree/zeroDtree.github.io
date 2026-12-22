---
title: 期望与最小二乘
tags:
  - 机器学习
  - 概率论
date: 2026-12-06
---

# 期望与最小二乘

这是一个经典的最小二乘问题（Mean Squared Error, MSE）。其结论是：**使期望预测误差平方和最小的常数 $\mathbf{y}$，就是该随机变量的数学期望。**

$$
\operatorname*{arg\,min}_{\mathbf{y}} \mathbb{E}_x\left[\|\mathbf{y} - f(\mathbf{x})\|^2\right] = \mathbb{E}_x\left[f(\mathbf{x})\right]
\tag{1}
$$

> [!note]- 证明
> 令 $\mathbf{Z} = f(\mathbf{x})$。在式子中加一项、减一项 $\mathbb{E}[\mathbf{Z}]$：
>
> $$
> \mathbb{E}\left[\|\mathbf{y} - \mathbf{Z}\|^2\right] = \mathbb{E}\left[\|(\mathbf{y} - \mathbb{E}[\mathbf{Z}]) + (\mathbb{E}[\mathbf{Z}] - \mathbf{Z})\|^2\right]
> $$
>
> 利用恒等式 $\|\mathbf{a} + \mathbf{b}\|^2 = \|\mathbf{a}\|^2 + 2 \langle \mathbf{a}, \mathbf{b} \rangle + \|\mathbf{b}\|^2$ 展开括号：
>
> $$
> \mathbb{E}\left[\|\mathbf{y} - \mathbf{Z}\|^2\right] = \mathbb{E}\left[\|\mathbf{y} - \mathbb{E}[\mathbf{Z}]\|^2 + 2 \langle \mathbf{y} - \mathbb{E}[\mathbf{Z}], \mathbb{E}[\mathbf{Z}] - \mathbf{Z} \rangle + \|\mathbb{E}[\mathbf{Z}] - \mathbf{Z}\|^2\right]
> $$
>
> 利用期望的线性性质，对括号内的三项分别求期望：
>
> 1. **第一项**：$\mathbb{E}\left[\|\mathbf{y} - \mathbb{E}[\mathbf{Z}]\|^2\right] = \|\mathbf{y} - \mathbb{E}[\mathbf{Z}]\|^2$（括号内全为常数）。
> 2. **第二项（交叉项）**：由于 $2 \langle \mathbf{y} - \mathbb{E}[\mathbf{Z}], \cdot \rangle$ 是常数，可提到期望外：
>
>    $$
>    \mathbb{E}\left[2 \langle \mathbf{y} - \mathbb{E}[\mathbf{Z}], \mathbb{E}[\mathbf{Z}] - \mathbf{Z} \rangle\right] = 2 \langle \mathbf{y} - \mathbb{E}[\mathbf{Z}], \mathbb{E}\left[\mathbb{E}[\mathbf{Z}] - \mathbf{Z}\right] \rangle
>    $$
>
>    因为 $\mathbb{E}\left[\mathbb{E}[\mathbf{Z}] - \mathbf{Z}\right] = \mathbb{E}[\mathbf{Z}] - \mathbb{E}[\mathbf{Z}] = \mathbf{0}$，交叉项归零。
> 3. **第三项**：$\mathbb{E}\left[\|\mathbb{E}[\mathbf{Z}] - \mathbf{Z}\|^2\right]$ 为 $\mathbf{Z}$ 的方差，与 $\mathbf{y}$ 无关。
>
> 综上所述：
>
> $$
> \mathbb{E}\left[\|\mathbf{y} - \mathbf{Z}\|^2\right] = \|\mathbf{y} - \mathbb{E}[\mathbf{Z}]\|^2 + \mathbb{E}\left[\|\mathbb{E}[\mathbf{Z}] - \mathbf{Z}\|^2\right]
> $$
>
> 第二项（方差）不依赖于 $\mathbf{y}$，而第一项 $\|\mathbf{y} - \mathbb{E}[\mathbf{Z}]\|^2 \ge 0$ 恒成立。故只需令第一项为零：
>
> $$
> \mathbf{y} - \mathbb{E}[\mathbf{Z}] = \mathbf{0} \quad \Rightarrow \quad \mathbf{y} = \mathbb{E}[\mathbf{Z}] = \mathbb{E}_x\left[f(\mathbf{x})\right]
> $$
>
> 证毕。
