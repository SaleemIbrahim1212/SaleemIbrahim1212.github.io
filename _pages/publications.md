---
layout: page
title: Publications
permalink: /publications
---
{% if site.data.publications.size > 0 %}
{% for item in site.data.publications %}
  {% include publication-item.html %}
{% endfor %}
{% else %}
Nothing here yet. Check back soon!
{% endif %}

{% if site.data.talks.size > 0 %}
## Talks
{% assign talks = site.data.talks | sort: 'year' | reverse %}
{% for item in talks %}
  {% include talk-item.html %}
{% endfor %}
{% endif %}
