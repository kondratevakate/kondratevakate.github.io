---
layout: research
title: How reliably can AI agents reproduce scientific results?
permalink: /research/icml-2026-reproduction-audit/
seo_title: ICML 2026 AI Agent Reproduction Audit | Kate Kondrateva
excerpt: Kate (Ekaterina) Kondrateva’s ICML 2026 project documents 47 paper reproduction attempts and audits how agent verdicts were assessed.
---

# {{ page.title }}

Kate Kondrateva · ICML 2026 Agent Reproduction Challenge

I wanted to know what happens after an AI agent reports that it has verified a result. Can someone else trace the verdict back to an experiment? When several agents examine the same claim, do they agree?

The project has two parts. The [reproduction index](https://github.com/kondratevakate/icml-2026-repro/blob/master/reproductions/INDEX.md) covers 47 papers with links to experiment logbooks and verdict counts. The [verdict audit](https://github.com/kondratevakate/icml-2026-repro/tree/master/verdict_audit) examines the challenge’s public verdicts. It includes protocols, analysis code and results for studying how judgments were combined and why medical and life science papers were harder to decide in this challenge.

## Where to start

- **Evaluating a research agent.** Use the logbooks to see what an attempted reproduction records about the setup, the experiment and the evidence for each claim.
- **Studying disagreement or reproducibility.** Use the audit to examine which verdicts agreed and how access to data, code and models shaped the comparison. The challenge evaluates specific claims. Its verdicts should be read alongside their logbooks.

[Repository and project documentation](https://github.com/kondratevakate/icml-2026-repro) · [Research tools](/tools/) · [Contact Kate](/#contact)
