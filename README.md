# llama-static

A test deployment of Ollama with Open WebUI and MongoDB, as plain Kubernetes manifests.

## What is here

| File | What it holds |
|------|---------------|
| `deploy/ollama-deployment.yaml` | The Deployment `ollama` (image `ollama/ollama`, port 11434), with its models on the claim `ollama-pvc` at `/root/.ollama` |
| `deploy/open-web-ui-deployment.yaml` | The Deployment `open-webui` (image `ghcr.io/open-webui/open-webui:main`, port 8080), pointed at `http://ollama:11434` and `mongodb://mongodb:27017`, with its data on the claim `open-webui-pvc` |
| `deploy/mongo-deployment.yaml` | The Deployment `mongodb` (image `mongo:4.4.6`, port 27017), with its data on the claim `mongo-pvc` |
| `deploy/services.yaml` | The Services `mongodb` (27017), `ollama` (a NodePort, 31434) and `open-webui-service` (8080) |
| `deploy/open-web-ui-service.yaml` | `open-webui-service` again, this time as a NodePort (30080 to the container's 8080) |
| `deploy/storage.yaml` | The three claims: `mongo-pvc` (5Gi) and `ollama-pvc` (50Gi) on the storage class `nfs-client`, and `open-webui-pvc` (1Gi) with no class named |

`open-webui-service` is defined in two files and the two definitions differ. The manifests name no namespace. The claims need a storage class called `nfs-client` on the cluster.

## How it was deployed

By Argo CD. The Application `llama` in the GitOps repository `cd-wodgenet` pointed at this repository's `deploy` folder and deployed it to the namespace `llm`.

## State

Dormant, as checked on 4th December 2026. The only Application that points here is in the archived folder of the old c1 cluster (`clusters-k8s/archive/c1/argo/posture/full-llm/` in `cd-wodgenet`), and no current cluster deploys it.
