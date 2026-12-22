---
title: 伊藤积分
tags:
  - 随机过程
  - 概率论
date: 2026-12-18
---

> [!warning] 由AI生成，尚未审查完。

## 前置

- [[math/analysis/square-integrable]]
- [[machine-learning/gaussian-distribution]]

本文在滤过概率空间 $(\Omega, \mathcal{F}, \mathbb{F}, \mathbb{P})$ 上构造伊藤积分 $\int_0^T X_t\,\mathrm{d}W_t$，其中 $\mathbb{F} = (\mathcal{F}_t)_{t \ge 0}$ 为递增的 $\sigma$-代数族（信息流）。

## 标准布朗运动与二次变差

> [!definition] 标准布朗运动
> 在滤过概率空间 $(\Omega, \mathcal{F}, \mathbb{F}, \mathbb{P})$ 上，$d$ 维 $\mathbb{F}$-适应过程 $\mathbf{W} = (\mathbf{W}_t)_{t \ge 0}$ 称为**标准布朗运动**，若其满足：
>
> 1. $\mathbf{W}_0 = \mathbf{0}$，$\mathbb{P}$-a.s.；
> 2. 轨道 $t \mapsto \mathbf{W}_t$ 几乎处处连续；
> 3. 对任意 $0 \le s < t$，$\mathbf{W}_t - \mathbf{W}_s$ 独立于 $\mathcal{F}_s$；
> 4. 对任意 $0 \le s < t$，$\mathbf{W}_t - \mathbf{W}_s \sim \mathcal{N}\!\left(\mathbf{0}, (t - s)\mathbf{I}\right)$。

条件 3、4 同时给出独立、平稳的高斯增量；特别地，对任意 $t \ge 0$ 有 $\mathbf{W}_t \sim \mathcal{N}(\mathbf{0}, t\mathbf{I})$。

> [!property] 标准布朗运动的协方差结构
> 对任意 $s, t \ge 0$，
>
> $$
> \mathbb{E}\!\left[\mathbf{W}_s \mathbf{W}_t^\top\right] = \min(s, t)\mathbf{I}.
> $$
>
> > [!note]- 证明
> > 不妨设 $s \le t$。此时 $\mathbf{W}_s$ 对 $\mathcal{F}_s$ 可测，而 $\mathbf{W}_t - \mathbf{W}_s$ 独立于 $\mathcal{F}_s$ 且均值为 $\mathbf{0}$，因此二者独立，从而
> >
> > $$
> > \begin{aligned}
> > \mathbb{E}\!\left[\mathbf{W}_s \mathbf{W}_t^\top\right]
> > &= \mathbb{E}\!\left[\mathbf{W}_s \mathbf{W}_s^\top\right]
> > + \mathbb{E}\!\left[\mathbf{W}_s (\mathbf{W}_t - \mathbf{W}_s)^\top\right] \\
> > &= s\mathbf{I} + \mathbb{E}[\mathbf{W}_s]\,\mathbb{E}\!\left[(\mathbf{W}_t - \mathbf{W}_s)^\top\right]
> > = s\mathbf{I}.
> > \end{aligned}
> > $$
> >
> > 交换 $s, t$ 即得 $\mathbb{E}\!\left[\mathbf{W}_s \mathbf{W}_t^\top\right] = \min(s, t)\mathbf{I}$。

下文固定 $d = 1$，记 $W = (W_t)_{t \ge 0}$ 为一维标准布朗运动。对 $[0, T]$ 的分割 $\pi: 0 = t_0 < t_1 < \cdots < t_n = T$，记

$$
\Delta t_i := t_{i+1} - t_i,
\qquad
\Delta W_i := W_{t_{i+1}} - W_{t_i},
\qquad
h := \max_{0 \le i < n} \Delta t_i.
$$

> [!lemma] 零均值高斯随机变量的四阶矩
> 设 $Z \sim \mathcal{N}(0, \sigma^2)$（$\sigma > 0$），则
>
> $$
> \mathbb{E}[Z^4] = 3\sigma^4.
> $$
>
> > [!note]- 证明
> > 由 $Z$ 的概率密度函数 $f(z) = \frac{1}{\sqrt{2\pi}\sigma}\exp\!\left(-\frac{z^2}{2\sigma^2}\right)$，有
> >
> > $$
> > \mathbb{E}[Z^4]
> > = \int_{-\infty}^{\infty} z^4 \cdot \frac{1}{\sqrt{2\pi}\sigma}\exp\!\left(-\frac{z^2}{2\sigma^2}\right)\mathrm{d}z.
> > $$
> >
> > 将 $z^4\exp\!\left(-\frac{z^2}{2\sigma^2}\right)$ 拆为 $z^3 \cdot \left[z\exp\!\left(-\frac{z^2}{2\sigma^2}\right)\right]$，令
> >
> > $$
> > u = z^3 \implies \mathrm{d}u = 3z^2\,\mathrm{d}z,
> > \qquad
> > \mathrm{d}v = z\exp\!\left(-\frac{z^2}{2\sigma^2}\right)\mathrm{d}z \implies v = -\sigma^2\exp\!\left(-\frac{z^2}{2\sigma^2}\right).
> > $$
> >
> > 分部积分得
> >
> > $$
> > \begin{aligned}
> > \int_{-\infty}^{\infty} z^4\exp\!\left(-\frac{z^2}{2\sigma^2}\right)\mathrm{d}z
> > &= \left[-z^3\sigma^2\exp\!\left(-\frac{z^2}{2\sigma^2}\right)\right]_{-\infty}^{\infty}
> > + 3\sigma^2 \int_{-\infty}^{\infty} z^2\exp\!\left(-\frac{z^2}{2\sigma^2}\right)\mathrm{d}z \\
> > &= 3\sigma^2 \int_{-\infty}^{\infty} z^2\exp\!\left(-\frac{z^2}{2\sigma^2}\right)\mathrm{d}z,
> > \end{aligned}
> > $$
> >
> > 其中 $z \to \pm\infty$ 时指数衰减快于多项式增长，边界项为零。代回期望即得
> >
> > $$
> > \mathbb{E}[Z^4] = 3\sigma^2\,\mathbb{E}[Z^2] = 3\sigma^4.
> > $$

> [!proposition] 一维布朗运动的二次变差
> 设 $W$ 为一维标准布朗运动。当分割网径 $h \to 0$ 时，
>
> $$
> \sum_{i=0}^{n-1} (\Delta t_i)^2 \longrightarrow 0,
> \qquad
> \sum_{i=0}^{n-1} (\Delta W_i)^2 \xrightarrow{L^2} T.
> $$
>
> 记 $W$ 在 $[0, T]$ 上的二次变差为 $[W]_T = T$。
>
> > [!note]- 证明
> > **时间项：**
> >
> > $$
> > 0 \le \sum_{i=0}^{n-1} (\Delta t_i)^2 \le h \sum_{i=0}^{n-1} \Delta t_i = hT \longrightarrow 0.
> > $$
> >
> > **单步方差：** 由 $\Delta W_i \sim \mathcal{N}(0, \Delta t_i)$，有 $\mathbb{E}[(\Delta W_i)^2] = \Delta t_i$。由高斯四阶矩引理，$\mathbb{E}[(\Delta W_i)^4] = 3(\Delta t_i)^2$，故
> >
> > $$
> > \operatorname{Var}\!\left((\Delta W_i)^2\right)
> > = \mathbb{E}[(\Delta W_i)^4] - \left(\mathbb{E}[(\Delta W_i)^2]\right)^2
> > = 2(\Delta t_i)^2.
> > $$
> >
> > **$L^2$ 收敛：** 记 $Y_i := (\Delta W_i)^2 - \Delta t_i$，则 $\mathbb{E}[Y_i] = 0$，且 $\sum_{i=0}^{n-1} (\Delta W_i)^2 - T = \sum_{i=0}^{n-1} Y_i$。当 $i \ne j$ 时增量 $\Delta W_i$ 与 $\Delta W_j$ 独立，故 $Y_i$ 与 $Y_j$ 独立，交叉项 $\mathbb{E}[Y_i Y_j] = \mathbb{E}[Y_i]\,\mathbb{E}[Y_j] = 0$。于是
> >
> > $$
> > \mathbb{E}\!\left[\left(\sum_{i=0}^{n-1} (\Delta W_i)^2 - T\right)^2\right]
> > = \sum_{i=0}^{n-1} \mathbb{E}[Y_i^2] + \sum_{i \ne j} \mathbb{E}[Y_i Y_j]
> > = 2 \sum_{i=0}^{n-1} (\Delta t_i)^2
> > \le 2hT \longrightarrow 0.
> > $$
> >
> > 均方误差趋于 $0$，即 $\sum_{i=0}^{n-1} (\Delta W_i)^2 \xrightarrow{L^2} T$。

确定性时间增量的平方和随 $h \to 0$ 趋于零，而布朗运动的典型增量量级为 $\sqrt{\Delta t}$，其平方和在 $L^2$ 中收敛到非零的 $T$。随机微积分中常用的形式记号 $(\mathrm{d}W_t)^2 = \mathrm{d}t$，其严格含义即二次变差关系 $[W]_T = T$。

