---
layout: page
title: Research Projects
permalink: /projects/
description: Current research grouped into four themes, followed by past projects.
nav: true
nav_order: 3
---

<div class="pv2-projects">
{% assign themed = "" | split: "" %}
{% for theme in site.data.projects %}
  {% assign themed = themed | concat: theme.projects %}
  <h2 class="pv2-sec-title" id="{{ theme.slug }}">{{ theme.name }}</h2>
  <p class="pv2-note">{{ theme.desc }}</p>
  <div class="pv2-project-list">
    {% for slug in theme.projects %}
      {% assign project = site.projects | where: "slug", slug | first %}
      {% if project %}
        {% include project_card.liquid %}
      {% endif %}
    {% endfor %}
  </div>
{% endfor %}

{% assign current_projects = site.projects | where: "category", "current" | sort: "date" | reverse %}
{% assign other_current = "" | split: "" %}
{% for project in current_projects %}
  {% unless themed contains project.slug %}
    {% assign other_current = other_current | push: project %}
  {% endunless %}
{% endfor %}
{% if other_current.size > 0 %}
  <h2 class="pv2-sec-title" id="other">Other current projects</h2>
  <div class="pv2-project-list">
    {% for project in other_current %}
      {% include project_card.liquid %}
    {% endfor %}
  </div>
{% endif %}

{% assign past_projects = site.projects | where: "category", "past" | sort: "date" | reverse %}
<h2 class="pv2-sec-title" id="past">Past projects</h2>
<div class="pv2-project-list">
  {% for project in past_projects %}
    {% include project_card.liquid %}
  {% endfor %}
</div>
</div>
