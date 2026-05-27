# Docker 容器化 + GitHub Actions 部署设计

## 目标

通过 Docker Compose 容器化前后端 + MySQL，使用 GitHub Actions 在 push to main 时自动部署到阿里云 Ubuntu 服务器。

## 架构

```
GitHub (push to main)
    → GitHub Actions (SSH)
    → 阿里云 Ubuntu 服务器
    → docker compose up -d
    →
┌─────────────────────────────────┐
│  Docker Compose                 │
│                                 │
│  ┌─────────┐  ┌──────────┐     │
│  │  Nginx  │→ │  API     │     │
│  │ :80     │  │ :3000    │     │
│  │ 静态文件 │  │ Express  │     │
│  └─────────┘  └────┬─────┘     │
│                    │            │
│               ┌────▼─────┐     │
│               │  MySQL   │     │
│               │ :3306    │     │
│               └──────────┘     │
└─────────────────────────────────┘
```

- Nginx 容器：托管 React 构建产物（静态文件），反代 `/api` 请求到 Express
- API 容器：Express 应用，监听 3000 端口
- MySQL 容器：数据库，数据通过 Docker volume 持久化
- 只有 Nginx 的 80 端口暴露到宿主机

## Docker 配置

### api4/Dockerfile

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["node", "./bin/www"]
```

### react/Dockerfile（多阶段构建）

```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

### docker-compose.yml（项目根目录）

```yaml
services:
  nginx:
    build: ./react
    ports:
      - "80:80"
    depends_on:
      - api
    restart: always

  api:
    build: ./api4
    ports:
      - "3000:3000"
    depends_on:
      - db
    env_file:
      - ./api4/.env
    restart: always

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
    volumes:
      - mysql_data:/var/lib/mysql
    restart: always

volumes:
  mysql_data:
```

## Nginx 配置

react/nginx.conf：

```nginx
server {
    listen 80;
    server_name _;

    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://api:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /upload/ {
        proxy_pass http://api:3000/upload/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

- `/api/` 前缀请求反代到 `api:3000`（Docker 内部服务名解析）
- `try_files` 支持 React SPA 前端路由
- API 路由去掉 `/api` 前缀后转发给 Express

## GitHub Actions 工作流

.github/workflows/deploy.yml：

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /opt/quiz-app
            git pull origin main
            docker compose down
            docker compose up -d --build
```

GitHub Secrets 配置：

| Secret 名称 | 值 |
|---|---|
| SERVER_HOST | 阿里云服务器公网 IP |
| SERVER_USER | SSH 登录用户名（如 root） |
| SSH_PRIVATE_KEY | 服务器 SSH 私钥内容 |

## 服务器首次准备工作

### 1. 创建项目目录并 clone 仓库

```bash
mkdir -p /opt/quiz-app
cd /opt/quiz-app
git clone <GitHub 仓库地址> .
```

### 2. 创建 .env 文件

```bash
# /opt/quiz-app/api4/.env
DB_HOST=db
DB_PORT=3306
DB_NAME=quiz_db
DB_USER=root
DB_PASSWORD=<强密码>
DB_ROOT_PASSWORD=<另一个强密码>
JWT_SECRET=<随机字符串>
```

### 3. 配置 SSH 密钥

```bash
ssh-keygen -t ed25519 -C "github-actions" -f ~/.ssh/github_actions
cat ~/.ssh/github_actions.pub >> ~/.ssh/authorized_keys
```

私钥内容复制到 GitHub Secrets 的 SSH_PRIVATE_KEY。

### 4. 确认 Docker Compose 可用

```bash
docker compose version
# 如果没有：
sudo apt install docker-compose-plugin
```

### 5. 首次手动验证

```bash
cd /opt/quiz-app
docker compose up -d --build
docker compose ps
docker compose logs api
```
