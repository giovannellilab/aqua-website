---
layout: default
title: Team
permalink: /team/
description: AQUA team members and collaborators.
---

<section class="page-hero page-hero--team">
  <p class="eyebrow">Team</p>
  <h1>People who enjoy difficult gradients.</h1>
  <p>
    AQUA brings together planetary science, microbiology, geochemistry, and
    modelling. TODO: Replace placeholders with confirmed team biographies and
    institutional affiliations.
  </p>
</section>

{% assign pi_members = site.data.team_pi %}
{% assign research_members = site.data.team_research %}
{% assign collaborator_members = site.data.team_collaborators %}

{% if pi_members and pi_members.size > 0 %}
  <section class="team-section" aria-labelledby="team-pi">
    <div>
      <p class="eyebrow">PI</p>
      <h2 id="team-pi">Principal Investigator</h2>
    </div>
    <div class="team-list">
      {% for member in pi_members %}
        {% include team-card.html member=member variant="pi" %}
      {% endfor %}
    </div>
  </section>
{% endif %}

{% if research_members and research_members.size > 0 %}
  <section class="team-section" aria-labelledby="team-research">
    <div>
      <p class="eyebrow">Research Team</p>
      <h2 id="team-research">Research Team</h2>
    </div>
    <div class="team-list">
      {% for member in research_members %}
        {% include team-card.html member=member %}
      {% endfor %}
    </div>
  </section>
{% endif %}

{% if collaborator_members and collaborator_members.size > 0 %}
  <section class="team-section" aria-labelledby="team-collaborators">
    <div>
      <p class="eyebrow">Collaborators</p>
      <h2 id="team-collaborators">Collaborators</h2>
    </div>
    <div class="team-list">
      {% for member in collaborator_members %}
        {% include team-card.html member=member %}
      {% endfor %}
    </div>
  </section>
{% endif %}
