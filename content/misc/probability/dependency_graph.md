```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["对偶空间"] --> 0["Dirac分布"]
2["函数空间"] --> 0["Dirac分布"]
4["高斯分布"] --> 3["联合高斯"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,3 leaf
classDef externalRoot fill:#fecaca,stroke:#b91c1c
class 4 externalRoot
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 1,2 foundationRoot
click 0 "/misc/probability/dirac-distribution" "Dirac分布"
click 1 "/math/abstract-algebra/dual-spaces" "对偶空间"
click 2 "/math/abstract-algebra/function-spaces" "函数空间"
click 3 "/misc/probability/joint-gaussian" "联合高斯"
click 4 "/machine-learning/gaussian-distribution" "高斯分布"
```