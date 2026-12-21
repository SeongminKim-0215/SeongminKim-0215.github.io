---
layout: default
permalink: /publications/
title: Publications
description: "† equal contribution, * corresponding author"
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

<!-- `layout: default` rather than `page`, because the page layout prints one title at
     the top and this page has two, each in the markup that layout uses. -->
<div class="post">

<!-- Hand-picked list in its own order, laid out exactly like the full list below.
     That one comes from papers.bib and this one is written out by hand, so when a
     paper's details change (e.g. an accepted paper gets a DOI), update both. -->
<header class="post-header">
  <h1 class="post-title">Representative papers</h1>
  <p class="post-description">{{ page.description }}</p>
</header>
<article class="rep-papers">
  <div class="publications">
    <ol class="bibliography">
      <li style="list-style-type: 'R1. '">
        <div class="row">
          <div class="col-sm-10">
            <div class="title">Multi-agent debate system for inorganic materials design and synthesis</div>
            <div class="author"><em>S. Kim<sup>†</sup></em>, J. Choi<sup>†</sup>, K. Jang<sup>†</sup>, J. Park, V. Bernales, A. Aspuru-Guzik, and Y. Jung<sup>*</sup></div>
            <div class="periodical"><em>Nature Machine Intelligence</em>, 2026, accepted</div>
            <div class="links"><a href="https://arxiv.org/abs/2601.15743" class="btn btn-sm z-depth-0" role="button">arXiv</a></div>
          </div>
        </div>
      </li>
      <li style="list-style-type: 'R2. '">
        <div class="row">
          <div class="col-sm-10">
            <div class="title">Synthesis-Aware Materials Redesign via Large Language Models</div>
            <div class="author">J. Choi<sup>†</sup>, <em>S. Kim<sup>†</sup></em>, and Y. Jung<sup>*</sup></div>
            <div class="periodical"><em>Journal of the American Chemical Society</em>, 2025, 147(43), 39113–39122</div>
            <div class="links"><a href="https://doi.org/10.1021/jacs.5c07743" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
          </div>
        </div>
      </li>
      <li style="list-style-type: 'R3. '">
        <div class="row">
          <div class="col-sm-10">
            <div class="title">Explainable Synthesizability Prediction of Inorganic Crystal Polymorphs using Large Language Models</div>
            <div class="author"><em>S. Kim</em>, J. Schrier<sup>*</sup>, and Y. Jung<sup>*</sup></div>
            <div class="periodical"><em>Angewandte Chemie International Edition</em>, 2025, 64, e202423950</div>
            <div class="links"><a href="https://doi.org/10.1002/anie.202423950" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
          </div>
        </div>
      </li>
      <li style="list-style-type: 'R4. '">
        <div class="row">
          <div class="col-sm-10">
            <div class="title">Large Language Models for Inorganic Synthesis Predictions</div>
            <div class="author"><em>S. Kim</em>, Y. Jung<sup>*</sup>, and J. Schrier<sup>*</sup></div>
            <div class="periodical"><em>Journal of the American Chemical Society</em>, 2024, 146(29), 19654–19659</div>
            <div class="links"><a href="https://doi.org/10.1021/jacs.4c05840" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
          </div>
        </div>
      </li>
      <li style="list-style-type: 'R5. '">
        <div class="row">
          <div class="col-sm-10">
            <div class="title">Predicting Synthesis Recipes of Inorganic Crystal Materials using Elementwise Template Formulation</div>
            <div class="author"><em>S. Kim</em>, J. Noh, G. Gu, S. Chen, and Y. Jung<sup>*</sup></div>
            <div class="periodical"><em>Chemical Science</em>, 2024, 15, 1039–1045</div>
            <div class="links"><a href="https://doi.org/10.1039/D3SC03538G" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
          </div>
        </div>
      </li>
      <li style="list-style-type: 'R6. '">
        <div class="row">
          <div class="col-sm-10">
            <div class="title">AI for Accelerated Materials Discovery: From Generative Design to Autonomous Realization</div>
            <div class="author">J. Choi<sup>†</sup>, <em>S. Kim<sup>†</sup></em>, J. Park, J. Choi, S. An, and Y. Jung<sup>*</sup></div>
            <div class="periodical"><em>Chemical Reviews</em>, 2026, 126(15), 8644–8693</div>
            <div class="links"><a href="https://doi.org/10.1021/acs.chemrev.6c00154" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
          </div>
        </div>
      </li>
    </ol>
  </div>
</article>

<header class="post-header">
  <h1 class="post-title">Publications</h1>
  <p class="post-description">{{ page.description }}</p>
</header>
<article>

<!-- Filter by authorship. Hidden until the script runs, so it never shows as a dead control. -->
<div class="pub-filter" role="group" aria-label="Filter publications by authorship" hidden>
  <button type="button" data-filter="all" aria-pressed="true">All</button>
  <button type="button" data-filter="first" aria-pressed="false">First authorship</button>
  <button type="button" data-filter="co" aria-pressed="false">Co-authorship</button>
</div>

<!-- One list for everything. Under-review papers (@unpublished) sit first in
     papers.bib, so they lead their year; within a year, file order is page order. -->
<div class="publications" id="published">

{% bibliography --query @* %}

</div>
</article>
</div>

<!-- Inlined rather than linked. As a separate file the script was cached on its own
     URL, so a browser could pair fresh markup with a stale copy of it: the numbering
     shipped and did not appear for anyone who had loaded this page before. Inline, it
     cannot go stale independently of the page that uses it.

     The canonical source is `_includes/pubfilter.js`. `assets/js/pubfilter.js` still
     builds from that same include, so the old URL keeps working for anyone holding
     markup that still links it; without that they would 404 and lose the filter bar
     altogether, which is worse than the bug this change fixes. -->
<script>
  {%- include pubfilter.js -%}
</script>
