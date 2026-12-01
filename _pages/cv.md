---
layout: page
permalink: /cv/
title: cv
description: Research and engineering experience. Last updated November 2026.
nav: true
---
{% assign cv = site.data.cv %}

<div class="cv-actions">
  <a class="cv-btn" href="{{ '/assets/pdf/sidharth_cv_2026.pdf' | relative_url }}"><i class="fas fa-file-pdf"></i> Download PDF</a>
  <a class="cv-btn cv-btn-outline" href="mailto:{{ site.email }}"><i class="fas fa-envelope"></i> {{ site.email }}</a>
</div>

<div class="cv">
  <section class="cv-section"><h2>research interests</h2>{% include cv/lines.html items=cv.interests %}</section>
  <section class="cv-section"><h2>education</h2>{% include cv/entries.html items=cv.education %}</section>
  <section class="cv-section publications"><h2>publications</h2>{% bibliography -f papers %}</section>
  <section class="cv-section"><h2>research experience</h2>{% include cv/entries.html items=cv.research %}</section>
  <section class="cv-section"><h2>industry experience</h2>{% include cv/entries.html items=cv.industry %}</section>
  <section class="cv-section"><h2>selected projects</h2>{% include cv/entries.html items=cv.projects %}</section>
  <section class="cv-section"><h2>teaching</h2>{% include cv/entries.html items=cv.teaching %}</section>
  <section class="cv-section">
    <h2>awards &amp; activities</h2>
    {%- for a in cv.awards %}
    <div class="cv-entry">
      <div class="cv-entry-head"><div class="cv-entry-title">{{ a.title }}</div><div class="cv-entry-meta">{{ a.date }}</div></div>
      <div class="cv-award-text">{{ a.text }}</div>
    </div>
    {%- endfor %}
  </section>
  <section class="cv-section"><h2>relevant coursework</h2>{% include cv/lines.html items=cv.coursework %}</section>
  <section class="cv-section"><h2>skills</h2>{% include cv/lines.html items=cv.skills %}</section>
</div>
