<p align="center">
  <img src="images/07-cicd-banner.png" alt="Module 07: CI/CD Pipelines and GitOps" width="100%">
</p>

# Module 07 · CI/CD Pipelines & GitOps

> *"Ship tested, packaged releases automatically."*

| | |
|---|---|
| **Week** | 4 |
| **Track** | CI/CD in both tracks, ArgoCD in Enterprise |
| **Tools** | GitHub Actions, Docker, Gitleaks, Trivy, Amazon ECR, Amazon EKS, kubectl, ArgoCD |
| **Project** | #07 CI/CD & GitOps Pipeline |
| **Interview prep** | 15 interview questions: CI/CD and GitOps (below) |

Until now you built images and ran `kubectl` by hand. In a real team, **nobody deploys by hand**: every `git push` starts a pipeline that checks the code, builds and scans the image, pushes it to a registry, and rolls it out to Kubernetes. Part 1 builds that pipeline with GitHub Actions, deploying to the EKS cluster from Module 05. Part 2 takes the next step: **GitOps**, where ArgoCD deploys from Git on its own.

### This module has two parts

| Part | Topic | Track | Status |
|---|---|---|---|
| [Part 1](#part-1--cicd-with-github-actions) | CI/CD with GitHub Actions: build, scan, push to ECR, deploy to EKS | Both tracks | ✅ Ready |
| [Part 2](#part-2--gitops-with-argocd--enterprise) | GitOps with ArgoCD: App-of-Apps, self-heal, rollback with Git | ★ Enterprise | ✅ Ready |

---

## Part 1 · CI/CD with GitHub Actions

### ▶️ Watch the recording

Watch the full CI/CD session first. Keep your GitHub repo, the **Actions** tab and a terminal open next to the video.

[![Watch the CI/CD recording](images/07-recording-cover-github-actions.png)](https://us06web.zoom.us/rec/share/RaCTwhbU1AsoBUkppNtJTJHIQSZuLS3PevlmShzNHT7TUOQr68sNrbC-ogW7rqIj.NLxc1LZ80b6szM6g)

▶️ **[Watch the CI/CD recording on Zoom](https://us06web.zoom.us/rec/share/RaCTwhbU1AsoBUkppNtJTJHIQSZuLS3PevlmShzNHT7TUOQr68sNrbC-ogW7rqIj.NLxc1LZ80b6szM6g)**

🔑 **Passcode:** `1.kg.gZm`

### 📂 Source code used in the video

All the files used in the recording are in this repo: **[github.com/jadeja-rajpal/Zidd3-cd-cd](https://github.com/jadeja-rajpal/Zidd3-cd-cd)**

It has the app, its `Dockerfile`, the Kubernetes manifest, and the GitHub Actions workflow in `.github/workflows/`.
```bash
git clone https://github.com/jadeja-rajpal/Zidd3-cd-cd.git
cd Zidd3-cd-cd
```

### What you will learn

Tick these off as you go.

- [ ] **CI vs CD:** continuous integration, continuous delivery and continuous deployment
- [ ] **GitHub Actions basics:** a workflow file, triggers (`on: push`), jobs, steps, runners, and ready-made actions from the Marketplace
- [ ] **Secrets and variables:** keeping AWS keys in **GitHub Secrets**, and settings in `env:`
- [ ] **Gitleaks:** stopping passwords and keys from being committed to Git
- [ ] **Building the image in the pipeline**, tagged with the **commit SHA**
- [ ] **Trivy:** scanning the image for known vulnerabilities (CRITICAL and HIGH)
- [ ] **Amazon ECR:** creating a repository, logging in and pushing images
- [ ] **The CD job:** `needs: ci`, connecting to EKS with `aws eks update-kubeconfig`, and giving the pipeline access to the cluster
- [ ] **Deploying to Kubernetes:** the first `kubectl apply`, then `kubectl set image` and `kubectl rollout status` on every push
- [ ] **Watching and fixing a pipeline:** reading the logs in the Actions tab, and rolling back with `kubectl rollout undo`

**Key concepts at a glance:** GitHub Actions · Workflows · Jobs · Secrets · Docker · Trivy · Gitleaks · Amazon ECR · Amazon EKS · Rollouts

---

### 🖼️ Visual cheat sheet

![CI/CD with GitHub Actions to Amazon EKS](images/07-pipeline.png)

---

### 🛠️ Hands-on task

#### Task 1 · Your own pipeline: every push deploys to EKS

**The goal:** build the pipeline from the recording in **your own** GitHub repo, so a `git push` to `main` ends with the new version running on your EKS cluster, with nothing done by hand.

> 💸 You need an EKS cluster ([Module 05](../05-eks-microservices/README.md)), which costs money while it runs. Prepare everything first, create the cluster, do the task in one sitting, then clean up.

**Requirements**
1. **Your repo:** copy the app, `Dockerfile`, `application.yaml` and `.github/workflows/CI-CD.yml` from the [source code repo](https://github.com/jadeja-rajpal/Zidd3-cd-cd) into a new repo of your own.
2. **ECR:** create a repository for the image, in the same region as your cluster.
3. **A pipeline identity:** create an IAM user (for example `github-actions`) that can push to ECR and describe your EKS cluster. Give it access **inside** the cluster with an **EKS access entry**.
4. **GitHub Secrets:** add `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` for that user. Never put them in the code.
5. **Your values:** change the `env:` block in the workflow (region, ECR repository, cluster name, registry) and the image in `application.yaml` to **your** account.
6. **First deploy by hand:** `kubectl apply -f application.yaml` once, so the Deployment and the LoadBalancer Service exist.
7. **Push a change:** edit the app (for example the page title), commit and push to `main`.
8. Both jobs go **green** in the Actions tab, and the new version is live on the load balancer URL.

<details>
<summary>💡 Hints (try first, then open)</summary>

ECR repository:
```bash
aws ecr create-repository --repository-name cicd-first --region <region>
```

Let the pipeline's IAM user into the cluster (an admin policy is fine for learning; in a company, limit it to one namespace):
```bash
aws eks create-access-entry --cluster-name <cluster> --region <region> \
  --principal-arn arn:aws:iam::<account-id>:user/github-actions

aws eks associate-access-policy --cluster-name <cluster> --region <region> \
  --principal-arn arn:aws:iam::<account-id>:user/github-actions \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster
```

The IAM user also needs AWS permissions: the managed policy `AmazonEC2ContainerRegistryPowerUser` (push to ECR), plus `eks:DescribeCluster` for `update-kubeconfig`.

The workflow's shape:
```yaml
# ZiDD 4.0 · DevOps Jadeja (@devops_jadeja) · github.com/jadeja-rajpal
on:
  push:
    branches: [main]

jobs:
  ci:            # checkout → AWS login → ECR login → docker build → Trivy → docker push
    runs-on: ubuntu-latest
  cd:
    needs: ci    # runs only if ci passed
    runs-on: ubuntu-latest
    # AWS login → aws eks update-kubeconfig → kubectl set image → kubectl rollout status
```
Inside a step, `${GITHUB_SHA::7}` is the short commit ID: use it as the image tag.

GitHub: repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
</details>

**Check your work**

| Test | Command / where | Expected |
|---|---|---|
| Pipeline ran | GitHub → **Actions** | the run for your commit, with **Continuous Integration** and **Continuous Deployment** both ✅ |
| Image in ECR | `aws ecr list-images --repository-name cicd-first` | a tag equal to your short commit SHA |
| Scan ran | the Trivy step's log | a table of vulnerabilities (or none) |
| Cluster updated | `kubectl get deploy cicd-first -o jsonpath='{..image}'` | `…/cicd-first:<your-commit-sha>` ✅ |
| Rollout done | `kubectl rollout history deploy/cicd-first` | a new revision for each push |
| App updated | `kubectl get svc cicd-first` → open the `EXTERNAL-IP` URL | your change is live ✅ |

**Think about it:**
1. Push a commit that breaks the app so its Pods crash. What does the CD job do, and how do you get the old version back?
2. Your AWS keys are long-lived secrets in GitHub. What would be safer? (Hint: OIDC.)

**Bonus:**
- Make the Trivy step **fail the pipeline** on CRITICAL vulnerabilities (`exit-code: '1'`).
- Add a **Gitleaks** step, commit a fake key in a test file, and watch the pipeline stop.
- Add `environment: production` to the CD job, with a **required reviewer**, so deploys wait for an approval.

**Clean up:**
```bash
kubectl delete -f application.yaml                                     # removes the load balancer
aws ecr delete-repository --repository-name cicd-first --force --region <region>
```
Deactivate the `github-actions` access key, then delete the EKS cluster.

---

## Part 2 · GitOps with ArgoCD (★ Enterprise)

In Part 1 the pipeline **pushes** changes into the cluster with `kubectl`, so GitHub needs keys to your cluster. In GitOps, **ArgoCD** runs **inside** the cluster and **pulls** the desired state from Git. Git becomes the single source of truth: a manual change is reverted, and a rollback is a `git revert`.

### ▶️ Watch the recording

[![Watch the GitOps recording](images/07-recording-cover-gitops.png)](https://us06web.zoom.us/rec/share/-L70tpTZ7qVWlBNW5QJ5p_U9pY5fCHcrObm3GjLSJvlSQRBX6f6yflYlluAsCzPU.hO18SgDyPgoWr8EV)

▶️ **[Watch the GitOps recording on Zoom](https://us06web.zoom.us/rec/share/-L70tpTZ7qVWlBNW5QJ5p_U9pY5fCHcrObm3GjLSJvlSQRBX6f6yflYlluAsCzPU.hO18SgDyPgoWr8EV)**

🔑 **Passcode:** `8.1vy@jS`

### 📂 Source code used in the video

All the files used in the recording are in this repo: **[github.com/jadeja-rajpal/gitops-repo](https://github.com/jadeja-rajpal/gitops-repo)**

Its README is the full step-by-step guide from the recording.
```bash
git clone https://github.com/jadeja-rajpal/gitops-repo.git
cd gitops-repo
```

### What you will learn

- [ ] **What GitOps is:** Git as the single source of truth, and **pull** (ArgoCD) vs **push** (a CI pipeline running `kubectl`)
- [ ] **Installing ArgoCD on EKS:** why `kubectl apply --server-side` is needed
- [ ] **Opening ArgoCD:** port-forward to the UI, the initial admin password, and the `argocd` CLI
- [ ] **A smoke test:** deploying the official guestbook example
- [ ] **Reading an Application file:** source (repo, path, revision), destination (cluster, namespace) and sync policy
- [ ] **Connecting a private repo safely:** a read-only SSH **deploy key**, just for ArgoCD
- [ ] **Deploying your own Helm chart:** first through the UI, then by committing a change
- [ ] **Auto-sync, self-heal and prune:** manual changes are reverted, and deleted files are deleted from the cluster
- [ ] **Rollback the GitOps way:** `git revert`, and why `kubectl rollout undo` gets overridden
- [ ] **App-of-Apps:** one `root` Application that manages all the others, so a new service ships with a single commit and zero `kubectl`

### 🖼️ Part 2 · Visual cheat sheet

![GitOps with ArgoCD and App-of-Apps](images/07-gitops-app-of-apps.png)

### 🛠️ Part 2 · Hands-on task

#### Task 2 · App-of-Apps: deploy with a commit, not with kubectl

**The goal:** install ArgoCD on EKS, let it manage your apps from **your own Git repo**, and ship a brand-new service by **only** pushing a file.

> 💸 This runs on an EKS cluster ([Module 05](../05-eks-microservices/README.md)). ArgoCD runs about 7 Pods, so use **`t3.medium`** nodes or bigger. **Delete the cluster when you're done.**

**Requirements**
1. **Your repo:** copy the `argocd/` and `charts/` folders from [gitops-repo](https://github.com/jadeja-rajpal/gitops-repo) into a new **private** repo of your own. Change every `repoURL` to **your** repo.
2. **Install ArgoCD** in namespace `argocd`, open the UI, and log in as `admin`.
3. **Smoke test:** deploy the guestbook example. Scale it by hand and watch ArgoCD put it back (**self-heal**). Then delete it.
4. **Deploy key:** create a new SSH key just for ArgoCD, add it to your repo as a **read-only** deploy key, and connect the repo in ArgoCD.
5. **App-of-Apps:** push your repo, then `kubectl apply` **only** `argocd/root.yaml`. `root` creates `myapp` and `payments` for you, in namespace `demo`.
6. **Deploy by commit:** change the image tag in `charts/myapp/values.yaml`, commit and push. ArgoCD rolls it out.
7. **Add a service with zero kubectl:** add the `user` Application file to `argocd/apps/`, push, and watch it appear.
8. **Roll back:** `git revert` your tag change, push, and watch the old version come back.

<details>
<summary>💡 Hints (try first, then open)</summary>

Install and log in (the full commands are in the repo's README):
```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get pods -w

kubectl port-forward svc/argocd-server -n argocd 8080:443          # https://localhost:8080
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

A deploy key, just for ArgoCD:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/argocd_gitops_deploy -C "argocd-deploy-key" -N ""
cat ~/.ssh/argocd_gitops_deploy.pub     # GitHub repo → Settings → Deploy keys (leave "Allow write access" off)
```
Then in ArgoCD: **Settings → Repositories → Connect repo** → via SSH → paste the **private** key.

App-of-Apps (push **first**, then apply root):
```bash
git push
kubectl apply -f argocd/root.yaml
argocd app list            # or watch the UI
```
- `syncPolicy.automated` with `prune: true` and `selfHeal: true` is what makes Git "the boss".
- ArgoCD checks Git about every 3 minutes. Click **Refresh** in the UI to check now.
</details>

**Check your work**

| Test | Command / where | Expected |
|---|---|---|
| ArgoCD is running | `kubectl -n argocd get pods` | all `Running` |
| Self-heal works | `kubectl scale deploy guestbook-ui -n guestbook --replicas=3` | back to 1 within moments ✅ |
| Repo connected | ArgoCD → **Settings → Repositories** | your repo, status **Successful** |
| App-of-Apps | `argocd app list` (or the UI) | `root`, `myapp`, `payments`: **Synced** and **Healthy** |
| Deploy by commit | `kubectl get deploy myapp -n demo -o jsonpath='{..image}'` | the new tag you pushed ✅ |
| Zero-kubectl service | after pushing `argocd/apps/user.yaml` | a `user` app appears and its Pods start in `demo` ✅ |
| Drift is fixed | `kubectl scale deploy myapp -n demo --replicas=5` | ArgoCD puts it back to what Git says |
| Git rollback | `git revert HEAD && git push` | the old image tag is running again ✅ |

**Think about it:**
1. You ran `kubectl rollout undo` instead of `git revert`. What does ArgoCD do, and why?
2. Why is a read-only **deploy key** safer than your personal SSH key?

**Clean up:** delete `root` (with `prune` on, its child apps and their resources go too), uninstall ArgoCD (`kubectl delete namespace argocd`), remove the deploy key from GitHub, then delete the cluster.

---

## 📦 Project #07 · CI/CD & GitOps Pipeline

> **Part A (both tracks):** GitHub Actions builds, tests and pushes container images. **Part B (Enterprise only):** ArgoCD automatically deploys from Git to EKS with App-of-Apps.

Task 1 is Part A of the project, and Task 2 is Part B. To join them: let the GitHub Actions pipeline **update the image tag in your GitOps repo** instead of running `kubectl`, and ArgoCD does the deploy.

---

## 🎤 Interview questions

Answer each one **out loud** before you open the hint. Interviewers want to hear how you think and which commands you reach for.

### Part 1 · CI/CD with GitHub Actions

### Q1. What is the difference between CI, continuous delivery and continuous deployment?
<details>
<summary>What a good answer covers</summary>

- **Continuous Integration (CI):** every push is automatically **built and tested** (and in DevOps, scanned), so problems are found within minutes, not at release time.
- **Continuous Delivery:** every change that passes CI is **ready to release**: the artifact (image) is built and stored, and deploying is one click or one approval.
- **Continuous Deployment:** every change that passes goes to **production automatically**, with no human step.
- The pipeline in this module is continuous deployment. Adding an approval on the production environment turns it into continuous delivery.
</details>

### Q2. Explain the parts of a GitHub Actions workflow.
<details>
<summary>What a good answer covers</summary>

- **Workflow:** a YAML file in `.github/workflows/`.
- **Trigger (`on:`):** `push`, `pull_request`, `schedule` (cron), `workflow_dispatch` (a manual button), and more.
- **Jobs:** run **in parallel** by default, each on a fresh **runner** (a VM such as `ubuntu-latest`, or a self-hosted one). `needs:` makes one job wait for another.
- **Steps:** run in order inside a job: either `run:` (shell commands) or `uses:` (a ready-made **action**, like `actions/checkout@v4`).
- **`env:`, `secrets`, `vars`:** settings, and encrypted values that are hidden in the logs.
- Jobs don't share files: use **artifacts**, or a registry like ECR, to pass results between them.
</details>

### Q3. How should a pipeline get AWS credentials?
<details>
<summary>What a good answer covers</summary>

- The simple way (used in the recording): an IAM user's access keys stored as **GitHub Secrets**. It works, but they are **long-lived** keys: if they leak, they work until someone rotates them.
- The better way: **OIDC**. GitHub Actions gets a short-lived token, and AWS lets it **assume an IAM role** (`aws-actions/configure-aws-credentials` with `role-to-assume`). There are no stored keys, and the role can be limited to one repo and one branch.
- Either way: **least privilege**. The pipeline gets push access to one ECR repository and deploy access to one namespace, not admin.
</details>

### Q4. Why tag images with the commit SHA instead of `latest`?
<details>
<summary>What a good answer covers</summary>

- `latest` **changes meaning** every build. You can't tell which code is running, and Kubernetes may not even pull a new image if the tag name didn't change.
- A commit SHA tag is **unique and traceable**: from a running Pod you can find the exact commit, the pipeline run and the scan result.
- **Rollback** is simple: deploy the previous SHA, or `kubectl rollout undo`.
- Many teams also add a **semantic version** tag (`v1.4.2`) for releases. Enabling **tag immutability** in ECR stops anyone from overwriting a tag.
</details>

### Q5. What do Gitleaks and Trivy do, and why run them in the pipeline?
<details>
<summary>What a good answer covers</summary>

- **Gitleaks** scans the code and Git history for **secrets**: AWS keys, tokens, passwords. A leaked key in a public repo can be abused within minutes.
- **Trivy** scans the **image** (OS packages and app libraries) for **known vulnerabilities (CVEs)**. It can also scan IaC and Kubernetes YAML.
- Running them on every push is **shift-left security**: problems are found before they reach production, when they're cheap to fix.
- Decide the policy: `exit-code: 1` on CRITICAL **fails** the build. `ignore-unfixed` skips CVEs that have no fix yet.
</details>

### Q6. How does the CD job get access to the EKS cluster?
<details>
<summary>What a good answer covers</summary>

1. The job logs in to **AWS** with the pipeline's credentials.
2. `aws eks update-kubeconfig` writes a kubeconfig that gets a token from that AWS identity.
3. The cluster maps the identity to Kubernetes permissions through an **access entry** (or the older `aws-auth` ConfigMap).
- So two things must be set up: the **IAM** permission (`eks:DescribeCluster`), and the **access entry** in the cluster.
- If either is missing: `error: You must be logged in to the server (Unauthorized)`.
</details>

### Q7. `kubectl set image` vs `kubectl apply` vs GitOps: what's the difference?
<details>
<summary>What a good answer covers</summary>

- **`kubectl set image`** (the recording): changes only the image of an existing Deployment. Simple, but the YAML in Git no longer matches what's running.
- **`kubectl apply -f`** (or `helm upgrade`) in the pipeline: deploys the full manifests from Git, so config changes go out too.
- Both are **push-based**: the pipeline needs credentials to the cluster.
- **GitOps** (ArgoCD, Flux) is **pull-based**: a controller in the cluster watches Git and syncs itself. Git is the single source of truth, drift is fixed automatically, and the pipeline only updates Git (Part 2).
</details>

### Q8. A deployment from the pipeline broke production. How do you roll back?
<details>
<summary>What a good answer covers</summary>

- Fastest: `kubectl rollout undo deployment/<name>` (or `--to-revision=N`). Kubernetes keeps the old ReplicaSets.
- With Helm: `helm rollback <release> <revision>`.
- The Git way: **revert the commit** and push. The pipeline deploys the previous version, and Git history shows what happened.
- With GitOps: revert in Git, and ArgoCD syncs it back.
- Prevention: **readiness probes** (a bad version never gets traffic), `kubectl rollout status` with a timeout so the pipeline fails loudly, and approvals or canary releases for production.
</details>

### Q9. How do you make a slow pipeline faster?
<details>
<summary>What a good answer covers</summary>

- **Cache** dependencies (`actions/cache`, or `cache:` in `setup-node`) and **Docker layers** (Buildx with a GitHub Actions or registry cache).
- A good **Dockerfile order** (Module 02): copy `package.json` and install **before** copying the code.
- Run independent jobs **in parallel** (tests, linting, scans), and use a **matrix** for several versions.
- Skip work that isn't needed: `paths:` filters, so a README change doesn't rebuild the app.
- Use bigger or self-hosted runners for heavy builds.
</details>

### Q10. How do you add an approval step before deploying to production?
<details>
<summary>What a good answer covers</summary>

- Create a GitHub **environment** called `production` (repo **Settings → Environments**) with **required reviewers**.
- Add `environment: production` to the deploy job. The run **waits** until a reviewer approves.
- Environments can also have their **own secrets** (prod credentials only available to prod jobs), and branch rules (only `main` can deploy to prod).
- A typical flow: auto-deploy to **dev/staging** on every push, then approve to deploy the **same image** to production.
</details>

### Part 2 · GitOps and ArgoCD

### Q11. What is GitOps, and how is it different from a CI pipeline running `kubectl`?
<details>
<summary>What a good answer covers</summary>

- **GitOps:** the desired state of the cluster is **declared in Git**, and an agent **inside** the cluster (ArgoCD, Flux) continuously **pulls** it and makes the cluster match.
- **Push-based CD:** the pipeline runs `kubectl apply` or `helm upgrade` from outside, so it needs **cluster credentials**, and nothing notices if someone changes the cluster by hand afterwards.
- GitOps gives you: no cluster credentials in CI, constant **drift detection and correction**, rollback with `git revert`, and a full **audit trail** in Git history.
- In practice they work together: **CI** builds and pushes the image and updates the tag in Git, and **ArgoCD** deploys it.
</details>

### Q12. Explain an ArgoCD Application: what do `prune` and `selfHeal` do?
<details>
<summary>What a good answer covers</summary>

- An **Application** is a CRD that says: take **this path** in **this repo** at **this revision** (`source`), and deploy it to **this cluster and namespace** (`destination`). The source can be plain YAML, Helm or Kustomize.
- **Sync status:** `Synced` or `OutOfSync` (does the cluster match Git?). **Health:** `Healthy`, `Progressing` or `Degraded` (is it working?).
- `automated`: sync on its own when Git changes, instead of waiting for a click.
- `prune: true`: a resource **deleted from Git** is deleted from the cluster.
- `selfHeal: true`: a resource **changed by hand** in the cluster is put back to match Git.
- `syncOptions: CreateNamespace=true`: creates the destination namespace if it's missing.
</details>

### Q13. What is the App-of-Apps pattern, and why use it?
<details>
<summary>What a good answer covers</summary>

- One **root** Application points to a folder of **other Application files** (`argocd/apps/`). ArgoCD creates and manages each of them.
- You `kubectl apply` **only the root**, once. After that, adding a service is **one new file in Git**, and removing one is deleting the file (with prune).
- Every app keeps its **own lifecycle**: it syncs, shows its health and rolls back on its own.
- **ApplicationSet** goes further: it **generates** Applications from a template (one per folder, per cluster or per environment).
</details>

### Q14. How do you roll back with ArgoCD, and why doesn't `kubectl rollout undo` work?
<details>
<summary>What a good answer covers</summary>

- The GitOps way: **`git revert`** the bad commit and push. ArgoCD syncs the previous state, and Git history shows who rolled back and why.
- `kubectl rollout undo` changes the cluster but **not Git**. With `selfHeal`, ArgoCD sees the difference and puts the "bad" version straight back.
- ArgoCD also has a **History and Rollback** button, but with auto-sync on, it's turned off: Git stays the only source of truth.
</details>

### Q15. How does ArgoCD get access to a private Git repo, and how do you handle secrets?
<details>
<summary>What a good answer covers</summary>

- Use a **deploy key**: an SSH key added to **one** repo, **read-only**. If the cluster were compromised, the attacker could only read that one repo. A personal key would open all your repos.
- Or use HTTPS with a token, or a GitHub App, stored by ArgoCD as a Kubernetes Secret.
- **Never put plain Kubernetes Secrets in Git.** Use **Sealed Secrets** (encrypted in Git, decrypted in the cluster), **External Secrets Operator** (pulls from AWS Secrets Manager), or **SOPS**.
- Also: change or delete the initial admin password, set up SSO, and use ArgoCD **Projects** to limit which repos and namespaces each team can deploy to.
</details>

---

## 🧰 Command cheat sheet

| Topic | Commands to know |
|---|---|
| ECR | `aws ecr create-repository --repository-name <r>`, `aws ecr get-login-password \| docker login --username AWS --password-stdin <registry>`, `aws ecr list-images --repository-name <r>` |
| Image | `docker build -t <registry>/<r>:<sha> .`, `docker push <registry>/<r>:<sha>`, `git rev-parse --short HEAD` |
| EKS access | `aws eks create-access-entry …`, `aws eks associate-access-policy …`, `aws eks update-kubeconfig --name <c> --region <r>` |
| Deploy | `kubectl apply -f application.yaml`, `kubectl set image deployment/<d> <container>=<image>` |
| Rollout | `kubectl rollout status deploy/<d> --timeout=5m`, `kubectl rollout history deploy/<d>`, `kubectl rollout undo deploy/<d>` |
| Scans | `trivy image <image>`, `gitleaks detect --source .` |
| Actions | `${{ secrets.NAME }}`, `${{ env.NAME }}`, `needs: ci`, `environment: production`, `${GITHUB_SHA::7}` |
| ArgoCD install | `kubectl apply -n argocd --server-side --force-conflicts -f <install.yaml>`, `kubectl port-forward svc/argocd-server -n argocd 8080:443` |
| ArgoCD CLI | `argocd login localhost:8080`, `argocd app list`, `argocd app get <app>`, `argocd app sync <app>`, `argocd app diff <app>` |
| GitOps | `kubectl apply -f argocd/root.yaml` (once), then only `git commit`, `git push`, `git revert` |

---

## ✅ Check yourself

By the end of the week you should be able to:

- [ ] Explain CI vs continuous delivery vs continuous deployment
- [ ] Read a GitHub Actions workflow and explain each trigger, job and step
- [ ] Keep credentials in GitHub Secrets, and explain why OIDC is better
- [ ] Build, scan and push an image to ECR from a pipeline, tagged with the commit SHA
- [ ] Give a pipeline access to an EKS cluster with an access entry
- [ ] Deploy to EKS automatically on every push, and check the rollout
- [ ] Roll back a bad release in under a minute
- [ ] Explain push-based CD vs GitOps
- [ ] Install ArgoCD and connect a private repo with a read-only deploy key
- [ ] Read an Application file and explain `prune` and `selfHeal`
- [ ] Set up App-of-Apps and ship a new service with only a `git push`
- [ ] Roll back with `git revert`, and explain why `kubectl rollout undo` doesn't stick

Stuck on something? Write down the command, what you expected and what you got. Bring it to the **Saturday or Sunday live doubt session**.

---

⬅️ [Module 06: Monitoring on EKS](../06-monitoring-on-eks/README.md) &nbsp;·&nbsp; [Module 08: Terraform for Enterprise](../08-terraform/README.md) ➡️

[Back to all modules](../../README.md)

---

<p align="center"><sub>© 2026 <b>DevOps Jadeja</b> (<a href="https://www.instagram.com/devops_jadeja/">@devops_jadeja</a>) · ZiDD 4.0<br>All content, images and code in this repo are for enrolled ZiDD 4.0 students only. Do not copy, resell or republish without written permission. See <a href="../../LICENSE">LICENSE</a>.</sub></p>
