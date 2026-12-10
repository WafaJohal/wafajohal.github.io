---
layout: page
title: Research Projects
permalink: /projects/
description: Current and past research projects in human-robot interaction, robot learning, social robotics and haptics.
nav: true
nav_order: 3
display_categories: [current, past]
---

<div class="pv2-projects">
{% for category in page.display_categories %}
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "date" | reverse %}
  <h2 class="pv2-sec-title" id="{{ category }}">{{ category | capitalize }} projects</h2>
  <div class="pv2-project-list">
    {% for project in sorted_projects %}
      {% include project_card.liquid %}
    {% endfor %}
  </div>
{% endfor %}
</div>
