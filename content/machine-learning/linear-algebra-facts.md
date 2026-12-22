---
title: 线性代数的结论
tags:
  - 线性代数
---

本文的向量空间的域默认都为$\mathbb{R}$

## 定义

- n阶方阵上的定义内积$\langle A,B\rangle := \operatorname{tr}(A^\top B)$
- $\operatorname{skew}(A):=(A-A^\top)/2$
- $\operatorname{sym}(A):=(A+A^\top)/2$

## 性质

1. 在 Frobenius 内积下，对称矩阵对反对称矩阵正交。
2. 方阵 $M$ 在反对称矩阵空间的正交投影为 $\operatorname{skew}(M)$
3. 方阵 $M$ 在对称矩阵空间的投影为 $\operatorname{sym}(M)$
4. 在实数域（$\mathbb{R}$）上，$W W^\top \mathbf{x} = \mathbf{0} \Longleftrightarrow W^\top \mathbf{x} = \mathbf{0}$。
5. 设$H$为实对称半正定矩阵，则 $H \mathbf{v} = \mathbf{0} \iff \mathbf{v}^\top H \mathbf{v} = 0$
6. 只要 $D$ 是一个与 $t$ 无关的常数矩阵，那么：$$\vert{}D + O(t^2)\vert{} = \vert{}D\vert{} + O(t^2)$$
7. 正交投影不增大向量的2范数：
   - $P^2=P,P^\top=P\Longrightarrow \|Px\| \leq \|x\|,\quad P \in \mathbb{R}^{N\times N},x \in \mathbb{R}^N$
8. $U\in\mathbb R^{d\times k}$，其中 $k<d$，且列向量正交归一，即 $U^\top U=I_k$,则：
   - $\|U^\top y\|_2 \leq \|y\|_2,\quad y \in \mathbb{R}^d$
   - $\|Ux\|_2 = \|x\|_2,\quad x \in \mathbb{R}^k$
9.  矩阵的谱范数等于最大奇异值：
    - $\|A\|_2 = \sigma_1$
10. 当且仅当 $U$ 的列向量是正交归一组时，在 $U$ 所生成的空间中找单位向量，完全等价于找一个单位的系数向量 $a$，再令 $x=Ua,\qquad \|a\|=1.$
11. 正定矩阵的所有对角线元素一定大于 0
12. 下三角矩阵的乘积仍为下三角矩阵
13. 可逆下三角矩阵的逆矩阵仍然是下三角矩阵。
14. 下三角矩阵乘积的对角元等于对角元之积
15. 设 $B\in\mathbb R^{d\times k}$ 且 $B^\top B=I_k$，令 $W=\operatorname{range}(B)$。映射
    $$
    f\colon\{y\in\mathbb R^k:\|y\|=1\}\longrightarrow\{v\in W:\|v\|=1\},\qquad f(y)=By
    $$
    是双射，逆映射为 $f^{-1}(v)=B^\top v$。
16. 方阵的行列式等于其所有特征值的乘积
17. 设 $F$ 是代数闭域，$A\in F^{n\times n}$，则存在可逆矩阵 $P$，使得
    $$
    P^{-1}AP
    $$
    是上三角矩阵。且
    1. 每个对角元 \(\lambda_i\) 都是 \(A\) 的特征值。
    2. \(A\) 的每个特征值都会出现在对角线上。
    3. 特征值在对角线上出现的次数，等于它的代数重数。

---

## 矩阵分解

设 $\mathbb R^N=S\oplus S^\perp$，并记到两个子空间的正交投影为 $\mathbf P_S$ 和 $\mathbf P_{S^\perp}$。它们满足

$$
\mathbf P_S+\mathbf P_{S^\perp}=\mathbf I,
\qquad
\mathbf P_S^2=\mathbf P_S,
\qquad
\mathbf P_{S^\perp}^2=\mathbf P_{S^\perp},
\qquad
\mathbf P_S\mathbf P_{S^\perp}
=\mathbf P_{S^\perp}\mathbf P_S=0.
$$

### 矩阵的正交投影分解

对任意线性算子 $M:\mathbb R^N\to\mathbb R^N$，在 $M$ 两侧插入 $\mathbf I=\mathbf P_S+\mathbf P_{S^\perp}$，可得

$$
M
=(\mathbf P_S+\mathbf P_{S^\perp})M
(\mathbf P_S+\mathbf P_{S^\perp}),
$$

即

$$
M=
\underbrace{\mathbf P_S M\mathbf P_S}_{S\to S}
+\underbrace{\mathbf P_S M\mathbf P_{S^\perp}}_{S^\perp\to S}
+\underbrace{\mathbf P_{S^\perp}M\mathbf P_S}_{S\to S^\perp}
+\underbrace{\mathbf P_{S^\perp}M\mathbf P_{S^\perp}}_{S^\perp\to S^\perp}.
$$

这四项就是 $M$ 关于分解 $\mathbb R^N=S\oplus S^\perp$ 的四个矩阵块。

### 矩阵的正交基分解

设 $\{\mathbf q_m\}_{m=1}^N$ 是 $\mathbb R^N$ 的一组标准正交基。因此有

$$
\sum_m\mathbf q_m\mathbf q_m^\top=\mathbf I.
$$

插入 $M=\mathbf I\,M\,\mathbf I$：

$$
M
=
\left(\sum_m\mathbf q_m\mathbf q_m^\top\right)
M
\left(\sum_n\mathbf q_n\mathbf q_n^\top\right)
=
\sum_{m,n}
(\mathbf q_m^\top M\mathbf q_n)\,
\mathbf q_m\mathbf q_n^\top.
$$

$M_{mn}=\mathbf q_m^\top M\mathbf q_n$ 是 $M$ 在该基下的矩阵元，$\mathbf q_m\mathbf q_n^\top$ 是对应的基矩阵。

### 两种分解的关系

取 $S$ 的一组标准正交基 $\{\mathbf q_m\}_{m\in S}$，则

$$
\mathbf P_S
=\sum_{m\in S}\mathbf q_m\mathbf q_m^\top,
\qquad
\mathbf P_{S^\perp}
=\sum_{m\notin S}\mathbf q_m\mathbf q_m^\top.
$$

把展开式的指标 $(m,n)$ 按 $S$ / $S^\perp$ 分成四组，即得上式四块。前者按单个基向量展开，后者是按子空间分块的粗粒化。
