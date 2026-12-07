---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

Do locations of poster boards across campus have an effect on the amount of posters put up? How do posters map a connection between building. If so, what are the implications and/or associations of this in terms of campus life and society?
This one page website showcasing my findings compares poster boards and their contents from the Math department of Hertzberg and the Humanities department of Paterson.

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

Explain how you designed and built your collection strategy/tool (stored in [`tools/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/tools)).

* **Source / target:** ...
* **Tool built:** ...
* **Collection rules / scope:** ...

</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

Describe the raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) and how your transformation workflow ([`scripts/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/scripts)) produced [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

Communicate your findings in this section. 


![Chart description]({{ '/assets/images/Network1.png' | relative_url }})
![Chart description]({{ '/assets/images/Network2.png' | relative_url }}) 
![Chart description]({{ '/assets/images/Network3.png' | relative_url }})
![Chart description]({{ '/assets/images/Network4.png' | relative_url }})

10 Communities - modularity 0.767
This indicates strong evidence of community, as the modularity is larger that 0.3.

When doing a Chi-Phi test to determine how distinct posters are across the buildings.
X-squared = 93.995
df = 1
p-value < 2.2e-16
- implied statistical significance
Phi coefficient = -0.9244

The findings all in all seem to show that there are very distinct posters through each building, and not much crossover.

![Chart description]({{ '/assets/images/Network5.png' | relative_url }})
![Chart description]({{ '/assets/images/Network6.png' | relative_url }})

You might also wish to create a table summarizing your findings; the table below is generated automatically from `_data/findings_summary.csv` which you can modify as appropriate. If you don't want the table, delete its html from `index.md`:

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Count</th>
      <th>Key Observation</th>
    </tr>
  </thead>
  <tbody>
    {% for row in site.data.findings_summary %}
    <tr>
      <td>{{ row.category }}</td>
      <td>{{ row.count }}</td>
      <td>{{ row.observation }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>

<!-- To add a chart uploaded to assets/images/, uncomment and update the filename:
![Chart description]({{ '/assets/images/my-chart.png' | relative_url }})
-->

</section>

<!-- To add a 3d model on any of the .md pages, copy and paste this line (uncommented of course) where you want it:

{% include model-viewer.html
   file="your_model_file.glb"
   alt="3D scan of a human thoracic vertebra (T5 or T6)"
   caption="Figure 1: Interactive 3D mesh of human thoracic vertebra T5/T6 (drag to rotate, scroll to zoom)." %}

-->
