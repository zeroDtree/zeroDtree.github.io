---
title: EDM
tags:
  - 机器学习
  - 生成模型
  - 扩散模型
date: 2026-12-05
---

# EDM

EDM [@karras2022elucidating] 将扩散模型拆成相互解耦的几个设计模块：先用尺度 $s(t)$ 与噪声级 $\sigma(t)$ 统一改写概率流 ODE，再把未知 score 换成去噪器 $D_\theta$ 得到简洁的采样方程；接着通过预条件、数据尺度 $\sigma_{\mathrm{data}}$ 与训练噪声分布把去噪器训稳，最后用离散时间步积分采样 ODE。

## 2. 概率流

由 [[machine-learning/linear-gaussian-diffusion]]，加性线性 SDE $\mathrm{d}\mathbf{x}_t=f(t)\mathbf{x}_t\,\mathrm{d}t+g(t)\,\mathrm{d}\mathbf{w}_t$ 的前向扰动核为

$$
\mathbf{x}_t=a_t\mathbf{x}_0+b_t\boldsymbol{\epsilon},
\qquad
\boldsymbol{\epsilon}\sim\mathcal{N}(\mathbf{0},\mathbf{I}),
$$

其中 $f(t)=a_t'/a_t$、$g(t)^2=a_t^2(b_t^2/a_t^2)'$。将其代入 [[machine-learning/time-reversal-and-probability-flow]] 的概率流 ODE，得

