---
title: 模型论
tags:
  - 数理逻辑
---

## 前置

- [[math/mathematical-logic/first-order-logic]]

## 直积结构

> [!definition] 直积结构（Direct Product）
> 设 $\mathscr{L}$ 为带等号的一阶语言，$\{\mathcal{M}_s\}_{s \in S}$ 为非空指标集 $S$ 上的一族 $\mathscr{L}$-结构（即 [[math/mathematical-logic/first-order-logic]] 中的解释，论域分别记作 $M_s$）。定义其**直积结构** $\mathcal{M} = \prod_{s \in S} \mathcal{M}_s$ 如下：
>
> - **论域**：笛卡尔积 $M = \prod_{s \in S} M_s$，元素记作 $g = (g(s))_{s \in S}$；
> - **常量**：对每个常量符号 $c$，规定 $c^{\mathcal{M}} = (c^{\mathcal{M}_s})_{s \in S}$；
> - **函数**：对每个 $n$ 元函数符号 $f$ 与 $g_1, \dots, g_n \in M$，逐坐标规定
>
> $$
> f^{\mathcal{M}}(g_1, \dots, g_n)(s) = f^{\mathcal{M}_s}\bigl(g_1(s), \dots, g_n(s)\bigr) \qquad (\forall s \in S);
> $$
>
> - **关系**：对每个 $k$ 元谓词符号 $R$（包含等号 $=$）与 $g_1, \dots, g_k \in M$，逐坐标规定
>
> $$
> \mathcal{M} \vDash R(g_1, \dots, g_k) \iff \forall s \in S,\ \mathcal{M}_s \vDash R\bigl(g_1(s), \dots, g_k(s)\bigr).
> $$

> [!definition] 直幂（Direct Power）
> 当所有 $\mathcal{M}_s$ 均取同一个结构 $\mathcal{N}$（论域为 $N$）时，直积 $\mathcal{N}^S = \prod_{s \in S} \mathcal{N}$ 称为 $\mathcal{N}$ 的**直幂**。其论域 $N^S = \mathcal{F}(S, N)$ 是从集合 $S$ 到 $N$ 的全体函数组成的集合，直幂中的函数与关系是逐点定义的运算与关系。

对 $\mathcal{M} = \prod_{s \in S} \mathcal{M}_s$ 中的任意赋值 $v$ 与每个 $s \in S$，记 $v_s$ 为 $\mathcal{M}_s$ 中满足 $v_s(x_i) = v(x_i)(s)$（对一切变量 $x_i$）的坐标投影赋值。

> [!lemma] 项与原子公式在直积中的求值
> 设 $\mathcal{M} = \prod_{s \in S} \mathcal{M}_s$，$v$ 为 $\mathcal{M}$ 中的赋值。则：
>
> 1. 对任意项 $t$ 与任意 $s \in S$，有 $v(t)(s) = v_s(t)$；
> 2. 对任意原子公式 $\alpha$，$v$ 在 $\mathcal{M}$ 中满足 $\alpha$，当且仅当对一切 $s \in S$，$v_s$ 在 $\mathcal{M}_s$ 中满足 $\alpha$。
>
> > [!note]- 证明
> > 对项 $t$ 的结构作归纳：
> >
> > - 若 $t$ 为变量 $x_i$，由 $v_s$ 的定义即有 $v(x_i)(s) = v_s(x_i)$；
> > - 若 $t$ 为常量符号 $c$，由直积定义有 $v(c)(s) = c^{\mathcal{M}}(s) = c^{\mathcal{M}_s} = v_s(c)$；
> > - 若 $t = f(t_1, \dots, t_n)$，由归纳假设及直积中函数的定义，
> >
> > $$
> > v(t)(s) = f^{\mathcal{M}}\bigl(v(t_1), \dots, v(t_n)\bigr)(s) = f^{\mathcal{M}_s}\bigl(v(t_1)(s), \dots, v(t_n)(s)\bigr) = f^{\mathcal{M}_s}\bigl(v_s(t_1), \dots, v_s(t_n)\bigr) = v_s(t).
> > $$
> >
> > 由此证得 (1)。再对任意原子公式 $\alpha = R(t_1, \dots, t_k)$（含等式 $t_1 = t_2$），结合直积中关系的定义与 (1)：
> >
> > $$
> > \mathcal{M} \vDash R\bigl(v(t_1), \dots, v(t_k)\bigr)
> > \iff \forall s \in S,\ \mathcal{M}_s \vDash R\bigl(v(t_1)(s), \dots, v(t_k)(s)\bigr)
> > \iff \forall s \in S,\ \mathcal{M}_s \vDash R\bigl(v_s(t_1), \dots, v_s(t_k)\bigr).
> > $$
> >
> > 此即 (2)。

## Horn 句与直积保持定理

> [!definition] 基本 Horn 公式与 Horn 公式
> 在带等号的一阶语言 $\mathscr{L}$ 中，设 $\alpha_1, \dots, \alpha_k, \beta$ 为原子公式（$k \ge 1$）。下列三种形式的公式称为**基本 Horn 公式**（basic Horn formula）：
>
> 1. 单个原子公式 $\beta$；
> 2. 蕴含式 $(\alpha_1 \land \dots \land \alpha_k) \to \beta$；
> 3. 否定合取式 $\neg(\alpha_1 \land \dots \land \alpha_k)$。
>
> （等价地，写成文字的析取 $\neg\alpha_1 \lor \dots \lor \neg\alpha_k \lor \beta$ 时，至多包含一个正原子公式。）
>
> 由基本 Horn 公式经有限次使用合取 $\land$、全称量词 $\forall x$ 与存在量词 $\exists x$ 生成的公式称为 **Horn 公式**；不含自由变量的 Horn 公式称为 **Horn 句**（Horn sentence）。

