---
title: 模型论
tags:
  - 数理逻辑
---

## 前置

- [[math/mathematical-logic/first-order-logic]]

## 基本概念

> [!definition] $\mathscr{L}$-结构
> 设 $\mathscr{L}$ 为一阶语言。一个 **$\mathscr{L}$-结构** $\mathcal{M}$ 就是 [[math/mathematical-logic/first-order-logic]] 中 $\mathscr{L}$ 的一个解释，由下列资料组成：
>
> - 非空集合 $M$，称为 $\mathcal{M}$ 的**论域**；
> - 对每个常量符号 $c$，指定元素 $c^{\mathcal{M}} \in M$；
> - 对每个 $n$ 元函数符号 $f$，指定函数 $f^{\mathcal{M}} \colon M^n \to M$；
> - 对每个 $k$ 元谓词符号 $R$，指定关系 $R^{\mathcal{M}} \subseteq M^k$。
>
> 花体字母 $\mathcal{M},\mathcal{N},\mathcal{M}_s$ 表示结构，同字母的斜体 $M,N,M_s$ 表示相应论域。赋值、满足与真，均按一阶逻辑中的定义理解：变量在论域 $M$ 中取值；若闭公式 $\varphi$ 在 $\mathcal{M}$ 中为真，记作 $\mathcal{M} \vDash \varphi$。

> [!note]- 结构与解释
> 模型论里的 $\mathscr{L}$-结构 $\mathcal{M}$，就是 [[math/mathematical-logic/first-order-logic]] 中已经给出解释的那一套东西。结构由两部分组成：论域 $M$，即变量取值的非空集合；以及解释，即语言里每个常量、函数符号、谓词符号在这个论域上的具体含义。
>
> 同一个论域 $\mathbb{Z}$，配上 $0$ 和 $+$，得到加法群结构；配上 $<$，得到有序结构。论域相同，结构可以不同。一阶逻辑的解释 $I$ 对应结构 $\mathcal{M}$，解释的论域 $D_I$ 对应结构的论域 $M$。有了结构，公式才谈得上在这个论域里真或假。


> [!remark]- 语言的签名写法
> [[math/mathematical-logic/first-order-logic]] 把一阶语言的全部符号都列出：变量、常量、谓词、函数、括号与逗号、联结词与量词。本篇写 $\mathscr{L} = \{0,+\}$ 或 $\mathscr{L} = \{<\}$ 时，只列出随结构而变的**非逻辑符号**，也就是签名：常量符号、函数符号与谓词符号。变量 $x_1,x_2,\dots$、逻辑符号 $\neg,\rightarrow,\forall$、括号与逗号对每个一阶语言都相同，因而省略。带等号的语言还默认包含谓词符号 $=$。
>
> 因此 $\{0,+\}$ 仍能写出项 $+(0,x)$ 与公式 $\forall x\,(x+0=x)$。这里的 $0$ 与 $+$ 首先是语言中的符号；结构再把它们解释为论域中的元素与运算。

> [!example]- 整数加法群作为结构
> 取语言 $\mathscr{L} = \{0,+\}$，其中 $0$ 是常量符号，$+$ 是二元函数符号。令结构 $\mathcal{M}$ 的论域为 $M = \mathbb{Z}$，并规定
>
> $$
> 0^{\mathcal{M}} = 0, \qquad +^{\mathcal{M}}(m,n) = m+n.
> $$
>
> 于是变量只能在整数中取值，常量符号 $0$ 指称整数 $0$，函数符号 $+$ 指称通常的整数加法。项 $+(0,x)$ 在赋值 $v(x)=3$ 下的值是 $3$。

> [!example]- 同一论域上的两个结构
> 仍取论域 $M = \mathbb{Z}$。语言与符号的解释可以不同，因而得到不同的结构：
>
> - 语言 $\{0,+\}$ 上，$0$ 解释为 $0$、$+$ 解释为加法，得到加法群结构；
> - 语言 $\{<\}$ 上，$<$ 解释为整数的通常严格序，得到有序结构 $(\mathbb{Z},<)$。
>
> 论域只规定有哪些对象。结构还要规定这些对象上的常量、函数与关系。

> [!example]- 公式在结构中的真假
> 取语言 $\mathscr{L} = \{<\}$，结构 $\mathcal{M} = (\mathbb{Z},<)$。
>
> - 赋值 $v(x_1)=2$、$v(x_2)=5$ 满足原子公式 $x_1 < x_2$，因为 $2<5$ 在 $\mathbb{Z}$ 中成立；
> - 同一赋值不满足 $x_2 < x_1$；
> - 闭公式 $\forall x_1 \exists x_2\,(x_1 < x_2)$ 在 $\mathcal{M}$ 中为真，因为每个整数都有更大的整数，故 $\mathcal{M} \vDash \forall x_1 \exists x_2\,(x_1 < x_2)$；
> - 闭公式 $\exists x_1 \forall x_2\,(x_2 < x_1)$ 在 $\mathcal{M}$ 中为假，因为 $\mathbb{Z}$ 没有最大元。

## 直积结构

