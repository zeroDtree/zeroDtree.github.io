---
title: 矩阵乘法
tags:
  - 线性代数
---

## 前置

- [[math/linear-algebra/matrix]]

## 性质

> [!proposition] 矩阵乘积的逐元与外积展开
> 1. $(X_1X_2\cdots X_n)_{i_0i_n}=\sum_{i_1=1}^{p_1}\cdots\sum_{i_{n-1}=1}^{p_{n-1}}(X_1)_{i_0i_1}(X_2)_{i_1i_2}\cdots(X_n)_{i_{n-1}i_n}.$
> 2. $AB=\sum_{i=1}^p a_i b_i^T.$
> 3. $ABC=\sum_{i=1}^p\sum_{j=1}^q b_{ij}\,a_i c_j^T.$
> 4. $AX_1X_2\cdots X_nB=\sum_{i_0=1}^{p_0}\sum_{i_1=1}^{p_1}\cdots\sum_{i_n=1}^{p_n}(X_1)_{i_0i_1}(X_2)_{i_1i_2}\cdots(X_n)_{i_{n-1}i_n}\,a_{i_0}b_{i_n}^T=\sum_{i_0=1}^{p_0}\sum_{i_n=1}^{p_n}(X_1X_2\cdots X_n)_{i_0i_n}\,a_{i_0}b_{i_n}^T.$
>
> > [!note]- 证明
> > **性质 1：** 设 $X_k\in F^{p_{k-1}\times p_k}\ (1\le k\le n)$，对 $n$ 用数学归纳法：
> > - 当 $n=1$ 时，$(X_1)_{i_0i_1}$ 显然成立（此时无中间求和指标）。
> > - 假设对 $n-1$ 成立，则由矩阵乘法定义，
> >
> > $$
> > \begin{aligned}
> > (X_1\cdots X_{n-1}X_n)_{i_0i_n}
> > &=\sum_{i_{n-1}=1}^{p_{n-1}}(X_1\cdots X_{n-1})_{i_0i_{n-1}}(X_n)_{i_{n-1}i_n} \\
> > &=\sum_{i_1=1}^{p_1}\cdots\sum_{i_{n-1}=1}^{p_{n-1}}(X_1)_{i_0i_1}(X_2)_{i_1i_2}\cdots(X_n)_{i_{n-1}i_n}.
> > \end{aligned}
> > $$
> >
> > **性质 2：** 由分块矩阵乘法，
> >
> > $$
> > AB=[a_1\ a_2\ \cdots\ a_p]
> > \begin{bmatrix}
> > b_1^T\\
> > b_2^T\\
> > \vdots\\
> > b_p^T
> > \end{bmatrix}
> > =\sum_{i=1}^p a_i b_i^T.
> > $$
> >
> > **性质 3：** 记 $e_1,\dots,e_q$ 为 $F^q$ 的标准基列向量，则 $B$ 的第 $i$ 行可写为 $b_i^T=\sum_{j=1}^q b_{ij}e_j^T$，且 $e_j^T C=c_j^T$。结合性质 2 有
> >
> > $$
> > \begin{aligned}
> > ABC
> > &=(AB)C
> > =\left(\sum_{i=1}^p a_i b_i^T\right)C \\
> > &=\sum_{i=1}^p a_i\left(\sum_{j=1}^q b_{ij}e_j^T\right)C \\
> > &=\sum_{i=1}^p\sum_{j=1}^q b_{ij}\,a_i(e_j^T C) \\
> > &=\sum_{i=1}^p\sum_{j=1}^q b_{ij}\,a_i c_j^T.
> > \end{aligned}
> > $$
> >
> > **性质 4：** 设 $A\in F^{m\times p_0}$，$X_k\in F^{p_{k-1}\times p_k}\ (1\le k\le n)$，$B\in F^{p_n\times r}$，其中 $a_{i_0}=A_{:,i_0}\in F^{m\times 1}$ 是 $A$ 的第 $i_0$ 列，$b_{i_n}^T=B_{i_n,:}\in F^{1\times r}$ 是 $B$ 的第 $i_n$ 行。
> >
> > 令 $M=X_1X_2\cdots X_n\in F^{p_0\times p_n}$。对 $AMB$ 应用性质 3，并代入性质 1 的展开式，即得
> >
> > $$
> > \begin{aligned}
> > AX_1X_2\cdots X_nB
> > &=AMB
> > =\sum_{i_0=1}^{p_0}\sum_{i_n=1}^{p_n} M_{i_0i_n}\,a_{i_0}b_{i_n}^T \\
> > &=\sum_{i_0=1}^{p_0}\sum_{i_1=1}^{p_1}\cdots\sum_{i_n=1}^{p_n}(X_1)_{i_0i_1}(X_2)_{i_1i_2}\cdots(X_n)_{i_{n-1}i_n}\,a_{i_0}b_{i_n}^T.
> > \end{aligned}
> > $$

---

## 记号说明

设
$$
A\in F^{m\times p},\qquad B\in F^{p\times q},\qquad C\in F^{q\times n}.
$$

把 $A$ 按列分块：
$$
A=[a_1\ a_2\ \cdots\ a_p],
\qquad a_i\in F^{m\times 1},
$$
其中 $a_i=A_{:,i}$ 是 $A$ 的第 $i$ 列。

把 $B$ 按行分块：
$$
B=\begin{bmatrix}
b_1^T\\
b_2^T\\
\vdots\\
b_p^T
\end{bmatrix},
\qquad b_i^T\in F^{1\times q},
$$
其中 $b_i^T=B_{i,:}$ 是 $B$ 的第 $i$ 行。

把 $C$ 按行分块：
$$
C=\begin{bmatrix}
c_1^T\\
c_2^T\\
\vdots\\
c_q^T
\end{bmatrix},
\qquad c_j^T\in F^{1\times n},
$$
其中 $c_j^T=C_{j,:}$ 是 $C$ 的第 $j$ 行。

并记
$$
B=(b_{ij}),\qquad 1\le i\le p,\ 1\le j\le q.
$$
