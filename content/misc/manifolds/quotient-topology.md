---
title: 商拓扑
tags:
  - 拓扑
---

#### 商拓扑

对于一个拓扑空间$(X,\tau)$,$X$上的一个等价关系$\sim$，$X/\sim$为所有等价类组成的集合。

定义映射$\pi:X \to X/\sim,\pi(x)=[x]$

定义集合$\tau'=\{U \subseteq X/\sim \mid \pi^{-1}(U) \in \tau\}$

> [!abstract] 商拓扑的拓扑公理
> $(X/\sim,\tau')$是$X/\sim$上的拓扑，称为$X$上的**商拓扑**(quotient topology)。简记为$X/\sim$。
>
> > [!note]- 推导
> > 集合$\tau'$有以下性质
> >
> > - $\emptyset \in \tau'$,$X/\sim \in \tau'$
> > - $\tau'$中任意并仍在$\tau'$中,因为$\pi^{-1}(\bigcup_{i \in I}U_i)=\bigcup_{i \in I}\pi^{-1}(U_i) \in \tau$
> > - $\tau'$中有限交仍在$\tau'$中,因为$\pi^{-1}(\bigcap_{i=1}^nU_i)=\bigcap_{i=1}^n\pi^{-1}(U_i) \in \tau$
> >
> > 因此，$(X/\sim,\tau')$是$X/\sim$上的拓扑，称为$X$上的**商拓扑**(quotient topology)。简记为$X/\sim$。

> [!abstract] 商映射的连续性
> 根据定义，$\pi$是连续映射。
>
> > [!note]- 推导
> > 因为商空间中开集的逆像是原空间的开集。

**商空间上的诱导映射**,设 $\sim$ 是拓扑空间 $S$ 上的等价关系，$S/\sim$ 为商拓扑。假设函数 $f: S \to Y$ 是从 $S$ 到另一个拓扑空间 $Y$ 的映射，且在每个等价类上是常值函数。则它诱导( induced )出映射 $\bar{f}: S/\sim \to Y$，定义为：

$$
\bar{f}([p]) = f(p) \quad \text{for } p \in S.
$$

An equivalence relation $\sim$ on a topological space $S$ is said to be **open** if the projection map $\pi : S \to S/\sim$ is open.

#### 性质

$\textbf{Proposition}$ The induced map $\overline{f} : S/∼ \to Y$ is continuous if and only if the map $f : S \to Y$ is continuous.

> [!proposition] Hausdorff 商空间的等价类闭性
> If the quotient space $S/∼$ is Hausdorff, then the equivalence class $[p]$ of any point $p$ in $S$ is closed in $S$.
>
> > [!note]- 证明
> > 因为Hausdorff一定是T1空间，一个等价类是一个单点集，所以是闭集，又因为$\pi$是连续映射，所以等价类是闭集。

$\textbf{Theorem}$ Suppose $\sim$ is an open equivalence relation on a topological space $S$. Then the quotient space $S/\sim$ is Hausdorff if and only if the graph $R$ of $\sim$ is closed in $S \times S$.

> [!theorem] 开商映射下的基
> Let $\sim$ be an open equivalence relation on a topological space $S$ with projection $\pi : S \to S/\sim$. If $B = \{B_\alpha\}$ is a basis for $S$, then its image $\{\pi(B_\alpha)\}$ under $\pi$ is a basis for $S/\sim$.
>
> > [!note]- 证明
> > 因为$\pi$是开映射和连续映射，所以$\pi$是同胚映射，同胚映射将基映射为基。

> [!corollary] 开等价关系保持第二可数性
> If $\sim$ is an open equivalence relation on a second-countable space $S$, then the quotient space $S/\sim$ is second countable.
>
> > [!note]- 证明
> > 因为同胚映射保留第二可数性。
