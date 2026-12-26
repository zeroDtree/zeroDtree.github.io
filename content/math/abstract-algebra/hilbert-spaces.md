---
title: Hilbert 空间
tags:
  - 抽象代数
---

## 前置

- [[math/abstract-algebra/internal-direct-sum]]

> [!definition] Hilbert 空间
> 完备的内积空间称为 **Hilbert 空间**。

内积约定与[[math/abstract-algebra/inner-product-spaces]]相同：对第一变元线性，对第二变元共轭线性。下文 $F$ 表示 $\mathbb{R}$ 或 $\mathbb{C}$，$H$ 表示 $F$ 上的 Hilbert 空间，范数由内积诱导。

> [!property] 平行四边形法则
> 对任意 $u,v\in H$，
>
> $$
> \|u+v\|^2+\|u-v\|^2=2\|u\|^2+2\|v\|^2.
> $$
>
> > [!note]- 证明
> > 由内积诱导范数，
> >
> > $$
> > \|u+v\|^2=\langle u+v,u+v\rangle=\|u\|^2+\langle u,v\rangle+\langle v,u\rangle+\|v\|^2,
> > $$
> >
> > $$
> > \|u-v\|^2=\langle u-v,u-v\rangle=\|u\|^2-\langle u,v\rangle-\langle v,u\rangle+\|v\|^2.
> > $$
> >
> > 两式相加即得结论。

> [!proposition] 有界线性泛函连续
> 设 $L:H\to F$ 为线性泛函。若存在 $M\ge 0$，使得对任意 $x\in H$ 都有 $|L(x)|\le M\|x\|$，则 $L$ 连续。
>
> > [!note]- 证明
> > 对任意 $x,y\in H$，
> >
> > $$
> > |L(x)-L(y)|=|L(x-y)|\le M\|x-y\|.
> > $$
> >
> > 因此 $L$ 一致连续，从而连续。

> [!proposition] 连续线性泛函的核是闭子空间
> 设 $L:H\to F$ 为连续线性泛函。则 $\ker L=\{x\in H:L(x)=0\}$ 是 $H$ 的闭子空间。
>
> > [!note]- 证明
> > 由线性性，$\ker L$ 是子空间。设 $(x_n)\subseteq\ker L$ 且 $x_n\to x$。由 $L$ 连续，$L(x_n)\to L(x)$。而 $L(x_n)=0$，故 $L(x)=0$，即 $x\in\ker L$。由[[math/point-set-topology/metric-spaces|闭集的序列刻画]]，$\ker L$ 是闭集。

> [!theorem] Hilbert 空间中闭子空间的正交投影
> 设 $M\subseteq H$ 为闭子空间，$x\in H$。则存在唯一的 $y\in M$，使得
>
> $$
> \|x-y\|=\operatorname{dist}(x,M):=\inf_{m\in M}\|x-m\|,
> $$
>
> 并且 $x-y\perp M$。因此 $H=M\oplus M^\perp$。
>
> > [!note]- 证明
> > 记 $d=\operatorname{dist}(x,M)$。由下确界的定义，存在序列 $(y_n)\subseteq M$，使得 $\|x-y_n\|\to d$。
> >
> > 对 $u=x-y_n$、$v=x-y_m$ 用平行四边形法则，
> >
> > $$
> > \|2x-y_n-y_m\|^2+\|y_n-y_m\|^2=2\|x-y_n\|^2+2\|x-y_m\|^2.
> > $$
> >
> > 因为 $M$ 是子空间，$(y_n+y_m)/2\in M$，故 $\|x-(y_n+y_m)/2\|\ge d$，从而 $\|2x-y_n-y_m\|^2\ge 4d^2$。于是
> >
> > $$
> > \|y_n-y_m\|^2\le 2\|x-y_n\|^2+2\|x-y_m\|^2-4d^2.
> > $$
> >
> > 右端在 $n,m\to\infty$ 时趋于 $0$，所以 $(y_n)$ 是 Cauchy 列。$H$ 完备，故 $y_n$ 收敛到某个 $y\in H$。又 $M$ 闭，由闭集的序列刻画得 $y\in M$。再由范数连续，$\|x-y\|=d$。
> >
> > 再证 $x-y\perp M$。任取 $m\in M$。对任意 $\lambda\in F$，有 $y+\lambda m\in M$，故
> >
> > $$
> > \|x-y\|^2\le \|x-y-\lambda m\|^2.
> > $$
> >
> > 展开右端得
> >
> > $$
> > \|x-y-\lambda m\|^2=\|x-y\|^2-2\operatorname{Re}\bigl(\overline{\lambda}\langle x-y,m\rangle\bigr)+|\lambda|^2\|m\|^2.
> > $$
> >
> > 记 $\beta=\langle x-y,m\rangle$。若 $\beta\neq 0$，取 $\lambda=t\beta$，其中 $t>0$，则
> >
> > $$
> > \|x-y-\lambda m\|^2=\|x-y\|^2-2t|\beta|^2+t^2|\beta|^2\|m\|^2.
> > $$
> >
> > 此时 $\beta\neq 0$，故 $m\neq 0$。右端与 $\|x-y\|^2$ 的差为
> >
> > $$
> > t|\beta|^2\bigl(-2+t\|m\|^2\bigr).
> > $$
> >
> > 取 $0<t<2/\|m\|^2$，则 $-2+t\|m\|^2<0$，从而右端小于 $\|x-y\|^2$，与 $\|x-y\|^2\le \|x-y-\lambda m\|^2$ 矛盾。故 $\beta=0$。由 $m$ 的任意性，$x-y\perp M$。
> >
> > 唯一性：若 $y_1,y_2\in M$ 都满足 $x-y_i\perp M$，则 $y_1-y_2\in M$ 且 $y_1-y_2=(x-y_2)-(x-y_1)\perp M$，故 $\|y_1-y_2\|^2=\langle y_1-y_2,y_1-y_2\rangle=0$，即 $y_1=y_2$。
> >
> > 于是每个 $x\in H$ 都可写成 $x=y+(x-y)$，其中 $y\in M$、$x-y\in M^\perp$。结合 $M\cap M^\perp=\{0\}$，得到 $H=M\oplus M^\perp$。正交补的定义见[[math/abstract-algebra/internal-direct-sum|正交补与正交直和]]。

