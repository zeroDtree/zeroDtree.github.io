---
title: 梯度反转层
tags:
  - 机器学习
date: 2026-12-23
---

梯度反转层（Gradient Reversal Layer, GRL）前向把输入原样传出，反向把上游梯度乘以 $-\lambda$。源标签 $d$ 标记样本来自哪一侧，任务标签为 $y$。训练目标是降低特征对 $d$ 的可辨识性，同时用任务损失 $L_y$ 保留对 $y$ 的判别能力。领域对抗网络（DANN）里源是数据域；各源观测通道不同时，源是模态编号。

## 1. 问题

设样本来自 $K$ 个源，$d\in\{1,\dots,K\}$。源 $k$ 的样本 $x_k$ 经编码器得到

$$
z_k=F_k(x_k).
$$

各源输入空间相同时可以共用同一个 $F$，每条样本仍单独得到一条特征。$G_y$ 从 $z_k$ 预测 $y$，$G_d$ 从 $z_k$ 预测 $d$。训练推动 $z_k$ 保留对 $y$ 的判别信息，并降低 $G_d$ 从 $z_k$ 读出 $d$ 的能力。

GRL 放在各 $F_k$ 与 $G_d$ 之间。$G_d$ 做 $K$ 分类，$L_d$ 是交叉熵。$G_d$ 减小 $L_d$；各 $F_k$ 收到反号梯度，因而增大 $L_d$。$L_y$ 按普通反向传播更新编码器和 $G_y$。图中前向与反向分两路画出。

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
    subgraph bwd["反向"]
        ldBwd["$$L_d$$"] --> dBwd["$$G_d$$"]
        dBwd -->|"$$\partial L_d/\partial\theta_d$$"| gdParam["更新 $$\theta_d$$"]
        dBwd -->|"$$\partial L_d/\partial z_k$$"| grlBwd["GRL $$\times(-\lambda)$$"]
        grlBwd -->|"$$-\lambda\,\partial L_d/\partial z_k$$"| featBwd["$$F_k$$"]
    end
    subgraph fwd["前向"]
        subgraph src1["源 $$1$$"]
            x1["$$x_1$$"] --> f1["$$F_1$$"] --> z1["$$z_1$$"]
        end
        subgraph srcK["源 $$K$$"]
            xK["$$x_K$$"] --> fK["$$F_K$$"] --> zK["$$z_K$$"]
        end
        z1 --> taskHead["任务头 $$G_y$$"]
        zK --> taskHead
        taskHead --> taskLoss["$$L_y$$"]
        z1 -->|"恒等"| grl1["GRL $$R_\lambda$$"]
        zK -->|"恒等"| grlK["GRL $$R_\lambda$$"]
        grl1 --> srcClf["源分类器 $$G_d$$"]
        grlK --> srcClf
        srcClf --> srcLoss["$$L_d$$"]
    end
```

## 2. 前向与反向

$$
R_\lambda(z_k)=z_k,
\qquad
\frac{\partial R_\lambda}{\partial z_k}=-\lambda I.
\tag{1}
$$

$G_d$ 的输入仍是 $z_k$。源损失传到 $z_k$ 的梯度变为

$$
\frac{\partial L_d}{\partial z_k}
\;\longmapsto\;
-\lambda\frac{\partial L_d}{\partial z_k}.
\tag{2}
$$

下面只写源损失对编码器的梯度贡献，暂不计任务损失。无 GRL 时，$\theta_f$ 沿 $-\partial L_d/\partial\theta_f$ 下降，$G_d$ 更容易分开各源。加入 GRL 后，

$$
\theta_f
\leftarrow
\theta_f
+
\eta\lambda\frac{\partial L_d}{\partial\theta_f}.
\tag{3}
$$

实际训练用 $L=L_y+L_d$。经过 GRL 后，编码器与源分类器的完整更新是

$$
\theta_f
\leftarrow
\theta_f
-
\eta\Biggl(
\frac{\partial L_y}{\partial\theta_f}
-
\lambda\frac{\partial L_d}{\partial\theta_f}
\Biggr),
\qquad
\theta_d
\leftarrow
\theta_d
-
\eta\frac{\partial L_d}{\partial\theta_d}.
\tag{4}
$$

若各源样本均衡，且 $G_d$ 无法从特征中读出有效的源信息，其准确率理想情况下接近随机猜测 $1/K$。准确率落到 $1/K$ 并不等于各源特征分布已经对齐：判别器容量不足、对抗尚未收敛、或特征塌缩，都可以让准确率看起来接近随机。

## 3. 实现

```python
import torch
from torch.autograd import Function


class GradientReversalFunction(Function):
    @staticmethod
    def forward(ctx, x, lambd):
        ctx.lambd = lambd
        return x.view_as(x)

    @staticmethod
    def backward(ctx, grad_output):
        return -ctx.lambd * grad_output, None


class GRL(torch.nn.Module):
    def __init__(self, lambd=1.0):
        super().__init__()
        self.lambd = lambd

    def forward(self, x):
        return GradientReversalFunction.apply(x, self.lambd)
