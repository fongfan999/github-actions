# Custom GitHub Actions Repository

A collection of public, reusable GitHub Actions for continuous integration and continuous deployment (CI/CD) workflows.

## Available Actions

### 🚀 [Dokploy Deploy](./dokploy-deploy/README.md) (`dokploy-deploy`)
Builds a Docker image, pushes it to GitHub Container Registry (GHCR), caches it using GitHub Actions cache, and triggers a Dokploy deployment webhook with the head commit's ref and SHA.

- **Directory:** [`./dokploy-deploy`](./dokploy-deploy/)
- **Configuration & Usage:** See the [Dokploy Deploy Documentation](./dokploy-deploy/README.md) for full setup instructions and workflow examples.

---

## License

This repository is licensed under the [MIT License](LICENSE).
