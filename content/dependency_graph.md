```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["金融交易"] --> 0["外汇"]
2["货币代理"] --> 1["金融交易"]
4["爱"] --> 3["孩子"]
6["纯粹理性批判"] --> 5["劳动"]
6["纯粹理性批判"] --> 7["绝对精神"]
9["固执"] --> 8["变化"]
10["幸福"] --> 4["爱"]
6["纯粹理性批判"] --> 11["作为意志和表象的世界"]
4["爱"] --> 12["爱与幸福"]
2["货币代理"] --> 13["价格"]
15["货币与行政"] --> 14["政治机构"]
17["期望"] --> 16["痛苦"]
2["货币代理"] --> 15["货币与行政"]
19["实践理性批判"] --> 18["安全"]
18["安全"] --> 20["狡猾的小说家"]
11["作为意志和表象的世界"] --> 17["期望"]
18["安全"] --> 17["期望"]
17["期望"] --> 10["幸福"]
9["固执"] --> 21["改变"]
2["货币代理"] --> 22["税"]
19["实践理性批判"] --> 23["拥有"]
22["税"] --> 24["房价"]
25["货币"] --> 2["货币代理"]
26["货币或商品流通"] --> 2["货币代理"]
2["货币代理"] --> 27["经济基础与上层建筑"]
27["经济基础与上层建筑"] --> 28["性别与权利"]
2["货币代理"] --> 29["1844年经济学哲学手稿"]
7["绝对精神"] --> 29["1844年经济学哲学手稿"]
28["性别与权利"] --> 30["神圣叙事"]
5["劳动"] --> 25["货币"]
19["实践理性批判"] --> 31["判断力批判"]
18["安全"] --> 32["安全与道德"]
6["纯粹理性批判"] --> 9["固执"]
6["纯粹理性批判"] --> 19["实践理性批判"]
34["netbird 服务器搭建"] --> 33["netbird reverse proxy"]
36["Turing machine"] --> 35["复杂类"]
38["机器学习的分类"] --> 37["深度生成模型导论"]
40["线性高斯扩散"] --> 39["posterior mean"]
42["变分自编码器"] --> 41["VQ-VAE"]
43["Straight-Through Estimator"] --> 41["VQ-VAE"]
45["广义特征值问题（GEP）"] --> 44["广义 Rayleigh 商（Generalized Rayleigh Quotient）"]
47["模型轻量化"] --> 46["知识蒸馏"]
49["概率演化方程"] --> 48["时间反演与概率流"]
51["Diffusion Inpainting(1)"] --> 50["RePaint"]
53["线性规划"] --> 52["最优传输"]
49["概率演化方程"] --> 52["最优传输"]
55["Score-Based Diffusion"] --> 54["条件扩散与引导"]
39["posterior mean"] --> 54["条件扩散与引导"]
38["机器学习的分类"] --> 56["强化学习"]
58["Normalizing Flows"] --> 57["Neural ODE"]
37["深度生成模型导论"] --> 42["变分自编码器"]
42["变分自编码器"] --> 59["去噪扩散概率模型 (DDPM)"]
60["高斯分布"] --> 59["去噪扩散概率模型 (DDPM)"]
54["条件扩散与引导"] --> 61["Diffusion Posterior Sampling (DPS)"]
52["最优传输"] --> 62["最优传输与流匹配"]
63["Flow Matching"] --> 62["最优传输与流匹配"]
64["拉格朗日乘子法：一般形式与完整推导"] --> 45["广义特征值问题（GEP）"]
65["矩阵微分演算"] --> 45["广义特征值问题（GEP）"]
66["Cholesky 分解"] --> 45["广义特征值问题（GEP）"]
68["慢特征分析（SFA）"] --> 67["时间滞后独立成分分析（TICA）"]
70["Dirac分布"] --> 69["傅里叶变换"]
37["深度生成模型导论"] --> 55["Score-Based Diffusion"]
48["时间反演与概率流"] --> 55["Score-Based Diffusion"]
56["强化学习"] --> 71["PPO (Proximal Policy Optimization)"]
63["Flow Matching"] --> 72["损失指导的流匹配"]
54["条件扩散与引导"] --> 72["损失指导的流匹配"]
38["机器学习的分类"] --> 47["模型轻量化"]
55["Score-Based Diffusion"] --> 73["去噪分数匹配的等价性"]
57["Neural ODE"] --> 63["Flow Matching"]
74["多维切比雪夫不等式"] --> 63["Flow Matching"]
54["条件扩散与引导"] --> 51["Diffusion Inpainting(1)"]
76["平方可积"] --> 75["伊藤积分"]
60["高斯分布"] --> 75["伊藤积分"]
37["深度生成模型导论"] --> 58["Normalizing Flows"]
44["广义 Rayleigh 商（Generalized Rayleigh Quotient）"] --> 68["慢特征分析（SFA）"]
76["平方可积"] --> 68["慢特征分析（SFA）"]
47["模型轻量化"] --> 77["quantization"]
79["群论(群作用)"] --> 78["SE(3)"]
63["Flow Matching"] --> 80["扩散与流匹配"]
55["Score-Based Diffusion"] --> 80["扩散与流匹配"]
39["posterior mean"] --> 80["扩散与流匹配"]
82["policy"] --> 81["tool-audit"]
82["policy"] --> 83["Graph 与 Policy 解耦设计"]
85["agent基本概念"] --> 84["提示词组织方式"]
84["提示词组织方式"] --> 82["policy"]
87["剩余价值转化为资本"] --> 86["资本主义积累的一般规律"]
88["简单再生产"] --> 87["剩余价值转化为资本"]
90["所谓原始积累"] --> 89["现代殖民理论"]
92["工作日"] --> 91["剩余价值率和剩余价值量"]
91["剩余价值率和剩余价值量"] --> 93["相对剩余价值的概念"]
2["货币代理"] --> 94["货币转化为资本"]
96["劳动过程和价值增殖过程"] --> 95["不变资本和可变资本"]
98["绝对剩余价值和相对剩余价值"] --> 97["劳动力价格和剩余价值的量的变化"]
100["计时工资"] --> 99["计件工资"]
101["机器和大工业"] --> 98["绝对剩余价值和相对剩余价值"]
93["相对剩余价值的概念"] --> 102["协作"]
86["资本主义积累的一般规律"] --> 90["所谓原始积累"]
94["货币转化为资本"] --> 96["劳动过程和价值增殖过程"]
97["劳动力价格和剩余价值的量的变化"] --> 103["剩余价值率的各种公式"]
104["劳动力的价值或价格转化为工资"] --> 100["计时工资"]
105["剩余价值率"] --> 92["工作日"]
99["计件工资"] --> 106["工资的国民差异"]
95["不变资本和可变资本"] --> 105["剩余价值率"]
106["工资的国民差异"] --> 88["简单再生产"]
102["协作"] --> 107["分工和工场手工业"]
109["商品"] --> 108["交换过程"]
89["现代殖民理论"] --> 110["资本论-第一卷(代理)"]
108["交换过程"] --> 26["货币或商品流通"]
107["分工和工场手工业"] --> 101["机器和大工业"]
103["剩余价值率的各种公式"] --> 104["劳动力的价值或价格转化为工资"]
112["可变资本的周转"] --> 111["剩余价值的流通"]
114["预付资本的总周转"] --> 113["劳动期间"]
116["生产时间"] --> 115["流通时间"]
115["流通时间"] --> 117["周转时间对预付资本量的影响"]
110["资本论-第一卷(代理)"] --> 118["资本形态变化及其循环"]
120["周转时间和周转次数"] --> 119["固定资本和流动资本"]
119["固定资本和流动资本"] --> 114["预付资本的总周转"]
118["资本形态变化及其循环"] --> 120["周转时间和周转次数"]
113["劳动期间"] --> 116["生产时间"]
117["周转时间对预付资本量的影响"] --> 112["可变资本的周转"]
122["limit of functions"] --> 121["连续函数实例"]
123["乘积度量空间与积拓扑"] --> 121["连续函数实例"]
125["向量空间(赋范向量空间)"] --> 124["无穷小"]
122["limit of functions"] --> 124["无穷小"]
127["Banach 代数上的级数"] --> 126["Banach代数上的指数"]
129["derivative"] --> 128["微分中值定理"]
131["向量空间(内积空间)"] --> 130["复数上的内积"]
123["乘积度量空间与积拓扑"] --> 130["复数上的内积"]
133["拓展实数域上的点集收敛"] --> 132["非负级数"]
125["向量空间(赋范向量空间)"] --> 134["有限维赋范线性空间"]
125["向量空间(赋范向量空间)"] --> 135["范数"]
137["代数"] --> 136["Rn与代数与格"]
138["格"] --> 136["Rn与代数与格"]
134["有限维赋范线性空间"] --> 136["Rn与代数与格"]
140["实数域上的实数幂"] --> 139["Hölder 不等式"]
141["一些标准的导数"] --> 139["Hölder 不等式"]
142["复数构造"] --> 139["Hölder 不等式"]
143["Lebesgue 积分（L积分）"] --> 139["Hölder 不等式"]
124["无穷小"] --> 129["derivative"]
133["拓展实数域上的点集收敛"] --> 122["limit of functions"]
143["Lebesgue 积分（L积分）"] --> 76["平方可积"]
144["实数构造"] --> 133["拓展实数域上的点集收敛"]
145["一些标准的极限"] --> 140["实数域上的实数幂"]
125["向量空间(赋范向量空间)"] --> 146["赋范向量空间上的级数"]
147["级数"] --> 146["赋范向量空间上的级数"]
128["微分中值定理"] --> 141["一些标准的导数"]
126["Banach代数上的指数"] --> 141["一些标准的导数"]
147["级数"] --> 148["一些标准的级数"]
149["实数"] --> 142["复数构造"]
143["Lebesgue 积分（L积分）"] --> 150["复值可测函数的L积分"]
132["非负级数"] --> 147["级数"]
124["无穷小"] --> 151["Fréchet导数"]
131["向量空间(内积空间)"] --> 151["Fréchet导数"]
146["赋范向量空间上的级数"] --> 127["Banach 代数上的级数"]
137["代数"] --> 127["Banach 代数上的级数"]
148["一些标准的级数"] --> 127["Banach 代数上的级数"]
152["拓展实数域(广义实数)"] --> 144["实数构造"]
140["实数域上的实数幂"] --> 153["实数(代理)"]
155["度量空间"] --> 154["函数序列"]
156["Stieltjes积分"] --> 154["函数序列"]
154["函数序列"] --> 157["Stone–Weierstrass定理"]
133["拓展实数域上的点集收敛"] --> 145["一些标准的极限"]
159["事件或事件类的独立性"] --> 158["随机变量或随机变量族的独立性"]
160["测度论代理"] --> 159["事件或事件类的独立性"]
162["一阶逻辑"] --> 161["模型论"]
163["命题逻辑演算"] --> 162["一阶逻辑"]
164["命题逻辑"] --> 163["命题逻辑演算"]
162["一阶逻辑"] --> 165["一阶逻辑演算"]
166["朴素集合论(代理)"] --> 164["命题逻辑"]
168["向量空间"] --> 167["对偶空间"]
169["拓扑向量空间"] --> 167["对偶空间"]
171["环论(二)"] --> 170["环论(商域)"]
125["向量空间(赋范向量空间)"] --> 131["向量空间(内积空间)"]
142["复数构造"] --> 131["向量空间(内积空间)"]
173["朴素集合论(一)"] --> 172["二元运算"]
166["朴素集合论(代理)"] --> 174["群论(二)"]
176["域论(域拓展)"] --> 175["形式导数"]
174["群论(二)"] --> 177["群论(杂)"]
178["群论(循环群)"] --> 177["群论(杂)"]
180["群论(一)"] --> 179["环论(一)"]
182["向量空间的商空间"] --> 181["向量空间的内部直和分解"]
131["向量空间(内积空间)"] --> 181["向量空间的内部直和分解"]
184["环论(有限环)"] --> 183["环论(杂)"]
185["环论(多项式环)"] --> 183["环论(杂)"]
172["二元运算"] --> 186["同态映射"]
188["域论(有限域)"] --> 187["Galois Theory"]
178["群论(循环群)"] --> 184["环论(有限环)"]
190["初等数论"] --> 189["群论(置换群)"]
169["拓扑向量空间"] --> 191["抽象导数"]
168["向量空间"] --> 125["向量空间(赋范向量空间)"]
192["域论(带绝对值的域)"] --> 125["向量空间(赋范向量空间)"]
155["度量空间"] --> 125["向量空间(赋范向量空间)"]
168["向量空间"] --> 193["函数空间"]
169["拓扑向量空间"] --> 193["函数空间"]
194["点集拓扑(代理)"] --> 169["拓扑向量空间"]
175["形式导数"] --> 188["域论(有限域)"]
125["向量空间(赋范向量空间)"] --> 138["格"]
166["朴素集合论(代理)"] --> 195["群论(幂运算)"]
179["环论(一)"] --> 192["域论(带绝对值的域)"]
125["向量空间(赋范向量空间)"] --> 137["代数"]
168["向量空间"] --> 182["向量空间的商空间"]
174["群论(二)"] --> 196["群论(高等群论)"]
171["环论(二)"] --> 185["环论(多项式环)"]
183["环论(杂)"] --> 176["域论(域拓展)"]
168["向量空间"] --> 176["域论(域拓展)"]
174["群论(二)"] --> 168["向量空间"]
197["自然数"] --> 180["群论(一)"]
172["二元运算"] --> 180["群论(一)"]
179["环论(一)"] --> 198["环论(有序环)"]
79["群论(群作用)"] --> 199["群表示"]
181["向量空间的内部直和分解"] --> 199["群表示"]
195["群论(幂运算)"] --> 200["环论(幂运算)"]
195["群论(幂运算)"] --> 178["群论(循环群)"]
174["群论(二)"] --> 79["群论(群作用)"]
189["群论(置换群)"] --> 79["群论(群作用)"]
200["环论(幂运算)"] --> 201["环论(二项式定理)"]
179["环论(一)"] --> 171["环论(二)"]
186["同态映射"] --> 171["环论(二)"]
174["群论(二)"] --> 202["群论(群列)"]
204["svd"] --> 203["伪逆"]
181["向量空间的内部直和分解"] --> 203["伪逆"]
206["matrix(代理)"] --> 205["Rank"]
207["矩阵乘法"] --> 206["matrix(代理)"]
168["向量空间"] --> 208["Matrix"]
189["群论(置换群)"] --> 208["Matrix"]
205["Rank"] --> 209["Diagonalization"]
208["Matrix"] --> 207["矩阵乘法"]
210["向量范数与矩阵范数"] --> 204["svd"]
209["Diagonalization"] --> 210["向量范数与矩阵范数"]
125["向量空间(赋范向量空间)"] --> 210["向量范数与矩阵范数"]
211["计数原理"] --> 166["朴素集合论(代理)"]
212["朴素集合论(二)"] --> 211["计数原理"]
173["朴素集合论(一)"] --> 213["Zorn's Lemma (佐恩引理)"]
190["初等数论"] --> 212["朴素集合论(二)"]
214["整数"] --> 190["初等数论"]
215["紧空间"] --> 194["点集拓扑(代理)"]
216["连通空间"] --> 194["点集拓扑(代理)"]
217["乘积空间"] --> 194["点集拓扑(代理)"]
218["序拓扑"] --> 194["点集拓扑(代理)"]
219["拓扑空间"] --> 217["乘积空间"]
166["朴素集合论(代理)"] --> 219["拓扑空间"]
213["Zorn's Lemma (佐恩引理)"] --> 219["拓扑空间"]
219["拓扑空间"] --> 220["子空间"]
221["连续映射"] --> 215["紧空间"]
144["实数构造"] --> 155["度量空间"]
194["点集拓扑(代理)"] --> 155["度量空间"]
155["度量空间"] --> 123["乘积度量空间与积拓扑"]
221["连续映射"] --> 216["连通空间"]
219["拓扑空间"] --> 218["序拓扑"]
220["子空间"] --> 221["连续映射"]
219["拓扑空间"] --> 222["集类"]
224["分布函数的类型及分解"] --> 223["一维连续分布的例子"]
156["Stieltjes积分"] --> 225["符号测度与 Hahn-Jordan 分解"]
227["绝对连续与Radon-Nikodým定理"] --> 226["相互奇异与Lebesgue分解定理"]
222["集类"] --> 228["可测映射"]
228["可测映射"] --> 229["可测函数"]
133["拓展实数域上的点集收敛"] --> 229["可测函数"]
230["与R相关的Borel集"] --> 229["可测函数"]
232["随机变量-像测度与概率分布"] --> 231["几乎处处收敛和依测度收敛"]
234["测度"] --> 233["Lebesgue-Stieltjes测度"]
235["semi-ring (in measure theory)"] --> 233["Lebesgue-Stieltjes测度"]
229["可测函数"] --> 232["随机变量-像测度与概率分布"]
234["测度"] --> 232["随机变量-像测度与概率分布"]
226["相互奇异与Lebesgue分解定理"] --> 224["分布函数的类型及分解"]
222["集类"] --> 235["semi-ring (in measure theory)"]
222["集类"] --> 230["与R相关的Borel集"]
218["序拓扑"] --> 230["与R相关的Borel集"]
228["可测映射"] --> 236["积空间sigma代数"]
143["Lebesgue 积分（L积分）"] --> 237["三大积分收敛定理"]
222["集类"] --> 234["测度"]
224["分布函数的类型及分解"] --> 238["一维离散分布的例子"]
233["Lebesgue-Stieltjes测度"] --> 239["Lebesgue 测度"]
237["三大积分收敛定理"] --> 156["Stieltjes积分"]
239["Lebesgue 测度"] --> 156["Stieltjes积分"]
231["几乎处处收敛和依测度收敛"] --> 143["Lebesgue 积分（L积分）"]
225["符号测度与 Hahn-Jordan 分解"] --> 227["绝对连续与Radon-Nikodým定理"]
240["有理数"] --> 149["实数"]
201["环论(二项式定理)"] --> 149["实数"]
170["环论(商域)"] --> 240["有理数"]
166["朴素集合论(代理)"] --> 240["有理数"]
171["环论(二)"] --> 214["整数"]
198["环论(有序环)"] --> 214["整数"]
173["朴素集合论(一)"] --> 197["自然数"]
149["实数"] --> 152["拓展实数域(广义实数)"]
131["向量空间(内积空间)"] --> 241["derivative"]
167["对偶空间"] --> 70["Dirac分布"]
193["函数空间"] --> 70["Dirac分布"]
60["高斯分布"] --> 242["联合高斯"]
221["连续映射"] --> 243["光滑流形预备"]
220["子空间"] --> 244["smooth manifold（光滑流形）"]
246["范畴"] --> 245["直积与直和"]
click 0 "/stories/foreign-exchange" "外汇"
click 1 "/stories/financial-trading" "金融交易"
click 2 "/stories/money-proxy" "货币代理"
click 3 "/stories/child" "孩子"
click 4 "/stories/love" "爱"
click 5 "/stories/labor" "劳动"
click 6 "/stories/critique-of-pure-reason" "纯粹理性批判"
click 7 "/stories/absolute-spirit" "绝对精神"
click 8 "/stories/change" "变化"
click 9 "/stories/stubbornness" "固执"
click 10 "/stories/happiness" "幸福"
click 11 "/stories/world-as-will-and-representation" "作为意志和表象的世界"
click 12 "/stories/love-and-happiness" "爱与幸福"
click 13 "/stories/price" "价格"
click 14 "/stories/political-institutions" "政治机构"
click 15 "/stories/money-and-administration" "货币与行政"
click 16 "/stories/pain" "痛苦"
click 17 "/stories/expectation" "期望"
click 18 "/stories/safety" "安全"
click 19 "/stories/critique-of-practical-reason" "实践理性批判"
click 20 "/stories/the-cunning-novelist" "狡猾的小说家"
click 21 "/stories/transformation" "改变"
click 22 "/stories/tax" "税"
click 23 "/stories/ownership" "拥有"
click 24 "/stories/housing-prices" "房价"
click 25 "/stories/money" "货币"
click 26 "/stories/capital/money-or-circulation-of-commodities" "货币或商品流通"
click 27 "/stories/base-and-superstructure" "经济基础与上层建筑"
click 28 "/stories/gender-and-rights" "性别与权利"
click 29 "/stories/manuscripts-1844" "1844年经济学哲学手稿"
click 30 "/stories/sacred-narrative" "神圣叙事"
click 31 "/stories/critique-of-judgment" "判断力批判"
click 32 "/stories/safety-and-morality" "安全与道德"
click 33 "/computer/netbird-reverse-proxy" "netbird reverse proxy"
click 34 "/computer/netbird" "netbird 服务器搭建"
click 35 "/computer/complexity-classes" "复杂类"
click 36 "/computer/turing-machine" "Turing machine"
click 37 "/machine-learning/generative-model-introduction" "深度生成模型导论"
click 38 "/machine-learning/taxonomy-of-machine-learning" "机器学习的分类"
click 39 "/machine-learning/posterior-mean" "posterior mean"
click 40 "/machine-learning/linear-gaussian-diffusion" "线性高斯扩散"
click 41 "/machine-learning/vq-vae" "VQ-VAE"
click 42 "/machine-learning/vae" "变分自编码器"
click 43 "/machine-learning/straight-through-estimator" "Straight-Through Estimator"
click 44 "/machine-learning/generalized-rayleigh-quotient" "广义 Rayleigh 商（Generalized Rayleigh Quotient）"
click 45 "/machine-learning/generalized-eigenvalues" "广义特征值问题（GEP）"
click 46 "/machine-learning/knowledge-distillation" "知识蒸馏"
click 47 "/machine-learning/llm-compression" "模型轻量化"
click 48 "/machine-learning/time-reversal-and-probability-flow" "时间反演与概率流"
click 49 "/machine-learning/probability-evolution-equation" "概率演化方程"
click 50 "/machine-learning/repaint" "RePaint"
click 51 "/machine-learning/diffusion-inpainting" "Diffusion Inpainting(1)"
click 52 "/machine-learning/optimal-transport" "最优传输"
click 53 "/machine-learning/linear-programming" "线性规划"
click 54 "/machine-learning/conditional-diffusion" "条件扩散与引导"
click 55 "/machine-learning/score-based-diffusion" "Score-Based Diffusion"
click 56 "/machine-learning/reinforcement-learning" "强化学习"
click 57 "/machine-learning/neural-ode" "Neural ODE"
click 58 "/machine-learning/normalizing-flow" "Normalizing Flows"
click 59 "/machine-learning/ddpm" "去噪扩散概率模型 (DDPM)"
click 60 "/machine-learning/gaussian-distribution" "高斯分布"
click 61 "/machine-learning/dps" "Diffusion Posterior Sampling (DPS)"
click 62 "/machine-learning/ot-fm" "最优传输与流匹配"
click 63 "/machine-learning/flow-matching" "Flow Matching"
click 64 "/machine-learning/lagrange-multipliers" "拉格朗日乘子法：一般形式与完整推导"
click 65 "/machine-learning/matrix-differential-calculus" "矩阵微分演算"
click 66 "/machine-learning/matrix-decompositions/cholesky-decomposition" "Cholesky 分解"
click 67 "/machine-learning/tica" "时间滞后独立成分分析（TICA）"
click 68 "/machine-learning/sfa" "慢特征分析（SFA）"
click 69 "/machine-learning/fourier" "傅里叶变换"
click 70 "/misc/probability/dirac-distribution" "Dirac分布"
click 71 "/machine-learning/ppo" "PPO (Proximal Policy Optimization)"
click 72 "/machine-learning/lgfm" "损失指导的流匹配"
click 73 "/machine-learning/dsm" "去噪分数匹配的等价性"
click 74 "/machine-learning/chebyshev-inequality" "多维切比雪夫不等式"
click 75 "/machine-learning/ito-integral" "伊藤积分"
click 76 "/math/analysis/square-integrable" "平方可积"
click 77 "/machine-learning/quantization" "quantization"
click 78 "/machine-learning/se3" "SE(3)"
click 79 "/math/abstract-algebra/group-actions" "群论(群作用)"
click 80 "/machine-learning/diffusion-fm" "扩散与流匹配"
click 81 "/computer/agent/tool-audit" "tool-audit"
click 82 "/computer/agent/policy" "policy"
click 83 "/computer/agent/graph-policy-decoupling" "Graph 与 Policy 解耦设计"
click 84 "/computer/agent/prompt-organization" "提示词组织方式"
click 85 "/computer/agent/agent-basics" "agent基本概念"
click 86 "/stories/capital/general-law-of-capitalist-accumulation" "资本主义积累的一般规律"
click 87 "/stories/capital/conversion-of-surplus-value-into-capital" "剩余价值转化为资本"
click 88 "/stories/capital/simple-reproduction" "简单再生产"
click 89 "/stories/capital/modern-theory-of-colonization" "现代殖民理论"
click 90 "/stories/capital/so-called-primitive-accumulation" "所谓原始积累"
click 91 "/stories/capital/rate-and-mass-of-surplus-value" "剩余价值率和剩余价值量"
click 92 "/stories/capital/working-day" "工作日"
click 93 "/stories/capital/concept-of-relative-surplus-value" "相对剩余价值的概念"
click 94 "/stories/capital/transformation-of-money-into-capital" "货币转化为资本"
click 95 "/stories/capital/constant-and-variable-capital" "不变资本和可变资本"
click 96 "/stories/capital/labour-process-and-valorization" "劳动过程和价值增殖过程"
click 97 "/stories/capital/changes-in-price-of-labour-power-and-surplus-value" "劳动力价格和剩余价值的量的变化"
click 98 "/stories/capital/absolute-and-relative-surplus-value" "绝对剩余价值和相对剩余价值"
click 99 "/stories/capital/piece-wages" "计件工资"
click 100 "/stories/capital/time-wages" "计时工资"
click 101 "/stories/capital/machinery-and-modern-industry" "机器和大工业"
click 102 "/stories/capital/cooperation" "协作"
click 103 "/stories/capital/formulas-for-the-rate-of-surplus-value" "剩余价值率的各种公式"
click 104 "/stories/capital/transformation-of-value-of-labour-power-into-wages" "劳动力的价值或价格转化为工资"
click 105 "/stories/capital/rate-of-surplus-value" "剩余价值率"
click 106 "/stories/capital/national-differences-of-wages" "工资的国民差异"
click 107 "/stories/capital/division-of-labour-and-manufacture" "分工和工场手工业"
click 108 "/stories/capital/exchange" "交换过程"
click 109 "/stories/capital/commodities" "商品"
click 110 "/stories/capital/capital-vol-1-proxy" "资本论-第一卷(代理)"
click 111 "/stories/capital-vol-2/circulation-of-surplus-value" "剩余价值的流通"
click 112 "/stories/capital-vol-2/turnover-of-variable-capital" "可变资本的周转"
click 113 "/stories/capital-vol-2/working-period" "劳动期间"
click 114 "/stories/capital-vol-2/total-turnover-of-advanced-capital" "预付资本的总周转"
click 115 "/stories/capital-vol-2/circulation-time" "流通时间"
click 116 "/stories/capital-vol-2/production-time" "生产时间"
click 117 "/stories/capital-vol-2/effect-of-turnover-time-on-advanced-capital" "周转时间对预付资本量的影响"
click 118 "/stories/capital-vol-2/metamorphoses-of-capital-and-their-circuit" "资本形态变化及其循环"
click 119 "/stories/capital-vol-2/fixed-and-circulating-capital" "固定资本和流动资本"
click 120 "/stories/capital-vol-2/turnover-time-and-number-of-turnovers" "周转时间和周转次数"
click 121 "/math/analysis/continuous-functions" "连续函数实例"
click 122 "/math/analysis/function-limit" "limit of functions"
click 123 "/math/point-set-topology/product-metric-space" "乘积度量空间与积拓扑"
click 124 "/math/analysis/infinitesimals" "无穷小"
click 125 "/math/abstract-algebra/normed-vector-spaces" "向量空间(赋范向量空间)"
click 126 "/math/analysis/exponential-on-banach-algebras" "Banach代数上的指数"
click 127 "/math/analysis/series-on-banach-algebras" "Banach 代数上的级数"
click 128 "/math/analysis/mean-value-theorem" "微分中值定理"
click 129 "/math/analysis/derivatives" "derivative"
click 130 "/math/analysis/complex-inner-product" "复数上的内积"
click 131 "/math/abstract-algebra/inner-product-spaces" "向量空间(内积空间)"
click 132 "/math/analysis/nonnegative-series" "非负级数"
click 133 "/math/analysis/convergence" "拓展实数域上的点集收敛"
click 134 "/math/analysis/finite-dimensional-normed-spaces" "有限维赋范线性空间"
click 135 "/math/analysis/norms" "范数"
click 136 "/math/analysis/rn-algebra-lattice" "Rn与代数与格"
click 137 "/math/abstract-algebra/algebras" "代数"
click 138 "/math/abstract-algebra/lattices" "格"
click 139 "/math/analysis/holder-inequality" "Hölder 不等式"
click 140 "/math/analysis/real-powers" "实数域上的实数幂"
click 141 "/math/analysis/standard-derivatives" "一些标准的导数"
click 142 "/math/analysis/complex-number" "复数构造"
click 143 "/math/measure-theory/l-integral" "Lebesgue 积分（L积分）"
click 144 "/math/analysis/real-number" "实数构造"
click 145 "/math/analysis/standard-limits" "一些标准的极限"
click 146 "/math/analysis/series-on-normed-vector-spaces" "赋范向量空间上的级数"
click 147 "/math/analysis/series" "级数"
click 148 "/math/analysis/standard-series" "一些标准的级数"
click 149 "/math/analysis/construction-of-reals/real-numbers" "实数"
click 150 "/math/analysis/l-integral-of-complex-measurable-functions" "复值可测函数的L积分"
click 151 "/math/analysis/frechet-derivative" "Fréchet导数"
click 152 "/math/analysis/construction-of-reals/extended-real-numbers" "拓展实数域(广义实数)"
click 153 "/math/analysis/real-numbers-proxy" "实数(代理)"
click 154 "/math/analysis/function-sequences" "函数序列"
click 155 "/math/point-set-topology/metric-spaces" "度量空间"
click 156 "/math/measure-theory/s-integral" "Stieltjes积分"
click 157 "/math/analysis/stone-weierstrass" "Stone–Weierstrass定理"
click 158 "/math/probability/independence-of-random-variables" "随机变量或随机变量族的独立性"
click 159 "/math/probability/independence-of-events" "事件或事件类的独立性"
click 160 "/math/measure-theory/measure-theory-proxy" "测度论代理"
click 161 "/math/mathematical-logic/model-theory" "模型论"
click 162 "/math/mathematical-logic/first-order-logic" "一阶逻辑"
click 163 "/math/mathematical-logic/propositional-calculus" "命题逻辑演算"
click 164 "/math/mathematical-logic/propositional-logic" "命题逻辑"
click 165 "/math/mathematical-logic/first-order-calculus" "一阶逻辑演算"
click 166 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
click 167 "/math/abstract-algebra/dual-spaces" "对偶空间"
click 168 "/math/abstract-algebra/vector-spaces" "向量空间"
click 169 "/math/abstract-algebra/topological-vector-spaces" "拓扑向量空间"
click 170 "/math/abstract-algebra/fraction-fields" "环论(商域)"
click 171 "/math/abstract-algebra/ring-theory-2" "环论(二)"
click 172 "/math/abstract-algebra/binary-operations" "二元运算"
click 173 "/math/naive-set-theory/naive-set-theory-1" "朴素集合论(一)"
click 174 "/math/abstract-algebra/group-theory-2" "群论(二)"
click 175 "/math/abstract-algebra/formal-derivatives" "形式导数"
click 176 "/math/abstract-algebra/field-extensions" "域论(域拓展)"
click 177 "/math/abstract-algebra/group-theory-misc" "群论(杂)"
click 178 "/math/abstract-algebra/cyclic-groups" "群论(循环群)"
click 179 "/math/abstract-algebra/ring-theory-1" "环论(一)"
click 180 "/math/abstract-algebra/group-theory-1" "群论(一)"
click 181 "/math/abstract-algebra/internal-direct-sum" "向量空间的内部直和分解"
click 182 "/math/abstract-algebra/quotient-spaces" "向量空间的商空间"
click 183 "/math/abstract-algebra/ring-theory-misc" "环论(杂)"
click 184 "/math/abstract-algebra/finite-rings" "环论(有限环)"
click 185 "/math/abstract-algebra/polynomial-rings" "环论(多项式环)"
click 186 "/math/abstract-algebra/homomorphisms" "同态映射"
click 187 "/math/abstract-algebra/galois" "Galois Theory"
click 188 "/math/abstract-algebra/finite-fields" "域论(有限域)"
click 189 "/math/abstract-algebra/permutation-groups" "群论(置换群)"
click 190 "/math/naive-set-theory/elementary-number-theory" "初等数论"
click 191 "/math/abstract-algebra/abstract-derivatives" "抽象导数"
click 192 "/math/abstract-algebra/fields-with-absolute-value" "域论(带绝对值的域)"
click 193 "/math/abstract-algebra/function-spaces" "函数空间"
click 194 "/math/point-set-topology/point-set-topology-proxy" "点集拓扑(代理)"
click 195 "/math/abstract-algebra/group-powers" "群论(幂运算)"
click 196 "/math/abstract-algebra/advanced-group-theory" "群论(高等群论)"
click 197 "/math/analysis/construction-of-reals/natural-numbers" "自然数"
click 198 "/math/abstract-algebra/ordered-rings" "环论(有序环)"
click 199 "/math/abstract-algebra/group-representations" "群表示"
click 200 "/math/abstract-algebra/ring-powers" "环论(幂运算)"
click 201 "/math/abstract-algebra/binomial-theorem-in-rings" "环论(二项式定理)"
click 202 "/math/abstract-algebra/group-series" "群论(群列)"
click 203 "/math/linear-algebra/pseudoinverse" "伪逆"
click 204 "/math/linear-algebra/svd" "svd"
click 205 "/math/linear-algebra/rank" "Rank"
click 206 "/math/linear-algebra/matrix-proxy" "matrix(代理)"
click 207 "/math/linear-algebra/matrix-multiplication" "矩阵乘法"
click 208 "/math/linear-algebra/matrix" "Matrix"
click 209 "/math/linear-algebra/diagonalization" "Diagonalization"
click 210 "/math/linear-algebra/norm" "向量范数与矩阵范数"
click 211 "/math/naive-set-theory/counting-principles" "计数原理"
click 212 "/math/naive-set-theory/naive-set-theory-2" "朴素集合论(二)"
click 213 "/math/naive-set-theory/zorn-lemma" "Zorn's Lemma (佐恩引理)"
click 214 "/math/analysis/construction-of-reals/integers" "整数"
click 215 "/math/point-set-topology/compact-spaces" "紧空间"
click 216 "/math/point-set-topology/connected-spaces" "连通空间"
click 217 "/math/point-set-topology/product-spaces" "乘积空间"
click 218 "/math/point-set-topology/order-topology" "序拓扑"
click 219 "/math/point-set-topology/topological-spaces" "拓扑空间"
click 220 "/math/point-set-topology/subspaces" "子空间"
click 221 "/math/point-set-topology/continuous-maps" "连续映射"
click 222 "/math/measure-theory/class-of-sets" "集类"
click 223 "/math/measure-theory/one-dimensional-continuous-distributions" "一维连续分布的例子"
click 224 "/math/measure-theory/distribution-function-types-and-decomposition" "分布函数的类型及分解"
click 225 "/math/measure-theory/signed-measures" "符号测度与 Hahn-Jordan 分解"
click 226 "/math/measure-theory/mutually-singular-and-lebesgue-decomposition" "相互奇异与Lebesgue分解定理"
click 227 "/math/measure-theory/radon-nikodym-theorem" "绝对连续与Radon-Nikodým定理"
click 228 "/math/measure-theory/measurable-mapping" "可测映射"
click 229 "/math/measure-theory/measurable-function" "可测函数"
click 230 "/math/measure-theory/borel-sets-on-r" "与R相关的Borel集"
click 231 "/math/measure-theory/almost-everywhere-and-measure-convergence" "几乎处处收敛和依测度收敛"
click 232 "/math/measure-theory/random-element" "随机变量-像测度与概率分布"
click 233 "/math/measure-theory/l-s-measure" "Lebesgue-Stieltjes测度"
click 234 "/math/measure-theory/measure" "测度"
click 235 "/math/measure-theory/semi-ring" "semi-ring (in measure theory)"
click 236 "/math/measure-theory/product-sigma-algebra" "积空间sigma代数"
click 237 "/math/measure-theory/integral-convergence-theorems" "三大积分收敛定理"
click 238 "/math/measure-theory/one-dimensional-discrete-distributions" "一维离散分布的例子"
click 239 "/math/measure-theory/l-measure" "Lebesgue 测度"
click 240 "/math/analysis/construction-of-reals/rational-numbers" "有理数"
click 241 "/misc/complex-analysis/derivative" "derivative"
click 242 "/misc/probability/joint-gaussian" "联合高斯"
click 243 "/misc/manifolds/prepare" "光滑流形预备"
click 244 "/misc/manifolds/smooth-manifold" "smooth manifold（光滑流形）"
click 245 "/misc/category-theory/direct-sum-and-product" "直积与直和"
click 246 "/misc/category-theory/categories" "范畴"
```