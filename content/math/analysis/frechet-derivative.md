---
title: Fréchet导数
tags:
  - 数学分析
---

## 前置

- [[math/analysis/infinitesimals]]
- [[math/abstract-algebra/inner-product-spaces]]

## 定义

> [!definition] Fréchet 可微与 Fréchet 导数
> 设 $(X, \|\cdot\|_X)$ 与 $(Y, \|\cdot\|_Y)$ 为赋范线性空间，$U \subseteq X$ 为开集，$f: U \to Y$，$x_0 \in U$。若存在有界线性算子 $L \in \mathcal{B}(X, Y)$，使得
>
> $$
> \lim_{\|h\|_X \to 0} \frac{\|f(x_0 + h) - f(x_0) - L(h)\|_Y}{\|h\|_X} = 0,
> $$
>
> 则称 $f$ 在 $x_0$ 处 **Fréchet 可微**，称 $L$ 为 $f$ 在 $x_0$ 处的 **Fréchet 导数**，记作 $Df(x_0) = L$。

用 [[math/analysis/infinitesimals]] 中的小 $o$ 记号，上述条件等价于存在 $L \in \mathcal{B}(X, Y)$ 使得

$$
f(x_0 + h) = f(x_0) + L(h) + o(\|h\|_X) \quad (h \to 0),
$$

即对任意 $\varepsilon > 0$，存在 $\delta > 0$，使得当 $x_0 + h \in U$ 且 $\|h\|_X < \delta$ 时，

$$
\|f(x_0 + h) - f(x_0) - L(h)\|_Y \le \varepsilon \|h\|_X.
$$

## 基本性质

> [!proposition] 导数的唯一性
> 设 $U \subseteq X$ 为开集，$f: U \to Y$ 在 $x_0 \in U$ 处 Fréchet 可微。若 $L_1, L_2 \in \mathcal{B}(X, Y)$ 均满足 $f$ 在 $x_0$ 处的 Fréchet 导数定义，则 $L_1 = L_2$。
>
> > [!note]- 证明
> > 对 $i = 1, 2$，记 $R_i(h) = f(x_0 + h) - f(x_0) - L_i(h)$。
> >
> > 任取非零向量 $v \in X \setminus \{0\}$。因为 $U$ 是开集，存在 $\delta > 0$，使得当 $t \in \mathbb{R}$ 且 $0 < |t| < \delta$ 时，$x_0 + tv \in U$。对这样的 $t$，由 $L_1, L_2$ 的线性性有
> >
> > $$
> > t\bigl(L_1(v) - L_2(v)\bigr) = L_1(tv) - L_2(tv) = R_2(tv) - R_1(tv).
> > $$
> >
> > 两端取范数并除以 $\|tv\|_X = |t|\|v\|_X$，得
> >
> > $$
> > \frac{\|L_1(v) - L_2(v)\|_Y}{\|v\|_X}
> > = \frac{\|R_2(tv) - R_1(tv)\|_Y}{\|tv\|_X}
> > \le \frac{\|R_1(tv)\|_Y}{\|tv\|_X} + \frac{\|R_2(tv)\|_Y}{\|tv\|_X}.
> > $$
> >
> > 令 $t \to 0$，则 $\|tv\|_X \to 0$，右端趋于 $0$。因此 $\|L_1(v) - L_2(v)\|_Y = 0$，即 $L_1(v) = L_2(v)$。又 $L_1(0) = 0 = L_2(0)$，故 $L_1 = L_2$。

> [!proposition] Fréchet 可微蕴含连续
> 若 $f: U \to Y$ 在 $x_0 \in U$ 处 Fréchet 可微，则 $f$ 在 $x_0$ 处连续。
>
> > [!note]- 证明
> > 记 $L = Df(x_0)$，$r(h) = f(x_0 + h) - f(x_0) - L(h)$。
> >
> > 因为 $L \in \mathcal{B}(X, Y)$ 有界，存在常数 $M \ge 0$ 使得对任意 $h \in X$ 均有 $\|L(h)\|_Y \le M\|h\|_X$。
> >
> > 又由 $\|r(h)\|_Y = o(\|h\|_X)$，当 $\|h\|_X$ 充分小时有 $\|r(h)\|_Y \le \|h\|_X$，故 $\lim_{h \to 0}\|r(h)\|_Y = 0$。于是
> >
> > $$
> > \|f(x_0 + h) - f(x_0)\|_Y \le \|L(h)\|_Y + \|r(h)\|_Y \le M\|h\|_X + \|r(h)\|_Y \to 0 \quad (\|h\|_X \to 0).
> > $$
> >
> > 故 $f$ 在 $x_0$ 处连续。

## 与方向导数的关系

设 $U \subseteq X$ 为开集，$f: U \to Y$，$x_0 \in U$。对给定向量 $u \in X$，若实变量极限

$$
D_u f(x_0) = \lim_{\substack{t \to 0 \\ t \in \mathbb{R}\setminus\{0\}}} \frac{f(x_0 + tu) - f(x_0)}{t}
$$

存在，则称 $D_u f(x_0)$ 为 $f$ 在 $x_0$ 处沿方向 $u$ 的方向导数（几何上常取 $\|u\|_X = 1$）。

