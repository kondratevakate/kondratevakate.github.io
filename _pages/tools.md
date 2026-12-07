---
title: "Research Tools"
permalink: /tools/
excerpt: "Tools for checking research citations, reviewing reproduction evidence, and benchmarking brain MRI measurements."
author_profile: true
---

Start with the task you need to do. The repositories below include tools you can run, research artifacts you can inspect, and reference collections. They are not clinical decision-support tools.

## Check a bibliography

**[bib-verify](https://github.com/kondratevakate/bib-verify)** · CLI and Claude Code skill · MIT

Use it to flag suspect BibTeX entries and compare citation metadata against bibliographic databases. From a clone of the repository, run:

```sh
python skills/bib-verify/scripts/verify_bib.py refs.bib --offline --json
```

This reports heuristic flags without network calls. Run without `--offline` to query external databases. A verified reference is not evidence that the paper supports a particular claim. [Cite the tool](https://doi.org/10.5281/zenodo.20511184).

## Review a reproduction logbook

**[repro-judge](https://github.com/kondratevakate/repro-judge)** · CLI · MIT

Given a logbook and a list of claims, it produces a text-based assessment of the reported reproduction evidence. It does not rerun the experiment or independently verify the numbers. The default workflow requires a Hugging Face account and inference credits. Use only public logbooks or material cleared for the inference provider; never send patient-level data.

## Inspect agentic reproduction attempts

**[ICML 2026 reproduction audit](https://github.com/kondratevakate/icml-2026-repro)** · Research artifacts · MIT code, CC BY 4.0 project text and aggregate results

Start with the [index of 47 reproduction attempts](https://github.com/kondratevakate/icml-2026-repro/blob/master/reproductions/INDEX.md). Use the verdict audit to inspect how reported outcomes were evaluated. Follow the individual project terms for third-party material.

## Find AI Scientist systems and benchmarks

**[AI Scientist evidence map](https://github.com/kondratevakate/ai-scientist)** · Reference collection · CC0 for the original compilation

Start with the [review matrix](https://github.com/kondratevakate/ai-scientist/blob/main/survey/synthesis/review-matrix.md) to compare systems, evaluations, and evidence. This is a research index, not an agent you can install. Third-party materials retain their own terms.

## Benchmark brain MRI measurements

**[Brain MRI segmentation reproducibility](https://github.com/kondratevakate/brain-mri-segmentation-midl)** · Manuscript source, figures and [companion analysis code](https://github.com/kondratevakate/brain-mri-segmentation)

Start with the example figure to see how hippocampus and amygdala measurements vary across scanners and pipelines in an illustrative participant. Check the providers' terms before obtaining data or reusing materials.

**[MRI deep learning tools](https://github.com/kondratevakate/mri-deep-learning-tools)** · Curated reference collection · CC BY 4.0 for the collection

Use it to find MRI preprocessing, segmentation and deep-learning tools. Check the license of each linked project separately.
