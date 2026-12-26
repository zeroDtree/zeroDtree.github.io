---
title: 环论(有序环上的绝对值)
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/absolute-values-on-rings-without-zero-divisors]]

## 定义

设 $R$ 为[[math/abstract-algebra/ordered-rings|有序环]]。由有序环的性质，$R$ 是无零因子环。对 $x\in R$，定义

$$
|x|=\begin{cases}
x, & x\ge 0,\\
-x, & x<0.
\end{cases}
$$

称 $|x|$ 为 $x$ 的**绝对值**。这里 $|x|$ 取值在环 $R$ 中，大小比较用 $R$ 上的序。

## 三条公理

下面验证 $|\cdot|$ 满足[[math/abstract-algebra/absolute-values-on-rings-without-zero-divisors|无零因子环上的绝对值]]的三条公理。

先注意：对任意 $x\in R$，都有 $|x|\ge 0$，并且 $-|x|\le x\le |x|$。事实上，若 $x\ge 0$，则 $|x|=x$，从而 $-|x|\le 0\le x=|x|$；若 $x<0$，则 $|x|=-x>0$，从而 $-|x|=x<0<|x|$。

正定性：若 $x=0$，则 $|x|=0$。若 $x>0$，则 $|x|=x>0$；若 $x<0$，则 $|x|=-x>0$。故 $|x|=0 \iff x=0$。

乘性：若 $x=0$ 或 $y=0$，则 $xy=0$，故 $|xy|=0=|x||y|$。以下设 $x\neq 0$ 且 $y\neq 0$。

- 若 $x>0$ 且 $y>0$，则 $xy>0$，故 $|xy|=xy=|x||y|$。
- 若 $x>0$ 且 $y<0$，则 $xy<0$，故 $|xy|=-xy=x(-y)=|x||y|$。
- 若 $x<0$ 且 $y>0$，则 $xy<0$，故 $|xy|=-xy=(-x)y=|x||y|$。
- 若 $x<0$ 且 $y<0$，则 $(-x)>0$ 且 $(-y)>0$，从而 $xy=(-x)(-y)>0$，故 $|xy|=xy=(-x)(-y)=|x||y|$。

三角不等式：由 $-|x|\le x\le |x|$ 与 $-|y|\le y\le |y|$，相加得

$$
-(|x|+|y|)\le x+y\le |x|+|y|.
$$

若 $x+y\ge 0$，则 $|x+y|=x+y\le |x|+|y|$。若 $x+y<0$，则 $|x+y|=-(x+y)\le |x|+|y|$。

因此 $|\cdot|$ 是 $R$ 上的一个绝对值。