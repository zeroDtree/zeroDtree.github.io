---
title: 实数
tags:
  - 数学分析
---

- [前置](#前置)
  - [实数](#实数)
  - [实数加法](#实数加法)
  - [实数乘法](#实数乘法)
  - [有序域](#有序域)
  - [幂运算](#幂运算)
    - [正整数次方根](#正整数次方根)
    - [有理数次幂](#有理数次幂)

## 前置

- [[math/analysis/construction-of-reals/rational-numbers]]
- [[math/abstract-algebra/binomial-theorem-in-rings]]

### 实数

$\textbf{Definition}$. (Sequences). Let $m$ be an integer. A sequence $(a_n)_{n=m}$ of rational numbers is any function from the set $\{n \in \mathbb{Z} : n \geq m\}$ to $\mathbb{Q}$, i.e., a mapping which assigns to each integer $n$ greater than or equal to $m$, a rational number $a_n$. More informally, a sequence $(a_n)_{n=m}$ of rational numbers is a collection of rationals $a_m, a_{m+1}, a_{m+2}, \cdots$.

$\textbf{Definition}$. (Cauchy sequences). A sequence $(a_n)_{n=m}$ of rational numbers is said to be a Cauchy sequence iff for every $\epsilon > 0$, there exists an $N \geq 0$ such that $d(a_j, a_k) \leq \epsilon$ for all $j, k \geq N$.

$\textbf{Definition}$. (Bounded sequences). Let $M \geq 0$ be rational. A finite sequence $a_1, a_2, \cdots, a_n$ is bounded by $M$ iff $|a_i| \leq M$ for all $1 \leq i \leq n$. An infinite sequence $(a_n)_{n=m}$ is bounded by $M$ iff $|a_i| \leq M$ for all $i \geq m$.

$\textbf{Lemma}$. Finite sequences are bounded

$\textbf{Lemma}$. $|x-y|<=M \Rightarrow |x|<=|y|+M$

$\textbf{Lemma}$. (Cauchy sequences are bounded). Every Cauchy sequence $(a_n)_{n=m}$ is bounded.

$\textbf{Lemma}$. $n \in \mathbb{N} \wedge x \in \mathbb{Q} \Rightarrow nx=\sum_{i=1}^{n}x$, 提示：自然数到整数的同构映射、整数到有理数的同构映射、数学归纳法

令$C=\{x \in \prod_{i\in \mathbb{N}} \mathbb{Q} \mid x_i \text{ is a Cauchy sequence}\}$，即由$\mathbb{N}$索引的$\mathbb{Q}$的笛卡尔积。

定义$C$上的一种关系$\sim_c$，$x \sim_c y$当且仅当对于任意$\epsilon \in \mathbb{Q} \wedge \epsilon > 0$，存在$N \in \mathbb{N}$，使得对于任意$n \geq N$，有$|x_n-y_n| \leq \epsilon$

$\textbf{Lemma}$. $\sim_c$是等价关系

$\sim_c$在$C$上的所有等价类所构成的集合为 $\mathcal{C}$，$\mathcal{C}$中的元素记作$[(a_n)_{n=0}]$，简记为$[a_n]$

### 实数加法

$\textbf{Lemma}$. if $(a_n)_{n=0}$ and $(b_n)_{n=0}$ are Cauchy sequences, then $(a_n+b_n)_{n=0}$ is also a Cauchy sequence

在$\mathcal{C}$上定义**加法**

$[(a_n)_{n=0}]+[(b_n)_{n=0}]=[(a_n+b_n)_{n=0}]$

简记为$[a_n]+[b_n]=[a_n+b_n]$

容易验证上述定义的加法是良定义的

上述定义的加法具有以下性质

- 加法交换律
- 加法结合律
- 加法单位元$[0_n]$，$0_n$为$\mathbb{Q}$中的零序列
- 加法逆元$[(a_n)_{n=0}]+[(-a_n)_{n=0}]=[(a_n-a_n)_{n=0}]=[0_n]$

因此$<\mathcal{C},+>$构成一个交换群

note: 需要验证逆元的良定义性，即若两个数表示的等价类相等，则它们的逆元表示的等价类也相等

### 实数乘法

> [!lemma] 柯西列乘积的封闭性
> if $(a_n)_{n=0}$ and $(b_n)_{n=0}$ are Cauchy sequences, then $(a_n b_n)_{n=0}$ is also a Cauchy sequence
>
> > [!note]- 证明
> > by definition
> >
> > 任取一个$\epsilon \in \mathbb{Q} \wedge \epsilon > 0$
> >
> > 因为柯西列都是有界，所以$|a_n| \leq M_1$，$|b_n| \leq M_2$，因此它们有共同上界$M = max(M_1,M_2)$
> >
> > 对于$\epsilon_a= \epsilon/(2M)$，存在$N_a$，使得对于任意$n,m \geq N_a$，有$|a_n - a_m| \leq \epsilon_a$
> >
> > 对于$\epsilon_b= \epsilon/(2M)$，存在$N_b$，使得对于任意$n,m \geq N_b$，有$|b_n - b_m| \leq \epsilon_b$
> >
> > 取$N = max(N_a,N_b)$，对于任意$n,m \geq N$，有
> >
> > $|a_n b_n - a_m b_m| = |a_n b_n - a_n b_m + a_n b_m - a_m b_m| = |a_n||b_n - b_m| + |b_m||a_n - a_m|\leq M|b_n - b_m| + M|a_n - a_m| \leq \epsilon_a + \epsilon_b = \epsilon$
> >
> > 在$\mathcal{C}$上定义**乘法**
> >
> > $[(a_n)_{n=0}] \times [(b_n)_{n=0}] = [(a_n b_n)_{n=0}]$
> >
> > 简记为$[a_n] \times [b_n] = [a_n b_n]$
> >
> > 容易验证上述定义的乘法是良定义的

$\textbf{Definition}$. (Sequences bounded away from zero). A sequence $(a_n)_{n=0}$ of rational numbers is said to be bounded away from zero iff there exists a rational number $c > 0$ such that $|a_n| \geq c$ for all $n \geq 0$.

> [!lemma] 非零实数可由远离零的柯西列表示
> Let $x$ be a non-zero real number. Then $x = [(a_n)_{n=0}]$ for some Cauchy sequence $(a_n)_{n=0}$ which is bounded away from zero.
>
> > [!note]- 证明
> > 由$x = [b_n] \not = [0_n]$,存在$\epsilon \in \mathbb{Q} \wedge \epsilon > 0$，使得对于任意$N$, 都存在$n_0>N$,使得$|b_{n_0}| \geq \epsilon$
> >
> > 因为$x$是柯西列，所以存在$N_1$，使得对于任意$n,m \geq N_1$，有$|b_n - b_m| \leq \epsilon/2$
> >
> > 取$N=max(N_1,n_0)$，对于任意$n \geq N$，有$|b_{n_0} - b_n| \leq \epsilon/2$，因此$|b_n| \geq |b_{n_0}| - |b_{n_0} - b_n| \geq \epsilon - \epsilon/2 = \epsilon/2$
> >
> > 构造一个新的数列$a_i=b_{n_0},i<n_0$，$a_i=b_i,i\geq n_0$
> >
> > 易得$[a_n]=[b_n]=x$,且$|a_n| \geq \epsilon/2$
> >
> > 即$(a_n)_{n=0}$是 bounded away from zero 的 cauchy sequence
$\textbf{Lemma}$. 若$a_n$是 bounded away from zero 的 cauchy sequence，则$1/a_n$也是 cauchy sequence. 按柯西列的定义证明

$\textbf{Lemma}$. 若$a_n \sim_{c} b_n$，且$a_n,b_n$都是 bounded away from zero 的 cauchy sequence，则$1/a_n \sim_{c} 1/b_n$，即逆元是良定义的。

上述定义的乘法具有以下性质

- 乘法交换律
- 乘法结合律
- 乘法单位元$[1_n]$，$1_n$为$\mathbb{Q}$中的单位序列
- 乘法逆元，若$[a_n] \not= [0_n]$，且$(a_n)_{n=0}$是 bounded away from zero 的 cauchy sequence，则$[a_n]$有乘法逆元$[b_n]$，其中$b_n = \frac{1}{a_n}$
- 乘法对加法的分配律

因此$<\mathcal{C},+,\times>$构成一个交换除环，即域

$\textbf{Definition}$. $i(n): \mathbb{Q} \to \mathcal{C}$，$i(q)=[q_n]$，$\forall q_i=q$

$i(q_1 + q_2) = [(q_1+q_2)_n]=[(q_1)_n] + [(q_2)_n]$

$i(q_1q_2)$ = $[(q_1q_2)_n]=[(q_1)_n] [(q_2)_n]$

若$i(q_1) = i(q_2)$，$[(q_1)_n] = [(q_2)_n] \Rightarrow q_1 = q_2$，因此$i$是单射

因此$i$是$\mathbb{Q}$到$\mathcal{C}$的子集的同构映射

### 有序域

$\textbf{Definition}$. Let $(a_n)_{n=0}$ be a sequence of rationals. We say that this sequence is positively bounded away from zero iff we have a positive rational $c > 0$ such that $a_n \geq c$ for all $n \geq 0$ (in particular, the sequence is entirely positive). The sequence is negatively bounded away from zero iff we have a positive rational $c > 0$ such that $a_n \leq -c$ for all $n \geq 0$ (in particular, the sequence is entirely negative).

$\textbf{Definition}$. A real number $x$ is said to be positive iff it can be written as $x = [(a_n)_{n=0}]$ for some Cauchy sequence $(a_n)_{n=0}$ which is positively bounded away from zero. （$x$ is said to be negative iff it can be written as $x = [(a_n)_{n=0}]$ for some Cauchy sequence $(a_n)_{n=0}$ which is negatively bounded away from zero.）

$P = \{x \in \mathcal{C} \mid x \text{ is positive}\}$

可以验证$P$满足如下性质

- $\forall x,y \in P, x+y \in P,xy \in P$
- $\forall x \in \mathcal{C}, x \in P, x=0 , -x \in P$三者有且只有一个成立

因此$<\mathcal{C},+,\times>$构成一个有序域，即$<\mathbb{R},+,\times>$

可以定义$<$为$x<y \iff y-x \in P$

(抽象代数)有序域(环)上的性质对$<\mathcal{C},+,\times>$都成立

- Trichotomy: $x < y, x=y, x>y$三者有且只有一个成立
- Transitivity: $x<y,y<z \Rightarrow x<z$
- Addition preservation: $x<y \Rightarrow x+z<y+z$
- Multiplication preservation: $x<y,z>0 \Rightarrow xz<yz$
- Negation reverses order: $a > b \Rightarrow -a < -b$
- $a>0 \iff a^{-1}>0$
- $0<a,0<b\rightarrow 0<a/b$
- $0<a<1\rightarrow 1<1/a$
- $-1<a<0\rightarrow 1/a<-1$

$\textbf{lemma}$. $x,y \in \mathbb{Q} \wedge x<y \Rightarrow i(x)<i(y)$,即$i(q)=[(q_n)_n]$是从$\mathbb{Q}$到$\mathcal{C}$的一个子集的序同构

至此将$<\mathcal{C},+,\times>$记作$<\mathbb{R},+,\times>$,简记为$\mathbb{R}$

$\textbf{Proposition}$. Let $a_0,a_1,a_2,...$ be a Cauchy sequence of non-negative rational numbers. Then $[(a_n)_{n=0}]$ is a non-negative real number.

$\textbf{Corollary}$. Let $(a_n)_{n=0}$ and $(b_n)_{n=0}$ be Cauchy sequences of rationals such that $a_n \geq b_n$ for all $n \geq 0$. Then $[(a_n)_{n=0}] \geq [(b_n)_{n=0}]$.

$\textbf{Proposition}$. Let $x$ be a positive real number. Then there exists a positive rational number $q$ such that $q \leq x$, and there exists a positive integer $N$ such that $x \leq N$.

$\textbf{Corollary}$. Let $x$ be a real number, and let $\epsilon$ be a positive real number. Then there exists a positive integer $M$ such that $M\epsilon > x$.

$\textbf{Proposition}$. Given any two real numbers $x < y$, we can find a rational number $q$ such that $x < q < y$.

$\textbf{Definition}$. $|x|=x$ if $x \geq 0$, else $|x|=-x$

[[math/abstract-algebra/absolute-values-on-ordered-rings|有序环上的绝对值]]有以下性质

1. $|x| \geq 0$
2. $|-x|=|x|$
3. $|x|=0 \iff x=0$
4. $x<|x|$
5. $|x+y| \leq |x|+|y|$
6. $|xy|=|x||y|$

用绝对值定义距离$d(x,y)=|x-y|$，诱导度量见[[math/abstract-algebra/absolute-values-on-rings-without-zero-divisors|无零因子环上的绝对值]]，则有以下性质

1. $d(x, y) \geq 0$. Also, $d(x, y) = 0$ if and only if $x = y.$
2. $d(x, y) = d(y, x)$.
3. $d(x, z) \geq d(x, y) + d(y, z)$.

$\textbf{Lemma}$. Let $(a_n)_{n=0}$ be a Cauchy sequence of rationals, and let $x$ be a real number. Show that if $a_n \leq x$ for all $n \geq 0$, then $[a_n] \leq x$. Similarly, show that if $a_n \geq x$ for all $n \geq 0$, then $[a_n] \geq x$.

$\textbf{Definition}$. (Upper bound). Let $E$ be a subset of $\mathbb{R}$, and let $M$ be a real number. We say that $M$ is an upper bound for $E$, iff we have $x \leq M$ for every element $x$ in $E$.

$\textbf{Definition}$. (Least upper bound). Let $E$ be a subset of $\mathbb{R}$, and $M$ be a real number. We say that $M$ is a least upper bound for $E$ iff (a) $M$ is an upper bound for $E$, and also (b) any other upper bound $M$ for $E$ must be larger than or equal to $M$.

$\textbf{Proposition}$. Let $E$ be a subset of $\mathbb{R}$. Then $E$ can have at most one least upper bound.

> [!theorem] 最小上界存在性定理
> (Existence of least upper bound). Let $E$ be a non-empty subset of $\mathbb{R}$. If $E$ has an upper bound, (i.e., $E$ has some upper bound $M$), then it must have exactly one least upper bound.
>
> > [!note]- 证明
> > 目标：构造一个实数(有理数的 cauchy 列$(a_n)_{n=0}$)，使得其为最小上界
> >
> > 从非空集$E$中取一个元素$x_0$
> >
> > 对于每一个$n \in \mathbb{N}$
> >
> > - 从有理数的 archimedean 性，可以找到一个整数$U_n$，使得$U_n(1/(1+n)) > M$
> > - 同理可以找到一个整数$L_n$，使得$L_n(1/(1+n)) < x_0$
> >
> > 对于每个$n$,$S_n=\{i\in \mathbb{Z}|i/(1+n) \text{ is an upper bound of } E\}$,有最小元，记作$K_n$
> >
> > - $a_n = K_n/(1+n)$的每一项都是$E$的上界
> > - $b_n = (K_n-1)/(1+n)$的每一项都不是$E$的上界
> >
> > 接下来要证明$a_n$和$b_n$是 cauchy 列，且它们是 cauchy 等价的，即$[a_n]=[b_n]$
> >
> > $a_n - a_{n'}=K_n/(1+n) - K_{n'}/(1+n') \geq K_n/(1+n) - (K_n-1)/(1+n) \geq 1/(1+n)$
> >
> > $a_n - b_{n'} = K_n/(1+n) - K_{n'}/(1+n') \leq (K_{n'}-1)/(1+n') - K_{n'}/(1+n') \leq -1/(1+n')$
> >
> > 因此对于任意的$\epsilon \in \mathbb{Q} \wedge \epsilon > 0$，存在$N\in \mathbb{N} \wedge N > 1/\epsilon$，使得对于任意$n,n' \geq N$，有$|a_n - a_{n'}| \leq 1/N \leq \epsilon$，即$a_n$是 cauchy 列
> >
> > 容易证明$a_n \sim_{c} b_n$；$b_n$也是 cauchy 列;因此$[a_n]=[b_n]$
> >
> > 因为$a_n$的每一项都是$E$的上界，所以$[(a_n)_{n=0}]$是$E$的上界
> >
> > 因为$b_n$的每一项都不是$E$的上界，所以$[(b_n)_{n=0}]$小于$E$的每一个上界
> >
> > $s=[a_n] = [b_n]$满足最小上界性质，即$s$是$E$的最小上界
> >
> > Q.E.D.

$\textbf{Definition}$. (上确界) if E has a upper bound, then the least upper bound of $E$ is the supremum of $E$,denoted by $\sup(E)$

### 幂运算

因为实数域是一个有序域，因此可以定义**整数幂**

下面开始逐步定义实数的有理数次幂。

#### 正整数次方根

Let $x \geq 0$ be a non-negative real, and let $n \geq 1$ be a positive integer.
We define $x^{1/n}$, also known as the $n$th root of $x$, by the formula

$$
x^{1/n} := \sup\{y \in \mathbb{R} : y \geq 0 \text{ and } y^n \leq x\}
$$

We often write $\sqrt{x}$ for $x^{1/2}$.

Note we do not define the $n$th root of a negative number. In fact, we will leave the
$n$th roots of negative numbers undefined for the rest of the text (one can define these
$n$th roots once one defines the complex numbers, but we shall refrain from doing so).

> [!lemma] $n$ 次方根的存在性
> (Existence of $n$th roots). _Let $x \ge 0$ be a non-negative real, and let $n \ge 1$ be a positive integer. Then the set $E := \{y \in \mathbf{R} : y \ge 0 \text{ and } y^n \le x\}$ is nonempty and is also bounded above. In particular, $x^{1/n}$ is a real number._
>
> > [!note]- 证明
> > The set $E$ contains 0 (why?), so it is certainly not empty. Now we show it has an upper bound. We divide into two cases: $x \le 1$ and $x > 1$. First suppose that we are in the case where $x \le 1$. Then we claim that the set $E$ is bounded above by 1. To see this, suppose for sake of contradiction that there was an element $y \in E$ for which $y > 1$. But then $y^n > 1$ (why?), and hence $y^n > x$, a contradiction. Thus $E$ has an upper bound. Now suppose that we are in the case where $x > 1$. Then we claim that the set $E$ is bounded above by $x$. To see this, suppose for contradiction that there was an element $y \in E$ for which $y > x$. Since $x > 1$, we thus have $y > 1$. Since $y > x$ and $y > 1$, we have $y^n > x$ (why?), a contradiction. Thus in both cases $E$ has an upper bound, and so $x^{1/n}$ is finite. $\square$

**Lemma** _Let $x, y \ge 0$ be non-negative reals, and let $n, m \ge 1$ be positive integers._

_(a) If $y = x^{1/n}$, then $y^n = x$._
_(b) Conversely, if $y^n = x$, then $y = x^{1/n}$._
_(c) $x^{1/n}$ is a non-negative real number, and is positive iff $x$ is positive._
_(d) We have $x > y$ if and only if $x^{1/n} > y^{1/n}$._
_(e) If $x > 1$, then $x^{1/k}$ is a decreasing function of $k$, where $k$ ranges over the positive integers; that is to say, $x^{1/k} < x^{1/l}$ whenever $k > l$. If $0 < x < 1$, then $x^{1/k}$ is an increasing function of $k$ (i.e., $x^{1/k} > x^{1/l}$ whenever $k > l$). If $x = 1$, then $x^{1/k} = 1$ for all $k$._
_(f) We have $(xy)^{1/n} = x^{1/n} y^{1/n}$._
_(g) We have $(x^{1/n})^{1/m} = x^{1/nm}$._

---

> [!lemma] 伯努利不等式
> 伯努利不等式 ($Bernoulli's\ Inequality$)：对任意 $x \geq -1$ 与 $n \in \mathbb{N}^+$，有 $(1+x)^n \geq 1+nx$。
>
> > [!note]- 证明
> > 数学归纳法我们要证明命题 $P(n): (1+x)^n \geq 1+nx$，其中 $x \geq -1, n \in \mathbb{N}^+$。
> >
> > 1. 奠基步 (Base Case)当 $n=1$ 时：左边 $= (1+x)^1 = 1+x$右边 $= 1+1 \cdot x = 1+x$显然 $1+x \geq 1+x$ 成立。
> > 1. 归纳假设 (Inductive Hypothesis)假设当 $n=k$ ($k \geq 1$) 时命题成立，即：$$(1+x)^k \geq 1+kx$$
> > 1. 归纳递推 (Inductive Step)我们需要证明当 $n=k+1$ 时命题也成立。考虑 $(1+x)^{k+1}$：$$(1+x)^{k+1} = (1+x)^k \cdot (1+x)$$利用归纳假设 $(1+x)^k \geq 1+kx$，由于 $x \geq -1$，所以 $1+x \geq 0$，不等号方向不变：$$(1+x)^{k+1} \geq (1+kx)(1+x)$$展开右边的乘积：$$(1+kx)(1+x) = 1 + x + kx + kx^2 = 1 + (k+1)x + kx^2$$因为 $k$ 是正整数且 $x^2 \geq 0$，所以 $kx^2 \geq 0$。舍弃这一项后不等式依然成立：$$1 + (k+1)x + kx^2 \geq 1 + (k+1)x$$因此：$$(1+x)^{k+1} \geq 1 + (k+1)x$$命题对 $n=k+1$ 成立。结论： 根据数学归纳法，对于所有 $n \in \mathbb{N}^+$，伯努利不等式均成立。

---

> [!proposition] 方根性质 (a)：若 $y = x^{1/n}$，则 $y^n = x$
> 设 $x \geq 0$，$n \geq 1$ 为正整数。若 $y = x^{1/n}$，则 $y^n = x$。
>
> > [!note]- 证明
> > 若 $y = x^{1/n}$，则 $y^n = x$ 我们使用反证法，分别排除 $y^n < x$ 和 $y^n > x$ 的可能性。
> > 排除 $y^n < x$假设 $y^n < x$。我们要找一个微小的正数 $\epsilon > 0$，使得 $(y + \epsilon)^n$ 仍然小于 $x$。如果能找到这样的 $\epsilon$，那么 $y+\epsilon$ 也会落在集合 $E$ 中，这与 $y$ 是 $E$ 的上确界矛盾。利用二项式展开或不等式：当 $0 < \epsilon < 1$ 时，$$(y+\epsilon)^n = \sum_{k=0}^n \binom{n}{k} y^{n-k} \epsilon^k = y^n + \epsilon \sum_{k=1}^n \binom{n}{k} y^{n-k} \epsilon^{k-1}$$由于 $\epsilon < 1$，上式可放缩为：$$(y+\epsilon)^n < y^n + \epsilon \left( \sum_{k=1}^n \binom{n}{k} y^{n-k} \right)$$令常数 $C = \sum_{k=1}^n \binom{n}{k} y^{n-k}$。为了使 $(y+\epsilon)^n < x$，我们只需要取 $\epsilon < \frac{x - y^n}{C}$。这样我们就找到了一个 $y + \epsilon \in E$，且 $y + \epsilon > y$，与 $y = \sup E$ 矛盾。
> >
> > 排除 $y^n > x$ 的可能性已知条件：$E = \{z \in \mathbb{R} : z \geq 0 \text{ 且 } z^n \leq x\}$$y = \sup E$
> > 证明（反证法）：假设 $y^n > x$。
> > 我们的目标是找到一个更小的上界 $y - \epsilon$，从而否定 $y$ 是最小上界（Least Upper Bound）。
> > 第一步：构造 $\epsilon$我们希望找到 $\epsilon \in (0, y)$，使得 $(y - \epsilon)^n > x$。
> > 利用伯努利不等式 $(1-h)^n \geq 1-nh$（其中 $n \geq 1, h \leq 1$），我们对 $(y - \epsilon)^n$ 进行放缩：$$(y - \epsilon)^n = y^n \left( 1 - \frac{\epsilon}{y} \right)^n \geq y^n \left( 1 - n \cdot \frac{\epsilon}{y} \right) = y^n - n\epsilon y^{n-1}$$为了保证 $(y - \epsilon)^n > x$，只需令下界大于 $x$：$$y^n - n\epsilon y^{n-1} > x \implies y^n - x > n\epsilon y^{n-1}$$由于假设 $y^n - x > 0$，且 $n, y$ 均为正数，我们可以取：$$\epsilon = \frac{y^n - x}{2ny^{n-1}}$$显然 $\epsilon > 0$。同时，由于 $y^n - x < y^n$（因为 $x \geq 0$），可以推导出 $\epsilon < \frac{y^n}{2ny^{n-1}} = \frac{y}{2n} < y$，因此 $y - \epsilon$ 仍是一个正实数。
> > 第二步：证明 $y - \epsilon$ 是 $E$ 的上界
> > 对于集合 $E$ 中的任意元素 $z$，根据定义有 $z^n \leq x$。由第一步的构造可知：$$(y - \epsilon)^n > x \geq z^n$$在非负实数范围内，幂函数 $f(t) = t^n$ 是严格单调递增的。因此：$$(y - \epsilon)^n > z^n \implies y - \epsilon > z$$既然对于所有的 $z \in E$ 都有 $z < y - \epsilon$，那么 $y - \epsilon$ 是 $E$ 的一个上界。
> >
> > 第三步：引出矛盾
> > 根据上确界的定义，$y$ 必须是 $E$ 的最小上界。然而：$$y - \epsilon < y$$我们找到了一个比 $y$ 更小的上界 $y - \epsilon$，这与 $y = \sup E$ 矛盾。结论：假设 $y^n > x$ 不成立。结合之前对 $y^n < x$ 的排除，根据实数的三分律，必然有：$$y^n = x$$

---

> [!proposition] 方根性质 (b)：若 $y^n = x$，则 $y = x^{1/n}$
> 设 $x, y \geq 0$，$n \geq 1$ 为正整数。若 $y^n = x$，则 $y = x^{1/n}$。
>
> > [!note]- 证明
> > 若 $y^n = x$ ($y \geq 0$)，则 $y = x^{1/n}$根据定义，$x^{1/n} = \sup E$，其中 $E = \{z \in \mathbb{R} : z \geq 0 \text{ 且 } z^n \leq x\}$。
> > $y$ 是 $E$ 的一个上界：
> > 对于任意 $z \in E$，根据定义有 $z^n \leq x$。因为已知 $x = y^n$，所以 $z^n \leq y^n$。由于在非负实数范围内，函数 $f(t) = t^n$ 是严格单调递增的，因此 $z \leq y$。所以 $y$ 是集合 $E$ 的上界。
> > $y$ 是 $E$ 的最小上界：
> > 由于 $y^n = x$ 且 $y \geq 0$，根据集合 $E$ 的定义，显然有 $y \in E$。任何集合的上界如果属于该集合本身，则它必然是最小上界（即该集合的最大值）。因此 $y = \sup E = x^{1/n}$。结论：$n$ 次方根与其逆运算 $y^n$ 在非负实数域上是互一对应的。

---

性质（c）前半句显然，后半句由实数域是有序幺环，而有序环是无零因子环，由无零因子幺环的性质可得后半句。

---

性质D显然

---

> [!lemma] 大于 $1$ 的实数的正整数次方根大于 $1$
> 若 $x > 1$，则对于任何正整数 $n$，$x^{1/n} > 1$。
>
> > [!note]- 证明
> > 若 $x^{1/n} \leq 1$，则 $(x^{1/n})^n \leq 1^n = 1$，即 $x \leq 1$，与假设矛盾。Q.E.D.

> [!lemma] 小于 $1$ 的正实数的正整数次方根小于 $1$
> 若 $0 < x < 1$，则对于任何正整数 $n$，$0 < x^{1/n} < 1$。
>
> > [!note]- 证明
> > 若 $x^{1/n} \geq 1$，则 $x \geq 1^n = 1$，与假设矛盾。Q.E.D.

> [!proposition] 方根性质 (e)：正整数次方根关于根指数的单调性
> 设 $k, l$ 为正整数且 $k > l$。
> 若 $x > 1$，则 $x^{1/k} < x^{1/l}$（$x^{1/k}$ 随 $k$ 递减）。
> 若 $0 < x < 1$，则 $x^{1/k} > x^{1/l}$（$x^{1/k}$ 随 $k$ 递增）。
> 若 $x = 1$，则 $x^{1/k} = 1$。
>
> > [!note]- 证明
> > 当 $x > 1$ 时令 $y_k = x^{1/k}$， $y_l = x^{1/l}$。根据性质 (a)，我们有 $y_k^k = x$ 且 $y_l^l = x$。
> >
> > 比较 $y_k$ 与 $y_l$：假设 $y_k \geq y_l$。由于 $y_k > 1$ 且 $k > l$，根据幂运算性质：$$y_k^k = y_k^{k-l} \cdot y_k^l$$因为 $y_k > 1$ 且 $k-l \geq 1$，所以 $y_k^{k-l} > 1$。
> > 又因我们假设 $y_k \geq y_l$，则 $y_k^l \geq y_l^l$。
> > 结合上述两点：$$x = y_k^k = y_k^{k-l} \cdot y_k^l > 1 \cdot y_l^l = x$$即得出 $x > x$ 的矛盾。
> > 结论： 因此必须有 $y_k < y_l$，即 $x^{1/k} < x^{1/l}$。
> >
> > 当 $0 < x < 1$ 时同样令 $y_k = x^{1/k}$， $y_l = x^{1/l}$。
> >
> > 比较 $y_k$ 与 $y_l$：假设 $y_k \leq y_l$。由于 $0 < y_k < 1$ 且 $k-l \geq 1$，所以 $y_k^{k-l} < 1$。
> > 又因我们假设 $y_k \leq y_l$，则 $y_k^l \leq y_l^l$。
> > 结合两点：$$x = y_k^k = y_k^{k-l} \cdot y_k^l < 1 \cdot y_l^l = x$$即得出 $x < x$ 的矛盾。
> >
> > 结论： 因此必须有 $y_k > y_l$，即 $x^{1/k} > x^{1/l}$。
> >
> > 当 $x = 1$ 时设 $y = 1^{1/k}$。根据性质 (b)，只要证明 $1^k = 1$ 即可说明 $1 = 1^{1/k}$。显然，在有理数和实数的乘法定义下，单位元的任意有限次幂仍为单位元。
> > 因此 $1^{1/k} = 1$ 对所有正整数 $k$ 成立，故 $x^{1/k} = x^{1/l} = 1$。

---

> [!proposition] 方根性质 (f)：乘积的方根等于方根的乘积
> 设 $x, y \geq 0$，$n \geq 1$ 为正整数，则 $(xy)^{1/n} = x^{1/n}y^{1/n}$。我们已知对于 $x, y \geq 0$ 和 $n \geq 1$，实数的 $n$ 次方根是唯一存在的，且满足 $(x^{1/n})^n = x$。
>
> > [!note]- 证明
> > 令 $\alpha = x^{1/n}$，$\beta = y^{1/n}$。根据性质 (a)，有 $\alpha^n = x$ 且 $\beta^n = y$。考虑乘积 $\alpha\beta$。根据实数乘法的交换律和结合律：$$(\alpha\beta)^n = \alpha^n \beta^n = x \cdot y = xy$$现在我们得到了 $(\alpha\beta)^n = xy$。
> > 根据性质 (b)（即：若 $z^n = X$ 且 $z \geq 0$，则 $z = X^{1/n}$），将 $z = \alpha\beta$ 和 $X = xy$ 代入：$$\alpha\beta = (xy)^{1/n}$$将 $\alpha, \beta$ 原值代回，即得：$$x^{1/n}y^{1/n} = (xy)^{1/n}$$Q.E.D.

---

> [!proposition] 方根性质 (g)：重根号化简
> 设 $x \geq 0$，$n, m \geq 1$ 为正整数，则 $(x^{1/n})^{1/m} = x^{1/nm}$。
>
> > [!note]- 证明
> > 令 $y = (x^{1/n})^{1/m}$。根据性质 (a)，先对两边取 $m$ 次幂：$y^m = x^{1/n}$。再次对两边取 $n$ 次幂：$(y^m)^n = (x^{1/n})^n$。根据幂的乘法规则（对于整数幂 $(a^m)^n = a^{mn}$）：$y^{mn} = x$。根据性质 (b)，既然 $y^{mn} = x$ 且 $y \geq 0$，那么 $y$ 必须是 $x$ 的 $mn$ 次方根：$$y = x^{1/nm}$$Q.E.D.

---

一些的推论：

- $x>0, (x^n)^{1/n}=x$

> [!proposition] 整数次幂与正整数次方根的交换性
> $(x^a)^{1/b} = (x^{1/b})^a$（其中 $x > 0$，$a \in \mathbb{Z}$，$b \in \mathbb{Z}^+$）
>
> > [!note]- 证明
> > 令 $\alpha = (x^a)^{1/b}$。根据性质 (a,b)（即 $y = X^{1/n} \iff y^n = X$），两边取 $b$ 次幂得：$$\alpha^b = x^a$$令 $\beta = (x^{1/b})^a$。我们要证明 $\beta = \alpha$，根据根的唯一性，只要证明 $\beta^b = x^a$ 即可。对 $\beta$ 进行幂运算：$$\beta^b = ((x^{1/b})^a)^b$$根据整数幂的交换律 $(z^a)^b = z^{ab} = (z^b)^a$（这在抽象代数或实数的整数幂部分已经证明过）：$$\beta^b = ((x^{1/b})^b)^a$$再次根据性质 (a)，$(x^{1/b})^b = x$，代入上式得：$$\beta^b = x^a$$既然 $\alpha^b = x^a$ 且 $\beta^b = x^a$，由于 $b$ 次方根在正实数域是唯一的，所以：$$\alpha = \beta \implies (x^a)^{1/b} = (x^{1/b})^a$$

#### 有理数次幂

$\textbf{Definition}$ Let $x > 0$ be a positive real number, and let $q$ be a rational number. To define $x^q$, we write $q = a/b$ for some integer $a$ and positive integer $b$, and define

$$x^q := (x^{1/b})^a.$$

> [!lemma] 有理数次幂的良定义性
> Let $a, a'$ be integers and $b, b'$ be positive integers such that $a/b = a'/b'$, and let $x$ be a positive real number. Then we have $(x^{1/b'})^{a'} = (x^{1/b})^a$.
>
> > [!note]- 证明
> > There are three cases: $a = 0, a > 0, a < 0$. If $a = 0$, then we must have $a' = 0$ (why?) and so both $(x^{1/b'})^{a'}$ and $(x^{1/b})^a$ are equal to $1$, so we are done.
> >
> > Now suppose that $a > 0$. Then $a' > 0$ (why?), and $ab' = ba'$. Write $y := x^{1/(ab')} = x^{1/(ba')}$. we have $y = (x^{1/b'})^{1/a}$ and $y = (x^{1/b})^{1/a'}$; We thus have $y^a = x^{1/b'}$ and $y^{a'} = x^{1/b}$. Thus we have
> >
> > $$(x^{1/b'})^{a'} = (y^a)^{a'} = y^{aa'} = (y^{a'})^a = (x^{1/b})^a$$
> >
> > as desired.
> >
> > Finally, suppose that $a < 0$. Then we have $(-a)/b = (-a')/b'$. But $-a$ is positive, so the previous case applies and we have $(x^{1/b'})^{-a'} = (x^{1/b})^{-a}$. Taking the reciprocal of both sides we obtain the result.
> >
> > Q.E.D.

Thus $x^q$ is well-defined for every rational $q$. Note that this new definition is consistent with our old definition for $x^{1/n}$ (why?) and is also consistent with our old definition for $x^n$ (why?).

**Lemma** Let $x, y > 0$ be positive reals, and let $q, r$ be rationals.

(a) $x^q$ is a positive real.
(b) $x^{q+r} = x^q x^r$ and $(x^q)^r = x^{qr}$.
(c) $x^{-q} = 1/x^q$.
(d) If $q > 0$, then $x > y$ if and only if $x^q > y^q$.
(e) If $x > 1$, then $x^q > x^r$ if and only if $q > r$. If $x < 1$, then $x^q > x^r$ if and only if $q < r$.
(f) $(xy)^q = x^q y^q$.

---

> [!lemma] 大于 $1$ 的实数的正有理数次幂大于 $1$
> 若 $x > 1$ 且 $q \in \mathbb{Q}, q > 0$，则 $x^q > 1$。
>
> > [!note]- 证明
> > 设 $q = a/b$，其中 $a, b \in \mathbb{Z}^+$。因为 $x > 1$，由方根性质可知 $x^{1/b} > 1$。由于 $a \geq 1$，正实数大于 1 的正整数次幂仍然大于 1（由归纳法易得），故 $(x^{1/b})^a > 1$，即 $x^q > 1$。

> [!proposition] 有理数次幂关于指数的单调性
> （性质 e）设 $x > 0$ 为实数，$q, r$ 为有理数。若 $x > 1$，则 $x^q > x^r \iff q > r$。若 $0 < x < 1$，则 $x^q > x^r \iff q < r$。
>
> > [!note]- 证明
> > 1. 情况 $x > 1$ 的证明我们先证充分性：若 $q > r$，则 $x^q > x^r$。令 $q - r = \delta$。因为 $q > r$，所以 $\delta$ 是一个正有理数。根据有理数幂的性质 (b)：$$x^q = x^{r + \delta} = x^r \cdot x^\delta$$由于 $x > 1$ 且 $\delta > 0$，根据引理 1，可知 $x^\delta > 1$。又因为 $x^r > 0$（性质 a），不等式两边同乘 $x^r$ 保持方向：$$x^r \cdot x^\delta > x^r \cdot 1 \implies x^q > x^r$$再证必要性：若 $x^q > x^r$，则 $q > r$。使用反证法。若 $q \leq r$，则根据三分律：若 $q = r$，则 $x^q = x^r$，矛盾。若 $q < r$，则根据刚才证得的充分性，应有 $x^q < x^r$，与已知矛盾。因此必有 $q > r$。
> > 2. 情况 $0 < x < 1$ 的证明我们同样先证充分性：若 $q > r \implies x^q < x^r$。令 $y = 1/x$。因为 $0 < x < 1$，所以 $y > 1$。根据有理数幂的性质 (c) 和 (f)：$$x^q = (1/y)^q = 1/y^qx^r = (1/y)^r = 1/y^r$$因为 $y > 1$ 且 $q > r$，由第 1 部分已证结论可知 $y^q > y^r$。由于 $y^q, y^r$ 均为正数，取倒数会改变不等号方向：$$\frac{1}{y^q} < \frac{1}{y^r} \implies x^q < x^r$$必要性（若 $x^q > x^r \implies q < r$）同理可用反证法导出。
> >
> > Q.E.D.

---

实数域上的实数幂，需要有了极限的概念才好定义。
