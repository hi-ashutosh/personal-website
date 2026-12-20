---
layout: portfolio
permalink: /blog/
title: Blog
description: Notes on machine learning, research, and ideas I’m exploring.
nav: true
nav_order: 5
---

<header class="page-heading">
  <h1>Blog</h1>
  <p class="page-lede">{{ page.description }}</p>
</header>

{% assign articles = site.articles | sort: 'date' | reverse %}

<ul class="blog-list" role="list">
  {% for article in articles %}
    <li class="blog-entry">
      {% include article-meta.liquid article=article %}
      <h2><a href="{{ article.url | relative_url }}">{{ article.title }}</a></h2>
      {% if article.description %}
        <p>{{ article.description }}</p>
      {% endif %}
    </li>
  {% endfor %}
</ul>
