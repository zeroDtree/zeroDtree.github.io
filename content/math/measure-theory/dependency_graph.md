```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["拓扑空间"] --> 0["集类"]
3["分布函数的类型及分解"] --> 2["一维连续分布的例子"]
5["Stieltjes积分"] --> 4["符号测度与 Hahn-Jordan 分解"]
7["绝对连续与Radon-Nikodým定理"] --> 6["相互奇异与Lebesgue分解定理"]
0["集类"] --> 8["可测映射"]
8["可测映射"] --> 9["可测函数"]
10["拓展实数域上的点集收敛"] --> 9["可测函数"]
11["与R相关的Borel集"] --> 9["可测函数"]
13["随机变量-像测度与概率分布"] --> 12["几乎处处收敛和依测度收敛"]
15["测度"] --> 14["Lebesgue-Stieltjes测度"]
16["semi-ring (in measure theory)"] --> 14["Lebesgue-Stieltjes测度"]
9["可测函数"] --> 13["随机变量-像测度与概率分布"]
15["测度"] --> 13["随机变量-像测度与概率分布"]
6["相互奇异与Lebesgue分解定理"] --> 3["分布函数的类型及分解"]
0["集类"] --> 16["semi-ring (in measure theory)"]
0["集类"] --> 11["与R相关的Borel集"]
17["序拓扑"] --> 11["与R相关的Borel集"]
8["可测映射"] --> 18["积空间sigma代数"]
20["Lebesgue 积分（L积分）"] --> 19["三大积分收敛定理"]
0["集类"] --> 15["测度"]
3["分布函数的类型及分解"] --> 21["一维离散分布的例子"]
14["Lebesgue-Stieltjes测度"] --> 22["Lebesgue 测度"]
19["三大积分收敛定理"] --> 5["Stieltjes积分"]
22["Lebesgue 测度"] --> 5["Stieltjes积分"]
12["几乎处处收敛和依测度收敛"] --> 20["Lebesgue 积分（L积分）"]
4["符号测度与 Hahn-Jordan 分解"] --> 7["绝对连续与Radon-Nikodým定理"]
classDef leaf fill:#fde68a,stroke:#b45309
class 2,18,21 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 1,10,17 foundationRoot
click 0 "/math/measure-theory/class-of-sets" "集类"
click 1 "/math/point-set-topology/topological-spaces" "拓扑空间"
click 2 "/math/measure-theory/one-dimensional-continuous-distributions" "一维连续分布的例子"
click 3 "/math/measure-theory/distribution-function-types-and-decomposition" "分布函数的类型及分解"
click 4 "/math/measure-theory/signed-measures" "符号测度与 Hahn-Jordan 分解"
click 5 "/math/measure-theory/s-integral" "Stieltjes积分"
click 6 "/math/measure-theory/mutually-singular-and-lebesgue-decomposition" "相互奇异与Lebesgue分解定理"
click 7 "/math/measure-theory/radon-nikodym-theorem" "绝对连续与Radon-Nikodým定理"
click 8 "/math/measure-theory/measurable-mapping" "可测映射"
click 9 "/math/measure-theory/measurable-function" "可测函数"
click 10 "/math/analysis/convergence" "拓展实数域上的点集收敛"
click 11 "/math/measure-theory/borel-sets-on-r" "与R相关的Borel集"
click 12 "/math/measure-theory/almost-everywhere-and-measure-convergence" "几乎处处收敛和依测度收敛"
click 13 "/math/measure-theory/random-element" "随机变量-像测度与概率分布"
click 14 "/math/measure-theory/l-s-measure" "Lebesgue-Stieltjes测度"
click 15 "/math/measure-theory/measure" "测度"
click 16 "/math/measure-theory/semi-ring" "semi-ring (in measure theory)"
click 17 "/math/point-set-topology/order-topology" "序拓扑"
click 18 "/math/measure-theory/product-sigma-algebra" "积空间sigma代数"
click 19 "/math/measure-theory/integral-convergence-theorems" "三大积分收敛定理"
click 20 "/math/measure-theory/l-integral" "Lebesgue 积分（L积分）"
click 21 "/math/measure-theory/one-dimensional-discrete-distributions" "一维离散分布的例子"
click 22 "/math/measure-theory/l-measure" "Lebesgue 测度"
```