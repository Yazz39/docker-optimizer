# Examples

## Node.js Multi-Stage Build

**Before (Unoptimized):**
```dockerfile
FROM node:20
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "index.js"]
```

**After (Optimized):**
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY package.json ./
USER node
CMD ["node", "dist/index.js"]
```

**Size Reduction:** ~1GB → ~200MB

## Python with Poetry

```dockerfile
FROM python:3.12-slim AS builder

WORKDIR /app
RUN pip install poetry
COPY pyproject.toml poetry.lock ./
RUN poetry export -f requirements.txt --output requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /app/requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -m appuser && chown -R appuser:appuser /app
USER appuser
CMD ["python", "main.py"]
```

## Go with CGO

```dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
RUN apk add --no-cache git
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/main .
COPY --from=builder /app/config ./config
USER nobody
CMD ["./main"]
```

## Java with Gradle

```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY gradlew gradle gradle.properties ./
COPY build.gradle settings.gradle ./
RUN ./gradlew downloadDeps
COPY . .
RUN ./gradlew bootJar

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
RUN adduser -D appuser && chown -R appuser:appuser /app
USER appuser
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## Rust Release Build

```dockerfile
FROM rust:1.75-slim AS builder
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
RUN mkdir src && echo "fn main() {}" > src/main.rs
RUN cargo build --release
RUN rm -rf src
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /app/target/release/app ./
RUN useradd -m appuser && chown -R appuser:appuser /app
USER appuser
CMD ["./app"]
```

## Optimized .dockerignore

```
# Git
.git
.gitignore
.gitattributes

# IDE
.idea
.vscode
*.swp
*.swo

# Dependencies
node_modules
__pycache__
vendor
target

# Build outputs
dist
build
*.pyc
*.pyo

# Environment
.env
.env.*
*.local

# Docker
Dockerfile*
docker-compose*
.docker

# Documentation
README.md
*.md
docs

# Tests
test
tests
*_test.go
*.test.js

# Logs
logs
*.log
npm-debug.log
```

## Security Hardening Checklist

```dockerfile
# 1. Use specific base image version
FROM node:20.10.0-alpine

# 2. Use non-root user
RUN addgroup -g 1001 -S appgroup && adduser -u 1001 -S appuser -G appgroup
USER appuser

# 3. Minimal packages
RUN apk add --no-cache ca-certificates && rm -rf /var/cache/apk/*

# 4. Read-only filesystem (runtime)
# docker run --read-only

# 5. No secrets in image
# Use docker secrets or environment variables

# 6. Health check
HEALTHCHECK --interval=30s --timeout=3s CMD wget -q --spider http://localhost:3000/health || exit 1

# 7. Minimal exposed ports
EXPOSE 3000
```

## GitHub Actions Integration

```yaml
name: Build and Push Docker Image
on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Scan for vulnerabilities
        run: docker scan myapp:${{ github.sha }}
      
      - name: Push to registry
        run: |
          docker tag myapp:${{ github.sha }} registry.example.com/myapp:latest
          docker push registry.example.com/myapp:latest
```
