```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["一阶逻辑"] --> 0["模型论"]
3["向量空间(内积空间)"] --> 2["derivative"]
5["对偶空间"] --> 4["Dirac分布"]
6["函数空间"] --> 4["Dirac分布"]
8["高斯分布"] --> 7["联合高斯"]
10["连续映射"] --> 9["光滑流形预备"]
12["子空间"] --> 11["smooth manifold（光滑流形）"]
14["范畴"] --> 13["直积与直和"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,2,4,7,9,11,13 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 14 root
classDef externalRoot fill:#fecaca,stroke:#b91c1c
class 8 externalRoot
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 1,3,5,6,10,12 foundationRoot
click 0 "/misc/model-theory" "模型论"
click 1 "/math/mathematical-logic/first-order-logic" "一阶逻辑"
click 2 "/misc/complex-analysis/derivative" "derivative"
click 3 "/math/abstract-algebra/inner-product-spaces" "向量空间(内积空间)"
click 4 "/misc/probability/dirac-distribution" "Dirac分布"
click 5 "/math/abstract-algebra/dual-spaces" "对偶空间"
click 6 "/math/abstract-algebra/function-spaces" "函数空间"
click 7 "/misc/probability/joint-gaussian" "联合高斯"
click 8 "/machine-learning/gaussian-distribution" "高斯分布"
click 9 "/misc/manifolds/prepare" "光滑流形预备"
click 10 "/math/point-set-topology/continuous-maps" "连续映射"
click 11 "/misc/manifolds/smooth-manifold" "smooth manifold（光滑流形）"
click 12 "/math/point-set-topology/subspaces" "子空间"
click 13 "/misc/category-theory/direct-sum-and-product" "直积与直和"
click 14 "/misc/category-theory/categories" "范畴"
```