## 有界变差与布朗运动的无界变差

> [!definition] 有界变差
> 设函数 $f:[0, T] \to \mathbb{R}$。对 $[0, T]$ 的任意分割 $\pi: 0 = t_0 < t_1 < \cdots < t_n = T$，定义该分割下的变差和为
>
> $$
> V_\pi(f) := \sum_{i=0}^{n-1} |f(t_{i+1}) - f(t_i)|.
> $$
>
> 对 $[0, T]$ 的所有分割取上确界，定义 $f$ 在 $[0, T]$ 上的**总变差**为
>
> $$
> V_0^T(f) := \sup_{\pi} V_\pi(f) = \sup_{\pi} \sum_{i=0}^{n-1} |f(t_{i+1}) - f(t_i)|.
> $$
>
> 若 $V_0^T(f) < \infty$，称 $f$ 在 $[0, T]$ 上具有**有界变差**（Bounded Variation）；若 $V_0^T(f) = \infty$，称 $f$ 具有**无界变差**。

变差和中的绝对值统计的是函数在区间内累积波动的总量，而非首尾净变化 $f(T) - f(0)$。

> [!property] 单调函数与 $C^1$ 函数的总变差
> 1. **单调函数：** 若 $f:[0, T] \to \mathbb{R}$ 单调，则 $V_0^T(f) = |f(T) - f(0)| < \infty$。特别地，$f(t) = t$ 满足 $V_0^T(f) = T$。
> 2. **$C^1$ 函数：** 若 $f \in C^1([0, T])$，则
>
>    $$
>    V_0^T(f) = \int_0^T |f'(t)|\,\mathrm{d}t < \infty.
>    $$
>
>    例如 $f(t) = \sin t$ 满足 $V_0^T(\sin) = \int_0^T |\cos t|\,\mathrm{d}t < \infty$。
>
> > [!note]- 证明
> > **单调函数：** 不妨设 $f$ 单调递增。对任意分割 $\pi$，均有 $f(t_{i+1}) - f(t_i) \ge 0$，于是
> >
> > $$
> > V_\pi(f) = \sum_{i=0}^{n-1} \bigl(f(t_{i+1}) - f(t_i)\bigr) = f(T) - f(0),
> > $$
> >
> > 取上确界即得 $V_0^T(f) = |f(T) - f(0)|$。单调递减情形同理。
> >
> > **$C^1([0, T])$ 函数：** 对任意分割 $\pi: 0 = t_0 < t_1 < \cdots < t_n = T$，由 [[#附录：实分析与测度论引理|附录引理 A1]]、[[math/measure-theory/l-integral]]（性质 2：积分三角不等式）及 [[math/measure-theory/integral-convergence-theorems]]（性质 2：积分区域可加性），
> >
> > $$
> > V_\pi(f)
> > = \sum_{i=0}^{n-1} \left|\int_{t_i}^{t_{i+1}} f'(t)\,\mathrm{d}t\right|
> > \le \sum_{i=0}^{n-1} \int_{t_i}^{t_{i+1}} |f'(t)|\,\mathrm{d}t
> > = \int_0^T |f'(t)|\,\mathrm{d}t,
> > $$
> >
> > 对 $\pi$ 取上确界得 $V_0^T(f) \le \int_0^T |f'(t)|\,\mathrm{d}t$。
> >
> > 另一方面，由 [[math/analysis/mean-value-theorem]]（Lagrange 中值定理），每个子区间 $(t_i, t_{i+1})$ 内存在 $\xi_i$ 使得 $f(t_{i+1}) - f(t_i) = f'(\xi_i)\Delta t_i$。记 $m_i(|f'|) := \inf_{t \in (t_i, t_{i+1}]} |f'(t)|$，则对照 [[math/measure-theory/s-integral]] 中的 Riemann 下和 $l(|f'|, x, \pi)$，有
> >
> > $$
> > V_0^T(f) \ge V_\pi(f) = \sum_{i=0}^{n-1} |f'(\xi_i)|\Delta t_i \ge \sum_{i=0}^{n-1} m_i(|f'|)\Delta t_i = l(|f'|, x, \pi).
> > $$
> >
> > 对 $\pi$ 取上确界得 $V_0^T(f) \ge \underline{\int_0^T} |f'(t)|\,\mathrm{d}t$。由 [[math/analysis/continuous-functions]]（绝对值连续与复合连续），$|f'|$ 在 $[0, T]$ 上连续；由 [[math/measure-theory/s-integral]]（性质 6 取 $F(x) = x$ 与性质 11），$|f'|$ 在 $(0, T]$ 上 R 可积且其 R 积分等于 L 积分，故 $\underline{\int_0^T} |f'(t)|\,\mathrm{d}t = \int_0^T |f'(t)|\,\mathrm{d}t$，从而 $V_0^T(f) \ge \int_0^T |f'(t)|\,\mathrm{d}t$。合并两不等式即得结论。

> [!property] 绝对连续函数的总变差
> 设 $f:[0, T] \to \mathbb{R}$ **绝对连续**，即对任意 $\varepsilon > 0$，存在 $\delta > 0$，使得对 $[0, T]$ 中任意有限个两两不交子区间 $\{(a_k, b_k)\}_{k=1}^m$，只要 $\sum_{k=1}^m (b_k - a_k) < \delta$，就有 $\sum_{k=1}^m |f(b_k) - f(a_k)| < \varepsilon$。则 $f'$ 在 $[0, T]$ 上几乎处处存在且 $f' \in L^1([0, T])$，其总变差满足
>
> $$
> V_0^T(f) = \int_0^T |f'(t)|\,\mathrm{d}t < \infty.
> $$
>
> > [!note]- 证明
> > **第一步：积分表示与几乎处处可微。** 由 [[#附录：实分析与测度论引理|附录引理 A3]]（基于 [[math/measure-theory/l-s-measure]]、[[math/measure-theory/signed-measures]] 与 [[math/measure-theory/radon-nikodym-theorem|Radon–Nikodým 定理]]），存在 $g \in L^1([0, T])$，使得对任意 $0 \le a \le b \le T$ 有
> >
> > $$
> > f(b) - f(a) = \int_a^b g(t)\,\mathrm{d}t.
> > $$
> >
> > 再由 [[#附录：实分析与测度论引理|附录引理 A6]]（一维 Lebesgue 微分定理），$f$ 在 $[0, T]$ 上几乎处处可微且 $f' = g$ a.e.。由 [[math/measure-theory/l-integral]]（性质 4：几乎处处相等的函数积分相同），$f' \in L^1([0, T])$ 且对任意 $0 \le a \le b \le T$ 成立
> >
> > $$
> > f(b) - f(a) = \int_a^b f'(t)\,\mathrm{d}t.
> > $$
> >
> > **第二步：上界 $V_0^T(f) \le \int_0^T |f'(t)|\,\mathrm{d}t$。** 对 $[0, T]$ 的任意分割 $\pi: 0 = t_0 < t_1 < \cdots < t_n = T$，由 [[math/measure-theory/l-integral]]（性质 2）与 [[math/measure-theory/integral-convergence-theorems]]（性质 2）（亦与 [[math/measure-theory/signed-measures]] 习题 8.5(2)、8.6 给出的一致），
> >
> > $$
> > V_\pi(f)
> > = \sum_{i=0}^{n-1} \left|\int_{t_i}^{t_{i+1}} f'(t)\,\mathrm{d}t\right|
> > \le \sum_{i=0}^{n-1} \int_{t_i}^{t_{i+1}} |f'(t)|\,\mathrm{d}t
> > = \int_0^T |f'(t)|\,\mathrm{d}t,
> > $$
> >
> > 对 $\pi$ 取上确界得 $V_0^T(f) \le \int_0^T |f'(t)|\,\mathrm{d}t < \infty$。
> >
> > **第三步：下界 $\int_0^T |f'(t)|\,\mathrm{d}t \le V_0^T(f)$。** 任取 $\varepsilon > 0$。由 [[#附录：实分析与测度论引理|附录引理 A2]]（阶梯函数在 $L^1([0, T])$ 中的稠密性），存在分割 $\pi: 0 = t_0 < t_1 < \cdots < t_n = T$ 及常数 $c_0, \dots, c_{n-1} \in \mathbb{R}$，使得阶梯函数 $\varphi(t) := \sum_{i=0}^{n-1} c_i \mathbf{1}_{(t_i, t_{i+1}]}(t)$ 满足
> >
> > $$
> > \int_0^T |f'(t) - \varphi(t)|\,\mathrm{d}t < \varepsilon.
> > $$
> >
> > 由 [[math/measure-theory/l-integral]]（性质 11、17），
> >
> > $$
> > \int_0^T |f'(t)|\,\mathrm{d}t
> > \le \int_0^T |\varphi(t)|\,\mathrm{d}t + \int_0^T |f'(t) - \varphi(t)|\,\mathrm{d}t
> > < \sum_{i=0}^{n-1} |c_i|\Delta t_i + \varepsilon.
> > $$
> >
> > 在每个子区间 $(t_i, t_{i+1}]$ 上 $\varphi \equiv c_i$，再由 [[math/measure-theory/l-integral]]（性质 2、11），
> >
> > $$
> > \begin{aligned}
> > |c_i|\Delta t_i
> > &= \left|\int_{t_i}^{t_{i+1}} \varphi(t)\,\mathrm{d}t\right| \\
> > &\le \left|\int_{t_i}^{t_{i+1}} f'(t)\,\mathrm{d}t\right| + \left|\int_{t_i}^{t_{i+1}} \bigl(\varphi(t) - f'(t)\bigr)\,\mathrm{d}t\right| \\
> > &\le |f(t_{i+1}) - f(t_i)| + \int_{t_i}^{t_{i+1}} |f'(t) - \varphi(t)|\,\mathrm{d}t.
> > \end{aligned}
> > $$
> >
> > 对 $i = 0, \dots, n - 1$ 求和并应用 [[math/measure-theory/integral-convergence-theorems]]（性质 2），得
> >
> > $$
> > \sum_{i=0}^{n-1} |c_i|\Delta t_i
> > \le V_\pi(f) + \int_0^T |f'(t) - \varphi(t)|\,\mathrm{d}t
> > < V_0^T(f) + \varepsilon.
> > $$
> >
> > 合并两式得 $\int_0^T |f'(t)|\,\mathrm{d}t < V_0^T(f) + 2\varepsilon$。令 $\varepsilon \to 0^+$ 即得 $\int_0^T |f'(t)|\,\mathrm{d}t \le V_0^T(f)$，从而 $V_0^T(f) = \int_0^T |f'(t)|\,\mathrm{d}t$。

> [!corollary] 布朗运动轨道几乎处处无界变差
> 设 $W$ 为一维标准布朗运动，$T > 0$，则
>
> $$
> V_0^T(W) = \infty \qquad \mathbb{P}\text{-a.s.}
> $$
>
> > [!note]- 证明
> > 取网径 $h_m \to 0$ 的分割列 $\pi_m: 0 = t_0^{(m)} < t_1^{(m)} < \cdots < t_{n_m}^{(m)} = T$，记 $\Delta W_i^{(m)} := W_{t_{i+1}^{(m)}} - W_{t_i^{(m)}}$ 及
> >
> > $$
> > Q_m := \sum_{i=0}^{n_m - 1} \left(\Delta W_i^{(m)}\right)^2.
> > $$
> >
> > 由一维布朗运动的二次变差命题，$Q_m \xrightarrow{L^2} T$，故存在子列 $\{m_k\}$ 使得 $Q_{m_k} \to T$ 几乎处处成立。记事件
> >
> > $$
> > A := \left\{\omega \in \Omega \;\middle|\; t \mapsto W_t(\omega) \text{ 在 } [0, T] \text{ 上连续且 } \lim_{k \to \infty} Q_{m_k}(\omega) = T\right\},
> > $$
> >
> > 则 $\mathbb{P}(A) = 1$。任取 $\omega \in A$，假设 $V := V_0^T(W(\omega)) < \infty$。对任意 $k$，有
> >
> > $$
> > \begin{aligned}
> > Q_{m_k}(\omega)
> > &= \sum_{i=0}^{n_{m_k} - 1} \left(\Delta W_i^{(m_k)}(\omega)\right)^2 \\
> > &\le \left(\max_i \left|\Delta W_i^{(m_k)}(\omega)\right|\right) \sum_{i=0}^{n_{m_k} - 1} \left|\Delta W_i^{(m_k)}(\omega)\right| \\
> > &\le V \max_i \left|\Delta W_i^{(m_k)}(\omega)\right|.
> > \end{aligned}
> > $$
> >
> > 因 $W(\omega)$ 在紧区间 $[0, T]$ 上连续从而一致连续，当 $h_{m_k} \to 0$ 时 $\max_i \left|\Delta W_i^{(m_k)}(\omega)\right| \to 0$，于是 $\lim_{k \to \infty} Q_{m_k}(\omega) = 0$。这与 $\omega \in A$ 满足 $\lim_{k \to \infty} Q_{m_k}(\omega) = T > 0$ 矛盾。因此对一切 $\omega \in A$ 均有 $V_0^T(W(\omega)) = \infty$，即 $V_0^T(W) = \infty$ 几乎处处成立。

注意区分**有界函数**、**连续函数**与**有界变差函数**：

| 对象 | 性质刻画 |
| --- | --- |
| 有界函数 | $\sup_{0 \le t \le T} |f(t)| < \infty$，函数值本身不趋于无穷 |
| 连续函数 | 轨道无跳跃 |
| 有界变差函数 | $V_0^T(f) < \infty$，区间内累积波动总量有限 |
| 布朗运动轨道 | 在 $[0, T]$ 上几乎处处连续且有界（$\sup_{0 \le t \le T} |W_t| < \infty$ a.s.），但几乎处处无界变差 |

在经典 [[math/measure-theory/s-integral|Stieltjes 积分]]理论中，若被积函数 $X$ 连续且积分器 $f$ 具有有界变差，则黎曼–斯蒂尔杰斯积分 $\int_0^T X_t\,\mathrm{d}f(t)$ 可逐路径定义为分割和 $\sum_i X_{\xi_i}\bigl(f(t_{i+1}) - f(t_i)\bigr)$ 在网径趋于零时的极限。由于 $W$ 几乎处处无界变差，这一逐路径构造不再适用，因而必须借助布朗运动的概率结构与二次变差，在 $L^2(\Omega)$ 意义下建立伊藤积分。

## 简单可预测过程与伊藤等距

> [!definition] 简单可预测过程及其伊藤积分
> 给定分割 $0 = t_0 < t_1 < \cdots < t_n = T$，若随机过程 $X = (X_t)_{t \in (0, T]}$ 具有分段常数形式
>
> $$
> X_t = \sum_{i=0}^{n-1} \xi_i\,\mathbf{1}_{(t_i, t_{i+1}]}(t),
> $$
>
> 其中每个 $\xi_i$ 是 $\mathcal{F}_{t_i}$-可测随机变量且满足 $\mathbb{E}[\xi_i^2] < \infty$，则称 $X$ 为**简单可预测过程**。记全体简单可预测过程构成的空间为 $\mathcal{E}$。
>
> 对 $X \in \mathcal{E}$，定义其伊藤积分为有限和
>
> $$
> I_T(X) := \int_0^T X_t\,\mathrm{d}W_t := \sum_{i=0}^{n-1} \xi_i \Delta W_i.
> $$

条件 $\xi_i \in \mathcal{F}_{t_i}$ 刻画了非预见性：区间 $(t_i, t_{i+1}]$ 上的系数在左端点 $t_i$ 已经确定，不依赖随后实现的增量 $\Delta W_i$。对任意两个简单过程取分割的公共加细，可见 $\mathcal{E}$ 是线性空间，且 $I_T$ 在 $\mathcal{E}$ 上线性并与分割的加细无关。

> [!proposition] 简单可预测过程的伊藤等距与零均值
> 对任意简单可预测过程 $X, Y \in \mathcal{E}$，有
>
> $$
> \mathbb{E}[I_T(X)] = 0,
> \qquad
> \mathbb{E}\!\left[I_T(X)^2\right] = \mathbb{E}\!\left[\int_0^T X_t^2\,\mathrm{d}t\right],
> $$
>
> 以及范数恒等式
>
> $$
> \mathbb{E}\!\left[\left|I_T(X) - I_T(Y)\right|^2\right]
> = \mathbb{E}\!\left[\int_0^T \left|X_t - Y_t\right|^2 \mathrm{d}t\right].
> $$
>
> > [!note]- 证明
> > 记 $Y_i := \xi_i \Delta W_i$，则 $I_T(X) = \sum_{i=0}^{n-1} Y_i$。因 $\xi_i$ 对 $\mathcal{F}_{t_i}$ 可测且 $\Delta W_i$ 独立于 $\mathcal{F}_{t_i}$，有 $\mathbb{E}[Y_i^2] = \mathbb{E}[\xi_i^2]\Delta t_i < \infty$，故每个 $Y_i \in L^2(\Omega) \subset L^1(\Omega)$。
> >
> > **零均值：** 由 $\xi_i$ 对 $\mathcal{F}_{t_i}$ 可测以及 $\mathbb{E}[\Delta W_i \mid \mathcal{F}_{t_i}] = 0$，
> >
> > $$
> > \mathbb{E}[Y_i]
> > = \mathbb{E}\!\left[\mathbb{E}[\xi_i \Delta W_i \mid \mathcal{F}_{t_i}]\right]
> > = \mathbb{E}\!\left[\xi_i\,\mathbb{E}[\Delta W_i \mid \mathcal{F}_{t_i}]\right]
> > = 0,
> > $$
> >
> > 求和即得 $\mathbb{E}[I_T(X)] = 0$。
> >
> > **展开平方：**
> >
> > $$
> > \mathbb{E}\!\left[I_T(X)^2\right]
> > = \sum_{i=0}^{n-1} \mathbb{E}[Y_i^2] + \sum_{i \ne j} \mathbb{E}[Y_i Y_j].
> > $$
> >
> > **交叉项：** 取 $i < j$（$i > j$ 同理）。此时 $Y_i$ 与 $\xi_j$ 均对 $\mathcal{F}_{t_j}$ 可测，且 $\mathbb{E}[\Delta W_j \mid \mathcal{F}_{t_j}] = 0$，故 $\mathbb{E}[Y_j \mid \mathcal{F}_{t_j}] = \xi_j\,\mathbb{E}[\Delta W_j \mid \mathcal{F}_{t_j}] = 0$。于是
> >
> > $$
> > \mathbb{E}[Y_i Y_j]
> > = \mathbb{E}\!\left[\mathbb{E}[Y_i Y_j \mid \mathcal{F}_{t_j}]\right]
> > = \mathbb{E}\!\left[Y_i\,\mathbb{E}[Y_j \mid \mathcal{F}_{t_j}]\right]
> > = 0.
> > $$
> >
> > 这里利用条件期望得到 $Y_i$ 与 $Y_j$ 的二阶正交性，并不要求二者独立。
> >
> > **对角项：** 由 $\mathbb{E}[(\Delta W_i)^2 \mid \mathcal{F}_{t_i}] = \Delta t_i$ 与 $\xi_i$ 对 $\mathcal{F}_{t_i}$ 可测，
> >
> > $$
> > \mathbb{E}[Y_i^2]
> > = \mathbb{E}\!\left[\mathbb{E}\!\left[\xi_i^2 (\Delta W_i)^2 \;\middle|\; \mathcal{F}_{t_i}\right]\right]
> > = \mathbb{E}\!\left[\xi_i^2 \Delta t_i\right].
> > $$
> >
> > 对 $i$ 求和得
> >
> > $$
> > \mathbb{E}\!\left[I_T(X)^2\right]
> > = \sum_{i=0}^{n-1} \mathbb{E}[\xi_i^2]\Delta t_i
> > = \mathbb{E}\!\left[\int_0^T X_t^2\,\mathrm{d}t\right].
> > $$
> >
> > **范数恒等式：** 对 $X, Y \in \mathcal{E}$ 取公共加细分割，使 $X - Y \in \mathcal{E}$ 且 $I_T(X) - I_T(Y) = I_T(X - Y)$，将等距应用于 $X - Y$ 即得结论。

## 推广到一般可预测过程

记平方可积可预测过程空间为

$$
\mathcal{L}^2_{\mathrm{pred}}([0, T])
:= \left\{
X \text{ 为 }\mathbb{F}\text{-可预测过程}
\;\middle|\;
\mathbb{E}\!\left[\int_0^T X_t^2\,\mathrm{d}t\right] < \infty
\right\},
$$

其范数为 $\|X\|_{L^2(\mathbb{P}\times\mathrm{d}t)} := \left(\mathbb{E}\!\left[\int_0^T X_t^2\,\mathrm{d}t\right]\right)^{1/2}$。简单可预测过程空间 $\mathcal{E}$ 在 $\mathcal{L}^2_{\mathrm{pred}}([0, T])$ 中关于该范数稠密，因此可按线性等距算子的标准延拓方式定义一般伊藤积分：

```mermaid
---
config:
  layout: elk
  elk:
    lineHops: true
  flowchart:
    curve: stepAfter
---
flowchart LR
    D["稠密：取简单过程列逼近 X"] --> C["柯西：伊藤等距保持柯西性"]
    C --> L["完备：L²(Ω) 完备性给出极限"]
    L --> U["唯一：极限与逼近列选取无关"]
```

> [!definition] 一般可预测过程的伊藤积分
> 设 $X \in \mathcal{L}^2_{\mathrm{pred}}([0, T])$，取简单可预测过程列 $\{X^{(m)}\} \subset \mathcal{E}$ 满足 $X^{(m)} \to X$ 于 $L^2(\mathbb{P} \times \mathrm{d}t)$。定义 $X$ 的伊藤积分为 $L^2(\Omega)$ 极限
>
> $$
> I_T(X) := \int_0^T X_t\,\mathrm{d}W_t
> := \lim_{m \to \infty} \int_0^T X_t^{(m)}\,\mathrm{d}W_t
> \qquad \text{in } L^2(\Omega).
> $$
>
> > [!note]- 证明
> > 验证极限存在且与逼近列选取无关。
> >
> > **存在性：** $\{X^{(m)}\}$ 在 $L^2(\mathbb{P}\times\mathrm{d}t)$ 中收敛，故为柯西列。由简单过程上的伊藤等距，
> >
> > $$
> > \mathbb{E}\!\left[\left|I_T(X^{(m)}) - I_T(X^{(n)})\right|^2\right]
> > = \mathbb{E}\!\left[\int_0^T \left|X_t^{(m)} - X_t^{(n)}\right|^2 \mathrm{d}t\right]
> > \longrightarrow 0
> > \qquad (m, n \to \infty),
> > $$
> >
> > 因此 $\{I_T(X^{(m)})\}$ 是 $L^2(\Omega)$ 中的柯西列。由 $L^2(\Omega)$ 的完备性，存在极限 $I \in L^2(\Omega)$。
> >
> > **唯一性：** 若另有简单可预测过程列 $\{\tilde{X}^{(m)}\} \subset \mathcal{E}$ 同样满足 $\tilde{X}^{(m)} \to X$ 于 $L^2(\mathbb{P}\times\mathrm{d}t)$，则
> >
> > $$
> > \mathbb{E}\!\left[\left|I_T(X^{(m)}) - I_T(\tilde{X}^{(m)})\right|^2\right]
> > = \mathbb{E}\!\left[\int_0^T \left|X_t^{(m)} - \tilde{X}_t^{(m)}\right|^2 \mathrm{d}t\right]
> > \longrightarrow 0
> > \qquad (m \to \infty),
> > $$
> >
> > 故两列积分在 $L^2(\Omega)$ 中具有同一极限（在 $\mathbb{P}$-a.s. 意义下唯一）。

此处的收敛是 $L^2(\Omega)$ 均方收敛，并不保证黎曼和沿每条样本轨道逐路径收敛。

> [!property] 伊藤积分的基本性质
> 设 $X, Y \in \mathcal{L}^2_{\mathrm{pred}}([0, T])$，$a, b \in \mathbb{R}$。
>
> 1. **线性性：**
>
>    $$
>    \int_0^T (a X_t + b Y_t)\,\mathrm{d}W_t
>    = a\int_0^T X_t\,\mathrm{d}W_t + b\int_0^T Y_t\,\mathrm{d}W_t.
>    $$
>
> 2. **零均值：**
>
>    $$
>    \mathbb{E}\!\left[\int_0^T X_t\,\mathrm{d}W_t\right] = 0.
>    $$
>
> 3. **伊藤等距：**
>
>    $$
>    \mathbb{E}\!\left[\left(\int_0^T X_t\,\mathrm{d}W_t\right)^2\right]
>    = \mathbb{E}\!\left[\int_0^T X_t^2\,\mathrm{d}t\right].
>    $$
>
> 4. **鞅性质：** 记 $M_t := \int_0^t X_u\,\mathrm{d}W_u := \int_0^T X_u\mathbf{1}_{(0, t]}(u)\,\mathrm{d}W_u$（$t \in [0, T]$），则 $(M_t)_{t \in [0, T]}$ 为 $\mathbb{F}$-鞅，即对任意 $0 \le s \le t \le T$，
>
>    $$
>    \mathbb{E}[M_t \mid \mathcal{F}_s] = M_s \qquad \mathbb{P}\text{-a.s.}
>    $$
>
> 5. **确定性被积函数的高斯性：** 若 $X_t = f(t)$ 为确定性可测函数且 $\int_0^T f(t)^2\,\mathrm{d}t < \infty$，则
>
>    $$
>    \int_0^T f(t)\,\mathrm{d}W_t \sim \mathcal{N}\!\left(0, \int_0^T f(t)^2\,\mathrm{d}t\right).
>    $$
>
>    一般随机被积过程的伊藤积分不必然服从高斯分布。
>
> > [!note]- 证明
> > 取简单可预测逼近列 $X^{(m)} \to X$、$Y^{(m)} \to Y$ 于 $L^2(\mathbb{P}\times\mathrm{d}t)$。
> >
> > **1. 线性性：** $aX^{(m)} + bY^{(m)} \to aX + bY$ 于 $L^2(\mathbb{P}\times\mathrm{d}t)$，且简单过程上 $I_T(aX^{(m)} + bY^{(m)}) = aI_T(X^{(m)}) + bI_T(Y^{(m)})$，在 $L^2(\Omega)$ 中取极限即得。
> >
> > **2--3. 零均值与等距：** $L^2(\Omega)$ 收敛蕴含 $L^1(\Omega)$ 收敛及二阶矩收敛，故
> >
> > $$
> > \mathbb{E}[I_T(X)] = \lim_{m \to \infty} \mathbb{E}[I_T(X^{(m)})] = 0,
> > $$
> >
> > $$
> > \mathbb{E}\!\left[I_T(X)^2\right]
> > = \lim_{m \to \infty} \mathbb{E}\!\left[I_T(X^{(m)})^2\right]
> > = \lim_{m \to \infty} \mathbb{E}\!\left[\int_0^T \left(X_t^{(m)}\right)^2 \mathrm{d}t\right]
> > = \mathbb{E}\!\left[\int_0^T X_t^2\,\mathrm{d}t\right].
> > $$
> >
> > **4. 鞅性质：** 先设 $X \in \mathcal{E}$，将 $s, t$ 加入分割点，则 $M_s$ 对 $\mathcal{F}_s$ 可测，且 $M_t - M_s = \sum_{s \le t_i < t} \xi_i \Delta W_i$。因 $t_i \ge s$，由条件期望的塔性质有
> >
> > $$
> > \mathbb{E}[\xi_i \Delta W_i \mid \mathcal{F}_s]
> > = \mathbb{E}\!\left[\mathbb{E}[\xi_i \Delta W_i \mid \mathcal{F}_{t_i}] \;\middle|\; \mathcal{F}_s\right]
> > = \mathbb{E}\!\left[\xi_i\,\mathbb{E}[\Delta W_i \mid \mathcal{F}_{t_i}] \;\middle|\; \mathcal{F}_s\right]
> > = 0,
> > $$
> >
> > 从而 $\mathbb{E}[M_t \mid \mathcal{F}_s] = M_s$。对一般 $X \in \mathcal{L}^2_{\mathrm{pred}}([0, T])$，对应的 $M_t^{(m)} \to M_t$、$M_s^{(m)} \to M_s$ 于 $L^2(\Omega)$；条件期望 $\mathbb{E}[\cdot \mid \mathcal{F}_s]$ 是 $L^2(\Omega)$ 上的连续正交投影，两边取 $L^2(\Omega)$ 极限即得 $\mathbb{E}[M_t \mid \mathcal{F}_s] = M_s$。
> >
> > **5. 确定性被积函数的高斯性：** 取确定性阶梯函数列 $f^{(m)} \to f$ 于 $L^2([0, T])$。对每个 $m$，$I_T(f^{(m)}) = \sum_i c_i^{(m)} \Delta W_i$ 是独立零均值高斯随机变量的有限线性组合，服从 $\mathcal{N}\!\left(0, \int_0^T (f^{(m)}(t))^2\,\mathrm{d}t\right)$。因 $I_T(f^{(m)}) \to I_T(f)$ 于 $L^2(\Omega)$，其特征函数逐点收敛到 $\exp\!\left(-\frac{1}{2}u^2\int_0^T f(t)^2\,\mathrm{d}t\right)$，故 $I_T(f) \sim \mathcal{N}\!\left(0, \int_0^T f(t)^2\,\mathrm{d}t\right)$。

## 取点方式与 $\int_0^T W_t\,\mathrm{d}W_t$

对光滑函数 $f \in C^1([0, T])$，当网径 $h \to 0$ 时，右端点和与左端点和之差满足

$$
\left|\sum_{i=0}^{n-1} f(t_{i+1})\Delta t_i - \sum_{i=0}^{n-1} f(t_i)\Delta t_i\right|
\le \|f'\|_\infty \sum_{i=0}^{n-1} (\Delta t_i)^2
\le \|f'\|_\infty hT \longrightarrow 0.
$$

时间的二次变差为零，因此黎曼积分的极限不依赖区间内的取点位置。布朗运动则不同：取 $X_t = W_t$，右端点和与左端点和之差恰为

$$
\sum_{i=0}^{n-1} W_{t_{i+1}} \Delta W_i - \sum_{i=0}^{n-1} W_{t_i} \Delta W_i
= \sum_{i=0}^{n-1} (\Delta W_i)^2
\xrightarrow{L^2} T \neq 0.
$$

二次变差不消失，导致取点方式本身成为随机积分定义的一部分。

> [!proposition] $\int_0^T W_t\,\mathrm{d}W_t$ 的计算
> 设 $W$ 为一维标准布朗运动（$W_0 = 0$），则
>
> $$
> \int_0^T W_t\,\mathrm{d}W_t = \frac{1}{2}\left(W_T^2 - T\right) \qquad \mathbb{P}\text{-a.s.}
> $$
>
> > [!note]- 证明
> > 取网径 $h_n \to 0$ 的分割列 $\pi_n: 0 = t_0 < t_1 < \cdots < t_n = T$，构造左端点简单可预测过程 $X_t^{(n)} := \sum_{i=0}^{n-1} W_{t_i}\mathbf{1}_{(t_i, t_{i+1}]}(t)$。
> >
> > **第一步：验证 $X^{(n)} \to W$ 于 $L^2(\mathbb{P}\times\mathrm{d}t)$。**
> >
> > $$
> > \begin{aligned}
> > \mathbb{E}\!\left[\int_0^T \left|W_t - X_t^{(n)}\right|^2 \mathrm{d}t\right]
> > &= \sum_{i=0}^{n-1} \int_{t_i}^{t_{i+1}} \mathbb{E}\!\left[(W_t - W_{t_i})^2\right] \mathrm{d}t \\
> > &= \sum_{i=0}^{n-1} \int_{t_i}^{t_{i+1}} (t - t_i)\,\mathrm{d}t \\
> > &= \frac{1}{2} \sum_{i=0}^{n-1} (\Delta t_i)^2
> > \le \frac{1}{2} h_n T \longrightarrow 0.
> > \end{aligned}
> > $$
> >
> > 由一般伊藤积分的定义，左端点和 $L_n := I_T(X^{(n)}) = \sum_{i=0}^{n-1} W_{t_i}\Delta W_i$ 在 $L^2(\Omega)$ 中收敛到 $\int_0^T W_t\,\mathrm{d}W_t$。
> >
> > **第二步：求和取极限。** 对每个子区间利用代数恒等式
> >
> > $$
> > W_{t_{i+1}}^2 - W_{t_i}^2 = 2 W_{t_i}\Delta W_i + (\Delta W_i)^2.
> > $$
> >
> > 由 $W_0 = 0$，对 $i = 0, \dots, n - 1$ 求和得
> >
> > $$
> > W_T^2 = 2 L_n + \sum_{i=0}^{n-1} (\Delta W_i)^2
> > \implies
> > L_n = \frac{1}{2}W_T^2 - \frac{1}{2}\sum_{i=0}^{n-1} (\Delta W_i)^2.
> > $$
> >
> > 令 $h_n \to 0$ 并结合 $\sum_{i=0}^{n-1} (\Delta W_i)^2 \xrightarrow{L^2} T$，即得
> >
> > $$
> > \int_0^T W_t\,\mathrm{d}W_t = \frac{1}{2}\left(W_T^2 - T\right) \qquad \text{in } L^2(\Omega).
> > $$

写成微分形式即 $\mathrm{d}(W_t^2) = 2 W_t\,\mathrm{d}W_t + \mathrm{d}t$，多出的 $\mathrm{d}t$ 项正是二次变差的贡献；同时 $\mathbb{E}\!\left[\frac{1}{2}(W_T^2 - T)\right] = 0$，与零均值性质一致。

对 $X_t = W_t$，除左端点和 $L_n$ 外，还可考察中点和与右端点和：

$$
\begin{aligned}
L_n &:= \sum_{i=0}^{n-1} W_{t_i}\Delta W_i \xrightarrow{L^2} \frac{1}{2}\left(W_T^2 - T\right), \\
M_n &:= \sum_{i=0}^{n-1} \frac{W_{t_i} + W_{t_{i+1}}}{2}\Delta W_i = L_n + \frac{1}{2}\sum_{i=0}^{n-1} (\Delta W_i)^2 \xrightarrow{L^2} \frac{1}{2}W_T^2, \\
R_n &:= \sum_{i=0}^{n-1} W_{t_{i+1}}\Delta W_i = L_n + \sum_{i=0}^{n-1} (\Delta W_i)^2 \xrightarrow{L^2} \frac{1}{2}\left(W_T^2 + T\right).
\end{aligned}
$$

三者分别对应三种随机积分约定：

| 取点方式 | 积分名称 | $X_t = W_t$ 时的极限 | 相对伊藤积分的修正项 |
| --- | --- | --- | --- |
| 左端点 $X_{t_i}$ | 伊藤积分（Itô integral） | $\frac{1}{2}(W_T^2 - T)$ | $0$ |
| 中点 $\frac{1}{2}(X_{t_i} + X_{t_{i+1}})$ | 斯特拉托诺维奇积分（Stratonovich integral） | $\frac{1}{2}W_T^2$ | $\frac{1}{2}[X, W]_T$ |
| 右端点 $X_{t_{i+1}}$ | 反向伊藤积分（Backward Itô integral） | $\frac{1}{2}(W_T^2 + T)$ | $[X, W]_T$ |

> [!proposition] 三类随机积分与二次协变差的关系
> 设 $X_t$ 与 $W_t$ 为连续半鞅，记 $[X, W]_T$ 为二者的二次协变差。在相应积分极限存在时，中点积分 $\int_0^T X_t \circ \mathrm{d}W_t$ 与右端点积分 $\int_0^T X_t\,\mathrm{d}^- W_t$ 满足
>
> $$
> \int_0^T X_t \circ \mathrm{d}W_t = \int_0^T X_t\,\mathrm{d}W_t + \frac{1}{2}[X, W]_T,
> \qquad
> \int_0^T X_t\,\mathrm{d}^- W_t = \int_0^T X_t\,\mathrm{d}W_t + [X, W]_T.
> $$

右端点取值 $X_{t_{i+1}}$ 包含区间 $[t_i, t_{i+1}]$ 内的未来信息，不属于正向滤过 $\mathbb{F}$ 下的可预测过程，因此右端点积分不再满足正向意义下的零均值与鞅性质；其严格构造通常需引入反向滤过。左端点约定在保持非预见性的同时，给出零均值、鞅性质与伊藤等距。

## 附录：实分析与测度论引理

本附录补齐前文总变差证明中 `content/math` 尚未收录的 6 条引理，其余步骤直接复用 `content/math` 已有结论。

> [!lemma] A1：$C^1$ 函数的微积分基本定理
> 设 $f \in C^1([a, b])$，则
>
> $$
> f(b) - f(a) = \int_a^b f'(t)\,\mathrm{d}t.
> $$
>
> > [!note]- 证明
> > 对 $[a, b]$ 的任意分割 $\pi: a = t_0 < t_1 < \cdots < t_n = b$，由 [[math/analysis/mean-value-theorem]]（Lagrange 中值定理），每个子区间 $(t_i, t_{i+1})$ 内存在 $\xi_i$ 使得 $f(t_{i+1}) - f(t_i) = f'(\xi_i)\Delta t_i$。记 $m_i := \inf_{t \in (t_i, t_{i+1}]} f'(t)$、$M_i := \sup_{t \in (t_i, t_{i+1}]} f'(t)$，则
> >
> > $$
> > m_i \Delta t_i \le f(t_{i+1}) - f(t_i) \le M_i \Delta t_i.
> > $$
> >
> > 对 $i = 0, \dots, n - 1$ 求和，对照 [[math/measure-theory/s-integral]] 中的 Riemann 上下和 $l(f', x, \pi), u(f', x, \pi)$，有
> >
> > $$
> > l(f', x, \pi) \le f(b) - f(a) \le u(f', x, \pi).
> > $$
> >
> > 对 $\pi$ 分别取上确界与下确界得
> >
> > $$
> > \underline{\int_a^b} f'(t)\,\mathrm{d}t \le f(b) - f(a) \le \overline{\int_a^b} f'(t)\,\mathrm{d}t.
> > $$
> >
> > 因 $f'$ 在 $[a, b]$ 上连续，由 [[math/measure-theory/s-integral]]（性质 6 取 $F(x) = x$ 及性质 11），$f'$ 在 $(a, b]$ 上 R 可积且其 R 积分等于 L 积分，故上下积分同为 $\int_a^b f'(t)\,\mathrm{d}t$，从而 $f(b) - f(a) = \int_a^b f'(t)\,\mathrm{d}t$。

> [!lemma] A2：阶梯函数在 $L^1([0, T])$ 中的稠密性
> 设 $g \in L^1([0, T], \lambda)$，则对任意 $\varepsilon > 0$，存在 $[0, T]$ 的分割 $\pi: 0 = t_0 < t_1 < \cdots < t_n = T$ 及常数 $c_0, \dots, c_{n-1} \in \mathbb{R}$，使得阶梯函数 $\varphi(t) := \sum_{i=0}^{n-1} c_i \mathbf{1}_{(t_i, t_{i+1}]}(t)$ 满足
>
> $$
> \int_0^T |g(t) - \varphi(t)|\,\mathrm{d}t < \varepsilon.
> $$
>
> > [!note]- 证明
> > **第一步：归约到非负简单可测函数。** 由 [[math/measure-theory/measurable-function]]（性质 6）与 [[math/measure-theory/l-integral]]，分解 $g = g^+ - g^-$，其中 $g^+, g^- \in L^1([0, T])$ 非负。由三角不等式，只需对非负 $g \in L^1([0, T])$ 证明。由 [[math/measure-theory/measurable-function]]（性质 10），存在非负简单可测函数列 $\{s_k\} \subset S^+([0, T], \mathcal{B}([0, T]))$ 使得 $0 \le s_k \uparrow g$。因 $|g - s_k| \le g \in L^1([0, T])$，由 [[math/measure-theory/integral-convergence-theorems]]（控制收敛定理 3.3.1）得 $\int_0^T |g - s_k|\,\mathrm{d}\lambda \to 0$。取 $k$ 使 $\int_0^T |g - s_k|\,\mathrm{d}\lambda < \varepsilon / 2$，将 $s_k$ 去掉零系数项（若 $s_k \equiv 0$ 则直接取 $\varphi \equiv 0$）写作 $s_k = \sum_{j=1}^m a_j \mathbf{1}_{A_j}$，其中 $a_j > 0$ 且可令 $A_j \subseteq (0, T]$（因单点 $\{0\}$ 零测）。
> >
> > **第二步：用有限个区间并逼近单个可测集。** 对任意可测集 $A \subseteq (0, T]$ 与 $\eta > 0$，由 [[math/measure-theory/l-measure]]、[[math/measure-theory/l-s-measure]] 与 [[math/measure-theory/measure]]（半环测度诱导的外测度），$\lambda$ 是半环 $\mathcal{E} = \{(a, b] \subseteq (0, T]\}$ 上测度的扩张，故存在可数个区间 $I_r = (a_r, b_r] \in \mathcal{E}$ 覆盖 $A$ 使得
> >
> > $$
> > \sum_{r=1}^{\infty} \lambda(I_r) < \lambda(A) + \frac{\eta}{2}.
> > $$
> >
> > 由级数收敛，取 $N$ 使 $\sum_{r=N+1}^{\infty} \lambda(I_r) < \frac{\eta}{2}$，并令 $E := \bigcup_{r=1}^N I_r$。因 $A \setminus E \subseteq \bigcup_{r=N+1}^{\infty} I_r$ 且 $E \setminus A \subseteq \left(\bigcup_{r=1}^{\infty} I_r\right) \setminus A$，由测度的单调性与可列次可加性（[[math/measure-theory/measure]]），
> >
> > $$
> > \begin{aligned}
> > \int_0^T |\mathbf{1}_A - \mathbf{1}_E|\,\mathrm{d}\lambda
> > &= \lambda(A \setminus E) + \lambda(E \setminus A) \\
> > &\le \sum_{r=N+1}^{\infty} \lambda(I_r) + \left(\sum_{r=1}^{\infty} \lambda(I_r) - \lambda(A)\right)
> > < \frac{\eta}{2} + \frac{\eta}{2} = \eta.
> > \end{aligned}
> > $$
> >
> > 将 $I_1, \dots, I_N$ 的全部端点排序，即把 $E$ 拆成有限个两两不交的左开右闭区间之并，故 $\mathbf{1}_E$ 是阶梯函数。
> >
> > **第三步：合成阶梯逼近。** 对 $s_k = \sum_{j=1}^m a_j \mathbf{1}_{A_j}$ 的每一项取 $\eta_j = \frac{\varepsilon}{2m a_j}$，由第二步得有限区间并 $E_j$，令 $\varphi := \sum_{j=1}^m a_j \mathbf{1}_{E_j}$。将所有 $E_j$ 的端点合并排序，即得 $[0, T]$ 的分割 $\pi$ 使 $\varphi$ 在各 $(t_i, t_{i+1}]$ 上为常数，且
> >
> > $$
> > \int_0^T |g - \varphi|\,\mathrm{d}\lambda
> > \le \int_0^T |g - s_k|\,\mathrm{d}\lambda + \sum_{j=1}^m a_j \int_0^T |\mathbf{1}_{A_j} - \mathbf{1}_{E_j}|\,\mathrm{d}\lambda
> > < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon.
> > $$

> [!lemma] A3：绝对连续函数的积分表示
> 设 $f:[0, T] \to \mathbb{R}$ 绝对连续，则 $V_0^T(f) < \infty$，且存在 $g \in L^1([0, T], \lambda)$，使得对任意 $0 \le a \le b \le T$ 有
>
> $$
> f(b) - f(a) = \int_a^b g(t)\,\mathrm{d}t.
> $$
>
> > [!note]- 证明
> > **第一步：总变差的区间可加性与有限性。** 先证对任意 $0 \le a < b \le T$ 有 $V_0^b(f) = V_0^a(f) + V_a^b(f)$：任取 $[0, a]$ 的分割 $\pi_1$ 与 $[a, b]$ 的分割 $\pi_2$，合并得 $[0, b]$ 的分割 $\pi$，有 $V_{\pi_1}(f) + V_{\pi_2}(f) = V_\pi(f) \le V_0^b(f)$，分别取上确界得 $V_0^a(f) + V_a^b(f) \le V_0^b(f)$；反之对 $[0, b]$ 的任意分割 $\pi$，加入分点 $a$ 得加细 $\pi'$，由三角不等式有 $V_\pi(f) \le V_{\pi'}(f) \le V_0^a(f) + V_a^b(f)$，取上确界即得等式。
> >
> > 再证 $V_0^T(f) < \infty$：在绝对连续定义中取 $\varepsilon = 1$ 得对应 $\delta > 0$。取正整数 $N$ 使 $T / N < \delta$，记等分点 $s_r := rT/N$（$r = 0, \dots, N$）。对 $[0, T]$ 的任意分割 $\pi$，加入所有 $s_r$ 得加细 $\pi'$。在每个 $[s_{r-1}, s_r]$ 上，$\pi'$ 诱导的有限不交子区间总长为 $T/N < \delta$，故该段变差和 $< 1$。对 $r = 1, \dots, N$ 求和得 $V_\pi(f) \le V_{\pi'}(f) < N$，取上确界得 $V_0^T(f) \le N < \infty$。
> >
> > **第二步：分解为两个连续单调不减函数之差。** 令 $v(x) := V_0^x(f)$（$x \in [0, T]$，约定 $v(0) = 0$），$f_1(x) := v(x)$，$f_2(x) := v(x) - f(x)$，则 $f = f_1 - f_2$。对任意 $0 \le a \le b \le T$，由区间可加性，
> >
> > $$
> > f_1(b) - f_1(a) = V_a^b(f) \ge |f(b) - f(a)| \ge 0,
> > $$
> >
> > $$
> > 0 \le f_2(b) - f_2(a) = V_a^b(f) - \bigl(f(b) - f(a)\bigr) \le 2 V_a^b(f) = 2\bigl(f_1(b) - f_1(a)\bigr),
> > $$
> >
> > 故 $f_1, f_2$ 均单调不减。验证 $f_1$ 绝对连续：任给 $\varepsilon > 0$，取 $f$ 绝对连续定义中对应的 $\delta > 0$。对 $[0, T]$ 中任意有限个两两不交子区间 $\{(a_k, b_k)\}_{k=1}^m$ 满足 $\sum_{k=1}^m (b_k - a_k) < \delta$，在每个 $[a_k, b_k]$ 上任取分割 $\pi_k$，所有 $\pi_k$ 的子区间合起来仍是两两不交的有限子区间族且总长 $< \delta$，故 $\sum_{k=1}^m V_{\pi_k}(f) < \varepsilon$。对各 $\pi_k$ 分别取上确界得
> >
> > $$
> > \sum_{k=1}^m \bigl(f_1(b_k) - f_1(a_k)\bigr) = \sum_{k=1}^m V_{a_k}^{b_k}(f) \le \varepsilon.
> > $$
> >
> > 故 $f_1$（以及由 $0 \le f_2(b) - f_2(a) \le 2(f_1(b) - f_1(a))$ 知的 $f_2$）均绝对连续；取 $m = 1$ 即知二者连续，特别地处处上连续。
> >
> > **第三步：诱导符号测度并应用 Radon–Nikodým 定理。** 将 $f_1, f_2$ 在 $[0, T]$ 外常值延拓（$x < 0$ 取端点 $0$ 处的值，$x > T$ 取端点 $T$ 处的值），即得 $\mathbb{R}$ 上的 L-S 函数。由 [[math/measure-theory/l-s-measure]]（性质 4），$f_1, f_2$ 在 $((0, T], \mathcal{B}((0, T]))$ 上诱导有限测度 $\mu_1, \mu_2$，满足 $\mu_j((a, b]) = f_j(b) - f_j(a)$（$0 \le a \le b \le T$）；在半环 $\mathcal{E} = \{(a, b] \subseteq (0, T]\}$ 上有 $\mu_2 \le 2\mu_1$，由外测度定义（[[math/measure-theory/measure]]）即知对一切 Borel 集均有 $\mu_2 \le 2\mu_1$。由 [[math/measure-theory/signed-measures]]（性质 3、12），$\nu_f := \mu_1 - \mu_2$ 为有限符号测度且 $\nu_f((a, b]) = f(b) - f(a)$。
> >
> > 下证 $\mu_1 \ll \lambda$：设 $A \in \mathcal{B}((0, T])$ 且 $\lambda(A) = 0$。任给 $\varepsilon > 0$，取第二步中 $f_1$ 对应的 $\delta > 0$。由 [[math/measure-theory/measure]]（半环诱导外测度），存在可数个区间 $I_r = (a_r, b_r] \subseteq (0, T]$ 覆盖 $A$ 使 $\sum_{r=1}^{\infty} (b_r - a_r) < \delta$。对任意 $N \ge 1$，将 $\bigcup_{r=1}^N I_r$ 按端点排序改写为有限不交并 $\biguplus_{j=1}^m (c_j, d_j]$，其总长 $\sum_{j=1}^m (d_j - c_j) = \lambda\!\left(\bigcup_{r=1}^N I_r\right) \le \sum_{r=1}^N (b_r - a_r) < \delta$，由 $f_1$ 的绝对连续性得
> >
> > $$
> > \mu_1\!\left(\bigcup_{r=1}^N I_r\right) = \sum_{j=1}^m \bigl(f_1(d_j) - f_1(c_j)\bigr) \le \varepsilon.
> > $$
> >
> > 由测度向上连续性（[[math/measure-theory/measure]] 可列可加测度性质 4），$\mu_1(A) \le \mu_1\!\left(\bigcup_{r=1}^{\infty} I_r\right) = \lim_{N \to \infty} \mu_1\!\left(\bigcup_{r=1}^N I_r\right) \le \varepsilon$。令 $\varepsilon \to 0^+$ 得 $\mu_1(A) = 0$，从而 $\mu_2(A) \le 2\mu_1(A) = 0$，故 $\nu_f(A) = 0$，即 $\nu_f \ll \lambda$。
> >
> > 因 $\lambda$ 与 $\nu_f$ 在 $((0, T], \mathcal{B}((0, T]))$ 上均有限，由 [[math/measure-theory/radon-nikodym-theorem]]（定理 8.21，Radon–Nikodým 定理）存在可测函数 $g$ 使 $\nu_f(A) = \int_A g\,\mathrm{d}\lambda$ 对一切 $A \in \mathcal{B}((0, T])$ 成立；再由 [[math/measure-theory/signed-measures]]（习题 8.6），$\int_0^T |g|\,\mathrm{d}\lambda = |\nu_f|((0, T]) < \infty$，故 $g \in L^1([0, T], \lambda)$。取 $A = (a, b]$（单点零测，见 [[math/measure-theory/s-integral]]）即得 $f(b) - f(a) = \int_a^b g(t)\,\mathrm{d}t$。

> [!lemma] A4：一维有限 Vitali 覆盖引理
> 设 $I_1, \dots, I_N \subset \mathbb{R}$ 为有限个有界开区间，则存在两两不交的子族 $J_1, \dots, J_m \subset \{I_1, \dots, I_N\}$，使得
>
> $$
> \bigcup_{j=1}^N I_j \subseteq \bigcup_{k=1}^m 3J_k,
> \qquad
> \lambda\!\left(\bigcup_{j=1}^N I_j\right) \le 3 \sum_{k=1}^m \lambda(J_k),
> $$
>
> 其中 $3J$ 表示与 $J$ 同心、长度为 $3\lambda(J)$ 的开区间。
>
> > [!note]- 证明
> > 记 $\mathcal{C}_1 := \{I_1, \dots, I_N\}$。第 $k$ 步从非空剩余族 $\mathcal{C}_k$ 中任选长度最大的区间记作 $J_k$，并移去 $\mathcal{C}_k$ 中所有与 $J_k$ 相交的区间得到 $\mathcal{C}_{k+1}$。因初始族有限，该过程在有限步 $m$ 内终止，且所选 $J_1, \dots, J_m$ 两两不交。
> >
> > 任取 $I_j$，设它在第 $k$ 步被移去，则 $I_j \cap J_k \ne \emptyset$ 且 $\lambda(I_j) \le \lambda(J_k)$。设 $J_k = (c - r, c + r)$（$r = \lambda(J_k) / 2$），取 $z \in I_j \cap J_k$，则对任意 $x \in I_j$，
> >
> > $$
> > |x - c| \le |x - z| + |z - c| < \lambda(I_j) + r \le 2r + r = 3r,
> > $$
> >
> > 故 $I_j \subseteq (c - 3r, c + 3r) = 3J_k$。于是 $\bigcup_{j=1}^N I_j \subseteq \bigcup_{k=1}^m 3J_k$，由测度的单调性与有限次可加性（[[math/measure-theory/measure]]）得 $\lambda\!\left(\bigcup_{j=1}^N I_j\right) \le \sum_{k=1}^m \lambda(3J_k) = 3\sum_{k=1}^m \lambda(J_k)$。

> [!lemma] A5：一维 Hardy–Littlewood 弱 $(1, 1)$ 极大不等式
> 设 $u \in L^1(\mathbb{R}, \lambda)$，定义极大函数
>
> $$
> (M u)(x) := \sup_{r > 0} \frac{1}{2r}\int_{x-r}^{x+r} |u(t)|\,\mathrm{d}t.
> $$
>
> 对任意 $\alpha > 0$，集合 $E_\alpha := \{x \in \mathbb{R} : (M u)(x) > \alpha\}$ 为开集，且
>
> $$
> \lambda(E_\alpha) \le \frac{3}{\alpha}\int_{\mathbb{R}} |u(t)|\,\mathrm{d}t.
> $$
>
> > [!note]- 证明
> > **第一步：证明 $E_\alpha$ 为开集。** 若 $x \in E_\alpha$，则存在 $r > 0$ 使 $\frac{1}{2r}\int_{x-r}^{x+r} |u(t)|\,\mathrm{d}t > \alpha$。取 $r' > r$ 足够接近 $r$ 仍满足 $\frac{1}{2r'}\int_{x-r}^{x+r} |u(t)|\,\mathrm{d}t > \alpha$。当 $|y - x| < r' - r$ 时，有 $(x - r, x + r) \subseteq (y - r', y + r')$，从而
> >
> > $$
> > (M u)(y) \ge \frac{1}{2r'}\int_{y-r'}^{y+r'} |u(t)|\,\mathrm{d}t \ge \frac{1}{2r'}\int_{x-r}^{x+r} |u(t)|\,\mathrm{d}t > \alpha,
> > $$
> >
> > 故 $(x - (r' - r), x + (r' - r)) \subseteq E_\alpha$，$E_\alpha$ 为开集。
> >
> > **第二步：紧子集上的估计。** 任取紧子集 $K \subseteq E_\alpha$。对每个 $x \in K$，存在开区间 $I_x = (x - r_x, x + r_x)$ 满足 $\int_{I_x} |u(t)|\,\mathrm{d}t > \alpha\lambda(I_x)$。由紧性取有限子覆盖 $I_{x_1}, \dots, I_{x_N}$，再由引理 A4 得两两不交子族 $J_1, \dots, J_m$ 满足 $K \subseteq \bigcup_{k=1}^m 3J_k$。结合 [[math/measure-theory/integral-convergence-theorems]]（性质 2：积分区域可加性），
> >
> > $$
> > \lambda(K)
> > \le 3\sum_{k=1}^m \lambda(J_k)
> > < \frac{3}{\alpha}\sum_{k=1}^m \int_{J_k} |u(t)|\,\mathrm{d}t
> > = \frac{3}{\alpha}\int_{\biguplus_{k=1}^m J_k} |u(t)|\,\mathrm{d}t
> > \le \frac{3}{\alpha}\int_{\mathbb{R}} |u(t)|\,\mathrm{d}t.
> > $$
> >
> > **第三步：逼近整个开集 $E_\alpha$。** 若 $E_\alpha = \emptyset$ 则结论平凡。否则由 $\mathbb{Q}$ 在 $\mathbb{R}$ 中稠密，将包含于 $E_\alpha$ 的全部有理端点有界开区间枚举为 $\{(p_j, q_j)\}_{j=1}^{\infty}$，有 $E_\alpha = \bigcup_{j=1}^{\infty} (p_j, q_j)$。定义紧集列
> >
> > $$
> > K_N := \bigcup_{j=1}^N \left[p_j + \frac{q_j - p_j}{2N + 2},\; q_j - \frac{q_j - p_j}{2N + 2}\right],
> > $$
> >
> > 则 $K_N \subseteq K_{N+1} \subseteq E_\alpha$ 且 $K_N \uparrow E_\alpha$。由测度向上连续性（[[math/measure-theory/measure]] 可列可加测度性质 4），
> >
> > $$
> > \lambda(E_\alpha) = \lim_{N \to \infty} \lambda(K_N) \le \frac{3}{\alpha}\int_{\mathbb{R}} |u(t)|\,\mathrm{d}t.
> > $$

> [!lemma] A6：一维 Lebesgue 微分定理
> 设 $g \in L^1([0, T], \lambda)$，令 $F(x) := \int_0^x g(t)\,\mathrm{d}t$（$x \in [0, T]$）。则对 $\lambda$-a.e. $x \in [0, T]$，$F$ 在 $x$ 可微且 $F'(x) = g(x)$。
>
> > [!note]- 证明
> > 将 $g$ 在 $[0, T]$ 外延拓为 $0$，视作 $L^1(\mathbb{R}, \lambda)$ 函数。由 [[math/measure-theory/l-integral]]（性质 7），$|g| < \infty$ a.e.，下文除去零测集 $\{|g| = \infty\}$ 讨论。对 $x \in (0, T)$ 定义
> >
> > $$
> > \Omega_g(x) := \limsup_{h \to 0,\, h \ne 0} \left|\frac{1}{h}\int_x^{x+h} g(t)\,\mathrm{d}t - g(x)\right|
> > $$
> >
> > （$h < 0$ 时约定 $\int_x^{x+h} := -\int_{x+h}^x$）。对充分小的 $|h|$ 有 $\frac{F(x+h) - F(x)}{h} = \frac{1}{h}\int_x^{x+h} g(t)\,\mathrm{d}t$，故 $F'(x) = g(x)$ 等价于 $\Omega_g(x) = 0$。
> >
> > 任取阶梯函数 $\varphi(t) = \sum_{i=0}^{n-1} c_i \mathbf{1}_{(t_i, t_{i+1}]}(t)$（在 $[0, T]$ 外取 $0$），记 $u := g - \varphi \in L^1(\mathbb{R}, \lambda)$。对每个 $x \in (0, T) \setminus \{t_0, \dots, t_n\}$，$\varphi$ 在 $x$ 的某邻域内恒为常数，故 $\Omega_\varphi(x) = 0$；又对任意 $h \ne 0$，由 [[math/measure-theory/l-integral]]（性质 2），
> >
> > $$
> > \left|\frac{1}{h}\int_x^{x+h} u(t)\,\mathrm{d}t\right|
> > \le \frac{1}{|h|}\int_{x-|h|}^{x+|h|} |u(t)|\,\mathrm{d}t
> > \le 2(M u)(x).
> > $$
> >
> > 因此对一切 $x \in (0, T) \setminus \{t_0, \dots, t_n\}$ 有 $\Omega_g(x) \le \Omega_\varphi(x) + \Omega_u(x) \le 2(M u)(x) + |u(x)|$。
> >
> > 任取 $\eta > 0$。集合 $\{x \in (0, T) : \Omega_g(x) > \eta\}$ 除去有限点集 $\{t_0, \dots, t_n\}$ 后，包含于 $\{2 M u > \eta / 2\} \cup \{|u| \ge \eta / 2\}$。使用外测度 $\lambda^*$（无需预先验证 $\Omega_g$ 的可测性），结合引理 A5 与 [[math/measure-theory/l-integral]] 中的 Markov 不等式 $\lambda(\{|u| \ge t\}) \le \frac{1}{t}\int |u|\,\mathrm{d}\lambda$，得
> >
> > $$
> > \begin{aligned}
> > \lambda^*\!\left(\{x \in (0, T) : \Omega_g(x) > \eta\}\right)
> > &\le \lambda\!\left(\{M u > \eta / 4\}\right) + \lambda\!\left(\{|u| \ge \eta / 2\}\right) \\
> > &\le \frac{12}{\eta}\int_0^T |g(t) - \varphi(t)|\,\mathrm{d}t + \frac{2}{\eta}\int_0^T |g(t) - \varphi(t)|\,\mathrm{d}t \\
> > &= \frac{14}{\eta}\int_0^T |g(t) - \varphi(t)|\,\mathrm{d}t.
> > \end{aligned}
> > $$
> >
> > 由引理 A2，右端可任意小，故对任意 $\eta > 0$ 均有 $\lambda^*(\{x \in (0, T) : \Omega_g(x) > \eta\}) = 0$。由外测度的可列次可加性（[[math/measure-theory/measure]]），
> >
> > $$
> > \lambda^*\!\left(\{x \in (0, T) : \Omega_g(x) > 0\}\right)
> > \le \sum_{k=1}^{\infty} \lambda^*\!\left(\{x \in (0, T) : \Omega_g(x) > 1/k\}\right) = 0.
> > $$
> >
> > 结合端点 $\{0, T\}$ 零测，即得对 $\lambda$-a.e. $x \in [0, T]$ 有 $\Omega_g(x) = 0$，即 $F$ 在 $x$ 可微且 $F'(x) = g(x)$。
