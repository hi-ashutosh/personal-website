---
layout: portfolio
title: Research
permalink: /research/
description: Research on multi-armed bandits, generative models for sequential decisions, and transfer learning.
nav: true
nav_order: 2
---

<header class="page-heading">
  <h1>Research</h1>
  <p class="page-lede">I design and analyze learning algorithms for settings where feedback is costly and the space of possible decisions is large.</p>
</header>

<div class="research-index">
  {% assign projects = site.projects | sort: 'portfolio_order' %}
  {% for project in projects %}
    <article class="research-index-row">
      <div class="index-meta">
        <p class="eyebrow">{{ project.area }}</p>
        <p class="card-meta">{{ project.venue }}</p>
      </div>
      <div class="index-copy">
        <h2><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h2>
        <p>{{ project.summary }}</p>
        <div class="action-row">
          <a class="text-link" href="{{ project.url | relative_url }}">Project details <span aria-hidden="true">→</span><span class="visually-hidden"> for {{ project.title }}</span></a>
          <a class="quiet-link" href="{{ project.paper_url }}">Read the paper <span aria-hidden="true">↗</span><span class="visually-hidden"> on {{ project.title }}</span></a>
        </div>
      </div>
    </article>
  {% endfor %}
</div>

<section class="research-next" aria-labelledby="research-next-heading">
  <h2 id="research-next-heading">Current directions</h2>
  <p>I’m exploring how a bandit can use its budget to improve future generative proposals. With noisy rewards, that also means deciding when to try something new, when to remeasure a promising action, and when to use the best action found so far.</p>
</section>
