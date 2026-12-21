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
    <p class="hero-advisors">Co-advised by <a href="https://ece.osu.edu/people/shroff.11">Ness B. Shroff</a> and <a href="https://ece.osu.edu/people/eryilmaz.2">Atilla Eryilmaz</a>.</p>
    <div class="hero-bio">
      <p>A broad interest in machine learning brought me to research. Reinforcement learning and online learning drew me to how systems learn from their own decisions. My PhD focuses on multi-armed bandits and how to explore when feedback is limited.</p>
      <p><a href="{{ '/research/best/' | relative_url }}">BeST</a> ranks pretrained classifiers for a new task with few labels. <a href="{{ '/research/ucb-lp-a/' | relative_url }}">UCB-LP-A</a> uses network side observations to guide exploration as action availability changes. <a href="{{ '/research/arc-go/' | relative_url }}">ARC-GO</a> uses discrete diffusion and flow matching to focus exploration in large action spaces.</p>
      <p>I’m now studying how to plan queries that improve future proposals and, when rewards are noisy, how to split a limited budget between trying new actions, remeasuring promising ones, and using the best action found so far.</p>
    </div>
    <div class="hero-links">
      {% include profile-links.liquid %}
    </div>
  </div>
  <figure class="hero-portrait">
    <img src="{{ '/assets/img/ashutosh-soni.jpg' | relative_url }}" alt="Portrait of Ashutosh Soni" width="995" height="1050" fetchpriority="high">
  </figure>
</section>

<section class="home-interests" aria-labelledby="research-interests">
  <h2 id="research-interests">Research interests</h2>
  <ul class="interest-list" role="list">
    <li>Machine learning</li>
    <li>Reinforcement learning</li>
    <li>Online learning</li>
    <li>Sequential decision-making</li>
    <li>Multi-armed bandits</li>
    <li>Exploration and regret analysis</li>
    <li>Discrete generative modeling</li>
    <li>Diffusion and flow matching</li>
    <li>Transfer learning</li>
    <li>Wireless networks</li>
  </ul>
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
