---
layout: portfolio
permalink: /cv/
title: CV
description: Education, teaching, and research skills of Ashutosh Soni.
nav: true
nav_order: 4
---

{% assign cv = site.data.cv.cv %}

<header class="page-heading">
  <h1>Curriculum vitae</h1>
  <p class="page-lede">{{ cv.name }} · Electrical &amp; Computer Engineering</p>
  <a class="text-link" href="mailto:{{ cv.email }}">{{ cv.email }}</a>
</header>

<div class="cv-sections">
  <section class="cv-section" aria-labelledby="cv-education">
    <h2 id="cv-education">Education</h2>
    {% for school in cv.sections.Education %}
      <div class="cv-entry">
        <div class="cv-entry-heading">
          <h3>{{ school.institution }}</h3>
          <p class="card-meta">{{ school.date }}</p>
        </div>
        <p>{{ school.degree }}, {{ school.area }} <span class="cv-location">· {{ school.location }}</span></p>
        {% for highlight in school.highlights %}
          {{ highlight | markdownify }}
        {% endfor %}
      </div>
    {% endfor %}
  </section>

  <section class="cv-section" aria-labelledby="cv-teaching">
    <h2 id="cv-teaching">Teaching</h2>
    {% for role in cv.sections.Teaching %}
      <div class="cv-entry">
        <h3>{{ role.position }}</h3>
        <p>{{ role.company }} <span class="cv-location">· {{ role.location }}</span></p>
        <p>{{ role.summary }}</p>
      </div>
    {% endfor %}
  </section>

  <section class="cv-section" aria-labelledby="cv-skills">
    <h2 id="cv-skills">Research skills</h2>
    <dl class="skill-list">
      {% for skill in cv.sections.Skills %}
        <div>
          <dt>{{ skill.label }}</dt>
          <dd>{{ skill.details }}</dd>
        </div>
      {% endfor %}
    </dl>
  </section>

  <section class="cv-section" aria-labelledby="cv-publications">
    <h2 id="cv-publications">Publications</h2>
    <a class="text-link" href="{{ '/publications/' | relative_url }}">View full publication list <span aria-hidden="true">→</span></a>
  </section>
</div>
