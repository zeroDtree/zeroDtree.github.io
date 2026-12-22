```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["可变资本的周转"] --> 0["剩余价值的流通"]
3["预付资本的总周转"] --> 2["劳动期间"]
5["生产时间"] --> 4["流通时间"]
4["流通时间"] --> 6["周转时间对预付资本量的影响"]
8["资本论-第一卷(代理)"] --> 7["资本形态变化及其循环"]
10["周转时间和周转次数"] --> 9["固定资本和流动资本"]
9["固定资本和流动资本"] --> 3["预付资本的总周转"]
7["资本形态变化及其循环"] --> 10["周转时间和周转次数"]
2["劳动期间"] --> 5["生产时间"]
6["周转时间对预付资本量的影响"] --> 1["可变资本的周转"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0 leaf
classDef externalRoot fill:#fecaca,stroke:#b91c1c
class 8 externalRoot
click 0 "/stories/capital-vol-2/circulation-of-surplus-value" "剩余价值的流通"
click 1 "/stories/capital-vol-2/turnover-of-variable-capital" "可变资本的周转"
click 2 "/stories/capital-vol-2/working-period" "劳动期间"
click 3 "/stories/capital-vol-2/total-turnover-of-advanced-capital" "预付资本的总周转"
click 4 "/stories/capital-vol-2/circulation-time" "流通时间"
click 5 "/stories/capital-vol-2/production-time" "生产时间"
click 6 "/stories/capital-vol-2/effect-of-turnover-time-on-advanced-capital" "周转时间对预付资本量的影响"
click 7 "/stories/capital-vol-2/metamorphoses-of-capital-and-their-circuit" "资本形态变化及其循环"
click 8 "/stories/capital/capital-vol-1-proxy" "资本论-第一卷(代理)"
click 9 "/stories/capital-vol-2/fixed-and-circulating-capital" "固定资本和流动资本"
click 10 "/stories/capital-vol-2/turnover-time-and-number-of-turnovers" "周转时间和周转次数"
```