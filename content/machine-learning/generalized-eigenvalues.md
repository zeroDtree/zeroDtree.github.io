---
title: 广义特征值问题（GEP）
tags:
  - 线性代数
  - 最优化
  - 机器学习
date: 2026-11-22
---

## 前置

- [[machine-learning/lagrange-multipliers|拉格朗日乘子法]]
- [[machine-learning/matrix-differential-calculus|矩阵微分演算]]
- [[machine-learning/matrix-decompositions/cholesky-decomposition]]

## 目标

给定实对称矩阵 $A$ 与正定矩阵 $B$，求

$$
A\mathbf{w}=\lambda B\mathbf{w},
\qquad \mathbf{w}\ne\mathbf{0}
$$

的特征值与特征向量。$B=I$ 时退化为标准对称特征值问题。下面假设 $B\succ0$，$B$ 奇异的情形单独处理。

## 定义与记号

设 $A,B\in\mathbb{R}^{d\times d}$ 实对称，$B\succ0$。若 $\lambda\in\mathbb{R}$ 与非零 $\mathbf{w}$ 满足

$$
A\mathbf{w}=\lambda B\mathbf{w},
$$

则称 $\lambda$ 为广义特征值，$\mathbf{w}$ 为对应的广义特征向量；$A-\lambda B$ 称为矩阵铅笔。

$B$ 定义内积与范数

$$
\langle\mathbf{u},\mathbf{v}\rangle_B=\mathbf{u}^\top B\mathbf{v},
\qquad
\|\mathbf{u}\|_B=\sqrt{\langle\mathbf{u},\mathbf{u}\rangle_B}.
$$

若 $\mathbf{v}_i^\top B\mathbf{v}_j=\delta_{ij}$，称向量组为 $B$-标准正交；矩阵形式为 $W^\top BW=I_m$。

## 白化与标准特征值问题

> [!proposition] 一般白化
> 设 $A$ 实对称，$B\succ0$，取可逆矩阵 $S$ 满足 $B=SS^\top$。令
>
> $$
> \mathbf{u}=S^\top\mathbf{w},
> \qquad
> \tilde A=S^{-1}AS^{-\top}.
> $$
>
> 则 $\mathbf{w}\mapsto\mathbf{u}$ 是双射，$\tilde A$ 对称，且
>
> $$
> \mathbf{w}_i^\top B\mathbf{w}_j=\mathbf{u}_i^\top\mathbf{u}_j,
> \qquad
> \mathbf{w}_j^\top A\mathbf{w}_j=\mathbf{u}_j^\top\tilde A\mathbf{u}_j.
> $$
>
> 因此 $B$-标准正交约束等价于 $\mathbf{u}_i^\top\mathbf{u}_j=\delta_{ij}$；$\tilde A\succeq0\iff A\succeq0$。
>
> > [!note]- 证明
> > 由 $B=SS^\top$，
> >
> > $$
> > \mathbf{w}_i^\top B\mathbf{w}_j
> > =\mathbf{w}_i^\top SS^\top\mathbf{w}_j
> > =(S^\top\mathbf{w}_i)^\top(S^\top\mathbf{w}_j)
> > =\mathbf{u}_i^\top\mathbf{u}_j.
> > $$
> >
> > 又
> >
> > $$
> > \mathbf{w}_j^\top A\mathbf{w}_j
> > =\mathbf{u}_j^\top S^{-1}AS^{-\top}\mathbf{u}_j
> > =\mathbf{u}_j^\top\tilde A\mathbf{u}_j.
> > $$
> >
> > 且 $\tilde A^\top=S^{-1}A^\top S^{-\top}=\tilde A$。对任意 $\mathbf{z}$，
> >
> > $$
> > \mathbf{z}^\top\tilde A\mathbf{z}
> > =(S^{-\top}\mathbf{z})^\top A(S^{-\top}\mathbf{z}),
> > $$
> >
> > 因 $S^{-\top}$ 可逆，故 $\tilde A\succeq0\iff A\succeq0$。$\square$

