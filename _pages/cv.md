---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 4
cv_pdf: /assets/pdf/TieuPhuongNguyen_CV.pdf
cv_format: rendercv # options: rendercv, jsonresume
description: Curriculum vitae of Tieu-Phuong Nguyen.
---

{% assign cv = site.data.cv.cv %}
<div class="post academic-cv">
  <div class="cv-page-header">
    <div>
      <h1>{{ cv.name }}</h1>
      <p class="cv-professional-title">{{ cv.label }}</p>
    </div>
    {% if page.cv_pdf %}
      <a class="cv-download" href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener noreferrer">
        Download PDF
      </a>
    {% endif %}
  </div>

  <div class="cv-layout">
    <aside class="cv-sidebar">
      <nav aria-label="CV sections">
        <h2>Contents</h2>
        <ol>
          <li><a href="#cv-contact-information">Contact Information</a></li>
          {% for section_pair in cv.sections %}
            {% assign section_title = section_pair[0] %}
            <li><a href="#cv-{{ section_title | slugify }}">{{ section_title }}</a></li>
          {% endfor %}
        </ol>
      </nav>
    </aside>

    <div class="cv-content">
      <section id="cv-contact-information" class="cv-section" aria-labelledby="cv-contact-heading">
        <h2 id="cv-contact-heading">Contact Information</h2>
        <dl class="cv-contact-list">
          {% if cv.name %}<div><dt>Name</dt><dd>{{ cv.name }}</dd></div>{% endif %}
          {% if cv.label %}<div><dt>Professional title</dt><dd>{{ cv.label }}</dd></div>{% endif %}
          {% if cv.email %}<div><dt>Email</dt><dd><a href="mailto:{{ cv.email }}">{{ cv.email }}</a></dd></div>{% endif %}
          {% if cv.phone %}<div><dt>Phone</dt><dd>{{ cv.phone }}</dd></div>{% endif %}
          {% if cv.location %}<div><dt>Location</dt><dd>{{ cv.location }}</dd></div>{% endif %}
          {% if cv.website %}<div><dt>Website</dt><dd><a href="{{ cv.website }}" target="_blank" rel="noopener noreferrer">{{ cv.website }}</a></dd></div>{% endif %}
        </dl>
      </section>

      {% for section_pair in cv.sections %}
        {% assign section_title = section_pair[0] %}
        {% assign section_entries = section_pair[1] %}
        {% assign section_id = section_title | slugify | prepend: 'cv-' %}
        <section id="{{ section_id }}" class="cv-section" aria-labelledby="{{ section_id }}-heading">
          <h2 id="{{ section_id }}-heading">{{ section_title }}</h2>

          {% if section_title == 'Technical Skills' or section_title == 'Languages' %}
            <dl class="cv-rows">
              {% for entry in section_entries %}
                {% assign row_label = entry.label | default: entry.name %}
                {% assign keyword_details = entry.keywords | join: ', ' %}
                {% assign row_details = entry.details | default: entry.summary | default: keyword_details %}
                {% if row_label or row_details %}
                  <div class="cv-row">
                    {% if row_label %}<dt>{{ row_label }}</dt>{% endif %}
                    {% if row_details %}<dd>{{ row_details }}</dd>{% endif %}
                  </div>
                {% endif %}
              {% endfor %}
            </dl>
          {% elsif section_title == 'Referees' %}
            <div class="cv-referee-grid">
              {% for entry in section_entries %}
                {% assign entry_name = entry.name | default: entry.institution | default: entry.company %}
                {% assign entry_subtitle = entry.position | default: entry.title %}
                {% assign highlights_count = entry.highlights | size %}
                {% assign entry_details = entry.summary | default: entry.reference %}
                {% if entry_name or entry_details or highlights_count > 0 %}
                  <article class="cv-entry cv-referee">
                    <div class="cv-entry-header">
                      <div class="cv-entry-heading">
                        {% if entry_name %}<h3>{{ entry_name }}</h3>{% endif %}
                        {% if entry.location %}<span class="cv-location">| {{ entry.location }}</span>{% endif %}
                      </div>
                    </div>
                    {% if entry_subtitle or entry.institution %}
                      <p class="cv-entry-subtitle">
                        {% if entry_subtitle %}<span>{{ entry_subtitle }}</span>{% endif %}
                        {% if entry_subtitle and entry.institution %}<span aria-hidden="true"> · </span>{% endif %}
                        {% if entry.institution %}<span>{{ entry.institution }}</span>{% endif %}
                      </p>
                    {% endif %}
                    {% if entry_details %}<p class="cv-summary">{{ entry_details }}</p>{% endif %}
                    {% if highlights_count > 0 %}
                      <ul class="cv-highlights">
                        {% for highlight in entry.highlights %}<li>{{ highlight }}</li>{% endfor %}
                      </ul>
                    {% endif %}
                  </article>
                {% endif %}
              {% endfor %}
            </div>
          {% else %}
            {% for entry in section_entries %}
              {% assign entry_name = '' %}
              {% assign entry_subtitle = '' %}
              {% assign highlights_count = entry.highlights | size %}
              {% if section_title == 'Education' %}
                {% assign entry_name = entry.institution %}
                {% assign entry_subtitle = entry.studyType | default: entry.degree %}
              {% elsif section_title == 'Scientific Research & Publications' %}
                {% assign entry_name = entry.title | default: entry.name %}
                {% assign entry_subtitle = '' %}
              {% elsif section_title == 'Work Experience' %}
                {% assign entry_name = entry.company | default: entry.institution | default: entry.name %}
                {% assign entry_subtitle = entry.position | default: entry.title %}
              {% elsif section_title == 'Honors & Awards' %}
                {% assign entry_name = entry.awarder | default: entry.institution | default: entry.company | default: entry.name %}
                {% assign entry_subtitle = entry.title %}
              {% elsif section_title == 'Certifications' %}
                {% assign entry_name = entry.issuer | default: entry.institution | default: entry.company %}
                {% assign entry_subtitle = entry.title | default: entry.name %}
              {% else %}
                {% assign entry_name = entry.name | default: entry.institution | default: entry.company %}
                {% assign entry_subtitle = entry.position | default: entry.title | default: entry.studyType %}
              {% endif %}

              {% assign start_date = entry.start_date | default: entry.startDate %}
              {% assign end_date = entry.end_date | default: entry.endDate %}
              {% assign point_date = entry.date | default: entry.releaseDate %}
              {% if entry_name or entry.summary or highlights_count > 0 %}
                <article class="cv-entry">
                  <div class="cv-entry-header">
                    <div class="cv-entry-heading">
                      {% if entry_name %}<h3>{{ entry_name }}</h3>{% endif %}
                      {% if entry.location %}<span class="cv-location">| {{ entry.location }}</span>{% endif %}
                    </div>
                    {% if start_date or point_date %}
                      <time class="cv-entry-date">
                        {% if start_date %}
                          {{ start_date }} – {{ end_date | default: 'Present' }}
                        {% else %}
                          {{ point_date }}
                        {% endif %}
                      </time>
                    {% elsif end_date %}
                      <time class="cv-entry-date">{{ end_date }}</time>
                    {% endif %}
                  </div>

                  {% if section_title == 'Education' and entry.area %}
                    <p class="cv-entry-subtitle">
                      {% if entry_subtitle %}<span>{{ entry_subtitle }}</span><span aria-hidden="true"> · </span>{% endif %}
                      <span>{{ entry.area }}</span>
                    </p>
                  {% elsif section_title == 'Scientific Research & Publications' %}
                    {% if entry.publisher or entry.authors or entry.position or entry.institution or entry_subtitle %}
                      <p class="cv-entry-subtitle">
                        {% if entry_subtitle %}<span>{{ entry_subtitle }}</span>{% endif %}
                        {% if entry.publisher %}
                          {% if entry_subtitle %}<span aria-hidden="true"> · </span>{% endif %}
                          <span>{{ entry.publisher }}</span>
                        {% endif %}
                        {% if entry.authors %}
                          {% if entry_subtitle or entry.publisher %}<span aria-hidden="true"> · </span>{% endif %}
                          <span>{{ entry.authors }}</span>
                        {% endif %}
                        {% if entry.position or entry.institution %}
                          {% if entry_subtitle or entry.publisher or entry.authors %}<span aria-hidden="true"> · </span>{% endif %}
                          <span>{{ entry.position }}{% if entry.position and entry.institution %}, {% endif %}{{ entry.institution }}</span>
                        {% endif %}
                      </p>
                    {% endif %}
                  {% elsif entry_subtitle %}
                    <p class="cv-entry-subtitle">{{ entry_subtitle }}</p>
                  {% endif %}

                  {% if entry.summary %}<p class="cv-summary">{{ entry.summary }}</p>{% endif %}
                  {% if highlights_count > 0 %}
                    <ul class="cv-highlights">
                      {% for highlight in entry.highlights %}<li>{{ highlight }}</li>{% endfor %}
                    </ul>
                  {% endif %}
                </article>
              {% endif %}
            {% endfor %}
          {% endif %}
        </section>
      {% endfor %}
    </div>
  </div>
