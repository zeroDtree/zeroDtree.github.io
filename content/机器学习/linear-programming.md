---
title: 线性规划
tags:
  - 机器学习
  - 最优化
  - 线性规划
date: 2026-12-11
---

# 线性规划

线性规划（Linear Programming，LP）是在线性等式与线性不等式约束下，最小化或最大化线性目标 $c^\top x$ 的问题，决策变量为 $x\in\mathbb R^n$。

## 标准形式

一般形式给第 $i$ 个约束一个关系符 $R_i\in\{\ge,\le,=\}$：

$$
\min_{x\in\mathbb R^n}\ c^\top x\quad\text{s.t.}\quad A_i x\mathrel{R_i}b_i\ \ (i=1,\dots,m),
$$

其中 $A_i$ 是 $A$ 的第 $i$ 行，$x$ 本身没有额外的取值限制。$x_j\ge0$ 就是 $e_j^\top x\ge0$，$x_j\le0$ 就是 $e_j^\top x\le0$，自由变量则不添加这一行。下文使用标准形

$$
\min_{x\in\mathbb R^n}\ c^\top x\quad\text{s.t.}\quad Ax=b,\quad x\ge0,
\tag{1}
$$

其中 $A\in\mathbb R^{m\times n}$、$b\in\mathbb R^m$、$c\in\mathbb R^n$。任何 LP 都可以等价地化成标准形：

- $\max c^\top x$ 改成 $\min -c^\top x$；
- 不等式 $a^\top x\le b$ 引入松弛变量 $s\ge0$，写成 $a^\top x+s=b$；$a^\top x\ge b$ 引入剩余变量 $s\ge0$，写成 $a^\top x-s=b$；
- $x_j\le0$ 时令 $x_j=-u_j$、$u_j\ge0$；自由变量拆成 $x_j=x_j^+-x_j^-$，$x_j^\pm\ge0$；已经 $x_j\ge0$ 的变量保留；
- $b_i<0$ 时把第 $i$ 个等式两边乘 $-1$。

## 可行域：多面体与顶点

标准形 (1) 的可行域

$$
P=\{x\in\mathbb R^n:Ax=b,\ x\ge0\}
$$

是有限个半空间与超平面的交，称为多面体（polyhedron）；$P$ 有界时称为多胞体（polytope）。顶点（extreme point）是 $P$ 中不能写成两个不同点的严格凸组合的点：不存在 $y,z\in P$、$y\neq z$ 与 $\lambda\in(0,1)$ 使 $x=\lambda y+(1-\lambda)z$。

> [!abstract] 引理（标准形多面体不含直线）
>
> $P=\{x\in\mathbb R^n:Ax=b,\ x\ge0\}$ 不含直线。
>
> > [!note]- 证明
> > 设存在 $x\in P$、$d\neq0$，使得 $x+td\in P$ 对所有 $t\in\mathbb R$ 成立。由 $A(x+td)=b$ 得 $Ad=0$。取任一 $d_j\neq0$；当 $t$ 与 $d_j$ 异号且 $|t|$ 充分大时 $x_j+td_j<0$，与 $x+td\ge0$ 矛盾。故不存在这样的 $d$。

> [!abstract] 引理（标准形的顶点刻画）
>
> 设 $x\in P=\{x\in\mathbb R^n:Ax=b,\ x\ge0\}$，$S(x)=\{j:x_j>0\}$。则 $x$ 是 $P$ 的顶点，当且仅当列集 $\{A_j:j\in S(x)\}$ 线性无关。
>
> > [!note]- 证明
> > **必要性（逆否：线性相关 $\Rightarrow$ 不是顶点）。** 设 $\{A_j:j\in S(x)\}$ 线性相关。按线性相关的定义，存在不全为零的系数 $\{d_j:j\in S(x)\}$，使
> >
> > $$
> > \sum_{j\in S(x)}d_jA_j=0.
> > $$
> >
> > 补零构造 $d\in\mathbb R^n$：对 $j\notin S(x)$ 令 $d_j=0$。于是 $d\neq0$，且按列展开得
> >
> > $$
> > Ad=\sum_{j=1}^n d_jA_j=\sum_{j\in S(x)}d_jA_j+\sum_{j\notin S(x)}0\cdot A_j=0.
> > $$
> >
> > 取 $0<\varepsilon<\min\{x_j/|d_j|:d_j\neq0\}$。对 $j\in S(x)$ 有 $x_j>0$，故 $x_j\pm\varepsilon d_j>0$；对 $j\notin S(x)$ 有 $d_j=0$，故 $x_j\pm\varepsilon d_j=x_j=0$。又 $A(x\pm\varepsilon d)=Ax\pm\varepsilon Ad=b$，于是 $x\pm\varepsilon d\in P$ 是两个不同的点，而 $x$ 是它们的中点，$x$ 不是顶点。
> >
> > **充分性（逆否：不是顶点 $\Rightarrow$ 线性相关）。** 设 $x=\lambda y+(1-\lambda)z$，其中 $y,z\in P$、$y\neq z$、$\lambda\in(0,1)$。令 $d=y-z$，则：
> > - $y\neq z$ 给出 $d\neq0$；
> > - $Ay=b$ 与 $Az=b$ 相减得 $Ad=A(y-z)=0$；
> > - 对 $j\notin S(x)$，有 $\lambda y_j+(1-\lambda)z_j=x_j=0$。因为 $\lambda>0$、$1-\lambda>0$ 且 $y_j,z_j\ge0$，两个非负数相加为零只能各自为零，故 $y_j=z_j=0$，从而 $d_j=y_j-z_j=0$。
> >
> > 把 $Ad=0$ 按列展开，$S(x)$ 之外的项因 $d_j=0$ 消去：
> >
> > $$
> > 0=Ad=\sum_{j=1}^n d_jA_j=\sum_{j\in S(x)}d_jA_j.
> > $$
> >
> > 因为 $d\neq0$ 且 $d$ 在 $S(x)$ 之外全为 $0$，所以 $\{d_j:j\in S(x)\}$ 不全为零，$\{A_j:j\in S(x)\}$ 线性相关。

