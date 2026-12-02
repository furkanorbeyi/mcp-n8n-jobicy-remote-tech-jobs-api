# Jobicy Remote Software & Marketing Jobs API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://jobicy.com/api/v2/remote-jobs?count=50` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/jobicy-remote-tech-jobs-api
- **Apify Actor ID:** `furkan_orbeyi/jobicy-remote-tech-jobs-api`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-jobicy-remote-tech-jobs-api": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/jobicy-remote-tech-jobs-api"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "id": 165385,
  "url": "https://jobicy.com/jobs/165385-performance-marketer-remote-turkey",
  "jobSlug": "165385-performance-marketer-remote-turkey",
  "jobTitle": "Performance Marketer (Remote - Turkey)",
  "companySlug": "everai",
  "companyName": "EverAI",
  "companyLogo": "https://jobicy.com/data/server-nyc0409/galaxy/mercury/2025/06/91735b0b-221.png",
  "jobIndustry": [
    "Marketing & Sales"
  ],
  "jobType": [
    "Full-Time"
  ],
  "jobTypeSlugs": [
    "full-time"
  ],
  "jobLevelSlugs": [
    "director"
  ],
  "jobGeo": "Türkiye",
  "jobLevel": "Director",
  "jobExcerpt": "Our Vision &amp; Products  EverAI — Building the Future of AI Companionship One of the Top Largest &amp; Fastest-Growing AI Companies in the World 60 Million Users in 3 years — Help Us Reach 100M first, 500M next At EverAI, we’re shaping what it means to connect with AI. With 60 million users and&hellip;",
  "jobDescription": "<h3>Our Vision &amp; Products</h3>\n<p><em><strong>🚀 <a href=\"https://jobicy.com/company/everai\" target=\"_blank\" rel=\"noopener\">EverAI</a> — Building the Future of AI Companionship</strong></em></p>\n<p><em>One of the Top Largest &amp; Fastest-Growing AI Companies in the World</em></p>\n<p><em>60 Million Users in 3 years — Help Us Reach 100M first, 500M next</em></p>\n\n<p>At <strong>EverAI</strong>, we’re shaping what it means to connect with AI. With <strong>60 million users and counting</strong>, we're not just building products — we're creating entirely new categories.</p>\n<p>Our flagship product is the <strong>world’s largest AI companionship platform</strong>, redefining relationships for millions. It is governed by our proprietary moderation system, EverGuard — an internal AI designed to ensure everything we build is <strong>safe, ethical, and human-first</strong>.</p>\n<p><em>And we’re only just getting started!</em></p>\n\n<h3>Our Team</h3>\n<p>We are an enthusiastic, passionate and hardworking team of ≈ 100 people. Our founding team has strong entrepreneurial experience building and scaling web products from 0 to IPO.</p>\n\n<p><strong>Alexis Soulopoulos </strong>[CEO]</p>\n<p><em>• 10+ years in Tech Executive Leadership</em></p>\n<p><em>• Co-Founder Mad Paws Holdings (from 0 to IPO)</em></p>\n<p><em>• Forbes 30 under 30 + Deloitte TechFast50 ’22 &amp; ‘23</em></p>\n\n<p><strong>Michael Monin</strong> [Co-founder &amp; CTO]</p>\n<p><em>• 10+ years as CTO / COO (web2/web3), 3 years in AI/LLM</em></p>\n<p><em>• Serial-entrepreneur: MTK Digital (exited / 0-&gt;$20m revenue) and Zipchat (AI Chatbot for E-commerce brands)</em></p>\n\n<p><strong>Thomas Lacroix </strong>[Co-founder &amp; CMO]</p>\n<p><em>• 8+ years in Customer Acquisition &amp; E-commerce Growth</em></p>\n<p><em>• Serial-entrepreneur: Curatible (sold to Blackstone) and MTK Digital (exited / 0-&gt;$20m revenue)</em></p>\n\n<p><strong>Maruša Fasano </strong>[CFO/Legal]</p>\n<p><em>• 25+ years in Finance, Strategy, M&amp;A</em></p>\n<p><em>• Ex-CFO/M&amp;A @Curatible (exited to Blackstone)</em></p>\n<p><em>• Ex-President of the Board @SotremoSA (exited)</em></p>\n<p><em>• Co-founder/CFO @SoftOne (exited)</em></p>\n\n<h3>Your Role</h3>\n<p>This is a<strong> hands-on role</strong> for someone who can execute fast, iterate with creative and funnel inputs, and scale what works. You’ll inherit high-performing campaigns and work directly with our CMO to double down on growth.</p>\n<p>You’ll then also have the opportunity to test and scale new channels (TikTok, Meta, Snapchat, Native, ASA) depending on performance and market constraints.</p>\n\n<h3>Your Responsibilities</h3>\n<h3><strong>Campaign Ownership and Scaling</strong></h3>\n<ul>\n<li>\n<p>Take the lead on one or two paid acquisition channels (e.g., Meta, TikTok, Google, etc.), with potential to expand scope based on performance</p>\n</li>\n<li>\n<p>Contribute to building scalable acquisition funnels, from execution to iteration, with aggressive growth targets in mind</p>\n</li>\n<li>\n<p>Run high-velocity testing loops (creatives, audiences, placements) to improve CAC and LTV</p>\n</li>\n</ul>\n<h3><strong>Performance Analysis and Strategy</strong></h3>\n<ul>\n<li>\n<p>Monitor performance daily using tools like Voluum, GA4, and internal dashboards</p>\n</li>\n<li>\n<p>Drive decision-making through deep analysis of CPA, ROAS, retention, and cohort behavior</p>\n</li>\n<li>\n<p>Build and maintain internal reporting frameworks that guide strategic shifts and tactical moves</p>\n</li>\n</ul>\n<h3><strong>Creative &amp; Funnel Optimization</strong></h3>\n<ul>\n<li>\n<p>Own the creative briefing process: define hooks, formats, and angles based on performance patterns</p>\n</li>\n<li>\n<p>Collaborate closely with the content and product teams to launch and iterate on high-converting landing pages</p>\n</li>\n<li>\n<p>Implement systems to reduce creative fatigue and increase speed of testing</p>\n</li>\n</ul>\n<h3><strong>Partnership Management &amp; Media Strategy</strong></h3>\n<ul>\n<li>\n<p>Build strong relationships with traffic sources and negotiate premium placements and custom deals</p>\n</li>\n<li>\n<p>Explore new acquisition opportunities (networks, formats, tools) and build internal evaluation criteria</p>\n</li>\n<li>\n<p>Stay ahead of ecosystem changes (platform rules, algorithm shifts) and adapt strategy accordingly</p>\n</li>\n</ul>\n<h3><strong>Automation &amp; Scaling Systems</strong></h3>\n<ul>\n<li>\n<p>Identify opportunities to streamline acquisition processes through automation and internal tools</p>\n</li>\n<li>\n<p>Create SOPs, playbooks, and experiment pipelines for scaling campaigns efficiently</p>\n\n</li>\n</ul>\n<h3>Challenges You’ll Tackle</h3>\n<ul>\n<li>\n<p>Scale existing campaigns to 3x+ budget while maintaining CAC/ROAS goals</p>\n</li>\n<li>\n<p>Contribute to growing the user base from 30M to 100M users in the next 12 months</p>\n</li>\n<li>\n<p>Execute 0-to-1 testing in new channels</p>\n</li>\n<li>\n<p>Improve conversion through landing page testing and funnel iteration</p>\n</li>\n<li>\n<p>Own both creative input and analytical feedback loops</p>\n</li>\n</ul>\n<h3>Your Qualifications</h3>\n\n<h3>Hard Skills</h3>\n<h3>Must-Haves</h3>\n<ul>\n<li>\n<p>4–10+ years in performance marketing or user acquisition</p>\n</li>\n<li>\n<p>Proven track record managing $300K to $1M+/month in paid media spend</p>\n</li>\n<li>\n<p>Full ownership of campaign execution, results, and optimization</p>\n</li>\n<li>\n<p>Experience with Meta, TikTok, Snapchat, ASA, or native platforms</p>\n</li>\n<li>\n<p>Analytical fluency: GA4, Voluum, tracking setups, dashboards</p>\n</li>\n<li>\n<p>Strong creative instincts: can write briefs, analyze hooks, and iterate fast</p>\n</li>\n<li>\n<p>Experience optimizing landing pages and funnel conversion</p>\n</li>\n</ul>\n<h3>Nice‑to‑Haves</h3>\n<ul>\n<li>\n<p>Past exposure to subscription models and CAC/LTV frameworks</p>\n</li>\n<li>\n<p>Experience in sensitive or regulated verticals (e.g. dating, femtech, telehealth)</p>\n</li>\n</ul>\n<h3>Soft Skills</h3>\n<p>🗣 Strong communication &amp; collaborative skills (perfectly fluent in English)</p>\n<p>🎯 Goal-oriented, ownership and commitment</p>\n<p>⚡️ Doer mindset - we are moving fast and need people who can balance execution, planning, and strategy</p>\n<p>⏱️ Obsessive about speed, performance and iteration</p>\n<p>🧢 Humble - willing to learn, open to feedback</p>\n<p>🍭 #NSFW - Comfortable advertising products based on uncensored models and content</p>\n\n<h3>Why EverAI?</h3>\n<p>📈 <strong>Exponential Growth</strong>: From 60M users in 3 years, to 100M next — and 500M beyond</p>\n<p>🚀 <strong>Track Record of Category-Creating Innovation</strong>: We consistently launch <strong>world-first AI applications</strong> — setting the pace, not following it</p>\n<p>🌍 <strong>Global Impact</strong>: Top-tier user growth, real-world adoption, and cultural relevance</p>\n<p>🧠 <strong>Proven Leadership</strong>: A senior team that’s <strong>launched, scaled, and exited &amp; IPO’d multiple scale ups</strong> — now fully focused on reshaping AI companionship</p>\n<p>👥 <strong>Elite Remote Team</strong>: 100% remote and built to win — world-class talent from <strong>Tier 1 tech companies</strong>, with a culture of ownership, velocity, and radical creativity</p>\n<p>🛡️ <strong>Ethical Core</strong>: Our AI ecosystem is governed by <strong>EverGuard, our proprietary AI moderation technology</strong>, ensuring responsible development at scale</p>\n\n<h3>What We Offer</h3>\n<p>✍️ <strong>Contract Type:</strong> We prefer B2B, but we’re flexible, what matters is long-term commitment and impact<br>📍 <strong>Work From Anywhere:</strong> Fully remote. Choose the environment where you do your best work<br>🏝️ <strong>Paid Time Off:</strong> 20 working days of PTO per year to recharge and reset<br>👨‍👩‍👧‍👦 <strong>Annual Gathering:</strong> A yearly in-person meetup to connect, brainstorm, and celebrate wins together<br>❤️‍🩹 <strong>Health &amp; Wellness Support: </strong>Monthly allowance of<strong> </strong>100 USD for health insurance expenses &amp; access to unlimited 1:1 sessions with psychologists and lifestyle experts through <em>OpenUp </em>(also available to up to three of your family members)<br>🏢 <strong>Co-Working Space Budget:</strong> Work from a co-working space up to twice per month (35 EUR / 40 USD per visit) to stay inspired and connected<br>📚 <strong>Learning Budget:</strong> Dedicated funds to support your professional growth: courses, books, conferences, events, or certifications<br>💻 <strong>Company Laptop &amp; Equipment:</strong> Laptop provided + monitor budget up to 250 USD + keyboard/mouse/mic/headphones budget up to 150 USD<br>⚡ <strong>AI Tools Access:</strong> Premium access to ChatGPT, Hugging Face, Claude Code, and any other tool needed to excel at your job, power your ideas and workflows</p>\n\n<h3>🎯 Top Tier Talent Is Our Multiplier</h3>\n<p>We’re a fully remote group of <strong>A-players from Tier 1 tech</strong>, led by an exec team who’ve <strong>launched, scaled, and exited multiple companies</strong>. We move fast, and care deeply about what we build — and who we build it with.</p>\n<p>We’re looking for <strong>exceptional talent</strong> ready to ship &amp; distribute world-first AI products at scale, fast, and co-create with us this category-defining business.</p>\n<p><strong>If that’s you — reach out and apply!</strong></p>\n\n<p><em>To learn how we collect and use your personal data during the recruitment process, please read our </em><a href=\"https://drive.google.com/file/d/1TiipgWu6yFB5SZ2WnC0dM-RzGvcW1EOB/view\" rel=\"nofollow ugc noopener\" target=\"_blank\"><em>Applicant Privacy Notice</em></a><em>.</em></p>",
  "pubDate": "2026-12-02T05:19:08+00:00",
  "expiryDate": "2027-01-01T23:59:59+00:00",
  "salaryMin": 47000,
  "salaryMax": 65000,
  "salaryCurrency": "EUR",
  "salaryPeriod": "yearly",
  "_sourceUrl": "https://jobicy.com/api/v2/remote-jobs?count=50",
  "_extractedAt": "2026-12-02T12:43:36.464Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~jobicy-remote-tech-jobs-api/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
