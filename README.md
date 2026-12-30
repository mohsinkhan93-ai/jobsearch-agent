# Job-Hunting Agent

An AI agent that **finds a job opening, drafts an application and tracks it**.
It is a model, three tools and a loop. The idea came from a student in our course.

It never sends anything. You read the draft, fix it, and decide.

## Files

| File | What it is |
|---|---|
| `agent.py` | The loop. **Read this first.** |
| `tools.py` | The three tools: read your profile, search jobs, save a draft. |
| `profile.md` | Your skills and the job you want. **Edit this one.** |
| `.env.example` | Template for your secret key. |

## Run it

1. Click **Use this template → Create a new repository** (top right) to get your own copy. Make it Public.
2. Get a free API key at [openrouter.ai/keys](https://openrouter.ai/keys). Groq works too, see `.env.example`.
3. In a terminal (VS Code: **Terminal → New Terminal**):
   ```bash
   git clone https://github.com/YOUR-USERNAME/job-agent.git
   cd job-agent
   cp .env.example .env     # Windows PowerShell: copy .env.example .env
   # open .env and paste your key
   uv sync                  # creates the environment and installs everything from uv.lock
   uv run agent.py          # runs the agent
   ```
   Need `uv`? Install it from [docs.astral.sh/uv](https://docs.astral.sh/uv/getting-started/installation/).
   Need `git`? [git-scm.com/downloads](https://git-scm.com/downloads).

Never put your key in `agent.py` and never commit `.env`. The `.gitignore` already protects you.

## Save your change to GitHub

```bash
git status                       # what did I change?
git add .
git commit -m "Use my own profile"
git push
```
No terminal available? Open the file on GitHub, click the pencil icon, edit and commit in the browser.

## Stuck on a command?

Ask your AI assistant. Tell it your operating system and paste the exact error:
*"I'm on Windows. Give me the commands to ___ and explain each one."*

## Understand it (no coding needed)

Paste `agent.py` into any AI assistant and ask:
1. "Explain this line by line for a beginner."
2. "What happens if a tool raises an error?"
3. "Why is there a `max_steps` limit?"

## Your Week 1 assignment

Make your own copy, clone it, run it with `uv`, then **change one thing**: put your own skills in `profile.md`, or change the rules in `agent.py`.
Commit and push it, then submit your repo link in the classroom.

## Good to know

- Jobs come from [Himalayas](https://himalayas.app), filtered to remote jobs open to Pakistan. Living elsewhere? Change `"PK"` in `tools.py`. Always read the full job post before applying.
- Drafts are saved in `applications/`, which stays on your computer and is not uploaded to GitHub.
- This repo is public. Keep your phone number, email and address out of `profile.md`.
- Free keys have daily limits. OpenRouter allows about 50 free requests a day, and one run uses around 5.


## Agent Work

Github Link:
============
https://github.com/mohsinkhan93-ai/jobsearch-agent.git

Job Requirement URL That Agent Provide: 
=======================================
 - https://himalayas.app/companies/canonical/jobs/junior-software-developer-observability-9517049738

Experience Level Required For Job:
==================================
 - Entry-Level

Education Required For Job: 
===========================
 - Bechelors

Skills Required For Job: 
=========================
Python, Go, Linux, Kubernetes, OpenStack, Juju, Grafana, Debian Packaging, SNAP Software, Distributed Systems, Containers, Virtual Machine, Cloud Native, Ubuntu, Obervability, Monitoring, Cloud Computing, Open Source Software, Debian



Job Requirement:
================

Core Responsibilities:
=======================
We are hiring a Junior developer with a proven track record in Python and/or Go. As part of the Observability team, you will develop a cloud-native monitoring stack that composes best-in-class open-source monitoring tools. The stack is opinionated, resilient, and scalable, providing deep insights out of the box. The user experience is polished and seamless for the end-users, and its administrators will enjoy smooth, lightweight Day 1 and Day 2 operations.

What Agent Says:
================
**Why it fits your profile**  
=============================
- The posting is marked **Entry‑level**, which matches your goal of a junior/python or .NET role.  
- It is a fully remote position, fitting your preference for remote/international work from Karachi.  
- Your skills (Python, C#, SQL, LINQ, Git, basic REST API, FastAPI) and freelance 6‑month experience align with the kind of junior backend work Canonical is looking for.  
- Your projects (FastAPI library API, .NET School Management system) demonstrate the hands‑on experience expected at this level.

**What is missing / potential gap**  
===================================
- The role may involve observability tools (e.g., Prometheus, Grafana, logging pipelines). Your profile lists “basic” REST API and FastAPI experience but does not mention monitoring/observability stacks. If the description requires specific observability tech, you may need to highlight your willingness to learn those tools.


Issues with the Job Post and Agent:
===================================

The main issue is that my current skill set includes Python, C#, SQL, LINQ, Git, basic REST APIs, and FastAPI. However, the job posting requires a much broader range of technologies and skills, such as Containers, Linux, Kubernetes, OpenStack, Juju, and Grafana, which I currently lack experience with.

Another concern is the job's geographical eligibility. The posting states that the role is remote but limited to the EMEA and Americas regions, meaning candidates from Pakistan may not be eligible.



