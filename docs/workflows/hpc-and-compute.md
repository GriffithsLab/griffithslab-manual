---
title: "Remote Compute & Job Submission"
description: "Principal compute platforms (SciNet, CAMH SCC, Google Colab) and lab policy on remote vs. local computation."
tags:
  - hpc
  - scinet
  - camh-scc
  - colab
  - compute
visibility: public
---

# Remote Compute & Job Submission

## Purpose

Documents where computational work should run in the lab and establishes the boundary between remote compute and local machines.

## Quick Reference

**Principal compute resources**
- **SciNet** (University of Toronto / Digital Research Alliance of Canada HPC)
- **CAMH SCC** (Specialized Computing Cluster)
- **Google Colab** (interactive notebooks, lightweight prototyping, GPU/TPU sessions)
- **GitHub Codespaces** (cloud development environments and lightweight remote compute)

**Core policy: Never do computational work on local machines**
- All modelling, data processing, and neuroimaging pipelines should run on remote compute resources (SciNet, CAMH SCC, Google Colab, or GitHub Codespaces), accessed via SSH remotes / Jupyter / job schedulers.
- **Exceptions (hardware interfaces only):**
  - Stimulus presentation
  - Real-time data streaming / acquisition
  - Interactive visualization that requires local hardware acceleration or display

## Details / Steps

### SciNet

*(Account setup, allocations, storage quotas, and Slurm job submission TBD)*

### CAMH SCC

*(Access, storage paths, modules, and job submission TBD — internal hostnames/credentials live in `griffithslab-manual-internal`)*

### Google Colab & GitHub Codespaces

*(When to use Colab or Codespaces vs. HPC clusters, Drive mounting, devcontainers, and reproducibility guidelines TBD)*

## Related Pages

- [Python, Environments, Git & Terminal Setup](./computing-stack.md)
- [Folder Conventions, BIDS & Archiving](./data-management.md)

