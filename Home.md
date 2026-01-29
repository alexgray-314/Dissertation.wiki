Welcome to the Dissertation wiki!
# Language Structure
``` mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TB
    A("Area id") -- id[0] --> B("Stack")
    A -- id[1] --> C("Stack")
    B -- id[0,0] --> D("Card")
    B -- id[0,1] --> E("Card")
    F("Area &lt;0&gt;") -- &lt;0&gt;[0] --> G("Hand")
    F -- &lt;0&gt;[1] --> H("Stack")
    G -- &lt;0&gt;[0,0] --> Q("Card")
    G -- &lt;0&gt;[0,1] --> R("Card")

    style G fill:#BBDEFB,color:#000000
```