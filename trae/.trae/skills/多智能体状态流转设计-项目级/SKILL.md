---
name: 多智能体状态流转设计（项目级）
description: - **痛点**：多智能体协作时，AI 容易写出死循环或缺乏状态管理的混乱代码。
-
---

---
name: agent-state-manager
description: 设计和生成基于 LangGraph 或多智能体架构的状态流转代码。当涉及 Agent 协作、状态图(StateGraph)定义、条件边(Conditional Edge)路由时触发。
compatibility: Requires langgraph
---

# 核心原则
1. 状态单一来源：所有 Agent 共享的状态必须定义在一个 Pydantic BaseModel 中(如 AgentState)，禁止使用全局变量。
2. 显式路由：条件边(Conditional Edge)的路由函数必须包含明确的日志打印，说明为何路由到下一个节点。
3. 防死循环：必须在图中设置 recursion_limit(默认 25)，并在路由逻辑中加入最大重试次数判断。

# 工作流
1. 定义 State 结构体(Pydantic BaseModel)。
2. 定义各个 Node 的异步函数(async def)。
3. 构建 StateGraph，添加节点(add_node)和边(add_edge / add_conditional_edges)。
4. 编译图(setup_agent / .compile())并返回 Runnable 对象。

# 输出要求
- 必须包含状态字段的类型注解。
- 提供一段 invoke / ainvoke 的调用示例。