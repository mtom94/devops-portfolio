Meera 's DevOps Portfolio
Level 1: Docker CI/CD
- Dockerfile for static site.
- Auto-build on push: Auto-build on push: <image-card alt="CI Status" src="https://github.com/mtom94/devops-portfolio/workflows/CI/CD/badge.svg" ></image-card>

### Architecture Diagram

```mermaid
graph LR
    A[Git Push] --> B[GitHub Actions]
    B --> C[Docker Build]
    C --> D[Push Image to Docker Hub]
    D --> E[Deploy / Use Image]
```

