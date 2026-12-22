```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["计数原理"] --> 0["朴素集合论(代理)"]
2["朴素集合论(二)"] --> 1["计数原理"]
4["朴素集合论(一)"] --> 3["Zorn's Lemma (佐恩引理)"]
5["初等数论"] --> 2["朴素集合论(二)"]
6["整数"] --> 5["初等数论"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,3 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 4,6 foundationRoot
click 0 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
click 1 "/math/naive-set-theory/counting-principles" "计数原理"
click 2 "/math/naive-set-theory/naive-set-theory-2" "朴素集合论(二)"
click 3 "/math/naive-set-theory/zorn-lemma" "Zorn's Lemma (佐恩引理)"
click 4 "/math/naive-set-theory/naive-set-theory-1" "朴素集合论(一)"
click 5 "/math/naive-set-theory/elementary-number-theory" "初等数论"
click 6 "/math/analysis/construction-of-reals/integers" "整数"
```