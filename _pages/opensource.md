---
layout: archive
title: "Open Source Contributions"
permalink: /opensource/
author_profile: true
---

{% include base_path %}

{% if site.opensource_category %}
  {% for category in site.opensource_category  %}
    {% assign title_shown = false %}
    {% for post in site.opensource reversed %}
      {% if post.category != category[0] %}
        {% continue %}
      {% endif %}
      {% unless title_shown %}
        ## {{ category[1].title }}
        {% assign title_shown = true %}
      {% endunless %}
      {% include archive-single.html %}
    {% endfor %}
  {% endfor %}
{% else %}
  {% for post in site.opensource reversed %}
    {% include archive-single.html %}
  {% endfor %}
{% endif %}
