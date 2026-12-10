---
layout: page
permalink: /teaching/
title: Teaching
description: Courses taught at the University of Melbourne, UNSW, and EPFL. I supervise PhD and MPhil students working on human-robot interaction, robot learning, social robotics, and haptics.
nav: true
nav_order: 4
---

<div class="pv2-teaching-page">

{% for institution in site.data.teaching.institutions %}
<h2 class="pv2-sec-title">{{ institution.name }}{% if institution.years %} <span class="pv2-sec-title-note">· {{ institution.years }}</span>{% endif %}</h2>
<div class="course-block">
  {% for course in institution.courses %}
  <div class="course-row">
    <div class="course-code">{{ course.code }}</div>
    <div class="course-info">
      <div class="course-name">{% if course.url %}<a href="{{ course.url }}" target="_blank" rel="noopener noreferrer">{{ course.title }}</a>{% else %}{{ course.title }}{% endif %}</div>
      <div class="course-meta">{{ course.desc }}</div>
      <span class="course-level {% if course.level == 'undergraduate' %}undergrad{% else %}postgrad{% endif %}">{{ course.level | capitalize }}</span>
    </div>
    <div class="course-term">{{ course.years }}</div>
  </div>
  {% endfor %}
</div>
{% endfor %}

<h2 class="pv2-sec-title">Current Students</h2>
<div class="students-grid">
  {% for student in site.data.students.current %}
  <div class="student-card">
    <div class="student-name">{{ student.name }}{% if student.primary %} <span class="student-primary" title="Primary supervisor" aria-label="primary supervisor">★</span>{% endif %}</div>
    <div class="student-level">{{ student.level }}</div>
    <div class="student-topic">{{ student.topic }}</div>
    <div class="student-cohort">{{ student.enrolled }}– · {{ student.institution }}</div>
  </div>
  {% endfor %}
</div>

{% if site.data.students.past and site.data.students.past.size > 0 %}
<h2 class="pv2-sec-title">Past Students</h2>
<div class="students-grid">
  {% for student in site.data.students.past %}
  <div class="student-card">
    <div class="student-name">{{ student.name }}</div>
    <div class="student-level">{{ student.level }}</div>
    <div class="student-topic">{{ student.topic }}</div>
    <div class="student-cohort">{{ student.years }} · {{ student.institution }}</div>
  </div>
  {% endfor %}
</div>
{% endif %}

<h2 class="pv2-sec-title" id="open-topics">Open Research Topics</h2>
<div class="topics-list">
  {% for topic in site.data.teaching.topics %}
  <div class="topic-item">
    <div class="topic-name">{{ topic.name }}</div>
    <span class="topic-badge {% if topic.status == 'open' %}open{% endif %}">{% if topic.status == 'open' %}Open{% else %}Potentially available{% endif %}</span>
  </div>
  {% endfor %}
</div>

</div>
