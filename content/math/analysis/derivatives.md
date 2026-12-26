---
title: derivative
tags:
  - 数学分析
---

## 前置

- [[math/analysis/gradient-hilbert]]
- [[math/analysis/finite-dimensional-normed-spaces]]
- [[math/linear-algebra/matrix]]

下文 \(\mathbb{R}^n\)、\(\mathbb{R}^m\) 均取欧氏范数 \(\|\cdot\|\)。有限维赋范线性空间完备，见[[math/analysis/finite-dimensional-normed-spaces]]，故 \(\mathbb{R}^n\) 配备标准内积后是实 Hilbert 空间。

## 欧氏空间上的可微

设 \(U\subseteq\mathbb{R}^n\) 为开集，\(f:U\to\mathbb{R}^m\)，\(x_0\in U\)。按[[math/analysis/frechet-derivative|Fréchet 导数]]的定义，若存在有界线性映射 \(L:\mathbb{R}^n\to\mathbb{R}^m\) 使得

$$
\lim_{\|h\|\to 0}\frac{\|f(x_0+h)-f(x_0)-L(h)\|}{\|h\|}=0,
$$

则称 \(f\) 在 \(x_0\) 处可微。此时把 Fréchet 导数 \(Df(x_0)\) 也记作 \(f'(x_0)\)。小 \(o\) 写法、导数唯一性、可微蕴含连续，以及可微蕴含方向导数存在且 \(D_u f(x_0)=f'(x_0)(u)\)，均见[[math/analysis/frechet-derivative]]。

若 \(x_0\) 只是定义域的内点，把 \(f\) 限制到含于定义域的开邻域上，仍按上述定义讨论可微。一元函数在闭区间端点的可微性，按相应的单侧极限理解。

> [!proposition] 有限维空间上的线性映射有界
> 设 \(L:\mathbb{R}^n\to\mathbb{R}^m\) 为线性映射。则 \(L\) 有界。因此在欧氏空间上，Fréchet 定义中的有界性对任意线性映射自动成立。
>
> > [!note]- 证明
> > 设 \(e_1,\ldots,e_n\) 为 \(\mathbb{R}^n\) 的标准基，\(h=\sum_{i=1}^n h_i e_i\)。欧氏范数满足 \(\|h\|^2=\sum_{i=1}^n h_i^2\)，故 \(|h_i|\le\|h\|\)。由线性性，
> >
> > $$
> > L(h)=\sum_{i=1}^n h_i L(e_i).
> > $$
> >
> > 三角不等式与绝对齐性给出
> >
> > $$
> > \|L(h)\|\le\sum_{i=1}^n |h_i|\,\|L(e_i)\|\le\|h\|\sum_{i=1}^n\|L(e_i)\|.
> > $$
> >
> > 取 \(M=\sum_{i=1}^n\|L(e_i)\|\)，即得 \(\|L(h)\|\le M\|h\|\)。

当 \(f:U\to\mathbb{R}\) 为实值函数时，梯度按[[math/analysis/gradient-hilbert|梯度]]定义：存在唯一向量 \(\nabla f(x_0)\in\mathbb{R}^n\)，使得

$$
f'(x_0)(h)=\langle h,\nabla f(x_0)\rangle,\qquad\forall h\in\mathbb{R}^n.
$$

若 \(\nabla f(x_0)\neq 0\)，则在所有单位向量中，方向导数在 \(\nabla f(x_0)/\|\nabla f(x_0)\|\) 处唯一取得最大值 \(\|\nabla f(x_0)\|\)，证明亦见该篇。

## 线性映射与矩阵

> [!proposition] 线性映射的矩阵表示
> 设 \(F\) 为域，\(T:F^n\to F^m\) 为线性映射。则存在唯一的矩阵 \(A\in F^{m\times n}\)，使得对任意 \(x\in F^n\) 都有 \(T(x)=Ax\)。
>
> > [!note]- 证明
> > 矩阵乘法给出线性映射，见[[math/linear-algebra/matrix|矩阵作为线性映射]]。
> >
> > 反过来，设 \(e_1,\ldots,e_n\) 为 \(F^n\) 的标准基。令 \(A\) 的第 \(j\) 列为 \(T(e_j)\)。对任意 \(x=(x_1,\ldots,x_n)^T\in F^n\)，
> >
> > $$
> > T(x)=T\Bigl(\sum_{j=1}^n x_j e_j\Bigr)=\sum_{j=1}^n x_j T(e_j)=Ax.
> > $$
> >
> > 若另有矩阵 \(B\) 也满足 \(T(x)=Bx\)，则 \(A e_j=T(e_j)=B e_j\)，故 \(A\) 与 \(B\) 有相同的列，从而 \(A=B\)。

