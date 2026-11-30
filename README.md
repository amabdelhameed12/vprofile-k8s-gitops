# vprofile-k8s-gitops

GitOps repo for the vprofile app. ArgoCD watches this repo and syncs `deployment.yaml` to the Kubernetes cluster.

Nobody edits the image tag here by hand. After each build the CI pipeline (Jenkins or GitHub Actions) in [vprofile-project](https://github.com/amabdelhameed12/vprofile-project) updates the image tag and pushes, then ArgoCD picks up the change and rolls out the new version.

```mermaid
flowchart LR
    CI[Jenkins / GitHub Actions] -->|update image tag| R[this repo]
    R -->|watch + auto sync| A[ArgoCD]
    A --> K[Kubernetes]
```

That's why the commit history has commits from `jenkins-bot` and `github-actions[bot]` like:

```
chore(ci): update image tag to 34 [skip ci]
chore(ci): update image tag to 3 via GitHub Actions [skip ci]
```

Image: `ahmed17793/vprofileapp` on Docker Hub.
