---
layout: portfolio
title: Resources
permalink: /resources/
description: Tools, books, and links for research, grad school, and interests beyond academia.
nav: true
nav_order: 6
---

<header class="page-heading">
  <h1>Resources</h1>
  <p class="page-lede">{{ page.description }}</p>
  <nav class="resource-jump-links" aria-label="Resource sections">
    {% for collection in site.data.resources %}
      {% assign section_id = collection.title | slugify | prepend: 'resources-' %}
      <a class="text-link" href="#{{ section_id }}">{{ collection.title | escape }} <span aria-hidden="true">↓</span></a>
    {% endfor %}
  </nav>
</header>

<div class="resource-groups">
  {% for collection in site.data.resources %}
    {% assign section_id = collection.title | slugify | prepend: 'resources-' %}
    <section class="resource-section" aria-labelledby="{{ section_id }}">
      <h2 id="{{ section_id }}">{{ collection.title | escape }}</h2>
      {% for category in collection.categories %}
        {% assign category_slug = category.title | slugify %}
        {% assign category_id = section_id | append: '-' | append: category_slug %}
        <section class="resource-group" aria-labelledby="{{ category_id }}">
          <h3 id="{{ category_id }}">{{ category.title | escape }}</h3>
          <ul class="resource-list" role="list">
            {% for resource in category.links %}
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
    </section>
  {% endfor %}
</div>
