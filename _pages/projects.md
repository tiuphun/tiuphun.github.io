---
layout: page
title: Projects
permalink: /projects/
description: Research prototypes, Internet measurement tools, CTF writeups, and academic capstone projects.
nav: true
nav_order: 3
---

{% assign sorted_projects = site.projects | sort: "date" | reverse %}
{% assign research_count = sorted_projects | where: "category", "RESEARCH" | size %}
{% assign ctf_count = sorted_projects | where: "category", "CTF" | size %}
{% assign capstone_count = sorted_projects | where: "category", "CAPSTONE" | size %}

<style>
  .archive-controls {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin: 1.5rem 0 1.25rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .archive-filters {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
  }
  .filter-pill,
  .expand-all-btn {
    padding: 0.32rem 0.72rem;
    font-size: 0.72rem;
    font-weight: 600;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    color: var(--global-text-color-light);
    background: transparent;
    border: 1px solid var(--global-divider-color);
    border-radius: 3px;
    cursor: pointer;
    transition: all 0.15s ease;
  }
  .filter-pill span {
    opacity: 0.7;
    margin-left: 0.25rem;
    font-weight: 500;
  }
  .filter-pill:hover,
  .expand-all-btn:hover {
    border-color: var(--global-theme-color);
    color: var(--global-theme-color);
  }
  .filter-pill.active {
    background-color: var(--global-theme-color);
    border-color: var(--global-theme-color);
    color: #ffffff;
  }
  .filter-pill.active span {
    opacity: 0.9;
  }

  .archive-list {
    display: flex;
    flex-direction: column;
  }
  .archive-item {
    border-bottom: 1px solid var(--global-divider-color);
  }
  .archive-row {
    display: grid;
    grid-template-columns: 115px 1fr 28px;
    gap: 1rem;
    align-items: center;
    padding: 0.95rem 0.25rem;
    cursor: pointer;
    user-select: none;
  }
  .archive-row:hover .archive-title {
    color: var(--global-theme-color);
  }
  .archive-date {
    font-size: 0.74rem;
    font-weight: 600;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: var(--global-theme-color);
  }
  .archive-title-wrap {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.55rem;
  }
  .archive-title {
    font-size: 1rem;
    font-weight: 600;
    color: var(--global-text-color);
    transition: color 0.15s ease;
  }
  .archive-cat-tag {
    padding: 0.12rem 0.45rem;
    font-size: 0.64rem;
    font-weight: 600;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    color: var(--global-theme-color);
    border: 1px solid var(--global-theme-color);
    border-radius: 2px;
    opacity: 0.85;
  }
  .archive-toggle {
    width: 24px;
    height: 24px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 0.75rem;
    color: var(--global-text-color-light);
    border: 1px solid var(--global-divider-color);
    border-radius: 3px;
    background: transparent;
    transition: all 0.15s ease;
  }
  .archive-item.open .archive-toggle {
    background-color: var(--global-theme-color);
    border-color: var(--global-theme-color);
    color: #ffffff;
    transform: rotate(90deg);
  }

  .archive-drawer {
    display: none;
    margin: 0 0 1.25rem 131px;
    padding: 1.1rem 1.25rem;
    background-color: var(--global-card-bg-color, rgba(127, 127, 127, 0.04));
    border: 1px solid var(--global-divider-color);
    border-left: 3px solid var(--global-theme-color);
    border-radius: 4px;
  }
  .archive-item.open .archive-drawer {
    display: block;
  }
  .archive-meta {
    font-size: 0.8rem;
    line-height: 1.55;
    color: var(--global-text-color-light);
    margin-bottom: 0.75rem;
  }
  .archive-meta-label {
    font-weight: 700;
    font-size: 0.72rem;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: var(--global-text-color);
    margin-right: 0.35rem;
  }
  .archive-bullets {
    margin: 0 0 0.95rem 1.1rem;
    padding: 0;
    font-size: 0.9rem;
    line-height: 1.55;
    color: var(--global-text-color);
  }
  .archive-bullets li {
    margin-bottom: 0.35rem;
  }
  .archive-drawer-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.65rem;
    padding-top: 0.75rem;
    border-top: 1px solid var(--global-divider-color);
  }
  .archive-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem;
  }
  .archive-tag {
    padding: 0.14rem 0.5rem;
    font-size: 0.72rem;
    color: var(--global-text-color-light);
    border: 1px solid var(--global-divider-color);
    border-radius: 3px;
  }
  .archive-repo-btn {
    display: inline-block;
    padding: 0.24rem 0.7rem;
    font-size: 0.72rem;
    font-weight: 600;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: var(--global-theme-color);
    border: 1px solid var(--global-theme-color);
    border-radius: 3px;
    text-decoration: none;
    transition: all 0.15s ease;
  }
  .archive-repo-btn:hover {
    background-color: var(--global-theme-color);
    color: #ffffff;
    text-decoration: none;
  }

  @media (max-width: 680px) {
    .archive-row {
      grid-template-columns: 1fr 28px;
      gap: 0.35rem;
    }
    .archive-date {
      grid-column: 1 / -1;
    }
    .archive-drawer {
      margin-left: 0;
    }
  }
