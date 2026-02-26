<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Alejandra — Cybersecurity</title>
  <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Mono:wght@300;400;500&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #f5f4f0;
      --ink: #0f0f0e;
      --muted: #6b6b66;
      --accent: #1a3a2a;
      --accent-light: #2d5a42;
      --gold: #b8860b;
      --border: #d8d5cc;
      --card: #ffffff;
      --tag-bg: #e8ede9;
      --tag-txt: #1a3a2a;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--bg);
      color: var(--ink);
      font-family: 'DM Sans', sans-serif;
      font-weight: 300;
      line-height: 1.6;
      min-height: 100vh;
    }

    /* ── HEADER ── */
    header {
      border-bottom: 1px solid var(--border);
      padding: 2rem 0 0;
      background: var(--bg);
      position: relative;
      overflow: hidden;
    }

    .header-inner {
      max-width: 960px;
      margin: 0 auto;
      padding: 0 2rem;
    }

    .eyebrow {
      font-family: 'DM Mono', monospace;
      font-size: 0.7rem;
      font-weight: 400;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 1.2rem;
      opacity: 0;
      animation: fadeUp 0.6s ease forwards 0.1s;
    }

    .name {
      font-family: 'DM Serif Display', serif;
      font-size: clamp(2.8rem, 6vw, 4.5rem);
      line-height: 1.05;
      letter-spacing: -0.02em;
      color: var(--ink);
      opacity: 0;
      animation: fadeUp 0.7s ease forwards 0.2s;
    }

    .name em {
      font-style: italic;
      color: var(--accent);
    }

    .tagline {
      margin-top: 1rem;
      font-size: 1rem;
      color: var(--muted);
      max-width: 520px;
      opacity: 0;
      animation: fadeUp 0.7s ease forwards 0.35s;
    }

    .header-meta {
      display: flex;
      gap: 2rem;
      margin-top: 2rem;
      padding-bottom: 2rem;
      flex-wrap: wrap;
      opacity: 0;
      animation: fadeUp 0.7s ease forwards 0.45s;
    }

    .meta-item {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      font-family: 'DM Mono', monospace;
      font-size: 0.75rem;
      color: var(--muted);
    }

    .meta-item .dot {
      width: 6px; height: 6px;
      border-radius: 50%;
      background: var(--accent);
      flex-shrink: 0;
    }

    /* ── NAV ── */
    nav {
      border-bottom: 1px solid var(--border);
      background: var(--bg);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .nav-inner {
      max-width: 960px;
      margin: 0 auto;
      padding: 0 2rem;
      display: flex;
      gap: 0;
    }

    .nav-inner a {
      font-family: 'DM Mono', monospace;
      font-size: 0.72rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      text-decoration: none;
      color: var(--muted);
      padding: 0.85rem 1.2rem;
      border-bottom: 2px solid transparent;
      transition: color 0.2s, border-color 0.2s;
    }

    .nav-inner a:hover,
    .nav-inner a.active {
      color: var(--ink);
      border-bottom-color: var(--accent);
    }

    /* ── MAIN ── */
    main {
      max-width: 960px;
      margin: 0 auto;
      padding: 0 2rem 4rem;
    }

    section {
      padding-top: 3.5rem;
    }

    .section-label {
      font-family: 'DM Mono', monospace;
      font-size: 0.68rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 1.5rem;
    }

    .section-title {
      font-family: 'DM Serif Display', serif;
      font-size: 1.9rem;
      letter-spacing: -0.01em;
      margin-bottom: 0.5rem;
    }

    .section-desc {
      color: var(--muted);
      font-size: 0.92rem;
      max-width: 560px;
      margin-bottom: 2rem;
    }

    /* ── ABOUT ── */
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
    }

    @media (max-width: 640px) {
      .about-grid { grid-template-columns: 1fr; }
    }

    .about-text p {
      font-size: 0.95rem;
      color: var(--muted);
      margin-bottom: 1rem;
    }

    .skills-block {
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1.5rem;
      background: var(--card);
    }

    .skills-block h4 {
      font-family: 'DM Mono', monospace;
      font-size: 0.68rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 1rem;
    }

    .skill-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .skill-tag {
      font-family: 'DM Mono', monospace;
      font-size: 0.7rem;
      background: var(--tag-bg);
      color: var(--tag-txt);
      border-radius: 4px;
      padding: 0.3rem 0.65rem;
      letter-spacing: 0.05em;
    }

    /* ── COURSES / LABS ── */
    .courses-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 1.25rem;
    }

    .course-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1.5rem;
      transition: box-shadow 0.2s, transform 0.2s;
      opacity: 0;
      animation: fadeUp 0.5s ease forwards;
    }

    .course-card:hover {
      box-shadow: 0 8px 24px rgba(0,0,0,0.07);
      transform: translateY(-2px);
    }

    .course-number {
      font-family: 'DM Mono', monospace;
      font-size: 0.65rem;
      letter-spacing: 0.15em;
      color: var(--gold);
      margin-bottom: 0.5rem;
    }

    .course-name {
      font-family: 'DM Serif Display', serif;
      font-size: 1.1rem;
      margin-bottom: 0.5rem;
    }

    .course-desc {
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 1rem;
      line-height: 1.5;
    }

    .course-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      margin-bottom: 1rem;
    }

    .tag {
      font-family: 'DM Mono', monospace;
      font-size: 0.62rem;
      background: var(--tag-bg);
      color: var(--tag-txt);
      border-radius: 3px;
      padding: 0.25rem 0.55rem;
    }

    .course-link {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      font-family: 'DM Mono', monospace;
      font-size: 0.68rem;
      letter-spacing: 0.05em;
      color: var(--accent-light);
      text-decoration: none;
      transition: gap 0.2s;
    }

    .course-link:hover { gap: 0.65rem; }

    /* ── FEATURED LAB ── */
    .featured-lab {
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 2rem 2rem 2rem;
      background: var(--card);
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
      align-items: center;
      margin-bottom: 1.25rem;
    }

    @media (max-width: 640px) {
      .featured-lab { grid-template-columns: 1fr; }
    }

    .featured-badge {
      font-family: 'DM Mono', monospace;
      font-size: 0.62rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--gold);
      border: 1px solid var(--gold);
      border-radius: 3px;
      padding: 0.25rem 0.6rem;
      display: inline-block;
      margin-bottom: 1rem;
    }

    .featured-lab h3 {
      font-family: 'DM Serif Display', serif;
      font-size: 1.5rem;
      margin-bottom: 0.75rem;
    }

    .featured-lab p {
      font-size: 0.88rem;
      color: var(--muted);
      margin-bottom: 1.2rem;
    }

    .terminal {
      background: #0d1117;
      border-radius: 6px;
      padding: 1.25rem;
      font-family: 'DM Mono', monospace;
      font-size: 0.73rem;
      line-height: 1.8;
      color: #8b949e;
      overflow: hidden;
    }

    .terminal .prompt { color: #3fb950; }
    .terminal .cmd { color: #e6edf3; }
    .terminal .out { color: #8b949e; }
    .terminal .warn { color: #d29922; }
    .terminal .success { color: #3fb950; }

    /* ── CONTACT ── */
    .contact-row {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      margin-top: 1.5rem;
    }

    .contact-btn {
      display: inline-flex;
      align-items: center;
      gap: 0.6rem;
      font-family: 'DM Mono', monospace;
      font-size: 0.72rem;
      letter-spacing: 0.08em;
      text-decoration: none;
      padding: 0.7rem 1.3rem;
      border-radius: 5px;
      transition: background 0.2s, color 0.2s;
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
    }

    .btn-primary:hover { background: var(--accent-light); }

    .btn-outline {
      border: 1px solid var(--border);
      color: var(--ink);
      background: var(--card);
    }

    .btn-outline:hover {
      border-color: var(--accent);
      color: var(--accent);
    }

    /* ── DIVIDER ── */
    .divider {
      height: 1px;
      background: var(--border);
      margin-top: 3rem;
    }

    /* ── FOOTER ── */
    footer {
      max-width: 960px;
      margin: 0 auto;
      padding: 1.5rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    footer span {
      font-family: 'DM Mono', monospace;
      font-size: 0.68rem;
      color: var(--muted);
    }

    /* ── ANIMATIONS ── */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(14px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .course-card:nth-child(1) { animation-delay: 0.05s; }
    .course-card:nth-child(2) { animation-delay: 0.12s; }
    .course-card:nth-child(3) { animation-delay: 0.19s; }
    .course-card:nth-child(4) { animation-delay: 0.26s; }
    .course-card:nth-child(5) { animation-delay: 0.33s; }
    .course-card:nth-child(6) { animation-delay: 0.40s; }

    /* ── STATUS DOT ── */
    .status {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      font-family: 'DM Mono', monospace;
      font-size: 0.68rem;
      color: var(--muted);
    }

    .status-dot {
      width: 7px; height: 7px;
      background: #3fb950;
      border-radius: 50%;
      animation: pulse 2.5s ease-in-out infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.3; }
    }
  </style>
</head>
<body>

<!-- HEADER -->
<header>
  <div class="header-inner">
    <p class="eyebrow">Portfolio · College Work &amp; Labs</p>
    <h1 class="name">Alejandra<br/><em>Garcia</em></h1>
    <p class="tagline">B.S. Cybersecurity student focused on network defense, digital forensics, and secure systems design.</p>
    <div class="header-meta">
      <div class="meta-item"><span class="dot"></span>Cybersecurity, B.S.</div>
      <div class="meta-item"><span class="dot"></span>Class of 2026</div>
      <div class="meta-item"><span class="dot"></span>
        <span class="status"><span class="status-dot"></span>Open to internships</span>
      </div>
    </div>
  </div>
</header>

<!-- NAV -->
<nav>
  <div class="nav-inner">
    <a href="#about" class="active">About</a>
    <a href="#courses">Courses</a>
    <a href="#labs">Labs</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<main>

  <!-- ABOUT -->
  <section id="about">
    <p class="section-label">01 — About</p>
    <h2 class="section-title">Background</h2>
    <div class="about-grid">
      <div class="about-text">
        <p>I'm Alejandra, a cybersecurity student with a strong interest in penetration testing, network forensics, and building resilient systems against real-world threats.</p>
        <p>This repository serves as an academic portfolio — a living record of coursework, lab reports, scripts, and write-ups from my undergraduate studies.</p>
        <p>I believe in learning by doing: every lab here represents hours of hands-on work in simulated environments and CTF challenges.</p>
      </div>
      <div class="skills-block">
        <h4>Technical Skills</h4>
        <div style="margin-bottom:1rem;">
          <div class="skill-row">
            <span class="skill-tag">Kali Linux</span>
            <span class="skill-tag">Wireshark</span>
            <span class="skill-tag">Nmap</span>
            <span class="skill-tag">Metasploit</span>
            <span class="skill-tag">Burp Suite</span>
            <span class="skill-tag">Python</span>
            <span class="skill-tag">Bash</span>
            <span class="skill-tag">SIEM</span>
            <span class="skill-tag">IDS/IPS</span>
            <span class="skill-tag">Splunk</span>
            <span class="skill-tag">pfSense</span>
            <span class="skill-tag">Forensics</span>
          </div>
        </div>
        <h4 style="margin-top:1rem;">Focus Areas</h4>
        <div class="skill-row">
          <span class="skill-tag">Network Security</span>
          <span class="skill-tag">Pen Testing</span>
          <span class="skill-tag">Cryptography</span>
          <span class="skill-tag">Incident Response</span>
        </div>
      </div>
    </div>
  </section>

  <!-- COURSES -->
  <section id="courses">
    <p class="section-label">02 — Courses</p>
    <h2 class="section-title">Academic Coursework</h2>
    <p class="section-desc">Organized by semester. Each folder contains notes, assignments, and relevant scripts.</p>

    <div class="courses-grid">

      <div class="course-card">
        <p class="course-number">CYB 101</p>
        <h3 class="course-name">Intro to Cybersecurity</h3>
        <p class="course-desc">Foundations of information security, CIA triad, threat landscapes, and security policies.</p>
        <div class="course-tags">
          <span class="tag">Fundamentals</span>
          <span class="tag">Policies</span>
          <span class="tag">Risk</span>
        </div>
        <a href="#" class="course-link">View folder →</a>
      </div>

      <div class="course-card">
        <p class="course-number">CYB 220</p>
        <h3 class="course-name">Network Security</h3>
        <p class="course-desc">TCP/IP deep dive, firewall architectures, VPNs, intrusion detection, and packet analysis labs.</p>
        <div class="course-tags">
          <span class="tag">Wireshark</span>
          <span class="tag">pfSense</span>
          <span class="tag">IDS</span>
        </div>
        <a href="#" class="course-link">View folder →</a>
      </div>

      <div class="course-card">
        <p class="course-number">CYB 310</p>
        <h3 class="course-name">Ethical Hacking</h3>
        <p class="course-desc">Penetration testing methodology, reconnaissance, exploitation, and post-exploitation in lab environments.</p>
        <div class="course-tags">
          <span class="tag">Kali</span>
          <span class="tag">Metasploit</span>
          <span class="tag">Nmap</span>
        </div>
        <a href="#" class="course-link">View folder →</a>
      </div>

      <div class="course-card">
        <p class="course-number">CYB 330</p>
        <h3 class="course-name">Cryptography</h3>
        <p class="course-desc">Symmetric and asymmetric encryption, hashing algorithms, PKI, TLS/SSL, and cryptanalysis.</p>
        <div class="course-tags">
          <span class="tag">Python</span>
          <span class="tag">OpenSSL</span>
          <span class="tag">AES/RSA</span>
        </div>
        <a href="#" class="course-link">View folder →</a>
      </div>

      <div class="course-card">
        <p class="course-number">CYB 405</p>
        <h3 class="course-name">Digital Forensics</h3>
        <p class="course-desc">Evidence acquisition, disk imaging, file carving, memory forensics, and chain of custody procedures.</p>
        <div class="course-tags">
          <span class="tag">Autopsy</span>
          <span class="tag">Volatility</span>
          <span class="tag">FTK</span>
        </div>
        <a href="#" class="course-link">View folder →</a>
      </div>

      <div class="course-card">
        <p class="course-number">CYB 450</p>
        <h3 class="course-name">Incident Response &amp; SOC</h3>
        <p class="course-desc">Security operations workflows, SIEM tooling, threat hunting, log analysis, and playbook development.</p>
        <div class="course-tags">
          <span class="tag">Splunk</span>
          <span class="tag">MITRE ATT&amp;CK</span>
          <span class="tag">SIEM</span>
        </div>
        <a href="#" class="course-link">View folder →</a>
      </div>

    </div>
  </section>

  <!-- LABS -->
  <section id="labs">
    <p class="section-label">03 — Labs</p>
    <h2 class="section-title">Lab Highlights</h2>
    <p class="section-desc">Select lab reports and write-ups demonstrating hands-on technical work.</p>

    <!-- Featured Lab -->
    <div class="featured-lab">
      <div>
        <span class="featured-badge">Featured Lab</span>
        <h3>Network Intrusion Detection with Snort</h3>
        <p>Configured a Snort IDS on a virtualized network, wrote custom detection rules, and analyzed packet captures from a simulated attack scenario. Documented 12 distinct attack signatures.</p>
        <div class="course-tags">
          <span class="tag">Snort</span>
          <span class="tag">Wireshark</span>
          <span class="tag">Kali</span>
          <span class="tag">VirtualBox</span>
        </div>
        <a href="#" class="course-link" style="margin-top:0.5rem; display:inline-flex;">Read write-up →</a>
      </div>
      <div class="terminal">
        <div><span class="prompt">$</span> <span class="cmd">snort -A console -q -c /etc/snort/snort.conf -i eth0</span></div>
        <div><span class="out">Running in IDS mode</span></div>
        <div><span class="out">--== Initializing Snort ==--</span></div>
        <div><span class="warn">[ Port Scan Detected ] 192.168.1.105</span></div>
        <div><span class="warn">[ SYN Flood ] Packets: 4821</span></div>
        <div><span class="success">Rule match: ET SCAN Nmap SYN</span></div>
        <div><span class="prompt">$</span> <span class="cmd">_</span></div>
      </div>
    </div>

    <!-- More labs grid -->
    <div class="courses-grid">

      <div class="course-card">
        <p class="course-number">Forensics Lab · CYB 405</p>
        <h3 class="course-name">Disk Image Analysis</h3>
        <p class="course-desc">Recovered deleted files from a forensic disk image using Autopsy and FTK Imager. Produced a formal chain-of-custody report.</p>
        <div class="course-tags">
          <span class="tag">Autopsy</span>
          <span class="tag">FTK</span>
          <span class="tag">SHA-256</span>
        </div>
        <a href="#" class="course-link">View report →</a>
      </div>

      <div class="course-card">
        <p class="course-number">Pen Test Lab · CYB 310</p>
        <h3 class="course-name">Metasploitable Exploitation</h3>
        <p class="course-desc">Full penetration test of a Metasploitable VM: recon, scanning, exploitation, privilege escalation, and remediation recommendations.</p>
        <div class="course-tags">
          <span class="tag">Metasploit</span>
          <span class="tag">Nmap</span>
          <span class="tag">Nikto</span>
        </div>
        <a href="#" class="course-link">View report →</a>
      </div>

      <div class="course-card">
        <p class="course-number">Crypto Lab · CYB 330</p>
        <h3 class="course-name">Implementing AES in Python</h3>
        <p class="course-desc">Built an AES-256 encryption tool from scratch in Python, with CBC mode and PKCS7 padding. Benchmarked against OpenSSL performance.</p>
        <div class="course-tags">
          <span class="tag">Python</span>
          <span class="tag">AES-256</span>
          <span class="tag">CBC</span>
        </div>
        <a href="#" class="course-link">View code →</a>
      </div>

    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <p class="section-label">04 — Contact</p>
    <h2 class="section-title">Get in Touch</h2>
    <p class="section-desc">I'm currently seeking summer internships in security operations, pen testing, or threat intelligence. Feel free to reach out.</p>
    <div class="contact-row">
      <a href="mailto:alejandra@email.com" class="contact-btn btn-primary">✉ alejandra@email.com</a>
      <a href="https://linkedin.com/in/alejandra" class="contact-btn btn-outline">LinkedIn</a>
      <a href="https://github.com/alejandra" class="contact-btn btn-outline">GitHub Profile</a>
    </div>
  </section>

</main>

<div class="divider"></div>

<footer>
  <span>© 2025 Alejandra Garcia · Cybersecurity Portfolio</span>
  <span>Built with GitHub Pages</span>
</footer>

</body>
</html>