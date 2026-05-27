# Docker 容器化 + GitHub Actions 部署实现计划

> **面向 AI 代理的工作者：** 必需子技能：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务实现此计划。步骤使用复选框（`- [ ]`）语法来跟踪进度。

**目标：** 为在线答题系统创建 Docker 容器化配置和 GitHub Actions 自动部署流水线，部署到阿里云 Ubuntu 服务器。

**架构：** 三容器 Docker Compose 编排（Nginx + Express API + MySQL），GitHub Actions push to main 时通过 SSH 自动部署。

**技术栈：** Docker, Docker Compose, Nginx, Node.js 18, MySQL 8.0, GitHub Actions

---

## 文件结构

| 文件 | 操作 | 职责 |
|---|---|---|
| `api4/Dockerfile` | 创建 | Express API 容器镜像 |
| `react/Dockerfile` | 创建 | 多阶段构建：React 构建 + Nginx 托管 |
| `react/nginx.conf` | 创建 | Nginx 反向代理配置 |
| `docker-compose.yml` | 创建 | 三容器编排 |
| `api4/.env.example` | 修改 | 更新为 Docker 环境变量模板 |
| `.github/workflows/deploy.yml` | 创建 | CI/CD 自动部署工作流 |
| `.gitignore` | 创建 | 忽略敏感文件和构建产物 |

---

## 任务 1：创建 api4/Dockerfile

**文件：** 创建 `api4/Dockerfile`

- [ ] **步骤 1：创建 Dockerfile**

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["node", "./bin/www"]
```

- [ ] **步骤 2：验证 Dockerfile 语法**

运行：`docker build -t api4-test ./api4`
预期：构建成功，无报错

- [ ] **步骤 3：Commit**

```bash
git add api4/Dockerfile
git commit -m "feat: 添加 API 服务 Dockerfile"
```

---

## 任务 2：创建 react/nginx.conf

**文件：** 创建 `react/nginx.conf`

- [ ] **步骤 1：创建 Nginx 配置**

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

- [ ] **步骤 2：Commit**

```bash
git add react/nginx.conf
git commit -m "feat: 添加 Nginx 反向代理配置"
```

---

## 任务 3：创建 react/Dockerfile

**文件：** 创建 `react/Dockerfile`

- [ ] **步骤 1：创建多阶段构建 Dockerfile**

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

- [ ] **步骤 2：验证 Dockerfile 语法**

运行：`docker build -t react-test ./react`
预期：构建成功，无报错

- [ ] **步骤 3：Commit**

```bash
git add react/Dockerfile
git commit -m "feat: 添加 React 多阶段构建 Dockerfile"
```

---

## 任务 4：创建 docker-compose.yml

**文件：** 创建 `docker-compose.yml`（项目根目录）

- [ ] **步骤 1：创建 docker-compose.yml**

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

- [ ] **步骤 2：Commit**

```bash
git add docker-compose.yml
git commit -m "feat: 添加 Docker Compose 编排配置"
```

---

## 任务 5：更新 api4/.env.example

**文件：** 修改 `api4/.env.example`

- [ ] **步骤 1：更新环境变量模板**

```env
# 数据库配置（Docker 环境）
DB_HOST=db
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password_here
DB_NAME=quiz_db
DB_ROOT_PASSWORD=your_root_password_here

# JWT 密钥
JWT_SECRET=your_jwt_secret_here_change_in_production

# 服务端口
PORT=3000
NODE_ENV=production
```

- [ ] **步骤 2：Commit**

```bash
git add api4/.env.example
git commit -m "chore: 更新 .env.example 适配 Docker 环境"
```

---

## 任务 6：创建 GitHub Actions 工作流

**文件：** 创建 `.github/workflows/deploy.yml`

- [ ] **步骤 1：创建工作流文件**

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

- [ ] **步骤 2：Commit**

```bash
mkdir -p .github/workflows
git add .github/workflows/deploy.yml
git commit -m "feat: 添加 GitHub Actions 自动部署工作流"
```

---

## 任务 7：创建根目录 .gitignore

**文件：** 创建 `.gitignore`（项目根目录）

- [ ] **步骤 1：创建 .gitignore**

```gitignore
# 依赖
node_modules/

# 环境变量
.env
.env.local
.env.*.local

# 构建产物
dist/
build/

# 日志
*.log
npm-debug.log*

# 操作系统文件
.DS_Store
Thumbs.db

# IDE
.idea/
.vscode/
*.swp
*.swo
```

- [ ] **步骤 2：Commit**

```bash
git add .gitignore
git commit -m "chore: 添加根目录 .gitignore"
```

---

## 任务 8：最终提交与验证

- [ ] **步骤 1：检查所有文件是否就绪**

运行：`git status`
预期：所有新文件已提交，工作区干净

- [ ] **步骤 2：本地验证 docker-compose 配置**

运行：`docker compose config`
预期：输出有效的 compose 配置，无报错

---

## 服务器端准备指南（手动执行）

以下步骤需要在阿里云 Ubuntu 服务器上手动执行：

### 步骤 1：创建项目目录并 clone 仓库

```bash
mkdir -p /opt/quiz-app
cd /opt/quiz-app
git clone <你的 GitHub 仓库地址> .
```

### 步骤 2：创建 .env 文件

```bash
cat > /opt/quiz-app/api4/.env << 'EOF'
DB_HOST=db
DB_PORT=3306
DB_USER=root
DB_PASSWORD=<设置一个强密码>
DB_ROOT_PASSWORD=<设置另一个强密码>
DB_NAME=quiz_db
JWT_SECRET=<设置一个随机字符串>
PORT=3000
NODE_ENV=production
EOF
```

### 步骤 3：配置 SSH 密钥

```bash
# 生成密钥对
ssh-keygen -t ed25519 -C "github-actions" -f ~/.ssh/github_actions

# 将公钥添加到 authorized_keys
cat ~/.ssh/github_actions.pub >> ~/.ssh/authorized_keys

# 确保权限正确
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/github_actions
```

### 步骤 4：复制私钥到 GitHub Secrets

```bash
cat ~/.ssh/github_actions
```

将输出内容复制到 GitHub 仓库 Settings → Secrets → `SSH_PRIVATE_KEY`。

同时配置：
- `SERVER_HOST`：阿里云服务器公网 IP
- `SERVER_USER`：SSH 登录用户名（如 `root`）

### 步骤 5：确认 Docker Compose 可用

```bash
docker compose version
# 如果提示命令不存在：
sudo apt update && sudo apt install docker-compose-plugin -y
```

### 步骤 6：首次手动部署验证

```bash
cd /opt/quiz-app
docker compose up -d --build
docker compose ps
docker compose logs api
```

确认三个容器都在运行且无报错后，在浏览器访问 `http://<服务器IP>` 验证。
