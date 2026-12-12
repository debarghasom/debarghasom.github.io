---
layout: page
title: "Evolution of UPI Usage in Districts"
permalink: /policy-blogs/1-blog/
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
    gap: 2rem;
  }
  .gif-card {
    width: 100%;
    background: #ffffff;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    padding: 0.5rem;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  }
  .gif-card img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 4px;
    background: #ffffff;
  }
  .fig-label {
    font-size: 0.85rem;
    color: #374151 !important;
    margin-top: 0.5rem;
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
    }
  }
</style>

<div style="margin-bottom: 1.25rem;">
  <a href="{{ '/policy-blogs/' | relative_url }}" style="display: inline-flex; align-items: center; gap: 0.45rem; font-size: 0.9rem; font-weight: 500; color: #374151; text-decoration: none; padding: 6px 12px; border: 1px solid #d1d5db; border-radius: 6px; background: #f9fafb; transition: all 0.15s ease;">
    <i class="fa-solid fa-arrow-left fa-xs"></i> Back to Policy
  </a>
</div>

<div class="blog-container">

  <div class="blog-left">
    <h3 style="font-weight: 700; color: #000000; margin-bottom: 0.75rem;">Introduction & Empirical Context</h3>
    <p style="line-height: 1.6; margin-bottom: 1.25rem;">
      The rapid adoption of the Unified Payments Interface (UPI) represents a major structural shift in India's retail payments architecture. While aggregate national metrics show exponential transaction growth, spatial and regional adoption patterns across districts remain heterogeneous.
    </p>

    <h3 style="font-weight: 700; color: #000000; margin-top: 1.75rem; margin-bottom: 0.75rem;">Transaction Volume vs. Value Dispersion</h3>
    <p style="line-height: 1.6; margin-bottom: 1rem;">
      Examining district-level data reveals significant divergence between transaction density (volume per capita) and aggregate liquidity allocation (value per capita):
    </p>
    <ul style="line-height: 1.6; margin-bottom: 1.25rem; padding-left: 1.25rem;">
      <li style="margin-bottom: 0.5rem;">
        <strong>Volume Penetration:</strong> Retail micropayments spread rapidly through tier-2 and rural districts following smartphone diffusion.
      </li>
      <li>
        <strong>Value Concentration:</strong> Transaction value remains heavily skewed toward metropolitan economic nodes, reflecting existing banking and commercial networks.
      </li>
    </ul>

    <h3 style="font-weight: 700; color: #000000; margin-top: 1.75rem; margin-bottom: 0.75rem;">Spatial Spillover & Branch Networks</h3>
    <p style="line-height: 1.6; margin-bottom: 1.25rem;">
      Spatial econometric estimation indicates strong positive neighborhood spillovers across contiguous districts. Commercial bank branch density and institutional infrastructure continue to serve as key prerequisites determining the velocity of digital transaction adoption.
    </p>
  </div>

  <div class="blog-right">
    
    <div class="gif-card">
      <img 
        src="{{ '/assets/video/value_pc_animated.gif' | relative_url }}" 
        alt="Figure 1: UPI Value Per Capita">
      <div class="fig-label"><strong>Figure 1:</strong> UPI Value Per Capita</div>
    </div>

    <div class="gif-card">
      <img 
        src="{{ '/assets/video/volume_pc_animated.gif' | relative_url }}" 
        alt="Figure 2: UPI Volume Per Capita">
      <div class="fig-label"><strong>Figure 2:</strong> UPI Volume Per Capita</div>
    </div>

  </div>

</div>