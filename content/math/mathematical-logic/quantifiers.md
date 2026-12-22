---
title: 量词
tags:
  - 数理逻辑
---

## 量词换序

- $\forall x \forall y A(x,y) \Longleftrightarrow \forall y \forall x A(x,y)$
- $\exists x \exists y A(x,y) \Longleftrightarrow \exists y \exists x A(x,y)$

## 量词否定

- $\neg \forall x A(x) \Longleftrightarrow \exists x \neg A(x)$
- $\neg \exists x A(x) \Longleftrightarrow \forall x \neg A(x)$

## 量词辖域收缩扩张等值式

以下结论都可通过对$B$的真值分类讨论来证明

- $\forall x(A(x)\vee B) \Longleftrightarrow \forall x A(x)\vee B$
- $\forall x(A(x)\wedge B) \Longleftrightarrow \forall x A(x)\wedge B$
- $\forall x(A(x)\to B) \Longleftrightarrow \exists x A(x)\to B$
- $\forall x(B \to A(x)) \Longleftrightarrow B \to \forall x A(x)$
- $\exists x(A(x)\vee B) \Longleftrightarrow \exists x A(x)\vee B$
- $\exists x(A(x)\wedge B) \Longleftrightarrow \exists x A(x)\wedge B$
- $\exists x(A(x)\to B) \Longleftrightarrow \forall x A(x)\to B$
- $\exists x(B \to A(x)) \Longleftrightarrow B \to \exists x A(x)$

## 量词分配等值式

对$\forall x A(x)$的真值分类讨论来证明

- $\forall x(A(x)\wedge B(x)) \Longleftrightarrow \forall x A(x)\wedge \forall x B(x)$
- $\exists x(A(x)\vee B(x)) \Longleftrightarrow \exists x A(x)\vee \exists x B(x)$

## 蕴含否定

- $\neg \forall(A(x)\to B(x)) \Longleftrightarrow \exists x (A(x) \wedge \neg B(x))$
- $\neg \exists(A(x) \wedge B(x)) \Longleftrightarrow \forall x (A(x) \to \neg B(x))$

## 举例

> [!proposition] 函数复合的结合律
> 设 $f:A\to B$，$g:B\to C$，$h:C\to D$，则 $(h\circ g)\circ f = h\circ (g\circ f)$。
>
> > [!note]- 证明
> > 用到量词辖域收缩扩张等值式与量词交换。
> >
> > $(a,d)\in (h\circ g)\circ f \Longleftrightarrow \exists b((a,b)\in f \wedge (b,d)\in g\circ f) \Longleftrightarrow \exists b((a,b)\in f \wedge \exists c(c\in C \wedge (b,c)\in g \wedge (c,d)\in h)) \Longleftrightarrow \exists b \exist c ((a,b)\in f \wedge (b,c)\in g \wedge (c,d)\in h)$
> >
> > $(a,d)\in h\circ (g\circ f) \Longleftrightarrow \exists c((a,c)\in g\circ f \wedge (c,d)\in h) \Longleftrightarrow \exists c(\exists b((a,b)\in f \wedge (b,c)\in g) \wedge (c,d)\in h) \Longleftrightarrow \exists c \exist b ((a,b)\in f \wedge (b,c)\in g \wedge (c,d)\in h)$
> >
> > $\exists b \exist c ((a,b)\in f \wedge (b,c)\in g \wedge (c,d)\in h) \Longleftrightarrow \exists b \exist c ((a,b)\in f \wedge (b,c)\in g \wedge (c,d)\in h)$

2. $R$上的一致连续函数的定义(蕴含否定)

一致连续：$\forall \epsilon > 0, \exists \delta > 0, \forall x,y \in R, (|x-y| < \delta \to |f(x)-f(y)| < \epsilon)$ (is true)
一致连续的否定：$\exists \epsilon > 0, \forall \delta > 0, \exists x,y \in R, (|x-y| < \delta \wedge |f(x)-f(y)| \geq \epsilon)$ (is ture)

即只需要把任意和存在互换，然后否定最内层的命题。
