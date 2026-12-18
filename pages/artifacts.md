---
title: Artifacts
layout: page
permalink: /artifacts.html
---

## Artifacts

Explore historical documents, photographs, and departmental memorabilia from 100 years of Sociology at UVa.

{%- assign all_items = site.data[site.metadata] | where_exp: 'item', 'item.objectid' -%}
{%- assign artifacts = all_items | where_exp: 'item', 'item.category == "artifact"' | sort: 'date' -%}

<div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4 mt-2">
  {% for item in artifacts %}
  <div class="col">
    <div class="card h-100 shadow-sm">
      {% if item.image_thumb %}
        <img src="{{ item.image_thumb | prepend: '/objects/' | relative_url }}" class="card-img-top" alt="{{ item.title | escape }}" style="object-fit: cover; height: 220px;">
      {% elsif item.format contains 'image' and item.filename %}
        <img src="{{ item.filename | prepend: '/objects/' | relative_url }}" class="card-img-top" alt="{{ item.title | escape }}" style="object-fit: cover; height: 220px;">
      {% endif %}
      <div class="card-body d-flex flex-column">
        <h5 class="card-title">{{ item.title }}</h5>
        {% if item.date %}
          <p class="card-text text-muted small mb-2">{{ item.date }}</p>
        {% endif %}
        {% if item.status %}
          <p class="card-text small">{{ item.status }}</p>
        {% endif %}
        <a href="{{ '/item.html' | relative_url | append: '?id=' | append: item.objectid }}" class="btn btn-sm btn-outline-primary mt-auto">View Item</a>
      </div>
    </div>
  </div>
  {% endfor %}
</div>