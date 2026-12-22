```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["金融交易"] --> 0["外汇"]
2["货币代理"] --> 1["金融交易"]
4["爱"] --> 3["孩子"]
6["纯粹理性批判"] --> 5["劳动"]
6["纯粹理性批判"] --> 7["绝对精神"]
9["固执"] --> 8["变化"]
10["幸福"] --> 4["爱"]
6["纯粹理性批判"] --> 11["作为意志和表象的世界"]
4["爱"] --> 12["爱与幸福"]
2["货币代理"] --> 13["价格"]
15["货币与行政"] --> 14["政治机构"]
17["期望"] --> 16["痛苦"]
2["货币代理"] --> 15["货币与行政"]
19["实践理性批判"] --> 18["安全"]
18["安全"] --> 20["狡猾的小说家"]
11["作为意志和表象的世界"] --> 17["期望"]
18["安全"] --> 17["期望"]
17["期望"] --> 10["幸福"]
9["固执"] --> 21["改变"]
2["货币代理"] --> 22["税"]
19["实践理性批判"] --> 23["拥有"]
22["税"] --> 24["房价"]
25["货币"] --> 2["货币代理"]
26["货币或商品流通"] --> 2["货币代理"]
2["货币代理"] --> 27["经济基础与上层建筑"]
27["经济基础与上层建筑"] --> 28["性别与权利"]
2["货币代理"] --> 29["1844年经济学哲学手稿"]
7["绝对精神"] --> 29["1844年经济学哲学手稿"]
28["性别与权利"] --> 30["神圣叙事"]
5["劳动"] --> 25["货币"]
19["实践理性批判"] --> 31["判断力批判"]
18["安全"] --> 32["安全与道德"]
6["纯粹理性批判"] --> 9["固执"]
6["纯粹理性批判"] --> 19["实践理性批判"]
34["剩余价值转化为资本"] --> 33["资本主义积累的一般规律"]
35["简单再生产"] --> 34["剩余价值转化为资本"]
37["所谓原始积累"] --> 36["现代殖民理论"]
39["工作日"] --> 38["剩余价值率和剩余价值量"]
38["剩余价值率和剩余价值量"] --> 40["相对剩余价值的概念"]
2["货币代理"] --> 41["货币转化为资本"]
43["劳动过程和价值增殖过程"] --> 42["不变资本和可变资本"]
45["绝对剩余价值和相对剩余价值"] --> 44["劳动力价格和剩余价值的量的变化"]
47["计时工资"] --> 46["计件工资"]
48["机器和大工业"] --> 45["绝对剩余价值和相对剩余价值"]
40["相对剩余价值的概念"] --> 49["协作"]
33["资本主义积累的一般规律"] --> 37["所谓原始积累"]
41["货币转化为资本"] --> 43["劳动过程和价值增殖过程"]
44["劳动力价格和剩余价值的量的变化"] --> 50["剩余价值率的各种公式"]
51["劳动力的价值或价格转化为工资"] --> 47["计时工资"]
52["剩余价值率"] --> 39["工作日"]
46["计件工资"] --> 53["工资的国民差异"]
42["不变资本和可变资本"] --> 52["剩余价值率"]
53["工资的国民差异"] --> 35["简单再生产"]
49["协作"] --> 54["分工和工场手工业"]
56["商品"] --> 55["交换过程"]
36["现代殖民理论"] --> 57["资本论-第一卷(代理)"]
55["交换过程"] --> 26["货币或商品流通"]
54["分工和工场手工业"] --> 48["机器和大工业"]
50["剩余价值率的各种公式"] --> 51["劳动力的价值或价格转化为工资"]
59["可变资本的周转"] --> 58["剩余价值的流通"]
61["预付资本的总周转"] --> 60["劳动期间"]
63["生产时间"] --> 62["流通时间"]
62["流通时间"] --> 64["周转时间对预付资本量的影响"]
57["资本论-第一卷(代理)"] --> 65["资本形态变化及其循环"]
67["周转时间和周转次数"] --> 66["固定资本和流动资本"]
66["固定资本和流动资本"] --> 61["预付资本的总周转"]
65["资本形态变化及其循环"] --> 67["周转时间和周转次数"]
60["劳动期间"] --> 63["生产时间"]
64["周转时间对预付资本量的影响"] --> 59["可变资本的周转"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,3,8,12,13,14,16,20,21,23,24,29,30,31,32,58 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 6,56 root
click 0 "/stories/foreign-exchange" "外汇"
click 1 "/stories/financial-trading" "金融交易"
click 2 "/stories/money-proxy" "货币代理"
click 3 "/stories/child" "孩子"
click 4 "/stories/love" "爱"
click 5 "/stories/labor" "劳动"
click 6 "/stories/critique-of-pure-reason" "纯粹理性批判"
click 7 "/stories/absolute-spirit" "绝对精神"
click 8 "/stories/change" "变化"
click 9 "/stories/stubbornness" "固执"
click 10 "/stories/happiness" "幸福"
click 11 "/stories/world-as-will-and-representation" "作为意志和表象的世界"
click 12 "/stories/love-and-happiness" "爱与幸福"
click 13 "/stories/price" "价格"
click 14 "/stories/political-institutions" "政治机构"
click 15 "/stories/money-and-administration" "货币与行政"
click 16 "/stories/pain" "痛苦"
click 17 "/stories/expectation" "期望"
click 18 "/stories/safety" "安全"
click 19 "/stories/critique-of-practical-reason" "实践理性批判"
click 20 "/stories/the-cunning-novelist" "狡猾的小说家"
click 21 "/stories/transformation" "改变"
click 22 "/stories/tax" "税"
click 23 "/stories/ownership" "拥有"
click 24 "/stories/housing-prices" "房价"
click 25 "/stories/money" "货币"
click 26 "/stories/capital/money-or-circulation-of-commodities" "货币或商品流通"
click 27 "/stories/base-and-superstructure" "经济基础与上层建筑"
click 28 "/stories/gender-and-rights" "性别与权利"
click 29 "/stories/manuscripts-1844" "1844年经济学哲学手稿"
click 30 "/stories/sacred-narrative" "神圣叙事"
click 31 "/stories/critique-of-judgment" "判断力批判"
click 32 "/stories/safety-and-morality" "安全与道德"
click 33 "/stories/capital/general-law-of-capitalist-accumulation" "资本主义积累的一般规律"
click 34 "/stories/capital/conversion-of-surplus-value-into-capital" "剩余价值转化为资本"
click 35 "/stories/capital/simple-reproduction" "简单再生产"
click 36 "/stories/capital/modern-theory-of-colonization" "现代殖民理论"
click 37 "/stories/capital/so-called-primitive-accumulation" "所谓原始积累"
click 38 "/stories/capital/rate-and-mass-of-surplus-value" "剩余价值率和剩余价值量"
click 39 "/stories/capital/working-day" "工作日"
click 40 "/stories/capital/concept-of-relative-surplus-value" "相对剩余价值的概念"
click 41 "/stories/capital/transformation-of-money-into-capital" "货币转化为资本"
click 42 "/stories/capital/constant-and-variable-capital" "不变资本和可变资本"
click 43 "/stories/capital/labour-process-and-valorization" "劳动过程和价值增殖过程"
click 44 "/stories/capital/changes-in-price-of-labour-power-and-surplus-value" "劳动力价格和剩余价值的量的变化"
click 45 "/stories/capital/absolute-and-relative-surplus-value" "绝对剩余价值和相对剩余价值"
click 46 "/stories/capital/piece-wages" "计件工资"
click 47 "/stories/capital/time-wages" "计时工资"
click 48 "/stories/capital/machinery-and-modern-industry" "机器和大工业"
click 49 "/stories/capital/cooperation" "协作"
click 50 "/stories/capital/formulas-for-the-rate-of-surplus-value" "剩余价值率的各种公式"
click 51 "/stories/capital/transformation-of-value-of-labour-power-into-wages" "劳动力的价值或价格转化为工资"
click 52 "/stories/capital/rate-of-surplus-value" "剩余价值率"
click 53 "/stories/capital/national-differences-of-wages" "工资的国民差异"
click 54 "/stories/capital/division-of-labour-and-manufacture" "分工和工场手工业"
click 55 "/stories/capital/exchange" "交换过程"
click 56 "/stories/capital/commodities" "商品"
click 57 "/stories/capital/capital-vol-1-proxy" "资本论-第一卷(代理)"
click 58 "/stories/capital-vol-2/circulation-of-surplus-value" "剩余价值的流通"
click 59 "/stories/capital-vol-2/turnover-of-variable-capital" "可变资本的周转"
click 60 "/stories/capital-vol-2/working-period" "劳动期间"
click 61 "/stories/capital-vol-2/total-turnover-of-advanced-capital" "预付资本的总周转"
click 62 "/stories/capital-vol-2/circulation-time" "流通时间"
click 63 "/stories/capital-vol-2/production-time" "生产时间"
click 64 "/stories/capital-vol-2/effect-of-turnover-time-on-advanced-capital" "周转时间对预付资本量的影响"
click 65 "/stories/capital-vol-2/metamorphoses-of-capital-and-their-circuit" "资本形态变化及其循环"
click 66 "/stories/capital-vol-2/fixed-and-circulating-capital" "固定资本和流动资本"
click 67 "/stories/capital-vol-2/turnover-time-and-number-of-turnovers" "周转时间和周转次数"
```