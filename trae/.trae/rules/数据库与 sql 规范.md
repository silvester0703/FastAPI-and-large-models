---
alwaysApply: false
description: 数据库与 SQL 规范
---
# 项目规则 - 数据库

## 命名
- 表名、字段名统一 snake_case，表名用复数（users、orders）。
- 主键统一命名为 id，外键命名为 <关联表>_id。

## SQL 约束
- 禁止 SELECT *，显式列出所需字段。
- 查询必须有合适的索引支撑，涉及大表时优先考虑分页。
- 写操作使用事务，异常需回滚。
- 时间字段统一存 UTC，展示层再转本地时区。