---
layout: page
title: People
permalink: /people/
nav: false
nav_order: 1
description: Members of the Optopus optimization research group at the Mathematical Institute, University of Oxford.
published: false
---

{% for section in site.data.people %}

<h2 class="people-group">{{ section.group }}</h2>

<div class="people-grid">
  {% for person in section.members %}
  <div class="person-card">
    {% if person.image %}
      <img
        class="person-photo"
        src="{{ '/assets/img/people/' | append: person.image | relative_url }}"
        alt="{{ person.name }}"
        loading="lazy"
        data-zoomable="false"
      >
    {% else %}
      {% assign words = person.name | split: ' ' %}
      <div class="person-photo person-initials" aria-hidden="true">
        {{- words.first | slice: 0 -}}{{- words.last | slice: 0 -}}
      </div>
    {% endif %}
    <div class="person-name">{{ person.name }}</div>
    <div class="person-role">{{ person.role }}</div>
    <div class="person-links">
      {% if person.scholar %}
        <a href="{{ person.scholar }}" title="Google Scholar" aria-label="{{ person.name }} on Google Scholar" target="_blank" rel="noopener"><i class="ai ai-google-scholar"></i></a>
      {% endif %}
      {% if person.website %}
        <a href="{{ person.website }}" title="Personal website" aria-label="{{ person.name }}'s personal website" target="_blank" rel="noopener"><i class="fa-solid fa-globe"></i></a>
      {% endif %}
      {% if person.mi %}
        <a href="{{ person.mi }}" title="Mathematical Institute profile" aria-label="{{ person.name }}'s Mathematical Institute profile" target="_blank" rel="noopener"><i class="fa-solid fa-building-columns"></i></a>
      {% endif %}
    </div>
  </div>
  {% endfor %}
</div>
{% endfor %}

<style>
  .people-group {
    margin-top: 2rem;
    margin-bottom: 1.25rem;
    font-size: 1.35rem;
    font-weight: 600;
    border-bottom: 1px solid var(--global-divider-color);
    padding-bottom: 0.4rem;
  }

  .people-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(170px, 1fr));
    gap: 1.75rem 1.25rem;
  }

  .person-card {
    text-align: center;
  }

  .person-photo {
    width: 140px;
    height: 140px;
    border-radius: 50%;
    object-fit: cover;
    display: block;
    margin: 0 auto 0.75rem;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.15);
  }

  .person-initials {
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--global-theme-color);
    color: var(--global-bg-color);
    font-size: 2.6rem;
    font-weight: 600;
    letter-spacing: 0.05em;
  }

  .person-name {
    font-weight: 600;
    line-height: 1.3;
  }

  .person-role {
    font-size: 0.9rem;
    color: var(--global-text-color-light);
    margin-bottom: 0.4rem;
  }

  .person-links a {
    display: inline-block;
    margin: 0 0.35rem;
    font-size: 1.25rem;
    color: var(--global-text-color-light);
  }

  .person-links a:hover,
  .person-links a:focus {
    color: var(--global-theme-color);
    text-decoration: none;
  }
</style>
