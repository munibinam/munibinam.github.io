---
permalink: /
title: ""
excerpt: "Postdoctoral Research Associate at the University of Florida"
author_profile: true
redirect_from:
  - /about/
  - /about.html
classes: wide
---

<style>
/* Modern, Minimalist Academic Design */

:root {
  --primary-color: #2c3e50;
  --accent-color: #3498db;
  --text-color: #333;
  --light-bg: #f8f9fa;
  --border-color: #e1e4e8;
  --hover-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

/* Removed hero section styles */

.focus-areas {
  text-align: center;
  padding: 2em 0;
  margin: 2em 0;
  background-color: var(--light-bg);
  border: 1px solid var(--border-color);
  border-radius: 16px;
}

.focus-areas h2 {
  font-size: 1.1em;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #666;
  margin-bottom: 1em;
  font-weight: 500;
}

.focus-fields {
  font-size: 1.05em;
  color: var(--text-color);
  font-weight: 400;
}

.chapter-section {
  background: white;
  padding: 1.8em;
  margin: 1.5em 0;
  border: 1px solid var(--border-color);
  border-radius: 16px;
  transition: all 0.2s ease;
}

/* Removed hover effects - using scroll animations instead */

.chapter-number {
  display: inline-block;
  color: var(--primary-color);
  font-weight: 600;
  font-size: 0.9em;
  margin-bottom: 0.5em;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.chapter-title {
  font-size: 1.2em;
  color: var(--primary-color);
  margin-bottom: 0.8em;
  font-weight: 500;
  line-height: 1.4;
}

.chapter-title a {
  color: var(--primary-color);
  text-decoration: none;
  border-bottom: 1px solid transparent;
  transition: all 0.2s ease;
}

.chapter-title a:hover {
  color: var(--accent-color);
  border-bottom-color: var(--accent-color);
}

.chapter-section p {
  color: #555;
  line-height: 1.6;
  font-size: 0.95em;
  margin-bottom: 1em;
}

.chapter-meta {
  display: flex;
  gap: 1em;
  flex-wrap: wrap;
  margin-top: 1em;
  padding-top: 1em;
  border-top: 1px solid var(--border-color);
}

.status-badge {
  display: inline-block;
  background-color: var(--light-bg);
  color: #666;
  padding: 0.3em 0.8em;
  font-size: 0.8em;
  font-weight: 500;
  border: 1px solid var(--border-color);
  border-radius: 8px;
}

.chapter-link-small {
  display: inline-block;
  color: var(--accent-color);
  font-size: 0.8em;
  text-decoration: none;
  border-bottom: 1px solid rgba(52, 152, 219, 0.3);
}

.chapter-link-small:hover {
  border-bottom-color: var(--accent-color);
}

.background-section {
  background-color: white;
  padding: 2em;
  margin: 3em 0;
  border: 1px solid var(--border-color);
  border-radius: 16px;
}

.background-section h3 {
  color: var(--primary-color);
  font-size: 1.3em;
  margin-bottom: 1.5em;
  font-weight: 400;
}

.background-section ul {
  margin-bottom: 1.5em;
}

.background-section li {
  margin-bottom: 0.7em;
  line-height: 1.7;
  color: #555;
}

.background-section strong {
  color: var(--text-color);
}

.connect-section {
  background-color: var(--light-bg);
  padding: 1.5em 2em;
  text-align: left;
  margin: 2em 0;
  border: 1px solid var(--border-color);
  border-radius: 16px;
}

.connect-section h3 {
  color: var(--primary-color);
  font-size: 1.2em;
  margin-bottom: 0.8em;
  font-weight: 400;
}

.connect-section p {
  margin-bottom: 1em;
  line-height: 1.6;
  color: #555;
  font-size: 0.95em;
}

.connect-links {
  line-height: 1.7;
  font-size: 0.95em;
}

.connect-links a {
  color: var(--accent-color);
  text-decoration: none;
  border-bottom: 1px solid rgba(52, 152, 219, 0.3);
  transition: border-color 0.2s ease;
}

.connect-links a:hover {
  border-bottom-color: var(--accent-color);
}

/* Personal Interests Section */
.personal-intro {
  text-align: center;
  max-width: 750px;
  margin: 0 auto 3em auto;
  padding: 0 1em;
  font-size: 1.05em;
  color: #666;
  line-height: 1.8;
}

.personal-section {
  background: white;
  padding: 2em;
  margin: 2em 0;
  border: 1px solid var(--border-color);
  border-radius: 16px;
}

.personal-section h3 {
  color: var(--primary-color);
  font-size: 1.3em;
  margin-bottom: 1em;
  font-weight: 400;
}

.personal-section .emoji {
  font-size: 1.2em;
  margin-right: 0.3em;
}

.personal-section p {
  color: #555;
  line-height: 1.7;
  margin-bottom: 1.5em;
}

.photo-gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5em;
  margin-top: 2em;
}

.photo-item {
  position: relative;
  overflow: hidden;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: all 0.3s ease;
}

.photo-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 4px 15px rgba(0,0,0,0.15);
}

