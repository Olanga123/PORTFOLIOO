<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ayushman Ojha — Resume</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,400&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --ink: #0f0f14;
    --ink2: #3a3a4a;
    --ink3: #6b6b80;
    --surface: #ffffff;
    --surface2: #f7f6ff;
    --accent1: #5c3bff;
    --accent2: #ff3b7a;
    --accent3: #00c9a7;
    --accent4: #ff8c42;
    --tag-bg: #ede9ff;
    --tag-fg: #4427cc;
    --rule: #e2deff;
  }

  body {
    font-family: 'DM Sans', sans-serif;
    background: #f0eeff;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    padding: 40px 20px;
  }

  .page {
    width: 820px;
    background: var(--surface);
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 20px 80px rgba(92,59,255,0.18), 0 4px 24px rgba(0,0,0,0.08);
    position: relative;
  }

  /* LEFT ACCENT STRIPE */
  .page::before {
    content: '';
    position: absolute;
    left: 0; top: 0; bottom: 0;
    width: 5px;
    background: linear-gradient(180deg, #5c3bff 0%, #ff3b7a 40%, #00c9a7 70%, #ff8c42 100%);
  }

  /* HEADER */
  .header {
    background: linear-gradient(135deg, #1a0a4a 0%, #2d1278 50%, #1a0a4a 100%);
    padding: 40px 48px 36px 56px;
    position: relative;
    overflow: hidden;
  }

  .header::after {
    content: '';
    position: absolute;
    right: -60px; top: -60px;
    width: 260px; height: 260px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(255,59,122,0.25) 0%, transparent 70%);
    pointer-events: none;
  }

  .header-dot {
    position: absolute;
    left: 200px; bottom: -40px;
    width: 180px; height: 180px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(92,59,255,0.3) 0%, transparent 70%);
  }

  .name {
    font-family: 'Syne', sans-serif;
    font-size: 46px;
    font-weight: 800;
    color: #ffffff;
    letter-spacing: -1px;
    line-height: 1;
    margin-bottom: 6px;
    position: relative;
  }

  .name span {
    color: #ff3b7a;
  }

  .title-tag {
    display: inline-block;
    background: rgba(92,59,255,0.6);
    border: 1px solid rgba(255,255,255,0.2);
    color: #c8baff;
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 4px 12px;
    border-radius: 20px;
    margin-bottom: 20px;
    position: relative;
  }

  .contact-row {
    display: flex;
    flex-wrap: wrap;
    gap: 6px 20px;
    position: relative;
  }

  .contact-item {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 12.5px;
    color: rgba(255,255,255,0.75);
    text-decoration: none;
  }

  .contact-item:hover { color: #ff3b7a; }

  .contact-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  /* BODY */
  .body {
    display: grid;
    grid-template-columns: 1fr 240px;
    gap: 0;
  }

  .main-col {
    padding: 32px 40px 32px 56px;
    border-right: 1px solid var(--rule);
  }

  .side-col {
    padding: 32px 32px 32px 28px;
    background: var(--surface2);
  }

  /* SECTION HEADERS */
  .section-label {
    font-family: 'Syne', sans-serif;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--accent1);
    margin-bottom: 14px;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .section-label::after {
    content: '';
    flex: 1;
    height: 1.5px;
    background: linear-gradient(90deg, var(--rule), transparent);
  }

  /* EXPERIENCE */
  .exp-item { margin-bottom: 22px; }

  .exp-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 3px;
  }

  .exp-role {
    font-family: 'Syne', sans-serif;
    font-size: 14px;
    font-weight: 700;
    color: var(--ink);
  }

  .exp-date {
    font-size: 11px;
    color: var(--surface);
    background: var(--accent1);
    padding: 2px 9px;
    border-radius: 20px;
    font-weight: 500;
    white-space: nowrap;
    flex-shrink: 0;
    margin-left: 8px;
  }

  .exp-company {
    font-size: 12px;
    color: var(--accent3);
    font-weight: 500;
    margin-bottom: 8px;
  }

  ul.bullets {
    list-style: none;
    padding: 0;
  }

  ul.bullets li {
    font-size: 12.5px;
    color: var(--ink2);
    line-height: 1.6;
    padding-left: 14px;
    position: relative;
    margin-bottom: 4px;
  }

  ul.bullets li::before {
    content: '';
    position: absolute;
    left: 0; top: 8px;
    width: 5px; height: 5px;
    border-radius: 50%;
    background: var(--accent2);
  }

  ul.bullets li strong {
    color: var(--ink);
    font-weight: 500;
  }

  /* PROJECTS */
  .project-item {
    margin-bottom: 20px;
    padding: 14px 16px;
    border-radius: 12px;
    border-left: 3px solid var(--accent1);
    background: linear-gradient(135deg, #faf9ff, #f7f6ff);
    position: relative;
  }

  .project-item:nth-child(2) { border-left-color: var(--accent2); }
  .project-item:nth-child(3) { border-left-color: var(--accent3); }

  .project-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 4px;
    flex-wrap: wrap;
    gap: 4px;
  }

  .project-name {
    font-family: 'Syne', sans-serif;
    font-size: 13px;
    font-weight: 700;
    color: var(--ink);
  }

  .project-year {
    font-size: 11px;
    color: var(--ink3);
    font-weight: 400;
  }

  .project-stack {
    font-size: 11px;
    color: var(--accent1);
    font-weight: 500;
    margin-bottom: 7px;
    font-style: italic;
  }

  .project-item:nth-child(2) .project-stack { color: var(--accent2); }
  .project-item:nth-child(3) .project-stack { color: var(--accent3); }

  /* SIDEBAR */
  .side-section { margin-bottom: 26px; }

  .skill-group { margin-bottom: 12px; }

  .skill-group-name {
    font-size: 10.5px;
    font-weight: 500;
    color: var(--ink3);
    text-transform: uppercase;
    letter-spacing: 1px;
    margin-bottom: 6px;
  }

  .tags {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
  }

  .tag {
    background: var(--tag-bg);
    color: var(--tag-fg);
    font-size: 11px;
    font-weight: 500;
    padding: 3px 9px;
    border-radius: 20px;
  }

  .tag.green { background: #d4f5ee; color: #0a6b52; }
  .tag.pink  { background: #ffe4ee; color: #b02052; }
  .tag.amber { background: #fff0e0; color: #9a5000; }
  .tag.gray  { background: #eeeeee; color: #444; }

  /* EDUCATION SIDEBAR */
  .edu-box {
    background: linear-gradient(135deg, #1a0a4a, #2d1278);
    border-radius: 12px;
    padding: 16px;
    color: #fff;
  }

  .edu-school {
    font-family: 'Syne', sans-serif;
    font-size: 12.5px;
    font-weight: 700;
    color: #fff;
    line-height: 1.4;
    margin-bottom: 4px;
  }

  .edu-degree {
    font-size: 11px;
    color: rgba(255,255,255,0.65);
    margin-bottom: 6px;
    line-height: 1.4;
  }

  .edu-date {
    display: inline-block;
    background: rgba(255,59,122,0.7);
    color: #fff;
    font-size: 10.5px;
    padding: 2px 9px;
    border-radius: 20px;
    font-weight: 500;
  }

  /* ACHIEVEMENTS */
  .achievement {
    display: flex;
    gap: 10px;
    margin-bottom: 10px;
    align-items: flex-start;
  }

  .ach-icon {
    width: 24px; height: 24px;
    border-radius: 6px;
    display: flex; align-items: center; justify-content: center;
    font-size: 13px;
    flex-shrink: 0;
  }

  .ach-text {
    font-size: 12px;
    color: var(--ink2);
    line-height: 1.5;
  }

  .ach-text strong { color: var(--ink); font-weight: 500; }

  /* PRINT */
  @media print {
    body { background: white; padding: 0; }
    .page {
      width: 100%;
      border-radius: 0;
      box-shadow: none;
    }
  }
</style>
</head>
<body>

<div class="page">

  <!-- HEADER -->
  <div class="header">
    <div class="header-dot"></div>
    <div class="name">Ayushman</div>
    <div class="title-tag">Data Analyst · Data Science · ML · Python · SQL</div>
    <div class="contact-row">
      <a href="mailto:ayushman400899@gmail.com" class="contact-item"><span class="contact-dot" style="background:#ff3b7a"></span>ayushman400899@gmail.com</a>
      <a href="tel:+919031999843" class="contact-item">
        <span class="contact-dot" style="background:#00c9a7"></span>
        +91-90319 99843
      </a>
      <a href="https://www.linkedin.com/in/master-ayush-man-44379821a" class="contact-item" target="_blank">
        <span class="contact-dot" style="background:#5c3bff"></span>
        linkedin.com/in/master-ayush-man
      </a>
      <a href="https://github.com/Olanga123" class="contact-item" target="_blank">
        <span class="contact-dot" style="background:#ff8c42"></span>
        github.com/Olanga123
      </a>
      <span class="contact-item">
        <span class="contact-dot" style="background:#c8baff"></span>
        Noida, UP, India
      </span>
    </div>
  </div>

  <!-- BODY -->
  <div class="body">

    <!-- MAIN COLUMN -->
    <div class="main-col">

      <!-- EXPERIENCE -->
      <div class="section-label">Experience</div>

      <div class="exp-item">
        <div class="exp-header">
          <div class="exp-role">Data &amp; Streaming Analytics Intern</div>
          <div class="exp-date">May – Jul 2025</div>
        </div>
        <div class="exp-company">Planetcast Media Services Ltd., Noida</div>
        <ul class="bullets">
          <li>Designed and automated an end-to-end video streaming pipeline converting MP4 to HLS using <strong>Python &amp; FFmpeg</strong>, reducing media processing latency by <strong>30%</strong>.</li>
          <li>Built a scalable content delivery system with <strong>NGINX</strong> and secure tunneling, improving playback reliability across concurrent streams.</li>
          <li>Authored technical documentation and performance benchmark reports adopted by internal operations teams.</li>
          <li>Collaborated with senior engineers to translate business requirements into production-ready solutions.</li>
        </ul>
      </div>

      <!-- PROJECTS -->
      <div class="section-label" style="margin-top:6px;">Projects</div>

      <div class="project-item">
        <div class="project-header">
          <div class="project-name">Federated Learning — Statistical Performance Analysis</div>
          <div class="project-year">2025</div>
        </div>
        <div class="project-stack">Python · TensorFlow · Pandas · Matplotlib · Scikit-Learn · OpenCV</div>
        <ul class="bullets">
          <li>Orchestrated <strong>EDA and statistical benchmarking</strong> across <strong>10,000+ samples</strong> on 5 decentralised nodes, achieving <strong>95% model accuracy</strong> with full data privacy.</li>
          <li>Quantified a <strong>35% reduction in inference cost</strong> via accuracy-vs-compute trade-off analysis, documented with Matplotlib visualisations and a structured performance report.</li>
          <li>Applied <strong>data distribution analysis</strong> and clustering to resolve non-IID skew, improving model convergence by <strong>22%</strong>.</li>
        </ul>
      </div>

      <div class="project-item">
        <div class="project-header">
          <div class="project-name">E-Commerce Order Analytics — Food Platform</div>
          <div class="project-year">2024</div>
        </div>
        <div class="project-stack">Python · Pandas · Matplotlib · MongoDB · Node.js · Docker</div>
        <ul class="bullets">
          <li>Designed an <strong>analytical MongoDB schema</strong> enabling fast aggregation queries for <strong>revenue KPI tracking and business reporting</strong>.</li>
          <li>Conducted <strong>sales trend analysis</strong> with Pandas to surface peak demand windows, informing inventory and pricing decisions.</li>
          <li>Containerised analytics services with <strong>Docker Compose</strong>, reducing deployment time by <strong>60%</strong> across dev and staging environments.</li>
        </ul>
      </div>

      <div class="project-item">
        <div class="project-header">
          <div class="project-name">Candidate Analytics Platform — SignalHire <span style="font-size:10px;color:#6b6b80;font-weight:400;">(In Progress)</span></div>
          <div class="project-year">2026</div>
        </div>
        <div class="project-stack">Python · Flask · MongoDB · Plotly · Node.js · React.js · LLM APIs</div>
        <ul class="bullets">
          <li>Spearheading an <strong>AI-driven hiring analytics platform</strong> generating candidate scoring dashboards, pass/fail KPIs, and performance trend visualisations for recruiters.</li>
          <li>Engineering a <strong>real-time ETL data pipeline</strong> ingesting LLM-evaluated responses into MongoDB, enabling structured aggregation across multi-role hiring campaigns.</li>
          <li>Delivering <strong>Plotly dashboards</strong> surfacing ranked candidate insights, targeting <strong>70% reduction</strong> in manual screening effort.</li>
        </ul>
      </div>

    </div>

    <!-- SIDEBAR -->
    <div class="side-col">

      <!-- EDUCATION -->
      <div class="side-section">
        <div class="section-label" style="color:#5c3bff;">Education</div>
        <div class="edu-box">
          <div class="edu-school">Jaypee Institute of Information Technology (JIIT)</div>
          <div class="edu-degree">B.Tech — Computer Science</div>
          <div class="edu-date">2022 – 2026</div>
        </div>
      </div>

      <!-- SKILLS -->
      <div class="side-section">
        <div class="section-label" style="color:#ff3b7a;">Technical Skills</div>

        <div class="skill-group">
          <div class="skill-group-name">Languages &amp; Query</div>
          <div class="tags">
            <span class="tag">Python</span>
            <span class="tag">SQL</span>
            <span class="tag">C++</span>
            <span class="tag">JavaScript</span>
          </div>
        </div>

        <div class="skill-group">
          <div class="skill-group-name">Data Analysis</div>
          <div class="tags">
            <span class="tag pink">Pandas</span>
            <span class="tag pink">NumPy</span>
            <span class="tag pink">SciPy</span>
            <span class="tag pink">EDA</span>
            <span class="tag pink">Statistics</span>
            <span class="tag pink">A/B Testing</span>
          </div>
        </div>

        <div class="skill-group">
          <div class="skill-group-name">Visualisation &amp; BI</div>
          <div class="tags">
            <span class="tag green">Matplotlib</span>
            <span class="tag green">Seaborn</span>
            <span class="tag green">Plotly</span>
            <span class="tag green">Power BI</span>
            <span class="tag green">Tableau</span>
          </div>
        </div>

        <div class="skill-group">
          <div class="skill-group-name">ML / AI</div>
          <div class="tags">
            <span class="tag">Scikit-Learn</span>
            <span class="tag">TensorFlow</span>
            <span class="tag">Regression</span>
            <span class="tag">CNN</span>
            <span class="tag">LLM APIs</span>
          </div>
        </div>

        <div class="skill-group">
          <div class="skill-group-name">Data Eng. &amp; Tools</div>
          <div class="tags">
            <span class="tag amber">ETL Pipelines</span>
            <span class="tag amber">MongoDB</span>
            <span class="tag amber">MySQL</span>
            <span class="tag amber">Excel</span>
            <span class="tag amber">Jupyter</span>
          </div>
        </div>

        <div class="skill-group">
          <div class="skill-group-name">DevOps</div>
          <div class="tags">
            <span class="tag gray">Docker</span>
            <span class="tag gray">Git</span>
            <span class="tag gray">Linux</span>
            <span class="tag gray">Flask</span>
            <span class="tag gray">REST APIs</span>
          </div>
        </div>
      </div>

      <!-- ACHIEVEMENTS -->
      <div class="side-section">
        <div class="section-label" style="color:#00c9a7;">Achievements</div>

        <div class="achievement">
          <div class="ach-icon" style="background:#ede9ff;">🏆</div>
          <div class="ach-text"><strong>300+ problems</strong> on LeetCode — SQL, DSA, DP, optimisation</div>
        </div>
        <div class="achievement">
          <div class="ach-icon" style="background:#ffe4ee;">🚀</div>
          <div class="ach-text"><strong>3+ hackathons</strong> — led data analysis, KPI storytelling &amp; insights</div>
        </div>
        <div class="achievement">
          <div class="ach-icon" style="background:#d4f5ee;">🎓</div>
          <div class="ach-text"><strong>Top academic standing</strong> in Statistics, ML &amp; Data Structures at JIIT</div>
        </div>
        <div class="achievement">
          <div class="ach-icon" style="background:#fff0e0;">📊</div>
          <div class="ach-text"><strong>Data Analytics Portfolio</strong> — end-to-end projects on GitHub</div>
        </div>
      </div>

      <!-- CONNECT -->
      <div class="side-section">
        <div class="section-label" style="color:#5c3bff;">Connect</div>
        <div style="display:flex;flex-direction:column;gap:9px;">
          <a href="https://www.linkedin.com/in/master-ayush-man-44379821a" target="_blank" style="font-size:11.5px;color:#5c3bff;text-decoration:none;font-weight:500;">🔗 LinkedIn</a>
          <a href="https://github.com/Olanga123" target="_blank" style="font-size:11.5px;color:#5c3bff;text-decoration:none;font-weight:500;">💻 GitHub</a>
          <a href="mailto:ayushman400899@gmail.com" style="font-size:11.5px;color:#5c3bff;text-decoration:none;font-weight:500;">✉ ayushman400899@gmail.com</a>
          <a href="tel:+919031999843" style="font-size:11.5px;color:#5c3bff;text-decoration:none;font-weight:500;">📞 +91-90319 99843</a>
        </div>
      </div>

    </div><!-- end side-col -->
  </div><!-- end body -->
</div><!-- end page -->

</body>
</html>
