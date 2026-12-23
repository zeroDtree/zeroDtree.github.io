---
title: 梯度反转层
tags:
  - 机器学习
date: 2026-12-23
---

梯度反转层（Gradient Reversal Layer, GRL）前向把输入原样传出，反向把上游梯度乘以 $-\lambda$。源标签 $d$ 标记样本来自哪一侧，任务标签为 $y$。训练后的特征对 $d$ 不敏感，对 $y$ 仍可分。领域对抗网络（DANN）里源是数据域；各源观测通道不同时，源是模态编号。

## 1. 问题

设样本来自 $K$ 个源，$d\in\{1,\dots,K\}$。源 $k$ 的样本 $x_k$ 经编码器得到

$$
z_k=F_k(x_k).
$$

各源输入空间相同时可以共用同一个 $F$，每条样本仍单独得到一条特征。$G_y$ 从 $z_k$ 预测 $y$，$G_d$ 从 $z_k$ 预测 $d$。$z_k$ 保留 $y$ 的信息，同时让 $G_d$ 读不出 $d$。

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
    subgraph bwd["反向"]
        ldBwd["$$L_d$$"] --> dBwd["$$G_d$$"]
        dBwd -->|"$$\partial L_d/\partial\theta_d$$"| gdParam["更新 $$\theta_d$$"]
        dBwd -->|"$$\partial L_d/\partial z_k$$"| grlBwd["GRL $$\times(-\lambda)$$"]
        grlBwd -->|"$$-\lambda\,\partial L_d/\partial z_k$$"| featBwd["$$F_k$$"]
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

无 GRL 时，$\theta_f$ 沿 $-\partial L_d/\partial\theta_f$ 下降，$G_d$ 更容易分开各源。加入 GRL 后，

$$
\theta_f
\leftarrow
\theta_f
+
\eta\lambda\frac{\partial L_d}{\partial\theta_f}.
\tag{3}
$$

$\theta_d$ 仍沿 $-\partial L_d/\partial\theta_d$ 更新。$K$ 类且样本均衡时，源分类准确率落到 $1/K$ 附近。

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

各 $z_k$ 送入同一个 $G_d$。对抗训练压低特征里的源信息，跨源距离不再主要由源编号决定。

$G_d$ 分不出源，表示各源特征的整体分布已经接近。语义对齐是另一件事：同一语义在不同源上的对应样本靠近，不同语义分开。这一对应由对齐项或对比损失写入目标。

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
\tag{4}
$$

源特有量可以进入任务。对完整 $z_k$ 做强对抗，这些量会被一起压掉。特征写成共享段与私有段的拼接：

$$
z_k=\bigl[z_k^{\mathrm{shared}},\,z_k^{\mathrm{private}}\bigr].
\tag{5}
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
\tag{6}
$$

$L_{\mathrm{adv}}$ 是共享特征上的源分类损失，符号为正；GRL 在反向里完成对抗。$L_{\mathrm{align}}$ 拉近对应样本，$L_{\mathrm{private}}$ 约束私有通道。

每个 $z_k$ 单独计损失。也可对每一对源各训一个二分类器。

$$
L_d=\operatorname{CE}\bigl(G_d(z_k),d\bigr).
\tag{7}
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
