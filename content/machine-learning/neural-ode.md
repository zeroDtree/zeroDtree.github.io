---
title: Neural ODE
tags:
  - 机器学习
  - 生成模型
date: 2026-11-25
---

## 前置

- [[machine-learning/normalizing-flow]]

# Neural ODEs

_神经常微分方程_（Neural ODEs, NODEs）是离散 NF 在层数 $L\to\infty$、步长 $\Delta t\to0$ 时的连续极限。

残差流单层映射为

$$
\mathbf{x}_{k+1}=\mathbf{x}_k+\mathbf{v}_{\phi_k}(\mathbf{x}_k,k)
\tag{1}
$$

视为欧拉离散化并取 $\Delta t\to0$，得连续动力学

$$
\frac{\mathrm{d}\mathbf{x}}{\mathrm{d}t}=\mathbf{v}_\phi(\mathbf{x}_t,t),
\qquad t\in[0,T]
\tag{2}
$$

- _离散 NF_：有限可逆映射链，样本轨迹为折线
- _连续 CNF_：沿速度场 $\mathbf{v}_\phi$ 的积分曲线平滑演化

## 瞬时换元公式

设 $\mathbf{x}_t$ 的密度为 $p(\mathbf{x}_t,t)$，且 $\frac{\mathrm{d}\mathbf{x}}{\mathrm{d}t}=\mathbf{v}_\phi(\mathbf{x}_t,t)$。设 $\mathbf{v}_\phi(\cdot,t)\in C^1$，且 ODE 解存在唯一。

将 ODE 的欧拉步视为残差流单层

$$
\mathbf{x}_{t+\Delta t}=\mathbf{x}_t+\Delta t\,\mathbf{v}_\phi(\mathbf{x}_t,t)
\tag{3}
$$

对其应用单层换元公式：

$$
\ln p(\mathbf{x}_{t+\Delta t},t+\Delta t)
=
\ln p(\mathbf{x}_t,t)
-
\ln\left|\det\left(\mathbf{I}+\Delta t\frac{\partial\mathbf{v}_\phi}{\partial\mathbf{x}}\right)\right|
\tag{4}
$$

利用一阶展开 $\ln\left|\det(\mathbf{I}+\Delta t\mathbf{A})\right|=\Delta t\operatorname{tr}(\mathbf{A})+o(\Delta t)$，并取 $\mathbf{A}=\frac{\partial\mathbf{v}_\phi}{\partial\mathbf{x}}$、$\operatorname{tr}(\mathbf{A})=\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi$，得

$$
\frac{\ln p(\mathbf{x}_{t+\Delta t},t+\Delta t)-\ln p(\mathbf{x}_t,t)}{\Delta t}
=
-\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi(\mathbf{x}_t,t)+o(1)
\tag{5}
$$

令 $\Delta t\to0$，沿样本轨迹的*瞬时变量代换*为

$$
\frac{\mathrm{d}\ln p(\mathbf{x}_t,t)}{\mathrm{d}t}
=
-\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi(\mathbf{x}_t,t)
\tag{6}
$$

在 $[0,T]$ 上积分，终点对数密度为

$$
\ln p_\phi(\mathbf{x}_T,T)
=
\ln p_{\mathrm{prior}}(\mathbf{x}_0,0)
-
\int_0^T\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi(\mathbf{x}_t,t)\,\mathrm{d}t
\tag{7}
$$

## 训练目标

_训练目标_（MLE）：

$$
\begin{aligned}
\mathcal{L}_{\mathrm{NODE}}(\phi)
&:=
\mathbb{E}_{\mathbf{x}\sim p_{\mathrm{data}}(\mathbf{x})}\left[\ln p_\phi(\mathbf{x},T)\right] \\
&=
\mathbb{E}_{\mathbf{x}\sim p_{\mathrm{data}}(\mathbf{x})}
\left[
\ln p_{\mathrm{prior}}(\mathbf{x}_0,0)
-
\int_0^T\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi(\mathbf{x}_t,t)\,\mathrm{d}t
\right] \\
&=
\mathbb{E}_{\mathbf{x}\sim p_{\mathrm{data}}(\mathbf{x})}
\left[
\ln p_{\mathrm{prior}}\!\left(
\mathbf{x}_T-\int_0^T\mathbf{v}_\phi(\mathbf{x}_s,s)\,\mathrm{d}s
,\,0
\right)
-
\int_0^T\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi(\mathbf{x}_t,t)\,\mathrm{d}t
\right]
\end{aligned}
\tag{8}
$$

