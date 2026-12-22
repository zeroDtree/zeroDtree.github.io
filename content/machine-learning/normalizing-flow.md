---
title: Normalizing Flows
tags:
  - 机器学习
  - 生成模型
date: 2026-11-25
---
## 前置

- [[machine-learning/generative-model-introduction]]

## Normalizing Flows

_标准化流_（Normalizing Flows, NFs）通过*可逆且可微*的映射 $\mathbf{f}_\phi:\mathbb{R}^D\to\mathbb{R}^D$，将简单先验 $p_{\mathrm{prior}}(\mathbf{z})$（如 $\mathcal{N}(\mathbf{0},\mathbf{I})$）变换为复杂数据分布 $p_{\mathrm{data}}(\mathbf{x})$。

设前向映射 $\mathbf{x}=\mathbf{f}_\phi(\mathbf{z})$ 可逆可微，则 $\mathbf{z}=\mathbf{f}_\phi^{-1}(\mathbf{x})$。双射保持概率质量不变：对任意可测集 $A$，

$$
\int_A p_\phi(\mathbf{x})\,\mathrm{d}\mathbf{x}
=
\int_{\mathbf{f}_\phi^{-1}(A)} p_{\mathrm{prior}}(\mathbf{z})\,\mathrm{d}\mathbf{z}
\tag{1}
$$

作变量代换 $\mathbf{z}=\mathbf{f}_\phi^{-1}(\mathbf{x})$，体积元变换为 $\mathrm{d}\mathbf{z}=\left|\det\frac{\partial\mathbf{f}_\phi^{-1}(\mathbf{x})}{\partial\mathbf{x}}\right|\mathrm{d}\mathbf{x}$，故

$$
\int_A p_\phi(\mathbf{x})\,\mathrm{d}\mathbf{x}
=
\int_A p_{\mathrm{prior}}(\mathbf{z})\,\left|\det\frac{\partial\mathbf{f}_\phi^{-1}(\mathbf{x})}{\partial\mathbf{x}}\right|\mathrm{d}\mathbf{x}
\tag{2}
$$

由 $A$ 的任意性得数据密度

$$
p_\phi(\mathbf{x})
=
p_{\mathrm{prior}}(\mathbf{z})\,\left|\det\frac{\partial\mathbf{f}_\phi^{-1}(\mathbf{x})}{\partial\mathbf{x}}\right|
\tag{3}
$$

两边取对数，得数据对数似然：

$$
\ln p_\phi(\mathbf{x})
=
\ln p_{\mathrm{prior}}(\mathbf{z})
+
\ln\left|\det\frac{\partial\mathbf{f}_\phi^{-1}(\mathbf{x})}{\partial\mathbf{x}}\right|
\tag{4}
$$

_训练目标_：最大化训练数据上的平均对数似然：

$$
\begin{aligned}
\mathcal{L}_{\mathrm{NF}}(\phi)
&=
\mathbb{E}_{\mathbf{x}\sim p_{\mathrm{data}}(\mathbf{x})}\left[\ln p_\phi(\mathbf{x})\right] \\
&=
\mathbb{E}_{\mathbf{x}\sim p_{\mathrm{data}}(\mathbf{x})}
\left[
\ln p_{\mathrm{prior}}\!\left(\mathbf{f}_\phi^{-1}(\mathbf{x})\right)
+
\ln\left|\det\frac{\partial\mathbf{f}_\phi^{-1}(\mathbf{x})}{\partial\mathbf{x}}\right|
\right]
\end{aligned}
\tag{5}
$$

>[!note]
> NF的训练不需要从先验分布中采样，而是通过在数据分布中采样然后通过 $f^{-1}$ 得到对应的先验分布中的点。

## 多层流

为平衡*计算效率*与*模型表达能力*，NFs 将多个简单可逆映射组合成链：

