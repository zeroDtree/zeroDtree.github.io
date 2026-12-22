---
title: Kronecker 积
tags:
  - 线性代数
---

约定：下文矩阵默认取自某个域 $F$。需要特征值或三角化时，在 $F$ 的代数闭包 $\overline{F}$ 中讨论。正定性一节取 $F=\mathbb{R}$。

Kronecker 积把左因子的每个元素乘到右因子上，拼成一个分块矩阵。若 $A\in F^{m\times n}$、$B\in F^{p\times q}$，则 $A\otimes B\in F^{mp\times nq}$。

## 定义

> [!definition] Kronecker 积
> 设 $A=(a_{ij})\in F^{m\times n}$，$B=(b_{kl})\in F^{p\times q}$。$A$ 与 $B$ 的 Kronecker 积定义为
>
> $$
> A\otimes B
> =
> \begin{pmatrix}
> a_{11}B & a_{12}B & \cdots & a_{1n}B \\
> a_{21}B & a_{22}B & \cdots & a_{2n}B \\
> \vdots & \vdots & \ddots & \vdots \\
> a_{m1}B & a_{m2}B & \cdots & a_{mn}B
> \end{pmatrix}
> \in F^{mp\times nq}.
> $$
>
> 等价地，对 $1\le i\le m$、$1\le j\le n$、$1\le k\le p$、$1\le l\le q$，
>
> $$
> (A\otimes B)_{(i-1)p+k,\,(j-1)q+l}
> =a_{ij}b_{kl}.
> $$

后文基础性质的证明都从上述元素公式出发。

> [!example]- 二阶矩阵的 Kronecker 积
> 设
>
> $$
> A=
> \begin{pmatrix}
> 1 & 2 \\
> 3 & 4
> \end{pmatrix},
> \qquad
> B=
> \begin{pmatrix}
> 0 & 5 \\
> 6 & 7
> \end{pmatrix}.
> $$
>
> 则
>
> $$
> A\otimes B
> =
> \begin{pmatrix}
> 1B & 2B \\
> 3B & 4B
> \end{pmatrix}
> =
> \begin{pmatrix}
> 0 & 5 & 0 & 10 \\
> 6 & 7 & 12 & 14 \\
> 0 & 15 & 0 & 20 \\
> 18 & 21 & 24 & 28
> \end{pmatrix}.
> $$

## 代数性质

以下各式均假定矩阵维数使相应运算有定义。

> [!property] 双线性
> 对任意标量 $\alpha$ 以及与 $A$、$B$ 分别同型的矩阵 $C$、$D$，
>
> $$
> (\alpha A)\otimes B
> =A\otimes(\alpha B)
> =\alpha(A\otimes B),
> $$
>
> $$
> (A+C)\otimes B
> =A\otimes B+C\otimes B,
> \qquad
> A\otimes(B+D)
> =A\otimes B+A\otimes D.
> $$
>
> > [!note]- 证明
> > 由元素公式，
> >
> > $$
> > \begin{aligned}
> > \bigl[(\alpha A)\otimes B\bigr]_{(i-1)p+k,\,(j-1)q+l}
> > &=(\alpha a_{ij})b_{kl}
> > =\alpha(a_{ij}b_{kl})
> > =\alpha(A\otimes B)_{(i-1)p+k,\,(j-1)q+l},
> > \\
> > \bigl[A\otimes(\alpha B)\bigr]_{(i-1)p+k,\,(j-1)q+l}
> > &=a_{ij}(\alpha b_{kl})
> > =\alpha(a_{ij}b_{kl}).
> > \end{aligned}
> > $$
> >
> > 因此 $(\alpha A)\otimes B=A\otimes(\alpha B)=\alpha(A\otimes B)$。
> >
> > 再设 $C=(c_{ij})$ 与 $A$ 同型。则
> >
> > $$
> > \begin{aligned}
> > \bigl[(A+C)\otimes B\bigr]_{(i-1)p+k,\,(j-1)q+l}
> > &=(a_{ij}+c_{ij})b_{kl}
> > \\
> > &=a_{ij}b_{kl}+c_{ij}b_{kl}
> > \\
> > &=(A\otimes B)_{(i-1)p+k,\,(j-1)q+l}
> > +(C\otimes B)_{(i-1)p+k,\,(j-1)q+l}.
> > \end{aligned}
> > $$
> >
> > 故 $(A+C)\otimes B=A\otimes B+C\otimes B$。右因子的分配律同理。