> [!theorem] Horn 句保持定理（Horn, 1951）
> 设 $\mathcal{M} = \prod_{s \in S} \mathcal{M}_s$ 为非空族 $\mathscr{L}$-结构的直积。
>
> 1. 对任意 Horn 公式 $\varphi$ 与 $\mathcal{M}$ 中赋值 $v$，若对一切 $s \in S$ 均有 $v_s$ 在 $\mathcal{M}_s$ 中满足 $\varphi$，则 $v$ 在 $\mathcal{M}$ 中满足 $\varphi$。
> 2. 对任意 Horn 句 $\Phi$，若对一切 $s \in S$ 均有 $\mathcal{M}_s \vDash \Phi$，则 $\prod_{s \in S} \mathcal{M}_s \vDash \Phi$。
>
> > [!note]- 证明
> > 对 Horn 公式 $\varphi$ 的构造作结构归纳以证 (1)。
> >
> > **情形 1：$\varphi$ 为基本 Horn 公式。**
> >
> > - 若 $\varphi = \beta$ 为原子公式，直接由上节引理 (2) 得证。
> > - 若 $\varphi = (\alpha_1 \land \dots \land \alpha_k) \to \beta$。假设 $v$ 在 $\mathcal{M}$ 中满足 $\alpha_1 \land \dots \land \alpha_k$，由引理 (2)，对每个 $s \in S$，$v_s$ 在 $\mathcal{M}_s$ 中均满足 $\alpha_1, \dots, \alpha_k$。结合前提（对每个 $s$，$v_s$ 满足 $\varphi$），可得对每个 $s \in S$，$v_s$ 在 $\mathcal{M}_s$ 中满足 $\beta$。再由引理 (2) 知 $v$ 在 $\mathcal{M}$ 中满足 $\beta$，故 $v$ 满足 $\varphi$。
> > - 若 $\varphi = \neg(\alpha_1 \land \dots \land \alpha_k)$。反设 $v$ 在 $\mathcal{M}$ 中满足 $\alpha_1 \land \dots \land \alpha_k$，由引理 (2) 对一切 $s \in S$ 均有 $v_s$ 满足 $\alpha_1 \land \dots \land \alpha_k$。因为 $S \neq \varnothing$，任取 $s_0 \in S$，即与「$v_{s_0}$ 满足 $\neg(\alpha_1 \land \dots \land \alpha_k)$」矛盾。故 $v$ 满足 $\varphi$。
> >
> > **情形 2：$\varphi = \psi_1 \land \psi_2$。**
> >
> > 若对一切 $s \in S$，$v_s$ 满足 $\psi_1 \land \psi_2$，则对一切 $s \in S$，$v_s$ 同时满足 $\psi_1$ 与 $\psi_2$。由归纳假设，$v$ 在 $\mathcal{M}$ 中同时满足 $\psi_1$ 与 $\psi_2$，即满足 $\psi_1 \land \psi_2$。
> >
> > **情形 3：$\varphi = (\forall x_i)\psi$。**
> >
> > 任取 $\mathcal{M}$ 中与 $v$ $i$-等价的赋值 $v'$（即 $v' \overset{i}{\sim} v$）。对每个 $s \in S$，投影赋值 $v'_s$ 与 $v_s$ 亦为 $i$-等价。由前提 $v_s$ 满足 $(\forall x_i)\psi$，故 $v'_s$ 在 $\mathcal{M}_s$ 中满足 $\psi$。由归纳假设，$v'$ 在 $\mathcal{M}$ 中满足 $\psi$。由 $v'$ 的任意性，$v$ 满足 $(\forall x_i)\psi$。
> >
> > **情形 4：$\varphi = (\exists x_i)\psi$。**
> >
> > 对每个 $s \in S$，由 $v_s$ 在 $\mathcal{M}_s$ 中满足 $(\exists x_i)\psi$，存在 $a_s \in M_s$，使得将 $v_s$ 在 $x_i$ 处改为 $a_s$ 所得的赋值 $v'_s$ 在 $\mathcal{M}_s$ 中满足 $\psi$。由选择公理，可取 $a = (a_s)_{s \in S} \in M = \prod_{s \in S} M_s$。令 $v'$ 为将 $v$ 在 $x_i$ 处改为 $a$ 所得的 $\mathcal{M}$ 中赋值，则 $v' \overset{i}{\sim} v$，且对每个 $s \in S$，其第 $s$ 个坐标投影恰为 $v'_s$。由归纳假设，$v'$ 在 $\mathcal{M}$ 中满足 $\psi$，从而 $v$ 在 $\mathcal{M}$ 中满足 $(\exists x_i)\psi$。
> >
> > 最后证 (2)：设 $\Phi$ 为 Horn 句且对一切 $s \in S$ 有 $\mathcal{M}_s \vDash \Phi$。对 $\mathcal{M}$ 中任意赋值 $v$，其各坐标投影 $v_s$ 均满足 $\Phi$，由 (1) 得 $v$ 在 $\mathcal{M}$ 中满足 $\Phi$，故 $\mathcal{M} \vDash \Phi$。

## 逐点函数空间的结构继承

> [!corollary] 函数空间的逐点结构继承
> 设结构 $\mathcal{N}$ 满足一组 Horn 句公理，则对任意非空集合 $S$，赋予逐点运算与逐点关系的全体函数空间 $\mathcal{N}^S = \mathcal{F}(S, N)$ 仍满足同一组公理。
