```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["向量空间"] --> 0["对偶空间"]
2["拓扑向量空间"] --> 0["对偶空间"]
4["环论(二)"] --> 3["环论(商域)"]
6["向量空间(赋范向量空间)"] --> 5["向量空间(内积空间)"]
7["复数构造"] --> 5["向量空间(内积空间)"]
9["朴素集合论(一)"] --> 8["二元运算"]
11["朴素集合论(代理)"] --> 10["群论(二)"]
13["域论(域拓展)"] --> 12["形式导数"]
10["群论(二)"] --> 14["群论(杂)"]
15["群论(循环群)"] --> 14["群论(杂)"]
17["群论(一)"] --> 16["环论(一)"]
19["向量空间的商空间"] --> 18["向量空间的内部直和分解"]
5["向量空间(内积空间)"] --> 18["向量空间的内部直和分解"]
21["环论(有限环)"] --> 20["环论(杂)"]
22["环论(多项式环)"] --> 20["环论(杂)"]
8["二元运算"] --> 23["同态映射"]
25["域论(有限域)"] --> 24["Galois Theory"]
15["群论(循环群)"] --> 21["环论(有限环)"]
27["初等数论"] --> 26["群论(置换群)"]
2["拓扑向量空间"] --> 28["抽象导数"]
1["向量空间"] --> 6["向量空间(赋范向量空间)"]
29["域论(带绝对值的域)"] --> 6["向量空间(赋范向量空间)"]
1["向量空间"] --> 30["函数空间"]
2["拓扑向量空间"] --> 30["函数空间"]
18["向量空间的内部直和分解"] --> 31["Hilbert 空间"]
32["点集拓扑(代理)"] --> 2["拓扑向量空间"]
12["形式导数"] --> 25["域论(有限域)"]
6["向量空间(赋范向量空间)"] --> 33["格"]
11["朴素集合论(代理)"] --> 34["群论(幂运算)"]
35["环论(无零因子环上的绝对值)"] --> 29["域论(带绝对值的域)"]
6["向量空间(赋范向量空间)"] --> 36["代数"]
1["向量空间"] --> 19["向量空间的商空间"]
10["群论(二)"] --> 37["群论(高等群论)"]
4["环论(二)"] --> 22["环论(多项式环)"]
20["环论(杂)"] --> 13["域论(域拓展)"]
1["向量空间"] --> 13["域论(域拓展)"]
10["群论(二)"] --> 1["向量空间"]
38["自然数"] --> 17["群论(一)"]
8["二元运算"] --> 17["群论(一)"]
16["环论(一)"] --> 39["环论(有序环)"]
41["群论(群作用)"] --> 40["群表示"]
18["向量空间的内部直和分解"] --> 40["群表示"]
34["群论(幂运算)"] --> 42["环论(幂运算)"]
34["群论(幂运算)"] --> 15["群论(循环群)"]
35["环论(无零因子环上的绝对值)"] --> 43["环论(有序环上的绝对值)"]
10["群论(二)"] --> 41["群论(群作用)"]
26["群论(置换群)"] --> 41["群论(群作用)"]
42["环论(幂运算)"] --> 44["环论(二项式定理)"]
16["环论(一)"] --> 4["环论(二)"]
23["同态映射"] --> 4["环论(二)"]
10["群论(二)"] --> 45["群论(群列)"]
46["度量空间"] --> 35["环论(无零因子环上的绝对值)"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,3,14,24,28,30,31,33,36,37,39,40,43,44,45 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 7,9,11,27,32,38,46 foundationRoot
click 0 "/math/abstract-algebra/dual-spaces" "对偶空间"
click 1 "/math/abstract-algebra/vector-spaces" "向量空间"
click 2 "/math/abstract-algebra/topological-vector-spaces" "拓扑向量空间"
click 3 "/math/abstract-algebra/fraction-fields" "环论(商域)"
click 4 "/math/abstract-algebra/ring-theory-2" "环论(二)"
click 5 "/math/abstract-algebra/inner-product-spaces" "向量空间(内积空间)"
click 6 "/math/abstract-algebra/normed-vector-spaces" "向量空间(赋范向量空间)"
click 7 "/math/analysis/complex-number" "复数构造"
click 8 "/math/abstract-algebra/binary-operations" "二元运算"
click 9 "/math/naive-set-theory/naive-set-theory-1" "朴素集合论(一)"
click 10 "/math/abstract-algebra/group-theory-2" "群论(二)"
click 11 "/math/naive-set-theory/naive-set-theory-proxy" "朴素集合论(代理)"
click 12 "/math/abstract-algebra/formal-derivatives" "形式导数"
click 13 "/math/abstract-algebra/field-extensions" "域论(域拓展)"
click 14 "/math/abstract-algebra/group-theory-misc" "群论(杂)"
click 15 "/math/abstract-algebra/cyclic-groups" "群论(循环群)"
click 16 "/math/abstract-algebra/ring-theory-1" "环论(一)"
click 17 "/math/abstract-algebra/group-theory-1" "群论(一)"
click 18 "/math/abstract-algebra/internal-direct-sum" "向量空间的内部直和分解"
click 19 "/math/abstract-algebra/quotient-spaces" "向量空间的商空间"
click 20 "/math/abstract-algebra/ring-theory-misc" "环论(杂)"
click 21 "/math/abstract-algebra/finite-rings" "环论(有限环)"
click 22 "/math/abstract-algebra/polynomial-rings" "环论(多项式环)"
click 23 "/math/abstract-algebra/homomorphisms" "同态映射"
click 24 "/math/abstract-algebra/galois" "Galois Theory"
click 25 "/math/abstract-algebra/finite-fields" "域论(有限域)"
click 26 "/math/abstract-algebra/permutation-groups" "群论(置换群)"
click 27 "/math/naive-set-theory/elementary-number-theory" "初等数论"
click 28 "/math/abstract-algebra/abstract-derivatives" "抽象导数"
click 29 "/math/abstract-algebra/fields-with-absolute-value" "域论(带绝对值的域)"
click 30 "/math/abstract-algebra/function-spaces" "函数空间"
click 31 "/math/abstract-algebra/hilbert-spaces" "Hilbert 空间"
click 32 "/math/point-set-topology/point-set-topology-proxy" "点集拓扑(代理)"
click 33 "/math/abstract-algebra/lattices" "格"
click 34 "/math/abstract-algebra/group-powers" "群论(幂运算)"
click 35 "/math/abstract-algebra/absolute-values-on-rings-without-zero-divisors" "环论(无零因子环上的绝对值)"
click 36 "/math/abstract-algebra/algebras" "代数"
click 37 "/math/abstract-algebra/advanced-group-theory" "群论(高等群论)"
click 38 "/math/analysis/construction-of-reals/natural-numbers" "自然数"
click 39 "/math/abstract-algebra/ordered-rings" "环论(有序环)"
click 40 "/math/abstract-algebra/group-representations" "群表示"
click 41 "/math/abstract-algebra/group-actions" "群论(群作用)"
click 42 "/math/abstract-algebra/ring-powers" "环论(幂运算)"
click 43 "/math/abstract-algebra/absolute-values-on-ordered-rings" "环论(有序环上的绝对值)"
click 44 "/math/abstract-algebra/binomial-theorem-in-rings" "环论(二项式定理)"
click 45 "/math/abstract-algebra/group-series" "群论(群列)"
click 46 "/math/point-set-topology/metric-spaces" "度量空间"
```