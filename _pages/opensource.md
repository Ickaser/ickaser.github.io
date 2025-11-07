---
layout: archive
title: "Open Source Contributions"
permalink: /opensource/
author_profile: true
---

{% include base_path %}

A full listing of my activity on GitHub can be found at [this page](https://github.com/pulls?q=is%3Apr+author%3AIckaser+archived%3Afalse+is%3Aclosed).


{% for category in site.opensource_category  %}
  {% assign title_shown = false %}
  {% for post in site.opensource reversed %}
    {% if post.category != category[0] %}
      {% continue %}
    {% endif %}
    {% unless title_shown %}
      <h2>{{ category[1].title }}</h2><hr />
      {% assign title_shown = true %}
    {% endunless %}
    {% include archive-single.html %}
  {% endfor %}
{% endfor %}

