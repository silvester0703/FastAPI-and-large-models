---
alwaysApply: false
description: FastAPI 后端项目规则
---
# 项目规则 - FastAPI 服务

## 技术栈
- Python 3.11+，Web 框架 FastAPI + Uvicorn。
- 数据校验使用 Pydantic v2。
- 数据库层使用 SQLAlchemy 2.0 异步 ORM，配合 asyncpg。

## 目录结构
- app/api/：路由层，按业务模块拆分。
- app/schemas/：Pydantic 请求/响应模型。
- app/models/：SQLAlchemy 数据模型。
- app/services/：业务逻辑，路由层不写复杂逻辑。
- app/core/：配置、安全、依赖注入。

## 编码约束
- 路由函数必须声明 response_model，禁止直接返回原始 dict。
- 所有异步数据库操作使用 async/await，禁止在 async 函数中调用同步阻塞 IO。
- 配置统一从 app/core/config.py 读取，禁止散落的 os.getenv。
- 接口错误统一用 HTTPException，并返回结构化错误信息。