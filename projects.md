---
title: Projects
permalink: /projects/
---

# Projects

Here are my projects.

{% assign projects = site.projects | sort: "date" | reverse %}

{% for project in projects %}

<div style="display: flex; align-items: flex-start; gap: 20px; margin-bottom: 25px;">

  {% if project.thumbnail %}
    <img
      src="{{ project.thumbnail | relative_url }}"
      alt="{{ project.title }}"
      style="width: 150px; height: 100px; object-fit: cover; border-radius: 6px;"
    >
  {% endif %}

  <div>
    <h3 style="margin-top: 0;">
      <a href="{{ project.url | relative_url }}">
        {{ project.title }}
      </a>
    </h3>

    {% if project.description %}
      <p>{{ project.description }}</p>
    {% endif %}
  </div>

</div>

{% endfor %}