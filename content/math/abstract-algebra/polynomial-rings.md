---
title: 环论(多项式环)
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/ring-theory-2]]

## 环$R$上的多项式$R[x]$

$R[x]=\{\sum_{i=0}^{\infty}a_ix^i|a_i\in R,\text{其中只有有限个}a_i\not= 0\}$,$n:=\max\{a_i|a_i\not=0\}$为多项式的阶, 记作$\deg(r(x))$

在集合$R[x]$上定义加法和乘法
$r_1(x),r_2(x) \in R[x],r_1(x)=\sum_{i=0}^{\infty}a_ix^i,r_2(x)=\sum_{i=0}^{\infty}b_ix^i$

$r_1(x)+r_2(x)=\sum_{i=0}^{\infty}(a_i+b_i)x^i$
$r_1(x)r_2(x)=\sum_{n=0}^{\infty}(\sum_{i=0}^{n}a_ib_{n-i})x^n$

若$r_1$的阶为$m$,$r_2$的阶为$n$, 则

1. $r_1(x)+r_2(x)$的阶最大为$\max\{n,m\}$
2. $r_1(x)r_2(x)$的阶最大为$m+n$
3. 若$r_1(x)\not=0,r_2(x)\not=0$,则$\deg(r_1(x)r_2(x))=\deg(r_1(x))+\deg(r_2(x))$

##### $<R[x],+>$的性质

1. $<R[x],+>$是继承$<R,+>$的封闭性
2. $<R[x],+>$会继承$<R,+>$结合律
3. $<R[x],+>$会继承$<R,+>$的交换律
4. $<R[x],+>$会继承$<R,+>$的单位元，$\sum_{i=0}^{\infty}0x^i$是$<R[x],+>$的单位元
5. $<R[x],+>$会继承$<R,+>$的逆元，$\sum_{i=0}^{\infty}(-a)x^i$是$\sum_{i=0}^{\infty}a_ix^i$的逆元

##### $<R[x],\cdot>$的性质

1. $<R[x],\cdot>$是继承$<R,\cdot>$的封闭性

> [!proposition] 多项式乘法的结合律
> $<R[x],\cdot>$有结合律：对任意 $\sum_{i=0}^{\infty}a_ix^i,\sum_{j=0}^{\infty}b_jx^j,\sum_{k=0}^{\infty}c_kx^k\in R[x]$，有
>
> $$
> \left(\sum_{i=0}^{\infty}a_ix^i\cdot\sum_{j=0}^{\infty}b_jx^j\right)\cdot\sum_{k=0}^{\infty}c_kx^k=\sum_{i=0}^{\infty}a_ix^i\cdot\left(\sum_{j=0}^{\infty}b_jx^j\cdot\sum_{k=0}^{\infty}c_kx^k\right).
> $$
>
> > [!note]- 证明
> > $$
> > \begin{align*}
> > (\sum_{i=0}^{\infty}a_ix^i
> > \cdot\sum_{j=0}^{\infty}b_jx^j)
> > \cdot\sum_{k=0}^{\infty}c_kx^k
> > &=
> > \sum_{m=0}^{\infty}(\sum_{i+j=m}a_ib_j)x^m\cdot\sum_{k=0}^{\infty}c_kx^k\\
> > &=\sum_{n=0}^{\infty}(\sum_{m=0}^{n}(\sum_{i+j=m}a_ib_j)c_{n-m})x^n\\
> > &=\sum_{n=0}^{\infty}(\sum_{i+j+k=n}a_ib_jc_k)x^n\\
> > &=\sum_{n=0}^{\infty}(\sum_{i=0}^{n}a_{n-i}(\sum_{j+k=i}b_jc_k))x^n\\
> > &=\sum_{n=0}^{\infty}(\sum_{i=0}^{n}a_{n-i}\sum_{l=0}^{i}b_lc_{i-l})x^n\\
> > &=\sum_{n=0}^{\infty}a_ix^i \cdot (\sum_{j=0}^{\infty}(\sum_{p=0}^{j}b_pc_{j-p})x^j)\\
> > &=\sum_{n=0}^{\infty}a_ix^i \cdot (\sum_{j=0}^{\infty}b_jx^j \cdot \sum_{k=0}^{\infty}c_kx^k)
> > \end{align*}
> > $$

#### $<R[x],+,\cdot>$

1. $<R[x],+,\cdot>$有分配律

由以上$<R[x],+,\cdot>$的性质知$<R[x],+,\cdot>$是一个环

特别地，一个域$F$上的多项式$<F[x],+,\cdot>$是一个环

- 不可约多项式：A nonconstant polynomial $f (x) \in F[x]$ is **irreducible** over $F$ or is an irreducible polynomial in $F[x]$ if $f (x)$ cannot be expressed as a product $g(x)h(x)$ of two polynomials $g(x)$ and $h(x)$ in $F[x]$ both of lower degree than the degree of $f (x)$. If $f (x) \in F[x]$ is a nonconstant polynomial that is not irreducible over $F$, then $f (x)$ is **reducible** over $F$.

#### 环上多项式的性质

1. 如果$R$ 非零且有单位元，则 $R[x]$也有单位元.
2. 如果$R$是一个交换环，则$R[x]$也是一个交换环。
3. 如果$R$是一个幺环，则$R[x]$也是一个幺环。$R[x]$乘法单位元为$\sum_{i=0}^{\infty}a_ix^i,a_0=1,a_i=0,i>0$
4. 如果$R$是一个整环，则$R[x]$也是一个整环

#### 域上多项式的性质

1. 域上多项式的带余数除法：$f(x) = q(x)g(x) + r(x)$,$r(x)$的阶小于 $g(x)$的阶
2. $a\in F$是$f(x)\in F[x]$的零点 $\iff (x-a)$是 $f(x)$的因子
3. $f(x)\in F[x] \wedge f(x)\not=0$的根的个数不超过其阶数

## 域上多项式的估值同态映射

$$
F\leq E
$$

$$
\phi_a:F[x]\rightarrow E
$$

$$
a\in E,\phi_a(f(x))=f(a)
$$

则$\phi_a$是一个环同态映射
