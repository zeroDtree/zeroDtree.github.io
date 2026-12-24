```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["金融交易"] --> 0["外汇"]
3["transzendental"] --> 2["原初认识"]
4["货币代理"] --> 1["金融交易"]
6["爱"] --> 5["孩子"]
8["纯粹理性批判"] --> 7["劳动"]
8["纯粹理性批判"] --> 9["绝对精神"]
11["固执"] --> 10["变化"]
12["幸福"] --> 6["爱"]
8["纯粹理性批判"] --> 13["作为意志和表象的世界"]
6["爱"] --> 14["爱与幸福"]
4["货币代理"] --> 15["价格"]
17["货币与行政"] --> 16["政治机构"]
19["期望"] --> 18["痛苦"]
4["货币代理"] --> 17["货币与行政"]
21["实践理性批判"] --> 20["安全"]
3["transzendental"] --> 8["纯粹理性批判"]
20["安全"] --> 22["狡猾的小说家"]
13["作为意志和表象的世界"] --> 19["期望"]
20["安全"] --> 19["期望"]
19["期望"] --> 12["幸福"]
11["固执"] --> 23["改变"]
4["货币代理"] --> 24["税"]
21["实践理性批判"] --> 25["拥有"]
24["税"] --> 26["房价"]
27["货币"] --> 4["货币代理"]
28["货币或商品流通"] --> 4["货币代理"]
4["货币代理"] --> 29["经济基础与上层建筑"]
29["经济基础与上层建筑"] --> 30["性别与权利"]
4["货币代理"] --> 31["1844年经济学哲学手稿"]
9["绝对精神"] --> 31["1844年经济学哲学手稿"]
30["性别与权利"] --> 32["神圣叙事"]
7["劳动"] --> 27["货币"]
21["实践理性批判"] --> 33["判断力批判"]
20["安全"] --> 34["安全与道德"]
8["纯粹理性批判"] --> 11["固执"]
8["纯粹理性批判"] --> 21["实践理性批判"]
36["剩余价值转化为资本"] --> 35["资本主义积累的一般规律"]
37["简单再生产"] --> 36["剩余价值转化为资本"]
39["所谓原始积累"] --> 38["现代殖民理论"]
41["工作日"] --> 40["剩余价值率和剩余价值量"]
40["剩余价值率和剩余价值量"] --> 42["相对剩余价值的概念"]
4["货币代理"] --> 43["货币转化为资本"]
45["劳动过程和价值增殖过程"] --> 44["不变资本和可变资本"]
47["绝对剩余价值和相对剩余价值"] --> 46["劳动力价格和剩余价值的量的变化"]
49["计时工资"] --> 48["计件工资"]
50["机器和大工业"] --> 47["绝对剩余价值和相对剩余价值"]
42["相对剩余价值的概念"] --> 51["协作"]
35["资本主义积累的一般规律"] --> 39["所谓原始积累"]
43["货币转化为资本"] --> 45["劳动过程和价值增殖过程"]
46["劳动力价格和剩余价值的量的变化"] --> 52["剩余价值率的各种公式"]
53["劳动力的价值或价格转化为工资"] --> 49["计时工资"]
54["剩余价值率"] --> 41["工作日"]
48["计件工资"] --> 55["工资的国民差异"]
44["不变资本和可变资本"] --> 54["剩余价值率"]
55["工资的国民差异"] --> 37["简单再生产"]
51["协作"] --> 56["分工和工场手工业"]
58["商品"] --> 57["交换过程"]
38["现代殖民理论"] --> 59["资本论-第一卷(代理)"]
57["交换过程"] --> 28["货币或商品流通"]
56["分工和工场手工业"] --> 50["机器和大工业"]
52["剩余价值率的各种公式"] --> 53["劳动力的价值或价格转化为工资"]
61["可变资本的周转"] --> 60["剩余价值的流通"]
63["预付资本的总周转"] --> 62["劳动期间"]
65["生产时间"] --> 64["流通时间"]
64["流通时间"] --> 66["周转时间对预付资本量的影响"]
59["资本论-第一卷(代理)"] --> 67["资本形态变化及其循环"]
69["周转时间和周转次数"] --> 68["固定资本和流动资本"]
68["固定资本和流动资本"] --> 63["预付资本的总周转"]
67["资本形态变化及其循环"] --> 69["周转时间和周转次数"]
62["劳动期间"] --> 65["生产时间"]
66["周转时间对预付资本量的影响"] --> 61["可变资本的周转"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,2,5,10,14,15,16,18,22,23,25,26,31,32,33,34,60 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 3,58 root
click 0 "/stories/foreign-exchange" "外汇"
click 1 "/stories/financial-trading" "金融交易"
click 2 "/stories/primitive-cognition" "原初认识"
click 3 "/stories/transzendental" "transzendental"
click 4 "/stories/money-proxy" "货币代理"
click 5 "/stories/child" "孩子"
click 6 "/stories/love" "爱"
click 7 "/stories/labor" "劳动"
click 8 "/stories/critique-of-pure-reason" "纯粹理性批判"
click 9 "/stories/absolute-spirit" "绝对精神"
click 10 "/stories/change" "变化"
click 11 "/stories/stubbornness" "固执"
click 12 "/stories/happiness" "幸福"
click 13 "/stories/world-as-will-and-representation" "作为意志和表象的世界"
click 14 "/stories/love-and-happiness" "爱与幸福"
click 15 "/stories/price" "价格"
click 16 "/stories/political-institutions" "政治机构"
click 17 "/stories/money-and-administration" "货币与行政"
click 18 "/stories/pain" "痛苦"
click 19 "/stories/expectation" "期望"
click 20 "/stories/safety" "安全"
click 21 "/stories/critique-of-practical-reason" "实践理性批判"
click 22 "/stories/the-cunning-novelist" "狡猾的小说家"
click 23 "/stories/transformation" "改变"
click 24 "/stories/tax" "税"
click 25 "/stories/ownership" "拥有"
click 26 "/stories/housing-prices" "房价"
click 27 "/stories/money" "货币"
click 28 "/stories/capital/money-or-circulation-of-commodities" "货币或商品流通"
click 29 "/stories/base-and-superstructure" "经济基础与上层建筑"
click 30 "/stories/gender-and-rights" "性别与权利"
click 31 "/stories/manuscripts-1844" "1844年经济学哲学手稿"
click 32 "/stories/sacred-narrative" "神圣叙事"
click 33 "/stories/critique-of-judgment" "判断力批判"
click 34 "/stories/safety-and-morality" "安全与道德"
click 35 "/stories/capital/general-law-of-capitalist-accumulation" "资本主义积累的一般规律"
click 36 "/stories/capital/conversion-of-surplus-value-into-capital" "剩余价值转化为资本"
click 37 "/stories/capital/simple-reproduction" "简单再生产"
click 38 "/stories/capital/modern-theory-of-colonization" "现代殖民理论"
click 39 "/stories/capital/so-called-primitive-accumulation" "所谓原始积累"
click 40 "/stories/capital/rate-and-mass-of-surplus-value" "剩余价值率和剩余价值量"
click 41 "/stories/capital/working-day" "工作日"
click 42 "/stories/capital/concept-of-relative-surplus-value" "相对剩余价值的概念"
click 43 "/stories/capital/transformation-of-money-into-capital" "货币转化为资本"
click 44 "/stories/capital/constant-and-variable-capital" "不变资本和可变资本"
click 45 "/stories/capital/labour-process-and-valorization" "劳动过程和价值增殖过程"
click 46 "/stories/capital/changes-in-price-of-labour-power-and-surplus-value" "劳动力价格和剩余价值的量的变化"
click 47 "/stories/capital/absolute-and-relative-surplus-value" "绝对剩余价值和相对剩余价值"
click 48 "/stories/capital/piece-wages" "计件工资"
click 49 "/stories/capital/time-wages" "计时工资"
click 50 "/stories/capital/machinery-and-modern-industry" "机器和大工业"
click 51 "/stories/capital/cooperation" "协作"
click 52 "/stories/capital/formulas-for-the-rate-of-surplus-value" "剩余价值率的各种公式"
click 53 "/stories/capital/transformation-of-value-of-labour-power-into-wages" "劳动力的价值或价格转化为工资"
click 54 "/stories/capital/rate-of-surplus-value" "剩余价值率"
click 55 "/stories/capital/national-differences-of-wages" "工资的国民差异"
click 56 "/stories/capital/division-of-labour-and-manufacture" "分工和工场手工业"
click 57 "/stories/capital/exchange" "交换过程"
click 58 "/stories/capital/commodities" "商品"
click 59 "/stories/capital/capital-vol-1-proxy" "资本论-第一卷(代理)"
click 60 "/stories/capital-vol-2/circulation-of-surplus-value" "剩余价值的流通"
click 61 "/stories/capital-vol-2/turnover-of-variable-capital" "可变资本的周转"
click 62 "/stories/capital-vol-2/working-period" "劳动期间"
click 63 "/stories/capital-vol-2/total-turnover-of-advanced-capital" "预付资本的总周转"
click 64 "/stories/capital-vol-2/circulation-time" "流通时间"
click 65 "/stories/capital-vol-2/production-time" "生产时间"
click 66 "/stories/capital-vol-2/effect-of-turnover-time-on-advanced-capital" "周转时间对预付资本量的影响"
click 67 "/stories/capital-vol-2/metamorphoses-of-capital-and-their-circuit" "资本形态变化及其循环"
click 68 "/stories/capital-vol-2/fixed-and-circulating-capital" "固定资本和流动资本"
click 69 "/stories/capital-vol-2/turnover-time-and-number-of-turnovers" "周转时间和周转次数"
```