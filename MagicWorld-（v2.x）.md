Entity 只是 ID
Component 只有数据，没有逻辑————纯结构体，一个结构体一般就1，2个变量，0个变量也可以（用于做状态机，临时事件）
System 要尽可能小一点，职责要单一
系统之间通过数据流协作，而不是互相调用 （System 按“阶段”而不是“对象”组织，数据流是单向的）

***

一般流程如下：
Game Loop
 ├─ Input Systems
 ├─ Gameplay Systems
 ├─ Physics Systems
 ├─ Animation Systems
 ├─ AI Systems
 ├─ Rendering Systems
 └─ Cleanup Systems

entity不用嵌套，而是把另一个entity的component移到父entity上
ecs状态机：增加/删除组件（一般为空结构体），来达到状态的变化

***

│   Presentation Layer    │ ← 渲染 / 音效 ：输出层 【只读 ECS 数据】
├─────────────────────────┤
│   Simulation Layer      │ ← 规则 / 战斗 / AI 游戏核心！
├─────────────────────────┤
│   Physics Layer         │ ← 物理 / 碰撞 /空间划分 物理层
├─────────────────────────┤
│   Core ECS Layer        │ ← Entity / Component / System 引擎层（Entity 管理，Archetype / Chunk，查询系统（Query），生命周期管理）
├─────────────────────────┤
│   Platform Layer        │ ← OS / Input / File 硬件层

***
复杂UI+事件驱动，配置系统（热更新），编辑器工具，复杂剧情模式 可能不适合完全ecs化，可能需要回归传统的oop