> [!property] 结合律
> 对任意可相乘维数的矩阵 $A$、$B$、$C$，
>
> $$
> (A\otimes B)\otimes C
> =A\otimes(B\otimes C).
> $$
>
> > [!note]- 证明
> > 设 $A\in F^{m\times n}$，$B\in F^{p\times q}$，$C=(c_{rs})\in F^{u\times v}$。两侧矩阵同为 $mpu\times nqv$。取
> >
> > $$
> > 1\le i\le m,\quad 1\le j\le n,\quad 1\le k\le p,\quad 1\le l\le q,\quad 1\le r\le u,\quad 1\le s\le v.
> > $$
> >
> > 先看左侧。$A\otimes B$ 的第 $(i,j)$ 块是 $a_{ij}B$，该块的第 $(k,l)$ 个元素为 $a_{ij}b_{kl}$，对应 $A\otimes B$ 的行列指标 $(i-1)p+k$ 与 $(j-1)q+l$。再与 $C$ 作 Kronecker 积，由元素公式，
> >
> > $$
> > \begin{aligned}
> > &\bigl[(A\otimes B)\otimes C\bigr]_{\bigl((i-1)p+k-1\bigr)u+r,\,\bigl((j-1)q+l-1\bigr)v+s}
> > \\
> > &=(A\otimes B)_{(i-1)p+k,\,(j-1)q+l}\,c_{rs}
> > \\
> > &=(a_{ij}b_{kl})c_{rs}.
> > \end{aligned}
> > $$
> >
> > 把行、列指标展开，
> >
> > $$
> > \bigl((i-1)p+k-1\bigr)u+r
> > =(i-1)pu+(k-1)u+r,
> > $$
> >
> > $$
> > \bigl((j-1)q+l-1\bigr)v+s
> > =(j-1)qv+(l-1)v+s.
> > $$
> >
> > 再看右侧。$B\otimes C$ 是 $pu\times qv$ 矩阵，其第 $(k,l)$ 块为 $b_{kl}C$，故
> >
> > $$
> > (B\otimes C)_{(k-1)u+r,\,(l-1)v+s}
> > =b_{kl}c_{rs}.
> > $$
> >
> > 再与 $A$ 作 Kronecker 积，
> >
> > $$
> > \begin{aligned}
> > &\bigl[A\otimes(B\otimes C)\bigr]_{(i-1)pu+(k-1)u+r,\,(j-1)qv+(l-1)v+s}
> > \\
> > &=a_{ij}(B\otimes C)_{(k-1)u+r,\,(l-1)v+s}
> > \\
> > &=a_{ij}(b_{kl}c_{rs}).
> > \end{aligned}
> > $$
> >
> > 两侧使用同一组行列指标。由域上乘法的结合律，
> >
> > $$
> > (a_{ij}b_{kl})c_{rs}
> > =a_{ij}(b_{kl}c_{rs}).
> > $$
> >
> > 因此对应元素相等，即 $(A\otimes B)\otimes C=A\otimes(B\otimes C)$。

> [!property] 混合乘积
> 设 $A\in F^{m\times n}$，$B\in F^{p\times q}$，$C\in F^{n\times r}$，$D\in F^{q\times s}$。此时 $AC$ 与 $BD$ 都有定义：$A$ 的列数等于 $C$ 的行数，$B$ 的列数等于 $D$ 的行数。同时 $A\otimes B\in F^{mp\times nq}$、$C\otimes D\in F^{nq\times rs}$，故 $(A\otimes B)(C\otimes D)$ 也有定义。并且
>
> $$
> (A\otimes B)(C\otimes D)
> =(AC)\otimes(BD).
> $$
>
> > [!note]- 证明
> > 设 $A\in F^{m\times n}$，$B\in F^{p\times q}$，$C\in F^{n\times r}$，$D\in F^{q\times s}$。由矩阵乘法与元素公式，
> >
> > $$
> > \begin{aligned}
> > &\bigl[(A\otimes B)(C\otimes D)\bigr]_{(i-1)p+k,\,(j-1)s+l}
> > \\
> > &=\sum_{h=1}^{n}\sum_{t=1}^{q}
> > (A\otimes B)_{(i-1)p+k,\,(h-1)q+t}
> > (C\otimes D)_{(h-1)q+t,\,(j-1)s+l}
> > \\
> > &=\sum_{h=1}^{n}\sum_{t=1}^{q}
> > a_{ih}b_{kt}c_{hj}d_{tl}
> > \\
> > &=\Biggl(\sum_{h=1}^{n}a_{ih}c_{hj}\Biggr)
> > \Biggl(\sum_{t=1}^{q}b_{kt}d_{tl}\Biggr)
> > \\
> > &=(AC)_{ij}(BD)_{kl}
> > \\
> > &=\bigl[(AC)\otimes(BD)\bigr]_{(i-1)p+k,\,(j-1)s+l}.
> > \end{aligned}
> > $$
> >
> > 因此 $(A\otimes B)(C\otimes D)=(AC)\otimes(BD)$。

