---
title: 一些标准的极限
tags:
  - 数学分析
---

## 前置

- [[math/analysis/convergence]]

## 一些标准的极限

> [!proposition] 指数数列的极限
> Let $0 < x < 1$. Then we have $\lim_{n \to \infty} x^n = 0$.
>
> > [!note]- 证明
> > Since $0 < x < 1$, one can show that the sequence $(x^n)_{n=1}^\infty$ is decreasing (why?). On the other hand, the sequence $(x^n)_{n=1}^\infty$ has a lower bound of $0$. Thus the sequence $(x^n)_{n=1}^\infty$ converges to some limit $L$. Since $x^{n+1} = x \times x^n$, we thus see from the limit laws that $(x^{n+1})_{n=1}^\infty$ converges to $xL$. But the sequence $(x^{n+1})_{n=1}^\infty$ is just the sequence $(x^n)_{n=2}^\infty$ shifted by one, and so they must have the same limits (why?). So $xL = L$. Since $x \neq 1$, we can solve for $L$ to obtain $L = 0$. Thus $(x^n)_{n=1}^\infty$ converges to $0$.

---

> [!proposition] $n$ 次根式的极限
> 对于任何 $x > 0$，均有：
>
> $$
> \lim_{n \to \infty} x^{1/n} = 1
> $$
>
> > [!note]- 证明
> > 过程我们分三种情况讨论：
> >
> > **情况 1：当 $x = 1$ 时**
> > 如果 $x = 1$，那么对于任何正整数 $n$，都有 $x^{1/n} = 1^{1/n} = 1$。显然：
> >
> > $$
> > \lim_{n \to \infty} 1 = 1
> > $$
> >
> > **情况 2：当 $x > 1$ 时**
> > 令 $x^{1/n} = 1 + h_n$。由于 $x > 1$，显然有 $h_n > 0$。根据伯努利不等式 $(1+h)^n \ge 1+nh$：
> >
> > $$
> > x = (1 + h_n)^n \ge 1 + nh_n
> > $$
> >
> > 由此可得：
> >
> > $$
> > 0 < h_n \le \frac{x - 1}{n}
> > $$
> >
> > 当 $n \to \infty$ 时，$\frac{x - 1}{n} \to 0$。根据夹逼定理：
> >
> > $$
> > \lim_{n \to \infty} h_n = 0
> > $$
> >
> > 因此：
> >
> > $$
> > \lim_{n \to \infty} x^{1/n} = \lim_{n \to \infty} (1 + h_n) = 1 + 0 = 1
> > $$
> >
> > **情况 3：当 $0 < x < 1$ 时**
> > 令 $y = \frac{1}{x}$。因为 $0 < x < 1$，所以 $y > 1$。根据情况 2 的结论，我们知道：
> >
> > $$
> > \lim_{n \to \infty} y^{1/n} = 1
> > $$
> >
> > 利用极限的商法则：
> >
> > $$
> > \lim_{n \to \infty} x^{1/n} = \lim_{n \to \infty} \left( \frac{1}{y} \right)^{1/n} = \lim_{n \to \infty} \frac{1}{y^{1/n}} = \frac{1}{1} = 1
> > $$
> >
> > 综上所述，对于任何 $x > 0$，均有 $\lim_{n \to \infty} x^{1/n} = 1$。
> >
> > Q.E.D.

---
