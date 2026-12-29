Argo CD runs inside a Kubernetes cluster and keeps it matching a Git repo. To deploy, you commit a new image tag to that repo, and Argo CD applies it. This approach is called **GitOps**: Git holds what should be running, and nothing else changes the cluster.

Checked with Argo CD 3.6 and Helm 4.

## How a deploy works

```mermaid
flowchart LR
    subgraph ci [Orders pipeline]
        build[Build and test] --> push[Push image, tagged with the commit SHA]
        push --> edit[Commit the new tag]
    end
    push --> registry[(Image registry)]
    edit --> config[(Config repo)]
    subgraph cluster [Kubernetes cluster]
        argo[Argo CD] --> app[Orders pods]
    end
    argo -->|watches| config
    app -->|pull image| registry
```

The pipeline never connects to the cluster. Argo CD pulls the change, so CI needs no cluster credentials. It checks the repo about every 3 minutes, or straight away if the Git host sends it a webhook.

## The config repo
One repo holds the deployment settings of every app, separate from the application code:

```
deploy-config/
	bootstrap/root.yaml              loads everything in apps/
	apps/orders-staging.yaml         one Application per app and environment
	charts/web-app/                  Helm chart shared by the apps
	values/orders/common.yaml        the same in every environment
	values/orders/staging.yaml       image tag and settings for staging
	values/orders/production.yaml    image tag and settings for production
```

- **The image tag is in a values file, not in the `Application`.** A routine deploy changes one line of settings. It cannot change which chart, cluster or namespace is used.
- **Each environment has its own file, not its own branch.** You can compare staging and production side by side, and promoting a version means copying one tag.
- **The repo is separate from the code.** Otherwise each deploy commit would trigger the app's pipeline again.

`values/orders/staging.yaml`:
```yaml
replicas: 1
image:
  tag: v1.10.0 # written by the deploy job
```

## The Application
An `Application` is Argo CD's own Kubernetes resource. It says what to deploy, from where, and to which cluster and namespace.

`apps/orders-staging.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-staging
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/acme/deploy-config.git
    targetRevision: main
    path: charts/web-app
    helm:
      valueFiles:
        - ../../values/orders/common.yaml
        - ../../values/orders/staging.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: orders-staging
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

- **Later values files win**, so `staging.yaml` overrides `common.yaml`.
- **`prune`** deletes resources that you remove from Git. It is off by default.
- **`selfHeal`** undoes changes made directly in the cluster. It is off by default.

If the chart is in another repo or a chart registry, use `sources` (a list) in place of `source`, with one entry for the chart and one for this repo.

`bootstrap/root.yaml` is another `Application`, with `path: apps`. Apply it once with `kubectl apply -f bootstrap/root.yaml`. From then on, adding a file to `apps/` adds an app.

## The deploy job
The project's pipeline checks out the config repo and runs this script. `yq` edits YAML and keeps the comments.

`deploy.sh`:
```sh
#!/bin/sh
# Usage: deploy.sh values/orders/staging.yaml 3f9c2ab
set -eu
values_file=$1
export TAG=$2

for attempt in 1 2 3 4 5; do
  git fetch --quiet origin main
  git reset --quiet --hard origin/main
  yq -i '.image.tag = strenv(TAG)' "$values_file"
  if git diff --quiet; then
    echo "$values_file is already on $TAG"
    exit 0
  fi
  git commit --quiet -am "Deploy $TAG to $values_file"
  if git push --quiet origin HEAD:main; then
    exit 0
  fi
  sleep "$attempt"
done
echo "Could not push after 5 attempts" >&2
exit 1
```

```sh
sh deploy.sh values/orders/staging.yaml 3f9c2ab
```

Two projects that deploy at the same moment both push to `main`, and Git rejects the second. The loop starts again from the latest `main` and repeats the edit, so there is never a merge conflict to resolve.

For production, have the job open a pull request with the same edit. Merging it is the approval.

## Rolling back
Revert the commit in the config repo. Argo CD deploys the previous tag, and Git records who did it and when.

The rollback button in Argo CD does not work while automated sync is on. A rollback with `kubectl` is undone by `selfHeal`.

## Is it worth it?

| Situation                              | Use                                                              |
| -------------------------------------- | ---------------------------------------------------------------- |
| Several services, environments or clusters | Argo CD                                                      |
| One small app on one cluster           | `helm upgrade` from CI. There is less to run and maintain        |
| No Kubernetes                          | The section below                                                |

## Using the pattern with cloud providers
On a managed Kubernetes service (EKS, GKE or AKS), everything above works unchanged. EKS can also run Argo CD for you, as one of its EKS Capabilities.

Without Kubernetes, for example on ECS or Lambda, only half of it carries over:

| Part of the pattern                       | Carries over? | How                                                     |
| ----------------------------------------- | ------------- | ------------------------------------------------------- |
| A config repo with one file per environment | Yes         | The deploy job edits a tag in Terraform or CloudFormation settings |
| Pull request as approval, revert as rollback | Yes        | Same as above                                           |
| CI holds no cloud credentials             | Partly        | A pipeline on the config repo runs `terraform apply`, so that pipeline needs them. Use short-lived ones (OIDC). App pipelines need none |
| Manual changes are undone automatically   | No            | A scheduled `terraform plan` can report them, but someone has to act |

The missing half is the part that runs all the time and compares Git with reality. Two ways to get closer:

- **CloudFormation Git sync** updates a stack when its file changes in Git, so no pipeline is needed for AWS.
- **Crossplane, or ACK on AWS (AWS Controllers for Kubernetes),** represent cloud resources such as S3 buckets as Kubernetes resources, so Argo CD can manage them too. This makes sense if you already run Kubernetes, and is a lot to take on if you do not.

## Sharp edges
- **A green deploy job means the commit landed, not that the app works.** With a tag that does not exist, the job passes and the new pods never start. The old pods keep serving. Set up Argo CD Notifications to report failed rollouts.
- **Never reuse a tag such as `latest`.** The file does not change, so Argo CD sees nothing to deploy.
- **An older pipeline that finishes last puts the older tag back.** Limit each app and environment to one deploy job at a time, and cancel outdated ones.
- **Write access to the config repo is deploy access.** Require reviews on `apps/`, `charts/` and the production files.
- **Never commit secrets to it.** Commit a reference and let External Secrets fetch the value, or commit an encrypted value with Sealed Secrets.
- **Do not set `replicas` in Git if an autoscaler controls it.** With `selfHeal` on, the two keep overriding each other.