>[!note]
> 其中数据点 $\mathbf{x}=\mathbf{x}_T$；$\mathbf{x}_t$ 为以 $\mathbf{x}_T=\mathbf{x}$ 为终值沿 ODE 反向积分（$t:T\to0$）得到的轨迹，$\mathbf{x}_0=\mathbf{x}_T-\int_0^T\mathbf{v}_\phi(\mathbf{x}_s,s)\,\mathrm{d}s$ 为其在 $t=0$ 的落点。与 NF 一样，训练无需从先验采样：只需在数据分布上采样，再沿 ODE 反向积分即得对数似然。


## 离散与连续对称性

| 维度     | 离散 NF                                                                                                                                                            | Neural ODE / CNF                                                                                                           |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| 累加机制 | $\sum$                                                                                                                                                             | $\int$                                                                                                                     |
| 空间度量 | $\ln\lvert\det\frac{\partial\mathbf{f}_k(\mathbf{x}_k)}{\partial\mathbf{x}_k}\rvert$                                                                               | $\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi=\operatorname{tr}\left(\frac{\partial\mathbf{v}_\phi}{\partial\mathbf{x}}\right)$ |
| 对数似然 | $\ln p_\phi(\mathbf{x}_L)=\ln p_{\mathrm{prior}}(\mathbf{x}_0)-\sum_{k=0}^{L-1}\ln\lvert\det\frac{\partial\mathbf{f}_k(\mathbf{x}_k)}{\partial\mathbf{x}_k}\rvert$ | $\ln p_\phi(\mathbf{x}_T,T)=\ln p_{\mathrm{prior}}(\mathbf{x}_0,0)-\int_0^T\nabla\cdot\mathbf{v}_\phi\,\mathrm{d}t$        |


## 高效散度估计

散度等价于 Jacobian 的迹：

$$
\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi
=
\operatorname{tr}\left(\frac{\partial\mathbf{v}_\phi}{\partial\mathbf{x}}\right)
\tag{10}
$$