> [!proposition] Fréchet 可微蕴含方向导数存在
> 若 $f: U \to Y$ 在 $x_0 \in U$ 处 Fréchet 可微，则对任意 $u \in X$，方向导数 $D_u f(x_0)$ 均存在，且
>
> $$
> D_u f(x_0) = Df(x_0)(u).
> $$
>
> > [!note]- 证明
> > 当 $u = 0$ 时，两端均为 $0$。
> >
> > 当 $u \neq 0$ 时，记 $L = Df(x_0)$，$r(h) = f(x_0 + h) - f(x_0) - L(h)$。因为 $U$ 为开集，对充分小的非零实数 $t$ 有 $x_0 + tu \in U$，且
> >
> > $$
> > \frac{f(x_0 + tu) - f(x_0)}{t} - L(u)
> > = \frac{f(x_0 + tu) - f(x_0) - L(tu)}{t}
> > = \frac{r(tu)}{t}.
> > $$
> >
> > 取范数得
> >
> > $$
> > \left\|\frac{r(tu)}{t}\right\|_Y = \|u\|_X \cdot \frac{\|r(tu)\|_Y}{\|tu\|_X}.
> > $$
> >
> > 当 $t \to 0$ 时 $\|tu\|_X \to 0$，由 Fréchet 可微的定义知右端趋于 $0$。因此 $D_u f(x_0) = L(u) = Df(x_0)(u)$。

反过来，即使所有方向的方向导数都存在，也不能推出 Fréchet 可微。

> [!example] 所有方向导数存在但不 Fréchet 可微
> 定义 $f: \mathbb{R}^2 \to \mathbb{R}$ 为
>
> $$
> f(x, y) = \begin{cases}
> \dfrac{x^2 y}{x^4 + y^2}, & (x, y) \neq (0, 0), \\
> 0, & (x, y) = (0, 0).
> \end{cases}
> $$
>
> 该函数在原点沿任意方向 $u = (a, b) \in \mathbb{R}^2$ 的方向导数均存在，但在原点不连续，从而在原点不 Fréchet 可微。
>
> > [!note]- 证明
> > 任取方向 $u = (a, b) \in \mathbb{R}^2$ 与非零实数 $t$：
> >
> > - 若 $b = 0$，则 $f(ta, 0) = 0$，故 $D_u f(0, 0) = 0$。
> > - 若 $b \neq 0$，则
> >
> > $$
> > \frac{f(ta, tb) - f(0, 0)}{t}
> > = \frac{1}{t} \cdot \frac{t^3 a^2 b}{t^4 a^4 + t^2 b^2}
> > = \frac{a^2 b}{t^2 a^4 + b^2}
> > \xrightarrow{t \to 0} \frac{a^2}{b}.
> > $$
> >
> > 因此沿所有方向的方向导数均存在（且 $u \mapsto D_u f(0, 0)$ 不是线性的）。
> >
> > 另一方面，沿抛物线 $y = x^2$（$x \neq 0$）趋近原点时，
> >
> > $$
> > f(x, x^2) = \frac{x^4}{x^4 + x^4} = \frac{1}{2} \neq 0 = f(0, 0),
> > $$
> >
> > 所以 $f$ 在 $(0, 0)$ 处不连续。由「Fréchet 可微蕴含连续」可知，$f$ 在 $(0, 0)$ 处不 Fréchet 可微。

## 梯度（内积空间情形）

设 $H$ 是实 Hilbert 空间，$U \subseteq H$ 为开集，实值函数 $f: U \to \mathbb{R}$ 在 $x_0 \in U$ 处 Fréchet 可微。

此时 Fréchet 导数 $Df(x_0): H \to \mathbb{R}$ 是 $H$ 上的有界线性泛函。由 Riesz 表示定理，存在唯一向量 $\nabla f(x_0) \in H$，使得

$$
Df(x_0)(h) = \langle \nabla f(x_0), h \rangle, \qquad \forall h \in H.
$$

该向量 $\nabla f(x_0)$ 称为 $f$ 在 $x_0$ 处的**梯度**。$Df(x_0)$ 是对偶空间 $H^*$ 中的有界线性泛函，$\nabla f(x_0)$ 是 $H$ 中的向量，内积在二者之间建立对应。

> [!proposition] 梯度方向与最大方向导数
> 设 $H$ 为实 Hilbert 空间，$U \subseteq H$ 为开集，$f: U \to \mathbb{R}$ 在 $x_0 \in U$ 处 Fréchet 可微，且 $\nabla f(x_0) \neq 0$。则在所有单位向量 $u \in H$（$\|u\| = 1$）中，方向导数 $D_u f(x_0)$ 在
>
> $$
> u = \frac{\nabla f(x_0)}{\|\nabla f(x_0)\|}
> $$
>
> 处唯一取得最大值 $\|\nabla f(x_0)\|$。
>
> > [!note]- 证明
> > 对任意单位向量 $u \in H$，结合方向导数公式与 Cauchy–Schwarz 不等式，有
> >
> > $$
> > D_u f(x_0) = Df(x_0)(u) = \langle \nabla f(x_0), u \rangle \le \|\nabla f(x_0)\|\,\|u\| = \|\nabla f(x_0)\|.
> > $$
> >
> > 等号成立当且仅当 $u$ 是 $\nabla f(x_0)$ 的非负实数倍。结合 $\|u\| = 1$ 与 $\nabla f(x_0) \neq 0$，唯一满足条件的单位向量为 $u = \nabla f(x_0) / \|\nabla f(x_0)\|$。
