---
name: LangChain 提示词工程优化（项目级）
description: **痛点**：Prompt 硬编码在业务逻辑中，难以维护和版本控制。
---

---
name: prompt-optimizer
description: 将硬编码的 Prompt 提取为结构化的 YAML/JSON 模板，并使用 LangChain PromptTemplate 进行封装。当涉及提示词编写、优化或重构时触发。
---

# 核心指令
1. 提取与解耦：将代码中的字符串 Prompt 提取到独立的 prompts.yaml 文件中。
2. 结构化设计：Prompt 必须包含 system_role、context、instructions、output_format 四个部分。
3. LangChain 封装：使用 ChatPromptTemplate.from_messages() 进行加载，支持变量插值(如 {input})。

# 示例输出
# prompts.yaml
rag_system:
  system_role: "你是一个严谨的知识库助手。"
  instructions: "请根据以下上下文回答用户问题，如果上下文中没有答案，请说不知道。上下文：{context}"
  output_format: "直接输出答案，不要包含多余的解释。"