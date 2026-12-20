---
layout: portfolio
title: Resources
permalink: /resources/
description: Tools and references for reading, doing, and sharing research.
nav: true
nav_order: 6
---

<header class="page-heading">
  <h1>Resources</h1>
  <p class="page-lede">{{ page.description }}</p>
</header>

<div class="resource-groups">
  {% for group in site.data.resources %}
    {% assign group_id = group.title | slugify | prepend: 'resources-' %}
    <section class="resource-group" aria-labelledby="{{ group_id }}">
      <h2 id="{{ group_id }}">{{ group.title }}</h2>
      <ul class="resource-list" role="list">
        {% for resource in group.links %}
          {% assign resource_url = resource.url | strip %}
          <li>
            {% if resource_url == '' %}
              <span class="resource-name">{{ resource.title | escape }}</span>
            {% else %}
              <a class="resource-name" href="{{ resource_url | escape }}">{{ resource.title | escape }} <span aria-hidden="true">↗</span></a>
            {% endif %}
            <p>{{ resource.description | escape }}</p>
          </li>
        {% endfor %}
      </ul>
    </section>
  {% endfor %}
</div>
