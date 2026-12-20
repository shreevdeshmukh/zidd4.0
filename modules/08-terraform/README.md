<p align="center">
  <img src="images/08-terraform-banner.png" alt="Module 08: Terraform for Enterprise" width="100%">
</p>

# Module 08 · Terraform for Enterprise

> *"Provision infrastructure as reusable code."*

| | |
|---|---|
| **Week** | 4 |
| **Track** | ★ Enterprise only |
| **Tools** | Terraform (1.10 or newer), AWS provider, Amazon S3, Amazon EC2, AWS CLI |
| **Project** | #08 Terraform for Enterprise |
| **Interview prep** | 10 Terraform interview questions (below) |

In Module 04 you built a VPC by clicking, step by step. It worked, but could you build it again, exactly the same, for staging and prod? **Terraform** turns infrastructure into **code**: you write what you want, review the plan, and apply it. The same code builds dev, stage and prod, and Git keeps the history.

---

## Step 1 · Watch the recording

Watch the full Terraform session first. Keep a terminal open next to the video and type every step.

[![Watch the Terraform recording](images/08-recording-cover.png)](https://us06web.zoom.us/rec/share/J0Z-JckoLp-jYCDYNn36Yvwued3o5MewEZlXl7yZgm4564kCrtY0zeY-FhGOpZ6W.qXnAWoommaWR8sKd)

▶️ **[Watch the Terraform recording on Zoom](https://us06web.zoom.us/rec/share/J0Z-JckoLp-jYCDYNn36Yvwued3o5MewEZlXl7yZgm4564kCrtY0zeY-FhGOpZ6W.qXnAWoommaWR8sKd)**

🔑 **Passcode:** `H$^hJw3Y`

### 📂 Source code used in the video

All the files used in the recording are in this repo: **[github.com/jadeja-rajpal/Terraform-zidd3.0](https://github.com/jadeja-rajpal/Terraform-zidd3.0)**

Its README is the full step-by-step guide, and the `steps/` folder has the code for every step (`01-first-file` to `12-environments`).
```bash
git clone https://github.com/jadeja-rajpal/Terraform-zidd3.0.git
cd Terraform-zidd3.0
```

### What you will learn

Tick these off as you go.

- [ ] **Why Terraform:** infrastructure as code, and what goes wrong when you click in the console
- [ ] **Your first resource:** providers, resources, and the `init` → `plan` → `apply` loop
- [ ] **Change, break and destroy:** how `plan` compares your **code**, the **state** and **reality**, and fixes drift
- [ ] **The copy-paste problem:** why repeating blocks doesn't scale
- [ ] **Variables and `for_each`:** many resources from one block, and adding one without touching the others
- [ ] **Locals and outputs:** one edit changes everything, and printing useful values
- [ ] **Moving to AWS:** the AWS provider, `providers.tf`, `variables.tf` and `terraform.tfvars`
- [ ] **S3 buckets:** one, then three, then **versioned and private**
- [ ] **An EC2 web server:** an instance, a security group, and its public URL as an output
- [ ] **Remote state:** the state in an S3 bucket, with native locking (`use_lockfile`) and `terraform init -migrate-state`
- [ ] **Modules:** a reusable `secure-bucket` recipe, used more than once
- [ ] **Environments:** dev, stage and prod from the same module, each with its own state

**Key concepts at a glance:** Providers · Resources · State · Plan / Apply · Variables · for_each · Outputs · Remote State · Modules · Environments

---

## 🖼️ Visual cheat sheet

### The Terraform loop, modules and environments
![Terraform workflow, modules and environments](images/08-terraform-workflow.png)

---

## 🛠️ Step 2 · Hands-on tasks

Install **Terraform 1.10 or newer** (native S3 locking needs it) and check with `terraform version`. Work in a folder of your own, not inside the cloned repo.

---

### Task 1 · Terraform basics, for free (no AWS)

**The goal:** learn the Terraform loop with the free `local` provider, which creates files on your laptop. No cloud account, no cost.

**Requirements**
1. Write a `variables.tf` with a list of student names, and a `main.tf` that creates **one file per student** with `for_each`.
2. Put the greeting text in a **local** (for example `"Hello"`), and an **output** that lists the files created.
3. Run `init`, `plan` and `apply`.
4. **Add one student** to the list. `plan` must show **1 to add**, and nothing else changes.
5. Change the greeting to `"Namaste"`. `plan` must show **every** file changing, from one edit.
6. **Drift:** delete one of the files by hand, then run `plan`. Terraform notices and puts it back.
7. `destroy` everything.

<details>
<summary>💡 Hints (try first, then open)</summary>

```hcl
# ZiDD 4.0 · DevOps Jadeja (@devops_jadeja) · github.com/jadeja-rajpal
# variables.tf
variable "students" {
  type    = list(string)
  default = ["alice", "bob", "carol"]
}

# main.tf
locals {
  greeting = "Hello"
}

resource "local_file" "student" {
  for_each = toset(var.students)
  filename = "${each.key}.txt"
  content  = "${local.greeting}, ${each.key}!\n"
}

output "files_created" {
  value = keys(local_file.student)
}
```
Steps 01–05 in the repo build this up one piece at a time.
</details>

**Check your work**

| Test | Command | Expected |
|---|---|---|
| First apply | `terraform apply` | `Apply complete! Resources: 3 added` and three `.txt` files |
| Output | `terraform output` | `files_created = ["alice", "bob", "carol"]` |
| Add one | add `"dave"`, then `terraform plan` | `Plan: 1 to add, 0 to change, 0 to destroy` ✅ |
| One edit, all change | greeting → `"Namaste"`, then `terraform plan` | every file is replaced |
| Drift | `rm bob.txt`, then `terraform plan` | `Plan: 1 to add`: Terraform puts it back ✅ |
| State | `terraform state list` | one `local_file.student["…"]` per student |

**Think about it:** why does adding `"dave"` not touch the other files, while the same change with `count` (and the list in a different order) could recreate them?

---

### Task 2 · One module, three environments, remote state

**The goal:** build the enterprise setup: a reusable **module**, used by **dev, stage and prod**, each with its **own remote state** in S3, with locking.

> 💸 S3 buckets and state files cost almost nothing, but **destroy everything at the end**. Use your own admin profile, in `ap-south-1` like the repo.

**Requirements**
1. **State bucket:** create an S3 bucket for Terraform state, by hand or with the AWS CLI (the chicken-and-egg: Terraform can't store its state in a bucket it hasn't created yet). Turn on **versioning**.
2. **Module:** write `modules/secure-bucket`: an S3 bucket with **versioning** on and **all public access blocked**, with the bucket name as an input and the name and ARN as outputs.
3. **Environments:** create `environments/dev`, `environments/stage` and `environments/prod`. Each one calls the module with its own name, and has its own `backend.tf` with a **different state key** (`dev/terraform.tfstate`, and so on).
4. **Locking:** the backend uses `encrypt = true` and `use_lockfile = true`.
5. Apply **all three** environments.
6. Change something **only in dev** (for example a tag), and check that `plan` in stage and prod shows **no changes**.
7. Destroy all three environments, then empty and delete the state bucket.

<details>
<summary>💡 Hints (try first, then open)</summary>

The state bucket (bucket names are global, so make it yours):
```bash
aws s3api create-bucket --bucket yourname-terraform-state --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
aws s3api put-bucket-versioning --bucket yourname-terraform-state \
  --versioning-configuration Status=Enabled
```

One environment's backend (a backend block can't use variables, so the values are typed in):
```hcl
# ZiDD 4.0 · DevOps Jadeja (@devops_jadeja) · github.com/jadeja-rajpal
terraform {
  backend "s3" {
    bucket       = "yourname-terraform-state"
    key          = "dev/terraform.tfstate"     # stage/… and prod/… in the other folders
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true                        # native S3 locking, Terraform 1.10+
  }
}
```

Calling the module from `environments/dev/main.tf`:
```hcl
module "app_bucket" {
  source      = "../../modules/secure-bucket"
  bucket_name = "${var.prefix}-dev-app-tf-demo"
}
```
Steps 06–12 in the repo build all of this, including a script that creates the three environment folders.
</details>

**Check your work**

| Test | Command | Expected |
|---|---|---|
| Three state files | `aws s3 ls s3://yourname-terraform-state --recursive` | `dev/`, `stage/` and `prod/terraform.tfstate` ✅ |
| Three buckets | `aws s3 ls \| grep tf-demo` | one app bucket per environment |
| Secure by default | `aws s3api get-public-access-block --bucket <dev-bucket>` | all four settings `true` |
| Versioning on | `aws s3api get-bucket-versioning --bucket <dev-bucket>` | `"Status": "Enabled"` |
| Environments are separate | change dev only, then `terraform plan` in stage and prod | `No changes.` ✅ |
| Locking | run `terraform apply` in dev in two terminals at once | the second one waits or fails with a **lock** error ✅ |
| Nothing local | `ls environments/dev` | no `terraform.tfstate` file: the state is in S3 |

**Think about it:**
1. Why does each environment get its **own** state file, instead of one big state for everything?
2. Two engineers run `apply` at the same time with **no locking**. What could go wrong?

**Clean up:** `terraform destroy` in prod, stage and dev. Then empty the state bucket (including old versions) and delete it.

---

## 📦 Project #08 · Terraform for Enterprise

> *Build dev, staging and prod from the same modules, with remote state and a plan/apply pipeline.*

Task 2 is most of the project. To finish it, add a **pipeline** (Module 07): on every pull request, run `terraform fmt -check`, `validate` and `plan`, and post the plan. On merge to `main`, run `apply`.

---

## 🎤 Step 3 · Interview questions

Answer each one **out loud** before you open the hint. Interviewers want to hear how you think and which commands you reach for.

### Q1. What is Terraform, and why use infrastructure as code?
<details>
<summary>What a good answer covers</summary>

- Terraform is an **infrastructure as code** tool: you describe the infrastructure you want in **HCL**, and Terraform creates, changes and deletes it through **providers** (AWS, Azure, Kubernetes, GitHub and many more).
- It's **declarative**: you say *what* you want, not the steps to get there.
- Why IaC: **repeatable** (dev, stage and prod are identical), **reviewable** (pull requests, `plan` before `apply`), **versioned** (Git history, easy rollback), **faster** and **documented** by the code itself.
- Clicking in the console can't be reviewed, repeated or rolled back.
</details>

### Q2. What is the Terraform state file, and why store it remotely?
<details>
<summary>What a good answer covers</summary>

- The **state** (`terraform.tfstate`) is Terraform's memory: it maps each resource in your code to the real object in the cloud (IDs, attributes). `plan` compares **code**, **state** and **reality**.
- Kept locally, it's lost with your laptop, and teammates can't work on the same infrastructure.
- **Remote state** (S3, Terraform Cloud) is shared, backed up (turn on bucket **versioning**), and encrypted.
- **Locking** stops two people from applying at the same time and corrupting it: with S3, `use_lockfile = true` (Terraform 1.10+). The older way used a DynamoDB table.
- The state can contain **secrets**, so never commit it to Git, and limit who can read the bucket.
</details>

### Q3. Walk me through the Terraform workflow.
<details>
<summary>What a good answer covers</summary>

1. `terraform init`: downloads providers and modules, and connects the backend.
2. `terraform fmt` and `terraform validate`: formatting and syntax checks.
3. `terraform plan`: shows exactly what will be **added (+)**, **changed (~)** and **destroyed (−)**. Read it carefully, especially the destroys.
4. `terraform apply`: makes the changes (and updates the state).
5. `terraform destroy`: removes everything this configuration created.
- In a team, `plan` runs on every pull request, and `apply` runs from the pipeline after review, not from laptops.
</details>

### Q4. Variables vs locals vs outputs, and where do `.tfvars` files fit?
<details>
<summary>What a good answer covers</summary>

- **Variables** are **inputs**: values that change between runs or environments (region, prefix, instance size). Give them types, descriptions and defaults.
- **`.tfvars` files** give values to the variables: one `terraform.tfvars` per environment, or `-var-file=prod.tfvars`.
- **Locals** are **internal** named values, computed once and reused (a name prefix, a common set of tags), so one edit changes everything.
- **Outputs** **print** or **export** values after apply (a bucket name, a URL), and are how a module returns values to its caller.
</details>

### Q5. `count` vs `for_each`?
<details>
<summary>What a good answer covers</summary>

- Both create several copies of a resource from one block.
- **`count`** uses a number, and resources are addressed by **index** (`aws_s3_bucket.this[0]`). Remove an item from the middle of a list and everything after it shifts, so Terraform may **destroy and recreate** resources you didn't mean to touch.
- **`for_each`** uses a set or map, and resources are addressed by **key** (`aws_s3_bucket.this["logs"]`). Adding or removing one item touches **only that item**.
- Rule of thumb: `for_each` for named things, `count` for "N identical things" or for turning a resource on or off (`count = var.enabled ? 1 : 0`).
</details>

### Q6. What is a Terraform module, and why use them?
<details>
<summary>What a good answer covers</summary>

- A **module** is a folder of Terraform files with **inputs** (variables) and **outputs**. Every configuration is a module, and you can call other modules from it.
- Write a recipe **once** (for example a secure bucket: versioning + private + encryption) and reuse it everywhere, so every bucket follows the company's rules.
- Modules can come from a local path, a Git repo, or the **Terraform Registry** (for example the community `terraform-aws-modules/vpc/aws` module).
- **Pin module versions**, so an update upstream can't change your infrastructure by surprise.
</details>

### Q7. How do you manage dev, stage and prod with Terraform?
<details>
<summary>What a good answer covers</summary>

- **Same modules, different inputs:** one folder per environment (`environments/dev`, `stage`, `prod`) calling the same modules with their own `terraform.tfvars`.
- **Separate state per environment** (a different backend key, or even a different AWS account), so a mistake in dev can't touch prod. This keeps the **blast radius** small.
- **Workspaces** are the other option: one configuration, several states. Simpler, but it's easy to apply to the wrong workspace, so folders are usually preferred for prod.
- Changes go **dev → stage → prod**, through pull requests and the pipeline.
</details>

### Q8. Someone changed a resource by hand in the console. What happens, and what do you do?
<details>
<summary>What a good answer covers</summary>

- That's **drift**: reality no longer matches the code and the state.
- The next `terraform plan` shows it, and `apply` puts the resource back to what the code says. Use `terraform plan -refresh-only` to just see the drift.
- If the manual change was **right**, update the **code** to match, so it isn't reverted.
- If someone created a resource by hand that Terraform should manage, bring it in with **`terraform import`** (or an `import` block), then write the matching code.
- Prevent it: limit console write access in prod, and run `plan` on a schedule to detect drift.
</details>

### Q9. How do you handle secrets in Terraform?
<details>
<summary>What a good answer covers</summary>

- **Never hard-code secrets** in `.tf` or `.tfvars` files committed to Git.
- Read them at run time from **AWS Secrets Manager** or **SSM Parameter Store** (data sources), or from environment variables (`TF_VAR_db_password`).
- Mark variables and outputs `sensitive = true`, so they're hidden in plan and apply output.
- Remember: secrets **still end up in the state file**. Use an encrypted remote backend with strict access, and never commit `terraform.tfstate`.
- Even better: let AWS create and rotate the secret (for example RDS-managed passwords), so Terraform never sees it.
</details>

### Q10. How do you run Terraform in a CI/CD pipeline?
<details>
<summary>What a good answer covers</summary>

- **On a pull request:** `terraform fmt -check`, `terraform validate`, security scanning (tfsec, Checkov or Trivy), then `terraform plan`, and post the plan as a comment for review.
- **On merge to main:** `terraform apply` of that reviewed plan (save it with `plan -out=tfplan`, then `apply tfplan`).
- The pipeline gets AWS access through **OIDC** and an IAM role, not stored keys, and production applies can need a **manual approval** (GitHub environments).
- Remote state with **locking**, so two pipeline runs can't apply at once.
- Nobody runs `apply` on prod from a laptop.
</details>

---

## 🧰 Command cheat sheet

| Topic | Commands to know |
|---|---|
| Workflow | `terraform init`, `terraform plan`, `terraform apply`, `terraform destroy` |
| Quality | `terraform fmt -recursive`, `terraform validate` |
| Plans | `terraform plan -out=tfplan`, `terraform apply tfplan`, `terraform plan -refresh-only` |
| Variables | `-var="prefix=jadeja"`, `-var-file=prod.tfvars`, `export TF_VAR_prefix=jadeja` |
| Outputs | `terraform output`, `terraform output -raw <name>` |
| State | `terraform state list`, `terraform state show <address>`, `terraform init -migrate-state` |
| Import | `terraform import <address> <id>` |
| Debug | `terraform providers`, `terraform console`, `TF_LOG=DEBUG terraform plan` |

---

## ✅ Check yourself

By the end of the week you should be able to:

- [ ] Explain infrastructure as code, and why Terraform is declarative
- [ ] Run the init → plan → apply → destroy loop, and read a plan
- [ ] Explain code vs state vs reality, and fix drift
- [ ] Use variables, `for_each`, locals and outputs, and explain `count` vs `for_each`
- [ ] Build AWS resources (S3, EC2) with Terraform
- [ ] Move the state to S3 with locking
- [ ] Write a module and use it more than once
- [ ] Build dev, stage and prod from the same module, with separate state
- [ ] Explain how Terraform should run in a CI/CD pipeline

Stuck on something? Write down the command, what you expected and what you got. Bring it to the **Saturday or Sunday live doubt session**.

---

⬅️ [Module 07: CI/CD Pipelines & GitOps](../07-cicd-gitops/README.md) &nbsp;·&nbsp; [Module 09: Troubleshooting, HA/DR & FinOps](../09-troubleshooting-ha-dr-finops/README.md) ➡️

[Back to all modules](../../README.md)

---

<p align="center"><sub>© 2026 <b>DevOps Jadeja</b> (<a href="https://www.instagram.com/devops_jadeja/">@devops_jadeja</a>) · ZiDD 4.0<br>All content, images and code in this repo are for enrolled ZiDD 4.0 students only. Do not copy, resell or republish without written permission. See <a href="../../LICENSE">LICENSE</a>.</sub></p>
