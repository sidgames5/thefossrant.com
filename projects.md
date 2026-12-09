---
title: Projects
permalink: /projects/
---

# Projects

Here are my projects.

{% assign projects = site.projects | sort: "date" | reverse %}

{% for project in projects %}
- [{{ project.title }}]({{ project.url }})
  {% if project.description %}
  {{ project.description }}
  {% endif %}
{% endfor %}