> [!proposition] 与标准特征值问题等价
> 沿用上述记号。对非零 $\mathbf{w}$，令 $\mathbf{u}=S^\top\mathbf{w}$，则
>
> $$
> A\mathbf{w}=\lambda B\mathbf{w}
> \iff
> \tilde A\mathbf{u}=\lambda\mathbf{u}.
> $$
>
> 若 $\tilde A=Q\Lambda Q^\top$，则 $\mathbf{v}_j=S^{-\top}\mathbf{q}_j$ 是 $(A,B)$ 的 $B$-标准正交特征向量：
>
> $$
> A\mathbf{v}_j=\lambda_jB\mathbf{v}_j,
> \qquad
> \mathbf{v}_i^\top B\mathbf{v}_j=\delta_{ij}.
> $$
>
> > [!note]- 证明
> > 由 $B=SS^\top$，在 $A\mathbf{w}=\lambda B\mathbf{w}$ 两边左乘 $S^{-1}$：
> >
> > $$
> > \begin{aligned}
> > A\mathbf{w}=\lambda B\mathbf{w}
> > &\iff S^{-1}A\mathbf{w}
> > =\lambda S^{-1}SS^\top\mathbf{w} \\
> > &\iff S^{-1}A\mathbf{w}
> > =\lambda S^\top\mathbf{w}
> > =\lambda\mathbf{u} \\
> > &\iff S^{-1}AS^{-\top}\mathbf{u}
> > =\lambda\mathbf{u} \\
> > &\iff \tilde A\mathbf{u}
> > =\lambda\mathbf{u}.
> > \end{aligned}
> > $$
> >
> > $$
> > \begin{aligned}
> > \mathbf{v}_j&:=S^{-\top}\mathbf{q}_j,\\
> > \tilde A\mathbf{q}_j&=\lambda_j\mathbf{q}_j,\\
> > S^{-1}AS^{-\top}\mathbf{q}_j&=\lambda_j\mathbf{q}_j,\\
> > AS^{-\top}\mathbf{q}_j&=\lambda_j S\mathbf{q}_j,\\
> > A\mathbf{v}_j&=\lambda_j S\mathbf{q}_j
> > =\lambda_j SS^\top\mathbf{v}_j
> > =\lambda_j B\mathbf{v}_j.
> > \end{aligned}
> > $$
> >
> > 且
> >
> > $$
> > \mathbf{v}_i^\top B\mathbf{v}_j
> > =\mathbf{q}_i^\top S^{-1}SS^\top S^{-\top}\mathbf{q}_j
> > =\delta_{ij}. \quad\square
> > $$

令 $V=S^{-\top}Q$，则

$$
\begin{aligned}
V^\top BV&=Q^\top S^{-1}SS^\top S^{-\top}Q=Q^\top Q=I_d,\\
V^\top AV&=Q^\top S^{-1}AS^{-\top}Q=Q^\top\tilde A Q=\Lambda,\\
A&=S\tilde A S^\top
=SQ\Lambda Q^\top S^\top
=BV\Lambda V^\top B.
\end{aligned}
$$

取对称平方根 $S=B^{1/2}$，得到 $\tilde A=B^{-1/2}AB^{-1/2}$ 与 $V=B^{-1/2}Q$。

取 Cholesky 分解 $B=LL^\top$，则 $S=L$，

$$
C=L^{-1}AL^{-\top}=Q\Lambda Q^\top,
\qquad
W=L^{-\top}Q,
$$

且 $W^\top BW=I_d$、$W^\top AW=\Lambda$。计算时对 $C$ 做对称特征值分解，再回代 $\mathbf{w}=L^{-\top}\mathbf{q}$。

## 谱性质与退化情形

本节先说明 $B\succ0$ 时的谱性质，再处理 $B$ 半正定但奇异的情形，最后给出数值求解建议。

### $B\succ0$：谱定理

由前两节的等价性，$\tilde A$ 实对称，所以全部广义特征值为实数；对应的特征向量 $\mathbf{v}_1,\ldots,\mathbf{v}_d$ 可取为 $B$-标准正交基，即

$$
\mathbf{v}_i^\top B\mathbf{v}_j=\delta_{ij}.
$$

若 $\lambda_i\ne\lambda_j$，由 $A$ 对称，

$$
\lambda_i\mathbf{v}_i^\top B\mathbf{v}_j
=(A\mathbf{v}_i)^\top\mathbf{v}_j
=\mathbf{v}_i^\top A\mathbf{v}_j
=\lambda_j\mathbf{v}_i^\top B\mathbf{v}_j.
$$

