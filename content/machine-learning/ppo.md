---
title: PPO (Proximal Policy Optimization)
---

## 前置

- [[machine-learning/reinforcement-learning]]

## PPO (Proximal Policy Optimization)

### 概率比率 (Probability Ratio)

定义 $r_t(\theta)$ 为新旧策略在相同状态下采取相同动作的概率比：
$$r_t(\theta) = \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)} = \exp(\log \pi_\theta(a_t|s_t) - \log \pi_{\theta_{old}}(a_t|s_t))$$

- $r_t > 1$：该动作在当前策略中概率增加。
- $r_t = 1$：新旧策略分布一致。

### 截断代理目标 (Clipped Surrogate Objective)

为了防止策略更新过猛，PPO 构造了一个“悲观”的目标函数 $L^{CLIP}$（最大化目标）：
$$L^{CLIP}(\theta) = \hat{\mathbb{E}}_t \left[ \min(r_t(\theta) \hat{A}_t, \text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon) \hat{A}_t) \right]$$

**逻辑说明：**

- **$\hat{A}_t > 0$（正向动作）：** 限制 $r_t$ 上限，防止过分增加好动作的权重。
- **$\hat{A}_t < 0$（负向动作）：** 限制 $r_t$ 下限，防止过分压低坏动作的权重。
- **$\min$ 算子：** 确保更新步长始终处于“置信域”内，提供单调提升的保障。


---

## 完整算法流程 (统一损失函数最小化视角)

在深度学习框架中，通常通过**最小化负的目标函数**来实现最大化奖励。

### 综合损失函数 (Total Loss)

定义需要最小化的总损失 $Loss^{total}$：
$$Loss^{total}(\theta, \phi) = \hat{\mathbb{E}}_t \left[ -L_t^{CLIP}(\theta) + c_1 L_t^{VF}(\phi) - c_2 S[\pi_\theta](s_t) \right]$$

- **$-L_t^{CLIP}$**：负的代理目标，最小化它等同于最大化期望奖励。
- **$+c_1 L_t^{VF}$**：价值误差 $L_t^{VF} = (V_\phi(s_t) - V_t^{targ})^2$，需要最小化。
- **$-c_2 S$**：负的熵奖励 $S = -\sum \pi \log \pi$，最小化负熵等同于最大化熵（增加探索）。

### 详细算法伪代码

1.  **初始化**：参数 $\theta, \phi$，超参数 $\epsilon, \gamma, \lambda, c_1, c_2, K, M$。
2.  **FOR** 迭代次数 $= 1, 2, \dots$ **DO**:
    - **Sampling**：使用并行 Actor 采集 $T$ 步数据 $\{s_t, a_t, r_t, done_t, \log \pi_{old}\}$。
    - **Advantage Estimation**：
      - $\delta_t = r_t + \gamma V_\phi(s_{t+1})(1-done_t) - V_\phi(s_t)$
      - 倒序递推：$\hat{A}_t = \delta_t + (\gamma \lambda)(1-done_t)\hat{A}_{t+1}$
      - 计算 Critic 目标：$V_t^{targ} = \hat{A}_t + V_\phi(s_t)$
    - **Optimization**：将数据分为若干 Minibatch。
      - **FOR** Epoch $k = 1, \dots, K$ **DO**:
        - 对于每个 Minibatch 计算梯度：
          - $r_t(\theta) = \exp(\log \pi_\theta(a_t|s_t) - \log \pi_{\theta_{old}})$
          - $L_t^{CLIP} = \min(r_t \hat{A}_t, \text{clip}(r_t, 1-\epsilon, 1+\epsilon) \hat{A}_t)$
          - $L_t^{VF} = (V_\phi(s_t) - V_t^{targ})^2$
          - $S_t = -\sum \pi_\theta \log \pi_\theta$
        - 更新参数（执行梯度下降）：
          - $\theta \leftarrow \theta - \alpha \nabla_\theta Loss^{total}$
          - $\phi \leftarrow \phi - \alpha \nabla_\phi Loss^{total}$
      - **END FOR**
    - **Sync**：$\theta_{old} \leftarrow \theta$。
3.  **END FOR**
