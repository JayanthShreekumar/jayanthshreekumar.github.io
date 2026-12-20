---
layout: home
title: About
---

<h1 class="section-title first-section">About</h1>

<div class="availability-banner research-banner">
  <span class="status-dot" aria-hidden="true"></span>
  <span>My research comprises <strong>causal reasoning</strong>, <strong>computer vision</strong>, and <strong>time series modeling</strong>, with a strong focus on application and usage in real world systems.</span>
</div>

<div class="bio">
  <p>Hi! I am a PhD student in Electrical and Computer Engineering at <a target="_blank" rel="noopener noreferrer" href="https://engineering.purdue.edu/ECE">Purdue University</a>, advised by <a target="_blank" rel="noopener noreferrer" href="https://polytechnic.purdue.edu/profile/sbrunswi">Sabine Brunswicker</a>.</p>

  <p>I currently work on <a target="_blank" rel="noopener noreferrer" href="https://anonymous.4open.science/w/anon_repo_1-7197/index.html">anomaly detection for engine health monitoring</a> using variational autoencoders for sensor reconstruction and interventional simulation. My earlier research modeled cognitive state as an autoregressive time series using EEG-derived targets and exogenous ocular features. That work led to <em>NARCOX</em>, a wavelet-based transformer published in <a target="_blank" rel="noopener noreferrer" href="https://doi.org/10.1016/j.neucom.2026.133118">Neurocomputing</a>.</p>

  <p>Before Purdue, I completed an M.S. in Electrical and Computer Engineering at <a target="_blank" rel="noopener noreferrer" href="https://www.ee.ucla.edu/">UCLA</a> and a B.Tech. in Electronics and Communication Engineering with a minor in Computer Science at <a target="_blank" rel="noopener noreferrer" href="https://ec.pes.edu/">PES University</a>.</p>
</div>

<h2 class="section-title">Research Interests</h2>
<ul class="interests-list">
  <li>Causal reasoning and representation learning</li>
  <li>Computer vision and deep learning</li>
  <li>Time-series modelling and anomaly detection</li>
  <li>Cognitive modeling</li>
</ul>

<h2 class="section-title">Selected Publications <a class="section-link" href="{{ '/publications/' | relative_url }}">See all &rarr;</a></h2>
<div class="card-list">
  <article class="content-card publication-card">
    <div class="publication-mark">PIC-VAE</div>
    <div class="card-content">
      <h3>PIC-VAE: A Physics-Informed Causal Variational Autoencoder for Real-Time Anomaly Detection</h3>
      <div class="card-meta"><strong>Jayanth Shreekumar</strong>, Sabine Brunswicker</div>
      <div class="venue">Under review</div>
      <div class="card-actions"><a href="https://anonymous.4open.science/w/anon_repo_1-7197/index.html" target="_blank" rel="noopener noreferrer">Project Website</a></div>
    </div>
  </article>
  <article class="content-card publication-card">
    <div class="publication-mark">NCM</div>
    <div class="card-content">
      <h3>NARCOX: Non-Stationary Auto-Regressive Transformers for Cognitive Modeling with Ocular Exogenous Input</h3>
      <div class="card-meta"><strong>Jayanth Shreekumar</strong>, Qiang Qiu, Sabine Brunswicker</div>
      <div class="venue">Neurocomputing, Volume 678, 2026</div>
      <div class="card-actions"><a href="https://doi.org/10.1016/j.neucom.2026.133118" target="_blank" rel="noopener noreferrer">DOI</a></div>
    </div>
  </article>
  <article class="content-card publication-card">
    <div class="publication-mark">ITW</div>
    <div class="card-content">
      <h3>Block-MDS QC-LDPC Codes with Application to High-Dimensional Quantum Key Distribution</h3>
      <div class="card-meta">L. Tauz, D. Mitra, <strong>J. Shreekumar</strong>, M. C. Sarihan, C. W. Wong, and L. Dolecek</div>
      <div class="venue">IEEE Information Theory Workshop, 2024</div>
      <div class="card-actions"><a href="https://doi.org/10.1109/ITW61385.2024.10806945" target="_blank" rel="noopener noreferrer">DOI</a></div>
    </div>
  </article>
  <article class="content-card publication-card">
    <div class="publication-mark">QIP</div>
    <div class="card-content">
      <h3>Efficient Information Reconciliation in Quantum Key Distribution Systems Using Informed Design of Non-Binary LDPC Codes</h3>
      <div class="card-meta">Debarnab Mitra, <strong>Jayanth Shreekumar</strong>, Lev Tauz, Murat Sarıhan, Chee Wong, and Lara Dolecek</div>
      <div class="venue">Quantum Information Processing, 2024</div>
      <div class="card-actions"><a href="https://doi.org/10.1007/s11128-024-04343-8" target="_blank" rel="noopener noreferrer">DOI</a></div>
    </div>
  </article>
