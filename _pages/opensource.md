---
layout: archive
title: "Open Source Contributions"
permalink: /opensource/
author_profile: true
---

{% include base_path %}

A full listing of my activity on GitHub can be found at [this page](https://github.com/pulls?q=is%3Apr+author%3AIckaser+archived%3Afalse+is%3Aclosed).


{% for post in site.opensource %}
  {% include archive-single.html %}
{% endfor %}