> [!property] 转置
> 对任意矩阵 $A$、$B$，
>
> $$
> (A\otimes B)^\top
> =A^\top\otimes B^\top.
> $$
>
> > [!note]- 证明
> > 由转置定义与元素公式，
> >
> > $$
> > \begin{aligned}
> > \bigl[(A\otimes B)^\top\bigr]_{(j-1)q+l,\,(i-1)p+k}
> > &=(A\otimes B)_{(i-1)p+k,\,(j-1)q+l}
> > =a_{ij}b_{kl},
> > \\
> > (A^\top\otimes B^\top)_{(j-1)q+l,\,(i-1)p+k}
> > &=(A^\top)_{ji}(B^\top)_{lk}
> > =a_{ij}b_{kl}.
> > \end{aligned}
> > $$
> >
> > 两侧对应元素相等。

> [!lemma] 单位矩阵的 Kronecker 积
> 对任意正整数 $m$、$n$，
>
> $$
> I_m\otimes I_n=I_{mn}.
> $$
>
> > [!note]- 证明
> > 由元素公式，
> >
> > $$
> > (I_m\otimes I_n)_{(i-1)n+k,\,(j-1)n+l}
> > =\delta_{ij}\delta_{kl}.
> > $$
> >
> > 右端等于 $1$ 当且仅当 $i=j$ 且 $k=l$，亦即行列指标 $(i-1)n+k$ 与 $(j-1)n+l$ 相等。因此 $I_m\otimes I_n=I_{mn}$。

> [!property] 逆矩阵
> 若 $A$、$B$ 均为可逆方阵，则 $A\otimes B$ 可逆，且
>
> $$
> (A\otimes B)^{-1}
> =A^{-1}\otimes B^{-1}.
> $$
>
> > [!note]- 证明
> > 设 $A$ 为 $m$ 阶、$B$ 为 $n$ 阶。由混合乘积性质与单位矩阵的 Kronecker 积，
> >
> > $$
> > (A\otimes B)(A^{-1}\otimes B^{-1})
> > =(AA^{-1})\otimes(BB^{-1})
> > =I_m\otimes I_n
> > =I_{mn}.
> > $$
> >
> > 同理 $(A^{-1}\otimes B^{-1})(A\otimes B)=I_{mn}$。因此 $A\otimes B$ 可逆，且逆为 $A^{-1}\otimes B^{-1}$。

## 交换性与交换矩阵

> [!property] 一般不可交换
> 一般而言，$A\otimes B\neq B\otimes A$。
>
> > [!note]- 证明
> > 取
> >
> > $$
> > A=
> > \begin{pmatrix}
> > 1 & 2 \\
> > 3 & 4
> > \end{pmatrix},
> > \qquad
> > B=
> > \begin{pmatrix}
> > 0 & 1 \\
> > 1 & 0
> > \end{pmatrix}.
> > $$
> >
> > 按定义展开，
> >
> > $$
> > A\otimes B
> > =
> > \begin{pmatrix}
> > 0 & 1 & 0 & 2 \\
> > 1 & 0 & 2 & 0 \\
> > 0 & 3 & 0 & 4 \\
> > 3 & 0 & 4 & 0
> > \end{pmatrix},
> > \qquad
> > B\otimes A
> > =
> > \begin{pmatrix}
> > 0 & 0 & 1 & 2 \\
> > 0 & 0 & 3 & 4 \\
> > 1 & 2 & 0 & 0 \\
> > 3 & 4 & 0 & 0
> > \end{pmatrix}.
> > $$
> >
> > 二者不相等。

虽然 $A\otimes B$ 与 $B\otimes A$ 一般不相等，二者仍可通过置换矩阵互相转换。

