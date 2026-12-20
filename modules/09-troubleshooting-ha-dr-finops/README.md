<p align="center">
  <img src="images/09-banner.png" alt="Module 09: Troubleshooting, HA/DR and FinOps" width="100%">
</p>

# Module 09 · Troubleshooting, HA/DR & FinOps

> *"Think like the engineer paged at 2 AM."*

| | |
|---|---|
| **Week** | 5 |
| **Track** | Both tracks |
| **Format** | Interview discussion: how to answer cost optimization and disaster recovery questions |
| **Project** | #09 Troubleshooting, HA/DR & FinOps |
| **Interview prep** | 2 answer frameworks + 14 interview questions with model answers (below) |

Two questions come up in almost every DevOps interview after the basics: **"How would you reduce our AWS bill?"** and **"What happens if this region goes down?"** Most candidates give a list of random tips. This module shows you how to answer them **like a senior engineer**: with a structure, the right words, and examples from what you've built in this course.

### This module has two parts

| Part | Topic | Status |
|---|---|---|
| [Part 1](#part-1--cost-optimization--disaster-recovery-in-interviews) | Cost optimization & disaster recovery: how to handle these questions in interviews | ✅ Ready |
| Part 2 | Troubleshooting a broken multi-tier app | 🚧 Coming soon |

---

## Part 1 · Cost optimization & disaster recovery in interviews

### ▶️ Watch the recording

Watch the full discussion first. Pause after each question, and try your own answer before you hear the model one.

[![Watch the cost optimization and disaster recovery discussion](images/09-recording-cover-finops-dr.png)](https://us06web.zoom.us/rec/share/B0YURR7IG65FJ0kdAhOD2aWkB5cEotKDTWQWgaVEJ2qvH0edCwFy0CGhqvwNksBW.9694fWFksYDINdcZ)

▶️ **[Watch the discussion on Zoom](https://us06web.zoom.us/rec/share/B0YURR7IG65FJ0kdAhOD2aWkB5cEotKDTWQWgaVEJ2qvH0edCwFy0CGhqvwNksBW.9694fWFksYDINdcZ)**

🔑 **Passcode:** `pq8*U@Lj`

### What we discuss

Tick these off as you go.

- [ ] **Why interviewers ask these questions:** they test whether you think about the business, not just the tools
- [ ] **A structure for any cost question:** find it, own it, cut it, prevent it
- [ ] **Where AWS money really goes:** compute, storage, data transfer and NAT Gateways, and forgotten resources
- [ ] **Saving money without breaking things:** right-sizing, Spot, Savings Plans, autoscaling, scheduling non-prod, and storage tiers
- [ ] **Cost on Kubernetes:** requests, idle nodes, and showing each team its share
- [ ] **A structure for any DR question:** start from RPO and RTO, then choose a strategy, then prove it works
- [ ] **HA vs DR:** why multi-AZ alone is not a disaster recovery plan
- [ ] **The four DR strategies** and their cost trade-offs
- [ ] **Backups that actually work:** what to back up, where, and why you must test the restore
- [ ] **Telling your own story:** using what you built in this course (EKS, autoscaling, GitOps, budgets) as real examples

---

### 🖼️ Visual cheat sheets

Keep these in your head during the interview: each one is a ready-made answer structure.

#### 1. FinOps: see it, own it, cut it
![FinOps: inform, optimize, buy smarter](images/09-finops.png)

#### 2. Disaster recovery: RPO, RTO and the four strategies
![Disaster recovery strategies](images/09-dr-strategies.png)

---

### 🧭 Two answer frameworks

Don't jump straight to tools. Interviewers want to hear **how you think**. Use these structures, and say the steps out loud.

#### Framework 1 · Any cost optimization question: Find → Own → Cut → Prevent

| Step | What you say | Example words |
|---|---|---|
| **1. Find** | "First I'd find out **where** the money goes, before changing anything." | Cost Explorer by service, region and tag. Compare with last month. |
| **2. Own** | "Then I'd find **who owns** each cost." | Tags (team, env, project), namespaces in Kubernetes. |
| **3. Cut** | "Then the **quick wins** first, then the bigger changes." | Delete idle resources → right-size → schedule dev → Spot → Savings Plans. |
| **4. Prevent** | "And make sure it doesn't come back." | Budgets and alerts, Cost Anomaly Detection, required tags, monthly reviews. |

**Close with a number:** *"In my lab I found X unused volumes and an idle NAT Gateway, about $Y per month."* Real numbers beat theory.

#### Framework 2 · Any disaster recovery question: Requirements → Strategy → Proof

| Step | What you say | Example words |
|---|---|---|
| **1. Requirements** | "It depends on the **RPO and RTO** for this system. Let me ask what the business needs." | How much data can we lose? How long can we be down? |
| **2. Strategy** | "Then I'd pick the **cheapest strategy that meets them**." | Backup & restore, pilot light, warm standby, active-active. |
| **3. Proof** | "And I'd **test it**, because an untested backup isn't a backup." | DR drills, measured RTO, runbooks, everything as code. |

**Always ask a clarifying question first.** "It depends, let me ask…" is the senior answer. Jumping straight to "multi-region active-active" without asking about budget is the junior one.

---

## 📦 Project #09 · Troubleshooting, HA/DR & FinOps

> *Troubleshoot a broken multi-tier app, run a DR drill with an RTO under 15 minutes, and report on cost.*

Use the frameworks above to **explain** your project in interviews: what it cost, how you'd cut that cost, and how you'd recover it. The hands-on troubleshooting comes with Part 2 of this module.

---

## 🎤 Interview questions

Answer each one **out loud** before you open the hint. Time yourself: a good answer is 1–2 minutes, with a structure and one real example.

### Part 1 · Cost optimization

### Q1. How would you reduce our AWS bill?
<details>
<summary>What a good answer covers</summary>

Use **Find → Own → Cut → Prevent**:
- **Find:** "I'd start in Cost Explorer, grouping by service, region and tag, to see the top 5 costs. I don't want to guess."
- **Own:** "I'd check tagging, so every cost has an owner team."
- **Cut**, quick wins first: delete idle resources (unattached EBS, unused Elastic IPs, old snapshots, idle load balancers), right-size oversized instances, turn dev and test off at night. Then bigger levers: Spot for stateless work, Savings Plans for the steady baseline, autoscaling.
- **Prevent:** budgets with alerts, anomaly detection, monthly cost reviews with each team.

**Avoid:** listing tips with no order, or saying "use Spot everywhere".
</details>

### Q2. Our bill doubled last month. What do you do first?
<details>
<summary>What a good answer covers</summary>

- "First, **don't panic and don't delete things blindly**. Find out exactly what grew."
- Cost Explorer: compare this month with last month, by **service**, then **usage type**, **region** and **tag**.
- Usual suspects: a forgotten test cluster, NAT Gateway **data transfer**, an autoscaler that scaled up and never down, logs with no retention, a new resource in the wrong region.
- Find the owner through tags and fix it with them.
- Then prevent it: a budget alert and Cost Anomaly Detection would have caught this in days, not at the end of the month.
</details>

### Q3. Where does AWS money usually get wasted?
<details>
<summary>What a good answer covers</summary>

- **Forgotten resources:** test clusters, unattached EBS volumes, unused Elastic IPs, old snapshots, idle load balancers.
- **Oversized resources:** instances and Kubernetes requests sized "just in case", running at 10% usage.
- **Always-on non-prod:** dev and test running nights and weekends (about 70% of the hours in a week).
- **Data transfer:** NAT Gateway processing, cross-AZ traffic, internet egress. Often a surprise.
- **Storage:** old `gp2` volumes, S3 data that's never read sitting in Standard, logs kept forever.
- Bonus line: *"The cheapest resource is the one you delete."*
</details>

### Q4. On-Demand vs Spot vs Savings Plans: how do you decide?
<details>
<summary>What a good answer covers</summary>

- **Savings Plans / Reserved Instances** for the **baseline** that runs 24/7: commit for 1–3 years for a big discount.
- **Spot** for **stateless, fault-tolerant** work (batch jobs, CI runners, extra stateless replicas): up to about 90% off, but AWS can take it back with 2 minutes' warning.
- **On-Demand** for whatever is left: spiky or unpredictable work.
- On EKS: Savings Plans for the base nodes, Spot node groups (or Karpenter) for the burst, and PodDisruptionBudgets so Spot interruptions don't hurt.
- **Avoid:** putting databases or single-replica apps on Spot.
</details>

### Q5. How do you control cost on a Kubernetes cluster?
<details>
<summary>What a good answer covers</summary>

- **Right requests:** most waste is Pods requesting far more CPU and memory than they use. Nodes look full but sit idle. Compare requests with real usage (`kubectl top`, Grafana).
- **Autoscaling** both ways: HPA for Pods, Cluster Autoscaler or Karpenter for nodes, so empty nodes go away.
- **Spot nodes** for stateless workloads.
- **Cost per team:** namespaces + labels, with Kubecost or OpenCost to split the bill, and ResourceQuotas per namespace.
- **Example from the course:** "In Module 05 I watched the Cluster Autoscaler remove an empty node about 10 minutes after the load stopped."
</details>

### Q6. How do you make teams care about cost?
<details>
<summary>What a good answer covers</summary>

- **Visibility first:** each team sees its own cost (tags, namespaces, a dashboard). People can't fix what they can't see.
- **Ownership:** budgets per team, with alerts going to the team, not just to finance.
- **Make it easy:** auto-shutdown for dev, sensible default instance sizes, templates (Terraform modules) that are cost-efficient by default.
- **Regular reviews:** a short monthly look at the top costs together. Celebrate savings.
- That's the core idea of **FinOps**: engineering, finance and the business share responsibility for cloud cost.
</details>

### Q7. Tell me about a time you saved money in the cloud.
<details>
<summary>What a good answer covers</summary>

Use **STAR** (Situation, Task, Action, Result), with a number:
- **Situation:** "In my EKS lab, the bill was higher than expected."
- **Task:** "I had to find out why and bring it down without breaking the app."
- **Action:** "I used Cost Explorer and found an idle NAT Gateway and two load balancers left over from old Services. I deleted them, moved dev to smaller instances, and added a budget alert."
- **Result:** "That cut the monthly cost by about X%, and the alert now warns me before it happens again."
- Use your **own** numbers from your labs. A small real story beats a big made-up one.
</details>

### Part 2 · Disaster recovery

### Q8. What's the difference between high availability and disaster recovery?
<details>
<summary>What a good answer covers</summary>

- **HA:** keep running through **small, common failures** (a Pod, a node, one AZ) with redundancy: replicas, multi-AZ, load balancers, health checks. Measured as **uptime** (99.9%).
- **DR:** **come back** after a **big failure** HA can't absorb: a region outage, deleted or corrupted data, ransomware, a bad deploy. Measured as **RPO and RTO**.
- Key line: *"Multi-AZ is HA, not DR. If someone deletes the database, it's deleted in every AZ. You still need backups."*
</details>

### Q9. Explain RPO and RTO with an example.
<details>
<summary>What a good answer covers</summary>

- **RPO (Recovery Point Objective):** how much **data** you can afford to lose, in time. Snapshots every 4 hours = up to 4 hours of data lost.
- **RTO (Recovery Time Objective):** how long you can afford to be **down**.
- Example: "For a payments service, RPO might be seconds and RTO minutes. For an internal reports tool, RPO 24 hours and RTO a day is fine."
- "The **business** sets them, based on what downtime and data loss cost. Engineering chooses the cheapest design that meets them."
</details>

### Q10. A whole AWS region goes down. How do you recover?
<details>
<summary>What a good answer covers</summary>

Use **Requirements → Strategy → Proof**:
- "**It depends on the RPO and RTO.** Can I ask what they are for this system?"
- Then describe the matching strategy:
  - **Backup & restore:** backups and snapshots are copied to a second region. Rebuild with Terraform, deploy the apps with GitOps, restore the data, switch DNS. Takes hours.
  - **Pilot light / warm standby:** data is already replicated (for example RDS cross-region replicas, S3 replication), and the infra is off or small. Scale it up and fail over DNS (Route 53 health checks). Takes minutes.
  - **Active-active:** both regions already serve traffic. Route 53 sends everyone to the healthy one.
- "And whatever we choose, we **practice it** with DR drills, so we know the real RTO."
</details>

### Q11. Explain the four DR strategies. How do you choose?
<details>
<summary>What a good answer covers</summary>

| Strategy | DR region has | RTO / RPO | Cost |
|---|---|---|---|
| **Backup & restore** | only backups | hours | lowest |
| **Pilot light** | replicated data, servers off | tens of minutes | low |
| **Warm standby** | a small working copy | minutes | medium |
| **Multi-site active-active** | a full copy serving traffic | near zero | highest |

- "I'd choose the **cheapest one that meets the RPO and RTO**, and often a mix: warm standby for the payment system, backup & restore for internal tools."
- Mention that more nines cost exponentially more, so each system should only pay for what it needs.
</details>

### Q12. How would you back up and recover an EKS application?
<details>
<summary>What a good answer covers</summary>

- **The cluster:** recreated from code (Terraform or eksctl), never by hand.
- **The apps:** every manifest and chart lives in **Git**. ArgoCD redeploys everything to a new cluster (Module 07). Git is the backup of the configuration.
- **Kubernetes objects and volumes:** **Velero** backs them up to S3 and snapshots the EBS volumes, on a schedule.
- **Data:** managed services with their own backups: RDS automated backups and snapshots copied to another region, S3 versioning and replication.
- **Proof:** "I'd regularly restore into a fresh cluster and time it."
</details>

### Q13. How do you know your DR plan really works?
<details>
<summary>What a good answer covers</summary>

- **DR drills** on a schedule: actually restore into another region or account, and **measure** RPO and RTO against the targets.
- **Game days and chaos engineering:** break things on purpose (kill nodes, take away an AZ) with AWS Fault Injection Service or Chaos Mesh, and watch what happens.
- A written **runbook**, run by someone who didn't write it.
- Fix what each drill finds. The first drill always finds something.
- Key line: *"A backup you've never restored is not a backup, it's a hope."*
</details>

### Q14. How do you balance high availability with cost?
<details>
<summary>What a good answer covers</summary>

- This question joins both topics, and interviewers love it.
- "**Not every system needs the same availability.** I'd agree the targets per system with the business first (SLOs, RPO, RTO)."
- **Cheap HA wins:** multi-AZ, several replicas, autoscaling and health checks cost little and stop most outages.
- **Expensive DR** (warm standby, active-active) only for the systems where downtime costs more than the extra infrastructure.
- Save elsewhere so you can afford it: Spot for stateless work, smaller non-prod, turning dev off at night.
- Close with: *"I'd show the cost of each option next to the cost of an hour of downtime, and let the business decide."*
</details>

---

## ✅ Check yourself

By the end of the week you should be able to:

- [ ] Answer "how would you reduce our AWS bill?" with Find → Own → Cut → Prevent, in under 2 minutes
- [ ] Name the usual places AWS money is wasted
- [ ] Explain when to use On-Demand, Spot and Savings Plans
- [ ] Tell one real cost-saving story with STAR and a number
- [ ] Explain HA vs DR, and RPO vs RTO, with an example
- [ ] Answer "a region goes down" by asking about RPO and RTO first
- [ ] Compare the four DR strategies and their costs
- [ ] Explain how you'd recover an EKS app with Terraform, GitOps and backups

**Practice tip:** record yourself answering three of these questions on your phone, then watch it back. You'll hear immediately where you ramble.

Stuck on something? Bring your answer to the **Saturday or Sunday live doubt session** and we'll practice it together.

---

⬅️ [Module 08: Terraform for Enterprise](../08-terraform/README.md) &nbsp;·&nbsp; [Module 10: Job Preparation & Placement](../10-job-prep-placement/README.md) ➡️

[Back to all modules](../../README.md)

---

<p align="center"><sub>© 2026 <b>DevOps Jadeja</b> (<a href="https://www.instagram.com/devops_jadeja/">@devops_jadeja</a>) · ZiDD 4.0<br>All content, images and code in this repo are for enrolled ZiDD 4.0 students only. Do not copy, resell or republish without written permission. See <a href="../../LICENSE">LICENSE</a>.</sub></p>
