---
title: 时间反演与概率流
tags:
  - 扩散模型
  - 随机过程
---

## 前置

- [[machine-learning/probability-evolution-equation]]

## 反向时间 SDE

记前向过程为

$$
\mathrm d\mathbf X_t
=\mathbf f(\mathbf X_t,t)\,\mathrm dt
+\mathbf G(\mathbf X_t,t)\,\mathrm d\mathbf W_t,
$$

并定义扩散张量 $\mathbf a:=\mathbf G\mathbf G^\top$。边际密度满足

$$
\partial_t p
=-\nabla\cdot(\mathbf f p)
+\frac12\nabla\nabla:(\mathbf a p).
$$

逆向时间 SDE 为

$$
\mathrm d\mathbf X_t
=
\bigl(
\mathbf f
-\nabla\cdot\mathbf a
-\mathbf a\nabla\log p_t
\bigr)\mathrm dt
+\mathbf G\,\mathrm d\mathbf W_t.
$$

## 概率流 ODE

逆向时间 ODE 为

$$
\frac{\mathrm d\mathbf X_t}{\mathrm dt}
=\mathbf f
-\frac12\nabla\cdot\mathbf a
-\frac12\mathbf a\nabla\log p_t.
\tag{1}
$$

> [!theorem] 概率流 ODE 与正向 Fokker--Planck 相同
> 对速度场 $\mathbf v=\mathbf f-\frac12\nabla\cdot\mathbf a-\frac12\mathbf a\nabla\log p$，连续性方程与正向 SDE 的 Fokker--Planck 方程相同。
>
> > [!note]- 证明
> > 概率密度满足连续性方程 $\partial_t p=-\nabla\cdot(\mathbf v p)$。代入式 (1)：
> >
> > $$
> > \begin{aligned}
> > \partial_t p
> > &=
> > -\nabla\cdot(\mathbf f p)
> > +\frac12\nabla\cdot
> > \bigl[
> > (\nabla\cdot\mathbf a)p
> > +\mathbf a\nabla p
> > \bigr].
> > \end{aligned}
> > $$
> >
> > 因为
> >
> > $$
> > \nabla\cdot
> > \bigl[
> > (\nabla\cdot\mathbf a)p
> > +\mathbf a\nabla p
> > \bigr]
> > =\nabla\nabla:(\mathbf a p),
> > $$
> >
> > 所以
> >
> > $$
> > \partial_t p
> > =-\nabla\cdot(\mathbf f p)
> > +\frac12\nabla\nabla:(\mathbf a p).
> > $$

## SDE--ODE 凸组合

> [!theorem] 边际密度在凸组合下不变
> 设 Itô SDE
>
> $$
> \mathrm d\mathbf X_t
> =\mathbf f\,\mathrm dt
> +\mathbf G\,\mathrm d\mathbf W_t
> $$
>
> 与速度场为 $\mathbf v$ 的 ODE 在相同初值下共享边际密度 $p_t$。令 $\lambda\in[0,1]$，
>
> $$
> \mathbf f_\lambda
> =\lambda\mathbf f+(1-\lambda)\mathbf v,
> \qquad
> \mathbf G_\lambda
> =\sqrt\lambda\,\mathbf G,
> $$
>
> 则
>
> $$
> \mathrm d\mathbf X_t
> =\mathbf f_\lambda\,\mathrm dt
> +\mathbf G_\lambda\,\mathrm d\mathbf W_t
> $$
>
> 仍保持同一边际密度 $p_t$。
>
> > [!note]- 证明
> > 记 $\mathbf a=\mathbf G\mathbf G^\top$，则 $\mathbf a_\lambda=\lambda\mathbf a$，并且
> >
> > $$
> > \partial_t p_t
> > =-\nabla\cdot(\mathbf f p)
> > +\frac12\nabla\nabla:(\mathbf a p)
> > =-\nabla\cdot(\mathbf v p).
> > $$
> >
> > 将 $\mathbf f_\lambda$、$\mathbf a_\lambda$ 代入 Fokker--Planck 方程：
> >
> > $$
> > \begin{aligned}
> > &-\nabla\cdot(\mathbf f_\lambda p)
> > +\frac12\nabla\nabla:(\mathbf a_\lambda p)\\
> > &=
> > -\nabla\cdot
> > \bigl[
> > (\lambda\mathbf f+(1-\lambda)\mathbf v)p
> > \bigr]
> > +\frac12\nabla\nabla:(\lambda\mathbf a\,p)\\
> > &=
> > \lambda
> > \bigl[
> > -\nabla\cdot(\mathbf f p)
> > +\frac12\nabla\nabla:(\mathbf a p)
> > \bigr]
> > +(1-\lambda)
> > \bigl[
> > -\nabla\cdot(\mathbf v p)
> > \bigr]\\
> > &=
> > \lambda\,\partial_t p_t
> > +(1-\lambda)\,\partial_t p_t
> > =
> > \partial_t p_t.
> > \end{aligned}
> > $$

## 扩散采样中的纠偏

前向过程 $d\mathbf x=f(t)\mathbf x\,\mathrm dt+g(t)\,\mathrm d\mathbf w$ 的反向 SDE 为

$$
\mathrm d\mathbf x
=
\bigl[
f(t)\mathbf x
-g(t)^2\nabla\log p_t
\bigr]\mathrm dt
+g(t)\,\mathrm d\mathbf w.
$$

把漂移拆成概率流 ODE 项与 Langevin 修正项：

$$
\begin{aligned}
\mathrm d\mathbf x
&=
\bigl[
f(t)\mathbf x
-\tfrac12 g(t)^2\nabla\log p_t
\bigr]\mathrm dt\\
&\quad
+\bigl[
-\tfrac12 g(t)^2\nabla\log p_t
\bigr]\mathrm dt
+g(t)\,\mathrm d\mathbf w.
\end{aligned}
$$

反向 SDE 中 $\mathrm dt$ 从大 $t$ 走向小 $t$。固定采样时刻 $t$，取虚拟时间 $\mathrm ds=-\mathrm dt$，修正项成为

$$
\mathrm d\mathbf x
=
\tfrac12 g(t)^2\nabla\log p_t\,\mathrm ds
+g(t)\,\mathrm d\mathbf w_s.
$$

对应密度 $q(\mathbf x,s)$ 的演化为

$$
\begin{aligned}
\partial_s q
&=
-\nabla\cdot
\bigl(
\tfrac12 g^2\nabla\log p_t\,q
\bigr)
+\tfrac12\nabla\nabla:(g^2 q)\\
&=
\tfrac12 g^2
\left\{
-\nabla\cdot
\left(
\frac{\nabla p_t}{p_t}q
\right)
+\Delta q
\right\}.
\end{aligned}
$$

当 $q=p_t$ 时，

$$
\partial_s q
=-\Delta p_t+\Delta p_t
=0.
$$
