---
title: 最优传输与流匹配
tags:
  - 机器学习
  - 生成模型
  - 流匹配
  - 最优传输
date: 2026-12-11
---

## 前置

- [[machine-learning/optimal-transport]]
- [[machine-learning/flow-matching]]

# 最优传输与流匹配

Flow Matching（FM）通过回归条件速度场将源分布 $\mu_0$ 输运到目标分布 $\mu_1$，但普通 FM 对起点与终点采用独立耦合 $\mu_0\otimes\mu_1$。OT-CFM 将耦合替换为二次代价下的最优耦合，在不改变边缘分布和训练形式的前提下减少轨迹交叉。

## 1. 耦合如何影响流匹配

取 [[machine-learning/flow-matching]] 中的双边线性插值路径：从联合分布 $\pi\in\Pi(\mu_0,\mu_1)$ 采样端点对 $(x_0,x_1)$，令

$$
x_t=(1-t)x_0+tx_1,
\qquad
u_t=x_1-x_0,
\qquad
t\in[0,1].
\tag{1}
$$

条件流匹配（CFM）用网络 $v_\theta(x_t,t)$ 回归常速度 $u_t$：

$$
\mathcal L_{\mathrm{CFM}}(\theta)
=\mathbb E_{t\sim\mathcal U[0,1]}\,
\mathbb E_{(x_0,x_1)\sim\pi}
\Bigl[\bigl\|v_\theta(x_t,t)-(x_1-x_0)\bigr\|^2\Bigr].
\tag{2}
$$

由 [[machine-learning/flow-matching]]，MSE 最优速度场为条件期望

$$
v_t^\star(x)=\mathbb E\bigl[x_1-x_0\mid x_t=x\bigr].
\tag{3}
$$

普通 FM 取独立耦合 $\pi=\mu_0\otimes\mu_1$，随机配对会产生大量时空交叉的直线：不同样本对 $(x_0,x_1)$ 与 $(x_0',x_1')$ 在某时刻 $t$ 经过同一点 $x_t=x_t'$，却给出不同方向的目标速度。网络被迫拟合多条交叉轨迹的平均方向，条件方差增大，积分出的流线发生弯曲，采样时需要更多 ODE 步数。

只要保持 $\pi\in\Pi(\mu_0,\mu_1)$，更换耦合既不改变源分布 $\mu_0$ 与目标分布 $\mu_1$，也不改变线性插值、网络结构或 MSE 损失形式；它只改变条件速度的分布，从而改变最优速度场 $v_t^\star$。

## 2. OT-CFM

OT-CFM [@lipman2022flow] 将 (2) 中的耦合取为二次代价下的最优耦合（见 [[machine-learning/optimal-transport]]）：

$$
\pi^\star\in\arg\min_{\pi\in\Pi(\mu_0,\mu_1)}\ 
\mathbb E_{(x_0,x_1)\sim\pi}\bigl[\|x_1-x_0\|^2\bigr].
\tag{4}
$$

将 $\pi^\star$ 代入 (2) 即得 OT-CFM 训练目标。

这与 [[machine-learning/optimal-transport]] 的动态视角直接对应：任意连接 $\mu_0$ 与 $\mu_1$ 的光滑流，其总动能不小于 $W_2^2(\mu_0,\mu_1)$；取等条件恰好是质点沿直线匀速运动 $x_t=(1-t)x_0+tx_1$，且终点映射达到最优、轨迹互不交叉。当最优传输由满足不交叉条件的映射 $T^\star$ 实现时，$\pi^\star=(\mathrm{Id},T^\star)_\#\mu_0$ 诱导的每个 $(x_t,t)$ 仅对应唯一轨迹，条件方差降为零，(3) 给出的速度场就是常数速度 $v_t^\star(x_t)=T^\star(x_0)-x_0$，ODE 沿直线一步即可精确积分。

## 3. Mini-batch 近似与训练流程

实际训练无法直接求解连续分布上的 $\pi^\star$，而是对每个 mini-batch 解离散 OT（见 [[machine-learning/optimal-transport]]）[@tong2024improving]。设源样本为 $\{x_0^{(i)}\}_{i=1}^B$、目标样本为 $\{x_1^{(j)}\}_{j=1}^B$，在给定表示空间（如像素或 latent 空间）中构造平方距离代价矩阵：

$$
C_{ij}=\bigl\|x_0^{(i)}-x_1^{(j)}\bigr\|^2,
\qquad C\in\mathbb R^{B\times B}.
\tag{5}
$$

