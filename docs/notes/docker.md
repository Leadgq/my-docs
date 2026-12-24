# Docker

## 查看运行的镜像

docker ps

## 多包情况

```bash
FROM node:22-bookworm-slim AS base
WORKDIR /workspace
RUN npm install --global pnpm@10.30.3 --registry=https://registry.npmjs.org

FROM base AS build
COPY . .
RUN pnpm install --frozen-lockfile --registry=https://registry.npmjs.org
RUN pnpm build

FROM build AS api-package
RUN pnpm --filter @welcome/api deploy --prod /out/api

FROM node:22-bookworm-slim AS api
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3002
COPY --from=api-package --chown=node:node /out/api/ ./
USER node
CMD ["node", "dist/server.js"]

FROM scratch AS web
COPY --from=build /workspace/apps/web/dist/ /


```

- WORKDIR /workspace
- 创建文件夹为workspace 并在当前文件夹下下载全局pnpm

- 随后使用上一层base作为 build 并把项目copy过来，严格执行pnpm的lock文件，开始build

- 上述build 会执行前端、后端、和shared

- 第三步，将build作为api-package的基准，随后挑选 @welcome/api 将其放入/out/api中

- 第四步，拿新的镜像作为api，创建app文件夹， 并且将权限设置为node  把文件拿到api下
  使用node 命令执行server.js

- 第五步拿一个空的镜像

直接放静态文件就行了， 因为我们nginx.conf，放在阿里云内置的nginx就行，只限于小项目。

如果需要进行集群部署，这种情况就不行了

```json
{
  "name": "welcome-demo",
  "private": true,
  "version": "1.0.0",
  "packageManager": "pnpm@10.30.3",
  "scripts": {
    "build": "pnpm -r build",
    "typecheck": "pnpm -r typecheck",
    "dev:web": "pnpm --filter @welcome/shared build && pnpm --filter @welcome/web dev",
    "dev:api": "pnpm --filter @welcome/shared build && pnpm --filter @welcome/api dev"
  },
  "devDependencies": {
    "typescript": "5.9.3"
  }
}
```

build: -r 的含义是所有位于pnpm-workspace下的项目都要运行build

dev:web: 挑选 @welcome/shared项目进行build 并且web运行dev

# nest应用Docker部署

## 创建Dockerfile

```bash

# 1. 使用node:22-bookworm-slim作为基础镜像
FROM node:22-bookworm-slim

# 2. 设置工作目录
WORKDIR /app

# 3.使用管理工具
RUN corepack enable && corepack prepare pnpm@10.30.3 --activate

# 4. 复制依赖
COPY  package.json  pnpm-lock.yaml  ./

# 5. 安装依赖

RUN pnpm install --frozen-lockfile


# 6. 复制项目

COPY . .

# 7. 打包

RUN pnpm build


# 8.运行

CMD ["node","dist/main.js"]
```

## 创建.dockerignore

node_modules
dist
.git
.env
*.log

## 连接你的服务器ssh

``` shell
ssh -i "$env:USERPROFILE\.ssh\livekit_learning" root@服务器地址
```

## 查看是否有docker

```shell
docker version
docker compose version
```

## 打包项目(创建压缩包)

```shell
cd D:\project\learn\nest-docker-lab
tar --exclude=nest-docker-lab.tar.gz --exclude=node_modules --exclude=dist --exclude=.git --exclude=.env --exclude=coverage -czf nest-docker-lab.tar.gz .
```

-czf ==> -c -z -f 含义: 归档压缩文件的意思

## 将文件上传服务器（省略）宝塔上传

## 解压项目

```shell
mkdir /opt/nest-docker-lab
tar -xzf /tmp/nest-docker-lab.tar.gz -C /opt/nest-docker-lab
cd /opt/nest-docker-lab
ls -la
```

在服务器中创建文件夹， 解压刚才的压缩包， 进入展示，有文件之后

```shell
docker build -t nest-docker-lab:0.1.0 .
docker run -d --name nest-lab-api -p 127.0.0.1:3100:3000 nest-docker-lab:0.1.0
```

上述只有dockerFile，只涉及到如何打包，并不涉及到服务，所以我们添加compose.yaml 来进行容器排布

```yaml

services:
  api:
    build: .
    command:
      - sh     // 用shell命令
      - -c    // 执行的意思
      - pnpm run db:deploy &&  exec node dist/main.js
    ports:
      - "127.0.0.1:3101:3000"
    depends_on:
      db:
        condition: service_healthy
        
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: nest_docker_lab
      MYSQL_USER: lab_user
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}

    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test:
        - CMD-SHELL
        - >-
          MYSQL_PWD="$$MYSQL_PASSWORD"
          mysql -h 127.0.0.1 -u "$$MYSQL_USER"
          "$$MYSQL_DATABASE" -e "SELECT 1"
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 30s

volumes:
  mysql_data:
```

注意点： 上述的MYSQL_ROOT_PASSWORD这些变量写在.env文件中，但是在docker上传的时候要排查它
所以我们本地要创建.env.example 文件，将.env中的配置copy一份。
在上传到服务器上之后，我们手动修改这些变量

```bash
cd /www/wwwroot/my-project/backend
cp .env.example .env
```

根据.env.example 生成 .env文件

```shell
docker compose -p nest-compose-demo up -d --build
```

| 命令 | 作用 |
| --- | --- |
| `docker compose -p nest-compose-demo build api` | 只构建 API 镜像，现有容器继续运行 |
| `docker compose -p nest-compose-demo up -d --build` | 先构建镜像，再创建或更新容器，并在后台运行 |

## 备份

```shell
tar -czf "/tmp/nest-docker-lab-before-prisma-$(date +%Y%m%d-%H%M%S).tar.gz" -C /opt nest-docker-lab
```

## 配置检查

```shell
cd /opt/nest-docker-lab && docker compose -p nest-compose-demo config --quiet
```

## 查看容器状态

```shell
docker compose  -p nest-compose-demo ps
```