$$
\mathbf{f}_\phi
=
\mathbf{f}_{L-1}\circ\mathbf{f}_{L-2}\circ\cdots\circ\mathbf{f}_0
\tag{6}
$$

- _前向采样_：$\mathbf{x}_{k+1}=\mathbf{f}_k(\mathbf{x}_k)$，其中 $\mathbf{z}=\mathbf{x}_0\sim p_{\mathrm{prior}}$，最终数据 $\mathbf{x}=\mathbf{x}_L$。
- _对数似然分解_：对每一层应用单步换元，并由前向雅可比写出

$$
\ln p(\mathbf{x}_{k+1})
=
\ln p(\mathbf{x}_k)
-
\ln\left|\det\frac{\partial\mathbf{f}_k(\mathbf{x}_k)}{\partial\mathbf{x}_k}\right|
\tag{7}
$$

从 $k=0$ 递推到 $k=L-1$，得

$$
\ln p_\phi(\mathbf{x})
=
\ln p_{\mathrm{prior}}(\mathbf{x}_0)
-
\sum_{k=0}^{L-1}\ln\left|\det\frac{\partial\mathbf{f}_k(\mathbf{x}_k)}{\partial\mathbf{x}_k}\right|
\tag{8}
$$

## 经典可逆流

有三类代表性的高效计算对数行列式的单层流：

| 流类型                     | 映射 $\mathbf{f}(\mathbf{z})$                                                                                                                                               | 对数行列式                                                                                                                                        |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 平面流 (Planar)            | $\mathbf{z}+\mathbf{u}\,h(\mathbf{w}^\top\mathbf{z}+b)$                                                                                                                     | $\ln\lvert 1+\mathbf{u}^\top h'(\mathbf{w}^\top\mathbf{z}+b)\,\mathbf{w}\rvert$                                                                   |
| 残差流 (Residual)          | $\mathbf{z}+\mathbf{v}(\mathbf{z})$                                                                                                                                         | $\sum_{k=1}^{\infty}\frac{(-1)^{k+1}}{k}\operatorname{Tr}\left(\left(\frac{\partial\mathbf{v}(\mathbf{z})}{\partial\mathbf{z}}\right)^{k}\right)$ |
| 仿射耦合 (Affine Coupling) | 分块 $\mathbf{z}=(\mathbf{z}_a,\mathbf{z}_b)$：<br>$\mathbf{y}_a=\mathbf{z}_a$，<br>$\mathbf{y}_b=\mathbf{z}_b\odot\exp(\mathbf{s}(\mathbf{z}_a))+\mathbf{t}(\mathbf{z}_a)$ | $\sum_i s_i(\mathbf{z}_a)$                                                                                                                        |

## 附录 A：仿射耦合的对数行列式

