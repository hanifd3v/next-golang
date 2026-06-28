# Full-Stack SaaS Boilerplate (Next.js + Golang)

This project is a comprehensive full-stack SaaS boilerplate built with Next.js 16 and Golang. It demonstrates how to build a modern, scalable web application with clean architecture, gRPC communication, and a polished user interface.

## ✨ Features

### Frontend (Next.js 16)
- **Next.js 16**: App Router with React 19, Server Actions, and best practices
- **TypeScript**: Full static typing with `tsconfig.json`
- **Shadcn UI**: Component library for beautiful UI components
- **Tailwind CSS**: Utility-first CSS framework
- **Zustand**: Lightweight state management
- **TanStack Query**: Data fetching and state management
- **File-based routing**: Automatic routing with Next.js App Router
- **Protected routes**: Authentication and authorization system
- **Dark mode**: Built-in theme support

### Backend (Golang)
- **Clean Architecture**: Layered architecture with:
  - `interface/http` - HTTP controllers
  - `interface/grpc` - gRPC services
  - `usecase` - Business logic
  - `domain` - Domain entities
  - `infrastructure` - External dependencies
- **gRPC**: High-performance RPC framework with Protocol Buffers
- **Gin**: High-performance HTTP framework
- **gRPC-Gateway**: Automatic REST API for gRPC services
- **SQLBoiler**: Type-safe database access
- **SQLC**: Database queries with code generation
- **Ent Framework**: Optional ORM (uncommented but available)
- **Modular structure**: Organized by domain/feature

### DevOps & Tooling
- **Docker**: Containerization for frontend, backend, and database
- **Docker Compose**: Multi-container orchestration
- **Makefile**: Build and run tasks
- **Protobuf**: Schema definitions and code generation
- **Linting**: golangci-lint for Go code quality
- **Database Migration**: SQLBoiler-generated migration system

## 📁 Project Structure

### Frontend (Next.js)
```
frontend/
├── src/
│   ├── app/           # Next.js 16 App Router
│   ├── components/    # Reusable UI components
│   │   ├── ui/        # Shadcn UI components
│   │   ├── custom/    # Custom application components
│   ├── hooks/         # Custom React hooks
│   ├── lib/           # Utility functions
│   ├── store/         # Zustand stores
│   ├── services/      # API services (gRPC & REST)
│   ├── middleware/    # Authentication middleware
│   └── contexts/      # React contexts
├── public/            # Static assets
├── .env.local         # Environment variables
└── next.config.js     # Next.js configuration
```

### Backend (Golang)
```
backend/
├── cmd/
│   ├── api/       # HTTP API entry point
│   ├── grpc/      # gRPC server entry point
│   └── server/    # Combined server entry point
├── internal/
│   ├── config/    # Configuration management
│   ├── domain/    # Business entities
│   ├── infrastructure/ # Database, gRPC clients, etc.
│   ├── interface/ # HTTP Controllers & gRPC Services
│   │   ├── http/   # HTTP controllers
│   │   ├── grpc/   # gRPC services
│   ├── usecase/   # Business logic
├── pkg/           # Reusable packages
├── migration/     # Database migration files
└── proto/         # Protocol Buffer definitions
```

## 🚀 Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js >= 18
- Go >= 1.20
- Protobuf compiler

### 1. Setup the Environment
Create a `.env` file for the backend:
```bash
cp .env.example backend/.env
```

Create a `.env.local` for the frontend:
```bash
cp frontend/.env.local.example frontend/.env.local
```

### 2. Start the Application
Use Docker Compose to start all services:
```bash
docker-compose up --build
```

This will:
1. Start PostgreSQL database
2. Start backend service
3. Start frontend service
4. Apply database migrations
5. Generate gRPC code

### 3. Access the Application
- **Frontend**: http://localhost:3000
- **Backend (REST)**: http://localhost:8080 (proxied through frontend)
- **gRPC**: http://localhost:9090
- **Database**: http://localhost:5432

## 🛠️ Development

### Frontend Development
```bash
cd frontend
npm run dev
```

### Backend Development
```bash
cd backend
# Run server with hot reload (install air: go install github.com/air-verse/air@latest)
go run cmd/server/main.go
```

## 🧪 Testing

### Backend Tests
```bash
cd backend
go test ./...
```

## 🔄 API Documentation

### Auto-generated REST API
The backend includes gRPC-Gateway, which automatically generates a REST API from your gRPC services. You can access the Swagger documentation at:
```
http://localhost:8080/swagger/index.html
```

## 📂 Code Generation

### Generate gRPC Code
```bash
cd backend
make generate-grpc
```

### Generate SQLBoiler Code
```bash
cd backend
make generate-sqlboiler
```

## 📝 Database Migrations

### Apply Migrations
The database migrations are automatically applied on startup via Docker Compose.

### Generate Migrations
```bash
cd backend
make generate-migration <migration_name>
```

### Force Apply Migrations
```bash
cd backend
make force-migration
```

## 🔧 Technology Stack Summary

### Frontend
- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS, Shadcn UI
- **State Management**: Zustand, TanStack Query
- **RPC**: gRPC (via grpc-web)

### Backend
- **Language**: Go
- **Frameworks**: Gin, gRPC
- **Database**: PostgreSQL
- **ORM**: SQLBoiler (default), Ent (optional)
- **API**: gRPC-Gateway (REST auto-generation)
- **Validation**: SQLC, Go Playground Validators
- **Containerization**: Docker, Docker Compose
