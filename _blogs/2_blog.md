---
layout: page
title: "Measuring Pre-UPI District Exposure"
description: "Constructing district-level baseline exposure to digital payment shocks across Indian commercial banks using BSR micro-data."
permalink: /policy-blogs/2-blog/
nav: false
---

<style>
  .blog-container {
    display: flex;
    gap: 2.5rem;
    align-items: flex-start;
    margin-top: 1.5rem;
  }
  .blog-left {
    flex: 0 0 58%;
    max-width: 58%;
    color: #111827;
  }
  .blog-right {
    flex: 0 0 38%;
    max-width: 38%;
    display: flex;
    flex-direction: column;
    gap: 1.75rem;
    position: sticky;
    top: 5rem;
  }
  .map-card {
    background: #ffffff;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    padding: 0.5rem;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  }
  .map-card img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 4px;
    background: #ffffff;
  }
  .fig-label {
    font-size: 0.85rem;
    color: #374151 !important;
    margin-top: 0.4rem;
    text-align: center;
    font-weight: 500;
  }
  @media (max-width: 860px) {
    .blog-container {
      flex-direction: column-reverse;
    }
    .blog-left, .blog-right {
      flex: 0 0 100%;
      max-width: 100%;
      position: static;
    }
  }
</style>

<div style="margin-bottom: 1.25rem;">
  <a href="{{ '/policy-blogs/' | relative_url }}" style="display: inline-flex; align-items: center; gap: 0.45rem; font-size: 0.9rem; font-weight: 500; color: #374151; text-decoration: none; padding: 6px 12px; border: 1px solid #d1d5db; border-radius: 6px; background: #f9fafb; transition: all 0.15s ease;">
    <i class="fa-solid fa-arrow-left fa-xs"></i> Back to Policy
  </a>
</div>

<div class="blog-container">

  <!-- Left Column: 60% Write-up -->
  <div class="blog-left">
    <div style="font-size: 0.9rem; color: #4b5563; margin-bottom: 1.25rem;">
      <span><i class="fa-regular fa-calendar"></i> August 2026</span>
      &nbsp;&middot;&nbsp;
      <span><i class="fa-regular fa-clock"></i> 5 min read</span>
      &nbsp;&middot;&nbsp;
      <span><i class="fa-solid fa-tag fa-sm"></i> Payment Economics, Spatial Banking</span>
    </div>

    <h3 style="font-weight: 700; color: #000000; margin-bottom: 0.75rem;">Introduction</h3>
    <p style="line-height: 1.6; margin-bottom: 1rem;">
      In August 25, 2016, major Indian banks rolled out the Unified Payments Interface (UPI) for its customers. However, not all banks adopted the UPI infrasturcture at the same time. This generated differential local shocks across Indian districts. Following the empirical strategy developed in <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5028744" target="_blank" style="color: #1d4ed8; text-decoration: underline;">S. Alok, P. Ghosh, N. Kulkarni, and M. Puri (2025)</a>, spatial exposure is identified by projecting early bank-level participation onto baseline district banking structures prior to rollout.
    </p>

    <h3 style="font-weight: 700; color: #000000; margin-top: 1.5rem; margin-bottom: 0.75rem;">Constructing Exposure via BSR Micro-Data</h3>
    <p style="line-height: 1.6; margin-bottom: 1rem;">
      Using the Reserve Bank of India's Basic Statistical Returns (BSR), we track district-level deposit footprints across scheduled commercial banks in 2016. Exposure measures exploit the pre-period share of early-adopter banks operating within a district:
    </p>

    <ul style="line-height: 1.6; margin-bottom: 1.25rem; padding-left: 1.25rem;">
      <li style="margin-bottom: 0.6rem;">
        <strong>Account Intensity:</strong> The proportion of pre-existing savings and transaction accounts managed by early-adopter banks within district $d$.
      </li>
      <li style="margin-bottom: 0.6rem;">
        <strong>Deposit Amount Intensity:</strong> The aggregate balance share held across early-adopter branches, capturing baseline capital exposure.
      </li>
      <li>
        <strong>Physical Branch Intensity:</strong> The spatial density of branch networks belonging to early-joining institutions.
      </li>
    </ul>

    <h3 style="font-weight: 700; color: #000000; margin-top: 1.5rem; margin-bottom: 0.75rem;">Cross-District Spatial Heterogeneity</h3>
    <p style="line-height: 1.6; margin-bottom: 1rem;">
      The maps on the right demonstrate that early digital payments exposure was not uniform across geography. While metropolitan centers exhibited elevated deposit amount exposure, account and branch intensities captured broad regional corridors in western and southern districts. This orthogonal variation serves as a clean cross-sectional instrument for analyzing subsequent credit growth and local consumption transmission.
    </p>
  </div>

  <!-- Right Column: 40% Visuals -->
  <div class="blog-right">

    <div class="map-card">
      <img src="{{ '/assets/img/00_map_branch_inten_early_16.png' | relative_url }}" alt="Branch Intensity 2016">
      <div class="fig-label"><strong>Figure 1:</strong> Pre-UPI Branch Intensity (2016)</div>
    </div>
    
    <div class="map-card">
      <img src="{{ '/assets/img/00_map_act_inten_early_16.png' | relative_url }}" alt="Account Intensity 2016">
      <div class="fig-label"><strong>Figure 2:</strong> Pre-UPI Account Intensity (2016)</div>
    </div>

    <div class="map-card">
      <img src="{{ '/assets/img/00_map_amt_inten_early_16.png' | relative_url }}" alt="Amount Intensity 2016">
      <div class="fig-label"><strong>Figure 3:</strong> Pre-UPI Amount Intensity (2016)</div>
    </div>

    

  </div>

</div>