---
layout: page
permalink: /policy-blogs/
title: Policy & Data
description: Policy articles, commentary, and research notes.
nav: true
nav_order: 4
---

<style>
  /* Base high-contrast typography */
  .pb-container * {
    color: #111827;
  }
  .pb-container p a,
  .pb-container p a em,
  .pb-container p a i {
    color: var(--global-theme-color) !important;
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
    Published Articles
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
      Taron, A.; <strong>Som, D.</strong>; Bodach, S.; Gebrezgabher, S. A.; Drechsel, P. (2024)<br>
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

<!-- Section 2: Research Notes & Interactive Posts -->
  <h3 style="font-weight: 800; margin-top: 3.5rem; margin-bottom: 2rem; border-bottom: 2px solid #111827; padding-bottom: 0.5rem; color: #000000 !important;">
    Research Notes & Data Visualizations
  </h3>

<!-- Blog Entry 1: UPI Usage -->
  <div class="pb-entry">
    <div class="pb-visual">
      <div class="media-holder" style="width: 100%; height: 420px; border-radius: 8px; overflow: hidden; background: #ffffff; border: 1px solid #e5e7eb; display: flex; align-items: center; justify-content: center;">
        <img 
          src="{{ '/assets/video/value_pc_animated.gif' | relative_url }}" 
          alt="Evolution of UPI Usage in Districts" 
          style="width: 100%; height: 100%; object-fit: contain; display: block; background: #ffffff;">
      </div>
    </div>
    <div class="pb-text">
      <div class="pb-title">
        Evolution of UPI Usage in Districts
      </div>
      <div class="pb-meta">
        November 2026
      </div>
      <p class="pb-desc">
        A short snapshot visualizing month-district-level Unified Payments Interface (UPI) transaction value and volume dynamics across Indian districts from inception through March 2025. Using the district-level universe of UPI transactions (including P2P and P2M) normalized by WorldPop 2020 population estimates, this visualization stems from an ongoing study in which <a href="https://www.linkedin.com/in/vharun-b-39b442242/" target="_blank" rel="noopener noreferrer">Vharun</a> and I are assisting Prof. <a href="https://sites.google.com/view/shreyabeconomics/" target="_blank" rel="noopener noreferrer">Shreya Bhattacharya</a> and Prof. <a href="https://sites.google.com/view/meenakshishekhar" target="_blank" rel="noopener noreferrer">Meenakshi Shekhar</a>. Completely white cells may also mean there is no record, or I couldn't credibly plot them. Excited to share all our interesting findings soon!
      </p>
    </div>
  </div>

  <!-- Blog Entry 2: Pre-UPI Exposure Slider -->
  <div class="pb-entry" style="border-bottom: none;">
    <div class="pb-visual">
      <div class="media-holder" style="width: 100%; height: 420px; border-radius: 8px; overflow: hidden; background: #ffffff; border: 1px solid #e5e7eb; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 0.5rem;">
        
        <div style="width: 100%; height: 86%; display: flex; align-items: center; justify-content: center;">
          <img 
            id="exposureFrame" 
            src="{{ '/assets/img/00_map_act_inten_early_16.png' | relative_url }}" 
            alt="District UPI Exposure Measure"
            style="width: 100%; height: 100%; object-fit: contain; display: block;">
        </div>

        <!-- Slider Scrub Bar -->
        <div class="slider-control-row" style="width: 90%; margin-top: 0.5rem; display: flex; align-items: center; gap: 0.75rem;">
          <input 
            type="range" 
            min="1" 
            max="3" 
            value="1" 
            step="1" 
            style="flex: 1; cursor: pointer;"
            oninput="switchExposureMap(this.value)">
          <span class="slider-label" id="exposureLabel" style="font-size: 0.8rem; font-weight: 600; color: #1f2937;">1/3: Accounts</span>
        </div>

      </div>
    </div>

    <div class="pb-text">
      <div class="pb-title">
        Measuring Pre-UPI District Exposure
      </div>
      <div class="pb-meta">
        October 2026
      </div>
      <p class="pb-desc">
        This map shows how intensely exposed each district was when UPI initially launched. I constructed this plot using a district-level exposure measure, following <a href="https://www.nber.org/papers/w33259" target="_blank" rel="noopener noreferrer"><em>Breaking Barriers to Financial Access: Cross-Platform Digital Payments and Credit Markets</em> (2025)</a>. Give it a read if you want to understand the exact math and economics behind this gradient map of India, and how credit access in India deepens. The paper computes the first measure (accounts or purple map) at the pincode level (an awesome level of granularity for a country like India) which cannot be shown here. Besides the purple account-exposure map, I also tried plotting the same measure using deposit amounts and the number of branches in a district. Pull the slider to explore. Note that the gradient is relative, and "high" may or may not mean fully exposed. The branches idea partly stemmed from <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4373602" target="_blank" rel="noopener noreferrer"><em>Can Cashless Payments Spur Economic Growth?</em> (2023)</a>, though their empirical setup differs. If you've read this far and are curious about UPI, these two papers are some of the best starting points. [Update: Check my "Evolution of UPI Usage" notes above... I'll be updating some interesting stuff.]
      </p>
    </div>
  </div>

  <script>
    function switchExposureMap(val) {
      const img = document.getElementById('exposureFrame');
      const label = document.getElementById('exposureLabel');
      
      const baseUrl = "{{ '/assets/img/' | relative_url }}";
      if (val == 1) {
        img.src = baseUrl + "00_map_act_inten_early_16.png";
        label.innerText = "1/3: Accounts";
      } else if (val == 2) {
        img.src = baseUrl + "00_map_amt_inten_early_16.png";
        label.innerText = "2/3: Amount";
      } else if (val == 3) {
        img.src = baseUrl + "00_map_branch_inten_early_16.png";
        label.innerText = "3/3: Branches";
      }
    }
  </script>

</div>