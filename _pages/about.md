---
layout: research
permalink: /
title: AI for scientific research, safety and robustness
seo_title: Kate Kondrateva (Ekaterina Kondrateva) | AI Research Agents and Robustness
excerpt: Kate Kondrateva studies AI agents for science, experiment reproducibility, citation verification and model robustness. She publishes as Ekaterina Kondrateva.
redirect_from: [/about/, /about.html]
---
<header class="hero">
<img src="/images/{{ site.author.avatar }}" alt="Kate Kondrateva" width="720" height="1080">
<div>
<h1>Kate Kondrateva<small>, PhD</small></h1>
<p class="note">kon-dra-<strong>TEH</strong>-va · Dubai, UAE<br>I publish as Ekaterina Kondrateva.</p>
<h2>AI for scientific research, safety and robustness</h2>
<p class="sub">Research agents, reproducible experiments and model evaluation</p>
<p>I build and evaluate AI agents for scientific research. I study whether agents can reproduce published experiments, whether their citations support their conclusions, and how reliable those conclusions are when the data or methods change.</p>
<div class="links"><a href="mailto:ekaterina.kondrateva@maastrichtuniversity.nl">Email</a><a href="{{ site.author.scholar_search }}">Search Google Scholar</a><a href="{{ site.author.orcid }}">ORCID</a><a href="https://github.com/kondratevakate">GitHub</a><a href="https://www.linkedin.com/in/kondratevakate/">LinkedIn</a><a href="/cv/">Short CV</a><a href="#contact">Work with me</a></div>
</div>
</header>

<section class="row">
<h2>Current research</h2>
<div>
<article>
<h3>AI agents for scientific research</h3>
<p>Can an agent run a computational experiment and leave enough evidence for someone else to reproduce it? My <a href="/research/icml-2026-reproduction-audit/">ICML 2026 project</a> includes 47 reproduction records and an audit of how agents’ verdicts were assessed.</p>
</article>
<article>
<h3>AI safety and robustness</h3>
<p>How do we catch a confident conclusion when the experiment or citation does not support it? I build tools for <a href="/tools/">checking citations and reviewing reproduction evidence</a>. I am interested in whether those checks still work when the task, dataset or model changes.</p>
</article>
</div>
</section>

<section class="row">
<h2>Selected work</h2>
<div>
<article><span class="note">Ongoing research programme</span>
<h3><a href="/brain-mri/">MRI reproducibility and calibration</a></h3>
<p>Brain MRI is where I have studied these measurement questions in practice. In the Distributed Medical Instrument Observatory (DMIO), I ask when physical phantoms can help distinguish changes in the scanner from changes in the person or software.</p></article>
{% assign papers = site.publications | sort: 'year' | reverse %}
{% for paper in papers limit:2 %}
<article{% if paper.figure %} class="featured-paper"{% endif %}>
<div><span class="note">{{ paper.short }} · {{ paper.year }}</span>
<h3><a href="{{ paper.url }}">{{ paper.question }}</a></h3>
<p>{{ paper.excerpt }}</p></div>
{% if paper.figure %}{% include publication-figure.html paper=paper %}{% endif %}
</article>
{% endfor %}
<a href="/publications/">Browse publications and citations</a>
</div>
</section>

<section class="row" id="contact">
<h2>Work with me</h2>
<div>
<p><strong>Research groups and R&amp;D teams.</strong> I would like to hear from people studying how AI agents run experiments and decide what counts as evidence. I am open to research roles and joint grant proposals. If you are working on a related question, send me a paper, a dataset or an evaluation you are designing.</p>
<p><strong>Imaging teams and manufacturers.</strong> If you are changing a scanner or protocol, I can help design a study to check which measurements remain comparable before and after the change.</p>
<p><strong>Standards and regulatory science.</strong> I would like to work with groups defining how to report uncertainty and what evidence is needed to compare MRI biomarkers across scanners.</p>
<a href="mailto:ekaterina.kondrateva@maastrichtuniversity.nl">ekaterina.kondrateva@maastrichtuniversity.nl</a>
</div></section>
