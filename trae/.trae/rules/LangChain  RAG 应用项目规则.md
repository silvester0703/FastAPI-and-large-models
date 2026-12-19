---
alwaysApply: false
description: LangChain RAG 应用项目规则
---
# 项目规则 - RAG 应用

## 核心技术栈
- 大模型编排框架：LangChain（版本以 requirements.txt 为准）。
- Embedding 与向量库：优先使用项目已配置的供应商，禁止随意切换。
- 提示词模板：全部集中到 prompts/ 目录或 prompts.py，禁止硬编码在业务代码里。

## 架构约束
- RAG 流程必须模块化：文档加载（Loader）、切分（Splitter）、向量化（Embedding）、检索（Retriever）各环节独立封装，禁止写进单个长函数。
- 文档切分需显式设置 chunk_size 与 chunk_overlap，并在配置中可调。
- 检索结果需保留来源元数据（source、page），用于引用溯源。
- 向量库连接需支持复用连接，禁止每次请求重建索引。

## 质量约束
- 涉及 LangChain 最新 API 时，优先依据项目锁定的版本编写，不使用已废弃接口。
- 所有对外的 Prompt 必须包含"上下文不足时如何回答"的兜底指令，降低幻觉。
- 回答需带引用片段，便于人工核对。