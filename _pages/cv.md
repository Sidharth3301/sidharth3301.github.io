---
layout: page
permalink: /cv/
title: cv
description: The short version. The PDF has full details, coursework, and more.
nav: true
---
{% assign cv = site.data.cv %}

<div class="cv-actions">
  <a class="cv-btn" href="{{ '/assets/pdf/sidharth_cv_2026.pdf' | relative_url }}"><i class="fas fa-file-pdf"></i> Full CV (PDF)</a>
  <a class="cv-btn cv-btn-outline" href="mailto:{{ site.email }}"><i class="fas fa-envelope"></i> Email</a>
  <a class="cv-btn cv-btn-outline" href="https://scholar.google.com/citations?user={{ site.scholar_userid }}"><i class="ai ai-google-scholar"></i> Scholar</a>
  <a class="cv-btn cv-btn-outline" href="https://github.com/{{ site.github_username }}"><i class="fab fa-github"></i> GitHub</a>
</div>

<div class="cv">
  <section class="cv-section">
    <h2><i class="fas fa-crosshairs"></i> focus</h2>
    <div class="cv-chips">
      {%- for i in cv.interests %}<span class="cv-chip"><i class="{{ i.icon }}"></i> {{ i.text }}</span>{% endfor -%}
    </div>
  </section>
  <section class="cv-section"><h2><i class="fas fa-briefcase"></i> experience</h2>{% include cv/entries.html items=cv.experience %}</section>
  <section class="cv-section publications cv-pubs"><h2><i class="fas fa-book-open"></i> publications</h2>{% bibliography -f papers %}</section>
  <section class="cv-section"><h2><i class="fas fa-graduation-cap"></i> education</h2>{% include cv/entries.html items=cv.education %}</section>
  <section class="cv-section"><h2><i class="fas fa-code-branch"></i> selected projects</h2>{% include cv/entries.html items=cv.projects %}</section>
  <section class="cv-section"><h2><i class="fas fa-chalkboard-teacher"></i> teaching</h2>{% include cv/entries.html items=cv.teaching %}</section>
  <section class="cv-section"><h2><i class="fas fa-trophy"></i> awards</h2>{% include cv/entries.html items=cv.awards %}</section>
  <section class="cv-section">
    <h2><i class="fas fa-tools"></i> skills</h2>
    <div class="cv-skills">
      {%- for s in cv.skills %}
      <div class="cv-skill"><span class="cv-skill-label"><i class="{{ s.icon }}"></i> {{ s.label }}</span><span>{{ s.text }}</span></div>
      {%- endfor %}
    </div>
  </section>
</div>