> [!abstract] 命题（支撑缩减与顶点最优）
>
> 设 $P=\{x\in\mathbb R^n:Ax=b,\ x\ge0\}$。若 $c^\top x$ 在 $P$ 上的最小值被取到，则存在顶点也取到它；特别地，$P$ 非空时至少有一个顶点。
>
> > [!note]- 证明
> > 思路：只要当前最优解 $x$ 还不是顶点，就沿着一条不改变目标值的直线 $x(t)=x+td$ 走到边界，把至少一个正分量压成 $0$，使支撑 $S(x)$ 严格缩小；重复有限步即落在顶点上。
> >
> > **第一步：找不改变目标值的移动方向。** 设 $x\in P$ 是最优解。若 $\{A_j:j\in S(x)\}$ 线性无关，由顶点刻画引理 $x$ 已是顶点，证毕。否则，由顶点刻画引理的构造，存在 $d\neq0$ 使 $Ad=0$ 且 $d$ 在 $S(x)$ 之外为 $0$。对充分小的 $\varepsilon>0$，$x\pm\varepsilon d\in P$；由 $x$ 的最优性，$c^\top(x\pm\varepsilon d)=c^\top x\pm\varepsilon c^\top d\ge c^\top x$，故 $c^\top d=0$。因此，沿直线 $x(t)=x+td$ 移动时，无论 $t$ 取何值都有
> > - $A(x+td)=Ax+tAd=b$（等式约束始终满足）；
> > - $c^\top(x+td)=c^\top x+tc^\top d=c^\top x$（目标值始终最优）；
> > - 对 $j\notin S(x)$，有 $x_j+td_j=0$（原本为零的分量不会变为非零）。
> >
> > 唯一限制步长 $t$ 的是非负约束 $x+td\ge0$。
> >
> > **第二步：走到边界，把至少一个正分量压为 $0$。** 要让某个坐标随 $t$ 增大而撞到 $0$，需要 $d$ 至少有一个负分量。若 $d\ge0$，就用 $-d$ 替换 $d$（$Ad=0$、$c^\top d=0$ 及在 $S(x)$ 外为零的性质均不变），从而不妨设存在 $j$ 使 $d_j<0$。由于 $d$ 在 $S(x)$ 外为 $0$，凡 $d_j<0$ 的下标都在 $S(x)$ 中，即 $x_j>0$。随 $t>0$ 增大，下降坐标 $x_j+td_j$ 在 $t=x_j/(-d_j)$ 时恰好归零；为在撞到 $0$ 的同时不让任何坐标越界变负，取所有下降坐标中最先归零的步长：
> >
> > $$
> > t^\star=\min_{j:d_j<0}\frac{x_j}{-d_j}>0,
> > \qquad x^+=x+t^\star d.
> > $$
> >
> > 按 $d_j$ 的符号检验 $x^+$ 的非负性与支撑：
> > - $d_j<0$：$x_j^+=x_j-t^\star(-d_j)\ge0$，且在取到最小比值的下标处 $x_j^+=0$（原本 $x_j>0$）；
> > - $d_j>0$：必有 $j\in S(x)$，故 $x_j^+>x_j>0$；
> > - $d_j=0$（包含全部 $j\notin S(x)$）：$x_j^+=x_j$ 不变。
> >
> > 于是 $x^+\in P$、$c^\top x^+=c^\top x$，且 $S(x^+)\subsetneq S(x)$。
> >
> > **第三步：有限步终止。** 每次替换使正分量个数 $|S(x)|$ 至少减 $1$，而 $|S(x)|\le n$，至多 $n$ 步后必停在支撑列线性无关的最优解上；由顶点刻画引理，它是顶点。