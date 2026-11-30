---
layout: page
title: Blog
permalink: /blog
---
## Latest Posts

{% if site.posts.size == 0 %}
No posts yet. Check back soon!
{% endif %}

{% for post in site.posts %}
  - ### [{{ post.title }}]({{ post.url }})
    {{ post.excerpt }}
{% endfor %}
