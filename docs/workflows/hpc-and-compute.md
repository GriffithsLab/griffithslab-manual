---
title: "Remote Compute & Job Submission"
description: "Principal compute platforms (SciNet, CAMH SCC, Google Colab) and lab policy on remote vs. local computation."
tags:
  - hpc
  - drac
  - scinet
  - camh-scc
  - colab
  - compute
visibility: public
---

# Remote Compute & Job Submission

## Purpose

Documents where computational work should run in the lab, which remote platforms to choose first, and how to interact with them day to day.

## Quick Reference

**Compute platform priority**
1. **Default — DRAC (Digital Research Alliance of Canada, formerly Compute Canada), e.g., SciNet:** Use DRAC clusters as the default compute platform for modelling, analysis, and pipelines.
   - **Main exception:** Studies involving **sensitive data** (e.g., restricted clinical/PHI datasets that cannot reside on general DRAC systems).
2. **Secondary options (use sparingly — additional costs):**
   - **CAMH SCC** (Specialized Computing Cluster) — use primarily when required (such as sensitive-data studies) or sparingly otherwise, as it accrues additional costs.
   - **Google Colab** — useful for lightweight prototyping or quick notebook sessions, but paid tiers/compute units accrue additional costs and should be used sparingly.
3. **Cloud dev environments:** **GitHub Codespaces** (for lightweight remote development and documentation/code workflows).

**Recommended usage mode**
- **Primary interface:** **Terminal + `tmux`** over SSH, or **terminal tabs inside JupyterLab** (often driven heavily by AI terminal harnesses).
- **Output review:** Occasionally use **JupyterLab**, **GitHub**, or **Google Drive** to inspect plots, notebooks, summaries, and results.

:::{important} Never Do Computational Work on Local Machines
All modelling, data processing, and neuroimaging pipelines should run on remote compute resources rather than local laptops or desktops.

**Exceptions (hardware interfaces only):**
- Stimulus presentation
- Real-time data streaming / acquisition
- Interactive visualization that requires local hardware acceleration or display
:::

## Details / Steps

### DRAC / SciNet (Default)

*(Account setup, allocations, storage quotas, `tmux` workflows, and Slurm job submission TBD)*

### CAMH SCC (Sensitive Data & Sparing Use)

*(Access, sensitive-data compliance, storage paths, modules, and job submission TBD — internal hostnames/credentials live in `griffithslab-manual-internal`)*

### Google Colab & GitHub Codespaces

*(Cost-conscious usage guidelines, Drive mounting, devcontainers, and reproducibility guidelines TBD)*

## Related Pages

- [Python, Environments, Git & Terminal Setup](./computing-stack.md)
- [Folder Conventions, BIDS & Archiving](./data-management.md)

