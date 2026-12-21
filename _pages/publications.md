---
layout: page
permalink: /publications/
title: Publications
description: "† equal contribution, * corresponding author."
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

<!-- Hand-picked list, written out by hand so it can keep its own order and citation
     style. The full list below comes from papers.bib: when a paper's details change
     (e.g. an accepted paper gets a DOI), update both. -->
<section class="rep-papers" aria-labelledby="representative-papers">
  <h2 id="representative-papers">Representative papers</h2>
  <ul>
    <li>
      <span class="rep-label">R1)</span>
      <div>
        <strong>S. Kim<sup>†</sup></strong>, J. Choi<sup>†</sup>, K. Jang<sup>†</sup>, J. Park, V. Bernales, A. Aspuru-Guzik, Y. Jung<sup>*</sup>, “Multi-agent debate system for inorganic materials design and synthesis”, <em>Nat. Mach. Intell.</em> (2026), Accepted.
        <div class="links"><a href="https://arxiv.org/abs/2601.15743" class="btn btn-sm z-depth-0" role="button">arXiv</a></div>
      </div>
    </li>
    <li>
      <span class="rep-label">R2)</span>
      <div>
        J. Choi<sup>†</sup>, <strong>S. Kim<sup>†</sup></strong>, Y. Jung<sup>*</sup>, “Synthesis-Aware Materials Redesign via Large Language Models”, <em>J. Am. Chem. Soc.</em> (2025), 147, 43, 39113–39122. (Selected as Cover Art)
        <div class="links"><a href="https://pubs.acs.org/doi/10.1021/jacs.5c07743" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
      </div>
    </li>
    <li>
      <span class="rep-label">R3)</span>
      <div>
        <strong>S. Kim</strong>, J. Schrier<sup>*</sup>, Y. Jung<sup>*</sup>, “Explainable Synthesizability Prediction of Inorganic Crystal Polymorphs using Large Language Models”, <em>Angew. Chem. Int. Ed.</em> (2025), 64, e202423950.
        <div class="links"><a href="https://onlinelibrary.wiley.com/doi/full/10.1002/anie.202423950" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
      </div>
    </li>
    <li>
      <span class="rep-label">R4)</span>
      <div>
        <strong>S. Kim</strong>, Y. Jung<sup>*</sup>, J. Schrier<sup>*</sup>, “Large Language Models for Inorganic Synthesis Predictions”, <em>J. Am. Chem. Soc.</em> (2024), 146, 29, 19654–19659.
        <div class="links"><a href="https://pubs.acs.org/doi/10.1021/jacs.4c05840" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
      </div>
    </li>
    <li>
      <span class="rep-label">R5)</span>
      <div>
        <strong>S. Kim</strong>, J. Noh, G. Gu, S. Chen, Y. Jung<sup>*</sup>, “Predicting Synthesis Recipes of Inorganic Crystal Materials using Elementwise Template Formulation”, <em>Chem. Sci.</em> (2024), 15, 1039–1045.
        <div class="links"><a href="https://pubs.rsc.org/en/content/articlelanding/2024/sc/d3sc03538g" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
      </div>
    </li>
    <li>
      <span class="rep-label">R6)</span>
      <div>
        J. Choi<sup>†</sup>, <strong>S. Kim<sup>†</sup></strong>, J. Park, J. Choi, S. An, Y. Jung<sup>*</sup>, “AI for Accelerated Materials Discovery: From Generative Design to Autonomous Realization”, <em>Chem. Rev.</em> (2026), 126, 15, 8644–8693.
        <div class="links"><a href="https://doi.org/10.1021/acs.chemrev.6c00154" class="btn btn-sm z-depth-0" role="button">DOI</a></div>
      </div>
    </li>
  </ul>
</section>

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
