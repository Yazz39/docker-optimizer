---
name: docker-optimizer
description: Docker optimization toolkit. Generate optimized Dockerfiles, multi-stage builds, security hardening, image size reduction for any language.
license: MIT
compatibility: universal
metadata:
  agents:
    - opencode
    - claude-code
    - cursor
    - copilot
    - cline
    - kilo
    - hermes
    - openclaw
  category: devops
  tags:
    - docker
    - containers
    - optimization
    - multi-stage
    - security
    - devops
    - image
  version: 1.0.0
---

# Docker Optimizer Skill

## Capabilities

Optimize Docker builds and images:

1. **Multi-Stage Builds**: Separate build and runtime
2. **Image Size Reduction**: Minimal base images, layer caching
3. **Security Hardening**: Non-root users, distroless images
4. **Build Optimization**: Layer ordering, .dockerignore
5. **CI/CD Templates**: GitHub Actions, GitLab CI

## Supported Languages

- **Node.js**: npm, yarn, pnpm
- **Python**: pip, poetry, pipenv
- **Go**: modules, CGO
- **Java**: Maven, Gradle
- **Rust**: Cargo
- **Ruby**: Bundler

## Commands

- `optimize dockerfile` - Optimize existing Dockerfile
- `generate multi-stage` - Create multi-stage build
- `add security` - Security hardening
- `create dockerignore` - Generate .dockerignore
- `reduce image size` - Size optimization tips

## Examples

See EXAMPLES.md for detailed usage examples.