</div>

<style>
  .academic-cv {
    --cv-accent: var(--global-theme-color, #5946a8);
    --cv-text: var(--global-text-color, #222);
    --cv-muted: var(--global-text-color-light, #707070);
    --cv-divider: var(--global-divider-color, #ddd);
    color: var(--cv-text);
    line-height: 1.55;
  }

  .academic-cv .cv-page-header {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 1.5rem;
    margin-bottom: 1.75rem;
  }

  .academic-cv .cv-page-header h1 {
    margin: 0;
  }

  .academic-cv .cv-professional-title {
    margin: 0.3rem 0 0;
    color: var(--cv-muted);
  }

  .academic-cv .cv-download {
    flex: 0 0 auto;
    border: 1px solid var(--cv-accent);
    border-radius: 0.25rem;
    padding: 0.45rem 0.75rem;
    color: var(--cv-accent);
    font-weight: 600;
    text-decoration: none;
  }

  .academic-cv .cv-download:hover,
  .academic-cv .cv-download:focus-visible {
    color: var(--cv-text);
    text-decoration: underline;
  }

  .academic-cv .cv-layout {
    display: grid;
    grid-template-columns: minmax(175px, 220px) minmax(0, 1fr);
    gap: 2rem;
    align-items: start;
  }

  .academic-cv .cv-sidebar {
    position: sticky;
    top: 5rem;
    max-height: calc(100vh - 6rem);
    overflow-y: auto;
  }

  .academic-cv .cv-sidebar h2 {
    margin: 0 0 0.5rem;
    color: var(--cv-accent);
    font-size: 1rem;
  }

  .academic-cv .cv-sidebar ol {
    margin: 0;
    padding-left: 1.25rem;
  }

  .academic-cv .cv-sidebar li {
    margin: 0.25rem 0;
  }

  .academic-cv .cv-sidebar a {
    color: var(--cv-muted);
    text-decoration: none;
  }

  .academic-cv .cv-sidebar a:hover,
  .academic-cv .cv-sidebar a:focus-visible {
    color: var(--cv-accent);
    text-decoration: underline;
  }

  .academic-cv .cv-section {
    margin: 0 0 1.8rem;
    scroll-margin-top: 1.5rem;
  }

  .academic-cv .cv-section > h2 {
    width: 100%;
    margin: 0 0 0.85rem;
    padding-bottom: 0.35rem;
    border-bottom: 2px solid var(--cv-divider);
    color: var(--cv-accent);
    font-size: 1.25rem;
    font-weight: 700;
  }

  .academic-cv .cv-contact-list,
  .academic-cv .cv-rows {
    margin: 0;
  }

  .academic-cv .cv-contact-list > div,
  .academic-cv .cv-row {
    display: grid;
    grid-template-columns: minmax(125px, 0.32fr) minmax(0, 1fr);
    gap: 0.2rem 1rem;
    padding: 0.35rem 0;
    border-bottom: 1px solid var(--cv-divider);
  }

  .academic-cv .cv-contact-list dt,
  .academic-cv .cv-row dt {
    font-weight: 650;
  }

  .academic-cv .cv-contact-list dt::after,
  .academic-cv .cv-row dt::after {
    content: ':';
  }

  .academic-cv .cv-contact-list dd,
  .academic-cv .cv-row dd {
    margin: 0;
  }

  .academic-cv .cv-entry {
    margin: 0 0 1.05rem;
  }

  .academic-cv .cv-entry-header {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 0.5rem 1rem;
  }

  .academic-cv .cv-entry-heading {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 0.2rem 0.45rem;
    min-width: 0;
  }

  .academic-cv .cv-entry-heading h3 {
    display: inline;
    margin: 0;
    color: var(--cv-text);
    font-size: 1rem;
    font-weight: 700;
  }

  .academic-cv .cv-location,
  .academic-cv .cv-entry-date {
    color: var(--cv-muted);
    font-size: 0.92rem;
  }

  .academic-cv .cv-entry-date {
    flex: 0 0 auto;
    font-style: italic;
    text-align: right;
  }

  .academic-cv .cv-entry-subtitle {
    margin: 0.12rem 0 0.3rem;
    color: var(--cv-accent);
    font-weight: 600;
  }

  .academic-cv .cv-summary {
    margin: 0.35rem 0;
  }

  .academic-cv .cv-highlights {
    margin: 0.25rem 0 0;
    padding-left: 1.25rem;
  }

  .academic-cv .cv-highlights li {
    margin: 0.15rem 0;
  }

  .academic-cv .cv-referee-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 0.75rem 1.25rem;
  }

  .academic-cv .cv-referee {
    min-width: 0;
    padding: 0.75rem;
    border: 1px solid var(--cv-divider);
    border-radius: 0.25rem;
  }

  @media (max-width: 760px) {
    .academic-cv .cv-layout {
      grid-template-columns: minmax(0, 1fr);
      gap: 1.25rem;
    }

    .academic-cv .cv-sidebar {
      position: static;
      max-height: none;
    }
  }

  @media (max-width: 520px) {
    .academic-cv .cv-page-header {
      flex-direction: column;
      gap: 0.75rem;
    }

    .academic-cv .cv-contact-list > div,
    .academic-cv .cv-row {
      grid-template-columns: minmax(0, 1fr);
      gap: 0.1rem;
    }

    .academic-cv .cv-entry-header {
      flex-wrap: wrap;
    }

    .academic-cv .cv-entry-date {
      margin-left: 0;
      text-align: left;
    }
  }
</style>