> [!definition] 交换矩阵
> 对正整数 $m$、$p$，交换矩阵 $K_{m,p}\in F^{mp\times mp}$ 是满足
>
> $$
> K_{m,p}(x\otimes y)=y\otimes x
> $$
>
> 的唯一置换矩阵，其中 $x\in F^{m}$、$y\in F^{p}$。

由定义立即得到 $K_{m,p}^\top=K_{p,m}=K_{m,p}^{-1}$。特别地，

$$
K_{2,2}
=
\begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}.
$$

> [!property] 交换公式
> 设 $A\in F^{m\times n}$，$B\in F^{p\times q}$。则
>
> $$
> K_{m,p}(A\otimes B)K_{n,q}^\top
> =B\otimes A.
> $$
>
> > [!note]- 证明
> > 先证向量形式。对列向量 $x\in F^{n}$、$y\in F^{q}$，把它们看成 $n\times 1$ 与 $q\times 1$ 矩阵，由混合乘积性质，
> >
> > $$
> > (A\otimes B)(x\otimes y)
> > =(Ax)\otimes(By).
> > $$
> >
> > 于是
> >
> > $$
> > \begin{aligned}
> > K_{m,p}(A\otimes B)(x\otimes y)
> > &=K_{m,p}\bigl((Ax)\otimes(By)\bigr)
> > =(By)\otimes(Ax),
> > \\
> > (B\otimes A)K_{n,q}(x\otimes y)
> > &=(B\otimes A)(y\otimes x)
> > =(By)\otimes(Ax).
> > \end{aligned}
> > $$
> >
> > 标准基向量的 Kronecker 积 $\{e_j\otimes e_l\}$ 构成 $F^{nq}$ 的一组基，因此
> >
> > $$
> > K_{m,p}(A\otimes B)
> > =(B\otimes A)K_{n,q}.
> > $$
> >
> > 再右乘 $K_{n,q}^\top=K_{n,q}^{-1}$，即得
> >
> > $$
> > K_{m,p}(A\otimes B)K_{n,q}^\top
> > =B\otimes A.
> > $$

> [!example]- 交换矩阵重排对角元
> 设
>
> $$
> A=
> \begin{pmatrix}
> 1 & 0 \\
> 0 & 2
> \end{pmatrix},
> \qquad
> B=
> \begin{pmatrix}
> 3 & 0 \\
> 0 & 4
> \end{pmatrix}.
> $$
>
> 则
>
> $$
> A\otimes B
> =\operatorname{diag}(3,4,6,8),
> \qquad
> B\otimes A
> =\operatorname{diag}(3,6,4,8).
> $$
>
> 左乘 $K_{2,2}$ 交换第 $2$、$3$ 行，右乘 $K_{2,2}^\top=K_{2,2}$ 交换第 $2$、$3$ 列，因此
>
> $$
> K_{2,2}(A\otimes B)K_{2,2}^\top
> =B\otimes A.
> $$

## 秩、行列式、特征值与迹

> [!property] 秩
> 对任意矩阵 $A$、$B$，
>
> $$
> \operatorname{rank}(A\otimes B)
> =\operatorname{rank}(A)\operatorname{rank}(B).
> $$
>
> > [!note]- 证明
> > 设 $A\in F^{m\times n}$、$B\in F^{p\times q}$，并记 $r=\operatorname{rank}(A)$、$s=\operatorname{rank}(B)$。由秩标准形，存在可逆矩阵 $P\in F^{m\times m}$、$Q\in F^{n\times n}$、$R\in F^{p\times p}$、$S\in F^{q\times q}$，使得
> >
> > $$
> > A
> > =P
> > \begin{pmatrix}
> > I_r & 0 \\
> > 0 & 0
> > \end{pmatrix}
> > Q,
> > \qquad
> > B
> > =R
> > \begin{pmatrix}
> > I_s & 0 \\
> > 0 & 0
> > \end{pmatrix}
> > S.
> > $$
> >
> > 由混合乘积性质，
> >
> > $$
> > A\otimes B
> > =(P\otimes R)
> > \Biggl(
> > \begin{pmatrix}
> > I_r & 0 \\
> > 0 & 0
> > \end{pmatrix}
> > \otimes
> > \begin{pmatrix}
> > I_s & 0 \\
> > 0 & 0
> > \end{pmatrix}
> > \Biggr)
> > (Q\otimes S).
> > $$
> >
> > 又 $(P\otimes R)(P^{-1}\otimes R^{-1})=I_{mp}$，故 $P\otimes R$ 可逆；同理 $Q\otimes S$ 可逆。左右乘可逆矩阵不改变秩，因此只需计算中间矩阵的秩。
> >
> > 记
> >
> > $$
> > D_r
> > =
> > \begin{pmatrix}
> > I_r & 0 \\
> > 0 & 0
> > \end{pmatrix}
> > \in F^{m\times n},
> > \qquad
> > D_s
> > =
> > \begin{pmatrix}
> > I_s & 0 \\
> > 0 & 0
> > \end{pmatrix}
> > \in F^{p\times q}.
> > $$
> >
> > 由元素公式，$(D_r\otimes D_s)$ 的元素为 $(D_r)_{ij}(D_s)_{kl}$。它等于 $1$ 当且仅当 $i=j\le r$ 且 $k=l\le s$，其余元素为 $0$。这样的位置恰有 $rs$ 个，且分属不同的行与不同的列，故 $\operatorname{rank}(D_r\otimes D_s)=rs$。于是
> >
> > $$
> > \operatorname{rank}(A\otimes B)=rs=\operatorname{rank}(A)\operatorname{rank}(B).
> > $$

