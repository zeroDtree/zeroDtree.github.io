```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["有理数"] --> 0["实数"]
2["环论(二项式定理)"] --> 0["实数"]
3["环论(商域)"] --> 1["有理数"]
4["朴素集合论(代理)"] --> 1["有理数"]
6["环论(二)"] --> 5["整数"]
7["环论(有序环)"] --> 5["整数"]
9["朴素集合论(一)"] --> 8["自然数"]
0["实数"] --> 10["拓展实数域(广义实数)"]
classDef leaf fill:#fde68a,stroke:#b45309
class 5,8,10 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 2,3,4,6,7,9 foundationRoot
click 0 "/math/analysis/construction-of-reals/real-numbers" "实数"
click 1 "/math/analysis/construction-of-reals/rational-numbers" "有理数"
click 2 "/math/abstract-algebra/binomial-theorem-in-rings" "环论(二项式定理)"
click 3 "/math/abstract-algebra/fraction-fields" "环论(商域)"
click 4 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
click 5 "/math/analysis/construction-of-reals/integers" "整数"
click 6 "/math/abstract-algebra/ring-theory-2" "环论(二)"
click 7 "/math/abstract-algebra/ordered-rings" "环论(有序环)"
click 8 "/math/analysis/construction-of-reals/natural-numbers" "自然数"
click 9 "/math/naive-set-theory/naive-set-theory-1" "朴素集合论(一)"
click 10 "/math/analysis/construction-of-reals/extended-real-numbers" "拓展实数域(广义实数)"
```