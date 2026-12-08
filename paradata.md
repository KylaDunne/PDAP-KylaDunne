---
title: "Paradata & Methodological Reflection"
permalink: /paradata/
---

# Paradata: Choices, Issues, and Implications

This document records the decisions, obstacles, and consequences across every stage of the project.

---

## 1. Defining the Question
In week one of our course I decided to do something connecting to posters as I find they are such an interesting piece of data that is intrinsically human and connected to the people who interact with them. Week two directed me towards the question of biases (or intentional propaganda) in a contemporary apporach as it is one of my favourite aspects of the ancient world to write about. In the end I moved quite a bit away from this, but kept the spatial aspect of relating the locations of the poster boards with the groups who populate such locations.
Learning about network analyses really shaped the final definition of this research question, as did obtaining as much data as possible and seeing where the questions I found myself asking lead.
I wish I had figured out how to represent each poster better, rather than having to choose which were "worthy" enough to define in my website. I am happy that the network analysis provided a metric with which to very easily point out the most important ones to my question, but would have preferred to be able to map between themes as well.

## 2. Designing & Building the Collection Strategy / Tool
In order to respect openness and allow transparency and the continuing exploration with data I did not process or include within my final website, all of the original rough and raw data, used and unused, are available in my separate repo which is available to Dr. Graham titled PDAP_Kyla_Dunne_Hist3000.
In terms of the tools chosen, specifically coding in R, Network Navigator, and Dr. Graham's website template, I really feel like each worked perfectly. I enjoyed the visual aspect of R, and the way I could narrow down exactly what I wanted from it, while Network Navigator allowed me to see which points on graphs related to which nodes, and gave not only metrics, but also very helpful descriptions below in case I ever got confused. I would have been very unhappy if I had chosen one or the other for my network analysis as I feel like they each excelled in the areas the other fell short in.
I of course ran in to several issues when coding in R, but my logs from earlier in the course helped immensely as I was mostly tackling areas we had covered in previous exercises.
I do definitely wonder if there are intrinsic biases in coding with R, or baked in to the Network Navigation website, although since I put together my own code, with a lot of help from Dr. Graham's snippets from exercises, and provided my own csv files, I imagine the biases included in the findings are mostly mine.

## 3. Collecting & Transforming the Data
One of the largest issues in collecting and transforming the data ended up also as one of the most important parts. Duplicate posters reveal importance in the content, and ultimately lead to the vital connections between the two buildings, but were a bit of a headache when tackling as nodes.
This was especially the case when tackled with slightly different posters, in that their content was the same, but an alternative photo was selected. I had to decide whether to consider them the same poster and count their appearances twice, or consider their being created twice in different ways as perhaps an inclination to their importance on their board. I eventually defined them as separate posters, but made it clear they were part of the same theme, though in the future perhaps I would have made my csv file weighted and define them as the same poster.
Another difficulty was the large amount of posters. I realized I should consider each one when doing my Chi-squared and Phi test, and used a code in R to make this easier and not have do as much tedious work by hand. This hopefully also makes it easier to replicate in the future and follow along as well as avoids any possible miscalculations or errors from me.
In my Strategy and Data sections I tried to detail how exactly I defined everything so as to allow my unintentional biases in my interpretations and data collection to not be repeated if the steps are followed by another. I am very staunch in my belief that every piece of work, no matter the discipline, contains a human element which effects the work, and so the best I can do is hopefully document enough so that my biases do not become a part of the process, but rather can be seen as my individual interpretation.

## 4. Communicating Findings on a One-Page Website
In terms of the visual hierarchy, I considered what was spoken about in class in terms of intentional paths created for a specific experience. For this reason I tried to present the images and graphs first and then the analyzation so as to provide an intentional route of discovery and thought rather than spoon feeding and/or influencing the reader before they had the option to consider their own ideas first.
I omitted quite a bit, leaving links to folders in which certain data sets were placed rather than in a form on the front-facing website, so as to keep it clean and easy to navigate. I also did not want to include photos of the specific posters as they were possibly put up with the idea that the location is "safe", and others contain names and numbers. The photos are available in the raw data folder, of which Dr. Graham has access, as both locations are ones he would potentially be able to walk past.
I did not delete the repository which was created before this website, nor the data that I did not end up using, raw or processed, in case they are helpful for future projects. This repository has Dr. Graham as a collaborator.
In terms of FAIR/CARE principles, I attempted to follow them as best as possible.
* F - I tried to present data and metadata as clearly as possible, and offered hyperlinks to whatever I was referencing at every point if the data was not already there.
* A - The template given by Dr. Graham allows for lots of accessibility with the provided hyperlinks and the repository containing raw, processed, data, as well as including the ipbyn files used to create the processed data with comments explaining each step.
* I - The template uses Interoperable language so as to make it easier for students, but also helps satisfy the I aspect of Fair principles.
* R - I tried to document data well, all data is from me and so is available to be used (no usage license needed). Every time I spoke about processed data, I attempted to either explain how it was processed, or point towards the file which would explain it better.