等权等规模的离散 OT 存在置换形式的最优解，即求排列 $\sigma^\star=\arg\min_\sigma\sum_{i=1}^B C_{i,\sigma(i)}$，得到一一配对 $\bigl(x_0^{(i)},x_1^{(\sigma^\star(i))}\bigr)$，随后按 (1)–(2) 采样 $t\sim\mathcal U[0,1]$ 并用 $v_\theta$ 回归速度 $x_1^{(\sigma^\star(i))}-x_0^{(i)}$。

实际使用时需注意两个边界：
- **Mini-batch 偏差**：每个 batch 解出的是该批样本的离散最优计划，并非总体耦合 $\pi^\star$；$B$ 越大越接近总体解，但求解代价随之增加 [@boite2026expected]。因此 minibatch OT 只是减少轨迹冲突，不能保证学到的概率流完全无交叉或实现一步生成。
- **距离空间依赖**：代价 $C_{ij}$ 完全由所在特征空间的欧氏距离决定，不同表示空间会给出不同的最优配对。

## 4. 对比：Rectified Flow（迭代重配对）

为减少轨迹交叉，OT-CFM 与 Rectified Flow（ReFlow）[@liu2023rectified] 采用了两种不同的配对机制：OT-CFM 在训练**之前**按几何距离构造静态耦合；ReFlow 则在训练**之后**利用模型自身迭代重配对。

ReFlow 从独立耦合 $\pi_0=\mu_0\otimes\mu_1$ 出发训练第 $1$ 轮速度场 $v_{\theta_1}$，再对 $x_0\sim\mu_0$ 积分其 ODE 流映射得到生成终点 $\hat x_1=\Phi_{\theta_1}(x_0)$，以模型诱导耦合 $\pi_1=(\mathrm{Id},\Phi_{\theta_1})_\#\mu_0$ 重新训练 $v_{\theta_2}$，如此交替：

$$
\pi_0=\mu_0\otimes\mu_1
\xrightarrow{\text{CFM}} v_{\theta_1}
\xrightarrow{\text{ODE}} \pi_1
\xrightarrow{\text{CFM}} v_{\theta_2}
\xrightarrow{\text{ODE}} \cdots,
\tag{6}
$$

其中第 $k$ 轮耦合为 $\pi_k=(\mathrm{Id},\Phi_{\theta_k})_\#\mu_0$。理想情形下（每轮都精确拟合条件期望速度场），重配对不会增加任意凸传输代价，并逐步拉直轨迹。

```mermaid
---
config:
  layout: elk
  elk:
    lineHops: true
  flowchart:
    curve: stepAfter
---
flowchart LR
    subgraph OT["OT-CFM（训练前静态配对）"]
        A1["源样本 $$x_0\sim\mu_0$$<br/>真实样本 $$x_1\sim\mu_1$$"] -->|"二次代价 OT"| A2["最优耦合 $$\pi^\star\in\Pi(\mu_0,\mu_1)$$<br/>严格保持真实边缘 $$\mu_1$$"]
        A2 -->|"CFM 训练"| A3["速度场 $$v_\theta$$"]
    end

    subgraph RF["Rectified Flow（训练后迭代重配对）"]
        B1["独立耦合 $$\pi_0=\mu_0\otimes\mu_1$$"] -->|"CFM 训练"| B2["速度场 $$v_{\theta_k}$$"]
        B2 -->|"ODE 采样 $$\hat x_1=\Phi_{\theta_k}(x_0)$$"| B3["模型诱导耦合 $$\pi_k=(\mathrm{Id},\Phi_{\theta_k})_\#\mu_0$$<br/>边缘 $$(\Phi_{\theta_k})_\#\mu_0$$ 未必等于 $$\mu_1$$"]
        B3 -->|"重配对继续训练"| B2
    end
```

两者的本质区别在于**目标边缘是否受约束**：OT-CFM 始终在真实端点间配对，满足 $\pi^\star\in\Pi(\mu_0,\mu_1)$，严格保持真实目标分布 $\mu_1$；ReFlow 的新终点来自上一轮模型生成，其边缘 $(\Phi_{\theta_k})_\#\mu_0$ 未必等于 $\mu_1$，多轮迭代可能累积前序模型的分布误差（关于 ReFlow 与 minibatch OT 的极限分析见 [@hertrich2025relation; @chambolle2026limit]）。
