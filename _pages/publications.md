---
layout: page
permalink: /publications/
title: publications
description: Publications in reverse chronological order, grouped by year.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

{% assign scholar_date = site.data.citations.metadata.last_updated %}
{% if scholar_date and site.data.socials.scholar_userid %}
<p class="citation-snapshot">
  <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid | url_encode }}">Google Scholar</a> citation counts as of
  <time datetime="{{ scholar_date | escape }}">{{ scholar_date | date: "%B %-d, %Y" }}</time>.
</p>
{% endif %}

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
