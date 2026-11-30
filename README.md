# eureka-server

**Service discovery** del sistema (Netflix Eureka). `ms-usuarios`, `ms-compras` y `api-gateway`
se registran aquí al arrancar, y el gateway / ms-compras resuelven los nombres lógicos
(`lb://ms-usuarios`) a las réplicas vivas.

| | |
|---|---|
| Puerto | `8761` (dashboard en `http://<host>:8761`) |
| Imagen | `<DOCKERHUB_USERNAME>/eureka-server` |

Configuración relevante para Docker Swarm:

- `enable-self-preservation=false` y desalojo cada 10 s: cuando se escala **hacia abajo**
  (`docker service scale sistema_ms-compras=1`) las réplicas eliminadas desaparecen del registro rápidamente.
- Los clientes usan `prefer-ip-address=true` y `SPRING_CLOUD_INETUTILS_PREFERRED_NETWORKS=10.20.`
  para registrar la IP de la red overlay del stack (no la de la red `ingress`).

```bash
docker build -t eureka-server .
docker run -p 8761:8761 eureka-server
```

CI/CD: `.github/workflows/ci-cd.yml` → build + test → imagen (Docker Hub + Trivy) → rolling update en Swarm → healthcheck.
Secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`.
