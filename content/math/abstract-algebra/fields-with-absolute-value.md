---
title: 域论(带绝对值的域)
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/ring-theory-1]]

---

## 正文

设 $F$ 为一个域。若存在映射

$$
|\cdot|:F\to [0,+\infty)
$$

满足对任意 $a,b\in F$：

1. $|a|=0 \iff a=0$；
2. $|ab|=|a||b|$；
3. $|a+b|\le |a|+|b|$；

则称 $|\cdot|$ 为 $F$ 上的一个**绝对值**，称 $(F,|\cdot|)$ 为一个**带绝对值的域**。