.photo-item img {
  width: 100%;
  height: 300px;
  object-fit: cover;
  display: block;
}

.photo-caption {
  padding: 0.8em;
  background: white;
  text-align: center;
  color: #666;
  font-size: 0.9em;
  border-top: 1px solid var(--border-color);
}

.portfolio-link {
  display: inline-block;
  color: var(--accent-color);
  text-decoration: none;
  font-weight: 500;
  font-size: 1.05em;
  padding: 0.8em 1.5em;
  border: 2px solid var(--accent-color);
  border-radius: 12px;
  transition: all 0.3s ease;
}

.portfolio-link:hover {
  background: var(--accent-color);
  color: white;
}

@media (max-width: 768px) {
  .hero-section h1 { font-size: 1.8em; }
  .hero-section .subtitle { font-size: 1em; }
  .chapter-section { padding: 1.5em; }
  .background-section { padding: 1.5em; }

  .photo-gallery {
    grid-template-columns: 1fr;
  }

  .photo-item img {
    height: 250px;
  }

  .personal-section {
    padding: 1.5em;
  }
}

.news-section {
  background: white;
  padding: 1.5em 2em;
  margin: 1.5em 0;
  border: 1px solid var(--border-color);
  border-radius: 16px;
}

.news-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.news-list li {
  display: flex;
  gap: 1.2em;
  padding: 0.7em 0;
  border-bottom: 1px solid var(--border-color);
  color: #555;
  font-size: 0.95em;
  line-height: 1.6;
}

.news-list li:last-child {
  border-bottom: none;
}

.news-date {
  flex: 0 0 5.5em;
  color: var(--primary-color);
  font-weight: 600;
  font-size: 0.9em;
}

@media (max-width: 768px) {
  .news-section { padding: 1em 1.2em; }
  .news-list li { flex-direction: column; gap: 0.2em; }
}
</style>

## About

I am an applied economist and Postdoctoral Research Associate in the Natural Resource Economics Program at the University of Florida's Southwest Florida Research and Education Center (Food and Resource Economics). My research uses econometric methods to study how agriculture and water resources respond to extreme weather and policy, with the goal of producing rigorous evidence that informs resource management.

At UF, I also work on the economics of Florida citrus and specialty crops, turning research into decision-support tools and articles for growers and extension audiences. I received my Ph.D. in Agricultural Economics from the University of Kentucky in 2026.

<div class="focus-areas">
  <h2>Research Fields</h2>
  <div class="focus-fields">
    Agricultural Economics • Agricultural Policy • Environmental &amp; Resource Economics • Water Resource Management • Applied Econometrics • Production Economics
  </div>
</div>

## Recent Highlights

<div class="news-section">
  <ul class="news-list">
    <li><span class="news-date">Nov 2026</span><span>New <em>Southern Ag Today</em> article: <a href="https://southernagtoday.org/2026/11/23/organic-citrus-national-growth-southern-decline/" target="_blank">Organic Citrus: National Growth, Southern Decline</a></span></li>
    <li><span class="news-date">Nov 2026</span><span>Invited speaker on the economics of organic citrus production at <a href="https://organic-center.org/science-grove-research-organic-solutions-citrus-greening" target="_blank">Science in the Grove</a>, The Organic Center</span></li>
    <li><span class="news-date">2026</span><span>Released the <a href="https://swfrec.ifas.ufl.edu/apps/FLCitrus_CoverCrops_PlanningTool.html" target="_blank">Cover Crops Planning Tool for Florida Citrus</a>, an interactive decision-support tool for growers</span></li>
    <li><span class="news-date">2026</span><span>Seminar at Mississippi State University, Department of Agricultural Economics</span></li>
    <li><span class="news-date">2026</span><span>Completed my Ph.D. at the University of Kentucky and joined the University of Florida as a Postdoctoral Research Associate</span></li>
    <li><span class="news-date">2025</span><span>1st place, Job Market Paper Competition, Southern Agricultural Economics Association</span></li>
  </ul>
