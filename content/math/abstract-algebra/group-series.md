---
title: 群论(群列)
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/group-theory-2]]

## 定义

$I=\{0,1,2,\cdots,n\}$是一个有限的指标集

- 称$\mathcal{G}=\{G_i \mid i \in I \wedge G_i \leq G_{i+1} \wedge G_0 = \{e\} \wedge G_n = G\}$为$G$的**群列**(Series of Groups)

- 称$\mathcal{G}=\{G_i \mid i \in I \wedge G_i \triangleleft G_{i+1} \wedge G_0 = \{e\} \wedge G_n = G\}$为$G$的**次正规群列**(Subnormal Series of Groups)

- 称$\mathcal{G}=\{G_i \mid i \in I \wedge G_i \triangleleft G \wedge G_0 = \{e\} \wedge G_n = G\}$为$G$的**正规群列**(Normal Series of Groups)

- 若$\mathcal{G_1} \subseteq \mathcal{G_2}$，则称$\mathcal{G_2}$为$\mathcal{G_1}$的**加细**(Refinement)

- 称两个次正规群列$\mathcal{G}=\{G_i\}$和$\mathcal{H}=\{H_i\}$是**同构**的，若存在双射$\sigma: I \to I$，使得$H_{i}/H_{i-1} \cong G_{\sigma(i)}/G_{\sigma(i) - 1}$

- 称群$G$的一个次正规群列$\mathcal{G}=\{G_i\}$为**合成列**(Composition Series)，若$G_{i+1}/G_i$为单群 (即$G_i$是$G_{i+1}$的极大正规子群)

- 称群$G$的一个正规群列$\mathcal{G}=\{G_i\}$为**主列**(principal series,chief series)，若$G_{i+1}/G_i$为单群(simple group)

- 称群$G$是**可解列**，若$G$有一个合成列$\mathcal{G}=\{G_i\}$，且$G_{i+1}/G_{i}$为交换群

## 性质

1. (zassenhaus 引理(butterfly lemma))$H^*$ 为 $H$ 的正规子群，$K^*$ 为 $K$ 的正规子群，则有 $H^*(K\cap H) / H^*(H\cap K^*) \cong K^*(H\cap K) / K^*(H^*\cap K) \cong (H\cap K)/(H^* \cap K) (H \cap K^*)$

   ![[math/abstract-algebra/images/butterfly.jpg]]

1. 对于一个群$G$的任意两个次正规群列，存在一个同构的加细。
1. Jordan-Hölder 定理：一个群的两个合成列(主列)同构
1. 若$G$有一个合成列(主列)，$N$是$G$的正规子群，则$G$有一个包含$N$的合成列(主列)
