# Docker: Key Terms & How They Fit Together
 
## 1. Core terms
 
### Docker
A platform for **building, shipping and running applications in containers**. It packages an app with everything it needs so it runs the same on any machine.
 
### Docker Engine
The **runtime** that does the work: a background service (the *daemon*) plus the `docker` CLI. It builds images, runs containers and manages networks and volumes. It sits on top of the host OS.
 
### Container
A **running instance of an image**. It's a lightweight, isolated environment with its own filesystem, processes and network, and it **shares the host's OS kernel**.
- You can run many containers from one image.
- Containers are meant to be disposable. You remove one and start a new one from the image.
### Image
A **read-only, packaged blueprint** of an application: code, runtime, libraries, config and a minimal OS filesystem.
- Built from a Dockerfile, or pulled from a registry.
- Made of **layers**. Each Dockerfile instruction adds one, and Docker caches them to speed up rebuilds.
- Image : container is like **class : object**.
### Dockerfile
A **plain-text file of instructions** that Docker follows to **build an image**. Because it's code, it can be version-controlled in Git (*infrastructure as code*).
 
| Instruction | What it does | When it runs |
|---|---|---|
| `FROM` | Sets the base image to start from (e.g. `node:14`) | Build |
| `WORKDIR` | Sets the working directory for later instructions | Build |
| `COPY` | Copies files from your machine into the image | Build |
| `RUN` | Runs a command, e.g. installing dependencies | **Build** |
| `EXPOSE` | Documents which port the app listens on | Info only |
| `CMD` | Default command run when a **container starts** | **Run** |
| `ENTRYPOINT` | Fixed command run when a container starts (`CMD` supplies its default args) | **Run** |
 
Key distinction: **`RUN` happens when the image is built, `CMD` happens when the container starts.**
 
```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends \
        pkg-config \
        default-libmysqlclient-dev \
        build-essential \
    && rm -rf /var/lib/apt/lists/*
COPY . .
RUN pip install flask mysqlclient
COPY . .
EXPOSE 5002
CMD ["python", "app.py"]
```
`the packages in the first RUN` is copied before the rest of the code so the `pip install flask mysqlclient` layer stays cached when only your code changes.
 
### Registry
A **system for storing and sharing images**.
- **Public:** Docker Hub
- **Private:** AWS ECR, or a company's own registry
- Commands: `docker login`, `docker push`, `docker pull`
### Docker Hub
Docker's **public cloud registry** for sharing images (e.g. official `node`, `postgres` and `nginx` images).
 
### Docker Compose
A **tool for defining and running multi-container applications**. You describe every service in one **YAML** file (`compose.yaml` / `docker-compose.yml`) and start the whole stack with one command.
- Each service either **builds** from a Dockerfile (`build: .`) or **pulls** an image (`image: postgres:16`).
- Services share a network and reach each other **by service name** (e.g. host `db`, not `localhost`).
- `depends_on` controls start order only. It does **not** wait for a service to be *ready*; use a healthcheck for that.
```yaml
services:
  web:
    build: .                 # Dockerfile → image → container
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/app   # "db" = service name
    depends_on:
      - db
  db:
    image: postgres:16       # pulled from a registry, no Dockerfile
    environment:
      - POSTGRES_PASSWORD=pass
    volumes:
      - db-data:/var/lib/postgresql/data
 
volumes:
  db-data:
```
 
### Volume
Storage that **lives outside the container's lifecycle**, so data (e.g. a database) survives when containers are removed.
- **Named volume:** managed by Docker (`db-data` above)
- **Bind mount:** maps a folder on your machine into the container (handy for development)
### Network
How containers talk to each other and the outside world.
 
| Driver | Behaviour |
|---|---|
| **bridge** | Default. Private internal network on the host; containers on it can talk to each other |
| **host** | Container shares the host's network directly, with no isolation |
| **none** | No networking at all |
 
Commands: `docker network ls`, `docker network create`, `docker network connect`
 
### Port mapping
`-p 8080:3000` (or `ports:` in Compose) maps **host port → container port**, so you can reach the app from outside the container.
 
---
 
## 2. Containers vs virtual machines
 
| | Containers | Virtual machines |
|---|---|---|
| Sits on | Docker Engine → host OS | Hypervisor → each VM has its **own guest OS** |
| Startup | Seconds | Minutes |
| Resources | Lightweight, efficient | Heavy |
| Portability | High | Lower |
| Isolation | Process-level | Strong (full OS) |
 
Containers **share the host kernel**, and that's why they're light and fast.
 
---
 
## 3. Beyond one machine: orchestration
 
| Tool | What it does |
|---|---|
| **Docker Compose** | Runs multiple containers on **one machine** |
| **Docker Swarm** | Docker's built-in clustering. Easy to start, no auto-scaling, limited to the Docker API |
| **Kubernetes** | Industry-standard orchestration across a **cluster**. Auto-scaling and self-healing; harder to set up |
 
Orchestration tools are used for large-scale deployments, high availability, and automatic scaling and recovery.
 
---
 
## 4. Essential commands cheat sheet
 
| Command | Purpose |
|---|---|
| `docker --version` / `docker info` | Check the installation |
| `docker build -t myapp .` | Build an image from the Dockerfile in the current folder |
| `docker images` | List images |
| `docker run -d -p 3000:3000 myapp` | Start a container (detached, port mapped) |
| `docker ps` / `docker ps -a` | List running / all containers |
| `docker stop <id>` / `docker rm <id>` | Stop / remove a container |
| `docker logs <id>` | View container output |
| `docker exec -it <id> sh` | Open a shell inside a running container |
| `docker push` / `docker pull` | Upload / download an image to/from a registry |
| `docker compose up -d` | Build/pull and start the whole stack |
| `docker compose down` | Stop and remove the stack |
 
---
 
## 5. The big picture: how it all fits together
 
```
                    ┌──────────────────────────────┐
                    │      compose.yaml (YAML)     │
                    │  defines MANY services that  │
                    │  run together as one stack   │
                    └──────────────┬───────────────┘
                                   │ each service uses either
                   ┌───────────────┴────────────────┐
                   │ build: .                       │ image: postgres:16
                   ▼                                ▼
┌──────────────┐ docker build ┌──────────┐ docker push  ┌────────────────────┐
│  Dockerfile  │ ───────────► │  IMAGE   │ ───────────► │ REGISTRY           │
│ (recipe,     │              │ (packaged│ ◄─────────── │ Docker Hub, AWS ECR│
│  plain text) │              │  blueprint│ docker pull │ (stores & shares   │
└──────────────┘              │  read-only)│            │  images)           │
                              └─────┬────┘              └────────────────────┘
                                    │ docker run  (or docker compose up)
                                    ▼
                   ┌─────────────────────────────────┐
                   │  CONTAINER(S)                   │
                   │  running instances of an image  │
                   │  isolated processes on the host │
                   └────────────────┬────────────────┘
                                    │ connected by
                                    ▼
                   ┌─────────────────────────────────┐
                   │  NETWORKS (bridge / host / none)│
                   │  VOLUMES (persistent data)      │
                   └─────────────────────────────────┘
 
        All of this is managed by the DOCKER ENGINE running on the HOST OS.
```
 
**One-line flow to memorise:**
 
> **Dockerfile** → `docker build` → **Image** → `docker push/pull` ↔ **Registry**
> **Image** → `docker run` → **Container**
> **Compose** → `docker compose up` → many **Containers** on a shared **Network**
 
**Analogy:** Dockerfile = recipe · Image = the cooked dish, frozen and packaged · Container = a portion served and being eaten · Registry = the supermarket freezer · Compose = the menu for a full meal.

