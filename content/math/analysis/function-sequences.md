---
title: 函数序列
tags:
  - 数学分析
---

## 前置

- [[math/point-set-topology/metric-spaces]]
- [[math/measure-theory/s-integral]]

## 定义

本节假设函数的陪域为度量空间。
涉及到级数时，因为需要加法结构，因此要假设陪域为Banach空间。
涉及到柯西列时，需要用到完备性，因此要假设陪域为完备度量空间。
涉及到序关系时，要陪域为$\mathbb{R}$

- **（任意集合 $\to$ 度量空间）** Suppose $\{f_n\}$, $n = 1, 2, 3, \dots$, is a sequence of functions defined on a set $E$, and suppose that the sequence of numbers $\{f_n(x)\}$ converges for every $x \in E$. We can then define a function $f$ by $$f(x) = \lim_{n \to \infty} f_n(x) \quad (x \in E).$$ Under these circumstances we say that $\{f_n\}$ converges on $E$ and that $f$ is the _limit_, or the _limit function_, of $\{f_n\}$. Sometimes we shall use a more descriptive terminology and shall say that “$\{f_n\}$ converges to $f$ _pointwise_ on $E$” if above condition holds.
- **（任意集合 $\to$ Banach 空间）** If $\sum f_n(x)$ converges for every $x \in E$, and if we define
  $$f(x) = \sum_{n=1}^{\infty} f_n(x) \quad (x \in E),$$
  the function $f$ is called the _sum_ of the series $\sum f_n$.
- **（任意集合 $\to$ 度量空间）** We say that a sequence of functions $\{f_n\}, n = 1, 2, 3, \dots,$ converges _uniformly_ on $E$ to a function $f$ if for every $\varepsilon > 0$ there is an integer $N$ such that $n \ge N$ implies $$|f_n(x) - f(x)| \le \varepsilon$$ for all $x \in E$.
- 若 $X$ 是一个**拓扑空间**，且 $Y$ 是一个 **Banach 空间**（具备范数 $\|\cdot\|_Y$），则 $\mathscr{C}(X, Y)$ 表示定义域为 $X$、取值于 $Y$ 的所有**连续且有界**的函数集合。
  - 如果 $X$ 是**紧空间**，则连续性自动蕴含了有界性，此时 $\mathscr{C}(X, Y)$ 包含所有连续函数。
  - 对于每个 $f \in \mathscr{C}(X, Y)$，我们定义其**上确界范数**(Supremum Norm)为：
    $$\|f\| = \sup_{x \in X} \|f(x)\|_Y$$
  - 由于函数是有界的，故 $\|f\| < \infty$。
  - 显然，$\|f\| = 0$ 当且仅当对于所有 $x \in X$ 都有 $f(x) = 0$（即 $f$ 是零元素）。
  - 对于 $f, g \in \mathscr{C}(X, Y)$，利用 $Y$ 空间范数的三角不等式可知：
    $$\|f(x) + g(x)\|_Y \le \|f(x)\|_Y + \|g(x)\|_Y \le \|f\| + \|g\|$$
    因此有 $\|f + g\| \le \|f\| + \|g\|$。
- 如果我们定义 $f, g \in \mathscr{C}(X, Y)$ 之间的距离为 $\|f - g\|$，则 $\mathscr{C}(X, Y)$ 构成一个**度量空间**。更进一步地，由于 $Y$ 是 Banach 空间，$\mathscr{C}(X, Y)$ 本身也成为一个 **Banach 空间**。
- Accordingly, closed subsets of $\mathscr{C}(X)$ are sometimes called _uniformly closed_, the closure of a set $\mathscr{A} \subseteq \mathscr{C}(X)$ is called its _uniform closure_, and so on.

## 性质

1. **（任意集合 $\to$ 完备度量空间）** The sequence of functions $\{f_n\}$, defined on $E$, converges uniformly on $E$ if and only if for every $\varepsilon > 0$ there exists an integer $N$ such that $m \ge N$, $n \ge N$, $x \in E$ implies $$|f_n(x) - f_m(x)| \le \varepsilon.$$
2. **（任意集合 $\to$ 度量空间）** Suppose $$\lim_{n \to \infty} f_n(x) = f(x) \quad (x \in E).$$
   Put $$M_n = \sup_{x \in E} |f_n(x) - f(x)|.$$ Then $f_n \to f$ uniformly on $E$ if and only if $M_n \to 0$ as $n \to \infty$.