</div>

## Selected Research

<div class="chapter-section" id="job-market-paper">
  <div class="chapter-number">Job Market Paper</div>
  <div class="chapter-title">
    <a href="https://www.dropbox.com/scl/fi/cgcfv59vz63c433yha5wu/Job_Market_Paper_INAM.pdf?rlkey=cy58pr2e0fi9k6vgcowmjtr6p&amp;e=1&amp;st=gqz4tzew&amp;dl=0" target="_blank">Measuring Extreme Weather and its Effects on Agricultural Productivity in the United States</a>
  </div>

  <p>Many weather exposure measures are nonlinear transformations of interpolated station data. Because transformation and spatial interpolation do not commute, the order in which they are applied matters. Using weather from 1940 to 2024, I show that interpolating before transforming compresses the extreme-heat tail with cross-validated deviations exceeding 40 percent at 35 degrees Celsius. This compression propagates into yield-damage estimates primarily through measured inputs rather than estimated coefficients, and into downstream conclusions about crop insurance pricing, farmer adaptation and warming projections.</p>

  <div class="chapter-meta">
    <span class="status-badge">Under Review: <em>AER: Insights</em></span>
    <span class="status-badge">1st Place, SAEA Job Market Paper Competition</span>
  </div>
</div>

<div class="chapter-section">
  <div class="chapter-number">With Steven Buck</div>
  <div class="chapter-title">Extreme Weather and Drinking Water Quality: Evidence from Kentucky</div>

  <p>Daily weather aggregates can mask the temporal patterns that affect drinking water contamination. Using hourly weather data and water compliance samples from Kentucky community water systems (2005–2024), we show that disinfection byproduct concentrations respond most strongly to sustained heat, whereas microbial contamination responds most strongly to short-duration precipitation intensity. A shift from the 25th to 75th percentile of the 14-day temperature distribution raises trihalomethane concentrations by 42 percent, and each 5 mm per hour increase in peak hourly rainfall intensity raises total coliform detection by about 12 percent relative to baseline. Temperature effects on disinfection byproducts are about twice as large in communities with high poverty rates, and at high temperatures, the effects continue to rise in small systems but level off in larger systems.</p>

  <div class="chapter-meta">
    <span class="status-badge">Under Review: <em>Water Resources Research</em></span>
    <span class="chapter-link-small">Paper available upon request</span>
  </div>
</div>

<div class="chapter-section">
  <div class="chapter-number">With Mehdi Nemati and Steven Buck</div>
  <div class="chapter-title">
    <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5901666" target="_blank">Lot Size Composition and the Welfare Effects of Water Conservation Mandates</a>
  </div>

  <p>We examine how lot size composition and housing wealth shape price elasticity, conservation under California’s 2015 drought mandate, and the resulting welfare costs. Using a panel of water agencies, we exploit within-agency temporal variation in housing characteristics. Agencies with more large-lot parcels are more price responsive, while wealthier agencies are less so. The mandate reduced consumption across all agency types, including those with near-zero price elasticity. Agencies with the least elastic demand bear the highest welfare cost per unit saved. The findings indicate that mandates reduce use even where prices do not, so the two instruments reach different groups rather than being interchangeable.</p>

  <div class="chapter-meta">
    <span class="status-badge">Under Review: <em>Water Economics and Policy</em></span>
  </div>
</div>

<div class="chapter-section">
  <div class="chapter-number">With Tara Wade and K. Amon</div>
  <div class="chapter-title">Can Antibiotic Trunk Injection Restore Citrus Profitability in Florida? Evidence from a Grower Survey</div>

  <p>Using a survey of Florida citrus growers, we examine the adoption of oxytetracycline trunk injection to manage citrus greening, whether growers recover its costs, and the barriers that limit its use.</p>

  <div class="chapter-meta">
    <span class="status-badge">Under Review: <em>Food Policy</em></span>
  </div>
</div>

