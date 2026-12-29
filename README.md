# SmartCampus: Containerization and Deployment

Ticket Service (Flask) with PostgreSQL, run with Docker Compose and Kubernetes behind an NGINX API gateway.

| Path | Content |
|---|---|
| `REPORT.md` | Answers, commands and explanations for Q1 to Q9 |
| `Dockerfile`, `compose.yaml`, `.env.example` | Part I |
| `k8s/` | Deployment, Service and gateway configuration (Part II) |
| `infrastructure/base.yaml` | Teacher-supplied cluster infrastructure, unchanged |
| `evidence/` | Recorded output of the commands for Q2 to Q9 |

## Run with Compose

```bash
cp .env.example .env    # then set the lab password
docker build -t ticket-service:1.0.0 .
docker compose up -d
curl http://localhost:8000/health
```

## Run on Kubernetes

Requires the `exam` kind cluster prepared by the teacher's setup script.

```bash
kind load docker-image ticket-service:1.0.0 --name exam
kubectl apply -f k8s/
kubectl -n exam rollout restart deployment/gateway
kubectl -n exam port-forward service/gateway 8080:80
curl -H "X-API-Key: campus-key" http://localhost:8080/api/tickets
```
