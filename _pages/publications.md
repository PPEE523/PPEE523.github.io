---
layout: page
title: Publications
permalink: /publications/
nav: true
nav_order: 1
---

{% capture papers %}{% bibliography %}{% endcapture %}
{% if papers contains '<li' %}
  {% if site.bib_search %}
    {% include bib_search.liquid %}
  {% endif %}
  <div class="publications">{{ papers }}</div>
{% else %}

There are currently no public bibliographic records.

{% endif %}
