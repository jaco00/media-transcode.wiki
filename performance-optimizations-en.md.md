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

### 1.2 Resource Benchmarks (2GB RAM Device)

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
      - /mnt/win/05.photo:/mnt/media/photo # Local path for faster scanning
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