---
layout: page
title: Repositories
permalink: /repositories/
nav: true
nav_order: 5
---

{% for user in site.data.repositories.github_users %}
[{{ user }} on GitHub](https://github.com/{{ user }})
{% endfor %}

{% if site.data.repositories.github_repos.size > 0 %}
## Selected Repositories

{% for repo in site.data.repositories.github_repos %}
- [{{ repo }}](https://github.com/{{ repo }})
{% endfor %}

<div class="repositories d-flex flex-wrap">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}
