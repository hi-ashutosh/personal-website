---
layout: portfolio
title: About
permalink: /
nav: true
nav_order: 1
---

<section class="home-hero" aria-labelledby="home-name">
  <div class="hero-copy">
    <p class="eyebrow hero-affiliation">The Ohio State University</p>
    <h1 id="home-name">Ashutosh Soni</h1>
    <p class="hero-role">Fifth-year PhD student in Electrical &amp; Computer Engineering</p>
    <p class="hero-summary">I study how to make good sequential decisions with limited feedback. My current work uses generative models to guide exploration in action spaces too large to search exhaustively.</p>
    <p class="hero-advisors">Co-advised by <a href="https://ece.osu.edu/people/shroff.11">Ness B. Shroff</a> and <a href="https://ece.osu.edu/people/eryilmaz.2">Atilla Eryilmaz</a>.</p>
    <div class="hero-links">
      {% include profile-links.liquid %}
    </div>
  </div>
  <figure class="hero-portrait">
    <img src="{{ '/assets/img/ashutosh-soni.jpg' | relative_url }}" alt="Portrait of Ashutosh Soni" width="995" height="1050" fetchpriority="high">
  </figure>
</section>

<section class="home-research" aria-labelledby="selected-research">
  <div class="section-heading">
    <h2 id="selected-research">Selected research</h2>
    <a class="text-link" href="{{ '/research/' | relative_url }}">All research <span aria-hidden="true">→</span></a>
  </div>
  {% assign projects = site.projects | sort: 'portfolio_order' %}
  {% assign featured = projects | where: 'portfolio_order', 1 | first %}
  {% include featured-research.liquid project=featured %}
  <div class="research-grid">
    {% for project in projects offset: 1 %}
      {% include research-card.liquid project=project %}
    {% endfor %}
  </div>
</section>

<section class="home-updates" aria-labelledby="recent-updates">
  <div class="section-heading">
    <h2 id="recent-updates">Recent updates</h2>
  </div>
  {% assign updates = site.data.updates | sort: 'date' | reverse %}
  <ul class="update-list" role="list">
    {% for update in updates limit: 3 %}
      {% assign display_date = update.date | slice: 0, 7 | append: '-01' | date: '%B %Y' %}
      <li>
        <time datetime="{{ update.date }}">{{ display_date }}</time>
        {{ update.text | markdownify }}
      </li>
    {% endfor %}
  </ul>
</section>
