# Distributed Immich Deployment: Optimizing for Low-Resource Devices (2GB RAM)

This guide provides a professional walkthrough for running a full-featured **Immich** instance using a distributed architecture. This approach is ideal for users with resource-constrained hardware (e.g., an ARM-based NAS with 2GB RAM) by offloading heavy computational tasks to a more powerful PC.

## 🏗️ Architectural Overview

Immich's design allows for service decoupling. By splitting the workload, we ensure the 24/7 album service remains stable on low-power hardware.

### 1. The "Base" Node (ARM NAS)

* **Role**: 24/7 Always-on Data Hub.
* **Responsibilities**: Storage, PostgreSQL (Database), Redis (Message Queue), and Immich API (Web Server).
* **Goal**: Minimize CPU/RAM usage to maintain system responsiveness.

### 2. The "Compute" Node (PC via WSL2)

* **Role**: High-performance "Worker".
* **Responsibilities**: Transcoding (Microservices) and AI Inference (Machine Learning).
* **Goal**: Utilize powerful CPU/GPU for rapid processing of large libraries (e.g., 70,000+ items).

## 📂 Part 1: NAS Configuration (The Base)

**Recommended Directory Structure:**

* `/data/photo`: Source media files (Photos/Videos).
* `/data/immich`: Configuration and database storage.

### 1.1 Environment Variables (`.env`)

Store this file in `/data/immich/.env`.

```
# Storage Configuration
UPLOAD_LOCATION=./immich-library
DB_DATA_LOCATION=./immich-db

# System Settings
TZ=Asia/Shanghai
IMMICH_VERSION=v2.5.3

# Database Configuration (Postgres)
# Use alphanumeric characters only
DB_PASSWORD=yourSecurePassword
DB_USERNAME=postgres
DB_DATABASE_NAME=immich

# Nginx & Network
NGINX_BIND_IP=0.0.0.0
NGINX_EXTERNAL_PORT=443

# The physical IP of your ARM NAS
BASE_SERVICE_IP=192.168.31.2
```
### 1.2 Immich Config （Docker-Compose.yml)
```
#
# WARNING: To install Immich, follow our guide: https://docs.immich.app/install/docker-compose
#
# Make sure to use the docker-compose.yml of the current release:
#
# https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
#
# The compose file on main may not be compatible with the latest release.

name: immich

services:
  nginx:
    image: nginx:1.29.4-alpine 
    ports:
      - "${NGINX_BIND_IP}:${NGINX_EXTERNAL_PORT}:443" 
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro 
      - ./server.crt:/etc/nginx/keys/server.crt:ro  # Mount the SSL certificate file (needed only if using HTTPS)
      - ./server.key:/etc/nginx/keys/server.key:ro  # Mount the SSL private key file (needed only if using HTTPS)
      - ./ca.crt:/etc/nginx/keys/ca.crt:ro 
    depends_on:
      - immich-server
    restart: always
    healthcheck:
      disable: false
    mem_limit: 80m

  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    # extends:
    #   file: hwaccel.transcoding.yml
    #   service: cpu # set to one of [nvenc, quicksync, rkmpp, vaapi, vaapi-wsl] for accelerated transcoding
    volumes:
      # Do not edit the next line. If you want to change the media storage location on your system, edit the value of UPLOAD_LOCATION in the .env file
      - ${UPLOAD_LOCATION}:/data
      - /data/photo/05.photo:/mnt/media/photo

    env_file:
      - .env

    environment:
      DB_USERNAME: postgres
      DB_PASSWORD: ${DB_PASSWORD}
      DB_DATABASE_NAME: immich
      IMMICH_WORKERS_INCLUDE: api
    # ports:
    #  - '2283:2283'
    depends_on:
      - redis
      - database
    mem_limit: 900m
    restart: always
    healthcheck:
      disable: false

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9@sha256:546304417feac0874c3dd576e0952c6bb8f06bb4093ea0c9ca303c73cf458f63
    command: ["redis-server", "--ignore-warnings", "ARM64-COW-BUG"]
    healthcheck:
      test: redis-cli ping || exit 1
    mem_limit: 50m
    ports:
      - "6379:6379" 
    restart: always

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf63357191b76a916ae5eb93464d65c07511da41e3bf7a8416db519b40b1c23
    ports:
       - "5432:5432" 
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
      # Uncomment the DB_STORAGE_TYPE: 'HDD' var if your database isn't stored on SSDs
      # DB_STORAGE_TYPE: 'HDD'
    volumes:
      # Do not edit the next line. If you want to change the database storage location on your system, edit the value of DB_DATA_LOCATION in the .env file
      - ${DB_DATA_LOCATION}:/var/lib/postgresql/data
    shm_size: 128mb
    restart: always
    mem_limit: 850m
    healthcheck:
       disable: false
```
### 1.3 Ngnix Config
```
events {
    worker_connections  256;    
}

http {
    server {
        listen 443 ssl http2;
        server_name photo.jack.home;

        ssl_certificate /etc/nginx/keys/server.crt;  # Path to the SSL certificate (keep this line for HTTPS)
        ssl_certificate_key /etc/nginx/keys/server.key;  # Path to the SSL certificate key (keep this line for HTTPS)
        # ssl_client_certificate /etc/nginx/keys/ca.crt;  # only needed if enabling client-side SSL certificate verification
        # ssl_verify_client on;                           # only needed if enabling client-side SSL certificate verification

        client_max_body_size 50000M;

        # Set headers
        proxy_set_header Host              $http_host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # enable websockets
        proxy_http_version 1.1;
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        "upgrade";
        proxy_redirect off;

        # set timeout
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
        send_timeout 600s;

        location / {
            proxy_pass http://immich-server:2283;
        }
    }
}

```
### 1.4 Resource Benchmarks (2GB RAM Device)

