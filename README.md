# vprofile-k8s-gitops

GitOps repo for the vprofile app. ArgoCD watches this repo and syncs `deployment.yaml` to the Kubernetes cluster.

Nobody edits the image tag here by hand. After each build the CI pipeline (Jenkins or GitHub Actions) in [k8s-cicd-pipelines](https://github.com/amabdelhameed12/k8s-cicd-pipelines) updates the image tag and pushes, then ArgoCD picks up the change and rolls out the new version.

```mermaid
flowchart LR
    CI[Jenkins / GitHub Actions] -->|build + push image| H[Docker Hub]
    CI -->|update image tag| R[this repo]
    R -->|watch + auto sync| A[ArgoCD]
    A -->|rollout| K[Kubernetes]
    H -.->|pull image| K
```

## Files

| File | What it is |
|------|------------|
| `deployment.yaml` | the vprofile app deployment, the image tag here is updated by CI |
| `argocd/application.yaml` | the ArgoCD Application (same settings I used in the ArgoCD UI) |

`argocd/` is in a sub folder so ArgoCD doesn't try to sync it as part of the app (path is `.` and it doesn't recurse).

## How it works

1. I push code to k8s-cicd-pipelines
2. Jenkins (or GitHub Actions) builds the war, builds the docker image and pushes it to Docker Hub as `ahmed17793/vprofileapp:<build number>`
3. the pipeline clones this repo, changes the tag in `deployment.yaml` with sed and pushes with `[skip ci]`
4. ArgoCD sees the new commit and syncs, kubernetes does a rolling update

That's why the commit history has commits from `jenkins-bot` and `github-actions[bot]` like:

```
chore(ci): update image tag to 34 [skip ci]
chore(ci): update image tag to 3 via GitHub Actions [skip ci]
```

## Screenshots

ArgoCD app synced and healthy:

![argocd](screenshots/argocd-app-synced.jpg)

New version live after the sync. I change the version text in `welcome.jsp` with each release so I can see on the page that the new image really rolled out:

![app](screenshots/app-v3-deployed-by-argocd.jpg)

## Run it yourself

```bash
# install argocd
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# create the app
kubectl apply -n argocd -f argocd/application.yaml
```

Then change the image tag in `deployment.yaml`, push, and watch ArgoCD roll it out.
