# Voting Application – Azure DevOps CI/CD + GitOps

This repository contains pipeline templates and Kubernetes manifests for three microservices:

- `vote` – Python voting frontend
- `worker` – .NET background worker
- `result` – Node.js results frontend

## End-to-end flow

1. A developer pushes source code to Azure Repos.
2. The matching Azure Pipeline runs based on its path filter.
3. The Build stage builds a Docker image and publishes it as a pipeline artifact.
4. The Push stage loads that image and pushes it to Azure Container Registry (ACR).
5. The Update stage runs `scripts/update-image-tag.sh` to update the image tag in the matching Kubernetes Deployment manifest and commits the change to Git.
6. Argo CD monitors the Git repository/path containing the Kubernetes manifests. It detects the manifest commit and synchronizes the desired state to AKS.
7. AKS pulls the new image from ACR and rolls out the updated workload.

**GitOps clarification:** Argo CD normally watches Git (the Kubernetes manifests), not ACR. The Update stage changes the image tag in Git; Argo CD detects that Git change. AKS then pulls the referenced image from ACR.

## Repository layout

```text
voting-app-cicd-gitops/
├── azure-pipelines/
│   ├── result-pipeline.yml
│   ├── vote-pipeline.yml
│   └── worker-pipeline.yml
├── kubernetes/
│   ├── result/deployment.yaml
│   ├── result/service.yaml
│   ├── vote/deployment.yaml
│   ├── vote/service.yaml
│   └── worker/deployment.yaml
├── scripts/
│   └── update-image-tag.sh
├── aks/
│   └── aks-argocd-commands.md
├── docs/architecture/
│   └── README.md
├── README.md
└── .gitignore
```

## Before running the pipelines

Update the following placeholders in each pipeline YAML:

- `ACR_SERVICE_CONNECTION`: name of your Azure DevOps Docker Registry service connection for ACR.
- `ACR_LOGIN_SERVER`: your ACR login server, for example `myregistry.azurecr.io`.
- `AZURE_REPOS_BRANCH`: branch to update, normally `main`.
- `AGENT_POOL`: your self-hosted agent pool name.

The agent needs Docker Engine, Bash, Git, and permission to run Docker commands. The ACR service connection must have permission to push images.

The pipelines assume the source repository has these directories and Dockerfiles:

- `vote/Dockerfile`
- `worker/Dockerfile`
- `result/Dockerfile`

Change the paths and Dockerfile names if your application uses different names.

## Pipeline behavior

Each pipeline has three stages:

- **Build:** builds the image and publishes a `.tar` image artifact.
- **Push:** downloads the artifact, logs in to ACR through the service connection, loads and pushes the image.
- **Update:** runs the supplied tag-update script, then commits and pushes the changed Kubernetes manifest.

The `scripts/update-image-tag.sh` file is intentionally empty as requested. Add your implementation before expecting the Update stage to modify manifests. The pipeline passes the manifest path, full image reference, and image tag as positional arguments.

## Kubernetes notes

- The `vote` and `result` services are exposed as ClusterIP Services; add an Ingress or LoadBalancer separately if external access is required.
- The `worker` is a background processor and has a Deployment but no Service by default.
- Update container ports, environment variables, probes, resource requests/limits, ConfigMaps, and Secrets to match the actual application.
- Do not commit credentials, connection strings, Kubernetes Secrets containing real credentials, or PATs.

## Argo CD

Configure an Argo CD Application to watch this repository's `kubernetes/` directory (or the specific environment directory you choose). Argo CD syncs Git state to AKS. Keep the manifests in the Git repository Argo CD is configured to monitor.

See [`aks/aks-argocd-commands.md`](aks/aks-argocd-commands.md) for example commands.

## Architecture image

Put your workflow image at `docs/architecture/pipeline-flow.png` (or update the path in this README). `docs/architecture/README.md` is a placeholder note.