> [!lemma] 相似矩阵的 Kronecker 积
> 设 $A,T\in F^{m\times m}$、$B,S\in F^{n\times n}$。若 $A$ 相似于 $T$，且 $B$ 相似于 $S$，则 $A\otimes B$ 相似于 $T\otimes S$。
>
> > [!note]- 证明
> > 由相似的定义，存在可逆矩阵 $P\in F^{m\times m}$、$Q\in F^{n\times n}$，使得
> >
> > $$
> > A=PTP^{-1},
> > \qquad
> > B=QSQ^{-1}.
> > $$
> >
> > 由混合乘积性质，
> >
> > $$
> > \begin{aligned}
> > A\otimes B
> > &=(PTP^{-1})\otimes(QSQ^{-1})
> > \\
> > &=(P\otimes Q)(T\otimes S)(P^{-1}\otimes Q^{-1}).
> > \end{aligned}
> > $$
> >
> > 又由逆矩阵性质，$(P\otimes Q)^{-1}=P^{-1}\otimes Q^{-1}$，故 $P\otimes Q$ 可逆。因此 $A\otimes B$ 相似于 $T\otimes S$。

> [!property] 行列式
> 设 $A\in F^{m\times m}$，$B\in F^{n\times n}$。则
>
> $$
> \det(A\otimes B)
> =\det(A)^n\det(B)^m.
> $$
>
> > [!note]- 证明
> > 把 $A$、$B$ 看作 $\overline{F}$ 上的矩阵。代数闭域上每个方阵都相似于上三角矩阵，故存在上三角矩阵 $T$、$S$，使得 $A$ 相似于 $T$、$B$ 相似于 $S$，且 $T$、$S$ 的对角元分别是 $A$、$B$ 的特征值 $\lambda_1,\ldots,\lambda_m$ 与 $\mu_1,\ldots,\mu_n$。
> >
> > 由相似矩阵的 Kronecker 积，$A\otimes B$ 相似于 $T\otimes S$。相似矩阵的行列式相等，故 $\det(A\otimes B)=\det(T\otimes S)$。
> >
> > 上三角矩阵的 Kronecker 积仍为上三角矩阵：$T\otimes S$ 的块 $t_{ij}S$ 在 $i>j$ 时为零，而对角块 $t_{ii}S$ 本身上三角。其对角元为 $\lambda_i\mu_j$，因此
> >
> > $$
> > \begin{aligned}
> > \det(A\otimes B)
> > &=\prod_{i=1}^{m}\prod_{j=1}^{n}\lambda_i\mu_j
> > =\Biggl(\prod_{i=1}^{m}\lambda_i\Biggr)^n
> > \Biggl(\prod_{j=1}^{n}\mu_j\Biggr)^m
> > =\det(A)^n\det(B)^m.
> > \end{aligned}
> > $$
> >
> > 行列式由矩阵元素经加减乘得到，把系数域扩张到 $\overline{F}$ 后数值不变，故结论在 $F$ 上成立。