</style>

<div class="archive-controls">
  <div class="archive-filters" role="tablist" aria-label="Filter projects by category">
    <button class="filter-pill active" data-filter="ALL">All <span>{{ sorted_projects.size }}</span></button>
    <button class="filter-pill" data-filter="RESEARCH">Research <span>{{ research_count }}</span></button>
    <button class="filter-pill" data-filter="CTF">CTF <span>{{ ctf_count }}</span></button>
    <button class="filter-pill" data-filter="CAPSTONE">Capstone <span>{{ capstone_count }}</span></button>
  </div>
  <button class="expand-all-btn" id="toggle-expand-all" type="button">Expand All</button>
</div>

<div class="archive-list" id="project-archive-list">
  {% for project in sorted_projects %}
    <article class="archive-item" data-category="{{ project.category | upcase }}">
      <div class="archive-row" role="button" tabindex="0" aria-expanded="false">
        <div class="archive-date">
          {%- if project.date_display -%}
            {{ project.date_display }}
          {%- elsif project.year -%}
            {{ project.year }}
          {%- else -%}
            {{ project.date | date: "%Y" }}
          {%- endif -%}
        </div>
        <div class="archive-title-wrap">
          <span class="archive-title">{{ project.title }}</span>
          <span class="archive-cat-tag">{{ project.category }}</span>
        </div>
        <span class="archive-toggle" aria-hidden="true">&#9656;</span>
      </div>

      <div class="archive-drawer">
        {% if project.affiliation or project.focus %}
          <div class="archive-meta">
            {% if project.affiliation %}
              <div><span class="archive-meta-label">Affiliation:</span> {{ project.affiliation }}</div>
            {% endif %}
            {% if project.focus %}
              <div><span class="archive-meta-label">Focus:</span> {{ project.focus }}</div>
            {% endif %}
          </div>
        {% endif %}

        {% if project.highlights %}
          <ul class="archive-bullets">
            {% for item in project.highlights %}
              <li>{{ item }}</li>
            {% endfor %}
          </ul>
        {% elsif project.description %}
          <ul class="archive-bullets">
            <li>{{ project.description }}</li>
          </ul>
        {% endif %}

        <div class="archive-drawer-footer">
          <div class="archive-tags">
            {% for tag in project.tags %}
              <span class="archive-tag">{{ tag }}</span>
            {% endfor %}
          </div>
          {% if project.github %}
            <a href="{{ project.github }}" class="archive-repo-btn" target="_blank" rel="noopener">GitHub &#8599;</a>
          {% endif %}
        </div>
      </div>
    </article>
  {% endfor %}
</div>

<script>
  (function () {
    const items = Array.from(document.querySelectorAll(".archive-item"));
    const filterButtons = Array.from(document.querySelectorAll(".filter-pill"));
    const expandAllBtn = document.getElementById("toggle-expand-all");
    let allExpanded = false;

    items.forEach((item) => {
      const row = item.querySelector(".archive-row");
      const toggle = () => {
        const isOpen = item.classList.toggle("open");
        row.setAttribute("aria-expanded", isOpen ? "true" : "false");
      };
      row.addEventListener("click", toggle);
      row.addEventListener("keydown", (e) => {
        if (e.key === "Enter" || e.key === " ") {
          e.preventDefault();
          toggle();
        }
      });
    });

    filterButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        filterButtons.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        const target = btn.dataset.filter;
        items.forEach((item) => {
          const match = target === "ALL" || item.dataset.category === target;
          item.style.display = match ? "" : "none";
        });
      });
    });

    expandAllBtn.addEventListener("click", () => {
      allExpanded = !allExpanded;
      items.forEach((item) => {
        if (item.style.display !== "none") {
          item.classList.toggle("open", allExpanded);
          item.querySelector(".archive-row").setAttribute("aria-expanded", allExpanded ? "true" : "false");
        }
      });
      expandAllBtn.textContent = allExpanded ? "Collapse All" : "Expand All";
    });
  })();
</script>