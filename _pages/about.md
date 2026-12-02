---
layout: about
title: About
permalink: /
subtitle: Artificial Intelligence Undergraduate
profile:
  align: right
  image: ppee523-profile.png
  image_circular: false
selected_papers: false
social: true
announcements:
  enabled: false
  limit: 5
latest_posts:
  enabled: true
  limit: 3
---

I am an undergraduate student majoring in Artificial Intelligence at Tianjin University. My research interests include large language model post-training, reinforcement learning, alignment, and trustworthy AI. My research experience has focused on security and privacy in federated learning and on parameter-efficient fine-tuning with federated LoRA.

## Research Interests

- Large language models and post-training
- Reinforcement learning and alignment
- Trustworthy artificial intelligence
- Federated learning and parameter-efficient fine-tuning

## Selected Projects

<div class="projects selected-projects">
  <div class="row row-cols-1 row-cols-md-2">
    {% assign selected_projects = site.projects | where: "selected", true | sort: "importance" %}
    {% for project in selected_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>

[View all projects]({{ '/projects/' | relative_url }})
