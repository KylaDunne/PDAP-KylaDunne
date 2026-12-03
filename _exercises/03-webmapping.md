---
title: "03 Embed a Map"
order: 3
date: 2026-10-22
skill: "webmapping"
---

This code snippet:

{% raw %}
```liquid
{% include map.html
   data="locations"
   caption="Figure 2: Collection sites plotted from _data/locations.csv (click markers for details)." %}
```
{% endraw %}

...will read the file `locations.csv` in the `_data folder`. You can use that code snippet in any of the markdown files.


The difference between `\_data` and the `data` folder is that the latter is the actual data used for your research, while anything in _data is the stuff being used to generate this site.

Without further ado, the map:

{% include map.html
   data="locations"
   caption="Figure 2: Collection sites plotted from _data/locations.csv (click markers for details)." %}
