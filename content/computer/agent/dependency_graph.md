```mermaid
%%{init: {'flowchart': {'curve': 'stepAfter'}}}%%
graph TD
1["policy"] --> 0["tool-audit"]
1["policy"] --> 2["Graph 与 Policy 解耦设计"]
4["agent基本概念"] --> 3["提示词组织方式"]
3["提示词组织方式"] --> 1["policy"]
classDef leaf fill:#fde68a,stroke:#b45309
class 0,2 leaf
classDef root fill:#bfdbfe,stroke:#1d4ed8
class 4 root
click 0 "/computer/agent/tool-audit" "tool-audit"
click 1 "/computer/agent/policy" "policy"
click 2 "/computer/agent/graph-policy-decoupling" "Graph 与 Policy 解耦设计"
click 3 "/computer/agent/prompt-organization" "提示词组织方式"
click 4 "/computer/agent/agent-basics" "agent基本概念"
```