故 $\mathbf{v}_i^\top B\mathbf{v}_j=0$。

$B\succ0$ 时，$\lambda=0$ 当且仅当 $A$ 奇异。若 $\lambda=0$，则 $A\mathbf{v}=\mathbf{0}$ 有非零解；反之，若 $A\mathbf{v}=\mathbf{0}$，则 $A\mathbf{v}=0\cdot B\mathbf{v}$，取 $\lambda=0$ 即可。

### $B\succeq0$ 奇异：核方向与无穷特征值

设 $B\succeq0$ 但不可逆。若 $\mathbf{w}\in\ker B$，则 $\mathbf{w}^\top B\mathbf{w}=0$，二次型商 $\mathbf{w}^\top A\mathbf{w}/\mathbf{w}^\top B\mathbf{w}$ 的分母为零，因而没有定义。若还有 $A\mathbf{w}\ne\mathbf{0}$，方程

$$
A\mathbf{w}=\lambda B\mathbf{w}
$$

对任何有限 $\lambda$ 都无解；在矩阵铅笔 $A-\lambda B$ 的意义下，这对应 $\lambda=\infty$。若 $A\mathbf{w}=\mathbf{0}$ 同时成立，则该方向属于 $\ker A\cap\ker B$，铅笔退化，不能简单归为无穷特征值。

### 压缩到 $\operatorname{range}(B)$

> [!proposition] 值域与正特征子空间
> 设 $B\in\mathbb{R}^{d\times d}$ 实对称半正定，$r=\operatorname{rank}B$。把 $B$ 的特征分解按非零与零特征值分块：
>
> $$
> B=
> \begin{bmatrix}P_r & P_0\end{bmatrix}
> \begin{bmatrix}M^2 & 0\\
> 0 & 0\end{bmatrix}
> \begin{bmatrix}P_r^\top\\
> P_0^\top\end{bmatrix}
> =P_rM^2P_r^\top+P_0\,0\,P_0^\top
> =P_rM^2P_r^\top,
> $$
>
> 其中 $P_r\in\mathbb{R}^{d\times r}$ 的列是 $B$ 的非零特征值对应的标准正交特征向量，$P_0\in\mathbb{R}^{d\times(d-r)}$ 的列是零特征值对应的标准正交特征向量，$M=\operatorname{diag}(\mu_1,\ldots,\mu_r)$ 且 $\mu_i^2>0$ 为对应的非零特征值。则
>
> $$
> \operatorname{range}(B)=\operatorname{range}(P_r),
> $$
>
> 即 $\operatorname{range}(B)$ 是 $B$ 的正特征子空间。
>
> > [!note]- 证明
> > 特征向量的正交性给出
> >
> > $$
> > P_r^\top P_r=I_r,
> > \qquad
> > P_0^\top P_0=I_{d-r},
> > \qquad
> > P_r^\top P_0=0.
> > $$
> >
> > 由 $B=P_rM^2P_r^\top$，对任意 $\mathbf{x}$ 有
> >
> > $$
> > B\mathbf{x}=P_r\left(M^2P_r^\top\mathbf{x}\right),
> > $$
> >
> > 所以 $\operatorname{range}(B)\subseteq\operatorname{range}(P_r)$。
> >
> > 反过来，由 $P_r^\top P_r=I_r$，
> >
> > $$
> > BP_rM^{-2}
> > =P_rM^2P_r^\top P_rM^{-2}
> > =P_r,
> > $$
> >
> > 故 $\operatorname{range}(P_r)\subseteq\operatorname{range}(B)$。两个方向合起来即得 $\operatorname{range}(B)=\operatorname{range}(P_r)$。$\square$

$B$ 取中心化样本的协方差时，$\operatorname{range}(B)$ 是数据张成的子空间，也就是 [[machine-learning/pca|PCA]] 取全部正特征值所保留的子空间；只保留前 $k$ 个主成分时，得到的是它的子空间。以 $P_rM^{-1}$ 为基，相当于先做 PCA 投影、再按 $M^{-1}$ 白化。

