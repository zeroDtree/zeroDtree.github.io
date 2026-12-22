---
title: 同态映射
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/binary-operations]]

## 定义

- **同态映射**: 集合$A$和$A'$上有二元运算$*$和$*'$，称$\phi:A\rightarrow A'$为同态映射，如果$\forall a,b\in A,\phi(a*b)=\phi(a)*'\phi(b)$
- **同构映射**: 称$\phi:A\rightarrow A'$为同构映射，如果$\phi$是双射且是同态映射
- 若(某性质$P$在 $A$ 中成立 $\implies$ 性质$P$在$\phi[A]$也成立)，则称同态映射**保留**$P$
- 称$\{a\in A| \phi(a)=e'\}$为同态映射的**核**，记作$Ker(\phi)$

## 性质

1. 同态映射保留交换律
2. 同态映射保留结合律
3. 同态映射保留单位元：设$e$是$A$的单位元，则$\phi(e)$是$\phi[A]$的单位元
   (这个单位元是$\phi[A]$的单位元，不一定是$A'$的单位元，而且$A'$不一定有单位元。)
4. 同态映射保留逆元: 设$a^{-1}$是$a$的逆元，则$\phi(a^{-1})$是$\phi(a)$的逆元
5. 同态映射保留子集的封闭性：$a',b'\in \phi[G']\implies a'b'\in \phi[G']$
6. 同态映射的复合为同态映射。
7. 同态映射的逆像保留子集的封闭性，即，$a,b\in \phi^{-1}[H'],H' \sub A' \Rightarrow ab\in \phi^{-1}[H']$
