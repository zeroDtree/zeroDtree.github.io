```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["svd"] --> 0["伪逆"]
2["向量空间的内部直和分解"] --> 0["伪逆"]
4["matrix(代理)"] --> 3["Rank"]
5["矩阵乘法"] --> 4["matrix(代理)"]
7["向量空间"] --> 6["Matrix"]
8["群论(置换群)"] --> 6["Matrix"]
3["Rank"] --> 9["Diagonalization"]
6["Matrix"] --> 5["矩阵乘法"]
10["向量范数与矩阵范数"] --> 1["svd"]
9["Diagonalization"] --> 10["向量范数与矩阵范数"]
11["向量空间(赋范向量空间)"] --> 10["向量范数与矩阵范数"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0 leaf
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 2,7,8,11 foundationRoot
click 0 "/math/linear-algebra/pseudoinverse" "伪逆"
click 1 "/math/linear-algebra/svd" "svd"
click 2 "/math/abstract-algebra/internal-direct-sum" "向量空间的内部直和分解"
click 3 "/math/linear-algebra/rank" "Rank"
click 4 "/math/linear-algebra/matrix-proxy" "matrix(代理)"
click 5 "/math/linear-algebra/matrix-multiplication" "矩阵乘法"
click 6 "/math/linear-algebra/matrix" "Matrix"
click 7 "/math/abstract-algebra/vector-spaces" "向量空间"
click 8 "/math/abstract-algebra/permutation-groups" "群论(置换群)"
click 9 "/math/linear-algebra/diagonalization" "Diagonalization"
click 10 "/math/linear-algebra/norm" "向量范数与矩阵范数"
click 11 "/math/abstract-algebra/normed-vector-spaces" "向量空间(赋范向量空间)"
```