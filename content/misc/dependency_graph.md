```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["向量空间(内积空间)"] --> 0["derivative"]
3["对偶空间"] --> 2["Dirac分布"]
4["函数空间"] --> 2["Dirac分布"]
6["高斯分布"] --> 5["联合高斯"]
8["连续映射"] --> 7["光滑流形预备"]
10["子空间"] --> 9["smooth manifold（光滑流形）"]
12["范畴"] --> 11["直积与直和"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,2,5,7,9,11 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 12 root
classDef externalRoot fill:#fecaca,stroke:#b91c1c
class 6 externalRoot
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 1,3,4,8,10 foundationRoot
click 0 "/misc/complex-analysis/derivative" "derivative"
click 1 "/math/abstract-algebra/inner-product-spaces" "向量空间(内积空间)"
click 2 "/misc/probability/dirac-distribution" "Dirac分布"
click 3 "/math/abstract-algebra/dual-spaces" "对偶空间"
click 4 "/math/abstract-algebra/function-spaces" "函数空间"
click 5 "/misc/probability/joint-gaussian" "联合高斯"
click 6 "/machine-learning/gaussian-distribution" "高斯分布"
click 7 "/misc/manifolds/prepare" "光滑流形预备"
click 8 "/math/point-set-topology/continuous-maps" "连续映射"
click 9 "/misc/manifolds/smooth-manifold" "smooth manifold（光滑流形）"
click 10 "/math/point-set-topology/subspaces" "子空间"
click 11 "/misc/category-theory/direct-sum-and-product" "直积与直和"
click 12 "/misc/category-theory/categories" "范畴"
```