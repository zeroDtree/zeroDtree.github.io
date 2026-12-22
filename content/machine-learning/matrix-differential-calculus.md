---
title: 矩阵微分演算
tags:
  - 矩阵微积分
---

## Base Principle

$l = f(A),\quad f:\mathbb{R}^{m \times n} \to \mathbb{R},\quad f \in \mathcal{C}^1$

$$
\begin{align}
\frac{\partial f}{\partial A} = \begin{bmatrix}
\frac{\partial f}{\partial A_{1,1}} & \frac{\partial f}{\partial A_{1,2}} & \cdots & \frac{\partial f}{\partial A_{1,n}} \\
\frac{\partial f}{\partial A_{2,1}} & \frac{\partial f}{\partial A_{2,2}} & \cdots & \frac{\partial f}{\partial A_{2,n}} \\
\vdots & \vdots & \ddots & \vdots \\
\frac{\partial f}{\partial A_{m,1}} & \frac{\partial f}{\partial A_{m,2}} & \cdots & \frac{\partial f}{\partial A_{m,n}}
\end{bmatrix}
\end{align}
$$

标量微分由 Frobenius 内积给出：

$$
dl
=
\left\langle
\frac{\partial l}{\partial A},\, dA
\right\rangle_F
=
\operatorname{tr}
\left[
\left(\frac{\partial l}{\partial A}\right)^T dA
\right].
$$

对于向量自变量同理：

$$
dl = (\nabla_{\mathbf{x}} l)^T d\mathbf{x}.
$$

因此，只要找到满足

$$
\forall\, dA,\quad dl = \operatorname{tr}(B^T dA)
$$

的 $B$，就有 $\dfrac{\partial f}{\partial A} = B$。

## Useful Rules

### Differential

