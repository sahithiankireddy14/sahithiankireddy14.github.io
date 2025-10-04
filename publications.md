---
layout: default
title: Publications
permalink: /publications/
---

<h1>Publications</h1>

{% if site.data.publications %}
<ul>
  {% for p in site.data.publications %}
  <li>
    <strong>{{ p.title }}</strong>
    {% if p.authors %} — {{ p.authors | join: ", " }}{% endif %}
    {% if p.venue or p.year %}
      <em> ({{ p.venue }}{% if p.venue and p.year %}, {% endif %}{{ p.year }})</em>
    {% endif %}
    {% if p.url %} [<a href="{{ p.url }}">link</a>]{% endif %}
  </li>
  {% endfor %}
</ul>
{% else %}
<p>No publications yet.</p>
{% endif %}
