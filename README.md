# MLOps Major Assignment - Olivetti Faces (DecisionTreeClassifier)

**Author:** Nalin Bhatt (g24ai1070)  
**Dataset:** Olivetti Faces (sklearn)  
**Model:** DecisionTreeClassifier — baseline face classification  
**Tools:** Python, scikit-learn, Flask, Docker, GitHub Actions, Kubernetes (optional)

---

## Project Overview

This project demonstrates a reproducible, automated MLOps pipeline:
1. Model training and testing run automatically on pushes to the `dev` branch (GitHub Actions).
2. Containerization and continuous delivery of an inference service (Flask) using Docker and GitHub Actions on `docker_cicd`.
3. The Docker image is pushed to Docker Hub (`nalin08/olivetti-app:latest`) with digest for traceability.
4. Optional Kubernetes manifests included for scaling and deployment.

---

## Branching Strategy

- `main` → stable documentation (no direct changes)
- `dev` → model development, training, and CI
- `docker_cicd` → containerization, docker build/push workflow

---

## How to Reproduce

1. Clone the repo: `git clone https://github.com/g24ai1070/g24ai1070-mlops-major-final.git`
2. For dev CI: push to `dev` to run training & test pipeline.
3. For Docker CI: push to `docker_cicd` to build the Docker image and push to Docker Hub (requires repository secrets).

---

## Docker Hub

Image: `nalin08/olivetti-app:latest`  
Docker Hub: https://hub.docker.com/r/nalin08/olivetti-app

---

## Notes

- DecisionTreeClassifier is a baseline; for production, consider CNNs or feature extraction and advanced validation.
- The repository includes `k8s/` manifests for optional deployment on a Kubernetes cluster.