> [!proposition] 仿射耦合的对数雅可比
> 将输入分块为 $\mathbf{z}=(\mathbf{z}_a,\mathbf{z}_b)$，定义仿射耦合
>
> $$
> \mathbf{y}_a=\mathbf{z}_a,
> \qquad
> \mathbf{y}_b=\mathbf{z}_b\odot\exp(\mathbf{s}(\mathbf{z}_a))+\mathbf{t}(\mathbf{z}_a),
> $$
>
> 其中 $\mathbf{s},\mathbf{t}$ 对 $\mathbf{z}_a$ 可微（例如由神经网络给出）。记 $\mathbf{y}=\mathbf{f}(\mathbf{z})$，则
>
> $$
> \ln\left|\det\frac{\partial\mathbf{f}(\mathbf{z})}{\partial\mathbf{z}}\right|=\sum_i s_i(\mathbf{z}_a).
> $$
>
> 逆映射闭式为
>
> $$
> \mathbf{z}_a=\mathbf{y}_a,
> \qquad
> \mathbf{z}_b=(\mathbf{y}_b-\mathbf{t}(\mathbf{y}_a))\odot\exp(-\mathbf{s}(\mathbf{y}_a)).
> $$
>
> > [!note]- 证明
> > 雅可比按分块写为
> >
> > $$
> > \mathbf{J}_f
> > =
> > \begin{pmatrix}
> > \dfrac{\partial\mathbf{y}_a}{\partial\mathbf{z}_a} & \dfrac{\partial\mathbf{y}_a}{\partial\mathbf{z}_b}\\[6pt]
> > \dfrac{\partial\mathbf{y}_b}{\partial\mathbf{z}_a} & \dfrac{\partial\mathbf{y}_b}{\partial\mathbf{z}_b}
> > \end{pmatrix}.
> > $$
> >
> > 由 $\mathbf{y}_a=\mathbf{z}_a$ 得 $\dfrac{\partial\mathbf{y}_a}{\partial\mathbf{z}_a}=\mathbf{I}$、$\dfrac{\partial\mathbf{y}_a}{\partial\mathbf{z}_b}=\mathbf{0}$。
> >
> > 对 $\mathbf{z}_b$ 求偏导时视 $\mathbf{z}_a$ 为常数，故 $\mathbf{s}(\mathbf{z}_a)$、$\mathbf{t}(\mathbf{z}_a)$ 不参与该偏导：
> >
> > $$
> > \frac{\partial\mathbf{y}_b}{\partial\mathbf{z}_b}
> > =
> > \operatorname{diag}\left(\exp(\mathbf{s}(\mathbf{z}_a))\right).
> > $$
> >
> > 对 $\mathbf{z}_a$ 求导则须用链式法则计入 $\mathbf{s},\mathbf{t}$ 对 $\mathbf{z}_a$ 的依赖：
> >
> > $$
> > \mathbf{C}
> > :=
> > \frac{\partial\mathbf{y}_b}{\partial\mathbf{z}_a}
> > =
> > \operatorname{diag}\left(\mathbf{z}_b\odot\exp(\mathbf{s}(\mathbf{z}_a))\right)\frac{\partial\mathbf{s}}{\partial\mathbf{z}_a}
> > +
> > \frac{\partial\mathbf{t}}{\partial\mathbf{z}_a}.
> > $$
> >
> > 因此
> >
> > $$
> > \mathbf{J}_f
> > =
> > \begin{pmatrix}
> > \mathbf{I} & \mathbf{0}\\
> > \mathbf{C} & \operatorname{diag}\left(\exp(\mathbf{s}(\mathbf{z}_a))\right)
> > \end{pmatrix}.
> > $$
> >
> > 此为分块下三角矩阵，行列式等于对角块行列式之积，$\mathbf{C}$ 不出现：
> >
> > $$
> > \begin{aligned}
> > \det\mathbf{J}_f
> > &=
> > \det(\mathbf{I})\,\det\left(\operatorname{diag}\left(\exp(\mathbf{s}(\mathbf{z}_a))\right)\right)\\
> > &=
> > \prod_i\exp(s_i(\mathbf{z}_a))
> > =
> > \exp\left(\sum_i s_i(\mathbf{z}_a)\right).
> > \end{aligned}
> > $$
> >
> > 两边取对数即得
> > $\ln\left|\det\mathbf{J}_f\right|=\sum_i s_i(\mathbf{z}_a)$。
> >
> > 逆映射：由 $\mathbf{y}_a=\mathbf{z}_a$ 得 $\mathbf{z}_a=\mathbf{y}_a$，再解
> > $\mathbf{y}_b=\mathbf{z}_b\odot\exp(\mathbf{s}(\mathbf{z}_a))+\mathbf{t}(\mathbf{z}_a)$ 即得所述闭式。

## 附录 B：矩阵行列式引理

