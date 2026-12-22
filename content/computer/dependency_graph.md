```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["netbird 服务器搭建"] --> 0["netbird reverse proxy"]
3["Turing machine"] --> 2["复杂类"]
5["policy"] --> 4["tool-audit"]
5["policy"] --> 6["Graph 与 Policy 解耦设计"]
8["agent基本概念"] --> 7["提示词组织方式"]
7["提示词组织方式"] --> 5["policy"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,2,4,6 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 1,3,8 root
click 0 "/computer/netbird-reverse-proxy" "netbird reverse proxy"
click 1 "/computer/netbird" "netbird 服务器搭建"
click 2 "/computer/complexity-classes" "复杂类"
click 3 "/computer/turing-machine" "Turing machine"
click 4 "/computer/agent/tool-audit" "tool-audit"
click 5 "/computer/agent/policy" "policy"
click 6 "/computer/agent/graph-policy-decoupling" "Graph 与 Policy 解耦设计"
click 7 "/computer/agent/prompt-organization" "提示词组织方式"
click 8 "/computer/agent/agent-basics" "agent基本概念"
```