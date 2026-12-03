---
title: "Practice-Based Exercises"
permalink: /exercises/
---

# Practice-Based Skill-Building Exercises

A chronological log of practice exercises completed while building this project.

{% for ex in site.exercises %}
<article id="{{ ex.title | slugify }}" class="card">
  <h2>{{ ex.order }}. {{ ex.title }}</h2>
  <p><strong>Skill practiced:</strong> {{ ex.skill }} · <strong>Date:</strong> {{ ex.date | date: "%Y-%m-%d" }}</p>
  {{ ex.content | markdownify }}
</article>
{% endfor %}