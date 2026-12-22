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
4["向量空间(赋范向量空间)"] --> 13["有限维赋范线性空间"]
4["向量空间(赋范向量空间)"] --> 14["范数"]
16["代数"] --> 15["Rn与代数与格"]
17["格"] --> 15["Rn与代数与格"]
13["有限维赋范线性空间"] --> 15["Rn与代数与格"]
19["实数域上的实数幂"] --> 18["Hölder 不等式"]
20["一些标准的导数"] --> 18["Hölder 不等式"]
21["复数构造"] --> 18["Hölder 不等式"]
22["Lebesgue 积分（L积分）"] --> 18["Hölder 不等式"]
3["无穷小"] --> 8["derivative"]
12["拓展实数域上的点集收敛"] --> 1["limit of functions"]
22["Lebesgue 积分（L积分）"] --> 23["平方可积"]
24["实数构造"] --> 12["拓展实数域上的点集收敛"]
25["一些标准的极限"] --> 19["实数域上的实数幂"]
4["向量空间(赋范向量空间)"] --> 26["赋范向量空间上的级数"]
27["级数"] --> 26["赋范向量空间上的级数"]
7["微分中值定理"] --> 20["一些标准的导数"]
5["Banach代数上的指数"] --> 20["一些标准的导数"]
27["级数"] --> 28["一些标准的级数"]
29["实数"] --> 21["复数构造"]
22["Lebesgue 积分（L积分）"] --> 30["复值可测函数的L积分"]
11["非负级数"] --> 27["级数"]
3["无穷小"] --> 31["Fréchet导数"]
10["向量空间(内积空间)"] --> 31["Fréchet导数"]
26["赋范向量空间上的级数"] --> 6["Banach 代数上的级数"]
16["代数"] --> 6["Banach 代数上的级数"]
28["一些标准的级数"] --> 6["Banach 代数上的级数"]
32["拓展实数域(广义实数)"] --> 24["实数构造"]
19["实数域上的实数幂"] --> 33["实数(代理)"]
35["度量空间"] --> 34["函数序列"]
36["Stieltjes积分"] --> 34["函数序列"]
34["函数序列"] --> 37["Stone–Weierstrass定理"]
12["拓展实数域上的点集收敛"] --> 25["一些标准的极限"]
38["有理数"] --> 29["实数"]
39["环论(二项式定理)"] --> 29["实数"]
40["环论(商域)"] --> 38["有理数"]
41["朴素集合论(代理)"] --> 38["有理数"]
43["环论(二)"] --> 42["整数"]
44["环论(有序环)"] --> 42["整数"]
46["朴素集合论(一)"] --> 45["自然数"]
29["实数"] --> 32["拓展实数域(广义实数)"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,9,14,15,18,23,30,31,33,37,42,45 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 2,4,10,16,17,22,35,36,39,40,41,43,44,46 foundationRoot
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
click 13 "/math/analysis/finite-dimensional-normed-spaces" "有限维赋范线性空间"
click 14 "/math/analysis/norms" "范数"
click 15 "/math/analysis/rn-algebra-lattice" "Rn与代数与格"
click 16 "/math/abstract-algebra/algebras" "代数"
click 17 "/math/abstract-algebra/lattices" "格"
click 18 "/math/analysis/holder-inequality" "Hölder 不等式"
click 19 "/math/analysis/real-powers" "实数域上的实数幂"
click 20 "/math/analysis/standard-derivatives" "一些标准的导数"
click 21 "/math/analysis/complex-number" "复数构造"
click 22 "/math/measure-theory/l-integral" "Lebesgue 积分（L积分）"
click 23 "/math/analysis/square-integrable" "平方可积"
click 24 "/math/analysis/real-number" "实数构造"
click 25 "/math/analysis/standard-limits" "一些标准的极限"
click 26 "/math/analysis/series-on-normed-vector-spaces" "赋范向量空间上的级数"
click 27 "/math/analysis/series" "级数"
click 28 "/math/analysis/standard-series" "一些标准的级数"
click 29 "/math/analysis/construction-of-reals/real-numbers" "实数"
click 30 "/math/analysis/l-integral-of-complex-measurable-functions" "复值可测函数的L积分"
click 31 "/math/analysis/frechet-derivative" "Fréchet导数"
click 32 "/math/analysis/construction-of-reals/extended-real-numbers" "拓展实数域(广义实数)"
click 33 "/math/analysis/real-numbers-proxy" "实数(代理)"
click 34 "/math/analysis/function-sequences" "函数序列"
click 35 "/math/point-set-topology/metric-spaces" "度量空间"
click 36 "/math/measure-theory/s-integral" "Stieltjes积分"
click 37 "/math/analysis/stone-weierstrass" "Stone–Weierstrass定理"
click 38 "/math/analysis/construction-of-reals/rational-numbers" "有理数"
click 39 "/math/abstract-algebra/binomial-theorem-in-rings" "环论(二项式定理)"
click 40 "/math/abstract-algebra/fraction-fields" "环论(商域)"
click 41 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
click 42 "/math/analysis/construction-of-reals/integers" "整数"
click 43 "/math/abstract-algebra/ring-theory-2" "环论(二)"
click 44 "/math/abstract-algebra/ordered-rings" "环论(有序环)"
click 45 "/math/analysis/construction-of-reals/natural-numbers" "自然数"
click 46 "/math/naive-set-theory/naive-set-theory-1" "朴素集合论(一)"
```