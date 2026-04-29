---
layout: default
title: Dispatches
permalink: /dispatches/
description: Dispatches from the AQUA hydrogen frontier.
---

<section class="page-hero page-hero--news">
  <p class="eyebrow">Dispatches</p>
  <h1>Dispatches from the Hydrogen Frontier</h1>
  <p>
    Field notes, project updates, publication alerts, and short reports from
    the part of planetary water science where hydrogen refuses to sit still.
  </p>
</section>

{% assign dispatch_items = site.dispatches | default: empty | sort: "date" | reverse %}

<section class="dispatch-grid" aria-label="All AQUA dispatches">
  {% for dispatch in dispatch_items %}
    {% include dispatch-card.html dispatch=dispatch %}
  {% endfor %}
</section>