显式构造并求迹 $\mathbf{J}=\frac{\partial\mathbf{v}_\phi}{\partial\mathbf{x}}\in\mathbb{R}^{D\times D}$ 需要 $O(D^2)$ 计算与存储。由 [[machine-learning/stochastic-estimation/trace#随机矩阵的 Hutchinson 迹估计|随机矩阵的 Hutchinson 迹估计]]（取 $\mathbf{A}=\mathbf{J}$），对与状态独立的探针 $\boldsymbol\epsilon$（满足 $\mathbb{E}[\boldsymbol\epsilon\boldsymbol\epsilon^\top]=\mathbf{I}_D$，如 Rademacher 或标准高斯探针）有

$$
\mathbb{E}\left[\boldsymbol\epsilon^\top\mathbf{J}\boldsymbol\epsilon\right]
=
\operatorname{tr}(\mathbf{J})
=
\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi
$$

即 $\boldsymbol\epsilon^\top\mathbf{J}\boldsymbol\epsilon$ 是散度的无偏估计，可由一次向量–Jacobian 乘积（自动微分）计算，无需显式构造 $\mathbf{J}$。详细推导见 [[machine-learning/neural-ode#附录 C：Hutchinson 随机迹估计|附录 C]]。

## 附录 B：行列式一阶展开与迹–散度

> [!proposition] 行列式一阶展开与迹–散度恒等式
> 设 $\mathbf{A}\in\mathbb{R}^{D\times D}$ 固定，且 $\Delta t$ 充分小使 $\mathbf{I}+\Delta t\mathbf{A}$ 可逆。则
>
> $$
> \ln\left|\det(\mathbf{I}+\Delta t\mathbf{A})\right|=\Delta t\,\operatorname{tr}(\mathbf{A})+o(\Delta t).
> $$
>
> 特别地，若 $\mathbf{A}=\frac{\partial\mathbf{v}_\phi}{\partial\mathbf{x}}$，则 $\operatorname{tr}(\mathbf{A})=\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi$，从而
>
> $$
> \ln\left|\det\left(\mathbf{I}+\Delta t\frac{\partial\mathbf{v}_\phi}{\partial\mathbf{x}}\right)\right|
> =
> \Delta t\,\nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi+o(\Delta t).
> $$
>
> > [!note]- 证明
> > _第一步（行列式一阶展开）。_
> > 对可逆矩阵 $\mathbf{X}$，行列式微分公式给出
> >
> > $$
> > \mathrm{d}\left|\mathbf{X}\right|=\left|\mathbf{X}\right|\operatorname{tr}(\mathbf{X}^{-1}\mathrm{d}\mathbf{X}).
> > $$
> >
> > 于是
> >
> > $$
> > \mathrm{d}\ln\left|\det\mathbf{X}\right|
> > =
> > \frac{1}{\left|\mathbf{X}\right|}\mathrm{d}\left|\mathbf{X}\right|
> > =
> > \operatorname{tr}(\mathbf{X}^{-1}\mathrm{d}\mathbf{X}).
> > $$
> >
> > 取 $\mathbf{X}=\mathbf{I}+\Delta t\mathbf{A}$。因 $\mathbf{A}$ 不随 $\Delta t$ 变化，有 $\mathrm{d}\mathbf{X}=\mathbf{A}\,\mathrm{d}(\Delta t)$，故
> >
> > $$
> > \frac{\mathrm{d}}{\mathrm{d}(\Delta t)}\ln\left|\det(\mathbf{I}+\Delta t\mathbf{A})\right|
> > =
> > \operatorname{tr}\left((\mathbf{I}+\Delta t\mathbf{A})^{-1}\mathbf{A}\right).
> > $$
> >
> > 在 $\Delta t=0$ 处取值：
> >
> > $$
> > \left.\frac{\mathrm{d}}{\mathrm{d}(\Delta t)}\ln\left|\det(\mathbf{I}+\Delta t\mathbf{A})\right|\right|_{\Delta t=0}
> > =
> > \operatorname{tr}(\mathbf{A}).
> > $$
> >
> > 又 $\ln\left|\det\mathbf{I}\right|=0$，由一元 Taylor 一阶展开得
> >
> > $$
> > \ln\left|\det(\mathbf{I}+\Delta t\mathbf{A})\right|
> > =
> > \Delta t\,\operatorname{tr}(\mathbf{A})+o(\Delta t).
> > $$
> >
> > _第二步（迹等于散度）。_
> > 令 $\mathbf{A}=\frac{\partial\mathbf{v}_\phi}{\partial\mathbf{x}}$。按分量，
> >
> > $$
> > \operatorname{tr}(\mathbf{A})
> > =
> > \sum_{i=1}^D A_{ii}
> > =
> > \sum_{i=1}^D\frac{\partial(\mathbf{v}_\phi)_i(\mathbf{x})}{\partial x_i}
> > =
> > \nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi.
> > $$
> >
> > 两步合并即得命题结论。此处将 $\mathbf{A}$ 视为固定状态 $\mathbf{x}$ 处的局部雅可比；对 CNF，这正是固定时刻、固定状态下欧拉步的局部一阶展开。

## 附录 C：Hutchinson 随机迹估计

设 $\mathbf{J}(\mathbf{x})=\frac{\partial\mathbf{v}_\phi(\mathbf{x},t)}{\partial\mathbf{x}}\in\mathbb{R}^{D\times D}$ 为固定状态处的 Jacobian。取随机探针 $\boldsymbol\epsilon\in\mathbb{R}^D$，要求它与状态独立且满足

$$
\mathbb{E}[\boldsymbol\epsilon]=\mathbf{0},
\qquad
\mathbb{E}[\boldsymbol\epsilon\boldsymbol\epsilon^\top]=\mathbf{I}_D.
$$

第二式等价于分量满足 $\mathbb{E}[\epsilon_i\epsilon_j]=\delta_{ij}$。常见选择有：

- Rademacher 探针：各分量独立且等概率取 $\pm1$；
- 标准高斯探针：$\boldsymbol\epsilon\sim\mathcal{N}(\mathbf{0},\mathbf{I}_D)$。

> [!proposition] Hutchinson 迹估计
> 设 $\mathbf{A}\in\mathbb{R}^{D\times D}$ 固定，$\boldsymbol\epsilon$ 与 $\mathbf{A}$ 独立且满足 $\mathbb{E}[\boldsymbol\epsilon\boldsymbol\epsilon^\top]=\mathbf{I}_D$。则
>
> $$
> \mathbb{E}\left[\boldsymbol\epsilon^\top\mathbf{A}\boldsymbol\epsilon\right]
> =
> \operatorname{tr}(\mathbf{A}).
> $$
>
> 特别地，取 $\mathbf{A}=\mathbf{J}(\mathbf{x})$ 得
>
> $$
> \mathbb{E}\left[\boldsymbol\epsilon^\top\mathbf{J}(\mathbf{x})\boldsymbol\epsilon\right]
> =
> \operatorname{tr}(\mathbf{J}(\mathbf{x}))
> =
> \nabla_{\mathbf{x}}\cdot\mathbf{v}_\phi(\mathbf{x},t).
> $$
>
> > [!note]- 证明
> > 由 $\boldsymbol\epsilon^\top\mathbf{A}\boldsymbol\epsilon=\sum_{i,j=1}^D A_{ij}\epsilon_i\epsilon_j$ 与期望的线性性，
> >
> > $$
> > \mathbb{E}\left[\boldsymbol\epsilon^\top\mathbf{A}\boldsymbol\epsilon\right]
> > =
> > \sum_{i,j=1}^D A_{ij}\,\mathbb{E}[\epsilon_i\epsilon_j]
> > =
> > \sum_{i,j=1}^D A_{ij}\delta_{ij}
> > =
> > \sum_{i=1}^D A_{ii}
> > =
> > \operatorname{tr}(\mathbf{A}).
> > $$
> >
> > 取 $\mathbf{A}=\mathbf{J}(\mathbf{x})$ 时，$A_{ii}=\partial(\mathbf{v}_\phi)_i/\partial x_i$，求和即得散度。一般随机矩阵 $\mathbf{A}$（与探针独立）的版本见 [[machine-learning/stochastic-estimation/trace#随机矩阵的 Hutchinson 迹估计|随机矩阵的 Hutchinson 迹估计]]。

> [!proposition] 随机二次型的方向导数表示
> 设 $\mathbf{v}:\mathbb{R}^D\to\mathbb{R}^D$ 可微，$\mathbf{J}(\mathbf{x})=\frac{\partial\mathbf{v}(\mathbf{x})}{\partial\mathbf{x}}$，$\boldsymbol\epsilon\in\mathbb{R}^D$。记 $g(\mathbf{x})=\boldsymbol\epsilon^\top\mathbf{v}(\mathbf{x})$，则
>
> $$
> \boldsymbol\epsilon^\top\mathbf{J}(\mathbf{x})\boldsymbol\epsilon
> =
> \boldsymbol\epsilon^\top\nabla_{\mathbf{x}}g(\mathbf{x}).
> $$
>
> > [!note]- 证明
> > 由 $\mathrm{d}\mathbf{v}=\mathbf{J}(\mathbf{x})\,\mathrm{d}\mathbf{x}$，
> >
> > $$
> > \mathrm{d}g
> > =
> > \boldsymbol\epsilon^\top\mathrm{d}\mathbf{v}
> > =
> > \boldsymbol\epsilon^\top\mathbf{J}(\mathbf{x})\,\mathrm{d}\mathbf{x}.
> > $$
> >
> > 另一方面，标量微分规则给出 $\mathrm{d}g=(\nabla_{\mathbf{x}}g)^\top\mathrm{d}\mathbf{x}$（见 [[machine-learning/matrix-differential-calculus|矩阵微分演算]]）。比较 $\mathrm{d}\mathbf{x}$ 的系数得
> > $\nabla_{\mathbf{x}}g=\mathbf{J}(\mathbf{x})^\top\boldsymbol\epsilon$，故
> >
> > $$
> > \boldsymbol\epsilon^\top\nabla_{\mathbf{x}}g
> > =
> > \boldsymbol\epsilon^\top\mathbf{J}(\mathbf{x})^\top\boldsymbol\epsilon
> > =
> > \left(\boldsymbol\epsilon^\top\mathbf{J}(\mathbf{x})\boldsymbol\epsilon\right)^\top
> > =
> > \boldsymbol\epsilon^\top\mathbf{J}(\mathbf{x})\boldsymbol\epsilon
> > $$
> >
> > （标量等于其转置）。

因此，实际计算时只需对 $g(\mathbf{x})=\boldsymbol\epsilon^\top\mathbf{v}_\phi(\mathbf{x},t)$ 做一次反向模式自动微分，得到 $\nabla_{\mathbf{x}}g=\mathbf{J}^\top\boldsymbol\epsilon$，再与 $\boldsymbol\epsilon$ 作内积即得 $\boldsymbol\epsilon^\top\mathbf{J}\boldsymbol\epsilon$；无需显式构造 $\mathbf{J}$。
