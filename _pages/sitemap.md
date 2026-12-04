---
layout: archive
title: Sitemap
permalink: /sitemap/
author_profile: true
---

{% for item in site.data.navigation.main %}
- [{{ item.title }}]({{ item.url | relative_url }})
{% endfor %}

## Publication pages

{% assign publications = site.publications | sort: "date" | reverse %}
{% for paper in publications %}
- [{{ paper.title }}]({{ paper.url | relative_url }})
{% endfor %}
