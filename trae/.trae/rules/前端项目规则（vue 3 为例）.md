---
alwaysApply: false
description: 前端项目规则（vue 3 为例）
---
# 项目规则 - 前端

## 技术栈
- 框架：Vue 3（组合式 API，<script setup>），构建用 Vite。
- 状态管理：Pinia；UI 组件库：Element Plus。
- 语言：TypeScript，禁止 any 滥用。

## 编码约束
- 组件名用 PascalCase，文件名与组件名一致。
- 公共逻辑抽到 composables/ 目录，不在组件内堆重复逻辑。
- 接口请求统一走 api/ 封装层，组件内不直接调 fetch/axios。
- 样式优先使用 scoped，避免全局污染。