```

```python
features = encoder(x)
task_output = task_head(features)
source_output = source_classifier(grl(features))
loss = task_loss + source_loss
loss.backward()
```

$\lambda$ 可固定，也可随训练从小增大。各源特征的维度要一致，并做同一套投影或归一化；各源样本量接近，否则 $G_d$ 可以靠尺度或样本量把源分开。

## 4. 跨源表示

跨源特征空间里，距离应更多反映任务语义，而不是样本来自哪一侧。这要同时处理三件事：降低特征中的源身份信息；让相同语义的跨源样本靠近；保留各源独有的有效信息。GRL 只直接推动第一件。

各 $z_k$ 送入同一个 $G_d$。共享判别器在同一套参数下比较各源特征，源之间的差异由同一个 $K$ 分类问题来度量。各源特征维数须兼容，通常先经各自的投影层映到同一维度。训练时把各源样本放进同一套前向，再对全部样本计算交叉熵。

对抗训练压低特征里的源信息，跨源距离不再主要由源编号决定。

当 $G_d$ 无法有效区分不同源时，在该判别器的表达能力范围内，特征中的源身份难以被识别。这通常推动各源特征的整体分布靠近，但不保证对应样本已经语义对齐。两团分布可以彼此接近，类别对应却错位；对齐则还要求相同语义的跨源样本落在邻近位置。语义对齐由对齐项或对比损失写入目标。

```mermaid
---
config:
  layout: elk
  elk:
    lineHops: true
  flowchart:
    curve: stepAfter
---
flowchart TB
    subgraph bySource["按源聚集"]
        subgraph srcA["源 $$A$$"]
            a1["语义 $$i$$"] --- a2["语义 $$j$$"]
        end
        subgraph srcB["源 $$B$$"]
            b1["语义 $$i$$"] --- b2["语义 $$j$$"]
        end
    end
    subgraph bySemantics["按语义对齐"]
        subgraph semI["语义 $$i$$"]
            a1s["源 $$A$$"] --- b1s["源 $$B$$"]
        end
        subgraph semJ["语义 $$j$$"]
            a2s["源 $$A$$"] --- b2s["源 $$B$$"]
        end
    end
```

理想距离满足

$$
d\bigl(z_A^{(i)},z_B^{(i)}\bigr)
<
d\bigl(z_A^{(i)},z_B^{(j)}\bigr).
\tag{5}
$$

源特有量可以进入任务。对完整 $z_k$ 做强对抗，这些量会被一起压掉。特征写成共享段与私有段的拼接：

$$
z_k=\bigl[z_k^{\mathrm{shared}},\,z_k^{\mathrm{private}}\bigr].
\tag{6}
$$

GRL 只接共享支路。

```mermaid
---
config:
  layout: elk
  elk:
    lineHops: true
  flowchart:
    curve: stepAfter
---
flowchart TB
    x1["$$x_1$$"] --> enc1["$$F_1$$"]
    x2["$$x_2$$"] --> enc2["$$F_2$$"]
    enc1 --> sh1["$$z_1^{\mathrm{shared}}$$"]
    enc1 --> pr1["$$z_1^{\mathrm{private}}$$"]
    enc2 --> sh2["$$z_2^{\mathrm{shared}}$$"]
    enc2 --> pr2["$$z_2^{\mathrm{private}}$$"]
    sh1 --> grl1["GRL"]
    sh2 --> grl2["GRL"]
    grl1 --> srcClf2["$$G_d$$"]
    grl2 --> srcClf2
    sh1 --> fusion["融合"]
    sh2 --> fusion
    pr1 --> fusion
    pr2 --> fusion
    fusion --> taskHead["任务头"]
```

对应损失为

$$
L
=
L_{\mathrm{task}}
+\lambda_1 L_{\mathrm{adv}}
+\lambda_2 L_{\mathrm{align}}
+\lambda_3 L_{\mathrm{private}}.
\tag{7}
$$

$L_{\mathrm{adv}}$ 是共享特征上的源分类损失，符号为正；GRL 在反向里让共享特征中的源信息难以被识别。$L_{\mathrm{align}}$ 建立跨源样本的语义对应。$L_{\mathrm{private}}$ 没有固定形式，可按网络设计取正交约束、重构约束等，用来保留该源的特有信息。

每个 $z_k$ 单独送入 $G_d$。也可对每一对源各训一个二分类器。训练损失是全体样本上的平均交叉熵：

$$
L_d
=
\mathbb{E}_{(z,d)}
\bigl[
\operatorname{CE}\bigl(G_d(z),d\bigr)
\bigr].
\tag{8}
$$

## 5. 梯度路由

对编码器而言，把 $L_d$ 换成 $-\lambda L_d$ 与插入 GRL 给出同一条梯度。对 $G_d$ 则不同：GRL 不改 $\partial L_d/\partial\theta_d$。整段损失取负会把这条梯度也反号，$G_d$ 转而增大自己的分类损失。

```mermaid
---
config:
  layout: elk
  elk:
    lineHops: true
  flowchart:
    curve: stepAfter
---
flowchart TB
    subgraph grlRoute["使用 GRL"]
        ldG["$$L_d$$"]
        ldG -->|"普通下降"| dG["$$G_d$$ 减小 $$L_d$$"]
        ldG --> grlG["GRL"]
        grlG --> fG["$$F$$ 增大 $$L_d$$"]
    end
    subgraph negRoute["整段 $$L_d$$ 取负"]
        ldN["$$-L_d$$"]
        ldN --> dN["$$G_d$$ 增大 $$L_d$$"]
        ldN --> fN["$$F$$ 增大 $$L_d$$"]
    end
```

GRL 只反转传给编码器的 $L_d$ 梯度，$G_d$ 仍按原损失更新。

## 参考资料

1. Ganin, Y. et al. *Domain-Adversarial Training of Neural Networks.* JMLR, 17(59):1–35, 2016.  
   [https://jmlr.org/papers/v17/15-239.html](https://jmlr.org/papers/v17/15-239.html)
