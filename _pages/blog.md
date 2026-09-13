---
layout: page
permalink: /policy-blogs/
title: Policy Blogs
description: Policy articles, commentary, and research notes.
nav: true
nav_order: 6
---

<style>
  /* Base high-contrast typography */
  .pb-container * {
    color: #111827;
  }
  .pb-entry {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 2.25rem;
    margin-bottom: 2.5rem;
    padding-bottom: 2rem;
    border-bottom: 1px solid #e5e7eb;
  }
  .pb-visual {
    flex: 0 0 50%;
    max-width: 50%;
  }
  .pb-text {
    flex: 1;
  }
  .pb-title {
    font-size: 1.25rem;
    font-weight: 700;
    margin-bottom: 0.35rem;
  }
  .pb-title a {
    color: #000000 !important;
    text-decoration: none;
  }
  .pb-title a:hover {
    color: #8b008b !important;
  }
  .pb-meta {
    font-size: 0.88rem;
    color: #4b5563 !important;
    margin-bottom: 0.65rem;
    line-height: 1.4;
  }
  .pb-desc {
    font-size: 0.95rem;
    line-height: 1.55;
    color: #111827 !important;
    margin-bottom: 0.9rem;
  }
  
  /* Manual FRED wrapper */
  .manual-frame-box {
    width: 100%;
    overflow: hidden;
    border-radius: 8px;
    background: #ffffff;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  }
  .manual-frame-box iframe {
    border: 0;
    transform-origin: top left;
  }

  /* Free-size image / video / slider container */
  .media-holder {
    width: 100%;
    border-radius: 8px;
    overflow: hidden;
    background: #f9fafb;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  }
  .media-holder img, 
  .media-holder video {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  /* Interactive Slider Controls */
  .slider-control-row {
    width: 100%;
    margin-top: 0.6rem;
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }
  .slider-control-row input[type=range] {
    flex: 1;
    cursor: pointer;
  }
  .slider-label {
    font-size: 0.8rem;
    color: #1f2937 !important;
    font-family: monospace;
    font-weight: 600;
    white-space: nowrap;
  }

  @media (max-width: 860px) {
    .pb-entry {
      flex-direction: column;
      gap: 1.5rem;
    }
    .pb-visual {
      flex: 0 0 100%;
      max-width: 100%;
      width: 100%;
    }
  }
</style>

<div class="pb-container">

  <h3 style="font-weight: 800; margin-bottom: 2rem; border-bottom: 2px solid #111827; padding-bottom: 0.5rem;">
    Policy Articles & Commentary
  </h3>

  <!-- Policy 1: Velocity of Money -->
  <div class="pb-entry">
    <div class="pb-visual">
      <div class="manual-frame-box" style="height: 335px;">
        <iframe 
          src="https://fred.stlouisfed.org/graph/graph-landing.php?g=1Y22R&width=670&height=475" 
          scrolling="no" 
          frameborder="0" 
          style="width: 750px; height: 750px; transform: scale(0.65); margin-top: 0px;" 
          allowTransparency="true" 
          loading="lazy">
        </iframe>
      </div>
    </div>
    <div class="pb-text">
      <div class="pb-title">
        <a href="https://fredblog.stlouisfed.org/2026/05/velocity-of-money-the-invisible-pulse-of-the-economy/" target="_blank">Velocity of money: The invisible pulse of the economy</a>
      </div>
      <div class="pb-meta">
        Chakrabarti, K.; Ravikumar, B.; <strong>Som, D.</strong> (2026)<br>
        <em>FRED Blog</em>, Federal Reserve Bank of St. Louis, May 7, 2026.
      </div>
      <p class="pb-desc">
        Tracks long-run trends in the velocity of money across India and the United States, evaluating structural determinants of liquidity and transactional demand.
      </p>
      <a href="https://fredblog.stlouisfed.org/2026/05/velocity-of-money-the-invisible-pulse-of-the-economy/" target="_blank" class="badge bg-primary text-white" style="font-size: 0.85rem; text-decoration: none; padding: 6px 12px; border-radius: 4px; display: inline-flex; align-items: center; gap: 0.35rem;">
        <i class="fa-solid fa-arrow-up-right-from-square"></i> Read Article
      </a>
    </div>
  </div>

  <!-- Policy 2: India's Long Work Year -->
  <div class="pb-entry">
    <div class="pb-visual">
      <div class="manual-frame-box" style="height: 420px;">
        <iframe 
          src="https://fred.stlouisfed.org/graph/graph-landing.php?m=1TT4Z&width=670&height=640" 
          scrolling="no" 
          frameborder="0" 
          style="width: 750px; height: 500px; transform: scale(0.65); margin-top: 0px;" 
          allowTransparency="true" 
          loading="lazy">
        </iframe>
      </div>
    </div>
    <div class="pb-text">
      <div class="pb-title">
        <a href="https://fredblog.stlouisfed.org/2026/04/indias-long-work-year/" target="_blank">India's long work year</a>
      </div>
      <div class="pb-meta">
        Chakrabarti, K.; Ravikumar, B.; <strong>Som, D.</strong> (2026)<br>
        <em>FRED Blog</em>, Federal Reserve Bank of St. Louis, April 9, 2026.
      </div>
      <p class="pb-desc">
        Compares aggregate annual hours worked per worker between India and OECD economies, documenting structural shifts in domestic labor allocation.
      </p>
      <a href="https://fredblog.stlouisfed.org/2026/04/indias-long-work-year/" target="_blank" class="badge bg-primary text-white" style="font-size: 0.85rem; text-decoration: none; padding: 6px 12px; border-radius: 4px; display: inline-flex; align-items: center; gap: 0.35rem;">
        <i class="fa-solid fa-arrow-up-right-from-square"></i> Read Article
      </a>
    </div>
  </div>

  <!-- Policy 3: IWMI Circular Bioeconomy -->
<div class="pb-entry" style="border-bottom: none;">
  <div class="pb-visual">
    <div class="media-holder" style="width: 100%; border-radius: 8px; overflow: hidden; background: #ffffff; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);">
      <img 
        src="{{ '/assets/img/green_bonds.png' | relative_url }}" 
        alt="Emerging economies based on income classification across different regions"
        style="width: 100%; height: auto; display: block; object-fit: contain; padding: 0.5rem;"
      >
    </div>
  </div>
  <div class="pb-text">
    <div class="pb-title">
      <a href="https://hdl.handle.net/10568/163394" target="_blank">Green bonds to facilitate circular bioeconomy in urban centers</a>
    </div>
    <div class="pb-meta">
      Taron, A.; <strong>Som, D.</strong>; <em>et al.</em> (2024)<br>
      <strong>International Water Management Institute (IWMI)</strong>, Colombo.
    </div>
    <p class="pb-desc">
      Institutional framework detailing green debt structures and municipal bond financing mechanisms for urban waste-to-energy projects.
    </p>
    <a href="https://hdl.handle.net/10568/163394" target="_blank" class="badge bg-primary text-white" style="font-size: 0.85rem; text-decoration: none; padding: 6px 12px; border-radius: 4px; display: inline-flex; align-items: center; gap: 0.35rem;">
      <i class="fa-solid fa-arrow-up-right-from-square"></i> Read Article
    </a>
  </div>
</div>

  <!-- Blog Entry 1: UPI Usage -->
  <div class="pb-entry">
    <div class="pb-visual">
      <!-- Changed height to 420px, background to white, and object-fit to contain -->
      <div class="media-holder" style="width: 100%; height: 420px; border-radius: 8px; overflow: hidden; background: #ffffff; border: 1px solid #e5e7eb; display: flex; align-items: center; justify-content: center;">
        <video autoplay loop muted playsinline style="max-width: 100%; max-height: 100%; width: auto; height: auto; object-fit: contain; display: block;">
          <source src="{{ '/assets/video/value_pc_animated.mp4' | relative_url }}" type="video/mp4">
        </video>
      </div>
    </div>
    <div class="pb-text">
      <div class="pb-title">
        <a href="{{ '/policy-blogs/1-blog/' | relative_url }}">Evolution of UPI Usage in Districts</a>
      </div>
      <div class="pb-meta">
        September 2026 &nbsp;&middot;&nbsp; 6 min read
      </div>
      <p class="pb-desc">
        Visualizing month-district-level Unified Payments Interface (UPI) transaction value and volume dynamics since inception across Indian districts.
      </p>
      <a href="{{ '/policy-blogs/1-blog/' | relative_url }}" class="badge bg-primary text-white" style="font-size: 0.85rem; text-decoration: none; padding: 6px 12px; border-radius: 4px; display: inline-flex; align-items: center; gap: 0.35rem;">
        Read Post <i class="fa-solid fa-arrow-right fa-xs"></i>
      </a>
    </div>
  </div>

  <!-- Blog Entry 2: Interactive Frame Slider Placeholder -->
  <div class="pb-entry" style="border-bottom: none;">
    <div class="pb-visual">
      <div class="media-holder" style="aspect-ratio: 16 / 10; display: flex; flex-direction: column; align-items: center; justify-content: center; background: #f3f4f6;">
        <img id="demoFrame" src="{{ '/assets/img/publication_preview/uc-berkeley.png' | relative_url }}" style="width: 100%; height: 82%; object-fit: cover;" alt="Slider frame">
        <div class="slider-control-row" style="padding: 0 0.75rem 0.5rem 0.75rem;">
          <input type="range" min="1" max="3" value="1" step="1" oninput="document.getElementById('demoLabel').innerText = 'Frame ' + this.value + ' / 3'">
          <span class="slider-label" id="demoLabel">Frame 1 / 3</span>
        </div>
      </div>
    </div>
    <div class="pb-text">
      <div class="pb-title">
        <a href="#">Deposit Pass-Through and Rate Inelasticity</a>
      </div>
      <div class="pb-meta">
        August 2026 &nbsp;&middot;&nbsp; 4 min read
      </div>
      <p class="pb-desc">
        Scrub through yearly regression response surfaces documenting monetary policy transmission differentials across bank-groups.
      </p>
      <a href="#" class="badge bg-primary text-white" style="font-size: 0.85rem; text-decoration: none; padding: 6px 12px; border-radius: 4px; display: inline-flex; align-items: center; gap: 0.35rem;">
        Read Post <i class="fa-solid fa-arrow-right fa-xs"></i>
      </a>
    </div>
  </div>

</div>