> [!theorem] Riesz 表示定理
> 设 $H$ 为 $F$ 上的 Hilbert 空间，$L:H\to F$ 为连续线性泛函。则存在唯一的 $v\in H$，使得对任意 $h\in H$ 都有
>
> $$
> L(h)=\langle h,v\rangle.
> $$
>
> > [!note]- 证明
> > 若 $L=0$，取 $v=0$ 即可。
> >
> > 以下设 $L\neq 0$。由「连续线性泛函的核是闭子空间」，$\ker L$ 是闭子空间，且 $\ker L\neq H$。取 $x\notin\ker L$，并取 $x$ 到 $\ker L$ 的正交投影 $y$。令 $z=x-y$，则 $z\neq 0$ 且 $z\perp\ker L$。
> >
> > 先说明 $L(z)\neq 0$。因为 $y\in\ker L$，所以 $L(y)=0$。又 $x\notin\ker L$，故
> >
> > $$
> > L(z)=L(x-y)=L(x)-L(y)=L(x)\neq 0.
> > $$
> >
> > 任取 $h\in H$。由 $L$ 的线性性，
> >
> > $$
> > L\Bigl(h-\frac{L(h)}{L(z)}z\Bigr)=L(h)-\frac{L(h)}{L(z)}L(z)=L(h)-L(h)=0.
> > $$
> >
> > 因此 $h-\bigl(L(h)/L(z)\bigr)z\in\ker L$。而 $z\perp\ker L$，所以这个向量与 $z$ 正交：
> >
> > $$
> > \Bigl\langle h-\frac{L(h)}{L(z)}z,\, z\Bigr\rangle=0.
> > $$
> >
> > 由内积对第一变元的线性性，
> >
> > $$
> > \langle h,z\rangle=\frac{L(h)}{L(z)}\|z\|^2,
> > $$
> >
> > 从而
> >
> > $$
> > L(h)=\frac{L(z)}{\|z\|^2}\langle h,z\rangle.
> > $$
> >
> > 令
> >
> > $$
> > v=\frac{\overline{L(z)}}{\|z\|^2}z.
> > $$
> >
> > 内积对第二变元共轭线性，故
> >
> > $$
> > \langle h,v\rangle=\frac{L(z)}{\|z\|^2}\langle h,z\rangle=L(h).
> > $$
> >
> > 若 $F=\mathbb{R}$，共轭可以去掉。
> >
> > 唯一性：设 $v_1,v_2\in H$ 都满足表示公式，即对一切 $h\in H$ 有
> >
> > $$
> > L(h)=\langle h,v_1\rangle=\langle h,v_2\rangle.
> > $$
> >
> > 两式相减，并由内积对第二变元的共轭线性性，
> >
> > $$
> > \langle h,v_1-v_2\rangle=\langle h,v_1\rangle-\langle h,v_2\rangle=0.
> > $$
> >
> > 取 $h=v_1-v_2$，得 $\langle v_1-v_2,v_1-v_2\rangle=0$。由内积的正定性，$v_1-v_2=0$，即 $v_1=v_2$。
