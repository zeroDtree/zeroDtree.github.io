---
title: 子空间主角
tags:
  - 线性代数
---

## 1. 设定

设 $\mathcal S,\mathcal S^\star\subset\mathbb R^n$ 是两个 $k$ 维子空间，$n\ge k$。取它们的标准正交基，排成

$$
U,U^\star\in\mathbb R^{n\times k},
\qquad
U^\top U=(U^\star)^\top U^\star=I_k,
$$

于是

$$
\mathcal S=\operatorname{range}(U),
\qquad
\mathcal S^\star=\operatorname{range}(U^\star).
$$

两者的重叠矩阵为

$$
C=U^\top U^\star.
$$

设 $C$ 的奇异值分解为

$$
C=ADB^\top,
\qquad
D=\operatorname{diag}(c_1,\ldots,c_k),
$$

其中 $A,B$ 是正交矩阵，奇异值取非负并按降序排列：

$$
c_1\ge\cdots\ge c_k\ge 0.
$$

记 $a_i,b_i$ 分别为 $A,B$ 的第 $i$ 列。

## 2. 主角

单位向量 $p\in\mathcal S$、$q\in\mathcal S^\star$ 的内积不超过 $1$。把 $q$ 换成 $-q$ 会改变内积的符号，所以最大值落在 $[0,1]$ 中。第一主角 $\theta_1\in[0,\pi/2]$ 由

$$
\cos\theta_1
=\max_{\|p\|_2=\|q\|_2=1}p^\top q
$$

定义。达到最大值的 $p_1,q_1$ 称为第一对主向量。

前 $i-1$ 对主向量取定之后，第 $i$ 个主角仍是这样的最大内积，只是增加正交约束：

$$
\cos\theta_i
=\max p^\top q,
$$

其中 $\|p\|_2=\|q\|_2=1$，$p\in\mathcal S$，$q\in\mathcal S^\star$，并且

$$
p\perp p_1,\ldots,p_{i-1},
\qquad
q\perp q_1,\ldots,q_{i-1}.
$$

达到最大值的 $p_i,q_i$ 称为第 $i$ 对主向量。

## 3. 最大内积等于奇异值

> [!proposition] 子空间主角与重叠矩阵奇异值分解
> 设重叠矩阵 $C = U^\top U^\star$ 的奇异值分解为 $C = A D B^\top$，其中 $D = \operatorname{diag}(c_1, \ldots, c_k)$（$c_1 \ge \cdots \ge c_k \ge 0$），$a_i, b_i$ 分别为正交矩阵 $A, B$ 的第 $i$ 列。则第 $i$ 对主向量与第 $i$ 个主角满足
>
> $$
> p_i=Ua_i,
> \qquad
> q_i=U^\star b_i,
> \qquad
> \cos\theta_i=c_i,
> $$
>
> 且 $0\le\theta_1\le\cdots\le\theta_k\le\frac{\pi}{2}$，主向量在各自的子空间中标准正交：$p_i^\top p_j = q_i^\top q_j = \delta_{ij}$。
>
> > [!note]- 证明
> > 任意 $p\in\mathcal S$、$q\in\mathcal S^\star$ 可写成 $p=Ua$、$q=U^\star b$。由列正交，
> >
> > $$
> > \|p\|_2=\|a\|_2,
> > \qquad
> > \|q\|_2=\|b\|_2,
> > $$
> >
> > 并且
> >
> > $$
> > p^\top q
> > =(Ua)^\top(U^\star b)
> > =a^\top Cb.
> > $$
> >
> > 若 $p_j=Ua_j$，则 $p^\top p_j=a^\top a_j$，所以
> >
> > $$
> > p\perp p_j\iff a\perp a_j.
> > $$
> >
> > 对 $q$ 与 $b$ 同样有 $q\perp q_j\iff b\perp b_j$。主角的递归极值因此等价于在相应约束下求 $a^\top Cb$ 的最大值。
> >
> > 令
> >
> > $$
> > x=A^\top a,
> > \qquad
> > y=B^\top b.
> > $$
> >
> > $A,B$ 正交，故 $\|x\|_2=\|a\|_2$，$\|y\|_2=\|b\|_2$，并且
> >
> > $$
> > a^\top Cb
> > =x^\top Dy
> > =\sum_{\ell=1}^k c_\ell x_\ell y_\ell.
> > $$
> >
> > 又因 $a_j=Ae_j$，所以 $a\perp a_j$ 等价于 $x_j=0$；$b\perp b_j$ 等价于 $y_j=0$。
> >
> > 沿奇异向量归纳。考虑前 $i-1$ 对已经取为 $p_j=Ua_j$、$q_j=U^\star b_j$ 的情形，第 $i$ 步的约束就是
> >
> > $$
> > x_1=\cdots=x_{i-1}=0,
> > \qquad
> > y_1=\cdots=y_{i-1}=0,
> > $$
> >
> > 目标函数只剩下
> >
> > $$
> > a^\top Cb
> > =\sum_{\ell=i}^k c_\ell x_\ell y_\ell.
> > $$
> >
> > 对 $\ell\ge i$ 有 $0\le c_\ell\le c_i$，因此
> >
> > $$
> > \begin{aligned}
> > \sum_{\ell=i}^k c_\ell x_\ell y_\ell
> > &\le\sum_{\ell=i}^k c_\ell|x_\ell y_\ell|\\
> > &\le c_i\sum_{\ell=i}^k|x_\ell y_\ell|\\
> > &\le c_i
> > \left(\sum_{\ell=i}^k x_\ell^2\right)^{1/2}
> > \left(\sum_{\ell=i}^k y_\ell^2\right)^{1/2}\\
> > &=c_i.
> > \end{aligned}
> > $$
> >
> > 最后一步是 Cauchy–Schwarz 不等式。又因 $\|x\|_2=\|y\|_2=1$，被置零的坐标不进入平方和，所以两个根式都等于 $1$。$x=y=e_i$ 满足上述约束，并使每一处取等号，对应 $a=a_i$、$b=b_i$。
> >
> > $i=1$ 时没有正交约束，因此 $p_1=Ua_1$、$q_1=U^\star b_1$ 是第一对主向量，且 $\cos\theta_1=c_1$。若前 $i-1$ 对都如此选取，则第 $i$ 对可取 $p_i=Ua_i$、$q_i=U^\star b_i$，并且
> >
> > $$
> > \max a^\top Cb=c_i.
> > $$
> >
> > 也就是
> >
> > $$
> > \boxed{\cos\theta_i=c_i}.
> > $$
> >
> > 由此得到 $c_i\le 1$。再由 $c_1\ge\cdots\ge c_k$ 以及 $\arccos$ 单调递减，
> >
> > $$
> > 0\le\theta_1\le\cdots\le\theta_k\le\frac{\pi}{2}.
> > $$
> >
> > 这组主向量在各自的子空间中标准正交：
> >
> > $$
> > p_i^\top p_j=a_i^\top a_j=\delta_{ij},
> > $$
> >
> > $q_i$ 亦然。$\square$