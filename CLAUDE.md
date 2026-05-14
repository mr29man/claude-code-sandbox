# CLAUDE.md

This file guides Claude Code's behavior in this repository.

## Project Overview

This is a personal sandbox for learning and experimenting with Claude Code. It is not a production codebase — the primary purpose is exploration, prototyping, and building familiarity with agentic AI-assisted development.

The owner works in **marketing analytics and data science**, so experiments will frequently involve data manipulation, analysis pipelines, visualization, and automation of analytics workflows.

## Goals

- Learn Claude Code features hands-on (agentic tasks, file editing, shell commands, etc.)
- Prototype small scripts and tools relevant to marketing analytics and data science
- Explore integrations with data tools (SQL, Python data stack, APIs, dashboards)
- Build intuition for what Claude Code does well and where it needs guidance

## Tech Stack

Expected tools and languages in this sandbox:

- **Python** — primary language for data science and automation
- **SQL** — ad hoc queries, data modeling experiments
- **pandas / polars** — data manipulation
- **matplotlib / seaborn / plotly** — visualization
- **Jupyter notebooks** — exploratory analysis
- **dbt** — possible analytics engineering experiments
- **APIs** — marketing platform APIs (GA4, Meta Ads, etc.)
- **Shell scripting** — lightweight automation

No rigid framework is imposed. Stack choices are per-experiment.

## Conventions

- Keep experiments self-contained in subdirectories (e.g., `experiments/pandas-joins/`)
- Prefer short, readable scripts over complex abstractions — this is a sandbox, not a library
- Use `.env` files for secrets and API keys; never commit them
- Add a brief comment at the top of each script describing what it does
- Prefer `requirements.txt` or inline dependency comments over full package management setup

## What to Avoid

- Do not commit secrets, API keys, or credentials under any circumstances
- Do not install packages globally or modify system Python environments without asking
- Do not create large generated output files (CSVs, model artifacts) inside the repo
- Do not add boilerplate CI/CD, Dockerfiles, or production infrastructure — this is a sandbox
- Do not over-engineer: a working 20-line script beats a well-architected 200-line one here
- Do not assume a specific cloud provider or data warehouse without confirming first