> [!definition] 直积结构（Direct Product）
> 设 $\mathscr{L}$ 为带等号的一阶语言，$\{\mathcal{M}_s\}_{s \in S}$ 为非空指标集 $S$ 上的一族 $\mathscr{L}$-结构（即 [[math/mathematical-logic/first-order-logic]] 中的解释，论域分别记作 $M_s$）。定义其**直积结构** $\mathcal{M} = \prod_{s \in S} \mathcal{M}_s$ 如下：
>
> - **论域**：笛卡尔积 $M = \prod_{s \in S} M_s$，元素记作 $g = (g(s))_{s \in S}$；
> - **常量**：对每个常量符号 $c$，规定 $c^{\mathcal{M}} = (c^{\mathcal{M}_s})_{s \in S}$；
> - **函数**：对每个 $n$ 元函数符号 $f$，各因子上的解释是 $f^{\mathcal{M}_s} \colon M_s^n \to M_s$，直积上的解释是 $f^{\mathcal{M}} \colon M^n \to M$。对 $g_1, \dots, g_n \in M$，逐坐标规定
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

> [!example]- 两个加法群的直积
> 取语言 $\mathscr{L} = \{0,+\}$，以及
>
> - $\mathcal{M}_1 = (\mathbb{Z},0,+)$，论域 $M_1 = \mathbb{Z}$；
> - $\mathcal{M}_2 = (\mathbb{Z}/2\mathbb{Z},\bar 0,+)$，论域 $M_2 = \{\bar 0,\bar 1\}$。
>
> 令 $S = \{1,2\}$。直积 $\mathcal{M} = \mathcal{M}_1 \times \mathcal{M}_2$ 的论域是笛卡尔积
>
> $$
> M = \mathbb{Z} \times \{\bar 0,\bar 1\} = \bigl\{(n,\bar 0),\ (n,\bar 1) : n \in \mathbb{Z}\bigr\}.
> $$
>
> 常量逐坐标取值：$0^{\mathcal{M}} = (0,\bar 0)$。加法也逐坐标进行，例如
>
> $$
> (3,\bar 1) + (5,\bar 1) = (8,\bar 0).
> $$
>
> 等号同样逐坐标判断：$(3,\bar 1) = (3,\bar 0)$ 在 $\mathcal{M}$ 中不成立，因为第二坐标 $\bar 1 \neq \bar 0$。
>
> 这些对象与定义中的符号对应如下。
>
> - 指标集 $S = \{1,2\}$，两个因子结构是 $\mathcal{M}_1$、$\mathcal{M}_2$，直积结构是 $\mathcal{M} = \prod_{s \in S} \mathcal{M}_s$。
> - 因子论域是 $M_1 = \mathbb{Z}$、$M_2 = \{\bar 0,\bar 1\}$，直积论域是 $M = M_1 \times M_2$。
> - 元素 $g = (3,\bar 1)$ 满足 $g(1) = 3$、$g(2) = \bar 1$。
> - 常量符号 $c$ 取 $0$：$0^{\mathcal{M}_1} = 0$，$0^{\mathcal{M}_2} = \bar 0$，故 $0^{\mathcal{M}} = (0,\bar 0)$。
> - 函数符号 $f$ 取二元运算 $+$，即 $n = 2$。取 $g_1 = (3,\bar 1)$、$g_2 = (5,\bar 1)$，则 $+^{\mathcal{M}} \colon M^2 \to M$，且
>
> $$
> +^{\mathcal{M}}(g_1,g_2)(1) = 3+5 = 8, \qquad +^{\mathcal{M}}(g_1,g_2)(2) = \bar 1 + \bar 1 = \bar 0,
> $$
>
> 故 $+^{\mathcal{M}}(g_1,g_2) = (8,\bar 0)$。
> - 谓词符号 $R$ 取等号 $=$。$(3,\bar 1) = (3,\bar 0)$ 不成立，因为第二坐标上 $\bar 1 \neq \bar 0$。

> [!example]- 两个有序结构的直积
> 取语言 $\mathscr{L} = \{<\}$，令 $\mathcal{M}_1 = \mathcal{M}_2 = (\mathbb{Z},<)$，$S = \{1,2\}$。直积的论域是 $\mathbb{Z} \times \mathbb{Z}$。按定义，
>
> $$
> (a_1,a_2) <^{\mathcal{M}} (b_1,b_2) \iff a_1 < b_1 \text{ 且 } a_2 < b_2.
> $$
>
> 因此 $(0,2) < (1,3)$ 成立，而 $(0,2) < (1,1)$ 不成立，因为第二坐标不满足 $2 < 1$。直积上的严格序要求每一个坐标都满足严格序。

> [!definition] 直幂（Direct Power）
> 当所有 $\mathcal{M}_s$ 均取同一个结构 $\mathcal{N}$（论域为 $N$）时，直积 $\mathcal{N}^S = \prod_{s \in S} \mathcal{N}$ 称为 $\mathcal{N}$ 的**直幂**。其论域 $N^S = \mathcal{F}(S, N)$ 是从集合 $S$ 到 $N$ 的全体函数组成的集合，直幂中的函数与关系是逐点定义的运算与关系。

> [!example]- 实数加法群的有限直幂
> 取 $\mathcal{N} = (\mathbb{R},0,+)$，$S = \{1,2,3\}$。直幂 $\mathcal{N}^S$ 的论域是 $\mathbb{R}^3$，元素是三元组 $(x_1,x_2,x_3)$。加法逐坐标定义：
>
> $$
> (1,0,2) + (3,4,-1) = (4,4,1).
> $$
>
> 若改取 $S = \mathbb{N}$，论域变成实数列全体 $\mathbb{R}^{\mathbb{N}}$，运算仍是逐项相加。这正是后文函数空间 $\mathcal{N}^S = \mathcal{F}(S,N)$ 所用的结构。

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
