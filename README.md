# K8S-POC

A small proof-of-concept that deploys a Node.js web application backed by MongoDB on a local Kubernetes cluster (minikube).

## Architecture

- **webapp** — Node.js demo app (`nanajanashia/k8s-demo-app:v1.0`) exposed via a `NodePort` Service on port `30001` (container port `3000`).
- **mongo** — MongoDB 4.4.6 exposed internally via a `ClusterIP` Service on port `8080` → `27017`.
- **mongo-config** — `ConfigMap` holding the internal MongoDB service URL.
- **mongo-secret** — `Secret` holding MongoDB credentials (values are **not** committed; see below).

## Files

| File | Purpose |
| --- | --- |
| `mongo-secret.yml` | Secret with MongoDB `username` / `password` (placeholders — you must fill in) |
| `mango-config.yml` | ConfigMap with `mongo-url` |
| `mongo.yml` | MongoDB Deployment + Service |
| `webapp.yml` | Web app Deployment + NodePort Service |

## Prerequisites

- [Docker](https://www.docker.com/)
- [minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Setup

### 1. Start minikube

```bash
minikube start
```

### 2. Provide MongoDB credentials

`mongo-secret.yml` ships with placeholder values. Generate base64-encoded credentials and paste them in:

```bash
echo -n 'your-username' | base64
echo -n 'your-password' | base64
```

Replace `<BASE64_ENCODED_USERNAME>` and `<BASE64_ENCODED_PASSWORD>` in `mongo-secret.yml` with the output.

### 3. Apply the manifests (order matters)

```bash
kubectl apply -f mongo-secret.yml
kubectl apply -f mango-config.yml
kubectl apply -f mongo.yml
kubectl apply -f webapp.yml
```

### 4. Verify

```bash
kubectl get pods
kubectl get svc
```

All pods should reach `Running` / `1/1 READY`.

### 5. Open the app

On macOS with the Docker driver, the easiest reliable option is `kubectl port-forward`:

```bash
kubectl port-forward svc/webapp-service 3000:3000
```

Then open http://localhost:3000 in your browser.

Alternatively:

```bash
minikube service webapp-service
```

(This tunnels the NodePort to a random `127.0.0.1` port and must be kept running.)

## Cleanup

```bash
kubectl delete -f webapp.yml -f mongo.yml -f mango-config.yml -f mongo-secret.yml
minikube stop
```

## Notes

- Do **not** commit real credentials. `mongo-secret.yml` in this repo only contains placeholders.
- The webapp container reads `USERNAME`, `PASSWORD` (from the Secret) and `MONGO_URL` (from the ConfigMap).
