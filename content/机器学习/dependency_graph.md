```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["机器学习/机器学习的分类"] --> 0["机器学习/generative-model-introduction"]
3["机器学习/VAE"] --> 2["机器学习/VQ-VAE"]
4["机器学习/Straight-Through-Estimator"] --> 2["机器学习/VQ-VAE"]
6["机器学习/diffusion-inpainting(1)"] --> 5["机器学习/repaint"]
8["数学/抽象代数/群论(群作用)"] --> 7["机器学习/SE(3)"]
10["机器学习/normalizing-flow"] --> 9["机器学习/neural-ode"]
12["机器学习/score-based-diffusion"] --> 11["机器学习/条件扩散"]
13["机器学习/posterior_mean"] --> 11["机器学习/条件扩散"]
15["机器学习/广义特征值"] --> 14["机器学习/广义Rayleigh商"]
0["机器学习/generative-model-introduction"] --> 3["机器学习/VAE"]
3["机器学习/VAE"] --> 16["机器学习/ddpm"]
17["机器学习/高斯分布"] --> 16["机器学习/ddpm"]
11["机器学习/条件扩散"] --> 18["机器学习/DPS"]
20["机器学习/SFA"] --> 19["机器学习/TICA"]
22["机器学习/Dirac分布"] --> 21["机器学习/fourier"]
24["机器学习/大模型轻量化"] --> 23["机器学习/知识蒸馏"]
0["机器学习/generative-model-introduction"] --> 12["机器学习/score-based-diffusion"]
25["机器学习/时间反演与概率流"] --> 12["机器学习/score-based-diffusion"]
26["机器学习/线性高斯扩散"] --> 13["机器学习/posterior_mean"]
28["机器学习/强化学习"] --> 27["机器学习/PPO"]
30["机器学习/flow-matching"] --> 29["机器学习/lgfm"]
11["机器学习/条件扩散"] --> 29["机器学习/lgfm"]
12["机器学习/score-based-diffusion"] --> 31["机器学习/dsm"]
11["机器学习/条件扩散"] --> 6["机器学习/diffusion-inpainting(1)"]
1["机器学习/机器学习的分类"] --> 24["机器学习/大模型轻量化"]
9["机器学习/neural-ode"] --> 30["机器学习/flow-matching"]
32["机器学习/chebyshev-inequality"] --> 30["机器学习/flow-matching"]
1["机器学习/机器学习的分类"] --> 28["机器学习/强化学习"]
33["机器学习/拉格朗日乘子法"] --> 15["机器学习/广义特征值"]
34["机器学习/矩阵微分演算"] --> 15["机器学习/广义特征值"]
35["机器学习/矩阵分解/Cholesky分解"] --> 15["机器学习/广义特征值"]
36["机器学习/概率演化方程"] --> 25["机器学习/时间反演与概率流"]
0["机器学习/generative-model-introduction"] --> 10["机器学习/normalizing-flow"]
14["机器学习/广义Rayleigh商"] --> 20["机器学习/SFA"]
37["数学/数学分析/平方可积"] --> 20["机器学习/SFA"]
24["机器学习/大模型轻量化"] --> 38["机器学习/quantization"]
30["机器学习/flow-matching"] --> 39["机器学习/diffusion-FM"]
12["机器学习/score-based-diffusion"] --> 39["机器学习/diffusion-FM"]
13["机器学习/posterior_mean"] --> 39["机器学习/diffusion-FM"]
classDef leaf fill:#fde68a,stroke:#b45309
class 2,5,7,16,18,19,21,23,27,29,31,38,39 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 1,4,17,22,26,32,33,34,35,36 root
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 8,37 foundationRoot
click 0 "/机器学习/generative-model-introduction" "机器学习/generative-model-introduction"
click 1 "/机器学习/机器学习的分类" "机器学习/机器学习的分类"
click 2 "/机器学习/vq-vae" "机器学习/VQ-VAE"
click 3 "/机器学习/vae" "机器学习/VAE"
click 4 "/机器学习/straight-through-estimator" "机器学习/Straight-Through-Estimator"
click 5 "/机器学习/repaint" "机器学习/repaint"
click 6 "/机器学习/diffusion-inpainting(1)" "机器学习/diffusion-inpainting(1)"
click 7 "/机器学习/se(3)" "机器学习/SE(3)"
click 8 "/数学/抽象代数/群论(群作用)" "数学/抽象代数/群论(群作用)"
click 9 "/机器学习/neural-ode" "机器学习/neural-ode"
click 10 "/机器学习/normalizing-flow" "机器学习/normalizing-flow"
click 11 "/机器学习/条件扩散" "机器学习/条件扩散"
click 12 "/机器学习/score-based-diffusion" "机器学习/score-based-diffusion"
click 13 "/机器学习/posterior_mean" "机器学习/posterior_mean"
click 14 "/机器学习/广义rayleigh商" "机器学习/广义Rayleigh商"
click 15 "/机器学习/广义特征值" "机器学习/广义特征值"
click 16 "/机器学习/ddpm" "机器学习/ddpm"
click 17 "/机器学习/高斯分布" "机器学习/高斯分布"
click 18 "/机器学习/dps" "机器学习/DPS"
click 19 "/机器学习/tica" "机器学习/TICA"
click 20 "/机器学习/sfa" "机器学习/SFA"
click 21 "/机器学习/fourier" "机器学习/fourier"
click 22 "/机器学习/dirac分布" "机器学习/Dirac分布"
click 23 "/机器学习/知识蒸馏" "机器学习/知识蒸馏"
click 24 "/机器学习/大模型轻量化" "机器学习/大模型轻量化"
click 25 "/机器学习/时间反演与概率流" "机器学习/时间反演与概率流"
click 26 "/机器学习/线性高斯扩散" "机器学习/线性高斯扩散"
click 27 "/机器学习/ppo" "机器学习/PPO"
click 28 "/机器学习/强化学习" "机器学习/强化学习"
click 29 "/机器学习/lgfm" "机器学习/lgfm"
click 30 "/机器学习/flow-matching" "机器学习/flow-matching"
click 31 "/机器学习/dsm" "机器学习/dsm"
click 32 "/机器学习/chebyshev-inequality" "机器学习/chebyshev-inequality"
click 33 "/机器学习/拉格朗日乘子法" "机器学习/拉格朗日乘子法"
click 34 "/机器学习/矩阵微分演算" "机器学习/矩阵微分演算"
click 35 "/机器学习/矩阵分解/cholesky分解" "机器学习/矩阵分解/Cholesky分解"
click 36 "/机器学习/概率演化方程" "机器学习/概率演化方程"
click 37 "/数学/数学分析/平方可积" "数学/数学分析/平方可积"
click 38 "/机器学习/quantization" "机器学习/quantization"
click 39 "/机器学习/diffusion-fm" "机器学习/diffusion-FM"
```