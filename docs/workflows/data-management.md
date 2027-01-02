---
title: "Folder Conventions, BIDS & Archiving"
description: "Project organization, GitHub-based summary reporting, data placement boundaries, BIDS conventions, and archiving."
tags:
  - data-management
  - github
  - bids
  - project-workflow
  - sensitive-data
visibility: public
---

# Folder Conventions, BIDS & Archiving

## Purpose

Defines how lab projects, code, summary results, and datasets are organized across GitHub, remote compute clusters, and shared storage.

## Quick Reference

**General project approach**
1. Create a GitHub repository under the [`GriffithsLab`](https://github.com/GriffithsLab) organization.
2. Clone the repository to your remote compute location (e.g., DRAC / SciNet).
3. Run analyses and development remotely (typically via terminal + `tmux` / JupyterLab terminal tabs and terminal AI harnesses).
4. Push code, lightweight results, and updated summaries back to GitHub regularly.
5. Maintain **summary reports inside GitHub repo docs** and **link to them in GitHub Project boards** (using JupyterLab, GitHub, or Google Drive occasionally to review outputs).

**Sensitive data boundary**
- Studies involving **sensitive data** are an exception to the default DRAC/SciNet workflow and must stay on approved institutional infrastructure (e.g., CAMH SCC). Never commit raw sensitive/clinical data to GitHub repositories.

## Details / Steps

### Repository Structure & Summary Reports

*(Standard repo layout, `docs/` summary report templates, and GitHub Project board linking conventions TBD)*

### BIDS & Dataset Organization

*(BIDS directory conventions, derivatives, and naming standards TBD)*

### Archiving & Long-Term Storage

*(Project archiving, Google Drive / institutional storage, and handoff checklists TBD)*

## Related Pages

- [Python, Environments, Git & Terminal Setup](./computing-stack.md)
- [Remote Compute & Job Submission](./hpc-and-compute.md)
- [Wrapping Up & Handover Checklist](../onboarding/offboarding.md)

