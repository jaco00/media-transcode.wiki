# 分布式 Immich 部署：针对低资源设备 (2GB RAM) 的优化方案

本指南提供了一份专业的实战教程，介绍如何使用分布式架构运行全功能的 **Immich** 实例。这种方法通过将繁重的计算任务卸载到性能更强的 PC 上，非常适合硬件资源受限的用户（例如内存仅为 2GB 的 ARM 架构 NAS）。

## 🏗️ 架构概览

Immich 的设计允许服务解耦。通过拆分工作负载，我们可以确保 24/7 在线的相册服务在低功耗硬件上保持稳定。

### 1. “基础”节点 (ARM NAS)

* **角色**：24/7 常驻数据中心。
* **职责**：数据存储、PostgreSQL (数据库)、Redis (消息队列) 和 Immich API (Web 服务端)。
* **目标**：最大限度降低 CPU/RAM 占用，保持系统响应速度。

### 2. “计算”节点 (PC 通过 WSL2)

* **角色**：高性能“打工人”。
* **职责**：转码服务 (Microservices) 和 AI 推理 (Machine Learning)。
* **目标**：利用强大的 CPU/GPU 快速处理海量库（例如 70,000+ 张图片）。

## 📂 第一部分：NAS 端配置 (基础节点)

**建议目录结构：**

* `/data/photo`：源媒体文件（照片/视频）。
* `/data/immich`：配置文件和数据库存储。

### 1.1 环境变量 (`.env`)

将此文件存储在 `/data/immich/.env`。

```
# 存储配置
UPLOAD_LOCATION=./immich-library
DB_DATA_LOCATION=./immich-db

# 系统设置
TZ=Asia/Shanghai
IMMICH_VERSION=v2.5.3

# 数据库配置 (Postgres)
# 仅使用字母和数字
DB_PASSWORD=yourSecurePassword
DB_USERNAME=postgres
DB_DATABASE_NAME=immich

# Nginx 与网络
NGINX_BIND_IP=0.0.0.0
NGINX_EXTERNAL_PORT=443

# ARM NAS 的物理 IP 地址
BASE_SERVICE_IP=192.168.31.2
```

### 1.2 Immich 核心服务配置 (docker-compose.yml)

```yaml
name: immich

services:
  nginx:
    image: nginx:1.29.4-alpine 
    ports:
      - "${NGINX_BIND_IP}:${NGINX_EXTERNAL_PORT}:443" 
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro 
      - ./server.crt:/etc/nginx/keys/server.crt:ro  # SSL 证书
      - ./server.key:/etc/nginx/keys/server.key:ro  # SSL 私钥
      - ./ca.crt:/etc/nginx/keys/ca.crt:ro 
    depends_on:
      - immich-server
    restart: always
    mem_limit: 80m

  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - /data/photo/05.photo:/mnt/media/photo
    env_file:
      - .env
    environment:
      DB_USERNAME: postgres
      DB_PASSWORD: ${DB_PASSWORD}
      DB_DATABASE_NAME: immich
      IMMICH_WORKERS_INCLUDE: api # 仅处理 API 请求
    depends_on:
      - redis
      - database
    mem_limit: 900m
    restart: always

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9
    command: ["redis-server", "--ignore-warnings", "ARM64-COW-BUG"]
    healthcheck:
      test: redis-cli ping || exit 1
    mem_limit: 50m
    ports:
      - "6379:6379" 
    restart: always

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0
    ports:
       - "5432:5432" 
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
    volumes:
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: always
    mem_limit: 850m
```

### 1.3 Nginx 配置 (nginx.conf)

```nginx
events {
    worker_connections 256;    
}

http {
    server {
        listen 443 ssl http2;
        server_name photo.jack.home;

        ssl_certificate /etc/nginx/keys/server.crt;
        ssl_certificate_key /etc/nginx/keys/server.key;

        client_max_body_size 50000M;

        proxy_set_header Host              $http_host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 开启 Websockets 转发
        proxy_http_version 1.1;
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        "upgrade";
        proxy_redirect off;

        # 超时设置
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
        send_timeout 600s;

        location / {
            proxy_pass http://immich-server:2283;
        }
    }
}
```

### 1.4 资源占用实测 (2GB 内存设备)

在优化后的配置下，ARM NAS 上的实际资源占用情况：

| 容器名称 | CPU % | 内存占用 / 限制 | 内存占比 |
| :--- | :--- | :--- | :--- |
| **immich-nginx** | 0.00% | 2.8 MiB / 80 MiB | ~3.6% |
| **immich_server** | 0.11% | 313.8 MiB / 900 MiB | ~34.8% |
| **immich_postgres** | 0.04% | 122.9 MiB / 850 MiB | ~14.5% |
| **immich_redis** | 0.76% | 9.2 MiB / 50 MiB | ~18.5% |
| **总计开销** | **< 1.0%** | **~450 MiB 总计** | **~22.5%** |

## 💻 第二部分：PC 端配置 (计算节点)

在您的 PC 上运行以下配置（Windows WSL2 或 Linux），用于处理高负载任务。

### 2.1 计算节点 `docker-compose.ms.yml`

```yaml
name: immich-compute

services:
  immich-microservices:
    container_name: immich_microservices
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - /您的照片路径:/mnt/media/photo # 本地路径以加速扫描
    env_file:
      - .env
    environment:
      - DB_HOSTNAME=${BASE_SERVICE_IP}
      - DB_USERNAME=postgres
      - DB_PASSWORD=${DB_PASSWORD}
      - REDIS_HOSTNAME=${BASE_SERVICE_IP}
      - IMMICH_WORKERS_EXCLUDE=api # 关键：确保此节点只处理后台作业
    restart: always

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}
    volumes:
      - model-cache:/cache
    env_file:
      - .env
    ports:
      - '3003:3003'
    restart: always

volumes:
  model-cache:
```

## 🔑 核心部署策略

### 🚀 数据访问优化

为了让 **计算节点** 处理文件，它需要访问原始媒体资源。

* **建议**：在处理 70,000+ 张照片的初始索引期间，将照片放在 PC 的本地 SSD 上以获得最大的 IOPS。
* **备选**：通过 **NFS** 或 **SMB** 将 NAS 的 `/data/photo` 文件夹挂载到 PC，用于后续的日常后台任务。

### ⚙️ 机器学习 (AI) 集成

PC 端容器运行后：

1. 登录 Immich 网页界面。
2. 前往 **管理中心 (Administration) > 设置 (Settings) > 机器学习设置 (Machine Learning Settings)**。
3. 将 **Remote URL** 更新为 `http://<您的_PC_IP>:3003`。

### 🛡️ 防火墙配置

确保 NAS (基础节点) 允许来自 PC IP 地址的 `5432` (Postgres) 和 `6379` (Redis) 端口的入站流量。同样，PC 也需要允许 NAS 访问其 `3003` 端口（如果开启了反向通信）。