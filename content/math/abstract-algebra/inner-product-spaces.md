---
title: 向量空间(内积空间)
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/normed-vector-spaces]]
- [[math/analysis/complex-number]]

## 5. 内积空间

- $F$ 为$\mathbb{R}$或$\mathbb{C}$，$V$是 $F$ 上的向量空间，$\langle .,. \rangle:V \times V \rightarrow F$，满足以下条件，则称$\langle .,. \rangle$为$V$上的内积，$(V,\langle .,. \rangle)$为内积空间。
  - 共轭对称：$\langle v,w \rangle = \overline{\langle w,v \rangle}$
  - 正定性：$\langle v,v \rangle \geq 0$ and $\langle v,v \rangle = 0 \iff v=0$
  - 线性性：$\langle av+bw,z \rangle = a\langle v,z \rangle + b\langle w,z \rangle$



- 若线性变换$T$可逆，且满足$\langle T(v_1), T(v_2) \rangle = \langle v_1, v_2 \rangle, \forall v_1,v_2 \in V$, 则称$T$为**酉变换**（unitary transformation）
- 所有的酉变换在复合运算下构成一个群，被称为**酉群**（unitary group），记作$U(V)$
- $SU:=\{T \in U(V) | \det T=1\}$是$U(V)$ 的子群，被称为特殊酉群 (Special Unitary Group)。

> [!proposition] 伴随算子的唯一性
> 若 $V$ 是内积空间，线性映射 $P:V\to V$ 的**伴随算子**是满足
>
> $$
> \langle Px,y\rangle=\langle x,P^*y\rangle,\qquad \forall x,y\in V
> $$
>
> 的线性映射 $P^*:V\to V$。这样的 $P^*$ 若存在则唯一。
>
> > [!note]- 证明
> > 设 $Q_1,Q_2:V\to V$ 都满足定义式，即对一切 $x,y\in V$，
> >
> > $$
> > \langle Px,y\rangle=\langle x,Q_1y\rangle=\langle x,Q_2y\rangle.
> > $$
> >
> > 内积对第二变元共轭线性，且 $\overline{-1}=-1$，故
> >
> > $$
> > \langle x,Q_1y\rangle-\langle x,Q_2y\rangle=\langle x,Q_1y-Q_2y\rangle=\langle x,(Q_1-Q_2)y\rangle.
> > $$
> >
> > 左边为 $0$，因此对一切 $x,y$ 有 $\langle x,(Q_1-Q_2)y\rangle=0$。固定 $y$，令 $z:=(Q_1-Q_2)y$，则 $\langle x,z\rangle=0$ 对一切 $x\in V$ 成立。取 $x=z$，得 $\langle z,z\rangle=0$。由内积的正定性，$z=0$。于是对一切 $y$ 有 $(Q_1-Q_2)y=0$，即 $Q_1=Q_2$。

若 $P^*=P$，称 $P$ 为**自伴算子**。


### 5.1. 内积空间的性质

1. 正交投影若存在则唯一
2. 内积可以诱导范数$||v||=\sqrt{\langle v,v \rangle}$
3. 内积空间可以诱导赋范线性空间
4. 内积空间可以诱导度量空间
5. 有限维内积空间可以通过施密特正交化得到正交基。<span id="property5"></span>
6. 内积空间中，柯西-施瓦茨不等式：$|\langle v,w \rangle| \leq ||v|| \cdot ||w||$, 可通过正交分解来证明。
7. 正交 $\Rightarrow$ 线性无关

> [!theorem] 有限维 Riesz 表示定理
> 设 $V$ 是域 $F$（$\mathbb{R}$ 或 $\mathbb{C}$）上的有限维**内积空间**。对于 $V$ 上的任何线性泛函 $L: V \to F$，存在唯一的向量 $v \in V$，使得对于所有的 $h \in V$，都有：
>
> $$
> L(h) = \langle h, v \rangle
> $$
>
> > [!note]- 证明
> > 存在性：
> > 设 $\dim(V) = n$，根据[性质](#property5)，通过施密特正交化可得 $V$ 的一组**标准正交基** $(e_1, e_2, \dots, e_n)$，满足 $\langle e_i, e_j \rangle = \delta_{ij}$。
> > 对于任何向量 $h \in V$，它可以表示为：
> >
> > $$
> > h = \sum_{j=1}^n \langle h, e_j \rangle e_j
> > $$
> >
> > 由于 $L$ 是线性映射，由其线性性质可得：
> >
> > $$
> > L(h) = L\left( \sum_{j=1}^n \langle h, e_j \rangle e_j \right) = \sum_{j=1}^n \langle h, e_j \rangle L(e_j)
> > $$
> >
> > 为了构造 $v$，利用内积的共轭线性性质 $\langle h, \sum a_j e_j \rangle = \sum \overline{a_j} \langle h, e_j \rangle$，我们令：
> >
> > $$
> > v := \sum_{j=1}^n \overline{L(e_j)} e_j
> > $$
> >
> > **验证：**
> >
> > $$
> > \langle h, v \rangle = \langle h, \sum_{j=1}^n \overline{L(e_j)} e_j \rangle = \sum_{j=1}^n \overline{\overline{L(e_j)}} \langle h, e_j \rangle = \sum_{j=1}^n L(e_j) \langle h, e_j \rangle = L(h)
> > $$
> >
> > 存在性得证。
> >
> > 唯一性：
> > 假设存在 $v_1, v_2 \in V$ 满足对于所有 $h \in V$：
> >
> > $$
> > L(h) = \langle h, v_1 \rangle = \langle h, v_2 \rangle
> > $$
> >
> > 由此推导：
> >
> > $$
> > \langle h, v_1 - v_2 \rangle = 0, \quad \forall h \in V
> > $$
> >
> > 取特定的向量 $h = v_1 - v_2$，根据内积的**正定性**：
> >
> > $$
> > \langle v_1 - v_2, v_1 - v_2 \rangle = \|v_1 - v_2\|^2 = 0 \iff v_1 - v_2 = 0
> > $$
> >
> > 即 $v_1 = v_2$。唯一性得证。
> >
> > Q.E.D.

在内积空间上，内积$\xrightarrow{induce}$范数$\xrightarrow{induce}$度量


## 6. Hilbert 空间

完备内积空间为 Hilbert 空间。

#### 6.1. Hilbert 空间的性质

1. Hilbert 的投影存在。
