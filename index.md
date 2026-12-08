---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

Do locations of poster boards across campus have an effect on the amount of posters put up? How do posters map a connection between buildings?

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

This one page website showcases my findings formulating a bipartite network between two types of nodes: boards and posters, from the Math department of Hertzberg and the Humanities department of Paterson. After taking pictures of each board, I created a node for each board, ensuring I included the building they lived in as an attribute, so as to be able to map connections between Hertzberg and Paterson.

As a bipartite system, there were two types of nodes: boards, and posters. For each node I included the attributes:
* id: the name by which I would refer to them
* type: poster or board
* building: only applicable for boards, NA was inputted for posters
* label: a short description of the posters, and the label on boards (if applicable)

Afterwards I created the edges.csv file which consisted of two columns (from,to) and mapped each location of each poster, allowing multiple lines for posters which appeared more than once.

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

The raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) contains photos of each board, for my own reference while creating my nodes and edges files which have been discussed above and can be found in (['data/processed/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/data/processed)).
Also included in (['data/processed/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/data/processed)), are ipynb files of the R code used to compute network analysis, statistical computations, and create the visualizations located in (['assets/images/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/assets/images)) to display these findings.
I also used the Network Navigator website with my edges.csv as a bipartite network in order to gain more specific and labelled visualizations and information on specific posters and boards. The metrics created by this website are again available in (['data/processed/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/data/processed)).

In order to do the statistical analysis and network analysis I wished, each poster needed to be considered, so I used more code in R to shorten that work, as it would have been incredibly tedious otherwise.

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
The right-skew of this chart shows, as the visualizations will continue to show, that most nodes have a low betweeness centrality with a very small few being high. This will be discussed more below when touching on the connections between buildings.

Network Navigator, in the metrics which are available in (['data/processed/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/data/processed)), shows that the posters which have betweeness centrality greater than 0 are the same posters which have a clustering coefficient less than 1. This indicates that the network is orgaized into closed, tight, groups which are linked by a very small amount of posters.

# Closeness
![Chart description]({{ '/assets/images/Network2.png' | relative_url }}) 
![Chart description]({{ '/assets/images/Network1.png' | relative_url }})

These charts yet again show this narrative that most posters and boards are distinct from each other, with small, tight clusters, but that there are a few bridges which we will be able to directly relate to the common posters in the last section below.

# Communities
Coding in R produces 10 as the number of communities formed in this data set, with a modularity of 0.767.
This indicated, as above, a very strong case of community dependent on buildings.

![Chart description]({{ '/assets/images/Network6.png' | relative_url }})
![Chart description]({{ '/assets/images/Network5.png' | relative_url }})

# Connections Between Buildings

These visualizations from Network Navigator showcase that although as we proved above there is a very clear separation between the two buildings, they are connected by a small amount of posters.

![Chart description]({{ '/assets/images/force_layout_visualization_boards.png' | relative_url }})
![Chart description]({{ '/assets/images/force_layout_visualization_bipartite.png' | relative_url }})

Network Navigator allows a user who has inputted the edges.csv file as a bipartite system to check which posters connect the two buildings. Located with edges.csv in (['data/processed/']({{site.github.repository_url}}/tree/{{ site.github.source.branch | default: 'main' }}/data/processed)) is nodes.csv, which will give the type of poster as an attribute.
After this process, the four posters which are common between the two buildings are P23, P27, P28, and P32, connecting boards in Paterson PB2, PB5, and PB7, and boards in Hertzberg HB3 and HB4.
* P23 = A poster offering services for emergency mental health situations
* P27 = An Equity Services announcement about sexual violence
* P28 = CUPE 4600 Labour Union Orientation
* P32 = Support for Students in Distress

Clearly these are posters whose intended audience spans quite widely. Looking again at the nodes.csv file the Hertzberg boards connected by the posters are intended for Graduate students and those seeking employment, and the Paterson boards include an unlabeled one, a board intended for Greek and Roman students, and a board labeled "Safety News".
To me it makes sense that these posters would appear on the boards mentioned in Hertzberg, as the audience of those boards are most likely some of the more stressed students. The wider variety of types of boards that these posters are placed on, as well as the existence of a "Safety Board" in Paterson could potentially showcase a larger intention to help all students, or alternatively, more of a focus on interacting with boards as a whole. This is very likely, as although the space for the math department is larger, there are two more boards for the humanities.
