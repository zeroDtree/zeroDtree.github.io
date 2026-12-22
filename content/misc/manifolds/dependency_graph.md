```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["连续映射"] --> 0["光滑流形预备"]
3["子空间"] --> 2["smooth manifold（光滑流形）"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,2 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 1,3 foundationRoot
click 0 "/misc/manifolds/prepare" "光滑流形预备"
click 1 "/math/point-set-topology/continuous-maps" "连续映射"
click 2 "/misc/manifolds/smooth-manifold" "smooth manifold（光滑流形）"
click 3 "/math/point-set-topology/subspaces" "子空间"
```