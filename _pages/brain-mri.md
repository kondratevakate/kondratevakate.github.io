---
title: "Brain MRI Research"
permalink: /brain-mri/
excerpt: "Brain MRI benchmarks, code, and dataset indexes for reproducible segmentation, imaging biomarkers, and cross-site validation."
layout: research
---

# {{ page.title }}

How much of a change on a brain scan reflects biology, and how much reflects the scanner or analysis pipeline? This collection brings together my work on that question and resources for studying it.

My [doctoral thesis on robust 3D networks](/publication/brain-mri-thesis/) gives an overview of this research.

## Segmentation and biomarker reliability

- **Brain tissue segmentation across scanners.** Start with the [MIDL 2026 paper](https://proceedings.mlr.press/v315/kondrateva26a.html), then see the [manuscript and figures](https://github.com/kondratevakate/brain-mri-segmentation-midl) and [companion analysis code](https://github.com/kondratevakate/brain-mri-segmentation). No explicit code license was found in the companion repository. The JMLR/MIDL template notice does not license the research materials.
- **[FaceAge to BrainAge](https://github.com/kondratevakate/faceage-to-brainage).** Research on face age and brain age from the same structural MRI, with longitudinal robustness and quality control. Read the [project documentation](https://kondratevakate.github.io/faceage-to-brainage/). No explicit repository license was found.

## Methods and visualization

- **[MRI Deep Learning Tools](https://github.com/kondratevakate/mri-deep-learning-tools).** A curated starting point for MRI preprocessing, segmentation, and model selection. The collection is CC BY 4.0; linked projects have their own licenses.
- **[Your Brain MRI Visualization](https://github.com/kondratevakate/your-brain-mri-visualization).** Turn FreeSurfer outputs into 3D visualizations in Blender. MIT for the repository code.
- **[MRI Domain Adaptation](https://github.com/kondratevakate/mri-domain-adaptation).** Structural MRI encoding on HCP and ABIDE with different preprocessing levels. Apache-2.0 for the repository code.
- **[3D Deformable Convolutions](https://github.com/kondratevakate/3d-deformable-convolutions).** Research implementation for 3D MRI classification. [Read the ICMLA 2019 paper](https://arxiv.org/abs/1911.01898). No explicit code license was found.
- **[fMRI Fader Net](https://github.com/kondratevakate/fmri-fader-net).** Domain adaptation on ABIDE-II. [Read the paper preprint](https://arxiv.org/abs/2010.07233). No explicit code license was found.

## Dataset discovery

- **[Brain Encoder Datasets](https://github.com/kondratevakate/brain-encoder-datasets).** An index of datasets for fMRI encoding research. MIT for the repository; dataset access and reuse terms vary.
- **[multiBrain](https://github.com/kondratevakate/multiBrain).** A forked index of repeat scans, traveling-subject cohorts and test–retest datasets. Check the original dataset access and reuse terms. No explicit license was found for the fork.

Research resources only. A public repository does not imply permission to reuse its code, data, weights, or manuscript.
