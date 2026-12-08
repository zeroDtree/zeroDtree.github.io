```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["数学/线性代数/svd"] --> 0["数学/线性代数/伪逆"]
2["数学/抽象代数/向量空间(内部直和)"] --> 0["数学/线性代数/伪逆"]
4["数学/线性代数/matrix"] --> 3["数学/线性代数/矩阵乘法"]
6["数学/线性代数/matrix(代理)"] --> 5["数学/线性代数/rank"]
7["数学/抽象代数/向量空间"] --> 4["数学/线性代数/matrix"]
8["数学/抽象代数/群论(置换群)"] --> 4["数学/线性代数/matrix"]
5["数学/线性代数/rank"] --> 9["数学/线性代数/diagonalization"]
3["数学/线性代数/矩阵乘法"] --> 6["数学/线性代数/matrix(代理)"]
10["数学/线性代数/norm"] --> 1["数学/线性代数/svd"]
9["数学/线性代数/diagonalization"] --> 10["数学/线性代数/norm"]
11["抽象代数/向量空间(赋范向量空间).md"] --> 10["数学/线性代数/norm"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0 leaf
classDef externalRoot fill:#fecaca,stroke:#b91c1c
class 11 externalRoot
classDef foundationRoot fill:#bbf7d0,stroke:#15803d
class 2,7,8 foundationRoot
click 0 "/数学/线性代数/伪逆" "数学/线性代数/伪逆"
click 1 "/数学/线性代数/svd" "数学/线性代数/svd"
click 2 "/数学/抽象代数/向量空间(内部直和)" "数学/抽象代数/向量空间(内部直和)"
click 3 "/数学/线性代数/矩阵乘法" "数学/线性代数/矩阵乘法"
click 4 "/数学/线性代数/matrix" "数学/线性代数/matrix"
click 5 "/数学/线性代数/rank" "数学/线性代数/rank"
click 6 "/数学/线性代数/matrix(代理)" "数学/线性代数/matrix(代理)"
click 7 "/数学/抽象代数/向量空间" "数学/抽象代数/向量空间"
click 8 "/数学/抽象代数/群论(置换群)" "数学/抽象代数/群论(置换群)"
click 9 "/数学/线性代数/diagonalization" "数学/线性代数/diagonalization"
click 10 "/数学/线性代数/norm" "数学/线性代数/norm"
click 11 "/抽象代数/向量空间(赋范向量空间).md" "抽象代数/向量空间(赋范向量空间).md"
```