<p style="text-align: center; margin-top: 2em;">
  <a href="/publications/" class="portfolio-link">All Research &amp; Talks →</a>
  <a href="/extension/" class="portfolio-link" style="margin-left: 0.8em;">Extension Work →</a>
</p>

<div class="background-section">
  <h3>Academic Background</h3>
  <ul>
    <li><strong>Postdoctoral Research Associate, Food and Resource Economics</strong> — University of Florida, 2026–Present</li>
    <li><strong>Ph.D., Agricultural Economics</strong> — University of Kentucky, 2026</li>
    <li><strong>Visiting Graduate Student</strong> — University of California, Riverside, 2022</li>
    <li><strong>M.A., Economics</strong> — Vanderbilt University, 2020</li>
    <li><strong>B.S., Economics</strong> — National University of Sciences and Technology, 2017</li>
  </ul>

  <h3>Honors and Awards</h3>
  <ul>
    <li><strong>1st Place, Job Market Paper Competition</strong> — Southern Agricultural Economics Association, 2025</li>
    <li><strong>3rd Place, Poster Competition</strong> — Southern Agricultural Economics Association, 2023</li>
    <li><strong>James S. and Rosemary Worley Award</strong> — Vanderbilt University, 2020</li>
    <li><strong>Full-Tuition Merit Scholarship</strong> — Vanderbilt University, 2018–2020</li>
  </ul>

  <h3>Technical Skills</h3>
  <ul>
    <li><strong>Econometric Methods:</strong> Panel data analysis, spatial econometrics, causal inference, difference-in-differences</li>
    <li><strong>Programming &amp; Software:</strong> R, Stata, Python, SPSS, GAMS, AIMMS, Mathematica, ArcGIS/QGIS, LaTeX, high-performance computing (HPC/SLURM)</li>
    <li><strong>Data:</strong> Large-scale climate datasets (PRISM, NOAA), agricultural surveys (NASS), EPA environmental monitoring data, grower surveys</li>
  </ul>
</div>

---

## Beyond Research

<div class="personal-section">
  <h3>Running</h3>
  <p>When not working, I enjoy going out for a run or doing other physical activities like hiking and biking.</p>

  <div class="photo-gallery">
    <div class="photo-item">
      <img src="/images/personal/running_finish.jpg" alt="3rd Place Horse Capital Marathon" loading="lazy">
      <div class="photo-caption">3rd Place Horse Capital Marathon</div>
    </div>
    <div class="photo-item">
      <img src="/images/personal/running_gobbler_2024.jpg" alt="The Gobbler Half Marathon" loading="lazy">
      <div class="photo-caption">The Gobbler Half Marathon</div>
    </div>
    <div class="photo-item">
      <img src="/images/personal/running_marathon_2024.jpg" alt="Survive the Night Marathon Relay" loading="lazy">
      <div class="photo-caption">Survive the Night Marathon Relay</div>
    </div>
  </div>
</div>

<div class="personal-section">
  <h3>Photography</h3>
  <p>I am also a hobbyist photographer and like to travel and photograph different landscapes, wildlife and nature.</p>

  <div class="photo-gallery">
    <div class="photo-item">
      <img src="/images/personal/house_finch_2.JPG" alt="House Finch" loading="lazy">
      <div class="photo-caption">House Finch</div>
    </div>
    <div class="photo-item">
      <img src="/images/personal/white_sands.jpg" alt="White Sands National Park" loading="lazy">
      <div class="photo-caption">White Sands National Park</div>
    </div>
    <div class="photo-item">
      <img src="/images/personal/fall_colors.JPG" alt="Fall Colors" loading="lazy">
      <div class="photo-caption">Fall Colors</div>
    </div>
  </div>

  <p style="text-align: center; margin-top: 2em;">
    <a href="/photography/" class="portfolio-link">View Photography Portfolio →</a>
  </p>
</div>

---

## Contact

<div class="connect-section">
  <h3>Let's Connect</h3>
  <p>Please reach out if you want to discuss research collaborations or just want to talk about anything.</p>
  
  <div class="connect-links">
    <strong>Email:</strong> <a href="mailto:inamm@ufl.edu">inamm@ufl.edu</a><br>
    <strong>Location:</strong> 2685 State Road 29 North Immokalee, FL 34142<br>
    <strong>Center:</strong> <a href="https://swfrec.ifas.ufl.edu/" target="_blank">Southwest Florida Research and Education Center, University of Florida</a>
  </div>
</div>

---
