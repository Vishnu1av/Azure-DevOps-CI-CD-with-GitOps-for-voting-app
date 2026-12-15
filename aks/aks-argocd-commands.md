# AKS and Argo CD commands

> Replace placeholders such as `<resource-group>`, `<aks-name>`, `<namespace>`, and `<git-repository-url>` before running commands. These are examples; review current Microsoft and Argo CD documentation for version-specific installation guidance.

## 1. Azure CLI login and AKS connection

```bash
az login
az account show
az account set --subscription "<subscription-id-or-name>"
az aks get-credentials --resource-group "<resource-group>" --name "<aks-name>" --overwrite-existing
kubectl get nodes
kubectl get namespaces
```

## 2. Create a namespace for the application

```bash
kubectl create namespace voting
```

## 3. Install Argo CD into the cluster

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

For a production environment, pin and review a specific Argo CD release instead of relying on the moving `stable` manifest.

## 4. Access the Argo CD API/UI locally

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080` in a browser. In another terminal, retrieve the initial admin password:

```bash
argocd admin initial-password -n argocd
```

Install the Argo CD CLI separately if you want to use the `argocd` commands below.

## 5. Register a private Git repository (only if required)

For a public repository, this step may not be needed. For a private repository, use a dedicated read-only deploy key or repository credential and store it securely; do not commit credentials.

```bash
argocd repo add <git-repository-url> --username <git-username> --password <token>
```

## 6. Create an Argo CD Application

This example watches the `kubernetes` folder on the `main` branch and deploys it into the `voting` namespace:

```bash
argocd app create voting-app \
  --repo <git-repository-url> \
  --path kubernetes \
  --revision main \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace voting \
  --sync-policy automated \
  --auto-prune \
  --self-heal
```

**Important:** The example above assumes the manifests are directly under `kubernetes/`. In this repository they are nested under `kubernetes/result`, `kubernetes/vote`, and `kubernetes/worker`. Use one Argo CD Application per microservice path, or create a parent Application/App-of-Apps structure. Example commands:

```bash
argocd app create vote \
  --repo <git-repository-url> \
  --path kubernetes/vote \
  --revision main \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace voting \
  --sync-policy automated --auto-prune --self-heal

argocd app create result \
  --repo <git-repository-url> \
  --path kubernetes/result \
  --revision main \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace voting \
  --sync-policy automated --auto-prune --self-heal

argocd app create worker \
  --repo <git-repository-url> \
  --path kubernetes/worker \
  --revision main \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace voting \
  --sync-policy automated --auto-prune --self-heal
```

## 7. Check applications and workloads

```bash
argocd app list
argocd app get vote
argocd app get result
argocd app get worker
kubectl get deployments -n voting
kubectl get services -n voting
kubectl get pods -n voting
```

## 8. ACR image pull access

Ensure AKS can pull images from your ACR. One common approach is attaching the registry to the AKS cluster:

```bash
az aks update --resource-group "<resource-group>" --name "<aks-name>" --attach-acr "<acr-name>"
```

The identity executing this command needs the required Azure permissions. Verify image pull permissions before troubleshooting application rollout.

## 9. Sync manually (if automated sync is not enabled)

```bash
argocd app sync vote
argocd app sync result
argocd app sync worker
```

## GitOps behavior reminder

Argo CD watches the Git repository and its Kubernetes manifests. It does not ordinarily watch ACR for new tags. The CI Update stage must commit the new image reference to Git; Argo CD then detects that commit and reconciles AKS to the desired state.
