---
layout: page
permalink: /repositories/
title: repositories
description: Public repositories
nav: true
nav_order: 80
---

"Telling a programmer there’s already a library to do X is like telling a songwriter there’s already a song about love." — Pete Cordell

"Good programmers know what to write. Great ones know what to rewrite (and reuse)." - Eric S. Raymond (Rule # 2 in the Cathedral and the Bazaar)

## GitHub Repositories

{% if site.data.repositories.github_repos %}
<div class="repositories d-flex flex-wrap justify-content-between">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.html repository=repo %}
  {% endfor %}
</div>
{% endif %}
