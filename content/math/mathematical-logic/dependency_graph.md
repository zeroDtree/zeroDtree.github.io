```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["一阶逻辑"] --> 0["模型论"]
2["命题逻辑演算"] --> 1["一阶逻辑"]
3["命题逻辑"] --> 2["命题逻辑演算"]
1["一阶逻辑"] --> 4["一阶逻辑演算"]
5["朴素集合论(代理)"] --> 3["命题逻辑"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,4 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 5 foundationRoot
click 0 "/math/mathematical-logic/model-theory" "模型论"
click 1 "/math/mathematical-logic/first-order-logic" "一阶逻辑"
click 2 "/math/mathematical-logic/propositional-calculus" "命题逻辑演算"
click 3 "/math/mathematical-logic/propositional-logic" "命题逻辑"
click 4 "/math/mathematical-logic/first-order-calculus" "一阶逻辑演算"
click 5 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
```