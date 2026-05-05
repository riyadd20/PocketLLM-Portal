# PocketLLM Portal

---

## Overview

PocketLLM is a three-tier application that provides a lightweight llm portal powered by Ollama. The system includes a real-time chat interface, persistent sessions, intelligent caching, and an admin dashboard for system monitoring.

---

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Frontend      │     │    Backend      │     │     Ollama      │
│    (NGINX)      │◄────┤   (Node.js)     │◄────┤   (Llama 3.2)   │
│   Port: 3000    │     │   Port: 3001    │     │   Port: 11434   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

### **Key Architectural Patterns**

* **Client-Server Architecture** — Frontend acts as client and backend (Node.js) as server, separating responsibilities and improving modularity
* **Cache-Aside Pattern** — Backend checks a SHA-256 cache with TTL before calling the model to reduce computation and speed up repeated queries
* **Repository Pattern** — Session and cache data stored in JSON files with helper functions handling all read/write operations for maintainability
* **Modular Middleware in Express** — Separate middleware functions handle logging, validation, rate limiting, and security headers, keeping backend modular

---

## Quick Start

### 1. **Launch the System**

```bash
# Build and start all services
docker compose up -d --build
```

```bash
# Pull the required LLM model (Run inside the folder)
docker exec -it ollama ollama pull llama3.2
```

### 2. **Access the Application**

* **Chat Portal:** [http://localhost:3000](http://localhost:3000)
* **Admin Dashboard:** [http://localhost:3000/admin.html](http://localhost:3000/admin.html)

**Default Admin Console Credentials:**

```
admin / csci578
```

### 4. **Stop the System**

```bash
docker compose down
```

---

## Project Structure

```
pocketllm/
├── backend/
│   ├── server.js              # Express backend (SSE streaming + caching)
│   ├── Dockerfile             # Backend container
│   ├── package.json           # Dependencies
│
├── frontend/
│   ├── index.html             # Chat interface
│   ├── admin.html             # Admin dashboard
│   ├── Dockerfile             # NGINX container
│
├── docker-compose.yml         # Service orchestration
└── README.md
```

---

## Container Services

### 1. **Ollama Service (`ollama`)**

* **Image:** `ollama/ollama:latest`
* **Port:** `11434`
* **Purpose:** Runs the LLM (Llama 3.2)


### 2. **Backend Service (`pocketllm-backend`)**

* **Base Image:** `node:18-alpine`
* **Port:** `3001`
* **Environment Variables:**

```
OLLAMA_HOST=http://ollama:11434
OLLAMA_MODEL=llama3.2
CACHE_TTL_MS=600000
PORT=3001
```


### 3. **Frontend Service (`pocketllm-frontend`)**

* **Base Image:** `nginx:alpine`
* **Port:** `3000`
* **Purpose:** Serves static HTML/CSS/JS for the chat interface