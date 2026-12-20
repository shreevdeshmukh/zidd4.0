<p align="center">
  <img src="images/10-job-prep-banner.png" alt="Module 10: Job Preparation and Placement" width="100%">
</p>

# Module 10 · Job Preparation & Placement

> *"Turn skills into interviews and offers."*

| | |
|---|---|
| **Week** | 5 |
| **Track** | Both tracks |
| **Format** | Resume and Naukri preparation session |
| **Project** | #10 Job Preparation & Placement |
| **Interview prep** | 8 HR and screening questions (below) |

You've built real things in this course: containers, EKS clusters, pipelines, GitOps and Terraform. Now recruiters need to **find** you and **understand** what you can do in 10 seconds. This module shows you how to build an **ATS-friendly resume**, where to build it, and how to set up your **Naukri** profile so recruiters call you.

---

## Step 1 · Watch the recording

Watch the full session first. Keep your current resume and your Naukri profile open, and fix them while you watch.

[![Watch the resume and Naukri session](images/10-recording-cover.png)](https://us06web.zoom.us/rec/share/9H6fb-JwPTaSEQvCGcgXDg1vUk3VYrz1rAmF4R35d6QHgjYIJM8dpNoHTLWgmi0x.x5dhKhdSYZ1LHKzz)

▶️ **[Watch the resume & Naukri session on Zoom](https://us06web.zoom.us/rec/share/9H6fb-JwPTaSEQvCGcgXDg1vUk3VYrz1rAmF4R35d6QHgjYIJM8dpNoHTLWgmi0x.x5dhKhdSYZ1LHKzz)**

🔑 **Passcode:** `azw8^g7L`

### What you will learn

Tick these off as you go.

- [ ] **How hiring works:** ATS software filters resumes first, then a recruiter spends about 10 seconds on yours
- [ ] **An ATS-friendly format:** one column, plain headings, no photos, tables or icons, saved as a PDF
- [ ] **Where to build your resume:** free tools and templates that work with ATS
- [ ] **Each section:** header, summary, skills, experience, projects, certifications and education
- [ ] **The bullet formula:** action verb + what you did + which tool + the result, with a number
- [ ] **Turning your ZiDD projects into resume points** with GitHub links
- [ ] **Keywords:** matching your resume to each job description
- [ ] **Naukri profile:** headline, key skills, profile summary, projects, and getting to 100% complete
- [ ] **Staying visible on Naukri:** updating often, applying to fresh jobs, and replying to recruiters fast
- [ ] **LinkedIn and GitHub:** the same story everywhere, so recruiters who check you find proof

---

## 🖼️ Visual cheat sheets

### 1. An ATS-friendly DevOps resume
![An ATS-friendly DevOps resume](images/10-resume-anatomy.png)

### 2. Naukri profile checklist
![Naukri profile checklist](images/10-naukri-checklist.png)

---

## 📝 How to create your resume, step by step

### Where to build it

Pick **one** of these. They're all free, and they all produce a clean, ATS-friendly PDF.

| Tool | Good for | How |
|---|---|---|
| **[Overleaf](https://www.overleaf.com)** | The cleanest tech resumes | Free account → **New Project → Templates** → search "resume" → pick a simple **one-column** template (Jake's Resume is a popular one) → edit the text → **Download PDF** |
| **Google Docs** or **MS Word** | The easiest to edit | Start from a **blank** document or a simple one-column template. Use normal headings and bullet points → **File → Download → PDF** |
| **[Reactive Resume](https://rxresu.me)** | A free, open-source resume builder | Choose a single-column template, fill in the sections, export a PDF |

**Check it before you send it:** run the PDF through a free ATS checker such as **[Resume Worded](https://resumeworded.com)** or **[Jobscan](https://www.jobscan.co)**. Paste a real job description and see which keywords you're missing.

> ❌ **Avoid design templates** (Canva and similar) with two columns, photos, icons, skill bars or graphics. They look nice to humans, but ATS software often can't read them, and your resume gets filtered out.

### Build it in 8 steps

1. **Collect 5 job descriptions** for the role you want (for example "DevOps Engineer" on Naukri and LinkedIn). Highlight the tools and skills that repeat. These are your **keywords**.
2. **Header:** full name, phone, email, city, and **LinkedIn** and **GitHub** links. No photo, date of birth or full address.
3. **Summary (2–3 lines):** your role, your main stack, and what you've built.
   > *DevOps Engineer with hands-on experience in AWS, Kubernetes (EKS), Terraform and CI/CD. Built and deployed microservices on EKS with GitHub Actions, ArgoCD and Prometheus monitoring.*
4. **Skills, grouped** (use the exact words from the job descriptions):
   > **Cloud:** AWS (EC2, VPC, IAM, S3, CloudFront, EKS) · **Containers:** Docker, Kubernetes, Helm · **CI/CD:** GitHub Actions, ArgoCD · **IaC:** Terraform · **Monitoring:** Prometheus, Grafana · **OS and scripting:** Linux, Bash · **Tools:** Git, Trivy
5. **Experience:** for each job, 3–5 bullets with the **bullet formula**. If you're a fresher or switching careers, put **Projects** above Experience.
6. **Projects:** 3–4 projects from this course, each with a GitHub link and 2–3 bullets (see the examples below).
7. **Certifications and education:** short and at the end.
8. **Save as PDF** named `FirstName_LastName_DevOps_Resume.pdf`, check it with an ATS checker, and ask a friend to read it in **10 seconds**: what do they remember?

### Turn your ZiDD projects into resume points

Change these to match **what you actually did**, and use your own numbers. Only write what you can explain in an interview.

| Project | Example bullet |
|---|---|
| #02 Multi-tier app | *Containerized a 3-tier app (Nginx, Node.js, PostgreSQL) with Docker Compose, using non-root images, health checks and separate networks.* |
| #04 Multi-AZ VPC | *Built a multi-AZ VPC from scratch on AWS with public and private subnets, a NAT Gateway and bastion access.* |
| #05 Microservices on EKS | *Deployed microservices on Amazon EKS behind one Ingress, replacing one load balancer per service, and added HPA and Cluster Autoscaler.* |
| #06 Monitoring | *Set up kube-prometheus-stack on EKS with Grafana dashboards and CPU alerts to Discord.* |
| #07 CI/CD & GitOps | *Built a GitHub Actions pipeline with Trivy scanning and ECR, and GitOps deploys to EKS with ArgoCD App-of-Apps.* |
| #08 Terraform | *Provisioned dev, stage and prod from reusable Terraform modules with remote S3 state and locking.* |

---

## 🔍 How to set up your Naukri profile

1. **Resume headline:** keywords, not a sentence:
   `DevOps Engineer | AWS | Kubernetes | Terraform | Docker | CI/CD | 2 Years`
2. **Key skills:** add **15–20** skills that match the jobs you want. Recruiters search by these words.
3. **Profile summary:** 4–5 lines: who you are, your stack, your best project, and the role you're looking for.
4. **Employment and projects:** the same content as your resume, with tools, your role and GitHub links.
5. **IT skills:** each tool with its version and years of experience.
6. **Fill in everything:** photo (professional), education, preferred locations, notice period and expected salary. Aim for **100% profile strength**.
7. **Upload your ATS PDF resume.** Use the same file everywhere.
8. **Stay active:** recruiters filter by "recently active". Update your profile regularly, apply to **fresh** jobs (posted in the last 1–3 days), and reply to recruiter messages quickly.

> Be honest about your notice period, salary and experience. A wrong detail found during the interview loses the offer.

**LinkedIn:** use the **same headline and keywords**, write an **About** section, turn on **Open to work** (recruiters only, if you're employed), and pin your best GitHub projects under **Featured**.

---

## 🛠️ Step 2 · Hands-on tasks

### Task 1 · Build your ATS resume

**Requirements**
1. Collect **5 job descriptions** and make a list of the 15 keywords that repeat most.
2. Build your resume in **one** of the tools above, using a **one-column** layout.
3. Write a 2–3 line summary, grouped skills, and **at least 3 projects** with GitHub links.
4. **Every bullet** follows the formula and **at least half** of them have a number.
5. Export the PDF as `FirstName_LastName_DevOps_Resume.pdf`.
6. Run it through an ATS checker against one real job description, and fix the missing keywords.

**Check your work**

| Test | Expected |
|---|---|
| Format | one column, no photo, tables, icons or skill bars |
| Length | 1 page (fresher) or at most 2 pages (experienced) |
| Keywords | most of your 15 keywords appear in the resume |
| Bullets | they start with action verbs (Built, Automated, Reduced, Deployed), and half have numbers |
| Links | your LinkedIn and GitHub links open, and the GitHub projects have READMEs |
| 10-second test | a friend can say your role and your top 3 skills after 10 seconds ✅ |

---

### Task 2 · Set up your Naukri profile

**Requirements**
1. Write a **keyword headline** and add **15–20 key skills**.
2. Write a **profile summary** and add your projects with GitHub links.
3. Upload your resume PDF from Task 1.
4. Reach **100% profile strength**.
5. Apply to **5 fresh jobs** that match your profile.

**Check your work**

| Test | Expected |
|---|---|
| Headline | keywords separated by `\|`, not a sentence |
| Skills | 15–20 skills, matching the jobs you apply to |
| Profile strength | 100% ✅ |
| Resume | the same ATS PDF as Task 1 |
| Applications | 5 applications to jobs posted in the last 1–3 days |

---

### Task 3 · LinkedIn, GitHub and a job tracker

**Requirements**
1. **LinkedIn:** the same headline as Naukri, an About section, and your 3 best projects under **Featured**.
2. **GitHub:** pin your best project repos, and give each one a README with a diagram, the tools used, and how to run it.
3. **Job tracker:** a Google Sheet with columns *Company · Role · Date applied · Source · Status · Next step*. Add every application.
4. Keep applying **every day** for the next 2 weeks.

**Check your work:** someone who opens your resume, then your LinkedIn, then your GitHub sees **the same story** and finds proof of every skill you list.

---

## 📦 Project #10 · Job Preparation & Placement

> *Complete your ATS resume, optimize your Naukri and LinkedIn profiles, and take a 1:1 mock interview.*

Tasks 1–3 cover the resume, Naukri and LinkedIn. Book your **1:1 mock interview** once your resume is ready, and bring it with you.

---

## 🎤 Step 3 · HR and screening questions

The first call is usually a recruiter or HR screening. Answer each one **out loud** before you open the hint.

### Q1. Tell me about yourself.
<details>
<summary>What a good answer covers</summary>

- 60–90 seconds, in three parts: **present → past → future**.
- **Present:** "I'm a DevOps engineer working with AWS, Kubernetes and Terraform…"
- **Past:** one or two things you built, with a result ("I built a CI/CD pipeline that deploys to EKS on every push…").
- **Future:** "…and I'm looking for a DevOps role where I can work on cloud infrastructure at scale."
- Don't repeat your whole resume, and don't start from school.
</details>

### Q2. Why DevOps?
<details>
<summary>What a good answer covers</summary>

- A real reason, with a short story: you enjoy **automating** repetitive work, **building systems** that don't break, and working **between development and operations**.
- Mention something you built in this course that you enjoyed ("The first time my pipeline deployed to EKS on a git push, I knew this is what I want to do").
- If you're switching careers, connect your past: support, testing or development experience is useful in DevOps.
</details>

### Q3. Walk me through a project on your resume.
<details>
<summary>What a good answer covers</summary>

- **Problem** → **what you built** → **tools** → **your part** → **result** → **what you'd improve**.
- Be ready for "why did you choose X?" and "what went wrong?". The interviewer is checking that **you** really did it.
- Have the architecture in your head (or a diagram in the GitHub README) and know the commands you used.
</details>

### Q4. What is your notice period?
<details>
<summary>What a good answer covers</summary>

- Say the **truth**, clearly: "My notice period is 60 days. It can be negotiated to 30 days if needed," but only if that's really true.
- If you're serving notice or available now, say so: many roles prefer early joiners.
- Never claim "immediate" if you can't join immediately. It comes out in the background check.
</details>

### Q5. What is your current and expected salary (CTC)?
<details>
<summary>What a good answer covers</summary>

- Research the **market range** for the role, city and your experience first (on Naukri, AmbitionBox, Glassdoor, and from people in the role).
- Give your **current CTC honestly**: it's often verified with payslips.
- For expected CTC, give a **range** based on the market and the role, and say you're open to discussing the full package.
- Don't give the first number too low out of fear. Don't inflate your current CTC either.
</details>

### Q6. Why are you looking for a change? (or: Why should we hire a fresher for this role?)
<details>
<summary>What a good answer covers</summary>

- **Positive and forward-looking:** you want to work on cloud, Kubernetes and automation at a bigger scale, or move into a DevOps role.
- **Never criticize** your current or past company or manager.
- Fresher or switcher: show **proof** instead of experience: your projects, your GitHub, what you learned and how fast.
</details>

### Q7. What are your strengths and weaknesses?
<details>
<summary>What a good answer covers</summary>

- **Strength:** one that matters in DevOps, with an example ("I troubleshoot calmly: when my EKS Ingress returned 503, I traced it step by step to a wrong Service selector").
- **Weakness:** a real one that you're working on, and how ("I used to say yes to everything, so now I write down priorities with my lead every week").
- Avoid clichés like "I'm a perfectionist".
</details>

### Q8. Do you have any questions for us?
<details>
<summary>What a good answer covers</summary>

- **Always ask 2–3 questions.** It shows interest.
- Good ones: "What does a typical week look like for this role?", "What does your stack and deployment process look like?", "What would success look like in the first 90 days?", "What are the next steps in the process?"
- Avoid asking only about salary and leave in the first round.
</details>

---

## ✅ Check yourself

By the end of the week you should have:

- [ ] An ATS-friendly, one-column resume PDF with keywords, numbers and GitHub links
- [ ] A Naukri profile at 100%, with a keyword headline and 15–20 key skills
- [ ] A LinkedIn profile that tells the same story, with your best projects featured
- [ ] Pinned GitHub repos with clear READMEs
- [ ] A job tracker sheet, and applications going out every day
- [ ] A 60–90 second "tell me about yourself" answer you've practised out loud
- [ ] A 1:1 mock interview booked

Stuck on something? Bring your resume to the **Saturday or Sunday live doubt session** and we'll review it together.

---

⬅️ [Module 09: Troubleshooting, HA/DR & FinOps](../09-troubleshooting-ha-dr-finops/README.md) &nbsp;·&nbsp; [Module 11: Senior DevOps Interview Preparation](../11-senior-interview-prep/README.md) ➡️

[Back to all modules](../../README.md)

---

<p align="center"><sub>© 2026 <b>DevOps Jadeja</b> (<a href="https://www.instagram.com/devops_jadeja/">@devops_jadeja</a>) · ZiDD 4.0<br>All content, images and code in this repo are for enrolled ZiDD 4.0 students only. Do not copy, resell or republish without written permission. See <a href="../../LICENSE">LICENSE</a>.</sub></p>
