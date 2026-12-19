---
alwaysApply: false
---
# 项目规则 - 部署

## 容器
- 统一使用 docker。
- 镜像构建用 Podmanfile/Dockerfile，分层缓存，最终镜像尽量精简。
- 服务编排用 podman-compose 或 systemd quadlet，注明所用方式。

## 环境
- 运行在 WSL（Ubuntu）内，路径注意 /mnt/ 下的 Windows 挂载卷性能问题。
- 敏感配置通过 .env 注入，.env 不进版本库，仓库内提供 .env.example。

## 输出要求
- 给部署命令时，附启动、停止、查看日志三类常用命令。