3. **（任意集合 $\to$ Banach 空间）** Suppose $\{f_n\}$ is a sequence of functions defined on $E$, and suppose $$|f_n(x)| \le M_n \quad (x \in E, n = 1, 2, 3, \dots).$$ Then $\sum f_n$ converges uniformly on $E$ if $\sum M_n$ converges.
4. **（度量空间 $\to$ 完备度量空间）** Suppose $f_n \to f$ uniformly on a set $E$ in a metric space. Let $x$ be a limit point of $E$, and suppose that
   $$\lim_{t \to x} f_n(t) = A_n \quad (n = 1, 2, 3, \dots).$$
   Then $\{A_n\}$ converges, and
   $$\lim_{t \to x} f(t) = \lim_{n \to \infty} A_n.$$
   In other words, the conclusion is that
   $$\lim_{t \to x} \lim_{n \to \infty} f_n(t) = \lim_{n \to \infty} \lim_{t \to x} f_n(t).$$
5. **（度量空间 $\to$ 完备度量空间）** If $\{f_n\}$ is a sequence of continuous functions on $E$, and if $f_n \to f$ uniformly on $E$, then $f$ is continuous on $E$.
6. **（紧空间 $\to \mathbb{R}$）** Suppose $K$ is compact, and
   - (a) $\{f_n\}$ is a sequence of continuous functions on $K$,
   - (b) $\{f_n\}$ converges pointwise to a continuous function $f$ on $K$,
   - (c) $f_n(x) \ge f_{n+1}(x)$ for all $x \in K, n = 1, 2, 3, \dots.$
     Then $f_n \to f$ uniformly on $K$.
7. $\mathscr{C}(X)$ is a complete metric space.
8. Let $\alpha$ be monotonically increasing on $[a, b]$. Suppose $f_n \in \mathscr{R}(\alpha)$ on $[a, b]$, for $n = 1, 2, 3, \dots$, and suppose $f_n \to f$ uniformly on $[a, b]$. Then $f \in \mathscr{R}(\alpha)$ on $[a, b]$, and
   $$
   \int_a^b f \, d\alpha = \lim_{n \to \infty} \int_a^b f_n \, d\alpha.
   $$
   其中$\mathscr{R}(\alpha)$表示关于 $\alpha$ 的 Riemann-Stieltjes 可积函数类。这个性质可以推广到多维，见下一条性质。
9. 设 $\alpha$ 是在 $\mathbb{R}^d$ 上的 L-S 函数，$\{f_n\}$ 是一列定义在超矩形 $I = (\mathbf{a}, \mathbf{b}]$ 上的函数，且每个 $f_n$ 在 $I$ 上关于 $\alpha$ 是 R-S 可积的。若 $f_n \to f$ 在 $I$ 上一致收敛，则 $f$ 在 $I$ 上关于 $\alpha$ 也是 R-S 可积的，且
   $$
   \int_I f \, d\alpha = \lim_{n \to \infty} \int_I f_n \, d\alpha.
   $$
10. 设 $\alpha$ 是 $\mathbb{R}^d$ 上的 L-S 函数，$\{f_n\}$ 是一列定义在超矩形 $I=(\mathbf{a},\mathbf{b}]$ 上的函数，且每个 $f_n$ 在 $I$ 上关于 $\alpha$ 是 **R-S 可积的**。
    若级数
    $$
    f(\mathbf{x}) = \sum_{n=1}^{\infty} f_n(\mathbf{x})
    $$
    在 $I$ 上**一致收敛**，则 $f$ 在 $I$ 上关于 $\alpha$ 也是 R-S 可积的，且
    $$
     \int_I f \, d\alpha = \sum_{n=1}^{\infty} \int_I f_n \, d\alpha.
    $$
