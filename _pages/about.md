---
layout: about
title: about
permalink: /
subtitle: Ph.D. student, <a href="https://robustrobotics.github.io/">Robust Robotics Group</a>, MIT CSAIL

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: # nothing under the photo

selected_papers: false # publications are listed in full below instead
social: false # social icons are in the navbar instead (enable_navbar_social in _config.yml)

announcements:
  enabled: false
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I am a Ph.D. student in robotics interested in long-horizon planning under uncertainty for robots operating in large, partially known environments. I develop representations that make planning tractable and validate my approaches in simulation and on real hardware, both indoors and outdoors.

I am advised by Prof. [Nicholas Roy](https://www.csail.mit.edu/person/nicholas-roy) in the [Robust Robotics Group](https://robustrobotics.github.io/) at MIT CSAIL. I received my M.S. in Electrical Engineering and Computer Science from MIT in 2024 and my B.S. in Computer Science from Caltech in 2022.

<div style="clear: both"></div>

<!-- Research and projects, in the same list format as the publications -->
<h2 id="research" class="section-anchor">research</h2>
{% include projects_list.liquid group="research" %}

<h2 id="projects" class="section-anchor">projects</h2>
{% include projects_list.liquid group="projects" %}

<h2 id="publications" class="section-anchor">publications <small class="section-note">* equal contribution</small></h2>
<div class="publications">
<h3>Under Review</h3>
{% bibliography --query @*[category=underreview] %}
<h3>Conference Papers</h3>
{% bibliography --query @*[category=conference] %}
<h3>Workshop Papers</h3>
{% bibliography --query @*[category=workshop] %}
<h3>Theses</h3>
{% bibliography --query @*[category=thesis] %}
</div>
