---
layout: about
title: About
permalink: /
subtitle: Cybersecurity researcher focused on Internet routing and critical infrastructure
nav: false
nav_order: 1

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>CERT Analyst &amp; Cybersecurity Researcher</p>
    <p>Hanoi, Vietnam</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # enable when the news collection has personal updates
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a cybersecurity researcher with a B.Eng. in Information Technology (Global ICT, CGPA 3.44/4.00) from Hanoi University of Science and Technology (HUST). My first-author paper on Vietnam's AS-level Internet topology was accepted at SOICT 2026 for publication by Springer Nature. I conducted visiting research at CISLab, National Chung Cheng University (CCU), Taiwan, on critical Internet infrastructure. My experience includes CERT analysis at Group-IB, IT auditing at Deloitte, an internship at Centre-Invest Bank, penetration-testing work at Vietnam's National Cyber Security Center (NCSC), and teaching Computer Networks at HUST.

_Outside research, I write at [tieuphuong.com](https://tieuphuong.com)._

<section id="research-focus-section" class="research-focus-section" aria-labelledby="research-focus-title">
  <div class="research-focus-intro">
    <p class="research-focus-label">01 / RESEARCH FOCUS</p>
    <div class="research-focus-summary">
      <h2 id="research-focus-title">Resilient Internet infrastructure and adversary-aware security.</h2>
      <p>My research centers on empirical Internet routing topology, critical infrastructure resilience, and threat-intelligence-driven defense.</p>
    </div>
  </div>
  <div class="research-focus-grid">
    <article class="research-focus-card">
      <p class="research-focus-number">01</p>
      <h3>Internet Routing &amp; AS Topology</h3>
      <p>Empirical Border Gateway Protocol (BGP) analysis, Autonomous System (AS) interconnection modeling, and national Internet exchange (VNIX) peering dynamics.</p>
      <nav class="research-focus-links" aria-label="Internet routing and AS topology links">
        <a href="{{ '/publications/' | relative_url }}">SOICT '26 →</a>
        <a href="{{ '/projects/' | relative_url }}">VN-AS-TOPO ↗</a>
      </nav>
    </article>
    <article class="research-focus-card">
      <p class="research-focus-number">02</p>
      <h3>Critical Infrastructure &amp; Digital Sovereignty</h3>
      <p>Physical and logical mapping of national cyberspace, submarine cable landing dependencies, IP geolocation accuracy, and backbone resilience.</p>
      <nav class="research-focus-links" aria-label="Critical infrastructure and digital sovereignty links">
        <a href="{{ '/projects/' | relative_url }}">CCU CISLAB →</a>
        <a href="{{ '/publications/' | relative_url }}">PUBLICATIONS ↗</a>
      </nav>
    </article>
    <article class="research-focus-card">
      <p class="research-focus-number">03</p>
      <h3>Threat Intelligence &amp; Adversary Infrastructure</h3>
      <p>Automated DNS/WHOIS and Certificate Transparency reconnaissance, brand-impersonation campaign tracking, and rapid malicious-domain takedown.</p>
      <nav class="research-focus-links" aria-label="Threat intelligence and adversary infrastructure links">
        <a href="{{ '/projects/' | relative_url }}">INFRASTRUCTURE TRIAGE →</a>
        <a href="{{ '/cv/' | relative_url }}">CV ↗</a>
      </nav>
    </article>
  </div>
  <nav class="research-focus-footer-links" aria-label="Additional links">
    <a href="{{ '/cv/' | relative_url }}">EXPERIENCE →</a>
    <a href="https://tieuphuong.com" target="_blank" rel="noopener noreferrer">WRITING ↗</a>
  </nav>
</section>

<script>
document.addEventListener("DOMContentLoaded", () => {
  const focus = document.getElementById("research-focus-section"), publications = document.querySelector(".publications");
  if (focus && publications) publications.after(focus);
});
</script>