> [!lemma] 矩阵行列式引理，秩一情形
> 设 $\mathbf{u},\mathbf{v}\in\mathbb{R}^D$，则
>
> $$
> \det\left(\mathbf{I}+\mathbf{u}\mathbf{v}^{\top}\right)
> =
> 1+\mathbf{v}^{\top}\mathbf{u}.
> $$
>
> > [!note]- 证明
> > 记 $\mathbf{I}+\mathbf{u}\mathbf{v}^{\top}$ 的第 $j$ 列为
> >
> > $$
> > \mathbf{c}_j=\mathbf{e}_j+v_j\mathbf{u},
> > \qquad j=1,\dots,D,
> > $$
> >
> > 其中 $\mathbf{e}_j$ 为第 $j$ 个标准基向量，$v_j$ 为 $\mathbf{v}$ 的第 $j$ 个分量。由行列式对每一列的多重线性（见 [[math/linear-algebra/matrix#14. Determinant|行列式]]），
> >
> > $$
> > \det\left(\mathbf{I}+\mathbf{u}\mathbf{v}^{\top}\right)
> > =
> > \sum_{S\subseteq\{1,\dots,D\}}
> > \left(\prod_{j\in S}v_j\right)
> > \det\left(\mathbf{c}^{(S)}_1,\dots,\mathbf{c}^{(S)}_D\right),
> > \qquad
> > \mathbf{c}^{(S)}_j=
> > \begin{cases}
> > \mathbf{u}, & j\in S,\\
> > \mathbf{e}_j, & j\notin S.
> > \end{cases}
> > $$
> >
> > 其中 $S=\varnothing$ 时约定空积为 $1$。由行列式的交替性，若 $|S|\ge2$，则 $\mathbf{c}^{(S)}_1,\dots,\mathbf{c}^{(S)}_D$ 中含两列同为 $\mathbf{u}$，对应行列式为零。因此只剩 $S=\varnothing$ 与 $S=\{j\}$（$j=1,\dots,D$）：
> >
> > $$
> > \det\left(\mathbf{I}+\mathbf{u}\mathbf{v}^{\top}\right)
> > =
> > \det(\mathbf{e}_1,\dots,\mathbf{e}_D)
> > +
> > \sum_{j=1}^D v_j\det(\mathbf{e}_1,\dots,\mathbf{e}_{j-1},\mathbf{u},\mathbf{e}_{j+1},\dots,\mathbf{e}_D).
> > $$
> >
> > 第一项为 $\det\mathbf{I}=1$。对第二项，将 $\mathbf{u}=\sum_{i=1}^D u_i\mathbf{e}_i$ 代入并再用一次多重线性：
> >
> > $$
> > \det(\mathbf{e}_1,\dots,\mathbf{e}_{j-1},\mathbf{u},\mathbf{e}_{j+1},\dots,\mathbf{e}_D)
> > =
> > \sum_{i=1}^D u_i\det(\mathbf{e}_1,\dots,\mathbf{e}_{j-1},\mathbf{e}_i,\mathbf{e}_{j+1},\dots,\mathbf{e}_D).
> > $$
> >
> > 右侧求和里，$i\ne j$ 时有两列同为 $\mathbf{e}_i$（行列式为零），$i=j$ 时为 $\det\mathbf{I}=1$，故该行列式等于 $u_j$。代回得
> >
> > $$
> > \det\left(\mathbf{I}+\mathbf{u}\mathbf{v}^{\top}\right)
> > =
> > 1+\sum_{j=1}^D v_j u_j
> > =
> > 1+\mathbf{v}^{\top}\mathbf{u}.
> > $$

## 附录 C：平面流的对数行列式

> [!proposition] 平面流的对数雅可比
> 设 $\mathbf{u},\mathbf{w}\in\mathbb{R}^D$，$b\in\mathbb{R}$，$h:\mathbb{R}\to\mathbb{R}$ 可微。定义平面流
>
> $$
> \mathbf{y}=\mathbf{f}(\mathbf{z})
> =
> \mathbf{z}+\mathbf{u}\,h(\mathbf{w}^{\top}\mathbf{z}+b),
> \qquad
> a:=\mathbf{w}^{\top}\mathbf{z}+b.
> $$
>
> 记 $\mathbf{J}_f(\mathbf{z})=\dfrac{\partial\mathbf{f}(\mathbf{z})}{\partial\mathbf{z}}$，则
>
> $$
> \mathbf{J}_f(\mathbf{z})
> =
> \mathbf{I}+h'(a)\,\mathbf{u}\mathbf{w}^{\top},
> \qquad
> \det\mathbf{J}_f(\mathbf{z})
> =
> 1+\mathbf{u}^{\top}\mathbf{w}\,h'(a),
> $$
>
> $$
> \ln\left|\det\mathbf{J}_f(\mathbf{z})\right|
> =
> \ln\left|1+\mathbf{u}^{\top}\mathbf{w}\,h'\!\left(\mathbf{w}^{\top}\mathbf{z}+b\right)\right|.
> $$
>
> > [!note]- 证明
> > 对 $a=\mathbf{w}^{\top}\mathbf{z}+b$ 有 $da=\mathbf{w}^{\top}d\mathbf{z}$，故
> >
> > $$
> > dh(a)=h'(a)\,da=h'(a)\,\mathbf{w}^{\top}d\mathbf{z}.
> > $$
> >
> > 与标量微分规则 $dl=(\nabla_{\mathbf{z}}l)^{\top}d\mathbf{z}$（见 [[machine-learning/matrix-differential-calculus|矩阵微分演算]]）对照，得
> >
> > $$
> > \nabla_{\mathbf{z}}h(a)=h'(a)\,\mathbf{w}.
> > $$
> >
> > 于是 $\mathbf{f}(\mathbf{z})=\mathbf{z}+\mathbf{u}h(a)$ 的全微分为
> >
> > $$
> > d\mathbf{f}
> > =
> > d\mathbf{z}+\mathbf{u}\,dh(a)
> > =
> > \left(\mathbf{I}+h'(a)\,\mathbf{u}\mathbf{w}^{\top}\right)d\mathbf{z}.
> > $$
> >
> > 对照向量值函数的匹配规则 $d\mathbf{h}=C\,d\mathbf{x}\Rightarrow \mathbf{J}_{\mathbf{h}}=C$（同见 [[machine-learning/matrix-differential-calculus|矩阵微分演算]] 中命题（向量与标量之商的雅可比）的证明），即得
> > $\mathbf{J}_f(\mathbf{z})=\mathbf{I}+h'(a)\mathbf{u}\mathbf{w}^{\top}$。
> >
> > 在此式中取 $\mathbf{v}=h'(a)\mathbf{w}$，则由 [[machine-learning/normalizing-flow#附录 B：矩阵行列式引理|引理（矩阵行列式引理，秩一情形）]]，
> >
> > $$
> > \det\mathbf{J}_f(\mathbf{z})
> > =
> > \det\left(\mathbf{I}+\mathbf{u}\mathbf{v}^{\top}\right)
> > =
> > 1+\mathbf{v}^{\top}\mathbf{u}
> > =
> > 1+h'(a)\,\mathbf{w}^{\top}\mathbf{u}.
> > $$
> >
> > 因为 $\mathbf{w}^{\top}\mathbf{u}=\mathbf{u}^{\top}\mathbf{w}$ 是标量，代回 $a=\mathbf{w}^{\top}\mathbf{z}+b$ 并取绝对值、对数，即得
> > $\ln\left|\det\mathbf{J}_f(\mathbf{z})\right|=\ln\left|1+\mathbf{u}^{\top}\mathbf{w}\,h'(\mathbf{w}^{\top}\mathbf{z}+b)\right|$。

>[!note] 计算复杂度
> 显式构造 $\mathbf{J}_f$ 并计算 $D\times D$ 行列式一般需 $O(D^3)$；上述公式只需计算一次内积 $\mathbf{u}^{\top}\mathbf{w}$（以及标量 $h'$ 的值），复杂度为 $O(D)$，且无需显式形成雅可比矩阵。