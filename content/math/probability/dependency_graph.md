```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["事件或事件类的独立性"] --> 0["随机变量或随机变量族的独立性"]
2["测度论代理"] --> 1["事件或事件类的独立性"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0 leaf
classDef externalRoot fill:#fecaca,stroke:#b91c1c
class 2 externalRoot
click 0 "/math/probability/independence-of-random-variables" "随机变量或随机变量族的独立性"
click 1 "/math/probability/independence-of-events" "事件或事件类的独立性"
click 2 "/math/measure-theory/measure-theory-proxy" "测度论代理"
```