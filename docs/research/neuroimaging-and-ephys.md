---
title: "EEG, fNIRS, TMS & MRI Overview"
description: "Overview of experimental neuroimaging, electrophysiology, optical imaging, and brain stimulation modalities used in the lab."
tags:
  - eeg
  - fnirs
  - dot
  - tms
  - mri
visibility: public
---

# EEG, fNIRS, TMS & MRI Overview

## Purpose

## Quick Reference

- **TMS & stimulation-evoked responses:** See foundational work by Massimini, Ilmoniemi, Rogasch, Momi, and Zrenner in [Foundational Papers & Primers](./reading-list.md#brain-stimulation-background).
- **Stimulation-induced plasticity:** See work and frameworks by Fung, Wilson, Ma, Chindemi, Shouval, BCM theory, and Huang in [Foundational Papers & Primers](./reading-list.md#brain-stimulation-background).
- **fNIRS & Diffuse Optical Tomography (DOT):** See work by Culver, Eggebrecht, Dehghani, Cooper, and Delaire in [Foundational Papers & Primers](./reading-list.md#fnirs-diffuse-optical-tomography-dot).
- **Lab papers & talks:** [grifflab.com](https://www.grifflab.com/)

## Details / Steps

### Neuroimaging Analytics Essentials

**Mandatory hands-on walkthroughs**
- Go through the **entire documentation example gallery** for both:
  - [Nilearn Examples](https://nilearn.github.io/stable/auto_examples/index.html) (fMRI / MRI statistical learning, connectivity, plotting)
  - [MNE-Python Examples](https://mne.tools/stable/auto_examples/index.html) (EEG / MEG preprocessing, source localization, time–frequency, evoked responses)

**Core analytical concepts**
- **Statistical Parametric Mapping (SPM) & Mass Univariate Analysis:** Voxel-wise / vertex-wise / channel-wise general linear models (GLMs), statistical maps, and multiple-comparisons correction.
- **Diffusion MRI (dMRI) Tractography:** Reconstructing white-matter **streamlines** and deriving whole-brain **structural connectivity matrices** (connectomes) for whole-brain modelling.

## Related Pages

- [Foundational Papers & Primers](./reading-list.md)
- [Core Models & Key Codebases](./whole-brain-modelling.md)
- [Python, Environments, Git & Terminal Setup](../workflows/computing-stack.md)


