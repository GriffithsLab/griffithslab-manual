---
title: "Python, Environments, Git & Terminal Setup"
description: "Core scientific computing tools and daily environment essentials for the lab."
tags:
  - computing
  - python
  - jupyter
  - git
  - github
  - linux
  - ssh
  - colab
  - codespaces
  - ai-harnesses
visibility: public
---

# Python, Environments, Git & Terminal Setup

## Purpose

Defines the core scientific computing toolkit every lab member should be comfortable with before running analyses or simulations.

## Quick Reference

**Core essentials**
- **Python** and reproducible environment management
- **Jupyter** (notebooks / JupyterLab on remote compute, Colab, or Codespaces)
- **Git + GitHub** (version control, branching, pull requests, code review)
- **Linux command line** (shell navigation, scripting, process management)
- **SSH remotes** (connecting to and developing on remote clusters, e.g., VS Code Remote-SSH, `tmux`, port forwarding)
- **Cloud dev & notebook environments:** **Google Colab** and **GitHub Codespaces**
- **AI CLI & coding harnesses:** **Antigravity**, **Claude Code**, **Codex**, **OpenCode**

:::{important} Compute Rule
Do **not** run computational work on local laptops/desktops—use remote compute resources (DRAC/SciNet by default; see [Remote Compute & Job Submission](./hpc-and-compute.md)).
:::

**Recommended usage mode**
- Work primarily in **terminal + `tmux`** or **terminal tabs inside JupyterLab** (increasingly driven via AI terminal harnesses).
- Use **JupyterLab**, **GitHub**, or **Google Drive** occasionally to review rendered outputs, figures, and reports.

## Details / Steps

### General Project Workflow

1. **Create a repository** under the [`GriffithsLab`](https://github.com/GriffithsLab) GitHub organization.
2. **Clone to your remote work location** (e.g., SciNet / DRAC, or CAMH SCC for sensitive-data studies).
3. **Do the computational work remotely** (often heavily driven by terminal AI harnesses inside `tmux` or JupyterLab terminal tabs).
4. **Push summaries and results to GitHub** as and when they are updated (keeping raw/sensitive data out of Git).
5. **Write summary reports in GitHub repo docs** (e.g., Markdown docs inside the repository) and **link to them from GitHub Project boards** so progress and results stay easy to track and review.

### Essential Skills & Setup

- **Python & Jupyter** *(setup details TBD)*
- **Git & GitHub** *(branching conventions, PR workflow, repo docs, GitHub Project boards, SSH keys TBD)*
- **Linux Command Line & Shell** *(cheat sheet & conventions TBD)*
- **Using SSH Remotes & `tmux`** *(SSH config, keys, `tmux`, and JupyterLab terminal tabs TBD)*
- **Google Colab & GitHub Codespaces** *(when to use each, cost awareness, devcontainer setup, and reproducibility guidelines TBD)*
- **AI Harnesses (Antigravity, Claude Code, Codex, OpenCode)** *(recommended setup, security boundaries, and usage guidelines TBD)*

## Related Pages

- [Remote Compute & Job Submission](./hpc-and-compute.md)
- [Folder Conventions, BIDS & Archiving](./data-management.md)
- [EEG, fNIRS, TMS & MRI Overview](../research/neuroimaging-and-ephys.md)

