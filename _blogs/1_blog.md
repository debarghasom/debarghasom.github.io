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
    position: sticky;
    top: 5rem;
  }
  .video-card {
    width: 100%;
    background: #ffffff;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    padding: 0.5rem;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  }
  .video-card video {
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
      position: static;
    }
  }
</style>

<div class="blog-container">

  <!-- 60% Left Text Write-up -->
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

  <!-- 40% Right Stacked Videos -->
  <div class="blog-right">
    
    <!-- Video 1 -->
    <div class="video-card">
      <video 
        src="{{ '/assets/video/value_pc_animated.mp4' | relative_url }}#t=0.001" 
        controls 
        loop 
        muted 
        playsinline 
        preload="auto">
        <source src="{{ '/assets/video/value_pc_animated.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support HTML5 video.
      </video>
      <div class="fig-label"><strong>Figure 1:</strong> UPI Value Per Capita</div>
    </div>

    <!-- Video 2 -->
    <div class="video-card">
      <video 
        src="{{ '/assets/video/volume_pc_animated.mp4' | relative_url }}#t=0.001" 
        controls 
        loop 
        muted 
        playsinline 
        preload="auto">
        <source src="{{ '/assets/video/volume_pc_animated.mp4' | relative_url }}" type="video/mp4">
        Your browser does not support HTML5 video.
      </video>
      <div class="fig-label"><strong>Figure 2:</strong> UPI Volume Per Capita</div>
    </div>

  </div>

</div>