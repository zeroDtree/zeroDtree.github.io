```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["命题逻辑演算"] --> 0["一阶逻辑"]
2["命题逻辑"] --> 1["命题逻辑演算"]
0["一阶逻辑"] --> 3["一阶逻辑演算"]
4["朴素集合论(代理)"] --> 2["命题逻辑"]
classDef leaf fill:#fde68a,stroke:#b45309
class 3 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 4 foundationRoot
click 0 "/math/mathematical-logic/first-order-logic" "一阶逻辑"
click 1 "/math/mathematical-logic/propositional-calculus" "命题逻辑演算"
click 2 "/math/mathematical-logic/propositional-logic" "命题逻辑"
click 3 "/math/mathematical-logic/first-order-calculus" "一阶逻辑演算"
click 4 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
```