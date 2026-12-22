```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["机器学习的分类"] --> 0["深度生成模型导论"]
3["线性高斯扩散"] --> 2["posterior mean"]
5["变分自编码器"] --> 4["VQ-VAE"]
6["Straight-Through Estimator"] --> 4["VQ-VAE"]
8["广义特征值问题（GEP）"] --> 7["广义 Rayleigh 商（Generalized Rayleigh Quotient）"]
10["模型轻量化"] --> 9["知识蒸馏"]
12["概率演化方程"] --> 11["时间反演与概率流"]
14["Diffusion Inpainting(1)"] --> 13["RePaint"]
16["线性规划"] --> 15["最优传输"]
12["概率演化方程"] --> 15["最优传输"]
18["Score-Based Diffusion"] --> 17["条件扩散与引导"]
2["posterior mean"] --> 17["条件扩散与引导"]
1["机器学习的分类"] --> 19["强化学习"]
21["Normalizing Flows"] --> 20["Neural ODE"]
0["深度生成模型导论"] --> 5["变分自编码器"]
5["变分自编码器"] --> 22["去噪扩散概率模型 (DDPM)"]
23["高斯分布"] --> 22["去噪扩散概率模型 (DDPM)"]
17["条件扩散与引导"] --> 24["Diffusion Posterior Sampling (DPS)"]
15["最优传输"] --> 25["最优传输与流匹配"]
26["Flow Matching"] --> 25["最优传输与流匹配"]
27["拉格朗日乘子法：一般形式与完整推导"] --> 8["广义特征值问题（GEP）"]
28["矩阵微分演算"] --> 8["广义特征值问题（GEP）"]
29["Cholesky 分解"] --> 8["广义特征值问题（GEP）"]
31["慢特征分析（SFA）"] --> 30["时间滞后独立成分分析（TICA）"]
33["Dirac分布"] --> 32["傅里叶变换"]
0["深度生成模型导论"] --> 18["Score-Based Diffusion"]
11["时间反演与概率流"] --> 18["Score-Based Diffusion"]
19["强化学习"] --> 34["PPO (Proximal Policy Optimization)"]
26["Flow Matching"] --> 35["损失指导的流匹配"]
17["条件扩散与引导"] --> 35["损失指导的流匹配"]
1["机器学习的分类"] --> 10["模型轻量化"]
18["Score-Based Diffusion"] --> 36["去噪分数匹配的等价性"]
20["Neural ODE"] --> 26["Flow Matching"]
37["多维切比雪夫不等式"] --> 26["Flow Matching"]
17["条件扩散与引导"] --> 14["Diffusion Inpainting(1)"]
39["平方可积"] --> 38["伊藤积分"]
23["高斯分布"] --> 38["伊藤积分"]
0["深度生成模型导论"] --> 21["Normalizing Flows"]
7["广义 Rayleigh 商（Generalized Rayleigh Quotient）"] --> 31["慢特征分析（SFA）"]
39["平方可积"] --> 31["慢特征分析（SFA）"]
10["模型轻量化"] --> 40["quantization"]
42["群论(群作用)"] --> 41["SE(3)"]
26["Flow Matching"] --> 43["扩散与流匹配"]
18["Score-Based Diffusion"] --> 43["扩散与流匹配"]
2["posterior mean"] --> 43["扩散与流匹配"]
classDef leaf fill:#fde68a,stroke:#b45309
class 4,9,13,22,24,25,30,32,34,35,36,38,40,41,43 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 1,3,6,12,16,23,27,28,29,37 root
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 33,39,42 foundationRoot
click 0 "/machine-learning/generative-model-introduction" "深度生成模型导论"
click 1 "/machine-learning/taxonomy-of-machine-learning" "机器学习的分类"
click 2 "/machine-learning/posterior-mean" "posterior mean"
click 3 "/machine-learning/linear-gaussian-diffusion" "线性高斯扩散"
click 4 "/machine-learning/vq-vae" "VQ-VAE"
click 5 "/machine-learning/vae" "变分自编码器"
click 6 "/machine-learning/straight-through-estimator" "Straight-Through Estimator"
click 7 "/machine-learning/generalized-rayleigh-quotient" "广义 Rayleigh 商（Generalized Rayleigh Quotient）"
click 8 "/machine-learning/generalized-eigenvalues" "广义特征值问题（GEP）"
click 9 "/machine-learning/knowledge-distillation" "知识蒸馏"
click 10 "/machine-learning/llm-compression" "模型轻量化"
click 11 "/machine-learning/time-reversal-and-probability-flow" "时间反演与概率流"
click 12 "/machine-learning/probability-evolution-equation" "概率演化方程"
click 13 "/machine-learning/repaint" "RePaint"
click 14 "/machine-learning/diffusion-inpainting" "Diffusion Inpainting(1)"
click 15 "/machine-learning/optimal-transport" "最优传输"
click 16 "/machine-learning/linear-programming" "线性规划"
click 17 "/machine-learning/conditional-diffusion" "条件扩散与引导"
click 18 "/machine-learning/score-based-diffusion" "Score-Based Diffusion"
click 19 "/machine-learning/reinforcement-learning" "强化学习"
click 20 "/machine-learning/neural-ode" "Neural ODE"
click 21 "/machine-learning/normalizing-flow" "Normalizing Flows"
click 22 "/machine-learning/ddpm" "去噪扩散概率模型 (DDPM)"
click 23 "/machine-learning/gaussian-distribution" "高斯分布"
click 24 "/machine-learning/dps" "Diffusion Posterior Sampling (DPS)"
click 25 "/machine-learning/ot-fm" "最优传输与流匹配"
click 26 "/machine-learning/flow-matching" "Flow Matching"
click 27 "/machine-learning/lagrange-multipliers" "拉格朗日乘子法：一般形式与完整推导"
click 28 "/machine-learning/matrix-differential-calculus" "矩阵微分演算"
click 29 "/machine-learning/matrix-decompositions/cholesky-decomposition" "Cholesky 分解"
click 30 "/machine-learning/tica" "时间滞后独立成分分析（TICA）"
click 31 "/machine-learning/sfa" "慢特征分析（SFA）"
click 32 "/machine-learning/fourier" "傅里叶变换"
click 33 "/misc/probability/dirac-distribution" "Dirac分布"
click 34 "/machine-learning/ppo" "PPO (Proximal Policy Optimization)"
click 35 "/machine-learning/lgfm" "损失指导的流匹配"
click 36 "/machine-learning/dsm" "去噪分数匹配的等价性"
click 37 "/machine-learning/chebyshev-inequality" "多维切比雪夫不等式"
click 38 "/machine-learning/ito-integral" "伊藤积分"
click 39 "/math/analysis/square-integrable" "平方可积"
click 40 "/machine-learning/quantization" "quantization"
click 41 "/machine-learning/se3" "SE(3)"
click 42 "/math/abstract-algebra/group-actions" "群论(群作用)"
click 43 "/machine-learning/diffusion-fm" "扩散与流匹配"
```