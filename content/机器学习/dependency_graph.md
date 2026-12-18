```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["机器学习/机器学习的分类"] --> 0["机器学习/generative-model-introduction"]
3["机器学习/VAE"] --> 2["机器学习/VQ-VAE"]
4["机器学习/Straight-Through-Estimator"] --> 2["机器学习/VQ-VAE"]
6["机器学习/diffusion-inpainting(1)"] --> 5["机器学习/repaint"]
8["数学/抽象代数/群论(群作用)"] --> 7["机器学习/SE(3)"]
10["机器学习/linear-programming"] --> 9["机器学习/optimal-transport"]
11["机器学习/概率演化方程"] --> 9["机器学习/optimal-transport"]
13["机器学习/normalizing-flow"] --> 12["机器学习/neural-ode"]
15["机器学习/score-based-diffusion"] --> 14["机器学习/条件扩散"]
16["机器学习/posterior_mean"] --> 14["机器学习/条件扩散"]
18["机器学习/广义特征值"] --> 17["机器学习/广义Rayleigh商"]
0["机器学习/generative-model-introduction"] --> 3["机器学习/VAE"]
3["机器学习/VAE"] --> 19["机器学习/ddpm"]
20["机器学习/高斯分布"] --> 19["机器学习/ddpm"]
14["机器学习/条件扩散"] --> 21["机器学习/DPS"]
9["机器学习/optimal-transport"] --> 22["机器学习/ot-fm"]
23["机器学习/flow-matching"] --> 22["机器学习/ot-fm"]
25["机器学习/SFA"] --> 24["机器学习/TICA"]
27["机器学习/Dirac分布"] --> 26["机器学习/fourier"]
29["机器学习/大模型轻量化"] --> 28["机器学习/知识蒸馏"]
0["机器学习/generative-model-introduction"] --> 15["机器学习/score-based-diffusion"]
30["机器学习/时间反演与概率流"] --> 15["机器学习/score-based-diffusion"]
31["机器学习/线性高斯扩散"] --> 16["机器学习/posterior_mean"]
33["机器学习/强化学习"] --> 32["机器学习/PPO"]
23["机器学习/flow-matching"] --> 34["机器学习/lgfm"]
14["机器学习/条件扩散"] --> 34["机器学习/lgfm"]
15["机器学习/score-based-diffusion"] --> 35["机器学习/dsm"]
14["机器学习/条件扩散"] --> 6["机器学习/diffusion-inpainting(1)"]
1["机器学习/机器学习的分类"] --> 29["机器学习/大模型轻量化"]
12["机器学习/neural-ode"] --> 23["机器学习/flow-matching"]
36["机器学习/chebyshev-inequality"] --> 23["机器学习/flow-matching"]
1["机器学习/机器学习的分类"] --> 33["机器学习/强化学习"]
37["机器学习/拉格朗日乘子法"] --> 18["机器学习/广义特征值"]
38["机器学习/矩阵微分演算"] --> 18["机器学习/广义特征值"]
39["机器学习/矩阵分解/Cholesky分解"] --> 18["机器学习/广义特征值"]
41["数学/数学分析/平方可积"] --> 40["机器学习/伊藤积分"]
20["机器学习/高斯分布"] --> 40["机器学习/伊藤积分"]
11["机器学习/概率演化方程"] --> 30["机器学习/时间反演与概率流"]
0["机器学习/generative-model-introduction"] --> 13["机器学习/normalizing-flow"]
17["机器学习/广义Rayleigh商"] --> 25["机器学习/SFA"]
41["数学/数学分析/平方可积"] --> 25["机器学习/SFA"]
29["机器学习/大模型轻量化"] --> 42["机器学习/quantization"]
23["机器学习/flow-matching"] --> 43["机器学习/diffusion-FM"]
15["机器学习/score-based-diffusion"] --> 43["机器学习/diffusion-FM"]
16["机器学习/posterior_mean"] --> 43["机器学习/diffusion-FM"]
classDef leaf fill:#fde68a,stroke:#b45309
class 2,5,7,19,21,22,24,26,28,32,34,35,40,42,43 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 1,4,10,11,20,27,31,36,37,38,39 root
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 8,41 foundationRoot
click 0 "/机器学习/generative-model-introduction" "机器学习/generative-model-introduction"
click 1 "/机器学习/机器学习的分类" "机器学习/机器学习的分类"
click 2 "/机器学习/vq-vae" "机器学习/VQ-VAE"
click 3 "/机器学习/vae" "机器学习/VAE"
click 4 "/机器学习/straight-through-estimator" "机器学习/Straight-Through-Estimator"
click 5 "/机器学习/repaint" "机器学习/repaint"
click 6 "/机器学习/diffusion-inpainting(1)" "机器学习/diffusion-inpainting(1)"
click 7 "/机器学习/se(3)" "机器学习/SE(3)"
click 8 "/数学/抽象代数/群论(群作用)" "数学/抽象代数/群论(群作用)"
click 9 "/机器学习/optimal-transport" "机器学习/optimal-transport"
click 10 "/机器学习/linear-programming" "机器学习/linear-programming"
click 11 "/机器学习/概率演化方程" "机器学习/概率演化方程"
click 12 "/机器学习/neural-ode" "机器学习/neural-ode"
click 13 "/机器学习/normalizing-flow" "机器学习/normalizing-flow"
click 14 "/机器学习/条件扩散" "机器学习/条件扩散"
click 15 "/机器学习/score-based-diffusion" "机器学习/score-based-diffusion"
click 16 "/机器学习/posterior_mean" "机器学习/posterior_mean"
click 17 "/机器学习/广义rayleigh商" "机器学习/广义Rayleigh商"
click 18 "/机器学习/广义特征值" "机器学习/广义特征值"
click 19 "/机器学习/ddpm" "机器学习/ddpm"
click 20 "/机器学习/高斯分布" "机器学习/高斯分布"
click 21 "/机器学习/dps" "机器学习/DPS"
click 22 "/机器学习/ot-fm" "机器学习/ot-fm"
click 23 "/机器学习/flow-matching" "机器学习/flow-matching"
click 24 "/机器学习/tica" "机器学习/TICA"
click 25 "/机器学习/sfa" "机器学习/SFA"
click 26 "/机器学习/fourier" "机器学习/fourier"
click 27 "/机器学习/dirac分布" "机器学习/Dirac分布"
click 28 "/机器学习/知识蒸馏" "机器学习/知识蒸馏"
click 29 "/机器学习/大模型轻量化" "机器学习/大模型轻量化"
click 30 "/机器学习/时间反演与概率流" "机器学习/时间反演与概率流"
click 31 "/机器学习/线性高斯扩散" "机器学习/线性高斯扩散"
click 32 "/机器学习/ppo" "机器学习/PPO"
click 33 "/机器学习/强化学习" "机器学习/强化学习"
click 34 "/机器学习/lgfm" "机器学习/lgfm"
click 35 "/机器学习/dsm" "机器学习/dsm"
click 36 "/机器学习/chebyshev-inequality" "机器学习/chebyshev-inequality"
click 37 "/机器学习/拉格朗日乘子法" "机器学习/拉格朗日乘子法"
click 38 "/机器学习/矩阵微分演算" "机器学习/矩阵微分演算"
click 39 "/机器学习/矩阵分解/cholesky分解" "机器学习/矩阵分解/Cholesky分解"
click 40 "/机器学习/伊藤积分" "机器学习/伊藤积分"
click 41 "/数学/数学分析/平方可积" "数学/数学分析/平方可积"
click 42 "/机器学习/quantization" "机器学习/quantization"
click 43 "/机器学习/diffusion-fm" "机器学习/diffusion-FM"
```