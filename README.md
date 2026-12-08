<nav class="top-nav">
  <a href="./">Home</a>
  <a href="cv/CV.html">CV</a>
  <a href="projects/distributed-file-sync.html">Distributed File Sync</a>
  <a href="projects/sdn-saas-integration.html">SDN &amp; SaaS</a>
  <a href="projects/salesforce-ai-automation.html">Salesforce &amp; AI</a>
  <button id="theme-toggle" type="button">Dark Mode</button>
</nav>

# Mahamud Ismail — Technical Portfolio

Technical Analyst and Software Developer based in London, UK. 3x Salesforce Certified (Administrator, Platform Developer I, AI Associate) with experience designing AI-driven data extraction schemas, Flow-led CRM automation, and distributed systems.

## Curriculum Vitae
- [View Full CV (Markdown)](cv/CV.md)

## Featured Projects
- **[Fault-Tolerant Distributed File Synchronisation System](projects/distributed-file-sync.md)** — 3-node Go/gRPC storage cluster with mTLS (SPIFFE), JWT RBAC, SHA-256 atomic writes, and anti-entropy gossip sync.
- **[Programmable SDN & Enterprise SaaS Integration](projects/sdn-saas-integration.md)** — Intent-Based Networking telemetry pipeline integrating Mininet, Ryu (OpenFlow 1.3), PostgreSQL, and Salesforce workflows.
- **[Enterprise CRM Automation & AI Data Extraction Schemas](projects/salesforce-ai-automation.md)** — AI underwriting schemas (98%+ precision) and Salesforce Process Builder-to-Flow migration (+20% throughput).

## Core Stack
- **AI & CRM:** Agentforce, Prompt Builder, Einstein Trust Layer, Salesforce Flow, Apex, LWC, SOQL
- **Engineering:** Go, Python, Java, JavaScript (ES6+), gRPC, REST/SOAP APIs, Docker, PostgreSQL
- **Analysis & Compliance:** Schema Design, SQL, UAT, Gap Analysis, GDPR, MiFID II, Consumer Duty

## Contact
- **Email:** mahamud905@hotmail.com
- **GitHub:** [mahamudi244-coder](https://github.com/mahamudi244-coder)

<script>
  const btn = document.getElementById('theme-toggle');
  if (localStorage.getItem('theme') === 'dark') {
    document.body.classList.add('dark-mode');
    btn.textContent = 'Light Mode';
  }
  btn.addEventListener('click', () => {
    const isDark = document.body.classList.toggle('dark-mode');
    localStorage.setItem('theme', isDark ? 'dark' : 'light');
    btn.textContent = isDark ? 'Light Mode' : 'Dark Mode';
  });
</script>
