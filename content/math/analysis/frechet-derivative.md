---
title: Fréchet导数
tags:
  - 数学分析
---

## 前置

- [[infinitesimals]]

## 定义

> [!definition] Fréchet 可微与 Fréchet 导数
> 设 $(F,|\cdot|)$ 是带绝对值的域，且 $0$ 是 $F$ 的极限点。绝对值诱导的度量见[[math/abstract-algebra/absolute-values-on-rings-without-zero-divisors|无零因子环上的绝对值]]，极限点按[[math/point-set-topology/metric-spaces|度量空间]]定义。设 $(X, \|\cdot\|_X)$ 与 $(Y, \|\cdot\|_Y)$ 为同一个域 $F$ 上的赋范线性空间，$U \subseteq X$ 为开集，$f: U \to Y$，$x_0 \in U$。若存在有界线性算子 $L \in \mathcal{B}(X, Y)$，使得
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
> > 任取 $v \in X$。当 $v = 0$ 时，由 $L_1, L_2$ 的线性性有 $L_1(0) = 0 = L_2(0)$。
> >
> > 当 $v \neq 0$ 时，因为 $U$ 是开集，存在 $\delta > 0$，使得当 $t \in F$ 且 $0 < |t| < \delta$ 时，$x_0 + tv \in U$。由于 $0$ 是 $F$ 的极限点，这样的 $t$ 存在。对这样的 $t$，由 $L_1, L_2$ 的线性性有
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
> > 令 $|t| \to 0$，则 $\|tv\|_X \to 0$，右端趋于 $0$。因此 $\|L_1(v) - L_2(v)\|_Y = 0$，即 $L_1(v) = L_2(v)$。故 $L_1 = L_2$。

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

设 $U \subseteq X$ 为开集，$f: U \to Y$，$x_0 \in U$。对给定向量 $u \in X$，若极限

$$
D_u f(x_0) = \lim_{\substack{|t| \to 0 \\ t \in F\setminus\{0\}}} \frac{f(x_0 + tu) - f(x_0)}{t}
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
> > 当 $u \neq 0$ 时，记 $L = Df(x_0)$，$r(h) = f(x_0 + h) - f(x_0) - L(h)$。因为 $U$ 为开集，对绝对值充分小的非零 $t \in F$ 有 $x_0 + tu \in U$，且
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
> > 当 $|t| \to 0$ 时 $\|tu\|_X \to 0$，由 Fréchet 可微的定义知右端趋于 $0$。因此 $D_u f(x_0) = L(u) = Df(x_0)(u)$。
