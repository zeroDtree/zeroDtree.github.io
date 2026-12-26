```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["limit of functions"] --> 0["连续函数实例"]
2["乘积度量空间与积拓扑"] --> 0["连续函数实例"]
4["向量空间(赋范向量空间)"] --> 3["无穷小"]
1["limit of functions"] --> 3["无穷小"]
6["Banach 代数上的级数"] --> 5["Banach代数上的指数"]
8["derivative"] --> 7["微分中值定理"]
10["向量空间(内积空间)"] --> 9["复数上的内积"]
2["乘积度量空间与积拓扑"] --> 9["复数上的内积"]
12["拓展实数域上的点集收敛"] --> 11["非负级数"]
14["Fréchet导数"] --> 13["梯度"]
15["Hilbert 空间"] --> 13["梯度"]
4["向量空间(赋范向量空间)"] --> 16["有限维赋范线性空间"]
4["向量空间(赋范向量空间)"] --> 17["范数"]
19["代数"] --> 18["Rn与代数与格"]
20["格"] --> 18["Rn与代数与格"]
16["有限维赋范线性空间"] --> 18["Rn与代数与格"]
22["实数域上的实数幂"] --> 21["Hölder 不等式"]
23["一些标准的导数"] --> 21["Hölder 不等式"]
24["Lebesgue 积分（L积分）"] --> 21["Hölder 不等式"]
13["梯度"] --> 8["derivative"]
16["有限维赋范线性空间"] --> 8["derivative"]
25["Matrix"] --> 8["derivative"]
12["拓展实数域上的点集收敛"] --> 1["limit of functions"]
24["Lebesgue 积分（L积分）"] --> 26["平方可积"]
27["实数构造"] --> 12["拓展实数域上的点集收敛"]
28["一些标准的极限"] --> 22["实数域上的实数幂"]
4["向量空间(赋范向量空间)"] --> 29["赋范向量空间上的级数"]
30["级数"] --> 29["赋范向量空间上的级数"]
7["微分中值定理"] --> 23["一些标准的导数"]
5["Banach代数上的指数"] --> 23["一些标准的导数"]
30["级数"] --> 31["一些标准的级数"]
33["实数"] --> 32["复数构造"]
24["Lebesgue 积分（L积分）"] --> 34["复值可测函数的L积分"]
11["非负级数"] --> 30["级数"]
3["无穷小"] --> 14["Fréchet导数"]
29["赋范向量空间上的级数"] --> 6["Banach 代数上的级数"]
19["代数"] --> 6["Banach 代数上的级数"]
31["一些标准的级数"] --> 6["Banach 代数上的级数"]
35["拓展实数域(广义实数)"] --> 27["实数构造"]
22["实数域上的实数幂"] --> 36["实数(代理)"]
38["度量空间"] --> 37["函数序列"]
39["Stieltjes积分"] --> 37["函数序列"]
37["函数序列"] --> 40["Stone–Weierstrass定理"]
12["拓展实数域上的点集收敛"] --> 28["一些标准的极限"]
42["事件或事件类的独立性"] --> 41["随机变量或随机变量族的独立性"]
43["测度论代理"] --> 42["事件或事件类的独立性"]
45["命题逻辑演算"] --> 44["一阶逻辑"]
46["命题逻辑"] --> 45["命题逻辑演算"]
44["一阶逻辑"] --> 47["一阶逻辑演算"]
48["朴素集合论(代理)"] --> 46["命题逻辑"]
50["向量空间"] --> 49["对偶空间"]
51["拓扑向量空间"] --> 49["对偶空间"]
53["环论(二)"] --> 52["环论(商域)"]
4["向量空间(赋范向量空间)"] --> 10["向量空间(内积空间)"]
32["复数构造"] --> 10["向量空间(内积空间)"]
55["朴素集合论(一)"] --> 54["二元运算"]
48["朴素集合论(代理)"] --> 56["群论(二)"]
58["域论(域拓展)"] --> 57["形式导数"]
56["群论(二)"] --> 59["群论(杂)"]
60["群论(循环群)"] --> 59["群论(杂)"]
62["群论(一)"] --> 61["环论(一)"]
64["向量空间的商空间"] --> 63["向量空间的内部直和分解"]
10["向量空间(内积空间)"] --> 63["向量空间的内部直和分解"]
66["环论(有限环)"] --> 65["环论(杂)"]
67["环论(多项式环)"] --> 65["环论(杂)"]
54["二元运算"] --> 68["同态映射"]
70["域论(有限域)"] --> 69["Galois Theory"]
60["群论(循环群)"] --> 66["环论(有限环)"]
72["初等数论"] --> 71["群论(置换群)"]
51["拓扑向量空间"] --> 73["抽象导数"]
50["向量空间"] --> 4["向量空间(赋范向量空间)"]
74["域论(带绝对值的域)"] --> 4["向量空间(赋范向量空间)"]
50["向量空间"] --> 75["函数空间"]
51["拓扑向量空间"] --> 75["函数空间"]
63["向量空间的内部直和分解"] --> 15["Hilbert 空间"]
76["点集拓扑(代理)"] --> 51["拓扑向量空间"]
57["形式导数"] --> 70["域论(有限域)"]
4["向量空间(赋范向量空间)"] --> 20["格"]
48["朴素集合论(代理)"] --> 77["群论(幂运算)"]
78["环论(无零因子环上的绝对值)"] --> 74["域论(带绝对值的域)"]
4["向量空间(赋范向量空间)"] --> 19["代数"]
50["向量空间"] --> 64["向量空间的商空间"]
56["群论(二)"] --> 79["群论(高等群论)"]
53["环论(二)"] --> 67["环论(多项式环)"]
65["环论(杂)"] --> 58["域论(域拓展)"]
50["向量空间"] --> 58["域论(域拓展)"]
56["群论(二)"] --> 50["向量空间"]
80["自然数"] --> 62["群论(一)"]
54["二元运算"] --> 62["群论(一)"]
61["环论(一)"] --> 81["环论(有序环)"]
83["群论(群作用)"] --> 82["群表示"]
63["向量空间的内部直和分解"] --> 82["群表示"]
77["群论(幂运算)"] --> 84["环论(幂运算)"]
77["群论(幂运算)"] --> 60["群论(循环群)"]
78["环论(无零因子环上的绝对值)"] --> 85["环论(有序环上的绝对值)"]
56["群论(二)"] --> 83["群论(群作用)"]
71["群论(置换群)"] --> 83["群论(群作用)"]
84["环论(幂运算)"] --> 86["环论(二项式定理)"]
61["环论(一)"] --> 53["环论(二)"]
68["同态映射"] --> 53["环论(二)"]
56["群论(二)"] --> 87["群论(群列)"]
38["度量空间"] --> 78["环论(无零因子环上的绝对值)"]
89["svd"] --> 88["伪逆"]
63["向量空间的内部直和分解"] --> 88["伪逆"]
91["matrix(代理)"] --> 90["Rank"]
92["矩阵乘法"] --> 91["matrix(代理)"]
50["向量空间"] --> 25["Matrix"]
71["群论(置换群)"] --> 25["Matrix"]
90["Rank"] --> 93["Diagonalization"]
25["Matrix"] --> 92["矩阵乘法"]
94["向量范数与矩阵范数"] --> 89["svd"]
93["Diagonalization"] --> 94["向量范数与矩阵范数"]
4["向量空间(赋范向量空间)"] --> 94["向量范数与矩阵范数"]
95["计数原理"] --> 48["朴素集合论(代理)"]
96["朴素集合论(二)"] --> 95["计数原理"]
55["朴素集合论(一)"] --> 97["Zorn's Lemma (佐恩引理)"]
72["初等数论"] --> 96["朴素集合论(二)"]
98["整数"] --> 72["初等数论"]
99["紧空间"] --> 76["点集拓扑(代理)"]
100["连通空间"] --> 76["点集拓扑(代理)"]
101["乘积空间"] --> 76["点集拓扑(代理)"]
102["序拓扑"] --> 76["点集拓扑(代理)"]
103["拓扑空间"] --> 101["乘积空间"]
48["朴素集合论(代理)"] --> 103["拓扑空间"]
97["Zorn's Lemma (佐恩引理)"] --> 103["拓扑空间"]
103["拓扑空间"] --> 104["子空间"]
105["连续映射"] --> 99["紧空间"]
27["实数构造"] --> 38["度量空间"]
76["点集拓扑(代理)"] --> 38["度量空间"]
38["度量空间"] --> 2["乘积度量空间与积拓扑"]
105["连续映射"] --> 100["连通空间"]
103["拓扑空间"] --> 102["序拓扑"]
104["子空间"] --> 105["连续映射"]
103["拓扑空间"] --> 106["集类"]
108["分布函数的类型及分解"] --> 107["一维连续分布的例子"]
39["Stieltjes积分"] --> 109["符号测度与 Hahn-Jordan 分解"]
111["绝对连续与Radon-Nikodým定理"] --> 110["相互奇异与Lebesgue分解定理"]
106["集类"] --> 112["可测映射"]
112["可测映射"] --> 113["可测函数"]
12["拓展实数域上的点集收敛"] --> 113["可测函数"]
114["与R相关的Borel集"] --> 113["可测函数"]
116["随机变量-像测度与概率分布"] --> 115["几乎处处收敛和依测度收敛"]
118["测度"] --> 117["Lebesgue-Stieltjes测度"]
119["semi-ring (in measure theory)"] --> 117["Lebesgue-Stieltjes测度"]
113["可测函数"] --> 116["随机变量-像测度与概率分布"]
118["测度"] --> 116["随机变量-像测度与概率分布"]
110["相互奇异与Lebesgue分解定理"] --> 108["分布函数的类型及分解"]
106["集类"] --> 119["semi-ring (in measure theory)"]
106["集类"] --> 114["与R相关的Borel集"]
102["序拓扑"] --> 114["与R相关的Borel集"]
112["可测映射"] --> 120["积空间sigma代数"]
24["Lebesgue 积分（L积分）"] --> 121["三大积分收敛定理"]
106["集类"] --> 118["测度"]
108["分布函数的类型及分解"] --> 122["一维离散分布的例子"]
117["Lebesgue-Stieltjes测度"] --> 123["Lebesgue 测度"]
121["三大积分收敛定理"] --> 39["Stieltjes积分"]
123["Lebesgue 测度"] --> 39["Stieltjes积分"]
115["几乎处处收敛和依测度收敛"] --> 24["Lebesgue 积分（L积分）"]
109["符号测度与 Hahn-Jordan 分解"] --> 111["绝对连续与Radon-Nikodým定理"]
124["有理数"] --> 33["实数"]
86["环论(二项式定理)"] --> 33["实数"]
52["环论(商域)"] --> 124["有理数"]
48["朴素集合论(代理)"] --> 124["有理数"]
53["环论(二)"] --> 98["整数"]
81["环论(有序环)"] --> 98["整数"]
55["朴素集合论(一)"] --> 80["自然数"]
33["实数"] --> 35["拓展实数域(广义实数)"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,9,17,18,21,26,34,36,40,41,47,49,59,69,73,75,79,82,85,87,88,107,120,122 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 43 root
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 55 foundationRoot
click 0 "/math/analysis/continuous-functions" "连续函数实例"
click 1 "/math/analysis/function-limit" "limit of functions"
click 2 "/math/point-set-topology/product-metric-space" "乘积度量空间与积拓扑"
click 3 "/math/analysis/infinitesimals" "无穷小"
click 4 "/math/abstract-algebra/normed-vector-spaces" "向量空间(赋范向量空间)"
click 5 "/math/analysis/exponential-on-banach-algebras" "Banach代数上的指数"
click 6 "/math/analysis/series-on-banach-algebras" "Banach 代数上的级数"
click 7 "/math/analysis/mean-value-theorem" "微分中值定理"
click 8 "/math/analysis/derivatives" "derivative"
click 9 "/math/analysis/complex-inner-product" "复数上的内积"
click 10 "/math/abstract-algebra/inner-product-spaces" "向量空间(内积空间)"
click 11 "/math/analysis/nonnegative-series" "非负级数"
click 12 "/math/analysis/convergence" "拓展实数域上的点集收敛"
click 13 "/math/analysis/gradient-hilbert" "梯度"
click 14 "/math/analysis/frechet-derivative" "Fréchet导数"
click 15 "/math/abstract-algebra/hilbert-spaces" "Hilbert 空间"
click 16 "/math/analysis/finite-dimensional-normed-spaces" "有限维赋范线性空间"
click 17 "/math/analysis/norms" "范数"
click 18 "/math/analysis/rn-algebra-lattice" "Rn与代数与格"
click 19 "/math/abstract-algebra/algebras" "代数"
click 20 "/math/abstract-algebra/lattices" "格"
click 21 "/math/analysis/holder-inequality" "Hölder 不等式"
click 22 "/math/analysis/real-powers" "实数域上的实数幂"
click 23 "/math/analysis/standard-derivatives" "一些标准的导数"
click 24 "/math/measure-theory/l-integral" "Lebesgue 积分（L积分）"
click 25 "/math/linear-algebra/matrix" "Matrix"
click 26 "/math/analysis/square-integrable" "平方可积"
click 27 "/math/analysis/real-number" "实数构造"
click 28 "/math/analysis/standard-limits" "一些标准的极限"
click 29 "/math/analysis/series-on-normed-vector-spaces" "赋范向量空间上的级数"
click 30 "/math/analysis/series" "级数"
click 31 "/math/analysis/standard-series" "一些标准的级数"
click 32 "/math/analysis/complex-number" "复数构造"
click 33 "/math/analysis/construction-of-reals/real-numbers" "实数"
click 34 "/math/analysis/l-integral-of-complex-measurable-functions" "复值可测函数的L积分"
click 35 "/math/analysis/construction-of-reals/extended-real-numbers" "拓展实数域(广义实数)"
click 36 "/math/analysis/real-numbers-proxy" "实数(代理)"
click 37 "/math/analysis/function-sequences" "函数序列"
click 38 "/math/point-set-topology/metric-spaces" "度量空间"
click 39 "/math/measure-theory/s-integral" "Stieltjes积分"
click 40 "/math/analysis/stone-weierstrass" "Stone–Weierstrass定理"
click 41 "/math/probability/independence-of-random-variables" "随机变量或随机变量族的独立性"
click 42 "/math/probability/independence-of-events" "事件或事件类的独立性"
click 43 "/math/measure-theory/measure-theory-proxy" "测度论代理"
click 44 "/math/mathematical-logic/first-order-logic" "一阶逻辑"
click 45 "/math/mathematical-logic/propositional-calculus" "命题逻辑演算"
click 46 "/math/mathematical-logic/propositional-logic" "命题逻辑"
click 47 "/math/mathematical-logic/first-order-calculus" "一阶逻辑演算"
click 48 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
click 49 "/math/abstract-algebra/dual-spaces" "对偶空间"
click 50 "/math/abstract-algebra/vector-spaces" "向量空间"
click 51 "/math/abstract-algebra/topological-vector-spaces" "拓扑向量空间"
click 52 "/math/abstract-algebra/fraction-fields" "环论(商域)"
click 53 "/math/abstract-algebra/ring-theory-2" "环论(二)"
click 54 "/math/abstract-algebra/binary-operations" "二元运算"
click 55 "/math/naive-set-theory/naive-set-theory-1" "朴素集合论(一)"
click 56 "/math/abstract-algebra/group-theory-2" "群论(二)"
click 57 "/math/abstract-algebra/formal-derivatives" "形式导数"
click 58 "/math/abstract-algebra/field-extensions" "域论(域拓展)"
click 59 "/math/abstract-algebra/group-theory-misc" "群论(杂)"
click 60 "/math/abstract-algebra/cyclic-groups" "群论(循环群)"
click 61 "/math/abstract-algebra/ring-theory-1" "环论(一)"
click 62 "/math/abstract-algebra/group-theory-1" "群论(一)"
click 63 "/math/abstract-algebra/internal-direct-sum" "向量空间的内部直和分解"
click 64 "/math/abstract-algebra/quotient-spaces" "向量空间的商空间"
click 65 "/math/abstract-algebra/ring-theory-misc" "环论(杂)"
click 66 "/math/abstract-algebra/finite-rings" "环论(有限环)"
click 67 "/math/abstract-algebra/polynomial-rings" "环论(多项式环)"
click 68 "/math/abstract-algebra/homomorphisms" "同态映射"
click 69 "/math/abstract-algebra/galois" "Galois Theory"
click 70 "/math/abstract-algebra/finite-fields" "域论(有限域)"
click 71 "/math/abstract-algebra/permutation-groups" "群论(置换群)"
click 72 "/math/naive-set-theory/elementary-number-theory" "初等数论"
click 73 "/math/abstract-algebra/abstract-derivatives" "抽象导数"
click 74 "/math/abstract-algebra/fields-with-absolute-value" "域论(带绝对值的域)"
click 75 "/math/abstract-algebra/function-spaces" "函数空间"
click 76 "/math/point-set-topology/point-set-topology-proxy" "点集拓扑(代理)"
click 77 "/math/abstract-algebra/group-powers" "群论(幂运算)"
click 78 "/math/abstract-algebra/absolute-values-on-rings-without-zero-divisors" "环论(无零因子环上的绝对值)"
click 79 "/math/abstract-algebra/advanced-group-theory" "群论(高等群论)"
click 80 "/math/analysis/construction-of-reals/natural-numbers" "自然数"
click 81 "/math/abstract-algebra/ordered-rings" "环论(有序环)"
click 82 "/math/abstract-algebra/group-representations" "群表示"
click 83 "/math/abstract-algebra/group-actions" "群论(群作用)"
click 84 "/math/abstract-algebra/ring-powers" "环论(幂运算)"
click 85 "/math/abstract-algebra/absolute-values-on-ordered-rings" "环论(有序环上的绝对值)"
click 86 "/math/abstract-algebra/binomial-theorem-in-rings" "环论(二项式定理)"
click 87 "/math/abstract-algebra/group-series" "群论(群列)"
click 88 "/math/linear-algebra/pseudoinverse" "伪逆"
click 89 "/math/linear-algebra/svd" "svd"
click 90 "/math/linear-algebra/rank" "Rank"
click 91 "/math/linear-algebra/matrix-proxy" "matrix(代理)"
click 92 "/math/linear-algebra/matrix-multiplication" "矩阵乘法"
click 93 "/math/linear-algebra/diagonalization" "Diagonalization"
click 94 "/math/linear-algebra/norm" "向量范数与矩阵范数"
click 95 "/math/naive-set-theory/counting-principles" "计数原理"
click 96 "/math/naive-set-theory/naive-set-theory-2" "朴素集合论(二)"
click 97 "/math/naive-set-theory/zorn-lemma" "Zorn's Lemma (佐恩引理)"
click 98 "/math/analysis/construction-of-reals/integers" "整数"
click 99 "/math/point-set-topology/compact-spaces" "紧空间"
click 100 "/math/point-set-topology/connected-spaces" "连通空间"
click 101 "/math/point-set-topology/product-spaces" "乘积空间"
click 102 "/math/point-set-topology/order-topology" "序拓扑"
click 103 "/math/point-set-topology/topological-spaces" "拓扑空间"
click 104 "/math/point-set-topology/subspaces" "子空间"
click 105 "/math/point-set-topology/continuous-maps" "连续映射"
click 106 "/math/measure-theory/class-of-sets" "集类"
click 107 "/math/measure-theory/one-dimensional-continuous-distributions" "一维连续分布的例子"
click 108 "/math/measure-theory/distribution-function-types-and-decomposition" "分布函数的类型及分解"
click 109 "/math/measure-theory/signed-measures" "符号测度与 Hahn-Jordan 分解"
click 110 "/math/measure-theory/mutually-singular-and-lebesgue-decomposition" "相互奇异与Lebesgue分解定理"
click 111 "/math/measure-theory/radon-nikodym-theorem" "绝对连续与Radon-Nikodým定理"
click 112 "/math/measure-theory/measurable-mapping" "可测映射"
click 113 "/math/measure-theory/measurable-function" "可测函数"
click 114 "/math/measure-theory/borel-sets-on-r" "与R相关的Borel集"
click 115 "/math/measure-theory/almost-everywhere-and-measure-convergence" "几乎处处收敛和依测度收敛"
click 116 "/math/measure-theory/random-element" "随机变量-像测度与概率分布"
click 117 "/math/measure-theory/l-s-measure" "Lebesgue-Stieltjes测度"
click 118 "/math/measure-theory/measure" "测度"
click 119 "/math/measure-theory/semi-ring" "semi-ring (in measure theory)"
click 120 "/math/measure-theory/product-sigma-algebra" "积空间sigma代数"
click 121 "/math/measure-theory/integral-convergence-theorems" "三大积分收敛定理"
click 122 "/math/measure-theory/one-dimensional-discrete-distributions" "一维离散分布的例子"
click 123 "/math/measure-theory/l-measure" "Lebesgue 测度"
click 124 "/math/analysis/construction-of-reals/rational-numbers" "有理数"
```