Actual resource footprint on an ARM NAS with this optimized setup:

| Container | CPU % | RAM Usage / Limit | RAM % | 
| ----- | ----- | ----- | ----- | 
| **immich-nginx** | 0.00% | 2.8 MiB / 80 MiB | \~3.6% | 
| **immich_server** | 0.11% | 313.8 MiB / 900 MiB | \~34.8% | 
| **immich_postgres** | 0.04% | 122.9 MiB / 850 MiB | \~14.5% | 
| **immich_redis** | 0.76% | 9.2 MiB / 50 MiB | \~18.5% | 
| **Total Overhead** | **< 1.0%** | **\~450 MiB Total** | **\~22.5%** | 

## 💻 Part 2: PC Configuration (The Workers)

Run this on your PC (Windows WSL2 or Linux) to handle the heavy lifting.

### 2.1 `docker-compose.ms.yml`

```yaml
name: immich-compute

services:
  immich-microservices:
    container_name: immich_microservices
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-release}
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - /your photo path:/mnt/media/photo # Local path for faster scanning
    env_file:
      - .env
    environment:
      - DB_HOSTNAME=${BASE_SERVICE_IP}
      - DB_USERNAME=postgres
      - DB_PASSWORD=${DB_PASSWORD}
      - REDIS_HOSTNAME=${BASE_SERVICE_IP}
      - IMMICH_WORKERS_EXCLUDE=api # Crucial: ensures this node only handles background jobs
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

## 🔑 Key Deployment Strategies

### 🚀 Data Access Optimization

For the **Compute Node** to process files, it needs access to the source media.

* **Recommendation**: During initial indexing of 70,000+ photos, keep a local copy on the PC's SSD to maximize IOPS.
* **Alternative**: Mount the NAS `/data/photo` folder to the PC via **NFS** or **SMB** for ongoing background tasks.

### ⚙️ Machine Learning Integration

Once the PC containers are running:

1. Log in to the Immich Web Interface.
2. Go to **Administration > Settings > Machine Learning Settings**.
3. Update the **Remote URL** to `http://<YOUR_PC_IP>:3003`.

### 🛡️ Firewall Configuration

Ensure the NAS (Base Node) allows incoming traffic on ports `5432` (Postgres) and `6379` (Redis) from the PC's IP address. Similarly, the PC must allow the NAS to reach port `3003` if bidirectional communication is required.