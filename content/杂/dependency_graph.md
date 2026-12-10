```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["概率论/高斯分布"] --> 0["杂/概率论/联合高斯"]
3["数学/抽象代数/对偶空间"] --> 2["杂/概率论/Dirac分布"]
4["数学/抽象代数/函数空间"] --> 2["杂/概率论/Dirac分布"]
6["杂/范畴论/范畴"] --> 5["杂/范畴论/直和与直积"]
8["数学/点集拓扑/连续映射"] --> 7["杂/流形/prepare"]
10["数学/点集拓扑/子空间"] --> 9["杂/流形/smooth-manifold"]
12["数学/抽象代数/向量空间(内积空间)"] --> 11["杂/复分析/derivative"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,2,5,7,9,11 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 6 root
classDef externalRoot fill:#fecaca,stroke:#b91c1c
class 1 externalRoot
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 3,4,8,10,12 foundationRoot
click 0 "/杂/概率论/联合高斯" "杂/概率论/联合高斯"
click 1 "/概率论/高斯分布" "概率论/高斯分布"
click 2 "/杂/概率论/dirac分布" "杂/概率论/Dirac分布"
click 3 "/数学/抽象代数/对偶空间" "数学/抽象代数/对偶空间"
click 4 "/数学/抽象代数/函数空间" "数学/抽象代数/函数空间"
click 5 "/杂/范畴论/直和与直积" "杂/范畴论/直和与直积"
click 6 "/杂/范畴论/范畴" "杂/范畴论/范畴"
click 7 "/杂/流形/prepare" "杂/流形/prepare"
click 8 "/数学/点集拓扑/连续映射" "数学/点集拓扑/连续映射"
click 9 "/杂/流形/smooth-manifold" "杂/流形/smooth-manifold"
click 10 "/数学/点集拓扑/子空间" "数学/点集拓扑/子空间"
click 11 "/杂/复分析/derivative" "杂/复分析/derivative"
click 12 "/数学/抽象代数/向量空间(内积空间)" "数学/抽象代数/向量空间(内积空间)"
```