---
layout: page
title: Education
permalink: /education/
---

<div class="timeline-list">
{% for education in site.education %}
  <section class="timeline-card education-card">
    <div class="timeline-marker"><i class="fa-solid fa-graduation-cap" aria-hidden="true"></i></div>
    <div class="timeline-content">
      <div class="timeline-heading">
        <h2>{{ education.title }}</h2>
        {% if education.from and education.to %}<span class="timeline-date">{{ education.from }} – {{ education.to }}</span>{% endif %}
      </div>
      <div class="rich-content">{{ education.content }}</div>
    </div>
  </section>
{% endfor %}
</div>