</div>


<h2 class="section-title">Technical Skills</h2>
<div class="skills-grid">
  <div class="skill-group"><h3>Programming</h3><div class="skill-tags"><span>Python</span><span>C++</span><span>JavaScript</span><span>C</span></div></div>
  <div class="skill-group"><h3>Data Science</h3><div class="skill-tags"><span>PyTorch</span><span>TensorFlow</span><span>OpenCV</span><span>Scikit-Learn</span><span>NumPy</span><span>Pandas</span></div></div>
  <div class="skill-group"><h3>Tools</h3><div class="skill-tags"><span>MATLAB</span><span>Arduino</span><span>LaTeX</span><span>Tableau</span><span>Bash</span></div></div>
  <div class="skill-group"><h3>Systems &amp; Data</h3><div class="skill-tags"><span>Linux</span><span>Git</span><span>MongoDB</span><span>MySQL</span></div></div>
</div>


<h2 class="section-title">Selected Projects <a class="section-link" href="{{ '/projects/' | relative_url }}">See all &rarr;</a></h2>
<div class="card-list">
  {% for project in site.projects limit:3 %}
  <article class="content-card project-card">
    <div class="card-icon"><i class="fa-solid {{ project.icon | default: 'fa-code' }}" aria-hidden="true"></i></div>
    <div class="card-content">
      <h3>{{ project.title }}</h3>
      <div class="card-meta">{{ project.role }} &middot; {{ project.from }}{% if project.to %}–{{ project.to }}{% endif %}</div>
      <div class="card-summary">{{ project.content | strip_html | truncatewords: 30 }}</div>
      <div class="card-actions">
        {% if project.code %}<a href="{{ project.code }}" target="_blank" rel="noopener noreferrer">Code</a>{% endif %}
        {% if project.report %}<a href="{{ project.report | relative_url }}" target="_blank" rel="noopener noreferrer">Report</a>{% endif %}
      </div>
    </div>
  </article>
  {% endfor %}
</div>

<h2 class="section-title">News &amp; Highlights</h2>
<div class="highlight-list">
  <div class="highlight-item"><span class="highlight-date">2026</span><span>Served as a Graduate Teaching Assistant at <strong>Purdue University</strong> during the fall semester.</span></div>
  <div class="highlight-item"><span class="highlight-date">2026</span><span>Published <strong>NARCOX</strong> in Neurocomputing.</span></div>
  <div class="highlight-item"><span class="highlight-date">2026</span><span>Serving as an external reviewer for <strong>AAAI</strong> and <strong>NeurIPS</strong>.</span></div>
  <div class="highlight-item"><span class="highlight-date">2024</span><span>Started as a Graduate Research Fellow at Purdue's <strong>AIDA3 Research Center</strong>.</span></div>
  <div class="highlight-item"><span class="highlight-date">2024</span><span>Published two works on information reconciliation and LDPC codes for <strong>quantum key distribution</strong>.</span></div>
  <div class="highlight-item"><span class="highlight-date">2023</span><span>Completed an M.S. in Electrical and Computer Engineering at <strong>UCLA</strong>.</span></div>
</div>

<h2 class="section-title">Service</h2>
<article class="service-card">
  <div class="service-icon"><i class="fa-solid fa-clipboard-check" aria-hidden="true"></i></div>
  <div><h3>External Reviewer</h3><p>AAAI (2026, 2027) · NeurIPS (2026) · ICRA (2027) · CVPR (2027)</p></div>
</article>
