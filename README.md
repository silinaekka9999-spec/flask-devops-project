# Flask DevOps Project

This project runs a small Flask API on Kubernetes. When code is pushed to GitHub, GitHub Actions builds a Docker image and ArgoCD deploys it to the local Minikube cluster.

## What the app does

The Flask app has three routes:

- `/` — welcome message
- `/health` — health status
- `/api/message` — a sample message

## How automatic deployment works

1. Push a change to the `main` branch.
2. GitHub Actions checks the Python code and builds the Docker image.
3. The image is pushed to Docker Hub with a `latest` tag and a tag containing the commit ID.
4. The workflow updates the image tag in `flask-chart/values.yaml`.
5. ArgoCD syncs the Helm chart and updates the app in Minikube.

## Project files

- `app.py` — Flask application
- `requirements.txt` — Python packages
- `Dockerfile` — instructions for building the image
- `.dockerignore` — files left out of the Docker build
- `.github/workflows/ci-cd.yml` — GitHub Actions workflow
- `flask-chart/` — Helm chart for the Flask app
- `k8s/` — Kubernetes deployment and service files
- `traefik-application.yaml` — ArgoCD setup for Traefik

The `.venv` folder is a local Python environment. It should stay out of Git and Docker images.

## Before you start

- Docker Desktop with its Linux engine running
- Minikube, `kubectl`, and Git
- ArgoCD installed in the Minikube cluster
- GitHub Actions secrets named `DOCKER_USERNAME` and `DOCKER_PASSWORD` in the repository. Use your Docker Hub username and access token.

## Start the app

Start Docker Desktop, then run this in the project terminal:

```powershell
minikube start
kubectl get applications -n argocd
kubectl get pods -n default
```

The `flask-gitops` application should be `Synced` and `Healthy`, and the Flask pods should be `Running`.

## Test the app through Traefik

In one terminal, start port forwarding and leave it running:

```powershell
kubectl port-forward -n traefik svc/traefik 8080:80
```

Open a second terminal and run:

```powershell
(Invoke-WebRequest -UseBasicParsing -Uri "http://127.0.0.1:8080/" -Headers @{ Host = "flask.local" }).StatusCode
```

A result of `200` means the request reached the Flask app through Traefik.

## Make a change

Edit the app, then commit and push your change to `main`. In GitHub, open the repository's **Actions** tab to see the workflow run. When it succeeds, ArgoCD will sync the updated Helm chart to Minikube.
