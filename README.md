# OSSL (Automated SSL Management System)

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue)
![Architecture](https://img.shields.io/badge/Architecture-Distributed-orange)
![Vue3](https://img.shields.io/badge/Frontend-Vue%203%20%2B%20Vite-brightgreen)

**OSSL** 是一款高性能、分布式 SSL 证书全生命周期管理系统。通过 **Go 跨平台客户端** 与 **Java 云端大脑** 的深度结合，实现多节点、多域名的证书申请、部署与监控自动化。

---

## 🏗️ 系统架构

本项目采用典型的端云协同架构，确保了强大的处理能力与极佳的本地执行效率：

* **控制台 (Vue 3 + Vite + Shadcn/Vue)**: 极简美观的管理后台，负责证书可视化管理、节点监控及配置下发。
- **管理后端 (Java / Spring Cloud)**: 系统“大脑”，负责核心业务逻辑、权限控制、数据持久化及任务调度。
- **执行客户端 (Go)**: 部署在各服务器节点的轻量级代理，利用 Go 的跨平台特性，负责本地 Nginx 配置修改、证书写入及环境侦测。

---

## ✨ 核心优势

- **跨平台兼容**: Go 客户端支持在 Linux (x86/ARM)、Windows 和 macOS 上无依赖运行。
- **端云分离**: 源码高度私有化，仅分发编译后的 Go 二进制执行文件，保障后端逻辑安全。
- **实时同步**: 后台下发任务，Go 客户端秒级响应，自动完成证书替换并平滑重启 Nginx。
- **现代化 UI**: 采用 Shadcn/Vue 组件库，响应式设计，完美适配移动端与 PC 端。

---

## 🚀 部署指南

**OSSL** 是一套高性能、分布式的 SSL 证书全生命周期自动化管理系统。通过“云端大脑 (Java)”与“边缘执行器 (Go)”的协同工作，彻底解决证书续签难、部署慢、易过期的痛点。
---

## 🚀 极速部署

在目标服务器上运行以下命令即可完成接入。脚本会自动识别系统环境并安装对应的 Go 客户端执行文件。

### 1. 快捷安装 (推荐)
如果您已有 Token 和驱动类型，直接运行：
```bash
curl -fsSL [[https://get.ossl.cn/index.sh](https://get.ossl.cn/index.sh)](https://get.ossl.cn/index.sh) | bash -s -- type key
```
