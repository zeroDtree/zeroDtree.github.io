---
title: 直积与直和
tags:
  - 范畴论
---

## 前置

- [[misc/category-theory/categories]]


## 记号

设 $\mathcal{C}$ 是范畴，$A,B,X\in\mathrm{obj}(\mathcal{C})$。 $f:X\to A$ 和 $g:X\to B$为态射。

## 积

### 定义

$A,B$ 的一个**积**是对象 $P$ 连同投影

$$
\pi_A:P\to A,\qquad \pi_B:P\to B,
$$

使得对任意 $X$ 及任意 $f:X\to A$、$g:X\to B$，存在唯一态射 $\langle f,g\rangle:X\to P$ 满足

$$
\pi_A\circ\langle f,g\rangle=f,\qquad \pi_B\circ\langle f,g\rangle=g.
$$

$$
\begin{array}{ccccc}
& & X & & \\
& {}^{f}\swarrow & \downarrow{\scriptstyle\langle f,g\rangle} & \searrow^{g} & \\
A & \xleftarrow{\pi_A} & P & \xrightarrow{\pi_B} & B
\end{array}
$$

称 $\langle f,g\rangle$ 为由 $(f,g)$ **诱导的中介态射**。

### 同构意义下唯一

> [!theorem] 积在同构意义下唯一
> 若 $(P,\pi_A,\pi_B)$ 与 $(P',\pi_A',\pi_B')$ 都是 $A,B$ 的积，则存在唯一同构 $\varphi:P\to P'$ 使
>
> $$
> \pi_A'\circ\varphi=\pi_A,\qquad \pi_B'\circ\varphi=\pi_B.
> $$
>
> > [!note]- 证明
> > 把 $(\pi_A,\pi_B)$ 视为射入 $A,B$ 的一对态射，由 $P'$ 的泛性质得到唯一 $\varphi:P\to P'$ 满足上式：
> >
> > $$
> > \begin{array}{ccccc}
> > & & P & & \\
> > & {}^{\pi_A}\swarrow & \downarrow{\scriptstyle\varphi} & \searrow^{\pi_B} & \\
> > A & \xleftarrow{\pi_A'} & P' & \xrightarrow{\pi_B'} & B
> > \end{array}
> > $$
> >
> > 对称地得到唯一 $\psi:P'\to P$ 使 $\pi_A\circ\psi=\pi_A'$、$\pi_B\circ\psi=\pi_B'$：
> >
> > $$
> > \begin{array}{ccccc}
> > & & P' & & \\
> > & {}^{\pi_A'}\swarrow & \downarrow{\scriptstyle\psi} & \searrow^{\pi_B'} & \\
> > A & \xleftarrow{\pi_A} & P & \xrightarrow{\pi_B} & B
> > \end{array}
> > $$
> >
> > 于是 $\psi\circ\varphi$ 与 $\mathrm{id}_P$ 都使下图交换：
> >
> > $$
> > \begin{array}{ccccc}
> > & & P & & \\
> > & {}^{\pi_A}\swarrow & \downarrow{\scriptstyle\psi\circ\varphi} & \searrow^{\pi_B} & \\
> > A & \xleftarrow{\pi_A} & P & \xrightarrow{\pi_B} & B
> > \end{array}
> > $$
> >
> > 即
> >
> > $$
> > \pi_A\circ(\psi\circ\varphi)=\pi_A=\pi_A\circ\mathrm{id}_P,
> > \qquad
> > \pi_B\circ(\psi\circ\varphi)=\pi_B=\pi_B\circ\mathrm{id}_P.
> > $$
> >
> > 由 $P$ 的中介唯一性，$\psi\circ\varphi=\mathrm{id}_P$。同理 $\varphi\circ\psi=\mathrm{id}_{P'}$。满足上述交换的同构只能是这个 $\varphi$，因为任何这样的态射都是 $(\pi_A,\pi_B)$ 相对 $P'$ 的中介态射。

### 任意指标族

对族 $(A_i)_{i\in I}$，积是对象 $P$ 连同投影 $\pi_i:P\to A_i$，使得对任意 $X$ 及任意族 $f_i:X\to A_i$，存在唯一 $\langle f_i\rangle_{i\in I}:X\to P$ 满足 $\pi_i\circ\langle f_i\rangle=f_i$ 对一切 $i$ 成立。等价地，

$$
\mathrm{hom}\Bigl(X,\prod_{i\in I}A_i\Bigr)\cong\prod_{i\in I}\mathrm{hom}(X,A_i).
$$


## 对偶与余积

### 余积

$A,B$ 的一个**余积**是对象 $Q$ 连同嵌入

$$
\iota_A:A\to Q,\qquad \iota_B:B\to Q,
$$

使得对任意 $X$ 及任意 $f:A\to X$、$g:B\to X$，存在唯一态射 $[f,g]:Q\to X$ 满足

$$
[f,g]\circ\iota_A=f,\qquad [f,g]\circ\iota_B=g.
$$

$$
\begin{array}{ccccc}
A & \xrightarrow{\iota_A} & Q & \xleftarrow{\iota_B} & B \\
& {}_{f}\searrow & \downarrow{\scriptstyle[f,g]} & \swarrow^{g} & \\
& & X & &
\end{array}
$$

余积在同构意义下唯一
