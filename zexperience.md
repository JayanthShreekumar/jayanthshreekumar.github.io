---
layout: page
title: Experience
permalink: /experience/
---

<h2 class="subsection-heading">Academic Experience</h2>
<div class="timeline-list">
{% assign academic_experience = site.experience | where: 'category', 'academic' %}
{% for experience in academic_experience %}
  <section class="timeline-card experience-card">
    <div class="timeline-marker"><i class="fa-solid fa-flask" aria-hidden="true"></i></div>
    <div class="timeline-content">
      <div class="timeline-heading">
        <div>
          <h2>{{ experience.title }}</h2>
          {% if experience.role %}<div class="timeline-role">{{ experience.role }}</div>{% endif %}
          {% if experience.location %}<div class="location-line"><i class="fa-solid fa-location-dot" aria-hidden="true"></i> {{ experience.location }}</div>{% endif %}
        </div>
        <span class="timeline-date">{{ experience.from }} – {{ experience.to }}</span>
      </div>
      <div class="rich-content">{{ experience.content }}</div>
    </div>
  </section>
{% endfor %}
</div>

<h2 class="subsection-heading industry-heading">Industry Experience</h2>
<div class="timeline-list">
{% assign industry_experience = site.experience | where: 'category', 'industry' %}
{% for experience in industry_experience %}
  <section class="timeline-card experience-card">
    <div class="timeline-marker"><i class="fa-solid fa-briefcase" aria-hidden="true"></i></div>
    <div class="timeline-content">
      <div class="timeline-heading">
        <div>
          <h2>{{ experience.title }}</h2>
          <div class="timeline-role">{{ experience.role }}</div>
          {% if experience.location %}<div class="location-line"><i class="fa-solid fa-location-dot" aria-hidden="true"></i> {{ experience.location }}</div>{% endif %}
        </div>
        <span class="timeline-date">{{ experience.from }} – {{ experience.to }}</span>
      </div>
      <div class="rich-content">{{ experience.content }}</div>
    </div>
  </section>
{% endfor %}
</div>
