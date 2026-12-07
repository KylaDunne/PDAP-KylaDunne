---
title: "Practice-Based Exercises"
permalink: /exercises/
---

# Practice-Based Skill-Building Exercises

Listed here are a selection of the many exercises completed this term which were used to build skills for this project, as well as helped me personally gain more clarity in which to reflect upon and think about the methods, theories, data, and finally the findings during this project.

Add a markdown file for each exercise or tutorial you tried which helped build your skills, and place it in the `_exercises` folder.

{% for ex in site.exercises %}
<article id="{{ ex.title | slugify }}" class="card">
  <h2>{{ ex.order }}. {{ ex.title }}</h2>
  <p><strong>Skill practiced:</strong> {{ ex.skill }} · <strong>Date:</strong> {{ ex.date | date: "%Y-%m-%d" }}</p>
  {{ ex.content | markdownify }}
</article>
{% endfor %}
