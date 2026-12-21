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
      <p>I started my PhD with a broad interest in machine learning. Reinforcement learning and online learning introduced me to problems where each choice shapes what a system can learn next. That led me to multi-armed bandits, where I study how to choose what to try when feedback is limited.</p>
      <p>I first worked on transfer learning. If you have several pretrained classifiers and only a small labeled dataset for a new task, how do you tell which model will transfer well? With <a href="{{ '/research/best/' | relative_url }}">BeST</a>, we use their prediction scores to shortlist candidates without training a separate transfer model for each one.</p>
      <p>I then studied two extensions of the classical bandit setting that prior work often treated separately. <em>Side observations</em> let one choice reveal information about other actions, while <em>stochastic availability</em> means the available choices change at random from round to round. In routing, that means measuring an open route can still teach you about a closed one if the two share links. With <a href="{{ '/research/ucb-lp-a/' | relative_url }}">UCB-LP-A</a>, we use linear programming to decide which available actions to sample so that the feedback helps across different sets of choices.</p>
      <p>More recently, I’ve studied how to explore when there are far more actions than we can afford to try. A five-movie recommendation, for example, is one choice among millions of possible slates. In <a href="{{ '/research/arc-go/' | relative_url }}">ARC-GO</a>, we use observed rewards to train a generator based on discrete diffusion or flow matching. The bandit adapts where it samples, focusing near promising actions while retaining opportunities to search more widely.</p>
      <p>I’m now studying how to plan a fixed number of evaluations so that what we learn early improves the model’s later proposals. When repeated trials can give different rewards, I’m also asking how to divide that budget between discovering new options, checking promising ones again, and choosing the best option found so far.</p>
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
