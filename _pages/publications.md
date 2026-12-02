---
layout: page
permalink: /publications/
title: publications
description: "* denotes equal contribution"
nav: true
anchor: publications
nav_order: 3
---

<!-- _pages/publications.md -->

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
