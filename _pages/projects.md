---
layout: page
title: Projects
permalink: /projects
---
{% assign projects = site.projects | sort: 'order' | reverse %}
{% for project in projects %}
  {% assign side = forloop.index0 | modulo: 2 %}
  {% if side == 0 %}
  {% include project-img-right.html %}
  {% else %}
  {% include project-img-left.html %}
  {% endif %}
{% endfor %}

### Other projects

- **Mugiwara.** Finds where to watch TV shows and movies. [Code](https://github.com/SaleemIbrahim1212/movieproj)
- **Keep Up!** An Android app for student and instructor management. [Code](https://github.com/Salzeem/KeepUp_AndroidApplication)
- **Beer quality prediction.** Predicts beer quality from chemical features. [Code](https://github.com/SaleemIbrahim1212/Kaggle-Beer-Quality-Prediction)
- **RAG paper-to-blog converter.** Ongoing work on turning research papers into blog posts.