- Addition rule: $d(X \pm Y) = dX \pm dY$
- Product rule: $d(XY) = (dX)Y + XdY$
- Inverse: $dX^{-1} = -X^{-1}(dX)X^{-1}$
- Transpose: $d(X^T) = (dX)^T$
- Trace: $d\operatorname{tr}(X) = \operatorname{tr}(dX)$
- Determinant: $d|X| = \operatorname{tr}(X^\# dX)$，其中 $X^\#=\operatorname{adj}(X)$ 是伴随矩阵（adjugate），不要与 Moore–Penrose 伪逆等广义逆混淆。若 $X$ 可逆，也可写成更常用的 $d|X| = |X|\operatorname{tr}(X^{-1}dX)$
- Hadamard product: $d(X \odot Y) = dX \odot Y + X \odot dY$
- Component-wise(element-wise) function: $d\sigma(X) = \sigma'(X) \odot dX$

### Trace

- Scalar trace: $a = \operatorname{tr}(a)$
- Transpose: $\operatorname{tr}(A^T) = \operatorname{tr}(A)$
- Linearity: $\operatorname{tr}(aA + bB) = a\operatorname{tr}(A) + b\operatorname{tr}(B)$
- Cyclic property: $\operatorname{tr}(AB)=\operatorname{tr}(BA)$，只要 $AB$ 与 $BA$ 都有定义即可。例如 $A\in\mathbb{R}^{m\times n}$，$B\in\mathbb{R}^{n\times m}$ 时，$AB\in\mathbb{R}^{m\times m}$，$BA\in\mathbb{R}^{n\times n}$，但二者迹仍相等，且都等于 $\sum_{i,j} A_{ij}B_{ji}$
- Cyclic property with Hadamard product: $\operatorname{tr}(A^T(B \odot C)) = \operatorname{tr}((A \odot B)^TC)$，其中 $A, B, C$ 维数相同。二者都等于 $\sum_{i,j} A_{ij}B_{ij}C_{ij}$

## 常见的微分演算

### 线性均方误差

> [!proposition] 线性回归均方误差对权重的梯度
> 设 $\mathbf{\hat{y}} = W\mathbf{x} + \mathbf{b}$，$n$ 为输出维数，$\mathbf{\hat{y}}$ 为预测值，$\mathbf{y}$ 为目标值，损失 $l = \sum_{i=1}^n (y_i - \hat{y}_i)^2 = (\mathbf{\hat{y}} - \mathbf{y})^T(\mathbf{\hat{y}}- \mathbf{y})$。$\mathbf{x}$、$\mathbf{y}$、$\mathbf{b}$ 视为常量，对 $W$ 求导，则
>
> $$
> \dfrac{\partial l}{\partial W} = 2(\mathbf{\hat{y}} - \mathbf{y})\,\mathbf{x}^T.
> $$
>
> > [!note]- 证明
> > 令 $\mathbf{t} = \mathbf{\hat{y}} - \mathbf{y}$，则
> >
> > $$
> > dl = \operatorname{tr}(\mathbf{t}^T d\mathbf{t} + d\mathbf{t}^T \mathbf{t}) = \operatorname{tr}(\mathbf{t}^T d\mathbf{t}) + \operatorname{tr}(d\mathbf{t}^T \mathbf{t}) = \operatorname{tr}((2\mathbf{t})^T d\mathbf{t}).
> > $$
> >
> > 因此 $\dfrac{\partial l}{\partial \mathbf{t}} = 2\mathbf{t}$。又 $d\mathbf{t} = d(\mathbf{\hat{y}} - \mathbf{y}) = d\mathbf{\hat{y}}$，故 $\dfrac{\partial l}{\partial \mathbf{\hat{y}}} = 2\mathbf{t}$。
> >
> > 由于 $\mathbf{x}$、$\mathbf{b}$ 为常量，$d\mathbf{\hat{y}} = d(W\mathbf{x} + \mathbf{b}) = dW\mathbf{x}$，于是
> >
> > $$
> > dl = \operatorname{tr}\!\left(\left(\frac{\partial l}{\partial \mathbf{\hat{y}}}\right)^T dW \mathbf{x}\right) = \operatorname{tr}\!\left(\mathbf{x} \left(\frac{\partial l}{\partial \mathbf{\hat{y}}}\right)^T dW\right) = \operatorname{tr}\!\left(\left(\left(\frac{\partial l}{\partial \mathbf{\hat{y}}}\right) \mathbf{x}^T\right)^T dW\right).
> > $$
> >
> > 因此
> >
> > $$
> > \dfrac{\partial l}{\partial W} = \left(\dfrac{\partial l}{\partial \mathbf{\hat{y}}}\right) \mathbf{x}^T = 2\mathbf{t}\,\mathbf{x}^T.
> > $$

### 特征值与特征向量

设 $A \in \operatorname{Sym}_n(\mathbb{R})$，则 $A$ 可分解为

$$
A = Q \Lambda Q^T
$$

$$
\begin{gathered}
\Lambda = \operatorname{diag}(\lambda_1, \lambda_2, \cdots, \lambda_n),\quad \lambda_i \leq \lambda_{i+1}\\
Q=(\mathbf{q}_1, \mathbf{q}_2, \cdots, \mathbf{q}_n) \in \mathbf{O}_n(\mathbb{R}),\quad \mathbf{O}_n(\mathbb{R}) = \{\mathbf{M} \in \mathbb{R}^{n \times n} \mid \mathbf{M}^T\mathbf{M} = \mathbf{I}\}
\end{gathered}
$$

其中 $\lambda_i$ 是 $A$ 的特征值，$Q$ 是特征向量矩阵。

> [!lemma] 谱分解的微分
> 令 $H = Q^T dQ$，则 $H$ 反对称，且
>
> $$
> Q^T dA Q = H\Lambda + d\Lambda - \Lambda H.
> $$
>
> > [!note]- 证明
> > 由 $Q^TQ=\mathbf{I}$ 得
> >
> > $$
> > Q^T dQ + dQ^T Q = 0.
> > $$
> >
> > 令 $H = Q^T dQ$，则 $H^T = -H$，且 $dQ^T Q = -H$。对 $A=Q\Lambda Q^T$ 求微分：
> >
> > $$
> > dA = dQ\,\Lambda Q^T + Q\,d\Lambda\,Q^T + Q\Lambda\,dQ^T.
> > $$
> >
> > 左乘 $Q^T$、右乘 $Q$ 得
> >
> > $$
> > Q^T dA Q = H\Lambda + d\Lambda - \Lambda H.
> > $$

> [!proposition] 对称矩阵上经特征值复合的梯度
> 设 $l=l(\lambda_1,\dots,\lambda_n)$。则
>
> $$
> \nabla_A l = Q\operatorname{diag}\!\left(\frac{\partial l}{\partial\lambda_1},\dots,\frac{\partial l}{\partial\lambda_n}\right)Q^T.
> $$
>
> 注意一般**不能**写成整矩阵等式 $d\Lambda = Q^T dA Q$，因为 $Q$ 本身依赖 $A$。
>
> > [!note]- 证明
> > 由引理，$H^T=-H$，且 $Q^T dA Q = H\Lambda + d\Lambda - \Lambda H$。因为 $H$ 反对称且 $\Lambda$ 对角，对角元满足
> >
> > $$
> > (d\Lambda)_{ii} = (Q^T dA Q)_{ii},
> > $$
> >
> > 即
> >
> > $$
> > d\lambda_i = \mathbf{q}_i^T (dA)\,\mathbf{q}_i,
> > \qquad
> > \operatorname{diag}(d\Lambda) = \operatorname{diag}(Q^T dA Q).
> > $$
> >
> > 于是
> >
> > $$
> > dl = \sum_{i=1}^n \frac{\partial l}{\partial \lambda_i}\, d\lambda_i = \operatorname{tr}\!\left(
> > \left(
> > Q\operatorname{diag}\!\left(\frac{\partial l}{\partial\lambda_1},\dots,\frac{\partial l}{\partial\lambda_n}\right)Q^T
> > \right)^T dA
> > \right).
> > $$
> >
> > 从而
> >
> > $$
> > \nabla_A l = Q\operatorname{diag}\!\left(\frac{\partial l}{\partial\lambda_1},\dots,\frac{\partial l}{\partial\lambda_n}\right)Q^T.
> > $$

> [!proposition] 互异特征值下特征向量的梯度
> 设标量函数 $l$ 通过特征向量矩阵 $Q$ 依赖于 $A$，且特征值互异：
>
> $$
> \lambda_i \neq \lambda_j,\qquad i\neq j.
> $$
>
> 若存在重根 $\lambda_i=\lambda_j$，则 $\dfrac{1}{\lambda_j-\lambda_i}$ 发散，对应特征向量的微分不能用下面的公式计算。令
>
> $$
> F_{ij} =
> \begin{cases}
> \dfrac{1}{\lambda_j - \lambda_i} & i\neq j\\
> 0 & i=j
> \end{cases}
> $$
>
> 以及
>
> $$
> B = Q\left(\bigl(Q^T\frac{\partial l}{\partial Q}\bigr)\odot F\right)Q^T.
> $$
>
> 则
>
> $$
> \nabla_A l = \operatorname{sym}(B) = \frac{B+B^T}{2}.
> $$
>
> > [!note]- 证明
> > 由引理，$Q^T dA Q = H\Lambda + d\Lambda - \Lambda H$。对 $i\neq j$ 有
> >
> > $$
> > (Q^T dA Q)_{ij} = H_{ij}(\lambda_j - \lambda_i),
> > $$
> >
> > 于是
> >
> > $$
> > H_{ij} = \frac{(Q^T dA Q)_{ij}}{\lambda_j - \lambda_i},\qquad H_{ii}=0.
> > $$
> >
> > 令
> >
> > $$
> > F_{ij} =
> > \begin{cases}
> > \dfrac{1}{\lambda_j - \lambda_i} & i\neq j\\
> > 0 & i=j
> > \end{cases}
> > $$
> >
> > 则
> >
> > $$
> > H = F \odot (Q^T dA Q).
> > $$
> >
> > 将 $dQ = QH$ 代入标量微分：
> >
> > $$
> > \begin{align}
> > dl
> > &= \operatorname{tr}\!\left(\left(\frac{\partial l}{\partial Q}\right)^T dQ\right)\\
> > &= \operatorname{tr}\!\left(\left(\frac{\partial l}{\partial Q}\right)^T QH\right)\\
> > &= \operatorname{tr}\!\left(\left(Q^T \frac{\partial l}{\partial Q}\right)^T \bigl(F \odot (Q^T dA Q)\bigr)\right)\\
> > &= \operatorname{tr}\!\left(\left(\bigl(Q^T \frac{\partial l}{\partial Q}\bigr) \odot F\right)^T (Q^T dA Q)\right)\\
> > &= \operatorname{tr}\!\left(
> > \left(
> > Q\left(\bigl(Q^T\frac{\partial l}{\partial Q}\bigr)\odot F\right)Q^T
> > \right)^T dA
> > \right).
> > \end{align}
> > $$
> >
> > 令候选矩阵
> >
> > $$
> > B = Q\left(\bigl(Q^T\frac{\partial l}{\partial Q}\bigr)\odot F\right)Q^T.
> > $$
> >
> > 因为 $A\in\operatorname{Sym}_n(\mathbb{R})$，有 $dA=dA^T$，故 $dA$ 不是任意矩阵。此时
> >
> > $$
> > \operatorname{tr}(B^T dA) = \operatorname{tr}\!\bigl(\operatorname{sym}(B)^T dA\bigr)
> > $$
> >
> > 对所有对称的 $dA$ 成立，因此
> >
> > $$
> > \nabla_A l = \operatorname{sym}(B) = \frac{B+B^T}{2}.
> > $$

### 多元高斯的梯度

> [!proposition] 多元高斯的梯度
> $$
> \nabla_{\mathbf{x}} p(\mathbf{x}) = -\mathbf{\Sigma}^{-1}(\mathbf{x} - \boldsymbol{\mu}) p(\mathbf{x})
> $$
>
> > [!note]- 证明
> > 设损失函数（或者这里直接看作概率密度函数 $p(\mathbf{x})$ 本身）为标量 $f(\mathbf{x}) = p(\mathbf{x})$。
> > 多维高斯分布的表达式为：
> >
> > $$p(\mathbf{x}) = C \exp\left(-\frac{1}{2} (\mathbf{x}-\boldsymbol{\mu})^T \mathbf{\Sigma}^{-1} (\mathbf{x}-\boldsymbol{\mu})\right)$$
> >
> > 其中 $C = \frac{1}{(2\pi)^{d/2}\vert{}\mathbf{\Sigma}\vert{}^{1/2}}$ 是常数。
> >
> > 为了求关于 $\mathbf{x}$ 的梯度，我们首先对整体求微分 $dp(\mathbf{x})$，并将其化简为 $\operatorname{tr}(B^T d\mathbf{x})$ 的形式。
> >
> > 根据复合函数法则（链式法则）与指数函数的微分公式：
> >
> > $$dp(\mathbf{x}) = C \cdot \exp\left(-\frac{1}{2} (\mathbf{x}-\boldsymbol{\mu})^T \mathbf{\Sigma}^{-1} (\mathbf{x}-\boldsymbol{\mu})\right) \cdot d\left( -\frac{1}{2} (\mathbf{x}-\boldsymbol{\mu})^T \mathbf{\Sigma}^{-1} (\mathbf{x}-\boldsymbol{\mu}) \right)$$
> >
> > 注意到前面部分恰好就是 $p(\mathbf{x})$，所以：
> >
> > $$dp(\mathbf{x}) = p(\mathbf{x}) \cdot \left( -\frac{1}{2} d \left[ (\mathbf{x}-\boldsymbol{\mu})^T \mathbf{\Sigma}^{-1} (\mathbf{x}-\boldsymbol{\mu}) \right] \right)$$
> >
> > 令 $\mathbf{t} = \mathbf{x} - \boldsymbol{\mu}$，则 $d\mathbf{t} = d\mathbf{x}$。我们需要对二次型 $\mathbf{t}^T \mathbf{\Sigma}^{-1} \mathbf{t}$ 求微分。
> >
> > 根据矩阵乘积的微分法则 $d(XY) = (dX)Y + XdY$：
> >
> > $$d\left( \mathbf{t}^T \mathbf{\Sigma}^{-1} \mathbf{t} \right) = (d\mathbf{t}^T) \mathbf{\Sigma}^{-1} \mathbf{t} + \mathbf{t}^T \mathbf{\Sigma}^{-1} (d\mathbf{t})$$
> >
> > 由于 $\mathbf{\Sigma}^{-1}$ 是对称矩阵（因为协方差矩阵 $\mathbf{\Sigma}$ 对称，其逆矩阵也对称），且 $\mathbf{t}^T \mathbf{\Sigma}^{-1} d\mathbf{t}$ 是一个标量（其转置等于其本身）：
> >
> > 1. 第一项 $(d\mathbf{t}^T) \mathbf{\Sigma}^{-1} \mathbf{t}$ 的转置为 $\mathbf{t}^T (\mathbf{\Sigma}^{-1})^T d\mathbf{t} = \mathbf{t}^T \mathbf{\Sigma}^{-1} d\mathbf{t}$。
> > 2. 因此，两项完全相等：
> >
> > $$d\left( \mathbf{t}^T \mathbf{\Sigma}^{-1} \mathbf{t} \right) = 2 \mathbf{t}^T \mathbf{\Sigma}^{-1} d\mathbf{t}$$
> >
> > 将二次型的微分代回 $dp(\mathbf{x})$：
> >
> > $$dp(\mathbf{x}) = p(\mathbf{x}) \cdot \left( -\frac{1}{2} \cdot 2 \mathbf{t}^T \mathbf{\Sigma}^{-1} d\mathbf{t} \right) = -p(\mathbf{x}) \mathbf{t}^T \mathbf{\Sigma}^{-1} d\mathbf{t}$$
> >
> > 由于 $dp(\mathbf{x})$ 是一个标量，根据框架中的基础性质 **$a = \operatorname{tr}(a)$** 以及 **迹的线性性质**，将其套入迹算子中：
> >
> > $$dp(\mathbf{x}) = \operatorname{tr}\left( -p(\mathbf{x}) \mathbf{t}^T \mathbf{\Sigma}^{-1} d\mathbf{t} \right)$$
> >
> > $$dp(\mathbf{x}) = \operatorname{tr}\left( \left( -p(\mathbf{x}) \mathbf{\Sigma}^{-1} \mathbf{t} \right)^T d\mathbf{t} \right)$$
> >
> > 因为 $\mathbf{t} = \mathbf{x} - \boldsymbol{\mu}$，所以 $d\mathbf{t} = d\mathbf{x}$：
> >
> > $$dp(\mathbf{x}) = \operatorname{tr}\left( \left( -p(\mathbf{x}) \mathbf{\Sigma}^{-1} (\mathbf{x} - \boldsymbol{\mu}) \right)^T d\mathbf{x} \right)$$
> >
> > 对照基础原理公式：
> >
> > $$\forall dX, \quad dl = \operatorname{tr}(B^T dX) \implies \frac{\partial l}{\partial X} = B$$
> >
> > 在这里，变量是向量 $\mathbf{x}$（可以看作 $d \times 1$ 矩阵），对应得到：
> >
> > $$\nabla_{\mathbf{x}} p(\mathbf{x}) = -p(\mathbf{x}) \mathbf{\Sigma}^{-1} (\mathbf{x} - \boldsymbol{\mu})$$
> >
> > 整理后即为：
> >
> > $$\nabla_{\mathbf{x}} p(\mathbf{x}) = -\mathbf{\Sigma}^{-1}(\mathbf{x} - \boldsymbol{\mu}) p(\mathbf{x})$$

### 平方范数的微分

> [!proposition] 平方范数的微分
> 设 $l = \mathbf{t}^T \mathbf{t} = \Vert{}\mathbf{t}\Vert{}^2$，其中 $\mathbf{t}$ 为向量变量。$\mathbf{t}$ 也可以是某个更大问题中的中间变量（一阶微分对变量替换具有链式不变性，该结果照搬适用）。则
>
> $$dl = d(\mathbf{t}^T \mathbf{t}) = 2\mathbf{t}^T d\mathbf{t}$$
>
> 特别地，$\nabla_{\mathbf{t}} \left( \mathbf{t}^T \mathbf{t} \right) = 2\mathbf{t}$。
>
> 加权版本 $d(\mathbf{t}^T W\mathbf{t}) = 2\mathbf{t}^T W d\mathbf{t}$（$W = W^T$ 为常量对称矩阵）见下文命题（加权平方范数的微分）。
>
> > [!note]- 证明
> > 对 $l$ 关于 $\mathbf{t}$ 求微分，根据矩阵乘积的微分法则 $d(XY) = (dX)Y + XdY$：
> >
> > $$d(\mathbf{t}^T \mathbf{t}) = (d\mathbf{t})^T \mathbf{t} + \mathbf{t}^T d\mathbf{t}$$
> >
> > 由于 $(d\mathbf{t})^T \mathbf{t}$ 是标量，其转置等于本身，即 $(d\mathbf{t})^T \mathbf{t} = \mathbf{t}^T d\mathbf{t}$，因此：
> >
> > $$dl = 2\mathbf{t}^T d\mathbf{t}$$
> >
> > 对照标量匹配规则 $\forall d\mathbf{t},\ dl = (\nabla_{\mathbf{t}} l)^T d\mathbf{t}$，即得 $\nabla_{\mathbf{t}} (\mathbf{t}^T \mathbf{t}) = 2\mathbf{t}$。

### 加权平方范数的微分

> [!proposition] 加权平方范数的微分
> 设 $l = \mathbf{t}^T W \mathbf{t} = \Vert{}\mathbf{t}\Vert{}_W^2$，其中 $\mathbf{t}$ 为向量变量，$W \in \mathbb{R}^{m \times m}$ 为常量对称矩阵（$W^T = W$；半正定性并非必需）。$\mathbf{t}$ 也可以是某个更大问题中的中间变量（一阶微分对变量替换具有链式不变性，该结果照搬适用）。则
>
> $$dl = d(\mathbf{t}^T W \mathbf{t}) = 2\mathbf{t}^T W d\mathbf{t}$$
>
> 特别地，$\nabla_{\mathbf{t}} \left( \mathbf{t}^T W \mathbf{t} \right) = 2W\mathbf{t}$。
>
> 取 $W = I$ 时退化为命题（平方范数的微分）。
>
> > [!note]- 证明
> > 对 $l$ 关于 $\mathbf{t}$ 求微分，根据矩阵乘积的微分法则 $d(XY) = (dX)Y + XdY$，由于 $W$ 是常量：
> >
> > $$d(\mathbf{t}^T W \mathbf{t}) = (d\mathbf{t})^T W \mathbf{t} + \mathbf{t}^T W d\mathbf{t}$$
> >
> > $(d\mathbf{t})^T W \mathbf{t}$ 是标量。再利用 $W^T = W$，其转置等于 $\mathbf{t}^T W d\mathbf{t}$，因此两项相同：
> >
> > $$dl = 2\mathbf{t}^T W d\mathbf{t}$$
> >
> > 对照标量匹配规则 $\forall d\mathbf{t},\ dl = (\nabla_{\mathbf{t}} l)^T d\mathbf{t}$，即得 $\nabla_{\mathbf{t}} (\mathbf{t}^T W \mathbf{t}) = 2W\mathbf{t}$。

### 非线性最小二乘

> [!proposition] 非线性最小二乘（MSE）的梯度
> 设标量函数 $l(\mathbf{x}) = \Vert{}\mathbf{a} - f(\mathbf{x})\Vert{}^2$，其中 $\mathbf{a} \in \mathbb{R}^m$，$\mathbf{x} \in \mathbb{R}^n$，$f: \mathbb{R}^n \to \mathbb{R}^m$ 为向量函数，则
>
> $$
> \nabla_{\mathbf{x}} \Vert{}\mathbf{a}-f(\mathbf{x})\Vert{}^2 = 2 J_f(\mathbf{x})^T \big(f(\mathbf{x}) - \mathbf{a}\big) = 2 \left( \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \right)^T \big(f(\mathbf{x}) - \mathbf{a}\big).
> $$
>
> > [!note]- 证明
> > 令中间向量 $\mathbf{t} = \mathbf{a} - f(\mathbf{x})$，则 $l(\mathbf{x})$ 可改写为内积形式：
> >
> > $$l(\mathbf{x}) = \mathbf{t}^T \mathbf{t}$$
> >
> > 由命题（平方范数的微分）：
> >
> > $$dl = 2\mathbf{t}^T d\mathbf{t}$$
> >
> > 因为 $\mathbf{a}$ 是常数向量，对 $\mathbf{t} = \mathbf{a} - f(\mathbf{x})$ 求微分得到：
> >
> > $$d\mathbf{t} = d(\mathbf{a} - f(\mathbf{x})) = -df(\mathbf{x})$$
> >
> > 利用多变量函数的微分法则，$df(\mathbf{x}) = J_f(\mathbf{x}) d\mathbf{x}$，其中 $J_f(\mathbf{x}) = \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \in \mathbb{R}^{m \times n}$ 是 $f$ 的雅可比矩阵（Jacobian matrix），代入得：
> >
> > $$d\mathbf{t} = -J_f(\mathbf{x}) d\mathbf{x}$$
> >
> > 将 $d\mathbf{t}$ 代回 $dl$ 并利用标量的迹性质 $a = \operatorname{tr}(a)$：
> >
> > $$
> > \begin{align} dl &= \operatorname{tr}(dl) \\ &= \operatorname{tr}\left( 2\mathbf{t}^T (-J_f(\mathbf{x}) d\mathbf{x}) \right) \\ &= \operatorname{tr}\left( -2\mathbf{t}^T J_f(\mathbf{x}) d\mathbf{x} \right) \end{align}
> > $$
> >
> > 利用矩阵转置性质与循环移位，整理为 $\operatorname{tr}(B^T d\mathbf{x})$ 的标准形式：
> >
> > $$
> > \begin{align} dl &= \operatorname{tr}\left( \left( -2 J_f(\mathbf{x})^T \mathbf{t} \right)^T d\mathbf{x} \right) \end{align}
> > $$
> >
> > 根据匹配规则 $\forall d\mathbf{x}, dl = \operatorname{tr}(B^T d\mathbf{x}) \implies \frac{\partial l}{\partial \mathbf{x}} = B$：
> >
> > $$\nabla_{\mathbf{x}} \Vert{}\mathbf{a}-f(\mathbf{x})\Vert{}^2 = -2 J_f(\mathbf{x})^T \mathbf{t}$$
> >
> > 将 $\mathbf{t} = \mathbf{a} - f(\mathbf{x})$ 还原并展开雅可比矩阵：
> >
> > $$\nabla_{\mathbf{x}} \Vert{}\mathbf{a}-f(\mathbf{x})\Vert{}^2 = 2 J_f(\mathbf{x})^T \big(f(\mathbf{x}) - \mathbf{a}\big) = 2 \left( \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \right)^T \big(f(\mathbf{x}) - \mathbf{a}\big)$$

### W-loss

> [!proposition] 加权最小二乘（W-loss）的梯度
> 设标量函数 $l(\mathbf{x}) = \Vert{}\mathbf{a} - f(\mathbf{x})\Vert{}_W^2$，其中 $\mathbf{a} \in \mathbb{R}^m$，$\mathbf{x} \in \mathbb{R}^n$，$f: \mathbb{R}^n \to \mathbb{R}^m$ 为向量函数。权重矩阵 $W \in \mathbb{S}_+^m$ 为常量对称半正定矩阵，即 $W^T = W$ 且 $W \succeq 0$。则
>
> $$
> \nabla_{\mathbf{x}} \Vert{}\mathbf{a}-f(\mathbf{x})\Vert{}_W^2 = 2 J_f(\mathbf{x})^T W \big(f(\mathbf{x}) - \mathbf{a}\big) = 2 \left( \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \right)^T W \big(f(\mathbf{x}) - \mathbf{a}\big).
> $$
>
> 当 $W = I$ 时，该结果退化为上一节的普通 MSE 梯度。
>
> > [!note]- 证明
> > 令中间向量 $\mathbf{t} = \mathbf{a} - f(\mathbf{x})$，则加权平方范数可写成二次型：
> >
> > $$l(\mathbf{x}) = \Vert{}\mathbf{t}\Vert{}_W^2 = \mathbf{t}^T W \mathbf{t}$$
> >
> > 由命题（加权平方范数的微分）：
> >
> > $$dl = 2\mathbf{t}^T W d\mathbf{t}$$
> >
> > 因为 $\mathbf{a}$ 是常数向量，对 $\mathbf{t} = \mathbf{a} - f(\mathbf{x})$ 求微分得到：
> >
> > $$d\mathbf{t} = d(\mathbf{a} - f(\mathbf{x})) = -df(\mathbf{x})$$
> >
> > 利用多变量函数的微分法则，$df(\mathbf{x}) = J_f(\mathbf{x}) d\mathbf{x}$，其中 $J_f(\mathbf{x}) = \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \in \mathbb{R}^{m \times n}$ 是 $f$ 的雅可比矩阵（Jacobian matrix），代入得：
> >
> > $$d\mathbf{t} = -J_f(\mathbf{x}) d\mathbf{x}$$
> >
> > 将 $d\mathbf{t}$ 代回 $dl$ 并利用标量的迹性质 $a = \operatorname{tr}(a)$：
> >
> > $$
> > \begin{align} dl &= \operatorname{tr}(dl) \\ &= \operatorname{tr}\left( 2\mathbf{t}^T W (-J_f(\mathbf{x}) d\mathbf{x}) \right) \\ &= \operatorname{tr}\left( -2\mathbf{t}^T W J_f(\mathbf{x}) d\mathbf{x} \right) \end{align}
> > $$
> >
> > 利用 $W^T = W$、矩阵转置性质与循环移位，整理为 $\operatorname{tr}(B^T d\mathbf{x})$ 的标准形式：
> >
> > $$
> > \begin{align} dl &= \operatorname{tr}\left( \left( -2 J_f(\mathbf{x})^T W \mathbf{t} \right)^T d\mathbf{x} \right) \end{align}
> > $$
> >
> > 根据匹配规则 $\forall d\mathbf{x}, dl = \operatorname{tr}(B^T d\mathbf{x}) \implies \frac{\partial l}{\partial \mathbf{x}} = B$：
> >
> > $$\nabla_{\mathbf{x}} \Vert{}\mathbf{a}-f(\mathbf{x})\Vert{}_W^2 = -2 J_f(\mathbf{x})^T W \mathbf{t}$$
> >
> > 将 $\mathbf{t} = \mathbf{a} - f(\mathbf{x})$ 还原并展开雅可比矩阵：
> >
> > $$\nabla_{\mathbf{x}} \Vert{}\mathbf{a}-f(\mathbf{x})\Vert{}_W^2 = 2 J_f(\mathbf{x})^T W \big(f(\mathbf{x}) - \mathbf{a}\big) = 2 \left( \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \right)^T W \big(f(\mathbf{x}) - \mathbf{a}\big)$$

### 向量内积 $f(\mathbf{x})^T g(\mathbf{x})$

> [!proposition] 向量内积的梯度
> 设标量 Loss 函数 $l(\mathbf{x}) = f(\mathbf{x})^T g(\mathbf{x})$，其中 $\mathbf{x} \in \mathbb{R}^n$，$f, g: \mathbb{R}^n \to \mathbb{R}^m$ 为向量函数。则
>
> $$
> \nabla_{\mathbf{x}} \left( f(\mathbf{x})^T g(\mathbf{x}) \right) = J_f(\mathbf{x})^T g(\mathbf{x}) + J_g(\mathbf{x})^T f(\mathbf{x}) = \left( \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \right)^T g(\mathbf{x}) + \left( \frac{\partial g(\mathbf{x})}{\partial \mathbf{x}} \right)^T f(\mathbf{x})
> $$
>
> > [!note]- 证明
> > 根据向量内积的微分乘积法则：
> >
> > $$dl = d\left( f(\mathbf{x})^T g(\mathbf{x}) \right) = (df(\mathbf{x}))^T g(\mathbf{x}) + f(\mathbf{x})^T dg(\mathbf{x})$$
> >
> > 设 $f, g$ 关于 $\mathbf{x}$ 的雅可比矩阵分别为 $J_f(\mathbf{x}) = \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \in \mathbb{R}^{m \times n}$ 与 $J_g(\mathbf{x}) = \frac{\partial g(\mathbf{x})}{\partial \mathbf{x}} \in \mathbb{R}^{m \times n}$，则：
> >
> > $$df(\mathbf{x}) = J_f(\mathbf{x}) d\mathbf{x}$$
> >
> > $$dg(\mathbf{x}) = J_g(\mathbf{x}) d\mathbf{x}$$
> >
> > 代入微分表达式：
> >
> > $$dl = (J_f(\mathbf{x}) d\mathbf{x})^T g(\mathbf{x}) + f(\mathbf{x})^T (J_g(\mathbf{x}) d\mathbf{x})$$
> >
> > 利用标量性质 $a = \operatorname{tr}(a)$ 以及迹算子的转置与循环性质：
> >
> > $$
> > \begin{align} dl &= \operatorname{tr}(dl) \\ &= \operatorname{tr}\left( (J_f(\mathbf{x}) d\mathbf{x})^T g(\mathbf{x}) \right) + \operatorname{tr}\left( f(\mathbf{x})^T J_g(\mathbf{x}) d\mathbf{x} \right) \\ &= \operatorname{tr}\left( g(\mathbf{x})^T J_f(\mathbf{x}) d\mathbf{x} \right) + \operatorname{tr}\left( f(\mathbf{x})^T J_g(\mathbf{x}) d\mathbf{x} \right) \\ &= \operatorname{tr}\left( \left( J_f(\mathbf{x})^T g(\mathbf{x}) \right)^T d\mathbf{x} \right) + \operatorname{tr}\left( \left( J_g(\mathbf{x})^T f(\mathbf{x}) \right)^T d\mathbf{x} \right) \\ &= \operatorname{tr}\left( \left( J_f(\mathbf{x})^T g(\mathbf{x}) + J_g(\mathbf{x})^T f(\mathbf{x}) \right)^T d\mathbf{x} \right) \end{align}
> > $$
> >
> > 对照标准形式 $\forall d\mathbf{x}, dl = \operatorname{tr}(B^T d\mathbf{x}) \implies \nabla_{\mathbf{x}} l = B$：
> >
> > $$\nabla_{\mathbf{x}} \left( f(\mathbf{x})^T g(\mathbf{x}) \right) = J_f(\mathbf{x})^T g(\mathbf{x}) + J_g(\mathbf{x})^T f(\mathbf{x}) = \left( \frac{\partial f(\mathbf{x})}{\partial \mathbf{x}} \right)^T g(\mathbf{x}) + \left( \frac{\partial g(\mathbf{x})}{\partial \mathbf{x}} \right)^T f(\mathbf{x})$$

### 向量与标量之商 $f(\mathbf{x})/g(\mathbf{x})$

> [!proposition] 向量与标量之商的雅可比
> 设 $\mathbf{h}(\mathbf{x}) = f(\mathbf{x})/g(\mathbf{x})$，其中 $f: \mathbb{R}^n \to \mathbb{R}^m$ 为向量函数，$g: \mathbb{R}^n \to \mathbb{R}$ 为标量函数，$f, g \in \mathcal{C}^1$，且在所讨论区域内 $g(\mathbf{x}) \neq 0$。则
>
> $$
> J_{f/g}(\mathbf{x}) = \frac{\partial}{\partial \mathbf{x}}\left(\frac{f(\mathbf{x})}{g(\mathbf{x})}\right) = \frac{g(\mathbf{x})\,J_f(\mathbf{x}) - f(\mathbf{x})\left(\nabla_{\mathbf{x}} g(\mathbf{x})\right)^T}{g(\mathbf{x})^2}.
> $$
>
> 维数检查（分子布局，$J_f = \frac{\partial f}{\partial \mathbf{x}} \in \mathbb{R}^{m \times n}$）：$gJ_f$ 与外积 $f\left(\nabla_{\mathbf{x}} g\right)^T$ 均为 $m \times n$。注意 $g^{-1}$ 是标量倒数而非矩阵逆。$g$ 为常量时退化为 $J_{f/g} = J_f/g$；$m = n = 1$ 时退化为经典商法则 $(f/g)' = (f'g - fg')/g^2$。
>
> > [!note]- 证明
> > 向量值函数的匹配规则：若 $d\mathbf{h} = C\,d\mathbf{x}$ 对任意 $d\mathbf{x}$ 成立，则 $J_{\mathbf{h}} = C$。它是标量框架 $dl = (\nabla_{\mathbf{x}} l)^T d\mathbf{x}$ 逐分量堆叠的结果；
> >
> > 写 $\mathbf{h} = f\,g^{-1}$，其中 $g^{-1}$ 为标量倒数。由乘积法则与标量倒数微分 $d(g^{-1}) = -g^{-2}\,dg$（即逆矩阵规则 $dX^{-1} = -X^{-1}(dX)X^{-1}$ 在 $1\times 1$ 情形的特例）：
> >
> > $$
> > d\mathbf{h} = \frac{1}{g}\,df - \frac{f}{g^2}\,dg.
> > $$
> >
> > 代入 $df = J_f(\mathbf{x})\,d\mathbf{x}$ 与 $dg = \left(\nabla_{\mathbf{x}} g(\mathbf{x})\right)^T d\mathbf{x}$：
> >
> > $$
> > d\mathbf{h} = \left[\frac{1}{g}J_f - \frac{f\left(\nabla_{\mathbf{x}} g\right)^T}{g^2}\right]d\mathbf{x} = \left[\frac{g\,J_f - f\left(\nabla_{\mathbf{x}} g\right)^T}{g^2}\right]d\mathbf{x}.
> > $$
> >
> > 对照匹配规则即得
> >
> > $$
> > J_{f/g}(\mathbf{x}) = \frac{g(\mathbf{x})\,J_f(\mathbf{x}) - f(\mathbf{x})\left(\nabla_{\mathbf{x}} g(\mathbf{x})\right)^T}{g(\mathbf{x})^2}.
> > $$

### 欧几里得范数的微分

> [!proposition] 欧几里得范数的微分
> 设 $\mathbf{x} \in \mathbb{R}^n \setminus \{\mathbf{0}\}$ 为向量变量，则
>
> $$
> d\Vert{}\mathbf{x}\Vert{}_2 = \frac{\mathbf{x}^T}{\Vert{}\mathbf{x}\Vert{}_2}\, d\mathbf{x}.
> $$
>
> 特别地，
>
> $$
> \nabla_{\mathbf{x}} \Vert{}\mathbf{x}\Vert{}_2 = \frac{\mathbf{x}}{\Vert{}\mathbf{x}\Vert{}_2}.
> $$
>
> 原点处 $\Vert{}\mathbf{x}\Vert{}_2$ 不可微，故须排除 $\mathbf{x} = \mathbf{0}$。
>
> > [!note]- 证明
> > 由欧几里得范数的定义，
> >
> > $$
> > \Vert{}\mathbf{x}\Vert{}_2 = (\mathbf{x}^T \mathbf{x})^{1/2}.
> > $$
> >
> > 因 $\mathbf{x} \neq \mathbf{0}$，有 $\mathbf{x}^T \mathbf{x} > 0$。对实数幂函数 $u \mapsto u^{1/2}$ 求微分并应用链式法则：
> >
> > $$
> > \begin{align}
> > d\Vert{}\mathbf{x}\Vert{}_2
> > &= d(\mathbf{x}^T \mathbf{x})^{1/2} \\
> > &= \frac12 (\mathbf{x}^T \mathbf{x})^{-1/2}\, d(\mathbf{x}^T \mathbf{x}).
> > \end{align}
> > $$
> >
> > 由命题（平方范数的微分），
> >
> > $$
> > d(\mathbf{x}^T \mathbf{x}) = 2\mathbf{x}^T d\mathbf{x}.
> > $$
> >
> > 代入即得
> >
> > $$
> > \begin{align}
> > d\Vert{}\mathbf{x}\Vert{}_2
> > &= \frac12 (\mathbf{x}^T \mathbf{x})^{-1/2} \cdot 2\mathbf{x}^T d\mathbf{x} \\
> > &= \frac{\mathbf{x}^T}{\sqrt{\mathbf{x}^T \mathbf{x}}}\, d\mathbf{x} \\
> > &= \frac{\mathbf{x}^T}{\Vert{}\mathbf{x}\Vert{}_2}\, d\mathbf{x}.
> > \end{align}
> > $$
> >
> > 对照标量匹配规则 $\forall d\mathbf{x},\ dl = (\nabla_{\mathbf{x}} l)^T d\mathbf{x}$，即得
> >
> > $$
> > \nabla_{\mathbf{x}} \Vert{}\mathbf{x}\Vert{}_2 = \frac{\mathbf{x}}{\Vert{}\mathbf{x}\Vert{}_2}.
> > $$

> [!corollary] 曲线上欧几里得范数的导数
> 设 $\mathbf{x}: \mathbb{R} \to \mathbb{R}^n$ 可微，且 $\mathbf{x}(t) \neq \mathbf{0}$。则
>
> $$
> \frac{d}{dt}\Vert{}\mathbf{x}(t)\Vert{}_2 = \frac{\mathbf{x}(t)^T}{\Vert{}\mathbf{x}(t)\Vert{}_2}\, \mathbf{x}'(t).
> $$
>
> > [!note]- 证明
> > 由 $d\mathbf{x} = \mathbf{x}'(t)\, dt$，代入命题（欧几里得范数的微分）得
> >
> > $$
> > d\Vert{}\mathbf{x}(t)\Vert{}_2 = \frac{\mathbf{x}(t)^T}{\Vert{}\mathbf{x}(t)\Vert{}_2}\, \mathbf{x}'(t)\, dt.
> > $$
> >
> > 因此
> >
> > $$
> > \frac{d}{dt}\Vert{}\mathbf{x}(t)\Vert{}_2 = \frac{\mathbf{x}(t)^T}{\Vert{}\mathbf{x}(t)\Vert{}_2}\, \mathbf{x}'(t).
> > $$

### 向量归一化的雅可比

> [!proposition] 向量归一化的雅可比
> 设 $\mathbf{x} \in \mathbb{R}^n \setminus \{\mathbf{0}\}$，定义归一化
>
> $$
> \mathbf{u}(\mathbf{x}) = \frac{\mathbf{x}}{\Vert{}\mathbf{x}\Vert{}_2}.
> $$
>
> 则
>
> $$
> J_{\mathbf{u}}(\mathbf{x}) = \frac{\mathbf{I} - \mathbf{u}(\mathbf{x})\,\mathbf{u}(\mathbf{x})^T}{\Vert{}\mathbf{x}\Vert{}_2}.
> $$
>
> 原点处 $\Vert{}\mathbf{x}\Vert{}_2$ 不可微，归一化亦无定义，故须排除 $\mathbf{x} = \mathbf{0}$。
>
> > [!note]- 证明
> > 令 $f(\mathbf{x}) = \mathbf{x}$，$g(\mathbf{x}) = \Vert{}\mathbf{x}\Vert{}_2$。显然 $J_f(\mathbf{x}) = \mathbf{I}$。由命题（欧几里得范数的微分），
> >
> > $$
> > \nabla_{\mathbf{x}} g(\mathbf{x}) = \frac{\mathbf{x}}{\Vert{}\mathbf{x}\Vert{}_2}.
> > $$
> >
> > 由命题（向量与标量之商的雅可比），
> >
> > $$
> > \begin{align}
> > J_{\mathbf{u}}(\mathbf{x})
> > &= \frac{g(\mathbf{x})\,J_f(\mathbf{x}) - f(\mathbf{x})\bigl(\nabla_{\mathbf{x}} g(\mathbf{x})\bigr)^T}{g(\mathbf{x})^2} \\
> > &= \frac{\Vert{}\mathbf{x}\Vert{}_2\,\mathbf{I} - \mathbf{x}\left(\dfrac{\mathbf{x}}{\Vert{}\mathbf{x}\Vert{}_2}\right)^T}{\Vert{}\mathbf{x}\Vert{}_2^2} \\
> > &= \frac{\mathbf{I}}{\Vert{}\mathbf{x}\Vert{}_2} - \frac{\mathbf{x}\mathbf{x}^T}{\Vert{}\mathbf{x}\Vert{}_2^3} \\
> > &= \frac{1}{\Vert{}\mathbf{x}\Vert{}_2}\left(\mathbf{I} - \frac{\mathbf{x}\mathbf{x}^T}{\Vert{}\mathbf{x}\Vert{}_2^2}\right) \\
> > &= \frac{1}{\Vert{}\mathbf{x}\Vert{}_2}\left[\mathbf{I} - \frac{\mathbf{x}}{\Vert{}\mathbf{x}\Vert{}_2}\left(\frac{\mathbf{x}}{\Vert{}\mathbf{x}\Vert{}_2}\right)^T\right] \\
> > &= \frac{\mathbf{I} - \mathbf{u}(\mathbf{x})\,\mathbf{u}(\mathbf{x})^T}{\Vert{}\mathbf{x}\Vert{}_2}.
> > \end{align}
> > $$
