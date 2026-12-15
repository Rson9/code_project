# News & Product Management System

> A news and product content management system built with Vue 3, Express and MongoDB, including an admin console, a public site and an API server.

[![Vue](https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-8-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/code_project?style=flat-square&logo=github)](https://github.com/Rson9/code_project/commits/master)
[![Stars](https://img.shields.io/github/stars/Rson9/code_project?style=flat-square&logo=github)](https://github.com/Rson9/code_project/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/code_project?style=flat-square&logo=github)](https://github.com/Rson9/code_project/forks)

**English** | [简体中文](README.zh_CN.md)

## Overview

The project has three parts: the `admin` console manages news, products and users; `web` displays news and products to visitors; `server` provides REST APIs, JWT authentication and image uploads. Data is stored in local MongoDB.

## Features

- **Admin console**: publish and edit news, CRUD products, manage users, upload images.
- **Public site**: news list, news detail, top news and product display.
- **JWT authentication**: issues a token on login; admin APIs validate and refresh it.
- **File uploads**: news covers, product covers and avatars are stored under `server/public/`.
- **Decoupled frontends**: admin and web apps proxy API requests during development.

## Tech Stack

| Module | Stack |
| --- | --- |
| Admin `admin` | Vue 3, Vue CLI, Vue Router, Vuex, Element Plus, WangEditor |
| Public site `web` | Vue 3, Vite, Vue Router, Vuex, Element Plus |
| Server `server` | Node.js, Express, Mongoose, JWT, Multer |
| Database | MongoDB (default `mongodb://127.0.0.1:27017/company-system`) |

## Requirements

- Node.js 18+
- npm
- MongoDB 6+

## Quick Start

### 1. Start MongoDB

Use the bundled `db/` data directory from the repository root:

```bash
mongod --dbpath ./db
```

You can also use an existing local MongoDB instance; the server connects to `127.0.0.1:27017/company-system` by default.

### 2. Start the API server

```bash
cd server
npm install
npm run start
```

The server listens on `http://localhost:3000` by default (override with `PORT`).

### 3. Start the admin console

```bash
cd admin
npm install
npm run serve
```

The admin console listens on `http://localhost:8080` by default; `/adminapi` requests are proxied to `http://localhost:3000`.

### 4. Start the public site

```bash
cd web
npm install
npm run dev
```

The public site listens on Vite's default port `http://localhost:5173`; `/webapi` requests are proxied to `http://localhost:3000`.

## Configuration

| Item | Location | Default |
| --- | --- | --- |
| MongoDB connection | `server/config/db.config.js` | `mongodb://127.0.0.1:27017/company-system` |
| Server port | env `PORT` | `3000` |
| Admin API proxy | `admin/vue.config.js` | `http://localhost:3000` |
| Web API proxy | `web/vite.config.js` | `http://localhost:3000` |

## API Overview

| Prefix | Purpose |
| --- | --- |
| `/adminapi/user/*` | Admin login, profile upload, user CRUD |
| `/adminapi/news/*` | News list, create, edit, delete, publish |
| `/adminapi/product/*` | Product list, create, edit, delete |
| `/webapi/news/*` | Public news list, detail, top list |
| `/webapi/product/*` | Public product list |

Except for the login endpoint, `/adminapi` endpoints require a token in the `Authorization` header.

## Project Structure

```text
admin/                 Admin console (Vue CLI)
  src/views/           News, product and user management pages
web/                   Public site (Vite)
  src/views/           News and product pages
server/                Express API server
  bin/www/             Service entry point
  config/              Database config
  models/              Mongoose models
  controllers/         Business controllers
  routes/              Admin and public routes
  public/              Uploaded image storage
db/                    MongoDB data directory
```

## Development

```bash
# Admin production build
cd admin && npm run build

# Public site production build
cd web && npm run build

# Server development mode
cd server && npm run start
```

## Notes

> [!NOTE]
> Old image cleanup and fine-grained news permission control are not implemented yet; uploaded files remain under `server/public/`. Add permission checks and static asset cleanup before production deployment.

## License

Licensed under the [MIT License](LICENSE).
