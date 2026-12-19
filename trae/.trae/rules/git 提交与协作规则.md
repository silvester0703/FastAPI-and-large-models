---
alwaysApply: false
description: Git 提交与协作规则
---
# 项目规则 - Git 协作

## 提交规范
- 遵循 Conventional Commits：feat / fix / docs / refactor / test / chore。
- 提交信息格式：<type>(<scope>): <简要描述>，描述用中文。
- 一次提交只做一件事，禁止把无关改动混在一起。

## 分支
- 主分支 main，功能分支 feature/<名称>，修复分支 fix/<名称>。
- 合并前需保证 CI 通过。