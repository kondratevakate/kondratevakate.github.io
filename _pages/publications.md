---
layout: research
title: Selected publications
permalink: /publications/
excerpt: Papers by Ekaterina Kondrateva on MRI measurement error, brain tumour segmentation and 3D neural networks.
---
<h1>Selected publications</h1>
<p>I publish as Ekaterina Kondrateva. See <a href="{{ site.author.googlescholar }}">Google Scholar</a> for the full list.</p>
{% assign papers = site.publications | sort: 'year' | reverse %}
{% for paper in papers %}
<article{% if paper.figure %} class="featured-paper"{% endif %}>
<div>
<span class="note">{{ paper.short }} · {{ paper.year }}</span>
<h2 class="paper-title"><a href="{{ paper.url }}">{{ paper.title }}</a></h2>
<p class="note">{{ paper.authors | join: ", " }}</p>
<p>{{ paper.excerpt }}</p>
<div class="links"><a href="{{ paper.source }}">Published article</a><a href="{{ paper.open }}">{{ paper.label }}</a><a href="{{ paper.url }}#citation">BibTeX</a></div>
</div>
{% if paper.figure %}{% include publication-figure.html paper=paper %}{% endif %}
</article>
{% endfor %}
