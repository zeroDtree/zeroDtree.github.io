---
title: 二元运算
tags:
  - 抽象代数
---

## 前置

- [[math/naive-set-theory/naive-set-theory-1]]

## 定义

- **binary operation**(二元运算, 二元操作): 称$(S, *)$为二元运算，若$S$为一个集合，$*$ 是一个映射, $*: S \times S \to S$, $*(a,b)=:(a*b)=:ab$
- **单位元**: 称$e \in S$为单位元，如果$\forall a \in S, e * a = a * e = a$
- **逆元**: 称$b \in S$为$a \in S$的逆元，如果$a * b = b * a = e$，记作$b=a^{-1}$
- **交换律**: 称$*$有交换律，如果$\forall a,b\in S, a * b = b * a$
- **结合律**：称$*$有结合律，如果$\forall a,b,c\in S, (a * b) * c = a * (b * c)$
- **子二元运算**（子运算）：设$X\subseteq S$，称$(X, *')$为$*$的子二元运算，若$*'$是$*$在$X$上的限制，即$*': X \times X \to X$，且$\forall a,b\in X, a *' b = a * b$

## 性质

1. 二元运算里的单位元唯一
2. 二元运算的单位元与这个运算的子运算的单位元不一定相等，除非子运算包含该运算的单位元
3. 二元运算里的逆元唯一