因此，欧氏空间上的导数 \(f'(x_0)\) 也可写成 \(m\times n\) Jacobi 矩阵。

## 一元求导法则

一元情形下，线性映射 \(L:\mathbb{R}\to\mathbb{R}\) 由数 \(\ell=L(1)\) 唯一确定，且 \(L(h)=\ell h\)。下文把这个数仍记作 \(f'(x)\)。

> [!proposition] 和、积、商的导数
> 设 \(f,g:[a,b]\to\mathbb{R}\) 在 \(x\in[a,b]\) 可微。则 \(f+g\) 与 \(fg\) 在 \(x\) 可微。若 \(g(x)\neq 0\)，则 \(f/g\) 在 \(x\) 可微。并且
>
> $$
> (f+g)'(x)=f'(x)+g'(x),
> $$
>
> $$
> (fg)'(x)=f'(x)g(x)+f(x)g'(x),
> $$
>
> $$
> \Bigl(\frac{f}{g}\Bigr)'(x)=\frac{g(x)f'(x)-g'(x)f(x)}{g(x)^2}.
> $$
>
> > [!note]- 证明
> > 由可微定义，
> >
> > $$
> > f(x+h)=f(x)+f'(x)h+r_f(h),\qquad g(x+h)=g(x)+g'(x)h+r_g(h),
> > $$
> >
> > 其中 \(r_f(h)=o(|h|)\)、\(r_g(h)=o(|h|)\)（\(h\to 0\)）。
> >
> > 和法则：
> >
> > $$
> > (f+g)(x+h)-(f+g)(x)-\bigl(f'(x)+g'(x)\bigr)h=r_f(h)+r_g(h)=o(|h|).
> > $$
> >
> > 积法则：
> >
> > $$
> > \begin{aligned}
> > (fg)(x+h)-f(x)g(x)
> > &=f(x+h)g(x+h)-f(x)g(x)\\
> > &=f(x)g'(x)h+g(x)f'(x)h+f'(x)g'(x)h^2\\
> > &\quad+f(x+h)r_g(h)+g(x)r_f(h)+r_f(h)g'(x)h.
> > \end{aligned}
> > $$
> >
> > 可微蕴含连续，故 \(f(x+h)\to f(x)\)。又 \(h^2=o(|h|)\)，且 \(r_f(h)\)、\(r_g(h)\) 都是 \(o(|h|)\)，所以上式减去 \(\bigl(f'(x)g(x)+f(x)g'(x)\bigr)h\) 后仍是 \(o(|h|)\)。
> >
> > 商法则：先看 \(1/g\)。因 \(g(x)\neq 0\) 且 \(g\) 连续，当 \(|h|\) 充分小时 \(g(x+h)\neq 0\)，并且
> >
> > $$
> > \frac{1}{g(x+h)}-\frac{1}{g(x)}+\frac{g'(x)}{g(x)^2}h
> > =\frac{g(x)-g(x+h)+g'(x)h}{g(x+h)g(x)}+g'(x)h\Bigl(\frac{1}{g(x)^2}-\frac{1}{g(x+h)g(x)}\Bigr).
> > $$
> >
> > 分子 \(g(x)-g(x+h)+g'(x)h=-r_g(h)=o(|h|)\)，分母趋于 \(g(x)^2\neq 0\)；第二项中 \(g(x+h)\to g(x)\)，故整体为 \(o(|h|)\)。于是 \((1/g)'(x)=-g'(x)/g(x)^2\)。再对 \(f\cdot(1/g)\) 用积法则即得商法则。

## 链式法则

> [!proposition] 链式法则
> 设 \(U\subseteq\mathbb{R}^n\)、\(V\subseteq\mathbb{R}^m\) 为开集，\(f:U\to\mathbb{R}^m\) 在 \(x_0\in U\) 可微，\(f(U)\subseteq V\)，且 \(g:V\to\mathbb{R}^k\) 在 \(f(x_0)\) 可微。则 \(g\circ f\) 在 \(x_0\) 可微，并且
>
> $$
> (g\circ f)'(x_0)=g'(f(x_0))\circ f'(x_0).
> $$
>
> > [!note]- 证明
> > 记 \(L=f'(x_0)\)、\(M=g'(f(x_0))\)、\(y_0=f(x_0)\)。由可微定义，
> >
> > $$
> > f(x_0+h)=y_0+L(h)+r(h),\qquad g(y_0+k)=g(y_0)+M(k)+s(k),
> > $$
> >
> > 其中 \(r(h)=o(\|h\|)\)（\(h\to 0\)），\(s(k)=o(\|k\|)\)（\(k\to 0\)）。令 \(k=f(x_0+h)-y_0=L(h)+r(h)\)。则
> >
> > $$
> > (g\circ f)(x_0+h)-g(y_0)-M(L(h))=M(r(h))+s(k).
> > $$
> >
> > \(L\) 与 \(M\) 有界，故存在 \(C\ge 0\) 使 \(\|L(h)\|\le C\|h\|\)、\(\|M(v)\|\le C\|v\|\)。于是 \(\|M(r(h))\|\le C\|r(h)\|=o(\|h\|)\)。又
> >
> > $$
> > \|k\|\le C\|h\|+\|r(h)\|,
> > $$
> >
> > 故 \(h\to 0\) 时 \(k\to 0\)。若 \(k=0\)，则 \(s(k)=0\)。若 \(k\neq 0\)，则
> >
> > $$
> > \frac{\|s(k)\|}{\|h\|}=\frac{\|s(k)\|}{\|k\|}\cdot\frac{\|k\|}{\|h\|}\le\frac{\|s(k)\|}{\|k\|}\Bigl(C+\frac{\|r(h)\|}{\|h\|}\Bigr).
> > $$
> >
> > 右端在 \(h\to 0\) 时趋于 \(0\)。因此 \(M(r(h))+s(k)=o(\|h\|)\)，即 \(g\circ f\) 在 \(x_0\) 可微，导数为 \(M\circ L\)。
