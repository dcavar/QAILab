---
layout: default
title: Quantum Events Blog
permalink: /blog/
---

# Quantum Events Blog

Updates and commentary on ongoing events in Quantum Computing and Quantum AI here in the lab and globaly.

{% for post in site.posts %}
## [{{ post.title }}]({{ post.url | relative_url }})

<small>{{ post.date | date: "%-d %B %Y" }}{% if post.author %} · {{ post.author }}{% endif %}</small>

{{ post.excerpt | default: post.content | strip_html | truncate: 200 }}

[Read more]({{ post.url | relative_url }})

{% endfor %}
