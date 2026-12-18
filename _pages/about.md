---
permalink: /
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
<style>
  .papers-section {
    margin-top: 1.6em;
  }
  .papers-section h1 {
    font-weight: 600;
    margin-bottom: 0.15em;
  }
  .paper-entry + h1 {
    margin-top: 0.4em;
  }
  .papers-section h3 {
    font-weight: 600;
    letter-spacing: 0.02em;
    margin-bottom: 0.6em;
  }
  .paper-entry {
    padding: 0.9em 0;
    border-top: 1px solid #ececec;
  }
  .paper-title {
    font-size: 1.05em;
    font-weight: 600;
    color: #2c4258;
    text-decoration: none !important;
  }
  .paper-title:hover {
    color: #17293a;
    text-decoration: none !important;
  }
  .paper-meta {
    font-size: 0.85em;
    color: #767676;
    /* tight leading and no gap between stacked meta lines (authors, updated,
       status); the gap under the title is set separately just below */
    line-height: 1.3;
    margin-top: 0;
  }
  .paper-title + .paper-meta {
    margin-top: 0.3em;
  }
  .paper-meta.paper-status {
    font-size: 0.78em; /* one step below the author line (0.85em) */
  }
  .toggle-row {
    display: flex;
    flex-wrap: wrap;
    /* not the default `stretch`: stretch equalises flex items' MARGIN boxes,
       so the theme's 3.6px bottom margin on <label> set the line height and
       the zero-margin <a> pills stretched their border box to match, making
       the links visibly taller than the dropdowns. */
    align-items: center;
    gap: 0.5em;
    margin-top: 0.7em;
  }
  .toggle-radio {
    position: absolute;
    opacity: 0;
    pointer-events: none;
  }
  .toggle-btn {
    display: inline-block;
    /* <label> picks up a bottom margin from the theme; <a> does not */
    margin: 0;
    cursor: pointer;
    font-size: 0.8em;
    color: #767676;
    padding: 0.28em 0.85em;
    border: 1px solid #dcdcdc;
    border-radius: 999px;
    text-decoration: none !important;
    transition: color 0.15s ease, border-color 0.15s ease, background-color 0.15s ease;
    user-select: none;
  }
  .toggle-btn:hover {
    color: #800000;
    border-color: #800000;
  }
  .toggle-radio:checked + .toggle-btn {
    color: #800000;
    border-color: #800000;
    background-color: #fbf1f1;
  }
  .toggle-panel {
    display: none;
    margin-top: 0.7em;
    padding: 0.9em 1em;
    background-color: #fbf1f1;
    border-radius: 6px;
    font-size: 0.9em;
    line-height: 1.5;
    color: #3a3a3a;
  }
  .toggle-panel a {
    color: #565656;
    text-decoration: underline;
  }
  .toggle-panel a:hover {
    color: #800000;
  }
  #ev-abstract:checked ~ #ev-panel-abstract,
  #ev-media:checked ~ #ev-panel-media,
  #nl-abstract:checked ~ #nl-panel-abstract,
  #solar-abstract:checked ~ #solar-panel-abstract {
    display: block;
  }
  .paper-body {
    display: flex;
    gap: 1.4em;
    align-items: flex-start;
  }
  .paper-body .paper-text {
    flex: 1 1 auto;
    min-width: 0;
  }
  /* A share of the entry, capped in px. A fixed-width figure kept its size
     while the text column shrank with zoom, so it went from ~29% of the column
     at 100% zoom to ~51% at 175% and swamped the text. The percentage keeps its
     share of the entry constant at any zoom; max-width stops it growing past
     its present size on wide screens. */
  .paper-body .paper-figure {
    flex: 0 0 23%;
    width: 23%;
    max-width: 260px;
    aspect-ratio: 320 / 203;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .paper-figure img {
    max-width: 100%;
    max-height: 100%;
    width: auto;
    height: auto;
    object-fit: contain;
    display: block;
    border-radius: 2px;
  }
  @media (max-width: 43.75em) { /* 700px, in ems to match the rest of the site */
    .paper-body {
      flex-direction: column;
    }
    .paper-body .paper-figure {
      /* stacked: full width, natural height, and no basis along the column */
      flex: 0 0 auto;
      width: 100%;
      max-width: none;
      aspect-ratio: auto;
      height: auto;
    }
    .paper-figure img {
      width: 100%;
      height: auto;
    }
  }
</style>

I am a PhD candidate in the Economics Department at the University of Chicago.
<span style="display: block; margin-top: 0.4em;">My research interests are in industrial organization and energy & environmental economics.</span>
<span style="display: block; margin-top: 0.4em;"><b>I am on the 2026-2027 job market.</b> <a href="/files/Maydanchik_CV.pdf">[Academic CV]</a> <a href="/files/Maydanchik_Resume.pdf">[Resume]</a></span>

<div class="papers-section" markdown="0">

<h1>Job Market Paper</h1>

<div class="paper-entry">
  <div class="paper-body">
    <div class="paper-text">
      <a class="paper-title" href="https://www.dropbox.com/scl/fi/r6l3busv6uszk893eujgf/maydanchik_solarsales.pdf?rlkey=r6t0zcaixrw7sp7r1d1l5ljuf&amp;raw=1">Salesforce Competition in Residential Solar</a>
      <div class="paper-meta paper-status">Updated November 2026</div>

      <input type="checkbox" id="solar-abstract" class="toggle-radio" checked>
      <div class="toggle-row">
        <label for="solar-abstract" class="toggle-btn">Abstract</label>
        <a class="toggle-btn toggle-link" href="https://www.dropbox.com/scl/fi/r6l3busv6uszk893eujgf/maydanchik_solarsales.pdf?rlkey=r6t0zcaixrw7sp7r1d1l5ljuf&amp;raw=1">PDF</a>
      </div>
      <div id="solar-panel-abstract" class="toggle-panel">Does selling bring new households into the market, or steal business from rivals? Using data on residential solar installations, a novel registry of salespeople, and utility billing records, I estimate an equilibrium model of California's solar market in which installers set prices and hire salespeople. I find evidence of both effects: salespeople raise installations by 17 percent, but the marginal salesperson brings few new households into solar and pays for itself only by taking sales from rivals. Salesforces that maximized joint industry profits would be 55 percent smaller but install only 4 percent fewer systems. Salespeople also shift sales toward installers with higher costs and markups. Most households that salespeople bring in gain financially with a typical solar loan, but 86 percent would lose money at the higher borrowing rates that concern regulators. Whether salespeople raise social welfare depends on how much subsidies cost relative to the environmental benefits of solar. Under net metering, they lower it. Under less generous net billing, as California recently implemented, and a higher social cost of carbon, they raise it, but the households they bring in earn lower financial returns.</div>
    </div>
    <div class="paper-figure">
      <img src="/images/solarsales_Fig2c.png" alt="Figure from Salesforce Competition in Residential Solar">
    </div>
  </div>
</div>

<h1>Working Papers</h1>

<div class="paper-entry">
  <div class="paper-body">
    <div class="paper-text">
      <a class="paper-title" href="/files/EVTrade.pdf">The Effects of &ldquo;Buy American&rdquo;: Electric Vehicles and the Inflation Reduction Act</a>
      <div class="paper-meta">with Hunt Allcott, Reigner Kane, Joseph S. Shapiro, and Felix Tintelnot</div>
      <div class="paper-meta paper-status">Updated October 2026</div>
      <div class="paper-meta paper-status"><em>Revise and Resubmit</em> at <em>American Economic Review</em></div>

      <input type="checkbox" id="ev-abstract" class="toggle-radio">
      <input type="checkbox" id="ev-media" class="toggle-radio">
      <div class="toggle-row">
        <label for="ev-abstract" class="toggle-btn">Abstract</label>
        <a class="toggle-btn toggle-link" href="/files/EVTrade.pdf">PDF</a>
        <a class="toggle-btn toggle-link" href="https://www.nber.org/papers/w33032">NBER WP</a>
        <label for="ev-media" class="toggle-btn">Media</label>
      </div>
      <div id="ev-panel-abstract" class="toggle-panel">We provide the first ex post microeconomic welfare analysis of the electric vehicle (EV) tax credits in the Inflation Reduction Act (IRA). Relative to pre-IRA policy, the credits generated $1.92 in domestic benefits per dollar of government spending. Relative to having no EV credits, they yielded $1.10 in domestic benefits per dollar of government spending, with subsidy spending of $32,100 per additional EV. A leasing loophole that sidestepped domestic content rules created negative domestic benefits. A prominent example of green industrial policy, the credits harmed foreign countries by shifting surplus to domestic producers and helped them by decreasing CO<sub>2</sub> emissions.</div>
      <div id="ev-panel-media" class="toggle-panel"><a href="https://energyathaas.wordpress.com/2024/10/07/will-the-iras-buy-american-tilt-help-us-electric-vehicles/">Energy Institute Blog</a> &middot; <a href="https://www.nytimes.com/2024/10/07/business/economy/electric-vehicle-tax-credits-study.html">New York Times (October 2024)</a> &middot; <a href="https://www.bloomberg.com/news/articles/2024-11-19/us-electric-vehicle-demand-seen-plunging-27-without-tax-credit">Bloomberg</a> &middot; <a href="https://www.nytimes.com/2024/11/25/business/trump-electric-vehicle-tax-credit.html">New York Times (November 2024)</a> &middot; <a href="https://www.ft.com/content/e8f623e1-c75a-478e-ad8f-aa5b05ef6aa0">Financial Times</a> &middot; <a href="https://finance.yahoo.com/news/not-trivial-ev-sales-could-drop-nearly-30-if-trump-repeals-tax-credit-194135070.html">Yahoo Finance</a></div>
    </div>
    <div class="paper-figure">
      <img src="/images/EVTrade_Fig3.png" alt="Figure from The Effects of Buy American">
    </div>
  </div>
</div>

<div class="paper-entry">
  <div class="paper-body">
    <div class="paper-text">
      <a class="paper-title" href="/files/NLsampling.pdf">Exact Simulation of Nested Logit Errors</a>
      <div class="paper-meta paper-status">Updated December 2026</div>
      <div class="paper-meta paper-status"><em>In preparation for submission</em></div>

      <input type="checkbox" id="nl-abstract" class="toggle-radio">
      <div class="toggle-row">
        <label for="nl-abstract" class="toggle-btn">Abstract</label>
        <a class="toggle-btn toggle-link" href="/files/NLsampling.pdf">PDF</a>
        <a class="toggle-btn toggle-link" href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7538980">SSRN</a>
        <a class="toggle-btn toggle-link" href="https://github.com/MMaydanchik/exact-nl-sim">Code</a>
      </div>
      <div id="nl-panel-abstract" class="toggle-panel">I present a simple, fast, and exact method for simulating nested logit errors for trees of arbitrary depth and structure. Nested logit errors decompose into standard Gumbel and positive stable components, both of which can be drawn in closed form. Versions of this result have long existed across several literatures, which I connect here to give the method in full generality. Monte Carlo simulations show that the method reproduces the nested logit's error distribution and choice probabilities, and timing benchmarks show that it scales well in both draws and parameters. I compare it with two existing numerical methods and three approximations. It is more accurate than the approximations and much faster than the numerical methods, so it should be preferred in applications that require simulated errors.</div>
    </div>
    <div class="paper-figure">
      <img src="/images/NLsampling_Fig2c.png" alt="Figure from Exact Simulation of Nested Logit Errors">
    </div>
  </div>
</div>

<h1>Works in Progress</h1>

<div class="paper-entry">
  <div class="paper-body">
    <div class="paper-text">
      <span class="paper-title">Bunching at Price Ceilings: Evidence from a Solar Rebate</span>
    </div>
  </div>
</div>

</div>
