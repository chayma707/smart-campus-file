# SmartCampus: Practical Exam Report

Name: ____________________  Group: __________

The full recorded output of each step is in `evidence/`.

## Part I: Docker and Docker Compose

### Q1. Dockerfile

| Problem | Correction |
|---|---|
| `python:3.12` is a large image | `python:3.12-slim` |
| `COPY . .` before `pip install` invalidates the cache on every code change | Copy `requirements.txt` and install first, then copy `app.py` |
| pip keeps its download cache in the layer | `pip install --no-cache-dir` |
| `EXPOSE 8000`, but the application listens on 5000 | `EXPOSE 5000` |
| Runs as root | Create `appuser` and switch with `USER appuser` |
| `python app.py` starts the Flask development server | `gunicorn --bind 0.0.0.0:5000 app:app` |

### Q2. Build

```bash
docker build -t ticket-service:1.0.0 .
docker images ticket-service
docker run --rm ticket-service:1.0.0 id
```

The image is built (207 MB disk usage) and runs as `uid=10001(appuser)`. Evidence: `evidence/q2-build.txt`.

### Q3. Docker Compose

| Problem | Correction |
|---|---|
| `8000:8000` targets a port nothing listens on | `8000:5000` |
| `DB_HOST: localhost` is the API container itself | `DB_HOST: db`, the service name resolved by Compose DNS |
| No persistent storage | Named volume `db-data` on `/var/lib/postgresql/data` |
| `depends_on` only waits for the container to start | `pg_isready` healthcheck and `condition: service_healthy` |
| PostgreSQL published on 5432 | `ports` removed; it is reachable only on the Compose network |
| No restart policy | `restart: on-failure` |

```bash
cp .env.example .env    # then set the lab password
docker compose up -d
docker compose ps -a
```

Both containers are up, and `db` is healthy. Evidence: `evidence/q3-compose.txt`.

### Q4. Functional testing and persistence

```bash
curl -i http://localhost:8000/health
curl -i -X POST http://localhost:8000/tickets -H "Content-Type: application/json" \
  -d '{"student_id": 101, "title": "Wi-Fi connection problem"}'
curl http://localhost:8000/tickets
docker compose down
docker compose up -d
curl http://localhost:8000/tickets
```

Health returned 200, creation returned 201, and ticket 1 was still present after the containers were recreated. Evidence: `evidence/q4-persistence.txt`.

**Why the data was preserved:** PostgreSQL writes to the named volume `db-data`, whose life cycle is independent of the containers. `docker compose down` removes the containers and the network but keeps named volumes, and the new `db` container mounts the same one. `docker compose down -v` would delete the data.

## Part II: Kubernetes

### Q5. Deployment

Values completed in `k8s/deployment.yaml`: `replicas: 2`, selector `app: ticket` (it must match the Pod template label), image `ticket-service:1.0.0`, `containerPort: 5000`, and an HTTP readiness probe on `/health`, port 5000.

```bash
docker image save --platform linux/amd64 -o ticket-service-1.0.0.tar ticket-service:1.0.0
kind load image-archive ticket-service-1.0.0.tar --name exam
kubectl apply -f k8s/deployment.yaml
kubectl -n exam rollout status deployment/api
kubectl -n exam get pods -l app=ticket
```

Both Pods are `1/1 Running`. Evidence: `evidence/q5-deployment.txt`.

### Q6. Service

1. The selector `app: student` matches no Pod, so the Service has no endpoints. Corrected to `app: ticket`.
2. `targetPort: 8000` is not the container's port. Corrected to `5000`.

```bash
kubectl apply -f k8s/service.yaml
kubectl -n exam get endpointslices -l kubernetes.io/service-name=api
kubectl -n exam port-forward service/api 8001:5000
curl -i http://localhost:8001/health
```

The Service has two endpoints on port 5000, and `/health` returned 200. Evidence: `evidence/q6-service.txt`.

### Q7. Scaling and self-healing

```bash
kubectl -n exam scale deployment/api --replicas=3
kubectl -n exam get pods -l app=ticket
kubectl -n exam delete pod <pod-name>
kubectl -n exam get pods -l app=ticket
```

After one of the three Pods was deleted, a replacement with a new name appeared within about a second and became ready a few seconds later. Evidence: `evidence/q7-scaling.txt`.

**Why Kubernetes creates a new Pod:** the Deployment declares a desired state of three replicas, enforced by its ReplicaSet. The ReplicaSet controller continuously compares the actual number of matching Pods with the desired number. After the deletion it saw two instead of three, so it created another from the template. It is a new Pod, not the old one restarted.

### Q8. Rolling update and rollback

```bash
kubectl -n exam set image deployment/api ticket=ticket-service:2.0.0
kubectl -n exam rollout status deployment/api
kubectl -n exam rollout history deployment/api
kubectl -n exam rollout undo deployment/api
kubectl -n exam rollout status deployment/api
kubectl -n exam get deployment api -o jsonpath='{.spec.template.spec.containers[0].image}'
```

After the update, `/version` returned 2.0.0. After the rollback, the Deployment and all three Pods use `ticket-service:1.0.0`, and `/version` returned 1.0.0. The history then shows revisions 2 and 3, because the rollback reuses revision 1 as the new revision 3. Evidence: `evidence/q8-rollout.txt`.

### Q9. API Gateway

The configuration proxied to `http://student:5000/`, a Service that does not exist. It is corrected to `http://api:5000/`. The trailing slash makes NGINX replace `/api/` with `/`, so `/api/tickets` reaches the service as `/tickets`.

```bash
kubectl apply -f k8s/gateway-config.yaml
kubectl -n exam rollout restart deployment/gateway
kubectl -n exam port-forward service/gateway 8080:80
curl -i http://localhost:8080/api/tickets
curl -i -H "X-API-Key: wrong-key" http://localhost:8080/api/tickets
curl -i -H "X-API-Key: campus-key" http://localhost:8080/api/tickets
```

| Request | HTTP status |
|---|---|
| Without API key | 401 |
| With an incorrect API key | 401 |
| With the correct API key | 200 |

The first successful response was an empty list because the Kubernetes database is independent of the Compose one. Evidence: `evidence/q9-gateway.txt`.

**Why an API Gateway is useful:** it gives clients a single entry point and hides the internal services and their addresses. Shared concerns such as authentication, routing, rate limiting, TLS and logging are handled once instead of in every microservice, and services can be moved, split or scaled without changing the clients.
