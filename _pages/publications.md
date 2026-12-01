---
layout: page
permalink: /publications/
title: publications
description: Publications, manuscripts, and technical reports.
years: [2026, 2025, 2023]
nav: true
---
<!-- _pages/publications.md -->
<div class="publications">

{%- for y in page.years %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f papers -q @*[year={{y}}]* %}
{% endfor %}

</div>