> [!property] 特征值
> 设 $A\in F^{m\times m}$、$B\in F^{n\times n}$。在 $\overline{F}$ 中，$A$、$B$ 的特征值分别为 $\lambda_1,\ldots,\lambda_m$ 与 $\mu_1,\ldots,\mu_n$，均按代数重数计算。则 $A\otimes B$ 的全部特征值为
>
> $$
> \lambda_i\mu_j,
> \qquad
> i=1,\ldots,m,\quad j=1,\ldots,n.
> $$
>
> 若 $Ax=\lambda x$、$By=\mu y$ 且 $x\neq 0$、$y\neq 0$，则 $x\otimes y$ 是 $A\otimes B$ 的属于 $\lambda\mu$ 的特征向量。
>
> > [!note]- 证明
> > 在 $\overline{F}$ 上，$A$、$B$ 分别相似于上三角矩阵 $T$、$S$，对角元即其特征值。由相似矩阵的 Kronecker 积，$A\otimes B$ 相似于 $T\otimes S$。上三角矩阵的 Kronecker 积仍为上三角矩阵，对角元为 $\lambda_i\mu_j$，故 $A\otimes B$ 的特征值按代数重数恰为这些乘积。
> >
> > 若 $Ax=\lambda x$、$By=\mu y$，则 $x\otimes y\neq 0$，且由混合乘积性质，
> >
> > $$
> > (A\otimes B)(x\otimes y)
> > =(Ax)\otimes(By)
> > =(\lambda x)\otimes(\mu y)
> > =\lambda\mu(x\otimes y).
> > $$
> >
> > 因此 $x\otimes y$ 是属于 $\lambda\mu$ 的特征向量。若 $A$、$B$ 均可对角化，取各自的一组特征基 $\{x_i\}$、$\{y_j\}$，则 $\{x_i\otimes y_j\}$ 构成 $A\otimes B$ 的一组特征基。

> [!property] 迹
> 若 $A$、$B$ 均为方阵，则
>
> $$
> \operatorname{tr}(A\otimes B)
> =\operatorname{tr}(A)\operatorname{tr}(B).
> $$
>
> > [!note]- 证明
> > 设 $A$ 为 $m$ 阶、$B$ 为 $n$ 阶。由元素公式，对角元为
> >
> > $$
> > (A\otimes B)_{(i-1)n+k,\,(i-1)n+k}
> > =a_{ii}b_{kk}.
> > $$
> >
> > 因此
> >
> > $$
> > \operatorname{tr}(A\otimes B)
> > =\sum_{i=1}^{m}\sum_{k=1}^{n}a_{ii}b_{kk}
> > =\Biggl(\sum_{i=1}^{m}a_{ii}\Biggr)
> > \Biggl(\sum_{k=1}^{n}b_{kk}\Biggr)
> > =\operatorname{tr}(A)\operatorname{tr}(B).
> > $$

## 对称性与正定性

> [!property] 对称性
> 若 $A$、$B$ 均为对称矩阵，则 $A\otimes B$ 也是对称矩阵。
>
> > [!note]- 证明
> > 由转置性质，
> >
> > $$
> > (A\otimes B)^\top
> > =A^\top\otimes B^\top
> > =A\otimes B.
> > $$

以下正定性与半正定性取 $F=\mathbb{R}$。

> [!property] 正定性
> 若 $A$、$B$ 均为实对称正定矩阵，则 $A\otimes B$ 正定。
>
> > [!note]- 证明
> > 由谱定理，存在正交矩阵 $U$、$V$，使得
> >
> > $$
> > A=U\Lambda U^\top,
> > \qquad
> > B=V\Gamma V^\top,
> > $$
> >
> > 其中 $\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_m)$、$\Gamma=\operatorname{diag}(\mu_1,\ldots,\mu_n)$，且 $\lambda_i>0$、$\mu_j>0$。由混合乘积性质与转置性质，
> >
> > $$
> > A\otimes B
> > =(U\otimes V)(\Lambda\otimes\Gamma)(U^\top\otimes V^\top).
> > $$
> >
> > 又
> >
> > $$
> > (U\otimes V)^\top(U\otimes V)
> > =(U^\top U)\otimes(V^\top V)
> > =I,
> > $$
> >
> > 故 $U\otimes V$ 正交。对任意非零向量 $x$，令 $y=(U^\top\otimes V^\top)x$，则 $y\neq 0$。而 $\Lambda\otimes\Gamma$ 是对角矩阵，对角元为 $\lambda_i\mu_j>0$，因此
> >
> > $$
> > x^\top(A\otimes B)x
> > =y^\top(\Lambda\otimes\Gamma)y
> > =\sum_{\alpha}(\Lambda\otimes\Gamma)_{\alpha\alpha}y_\alpha^2
> > >0.
> > $$
> >
> > 故 $A\otimes B$ 正定。

