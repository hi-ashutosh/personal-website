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
      <p>I work on machine learning, with a focus on reinforcement learning and online learning. Most of my PhD research is on multi-armed bandits. I study how to choose what to try next when feedback is limited.</p>
      <p>My first project was in transfer learning. I studied how to choose a pretrained classifier for a new task when only a few labels are available. We developed <a href="{{ '/research/best/' | relative_url }}">BeST</a> to rank candidates from their predictions on those examples, without fitting a transfer model for each one. In <a href="{{ '/research/ucb-lp-a/' | relative_url }}">UCB-LP-A</a>, we combined two bandit features often studied separately. Side observations let one choice reveal information about others, and stochastic availability means the choices change at random. For example, an open route can reveal delays on links it shares with a closed route. We use linear programming to choose which available actions to sample so those measurements can help with later choices.</p>
      <p>In <a href="{{ '/research/arc-go/' | relative_url }}">ARC-GO</a>, we studied bandits with too many actions to evaluate one by one. Even 50 movies give you more than two million possible sets of five, and each recommendation gives feedback on only one of them. We train a generator with discrete diffusion or flow matching, giving more weight to actions that earned higher rewards. The policy decides when to sample near promising actions and when to search the full space.</p>
      <p>I’m now studying how to plan evaluations so early results improve the generator’s later suggestions. When rewards are noisy, I’m also looking at how to split a fixed budget between trying new actions, testing promising ones again, and using the best one we’ve found.</p>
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
