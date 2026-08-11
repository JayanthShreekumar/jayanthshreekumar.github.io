---
layout: page
title: Projects
permalink: /projects/
---

<div class="projects-grid">
{% for project in site.projects %}
  <article class="project-detail-card">
    <div class="project-card-top">
      <span class="project-number">0{{ forloop.index }}</span>
      <i class="fa-solid {{ project.icon | default: 'fa-code' }}" aria-hidden="true"></i>
    </div>
    <h2>{{ project.title }}</h2>
    <div class="timeline-role">{{ project.role }}</div>
    <div class="timeline-date">{{ project.from }}{% if project.to %} – {{ project.to }}{% endif %}</div>
    <div class="rich-content">{{ project.content }}</div>
    <div class="card-actions">
      {% if project.code %}<a href="{{ project.code }}" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-github" aria-hidden="true"></i> Code</a>{% endif %}
      {% if project.report %}<a href="{{ project.report | relative_url }}" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-file-pdf" aria-hidden="true"></i> Report</a>{% endif %}
      {% if project.link %}<a href="{{ project.link }}" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> Link</a>{% endif %}
    </div>
  </article>
{% endfor %}
</div>
