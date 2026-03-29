# SecureProxy 3

> Network proxy service with C-based packet inspection, logging, and access policies

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
C, POSIX, SQLite, Makefile

## 🏗️ Architecture
Backend service with C, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/secureproxy-3
cd secureproxy-3

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
