---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

Do locations of poster boards across campus have an effect on the amount of posters put up? How do posters map a connection between building. If so, what are the implications and/or associations of this in terms of campus life and society?

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

This one page website showcases my findings formulating a bipartite network between two types of nodes: boards and posters, from the Math department of Hertzberg and the Humanities department of Paterson. After taking pictures of each board, I created a node for each board, ensuring I included the building they lived in as a 

Explain how you designed and built your collection strategy/tool (stored in [`tools/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/tools)).

* **Source / target:** ...
* **Tool built:** ...
* **Collection rules / scope:** ...

</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

The raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) contains photos of each board, for my own reference while creating my nodes and edges files which can be found in (['data/processed/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/data/processed)).
Also included in (['data/processed/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/data/processed)), are ipynb files of the R code used to compute network analysis, statistical computations, and create the visualizations located in (['assets/images/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/assets/images)) to display these findings. I also used the Network Navigator website with my nodes.csv as a bipartite network in order to gain more specific and labelled visualizations and information on specific posters and boards.




and how your transformation workflow ([`scripts/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/scripts)) produced [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

After completing network analysis and statistical methods of examining this data, the following displays were created to show existing connections between the posters and boards of Hertzberg and Patterson:

Statistical analysis comparing the two buildings shows incredibly strong separation between the content on the boards and provided the following values:
* Chi-Square value of 93.995 with 1 degree of freedom
* P-value < 2.2e^-16
* Phi-Coefficient value of -0.9244

Comparing all this data gives a fairly clear picture that the behaviour of poster boards, in this circumstance, is absolutely localized, and although network analysis below will show connections, the two buildings are almost completely separate networks in regards to the posters displayed.

# Betweenness 
![Chart description]({{ '/assets/images/Network4.png' | relative_url }})
![Chart description]({{ '/assets/images/Network3.png' | relative_url }})

# Closeness
![Chart description]({{ '/assets/images/Network2.png' | relative_url }}) 
![Chart description]({{ '/assets/images/Network1.png' | relative_url }})
# Communities
Distribution of Community Sizes
![Chart description]({{ '/assets/images/Network6.png' | relative_url }})
![Chart description]({{ '/assets/images/Network5.png' | relative_url }})


10 Communities - modularity 0.767
This indicates strong evidence of community, as the modularity is larger that 0.3.

When doing a Chi-Phi test to determine how distinct posters are across the buildings.
X-squared = 93.995
df = 1
p-value < 2.2e-16
- implied statistical significance
Phi coefficient = -0.9244

The findings all in all seem to show that there are very distinct posters through each building, and not much crossover.

![Chart description]({{ '/assets/images/force_layout_visualization_boards.png' | relative_url }})
![Chart description]({{ '/assets/images/force_layout_visualization_bipartite.png' | relative_url }})

![Chart description]({{ '/assets/images/network_metrics_boards.csv' | relative_url }})
![Chart description]({{ '/assets/images/network_metrics_posters.csv' | relative_url }})
