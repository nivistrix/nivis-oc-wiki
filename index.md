---
layout: character
title: My OC Wiki
category: HOME
hide_infobox: true
hide_tabs: true
---

## Welcome
Welcome to my original character archive and worldbuilding database.

## Characters
<div class="char-grid">
  {% for page in site.pages %}
    {% if page.path contains 'characters/' %}
      <a href="{{ page.url | relative_url }}" class="char-card">
        {% if page.image %}
          <img src="{{ page.image | relative_url }}" alt="{{ page.title }}">
        {% endif %}
        <div class="char-card-name">{{ page.title }}</div>
      </a>
    {% endif %}
  {% endfor %}
</div>
