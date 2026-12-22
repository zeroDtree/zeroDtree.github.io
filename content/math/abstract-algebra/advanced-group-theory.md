---
title: 群论(高等群论)
tags:
  - 抽象代数
---

- [1. 前置](#1-前置)
- [2. 同构定理(Isomorphism Theorems)](#2-同构定理isomorphism-theorems)
  - [2.1. 第一同构定理(First Isomorphism Theorem)](#21-第一同构定理first-isomorphism-theorem)
  - [2.2. 引理 1](#22-引理-1)
  - [2.3. 引理 2](#23-引理-2)
  - [2.4. 第二同构定理(Second Isomorphism Theorem)](#24-第二同构定理second-isomorphism-theorem)
  - [2.5. 第三同构定理(Third Isomorphism Theorem)](#25-第三同构定理third-isomorphism-theorem)
  - [2.6. 一些性质](#26-一些性质)
- [3. Sylow Theorems](#3-sylow-theorems)
  - [3.1. Cauchy's Theorem](#31-cauchys-theorem)
  - [3.2. Sylow's Theorems](#32-sylows-theorems)
  - [3.3. First Sylow Theorem](#33-first-sylow-theorem)
  - [3.4. Second Sylow Theorem](#34-second-sylow-theorem)
  - [3.5. Third Sylow Theorem](#35-third-sylow-theorem)

## 1. 前置

- [[math/abstract-algebra/group-theory-2]]

## 2. 同构定理(Isomorphism Theorems)

### 2.1. 第一同构定理(First Isomorphism Theorem)

设 $\phi: G \to G'$ 是群 $G$ 到 $G'$ 的同态，则$G/\ker [\phi] \cong \phi(G)$

### 2.2. 引理 1

$N\triangleleft G, \gamma: G \to G/N$为经典同态映射，$A=\{L\triangleleft G \mid N \leq L\},B=\{L' \triangleleft (G/N)\}$，则$\phi: A \to B = \gamma[L]$为双射

### 2.3. 引理 2

$HN = \{hn \mid h \in H, n \in N\}$
$H\vee N = \bigcap \{E\leq G \mid HN \subseteq E\}$,$H\vee N$为包含$HN$的最小子群

$N\triangleleft G,H\leq G$,则$H\vee N = HN = NH$，且若$H\triangleleft G$，则$H\vee N = HN = NH \triangleleft G$

### 2.4. 第二同构定理(Second Isomorphism Theorem)

$N \triangleleft G,H\leq G$,则$(HN)/N \cong H/(H\cap N)$

### 2.5. 第三同构定理(Third Isomorphism Theorem)

$K \triangleleft H \triangleleft G$,则$G/H \cong (G/K)/(H/K)$

### 2.6. 一些性质

$N\triangleleft G,H\leq G \Rightarrow (H\cap N) \triangleleft H$

## 3. Sylow Theorems

Sylow Theorems部分的 $p$ 都是素数

let $X$ be a set and $G$ a group. A group action of $G$ on $X$ is a function $\phi: G \times X \to X$ such that

将$\phi(g,x)$记为$g \cdot x$或$gx$

- $e \cdot x = x$ for all $x \in X$
- $(gh) \cdot x = g \cdot (h \cdot x)$ for all $g,h \in G$ and $x \in X$

定义关系$x \sim y$当且仅当存在$g \in G$使得$y = g \cdot x$

$x$的等价类记作$[x]=:Gx=\{gx \mid g \in G\}$,也称作$x$的轨道(orbit)

$G_x=\{g \in G \mid g \cdot x = x\}$, 易得$G_x$是$G$的子群

$G\text{-}set$的一个结论：$|Gx| = |G:G_x|$(等势)

$X_G=\{x \in X \mid g \cdot x = x \text{ for all } g \in G\}$

若$X$为有限集，则

$$
|X| = \sum_{x \in X} |Gx|
$$

$$
|X| = |X_G| + \sum_{x \in X \setminus X_G} |Gx|
$$

**Theorem**. let $G$ be a group of order $p^n$ and let $X$ be a finite $G\text{-}set$. Then $|X| \equiv |X_G| \pmod{p}$

$p\text{-}group$: let $p$ be a prime number. A group $G$ is called a $p\text{-}group$ if every element of $G$ has order a power of $p$

### 3.1. Cauchy's Theorem

let $p$ be a prime number and $G$ a finite group and $p$ divides $|G|$. Then $G$ has an element of order $p$

**Corollary**. let $G$ be a finite group and $p$ a prime number. Then $G$ is a $p\text{-}group$ if and only if $|G|$ is a power of $p$

### 3.2. Sylow's Theorems

$H\leq G$

$N[H]=G_H=\{g \in G \mid gHg^{-1}=H\}$,易得$N[H]$是最大的以$H$为正规子群的$G$的子群，$N[H]$称作$H$在$G$中的正规化子(normalizer)

**Lemma**. Let H be a p-subgroup of a finite group G. Then $(N[H]:H) = (G:H)$

**Corollary**. let $H$ be a p-subgroup of finite group $G$. If p divides $(G:H)$, then $N[H] \not= H$

### 3.3. First Sylow Theorem

Let $G$ be a finite group and $p$ a prime number. if $|G|=p^n m$ where $p$ does not divide $m$, then

- $G$ contains a subgroup of order $p^i$ for each $i$ where $1\leq i \leq n$
- Every subgroup of order $p^i$ is normal in some subgroup of order $p^{i+1}$ for $1\leq i < n$

### 3.4. Second Sylow Theorem

A Sylow $p$-subgroup of $G$ is a maximal $p$-subgroup of $G$, that is a $p$-subgroup contained no larger $p$-subgroup of $G$

Let $P_1$ and $P_2$ be Sylow $p$-subgroups of a finite group $G$. Then $P_1$ and $P_2$ are conjugate in $G$

### 3.5. Third Sylow Theorem

if $G$ is a finite group and $p$ is a prime number and $p$ divides $|G|$, then the number of Sylow $p$-subgroups of $G$ is congruent to $1$ modulo $p$ and divides $|G|$
