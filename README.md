# kubernetes-demo

A simple web server written in Go, containerized with Docker, and orchestrated using Kubernetes.

## 📂 Project Structure

```text
.
├── k8s/
│   ├── deployment.yaml   # Deployment config (replicas, probes, resources)
│   └── service.yaml      # LoadBalancer Service definition
├── main.go               # Go application source code
├── Dockerfile            # Multi-stage Docker build
├── go.mod                # Go module definition
└── README.md             # Documentation
```

## 🛠 Prerequisites

- [Minikube](https://minikube.sigs.k8s.io/docs/start/) (or any K8s cluster)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- *(Note: You do not need Go or Docker installed to run this demo, as the image is pulled from Docker Hub.)*

## ⚡ Quick Start

Follow these steps to deploy the application.

### 1. Start the Cluster
```bash
minikube start
```

### 2. Deploy to Kubernetes
The deployment manifest is configured to pull the pre-built image from Docker Hub automatically.

```bash
kubectl apply -f k8s/
```

### 3. Verify the Deployment
Check that the pods are running and ready.

```bash
kubectl get pods
```

### 4. Access the Application
Since Minikube runs in a virtual environment, use the following command to open the service in your browser automatically:

```bash
minikube service k8s-demo-app-service
```