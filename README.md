# Microservices-Task

Containerized Node.js microservices application orchestrated with Docker and Docker Compose.

## Architecture & Services

Three Node.js (Express) microservices run on a shared Docker bridge network (`microservices-network`), allowing `gateway-service` to communicate with `user-service` and `product-service` using Docker Compose service names:

| Service | Container Name | Port | Internal Endpoint | Description |
| :--- | :--- | :--- | :--- | :--- |
| **User Service** | `user-service` | `3000` | `http://user-service:3000` | Serves user data (`/users`, `/health`) |
| **Product Service** | `product-service` | `3001` | `http://product-service:3001` | Serves product data (`/products`, `/health`) |
| **Gateway Service** | `gateway-service` | `3003` | `http://gateway-service:3003` | API Gateway proxying requests to backend services (`/api/users`, `/api/products`, `/health`) |

## Project Structure

```text
Microservices-Task/
├── Microservices/
│   ├── user-service/
│   │   ├── .dockerignore
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   ├── product-service/
│   │   ├── .dockerignore
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   ├── gateway-service/
│   │   ├── .dockerignore
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   └── order-service/
│       ├── app.js
│       └── package.json
├── screenshots/
├── docker-compose.yml
└── README.md
```

---

## Setup Instructions

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.

### Build and Start the Services
1. Clone the repository and navigate into the project directory:
   ```bash
   git clone https://github.com/Minesh13096/Microservices-Task.git
   cd Microservices-Task
   ```
2. Build the images and start all three services:
   ```bash
   docker compose up -d --build
   ```
   *(If using legacy standalone Compose v1, use `docker-compose up -d --build`.)*
3. Verify that all containers are running and healthy:
   ```bash
   docker compose ps
   ```
4. To stop and remove the containers and network:
   ```bash
   docker compose down
   ```

---

## How to Test Each Service

### 1. Health Checks
```bash
curl http://localhost:3000/health
# {"status":"User Service is healthy"}

curl http://localhost:3001/health
# {"status":"Product Service is healthy"}

curl http://localhost:3003/health
# {"status":"Gateway Service is healthy"}
```

### 2. User Service (Port `3000`)
- **Direct endpoint:**
  ```bash
  curl http://localhost:3000/users
  ```
  Expected output:
  ```json
  [{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]
  ```
- Or open in browser: `http://localhost:3000/users`

### 3. Product Service (Port `3001`)
- **Direct endpoint:**
  ```bash
  curl http://localhost:3001/products
  ```
  Expected output:
  ```json
  [{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]
  ```
- Or open in browser: `http://localhost:3001/products`

### 4. Gateway Service (Port `3003`)
Tests inter-container communication over `microservices-network`:
- **Users via Gateway:**
  ```bash
  curl http://localhost:3003/api/users
  ```
  Expected output:
  ```json
  [{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]
  ```
- **Products via Gateway:**
  ```bash
  curl http://localhost:3003/api/products
  ```
  Expected output:
  ```json
  [{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]
  ```

---

## Troubleshooting Tips

- **Port already in use (`Bind for 0.0.0.0:3000 failed`):**
  Ensure no local Node.js process or another container is using ports `3000`, `3001`, or `3003`. On Windows, check with `netstat -ano | findstr :3000` or stop conflicting containers via `docker ps`.
- **Gateway returns `500 Error fetching users/products`:**
  - Verify all containers are attached to the same network (`docker network inspect microservices-task_microservices-network`).
  - Confirm the service names in `docker-compose.yml` (`user-service`, `product-service`) match the hostnames in `Microservices/gateway-service/app.js`.
  - Check logs for details: `docker compose logs -f gateway-service`.
- **Dependency or code changes not reflected:**
  Rebuild images without cache:
  ```bash
  docker compose build --no-cache
  docker compose up -d
  ```
- **Docker daemon not running:**
  Ensure Docker Desktop is started and shows **Engine running** before executing `docker compose` commands.
- **`Cannot GET /` when opening `http://localhost:3000` in a browser:**
  Each microservice exposes specific routes rather than `/`. Use `/health`, `/users`, `/products`, `/api/users`, or `/api/products`.

---

## Verification & Running Services Screenshots

### Container Status (`docker compose ps`)
```text
NAME              IMAGE                                COMMAND                  SERVICE           STATUS                    PORTS
gateway-service   microservices-task-gateway-service   "docker-entrypoint.s…"   gateway-service   Up (healthy)              0.0.0.0:3003->3003/tcp
product-service   microservices-task-product-service   "docker-entrypoint.s…"   product-service   Up (healthy)              0.0.0.0:3001->3001/tcp
user-service      microservices-task-user-service      "docker-entrypoint.s…"   user-service      Up (healthy)              0.0.0.0:3000->3000/tcp
```

### User Service (`http://localhost:3000/users`)
![User Service Running](screenshots/user-service.png)

### Product Service (`http://localhost:3001/products`)
![Product Service Running](screenshots/product-service.png)

### Gateway Service → Users (`http://localhost:3003/api/users`)
![Gateway Service Users Endpoint](screenshots/gateway-service.png)

### Gateway Service → Products (`http://localhost:3003/api/products`)
![Gateway Service Products Endpoint](screenshots/gateway-service-products.png)