> [!proposition] 压缩到 $\operatorname{range}(B)$
> 设 $A,B\in\mathbb{R}^{d\times d}$ 实对称，$B\succeq0$，$r=\operatorname{rank}B$，$B=P_rM^2P_r^\top$ 如上一命题。令
>
> $$
> A_r=M^{-1}P_r^\top AP_rM^{-1}.
> $$
>
> 则 $\mathbf{y}\mapsto P_rM^{-1}\mathbf{y}$ 是 $\mathbb{R}^r\to\operatorname{range}(B)$ 的双射，$A_r$ 实对称；对 $\mathbf{y}\ne\mathbf{0}$，
>
> $$
> \frac{\mathbf{w}^\top A\mathbf{w}}{\mathbf{w}^\top B\mathbf{w}}
> =\frac{\mathbf{y}^\top A_r\mathbf{y}}{\mathbf{y}^\top\mathbf{y}},
> \qquad
> \mathbf{w}=P_rM^{-1}\mathbf{y}.
> $$
>
> 写成 $\Phi(\mathbf{y})=\mathbf{y}^\top A_r\mathbf{y}/\mathbf{y}^\top\mathbf{y}$ 后，其驻点满足 $A_r\mathbf{y}=\lambda\mathbf{y}$，$\lambda=\Phi(\mathbf{y})$；问题归约为标准对称特征值问题。
>
> > [!note]- 证明
> > 由 $P_r^\top P_r=I_r$ 与 $M$ 可逆，$P_rM^{-1}$ 列满秩，故 $\mathbf{y}\mapsto\mathbf{w}$ 是 $\mathbb{R}^r\to\operatorname{range}(P_r)=\operatorname{range}(B)$ 的双射。
> >
> > 先展开 $\mathbf{w}^\top B\mathbf{w}$：
> >
> > $$
> > \begin{aligned}
> > \mathbf{w}^\top B\mathbf{w}
> > &=(P_rM^{-1}\mathbf{y})^\top
> > (P_rM^2P_r^\top)
> > (P_rM^{-1}\mathbf{y})\\
> > &=\mathbf{y}^\top M^{-1}P_r^\top P_rM^2P_r^\top P_rM^{-1}\mathbf{y}\\
> > &=\mathbf{y}^\top M^{-1}M^2M^{-1}\mathbf{y}
> > =\mathbf{y}^\top\mathbf{y}.
> > \end{aligned}
> > $$
> >
> > 再展开 $\mathbf{w}^\top A\mathbf{w}$：
> >
> > $$
> > \begin{aligned}
> > \mathbf{w}^\top A\mathbf{w}
> > &=(P_rM^{-1}\mathbf{y})^\top A(P_rM^{-1}\mathbf{y})\\
> > &=\mathbf{y}^\top M^{-1}P_r^\top AP_rM^{-1}\mathbf{y}\\
> > &=\mathbf{y}^\top A_r\mathbf{y}.
> > \end{aligned}
> > $$
> >
> > 由于 $A$ 对称、$M$ 为对角矩阵，
> >
> > $$
> > A_r^\top
> > =M^{-1}P_r^\top A^\top P_rM^{-1}
> > =A_r,
> > $$
> >
> > 所以 $A_r$ 实对称。两式相除即得商等式。
> >
> > 记 $\Phi(\mathbf{y})=\mathbf{y}^\top A_r\mathbf{y}/\mathbf{y}^\top\mathbf{y}$。由 $\Phi(c\mathbf{y})=\Phi(\mathbf{y})$，可在约束 $\|\mathbf{y}\|_2=1$ 下求驻点。令
> >
> > $$
> > \mathcal L=\mathbf{y}^\top A_r\mathbf{y}-\lambda(\mathbf{y}^\top\mathbf{y}-1),
> > $$
> >
> > 则
> >
> > $$
> > \nabla_{\mathbf{y}}\mathcal L=2A_r\mathbf{y}-2\lambda\mathbf{y},
> > $$
> >
> > 驻点条件给出 $A_r\mathbf{y}=\lambda\mathbf{y}$；左乘 $\mathbf{y}^\top$ 得 $\lambda=\mathbf{y}^\top A_r\mathbf{y}=\Phi(\mathbf{y})$。$A_r$ 实对称，故归约为标准对称特征值问题。$\square$
