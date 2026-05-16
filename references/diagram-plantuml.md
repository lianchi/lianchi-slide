---
name: diagram-plantuml
description: PlantUML 图表
---

# PlantUML 图表

````md
```plantuml
@startuml
Alice -> Bob : 你好
Bob --> Alice : 你好！
@enduml
```
````

## 服务器配置

```yaml
---
plantUmlServer: https://www.plantuml.com/plantuml
---
```

## 支持的图类型

时序图、用例图、类图、活动图、组件图、状态图等所有 PlantUML 标准图类型。
