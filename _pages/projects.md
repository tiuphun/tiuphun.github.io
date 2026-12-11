---
layout: page
title: Projects
permalink: /projects/
description: Open-source tools, Internet measurement pipelines, and academic engineering projects.
nav: true
nav_order: 3
display_categories:
  - Internet Routing & Infrastructure Measurements
  - Cybersecurity Drills & Offensive Security
  - Academic Capstones & Software Engineering
---

<style>
  .project-filter-bar {
    margin: 1.25rem 0 2rem;
  }
  .project-filter-input {
    width: 100%;
    max-width: 360px;
    padding: 0.45rem 0.85rem;
    font-size: 0.9rem;
    color: var(--global-text-color);
    background-color: var(--global-bg-color);
    border: 1px solid var(--global-divider-color);
    border-radius: 5px;
    outline: none;
  }
  .project-filter-input:focus {
    border-color: var(--global-theme-color);
  }
  .project-category-group {
    margin-bottom: 2.5rem;
  }
  .project-category-header {
    text-align: right;
    font-size: 1.35rem;
    font-weight: 500;
    color: var(--global-text-color-light);
    opacity: 0.55;
    padding-bottom: 0.4rem;
    border-bottom: 1px solid var(--global-divider-color);
    margin-bottom: 0.5rem;
  }
  .project-row {
    display: grid;
    grid-template-columns: 120px 1fr;
    gap: 1.5rem;
    padding: 1.15rem 0;
    border-bottom: 1px solid var(--global-divider-color);
    align-items: start;
  }
  .project-badge {
    display: inline-block;
    width: 100%;
    padding: 0.3rem 0.5rem;
    font-size: 0.72rem;
    font-weight: 600;
    letter-spacing: 0.03em;
    text-align: center;
    text-transform: uppercase;
    color: #ffffff;
    background-color: var(--global-theme-color);
    border-radius: 4px;
  }
  .project-title {
    font-size: 1.02rem;
    font-weight: 600;
    color: var(--global-text-color);
    margin: 0 0 0.3rem;
  }
  .project-title a {
    color: inherit;
    text-decoration: none;
  }
  .project-title a:hover {
    color: var(--global-theme-color);
  }
  .project-desc {
    font-size: 0.92rem;
    line-height: 1.55;
    color: var(--global-text-color-light);
    margin: 0 0 0.65rem;
  }
  .project-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
  }
  .project-btn {
    display: inline-block;
    padding: 0.18rem 0.65rem;
    font-size: 0.74rem;
    font-weight: 500;
    letter-spacing: 0.03em;
    text-transform: uppercase;
    color: var(--global-text-color);
    border: 1px solid var(--global-text-color);
    border-radius: 3px;
    text-decoration: none;
    transition: all 0.15s ease;
  }
  .project-btn:hover {
    color: var(--global-theme-color);
    border-color: var(--global-theme-color);
    text-decoration: none;
  }
  @media (max-width: 640px) {
    .project-row {
      grid-template-columns: 1fr;
      gap: 0.6rem;
    }
    .project-badge {
      width: auto;
    }
    .project-category-header {
      text-align: left;
      font-size: 1.15rem;
    }
  }
</style>

<div class="project-filter-bar">
  <input
    type="text"
    id="project-filter"
    class="project-filter-input"
    placeholder="Type to filter"
    aria-label="Filter projects"
  />
</div>

<div class="projects-list">
  {% for category in page.display_categories %}
    {% assign categorized = site.projects | where: "category", category | sort: "importance" %}
    {% if categorized.size > 0 %}
      <section class="project-category-group" data-category="{{ category }}">
        <h2 class="project-category-header">{{ category }}</h2>
        {% for project in categorized %}
          <article class="project-row" data-search="{{ project.title | downcase }} {{ project.description | downcase }} {{ project.badge | downcase }}">
            <div>
              <span class="project-badge">{{ project.badge | default: "Project" }}</span>
            </div>
            <div>
              <h3 class="project-title">
                <a href="{{ project.github }}" target="_blank" rel="noopener">{{ project.title }}</a>
              </h3>
              <p class="project-desc">{{ project.description }}</p>
              <div class="project-links">
                {% if project.github %}
                  <a href="{{ project.github }}" class="project-btn" target="_blank" rel="noopener">GitHub</a>
                {% endif %}
                {% if project.has_details %}
                  <a href="{{ project.url | relative_url }}" class="project-btn">Details</a>
                {% endif %}
              </div>
            </div>
          </article>
        {% endfor %}
      </section>
    {% endif %}
  {% endfor %}
</div>

<script>
  document.getElementById("project-filter").addEventListener("input", function () {
    const query = this.value.trim().toLowerCase();
    document.querySelectorAll(".project-category-group").forEach((group) => {
      let visibleCount = 0;
      group.querySelectorAll(".project-row").forEach((row) => {
        const match = !query || row.dataset.search.includes(query);
        row.style.display = match ? "" : "none";
        if (match) visibleCount++;
      });
      group.style.display = visibleCount > 0 ? "" : "none";
    });
  });
</script>