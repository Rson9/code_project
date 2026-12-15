# 新闻产品管理发布系统

> 基于 Vue 3 + Express + MongoDB 的新闻与产品内容管理发布系统，包含管理后台、用户端站点和 API 服务。

[![Vue](https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-8-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/code_project?style=flat-square&logo=github)](https://github.com/Rson9/code_project/commits/master)
[![Stars](https://img.shields.io/github/stars/Rson9/code_project?style=flat-square&logo=github)](https://github.com/Rson9/code_project/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/code_project?style=flat-square&logo=github)](https://github.com/Rson9/code_project/forks)

**简体中文** | [English](README.md)

## 概述

项目分为三部分：`admin` 管理后台用于管理新闻、产品和用户；`web` 用户端用于展示新闻与产品；`server` 提供 REST API、JWT 鉴权和图片上传。数据存储在本地 MongoDB。

## 功能特性

- **管理后台**：新闻发布与编辑、产品增删改查、用户与权限管理、图片上传。
- **用户端展示**：新闻列表、新闻详情、热门新闻、产品展示。
- **JWT 鉴权**：登录后签发 Token，管理接口统一校验并刷新有效期。
- **文件上传**：新闻封面、产品封面、用户头像上传到 `server/public/`。
- **前后端分离**：管理端和用户端通过开发代理访问后端 API。

## 技术栈

| 模块 | 技术 |
| --- | --- |
| 管理后台 `admin` | Vue 3、Vue CLI、Vue Router、Vuex、Element Plus、WangEditor |
| 用户端 `web` | Vue 3、Vite、Vue Router、Vuex、Element Plus |
| 服务端 `server` | Node.js、Express、Mongoose、JWT、Multer |
| 数据库 | MongoDB（默认 `mongodb://127.0.0.1:27017/company-system`） |

## 环境要求

- Node.js 18+
- npm
- MongoDB 6+

## 快速开始

### 1. 启动 MongoDB

使用项目自带的 `db/` 数据目录（在仓库根目录执行）：

```bash
mongod --dbpath ./db
```

也可以使用本机已有的 MongoDB 实例，服务端默认连接 `127.0.0.1:27017/company-system`。

### 2. 启动服务端

```bash
cd server
npm install
npm run start
```

服务端默认监听 `http://localhost:3000`（可通过环境变量 `PORT` 覆盖）。

### 3. 启动管理后台

```bash
cd admin
npm install
npm run serve
```

管理后台默认监听 `http://localhost:8080`，`/adminapi` 请求会代理到 `http://localhost:3000`。

### 4. 启动用户端

```bash
cd web
npm install
npm run dev
```

用户端默认监听 Vite 端口 `http://localhost:5173`，`/webapi` 请求会代理到 `http://localhost:3000`。

## 配置

| 配置项 | 位置 | 默认值 |
| --- | --- | --- |
| MongoDB 连接 | `server/config/db.config.js` | `mongodb://127.0.0.1:27017/company-system` |
| 服务端端口 | 环境变量 `PORT` | `3000` |
| 管理端 API 代理 | `admin/vue.config.js` | `http://localhost:3000` |
| 用户端 API 代理 | `web/vite.config.js` | `http://localhost:3000` |

## API 概览

| 前缀 | 用途 |
| --- | --- |
| `/adminapi/user/*` | 管理员登录、资料上传、用户增删改查 |
| `/adminapi/news/*` | 新闻列表、新增、编辑、删除、发布 |
| `/adminapi/product/*` | 产品列表、新增、编辑、删除 |
| `/webapi/news/*` | 用户端新闻列表、详情、热门列表 |
| `/webapi/product/*` | 用户端产品列表 |

除登录接口外，`/adminapi` 接口需要在请求头 `Authorization` 中携带 Token。

## 项目结构

```text
admin/                 管理后台（Vue CLI）
  src/views/           新闻管理、产品管理、用户管理页面
web/                   用户端（Vite）
  src/views/           新闻、产品展示页面
server/                Express API 服务
  bin/www/             服务入口
  config/              数据库配置
  models/              Mongoose 数据模型
  controllers/         业务控制器
  routes/              管理端与用户端路由
  public/              上传图片存储目录
db/                    MongoDB 数据目录
```

## 开发

```bash
# 管理后台生产构建
cd admin && npm run build

# 用户端生产构建
cd web && npm run build

# 服务端开发模式
cd server && npm run start
```

## 说明

> [!NOTE]
> 当前未实现旧图片清理和新闻管理的细粒度权限控制；上传文件会持续保留在 `server/public/` 下。生产部署前建议补充权限校验和静态资源清理策略。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
