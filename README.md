# Flask API with a full DevOps pipeline

[![CI/CD Pipeline](https://github.com/naveen-shams/flask-k8s-pipeline/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/naveen-shams/flask-k8s-pipeline/actions/workflows/ci-cd.yml)

A small to-do API, and everything around it: tests, a container image, Kubernetes, AWS servers, and monitoring with alerts. The app is simple on purpose. The pipeline is the point.

```mermaid
flowchart LR
    push["Push to main"] --> tests["Run the tests"]
    push --> checks["Check Terraform<br/>and alert rules"]
    tests --> image["Build and publish<br/>the image"]
    checks --> image
    image -. "started by hand" .-> k8s["Deploy to<br/>Kubernetes"]
```

## Run it on your PC

You need Docker.

```bash
git clone https://github.com/naveen-shams/flask-k8s-pipeline.git
cd flask-k8s-pipeline
docker compose up --build
```

| | |
|---|---|
| App | <http://localhost:5000> |
| Prometheus | <http://localhost:9090> |
| Grafana | <http://localhost:3000> (`admin` / `admin`, for this local setup only) |

To run the tests:

```bash
pip install -r requirements-dev.txt
pytest -v
```

## What is inside

| Folder | |
|---|---|
| `app/` | Flask API with a `/health` and a `/metrics` page |
| `tests/` | Tests for every API call |
| `k8s/` | Two copies of the app, health checks, and scaling up to six copies at 60% CPU |
| `terraform/` | AWS network and a server that sets up Docker and Minikube |
| `monitoring/` | Prometheus alerts for errors, slow answers and downtime, and a Grafana dashboard |
| `.github/workflows/` | The pipeline |

## API

| Method | Path | |
|---|---|---|
| GET | `/api/todos` | List all |
| POST | `/api/todos` | Add one: `{"title": "Learn Kubernetes"}` |
| GET | `/api/todos/<id>` | Show one |
| PUT | `/api/todos/<id>` | Change `title` or `done` |
| DELETE | `/api/todos/<id>` | Delete one |

## Put it on a server

**This costs money.** Run `terraform destroy` when you are done.

1. Create an S3 bucket for the Terraform state, and put its name in `terraform/main.tf`.
2. Create the server:
   ```bash
   cd terraform
   terraform init
   terraform apply -var="ssh_allowed_cidr=YOUR.IP.ADDRESS/32"
   ```
3. On the server, deploy the app:
   ```bash
   sed -i 's/IMAGE_TAG/latest/' k8s/deployment.yml
   kubectl apply -f k8s/namespace.yml -f k8s/deployment.yml -f k8s/service.yml -f k8s/ingress.yml
   ```

The **deploy** job in GitHub Actions is for an existing EKS cluster named `devops-todo-cluster`. It runs only when you start it by hand, and it needs the secrets `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. This project does not create that cluster.

## Limits

- The to-dos are kept in memory. They are gone after a restart, and each copy of the app has its own list. A real app needs a database.
- The checks validate the Terraform code. They do not create anything on AWS.

## Licence

[MIT](LICENSE)
