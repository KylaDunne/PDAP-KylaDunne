---
title: "Paradata & Methodological Reflection"
permalink: /paradata/
---

# Paradata: Choices, Issues, and Implications

This document records the decisions, obstacles, and consequences across every stage of the project.

---

## 1. Defining the Question
* **Choices made:** How and why you narrowed or reframed your initial idea.
* **Issues encountered:** Ambiguities, scope creep, or conceptual challenges.
* **Implications:** What your framing leaves *out*, and how it shapes what can be claimed.

## 2. Designing & Building the Collection Strategy / Tool
* **Choices made:**
* Original rough and raw data in separate repo - shared with Dr. Graham so as to respect Openness and allow transparency and continuing exploration with data I did not process or include within my final website.
* Why this tool/instrument/platform instead of alternatives.
* **Issues encountered:** Rate limits, UI changes, schema mismatches, ethical/privacy constraints.
* **Implications:** What biases or blind spots the tool introduces into the dataset.

## 3. Collecting & Transforming the Data
* **Choices made:** Cleaning rules (missing values, deduplication, categorization, encodings).
* **Issues encountered:** Malformed records, edge cases, lost precision during transformation.
* Duplicate posters became an issue, especially when they technically are the same, but slightly different in form - do I then consider them the same poster and count their appearances twice, or consider their being created twice in different ways as perhaps an inclination to their importance on their board?
* Large large amount of posters. Realized I should consider each one when doing my chi-phi test, used a code in R to make this easier and not do as much tedious work by hand. This hopefully also makes it easier to replicate in the future and follow along.
* **Implications:** How transformation decisions alter counts, distributions, or interpretation.

## 4. Communicating Findings on a One-Page Website
* **Choices made:** Visual hierarchy, what was included vs. omitted for clarity, accessibility choices.
* Did not want to include photos of the specific posters as they were possibly put up with the idea that the location is "safe", others contain names and numbers. But it is available to Dr. Graham as both locations are ones he would potentially be able to walk past.
* Also did not delete data I processed and did not end up using in case future academics or others wish to interact with the data in a way I did not.
* Integrate Fair and care principles:
* Tried to present data and metadata as findable as possible, clarity was very important to me
* the template given by Dr. Graham allows for lots of accesability with the provided hyperlinks and the repository containing raw, processed, data. As well as the ipbyn used to create the processed data with comments explaining each step.
* The template uses Interoperable language so as to make it easier for students, but also helps satisfy the I aspect of Fair principles
* Tried to document data well, all data is from me and so is available to be used (no usage license needed)
* **Issues encountered:** Layout, Jekyll/Markdown rendering, or GitHub Pages deployment challenges.
* Layout issues
* embedding images, 3d scans, gis!!,findings summary.csv proved very upsetting, it wouldn't show my data when I changed to my own findings.
* **Implications:** How presentation choices steer reader takeaways (and potential oversimplifications).
* Tried to present the images and graphs first and then analyzation so as to provide an intentional route of discovery and thought rather than spoon feeding and/or influencing the reader before they have the option to consider their own ideas first.