> [!property] 半正定性
> 若 $A$、$B$ 均为实对称半正定矩阵，则 $A\otimes B$ 半正定。
>
> > [!note]- 证明
> > 证明与正定性相同。此时 $\lambda_i\ge 0$、$\mu_j\ge 0$，故 $\lambda_i\mu_j\ge 0$，从而对任意 $x$ 有 $x^\top(A\otimes B)x\ge 0$。

## 向量化

> [!definition] 列优先向量化
> 设 $X=(x_{kl})\in F^{n\times p}$。$\operatorname{vec}(X)\in F^{np}$ 是把 $X$ 的各列依次首尾相接得到的列向量，即
>
> $$
> \operatorname{vec}(X)_{(l-1)n+k}=x_{kl},
> \qquad
> 1\le k\le n,\quad 1\le l\le p.
> $$

例如

$$
X=
\begin{pmatrix}
x_{11} & x_{12} \\
x_{21} & x_{22}
\end{pmatrix}
\quad\Longrightarrow\quad
\operatorname{vec}(X)
=
\begin{pmatrix}
x_{11} \\ x_{21} \\ x_{12} \\ x_{22}
\end{pmatrix}.
$$

> [!property] 矩阵乘积的向量化
> 设 $A\in F^{m\times n}$，$X\in F^{n\times p}$，$B\in F^{p\times q}$。则
>
> $$
> \operatorname{vec}(AXB)
> =(B^\top\otimes A)\operatorname{vec}(X).
> $$
>
> > [!note]- 证明
> > 记 $Y=AXB$。由矩阵乘法，
> >
> > $$
> > y_{ij}
> > =\sum_{k=1}^{n}\sum_{l=1}^{p}a_{ik}x_{kl}b_{lj}.
> > $$
> >
> > 另一方面，$B^\top\otimes A\in F^{qm\times pn}$，其第 $(j-1)m+i$ 个分量满足
> >
> > $$
> > \begin{aligned}
> > &\bigl[(B^\top\otimes A)\operatorname{vec}(X)\bigr]_{(j-1)m+i}
> > \\
> > &=\sum_{l=1}^{p}\sum_{k=1}^{n}
> > (B^\top\otimes A)_{(j-1)m+i,\,(l-1)n+k}x_{kl}
> > \\
> > &=\sum_{l=1}^{p}\sum_{k=1}^{n}
> > (B^\top)_{jl}a_{ik}x_{kl}
> > \\
> > &=\sum_{l=1}^{p}\sum_{k=1}^{n}
> > b_{lj}a_{ik}x_{kl}
> > =y_{ij}.
> > \end{aligned}
> > $$
> >
> > 而 $\operatorname{vec}(Y)_{(j-1)m+i}=y_{ij}$，故 $\operatorname{vec}(AXB)=(B^\top\otimes A)\operatorname{vec}(X)$。

> [!corollary] 单侧乘法的向量化
> 在相应维数下，
>
> $$
> \operatorname{vec}(AX)
> =(I\otimes A)\operatorname{vec}(X),
> \qquad
> \operatorname{vec}(XB)
> =(B^\top\otimes I)\operatorname{vec}(X).
> $$
>
> 等价地，
>
> $$
> (A\otimes B)\operatorname{vec}(X)
> =\operatorname{vec}(BXA^\top).
> $$
>
> > [!note]- 证明
> > 在 $\operatorname{vec}(AXB)=(B^\top\otimes A)\operatorname{vec}(X)$ 中分别取 $B=I$ 与 $A=I$，即得前两式。再把该公式中的 $(A,X,B)$ 换成 $(B,X,A^\top)$，得到
> >
> > $$
> > \operatorname{vec}(BXA^\top)
> > =(A\otimes B)\operatorname{vec}(X).
> > $$

> [!corollary] 矩阵方程的向量化
> 方程 $AXB=C$ 等价于线性方程
>
> $$
> (B^\top\otimes A)\operatorname{vec}(X)
> =\operatorname{vec}(C).
> $$
>
> > [!note]- 证明
> > 对 $AXB=C$ 两边取 $\operatorname{vec}$，再用矩阵乘积的向量化公式即可。
