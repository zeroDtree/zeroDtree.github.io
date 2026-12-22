```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["紧空间"] --> 0["点集拓扑(代理)"]
2["连通空间"] --> 0["点集拓扑(代理)"]
3["乘积空间"] --> 0["点集拓扑(代理)"]
4["序拓扑"] --> 0["点集拓扑(代理)"]
5["拓扑空间"] --> 3["乘积空间"]
6["朴素集合论(代理)"] --> 5["拓扑空间"]
7["Zorn's Lemma (佐恩引理)"] --> 5["拓扑空间"]
5["拓扑空间"] --> 8["子空间"]
9["连续映射"] --> 1["紧空间"]
11["实数构造"] --> 10["度量空间"]
0["点集拓扑(代理)"] --> 10["度量空间"]
10["度量空间"] --> 12["乘积度量空间与积拓扑"]
9["连续映射"] --> 2["连通空间"]
5["拓扑空间"] --> 4["序拓扑"]
8["子空间"] --> 9["连续映射"]
classDef leaf fill:#fde68a,stroke:#b45309
class 12 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 6,7,11 foundationRoot
click 0 "/math/point-set-topology/point-set-topology-proxy" "点集拓扑(代理)"
click 1 "/math/point-set-topology/compact-spaces" "紧空间"
click 2 "/math/point-set-topology/connected-spaces" "连通空间"
click 3 "/math/point-set-topology/product-spaces" "乘积空间"
click 4 "/math/point-set-topology/order-topology" "序拓扑"
click 5 "/math/point-set-topology/topological-spaces" "拓扑空间"
click 6 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
click 7 "/math/naive-set-theory/zorn-lemma" "Zorn's Lemma (佐恩引理)"
click 8 "/math/point-set-topology/subspaces" "子空间"
click 9 "/math/point-set-topology/continuous-maps" "连续映射"
click 10 "/math/point-set-topology/metric-spaces" "度量空间"
click 11 "/math/analysis/real-number" "实数构造"
click 12 "/math/point-set-topology/product-metric-space" "乘积度量空间与积拓扑"
```