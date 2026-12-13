---
layout: research
permalink: /
title: AI research for MRI calibration and metrology
excerpt: Kate Kondrateva, PhD, publishes as Ekaterina Kondrateva. Research on brain MRI reproducibility, physical phantoms and magnetic field stability.
redirect_from: [/about/, /about.html]
---
<header class="hero">
<img src="/images/{{ site.author.avatar }}" alt="Kate Kondrateva" width="720" height="1080">
<div>
<h1>Kate Kondrateva<small>, PhD</small></h1>
<p class="note">kon-dra-<strong>TEH</strong>-va · Dubai, UAE<br>I publish as Ekaterina Kondrateva.</p>
<h2>AI research for MRI calibration and metrology</h2>
<p class="sub">MRI physics, physical phantoms and magnetic field stability</p>
<p>In our <a href="/publication/mri-reproducibility/">brain MRI study</a>, volume estimates for some small brain regions varied by as much as 7 to 8% even on repeat scans. When a scan suggests a change of 5%, how much comes from the person, the scanner or the software?</p>
<div class="links"><a href="mailto:ekaterina.kondrateva@maastrichtuniversity.nl">Email</a><a href="{{ site.author.googlescholar }}">Google Scholar</a><a href="{{ site.author.orcid }}">ORCID</a><a href="https://github.com/kondratevakate">GitHub</a><a href="https://www.linkedin.com/in/kondratevakate/">LinkedIn</a><a href="/cv/">Short CV</a></div>
</div>
</header>

<section class="row">
<h2>Current research</h2>
<div>
<h3>What can a phantom tell us about a brain scan?</h3>
<p>A phantom is an object with known properties that we can scan repeatedly. I study when a measurement error we see in a phantom can help us estimate the error in a human scan. This is the question behind my research programme, the Distributed Medical Instrument Observatory (DMIO).</p>
<a href="/brain-mri/">Explore the MRI research and datasets</a>
</div>
</section>

<section class="row">
<h2>Selected work</h2>
<div>
{% assign papers = site.publications | sort: 'year' | reverse %}
{% for paper in papers limit:2 %}
<article><span class="note">{{ paper.short }} · {{ paper.year }}</span>
<h3><a href="{{ paper.url }}">{{ paper.question }}</a></h3>
<p>{{ paper.excerpt }}</p></article>
{% endfor %}
<article><span class="note">Research software</span>
<h3><a href="/tools/">How can we check an AI research agent’s work?</a></h3>
<p>I build tools to flag suspect citations and compare claims in reproduction reports with the experiments researchers recorded.</p></article>
<a href="/publications/">Browse publications and citations</a>
</div>
</section>

<section class="row" id="contact">
<h2>Work with me</h2>
<div>
<p><strong>Imaging teams and manufacturers.</strong> If you are changing a scanner or protocol, I can help design a study to check which measurements remain comparable before and after the change.</p>
<p><strong>Research groups and R&amp;D teams.</strong> I am open to research roles and joint grant proposals. I can lead the evaluation of imaging models across sites, from choosing reference measurements to writing reproducible analysis code.</p>
<p><strong>Standards and regulatory science.</strong> I would like to work with groups defining how to report uncertainty and what evidence is needed to compare MRI biomarkers across scanners.</p>
<a href="mailto:ekaterina.kondrateva@maastrichtuniversity.nl">ekaterina.kondrateva@maastrichtuniversity.nl</a>
</div></section>
