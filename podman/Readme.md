# Podman software for containerization

#### [Docs] https://podman.io/docs

# 🐳 Podman Learning Roadmap (Beginner → Advanced)

## 📌 What is Podman?

Podman is a **daemonless container engine** for developing, managing, and running OCI containers.  
It is widely used as a **secure alternative to Docker**, with built-in support for **rootless containers**.

---

# 🟢 LEVEL 1: BASIC

## 📖 Introduction (Fundamentals)

### What You’ll Learn
- What containers are
- Difference between Virtual Machines vs Containers
- Podman vs Docker basics
- Installing Podman
- Running your first container

### Key Concepts
- Images vs Containers
- Container registries (Docker Hub, Quay)
- Rootless containers
- CLI basics

---

## ⚙️ Development (Hands-On Basics)

### Install Podman

```bash
# Ubuntu
sudo apt install podman

# Fedora
sudo dnf install podman

# Mac (via brew)
brew install podman

## Basic commands
# Pull an image
podman pull nginx

# Run a container
podman run -d -p 8080:80 nginx

# List running containers
podman ps

# List all containers
podman ps -a

# Stop container
podman stop <container_id>

# Remove container
podman rm <container_id>

## Inspect & Logs
# Inspect container
podman inspect <container_id>

# View logs
podman logs <container_id>

🟡 LEVEL 2: INTERMEDIATE
📖 Development Concepts
What You’ll Learn
Building images
Podmanfile (Dockerfile compatible)
Volumes & storage
Networking
Pods (Podman’s key feature)

---

````markdown
# 🐳 Podman Learning Roadmap (Beginner → Advanced)

## 📌 What is Podman?

Podman is a **daemonless container engine** for developing, managing, and running OCI containers.  
It is widely used as a **secure alternative to Docker**, with built-in support for **rootless containers**.

---

# 🟢 LEVEL 1: BASIC

## 📖 Introduction (Fundamentals)

### What You’ll Learn
- What containers are
- Difference between Virtual Machines vs Containers
- Podman vs Docker basics
- Installing Podman
- Running your first container

### Key Concepts
- Images vs Containers
- Container registries (Docker Hub, Quay)
- Rootless containers
- CLI basics

---

## ⚙️ Development (Hands-On Basics)

### Install Podman

```bash
# Ubuntu
sudo apt install podman

# Fedora
sudo dnf install podman

# Mac (via brew)
brew install podman
````

---

### Basic Commands

```bash
# Pull an image
podman pull nginx

# Run a container
podman run -d -p 8080:80 nginx

# List running containers
podman ps

# List all containers
podman ps -a

# Stop container
podman stop <container_id>

# Remove container
podman rm <container_id>
```

---

### Inspect & Logs

```bash
# Inspect container
podman inspect <container_id>

# View logs
podman logs <container_id>
```

---

## 🧪 Project (Basic)

### Project: Run a Static Website with Nginx

#### Step 1: Create HTML file

```html
<h1>Hello from Podman</h1>
```

#### Step 2: Run container with volume

```bash
podman run -d -p 8080:80 -v $(pwd):/usr/share/nginx/html:ro nginx
```

#### Step 3: Open in browser

```
http://localhost:8080
```

---

# 🟡 LEVEL 2: INTERMEDIATE

## 📖 Development Concepts

### What You’ll Learn

* Building images
* Podmanfile (Dockerfile compatible)
* Volumes & storage
* Networking
* Pods (Podman’s key feature)

---

## ⚙️ Development (Hands-On)

### Create a Podmanfile

```Dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "app.js"]
```

---

### Build Image

```bash
podman build -t my-node-app .
```

---

### Run Container

```bash
podman run -p 3000:3000 my-node-app
```

---

### Volumes

```bash
podman volume create mydata
podman run -v mydata:/data alpine
```

---

### Networking

```bash
podman network create mynet
podman run --network mynet nginx
```

---

### Pods (Important)

```bash
# Create pod
podman pod create --name mypod -p 8080:80

# Run containers in pod
podman run -dt --pod mypod nginx
podman run -dt --pod mypod redis
```

---

## 🧪 Project (Intermediate)

### Project: Multi-Service App (Node.js + Redis)

#### Step 1: Create Node.js app connecting to Redis

#### Step 2: Create Pod

```bash
podman pod create -p 3000:3000 --name app-pod
```

#### Step 3: Run services

```bash
podman run -d --pod app-pod redis
podman run -d --pod app-pod my-node-app
```

---

### Outcome

* Understand container communication
* Learn Podman pods (similar to Kubernetes)

---

# 🔴 LEVEL 3: ADVANCED

## 📖 Advanced Concepts

### What You’ll Learn

* Rootless security model
* Systemd integration
* Podman Compose
* Image registries
* Kubernetes YAML generation
* CI/CD integration

---

## ⚙️ Development (Hands-On)

### Rootless Containers

```bash
podman info | grep rootless
```

---

### Generate Systemd Service

```bash
podman generate systemd --name mycontainer > mycontainer.service
```

---

### Podman Compose

```bash
pip install podman-compose
```

```yaml
version: "3"
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

```bash
podman-compose up
```

---

### Push Image to Registry

```bash
podman login docker.io
podman tag my-app docker.io/username/my-app
podman push docker.io/username/my-app
```

---

### Generate Kubernetes YAML

```bash
podman generate kube mypod > pod.yaml
```

---

## 🧪 Project (Advanced)

### Project: Full Stack Microservices System

#### Stack

* Frontend (React)
* Backend (Node.js)
* Database (PostgreSQL)

---

### Step 1: Build Images

```bash
podman build -t frontend ./frontend
podman build -t backend ./backend
```

---

### Step 2: Create Pod

```bash
podman pod create -p 8080:80 --name fullstack-pod
```

---

### Step 3: Run Services

```bash
podman run -d --pod fullstack-pod postgres
podman run -d --pod fullstack-pod backend
podman run -d --pod fullstack-pod frontend
```

---

### Step 4: Export to Kubernetes

```bash
podman generate kube fullstack-pod > deployment.yaml
```

---

### Step 5: CI/CD Example (GitHub Actions)

```yaml
name: Podman CI

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Image
        run: podman build -t app .
      - name: Push Image
        run: podman push app
```

---

# 🚀 Learning Timeline

## Week 1 (Basic)

* Install Podman
* Run containers
* Learn CLI commands

## Week 2 (Intermediate)

* Build images
* Work with volumes & networks
* Learn pods

## Week 3 (Advanced)

* Systemd & Compose
* Push images
* Kubernetes integration

---

# 🧠 Key Takeaways

* Podman is **daemonless and secure**
* Supports **rootless containers**
* Pods simulate **Kubernetes behavior**
* Compatible with Docker workflows
* Great for **DevOps & Cloud-native development**

---

# 📚 Practice Ideas

* Convert Docker projects to Podman
* Build microservices using pods
* Deploy Podman-generated YAML to Kubernetes
* Integrate Podman into CI/CD pipelines

---

```
```