$$
\mathrm{d}\mathbf{x}_t = \left(
\frac{a_t'}{a_t}\mathbf{x}_t
-\frac12 g(t)^2\nabla_{\mathbf{x}_t}\log p_t(\mathbf{x}_t)
\right)\mathrm{d}t.
$$

为把缩放与加噪分离，定义等效噪声级 $\sigma_t:=b_t/a_t$。一方面，扩散系数化为 $g(t)^2=a_t^2(\sigma_t^2)'=2a_t^2\sigma_t\sigma_t'$；另一方面，对边际密度做变量替换：

$$
\begin{aligned}
p_t(\mathbf{x})
&= a_t^{-d}
\left[
p_0*\mathcal{N}\!\left(\mathbf{0},\sigma_t^2\mathbf{I}\right)
\right]
\!\left(\frac{\mathbf{x}}{a_t}\right)\\
&=: a_t^{-d}\,
p\!\left(\frac{\mathbf{x}}{a_t},\sigma_t\right).
\end{aligned}
$$

对 $\mathbf{x}$ 取对数梯度时，常数因子 $a_t^{-d}$ 消去，故 $\nabla_{\mathbf{x}}\log p_t(\mathbf{x})=\nabla_{\mathbf{x}}\log p(\mathbf{x}/a_t,\sigma_t)$（此处 $\nabla_{\mathbf{x}}$ 表示对整个复合函数关于 $\mathbf{x}$ 求导）。代回上面的概率流 ODE，得

$$
\mathrm{d}\mathbf{x}_t = \left(
\frac{a_t'}{a_t}\mathbf{x}_t
-a_t^2\sigma_t\sigma_t'
\nabla_{\mathbf{x}_t}\log p\!\left(\frac{\mathbf{x}_t}{a_t},\sigma_t\right)
\right)\mathrm{d}t.
$$

记 $s(t):=a_t$、$\sigma(t):=\sigma_t$，即得 EDM 的概率流 ODE：

$$
\mathrm{d}\mathbf{x}_t = \left(
\frac{s'(t)}{s(t)}\mathbf{x}_t
-s(t)^2\sigma(t)\sigma'(t)
\nabla_{\mathbf{x}_t}\log p\!\left(\frac{\mathbf{x}_t}{s(t)},\sigma(t)\right)
\right)\mathrm{d}t,
\tag{1}
$$

对应的前向加噪重参数化为

$$
\mathbf{x}_t
=s(t)\mathbf{x}_0+s(t)\sigma(t)\boldsymbol{\epsilon},
\qquad
\boldsymbol{\epsilon}\sim\mathcal{N}(\mathbf{0},\mathbf{I}).
$$

## 3. 条件 score

式 (1) 中的边际 score $\nabla_{\mathbf{x}_t}\log p(\mathbf{x}_t/s(t),\sigma(t))$ 未知。EDM 不直接让网络预测 score，而是训练去噪器预测干净样本 $\mathbf{x}_0$，再借由高斯核的 score 关系反推出 score。

在上述前向过程中，$p_{0t}(\mathbf{x}_t\mid\mathbf{x}_0)=\mathcal{N}\!\left(\mathbf{x}_t;s(t)\mathbf{x}_0,s(t)^2\sigma(t)^2\mathbf{I}\right)$，因此条件 score 为

$$
\begin{aligned}
\nabla_{\mathbf{x}_t}\log p_{0t}(\mathbf{x}_t\mid\mathbf{x}_0)
&= -\frac{1}{s(t)^2\sigma(t)^2}
\left(\mathbf{x}_t-s(t)\mathbf{x}_0\right)\\
&= \frac{1}{s(t)\sigma(t)^2}
\left(\mathbf{x}_0-\frac{\mathbf{x}_t}{s(t)}\right).
\end{aligned}
\tag{2}
$$

当 $s(t)\equiv 1$ 时，式 (2) 化简为 Karras 等人的式 (3)：

$$
\nabla_{\mathbf{x}_t}\log p_{0t}(\mathbf{x}_t\mid\mathbf{x}_0)
=\frac{1}{\sigma(t)^2}\left(\mathbf{x}_0-\mathbf{x}_t\right).
\tag{3}
$$

边际 score 是条件 score 关于后验 $p(\mathbf{x}_0\mid\mathbf{x}_t)$ 的期望，因而只要用去噪器 $D_\theta(\mathbf{x}_t/s(t),\sigma(t))=\hat{\mathbf{x}}_0$ 逼近 $\mathbb{E}[\mathbf{x}_0\mid\mathbf{x}_t]$，将其替换式 (2) 中的 $\mathbf{x}_0$ 即可得到边际 score 的估计：

$$
\nabla_{\mathbf{x}_t}\log p\!\left(\frac{\mathbf{x}_t}{s(t)},\sigma(t)\right)
\approx
\frac{1}{s(t)\sigma(t)^2}
\left(\hat{\mathbf{x}}_0-\frac{\mathbf{x}_t}{s(t)}\right).
$$

## 4. 采样

将上述 score 估计代入概率流式 (1)，即可消去 score、直接用去噪器预测 $\hat{\mathbf{x}}_0=D_\theta(\mathbf{x}/s(t),\sigma(t))$ 驱动采样：

$$
\begin{aligned}
\mathrm{d}\mathbf{x}
&= \left(
\frac{s'(t)}{s(t)}\mathbf{x}
-s(t)^2\sigma(t)\sigma'(t)
\nabla_{\mathbf{x}}\log p\!\left(\frac{\mathbf{x}}{s(t)},\sigma(t)\right)
\right)\mathrm{d}t\\
&\approx \left(
\frac{s'(t)}{s(t)}\mathbf{x}
-s(t)^2\sigma(t)\sigma'(t)
\cdot
\frac{1}{s(t)\sigma(t)^2}
\left(\hat{\mathbf{x}}_0-\frac{\mathbf{x}}{s(t)}\right)
\right)\mathrm{d}t\\
&= \left(
\left(
\frac{s'(t)}{s(t)}+\frac{\sigma'(t)}{\sigma(t)}
\right)\mathbf{x}
-\frac{s(t)}{\sigma(t)}\sigma'(t)\,\hat{\mathbf{x}}_0
\right)\mathrm{d}t.
\end{aligned}
\tag{4}
$$

最后一行即 Karras 等人的式 (4)。进一步简化设计选择：

- 令 $s(t)\equiv 1$（不做额外缩放），式 (4) 简化为

$$
\mathrm{d}\mathbf{x}
=\frac{\sigma'(t)}{\sigma(t)}
\left(\mathbf{x}-\hat{\mathbf{x}}_0\right)\mathrm{d}t.
\tag{5}
$$

- 若再令 $\sigma(t)=t$（以噪声标准差直接充当时间），式 (5) 进一步简化为

$$
\mathrm{d}\mathbf{x}
=\frac{1}{\sigma(t)}
\left(\mathbf{x}-\hat{\mathbf{x}}_0\right)\mathrm{d}t,
\tag{6}
$$

对照式 (3) 可见此时恰好有 $-\sigma\,\mathrm{score}=\mathrm{d}\mathbf{x}/\mathrm{d}t$，ODE 切线方向直接指向去噪残差。

## 5. 预条件

在 $s(t)\equiv 1$ 下，生成问题归结为训练去噪器 $D_\theta(\mathbf{x},\sigma)\approx\mathbf{y}$，其中干净样本 $\mathbf{y}\sim p_0$，加噪输入 $\mathbf{x}=\mathbf{y}+\mathbf{n}$、$\mathbf{n}\sim\mathcal{N}(\mathbf{0},\sigma^2\mathbf{I})$。由于训练跨越多个数量级的 $\sigma$，直接让原始网络 $F_\theta$ 预测 $\mathbf{y}$ 会面临输入方差剧烈变化、高/低噪声下残差尺度失衡以及损失梯度量级悬殊的问题。

为此，EDM 在原始网络 $F_\theta$ 外包一层随 $\sigma$ 变化的自适应外壳：

$$
D_\theta(\mathbf{x},\sigma)
=c_{\mathrm{skip}}(\sigma)\,\mathbf{x}
+c_{\mathrm{out}}(\sigma)\,
F_\theta\!\left(
c_{\mathrm{in}}(\sigma)\,\mathbf{x};\,
c_{\mathrm{noise}}(\sigma)
\right).
\tag{7}
$$

四个缩放系数分工明确：

- $c_{\mathrm{in}}(\sigma)$：将加噪输入 $\mathbf{x}$ 缩放到单位方差，稳定网络输入尺度；
- $c_{\mathrm{skip}}(\sigma)$：动态跳跃连接权重，小 $\sigma$ 时趋近 $1$（尽量保留原输入），大 $\sigma$ 时趋近 $0$（主要依靠网络预测）；
- $c_{\mathrm{out}}(\sigma)$：调节网络输出残差的量级，避免误差放大；
- $c_{\mathrm{noise}}(\sigma)$：将 $\sigma$ 映射到适合网络接收的条件嵌入尺度。

将式 (7) 代入加权去噪损失 $\mathbb{E}_{\sigma,\mathbf{y},\mathbf{n}}\!\left[\lambda(\sigma)\|D_\theta(\mathbf{y}+\mathbf{n},\sigma)-\mathbf{y}\|_2^2\right]$ 并提出 $c_{\mathrm{out}}(\sigma)^2$，训练目标可整理为

$$
\begin{aligned}
\mathbb{E}_{\sigma,\mathbf{y},\mathbf{n}}
\Bigg[
&\underbrace{\lambda(\sigma)\,c_{\mathrm{out}}(\sigma)^2}_{\text{有效权重}}
\Bigg\|
\underbrace{F_\theta\!\left(
c_{\mathrm{in}}(\sigma)(\mathbf{y}+\mathbf{n});\,
c_{\mathrm{noise}}(\sigma)
\right)}_{\text{网络输出}}\\
&\qquad
-\underbrace{\frac{1}{c_{\mathrm{out}}(\sigma)}
\left(
\mathbf{y}-c_{\mathrm{skip}}(\sigma)(\mathbf{y}+\mathbf{n})
\right)}_{\text{有效训练目标}}
\Bigg\|_2^2
\Bigg].
\end{aligned}
\tag{8}
$$

令损失权重 $\lambda(\sigma)=1/c_{\mathrm{out}}(\sigma)^2$ 可将有效权重归一为 $1$，使不同 $\sigma$ 下的梯度量级一致。要求网络输入与有效训练目标均具有单位方差、且尽量减少对网络输出误差的放大，可解得 EDM 的四个预条件系数（完整推导见 Karras 等人附录 B.6）：

$$
\begin{aligned}
c_{\mathrm{skip}}(\sigma)
&=\frac{\sigma_{\mathrm{data}}^2}{\sigma^2+\sigma_{\mathrm{data}}^2},
&
c_{\mathrm{out}}(\sigma)
&=\frac{\sigma\,\sigma_{\mathrm{data}}}{\sqrt{\sigma^2+\sigma_{\mathrm{data}}^2}},\\
c_{\mathrm{in}}(\sigma)
&=\frac{1}{\sqrt{\sigma^2+\sigma_{\mathrm{data}}^2}},
&
c_{\mathrm{noise}}(\sigma)
&=\frac14\log\sigma.
\end{aligned}
\tag{9}
$$

### 5.1. $c_{\mathrm{skip}}$ 与线性最小均方误差

式 (9) 中的 $c_{\mathrm{skip}}(\sigma)$ 并非随意的插值权重，而是对应标量线性最小均方误差（LMMSE）估计。当网络 $F_\theta$ 尚未学到非线性结构（输出近似为零）时，skip 分支已给出线性类中的最优初值，网络只需学习相对该初值的残差。

设观测 $\mathbf{x}=\mathbf{y}+\mathbf{n}$，其中 $\mathbf{n}\sim\mathcal{N}(\mathbf{0},\sigma^2\mathbf{I})$，$\mathbf{y}$ 零均值且满足 $\mathbb{E}[\mathbf{y}\mathbf{y}^\top]=\sigma_{\mathrm{data}}^2\mathbf{I}$，$\mathbf{y}$ 与 $\mathbf{n}$ 不相关。在标量线性估计族 $\hat{\mathbf{y}}=a\mathbf{x}$ 中最小化均方误差

$$
J(a)=\mathbb{E}\left[\|\mathbf{y}-a\mathbf{x}\|_2^2\right].
$$

展开并对 $a$ 求导令其为零：

$$
\begin{aligned}
J(a)
&= \mathbb{E}\left[
\mathbf{y}^\top\mathbf{y}
-2a\,\mathbf{y}^\top\mathbf{x}
+a^2\mathbf{x}^\top\mathbf{x}
\right],\\
\frac{\mathrm{d}J}{\mathrm{d}a}
&= -2\mathbb{E}[\mathbf{y}^\top\mathbf{x}]
+2a\,\mathbb{E}[\mathbf{x}^\top\mathbf{x}]
=0,
\end{aligned}
$$

得 $a=\mathbb{E}[\mathbf{y}^\top\mathbf{x}]/\mathbb{E}[\mathbf{x}^\top\mathbf{x}]$。利用 $\mathbf{x}=\mathbf{y}+\mathbf{n}$ 以及 $\mathbf{y}$ 与 $\mathbf{n}$ 不相关，

$$
\begin{aligned}
\mathbb{E}[\mathbf{y}^\top\mathbf{x}]
&= \mathbb{E}[\mathbf{y}^\top\mathbf{y}]
=d\sigma_{\mathrm{data}}^2,\\
\mathbb{E}[\mathbf{x}^\top\mathbf{x}]
&= \mathbb{E}[\mathbf{y}^\top\mathbf{y}]
+\mathbb{E}[\mathbf{n}^\top\mathbf{n}]
=d(\sigma_{\mathrm{data}}^2+\sigma^2).
\end{aligned}
$$

维度因子 $d$ 消去，得到

$$
a = \frac{\sigma_{\mathrm{data}}^2}{\sigma_{\mathrm{data}}^2+\sigma^2}.
$$

当 $F_\theta\equiv\mathbf{0}$ 时 $D_\theta(\mathbf{x},\sigma)=c_{\mathrm{skip}}(\sigma)\,\mathbf{x}$，可见式 (9) 中的 $c_{\mathrm{skip}}(\sigma)$ 正是该线性估计的最优系数。

## 6. 时间步

回到采样阶段：式 (4)–(6) 给出的是连续 ODE，实际数值积分需要将其离散为有限步 $t_N\to t_{N-1}\to\cdots\to t_0=0$。令 $t_i=\sigma^{-1}(\sigma_i)$，EDM 在噪声级上采用 $\rho$ 幂次插值日程：

$$
\sigma_i = \begin{cases}
\left(
\sigma_{\min}^{1/\rho}
+\dfrac{i-1}{N-1}
\left(\sigma_{\max}^{1/\rho}-\sigma_{\min}^{1/\rho}\right)
\right)^{\rho}
& i\in\{1,\ldots,N\},\\[1em]
0 & i=0.
\end{cases}
\tag{10}
$$

较大的 $\rho$ 会把更多离散步集中在小噪声区间（细化高频细节），而在大噪声区间取更大步长。EDM 取 $\rho=7$，rfd3 [@butcher2025novo] 同样取 $\rho=7$。

## 7. $\sigma_{\mathrm{data}}$

预条件系数式 (9) 全部依赖数据集的标准差 $\sigma_{\mathrm{data}}$。对于归一化到 $[-1,1]$ 的图像数据集，常用两种粗估：

- 若假设像素值服从 $[-1,1]$ 上的均匀分布，标准差为 $\sqrt{(b-a)^2/12}=\sqrt{1/3}\approx 0.577$；
- 若假设服从零均值正态分布，按 $2\sigma$ 原则有 $2\sigma_{\mathrm{data}}=1$，即 $\sigma_{\mathrm{data}}=0.5$。

## 8. 训练时的 $\sigma$ 采样

最后，为了计算训练目标式 (8) 中的期望 $\mathbb{E}_{\sigma,\mathbf{y},\mathbf{n}}$，还需确定训练时噪声级 $\sigma$ 的采样分布。EDM 采用对数正态分布，将训练预算集中在中等与细粒度去噪区间：

$$
\begin{aligned}
\log\sigma
&\sim P_{\mathrm{mean}}+P_{\mathrm{std}}\,\epsilon,\\
\sigma
&\sim\exp(P_{\mathrm{mean}}+P_{\mathrm{std}}\,\epsilon),
\end{aligned}
\qquad
\epsilon\sim\mathcal{N}(0,1).
\tag{11}
$$

其中 $e^{P_{\mathrm{mean}}}$ 对应模型重点精修的噪声尺度。常见参数配置如下：

- EDM（图像）：取 $P_{\mathrm{mean}}=-1.2$、$P_{\mathrm{std}}=1.2$。$1\sigma$ 范围为 $[e^{-2.4},e^{0}]\approx[0.0907,1]$，$2\sigma$ 范围为 $[e^{-3.6},e^{1.2}]\approx[0.027,3.32]$。
- rfd3（蛋白质）：取 $P_{\mathrm{mean}}=-1.2$、$P_{\mathrm{std}}=1.5$。$1\sigma$ 范围为 $[e^{-2.7},e^{0.3}]\approx[0.067,1.35]$，$2\sigma$ 范围为 $[e^{-4.2},e^{1.8}]\approx[0.015,6.05]$。

由于蛋白质坐标的取值范围并非 $[-1,1]$，rfd3 结合上一节的数据尺度 $\sigma_{\mathrm{data}}$，将训练噪声调度进一步缩放为

$$
\sigma
\sim
\sigma_{\mathrm{data}}
\exp(P_{\mathrm{mean}}+P_{\mathrm{std}}\,\epsilon),
$$

以匹配数据的真实量级。
