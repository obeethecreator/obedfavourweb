+++
title = "Portfolio"
date = '2026-05-16T14:09:00+01:00'
lastmod = '2026-12-19T12:00:00+01:00'
draft = false
showDate = false
showAuthor = false
showReadingTime = false
showWordCount = false
showPagination = false
showEdit = false
description = "Real work, strongest first: AI and automation systems I built and run, led by Ledgerline and the LinkedIn AI Posting Agent, and YouTube growth results led by Great Grace TV with 10M+ views and 67K+ subscribers."
+++

<p class="track-lead" style="text-align:center;">Real work in two parts, strongest first: AI systems I built and run, and YouTube growth results.</p>
<p class="pf-jump"><a href="#ai-builds">AI &amp; Automation builds</a><span aria-hidden="true"> · </span><a href="#youtube-results">YouTube results</a></p>

<h2 id="ai-builds">AI &amp; Automation builds</h2>

Ranked by how much proof each one has: a full case study first, then systems running in production, then a reference build, then the systems that support them. The workflow screenshots come from my own n8n.

<div class="pf-grid">
<div class="pf-card pf-wide pf-featured">
<figure class="pf-shot"><img src="/posts/ledgerline-case-study/ledgerline-01-dashboard.webp" width="1600" height="836" alt="Ledgerline dashboard with sample data: balance, drawdown buffer, win rate and rule adherence" loading="lazy" decoding="async" class="nozoom pf-fill" onclick="openShotLightbox(this.src,this.alt)"><figcaption>Dashboard (sample data)</figcaption></figure>
<div class="pf-featured-body">
<div class="pf-title"><span class="pf-rank">#1</span>Ledgerline: a trading journal that enforces your rules <span class="pf-tag">Flagship build, sample data</span></div>
<div class="pf-line"><span class="pf-label">Problem</span>Traders cannot prove they followed their plan. Journals can be edited quietly, and nothing checks the rules when a trade is logged.</div>
<div class="pf-line"><span class="pf-label">What I built</span>A trading journal with a web dashboard and a Telegram bot that write to one record.</div>
<div class="pf-line"><span class="pf-label">How it works</span>Each account has its own rules, and they are checked the moment a trade is logged. The screens here use sample data, so real results stay private.</div>
<details class="pf-tech"><summary>Technical details</summary><p>Self hosted n8n in Docker on WSL2, Cloudflare Tunnel and Access, Google Sheets as the system of record, OpenAI for plain language parsing, versioned rules and tagged releases with backups.</p></details>
<div class="pf-cta-row"><a class="pf-cta" href="/posts/ledgerline-case-study/" aria-label="Read the case study: Ledgerline">Read the case study<svg class="pf-cta-arrow" aria-hidden="true" focusable="false" viewBox="0 0 20 20" width="20" height="20"><path d="M4 10h11m-4-5 5 5-5 5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></a></div>
</div>
</div>

<div class="pf-card pf-wide">
<figure class="pf-shot"><img src="/portfolio/automation/linkedin-chat-agent.jpg" width="976" height="408" alt="LinkedIn AI Posting Agent chat workflow in n8n" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"></figure>
<div class="pf-title"><span class="pf-rank">#2</span>LinkedIn AI Posting Agent: turn a passing thought into a post</div>
<div class="pf-line"><span class="pf-label">Problem</span>Good ideas show up in the middle of the day and are gone by the time you sit down to write.</div>
<div class="pf-line"><span class="pf-label">What I built</span>A Telegram bot that turns a thought, a photo or a voice note into a post in my voice.</div>
<div class="pf-line"><span class="pf-label">How it works</span>I send it an idea. It researches it, writes a draft and changes it until I am happy.</div>
<details class="pf-tech"><summary>Technical details</summary><p>It cannot publish by accident. Posting needs a final "this cannot be undone" confirmation in Telegram.</p></details>
<div class="pf-cta-row"><a class="pf-cta" href="/posts/linkedin-ai-posting-agent-case-study/" aria-label="Read the case study: LinkedIn AI Posting Agent">Read the case study<svg class="pf-cta-arrow" aria-hidden="true" focusable="false" viewBox="0 0 20 20" width="20" height="20"><path d="M4 10h11m-4-5 5 5-5 5" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></a></div>
</div>

<div class="pf-card pf-wide">
<div class="pf-thumbs">
<figure class="pf-shot"><img src="/portfolio/automation/autopilot-late-slot-guard.jpg" width="740" height="408" alt="Autopilot late-slot guard: Start Jitter, Guard Decision and the skipped-slot notice" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"><figcaption>Late slot guard</figcaption></figure>
<figure class="pf-shot"><img src="/portfolio/automation/autopilot-voice-check-loop.jpg" width="1474" height="402" alt="Autopilot voice-check loop: draft, precheck, judge and retry" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"><figcaption>Voice check loop</figcaption></figure>
<figure class="pf-shot"><img src="/portfolio/automation/autopilot-approval-gate.jpg" width="667" height="408" alt="Autopilot approval gate: Telegram approval before Publish to LinkedIn" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"><figcaption>Approval gate</figcaption></figure>
</div>
<figure class="pf-shot pf-overview"><img src="/portfolio/automation/autopilot-overview.jpg" width="1474" height="310" alt="Scheduled LinkedIn Autopilot workflow in n8n" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"><figcaption>The whole Autopilot, from schedule to publish</figcaption></figure>
<div class="pf-title"><span class="pf-rank">#3</span>LinkedIn Autopilot: posts that keep going in your busiest week</div>
<div class="pf-line"><span class="pf-label">Problem</span>Posting on LinkedIn works until you get busy. Then the habit breaks.</div>
<div class="pf-line"><span class="pf-label">What I built</span>A system that gets a post ready for me twice a day, Monday to Saturday, written in my voice.</div>
<div class="pf-line"><span class="pf-label">How it works</span>It asks me for a topic, writes a draft and checks it against my voice. The draft that passes comes to my Telegram, and nothing posts until I tap Approve.</div>
<details class="pf-tech"><summary>Technical details</summary><p>An n8n workflow with an AI voice checker that retries up to 5 times per slot. A late slot guard skips any post that fires more than 45 minutes late, so a stale post never goes out at the wrong hour.</p></details>
</div>

<div class="pf-card pf-wide">
<div class="pf-diagram" role="img" aria-label="Website intake flow: the form on obedfavour.com/agencies posts to a Cloudflare Worker, which creates a row in the Notion Agency Pipeline and sends a Telegram message">
<svg class="pf-diagram-wide" viewBox="0 0 760 170" xmlns="http://www.w3.org/2000/svg" width="100%" preserveAspectRatio="xMidYMid meet">
<defs><marker id="pfArrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker></defs>
<g fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.5">
<rect x="6" y="55" width="170" height="60" rx="10"/>
<rect x="250" y="55" width="200" height="60" rx="10"/>
<rect x="540" y="8" width="214" height="60" rx="10"/>
<rect x="540" y="102" width="214" height="60" rx="10"/>
<path d="M176 85H244" marker-end="url(#pfArrow)"/>
<path d="M450 85C495 85 495 38 534 38" marker-end="url(#pfArrow)"/>
<path d="M450 85C495 85 495 132 534 132" marker-end="url(#pfArrow)"/>
</g>
<g fill="currentColor" font-family="inherit" text-anchor="middle">
<text x="91" y="82" font-size="15" font-weight="600">Intro call form</text><text x="91" y="102" font-size="12.5" opacity="0.7">/agencies/</text>
<text x="350" y="82" font-size="15" font-weight="600">Cloudflare Worker</text><text x="350" y="102" font-size="12.5" opacity="0.7">spam check, field mapping</text>
<text x="647" y="35" font-size="15" font-weight="600">Notion Agency Pipeline</text><text x="647" y="55" font-size="12.5" opacity="0.7">new row, scored and routed</text>
<text x="647" y="129" font-size="15" font-weight="600">Telegram</text><text x="647" y="149" font-size="12.5" opacity="0.7">ping with a link to the row</text>
</g>
</svg>
<svg class="pf-diagram-tall" viewBox="0 0 360 330" xmlns="http://www.w3.org/2000/svg" width="100%" aria-hidden="true">
<g fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.5">
<rect x="30" y="6" width="300" height="62" rx="10"/>
<rect x="30" y="118" width="300" height="62" rx="10"/>
<rect x="6" y="238" width="168" height="80" rx="10"/>
<rect x="186" y="238" width="168" height="80" rx="10"/>
<path d="M180 68V112" marker-end="url(#pfArrow)"/>
<path d="M150 180C150 208 90 208 90 232" marker-end="url(#pfArrow)"/>
<path d="M210 180C210 208 270 208 270 232" marker-end="url(#pfArrow)"/>
</g>
<g fill="currentColor" font-family="inherit" text-anchor="middle">
<text x="180" y="34" font-size="17" font-weight="600">Intro call form</text><text x="180" y="56" font-size="14" opacity="0.75">/agencies/</text>
<text x="180" y="146" font-size="17" font-weight="600">Cloudflare Worker</text><text x="180" y="168" font-size="14" opacity="0.75">spam check, field mapping</text>
<text x="90" y="268" font-size="16" font-weight="600">Notion pipeline</text><text x="90" y="290" font-size="13.5" opacity="0.75">new row, scored</text><text x="90" y="308" font-size="13.5" opacity="0.75">and routed</text>
<text x="270" y="268" font-size="16" font-weight="600">Telegram</text><text x="270" y="290" font-size="13.5" opacity="0.75">ping with a link</text><text x="270" y="308" font-size="13.5" opacity="0.75">to the row</text>
</g>
</svg>
</div>
<div class="pf-title"><span class="pf-rank">#4</span>Website enquiries that file themselves</div>
<div class="pf-line"><span class="pf-label">Problem</span>An enquiry that sits in an inbox goes cold. Copying it into a CRM by hand means some never make it.</div>
<div class="pf-line"><span class="pf-label">What I built</span>When someone fills in the intro call form on this site, it lands in my Notion pipeline and I get a Telegram message.</div>
<div class="pf-line"><span class="pf-label">How it works</span>Each enquiry is scored and sent to its next step automatically. It runs day and night, off my own computer.</div>
<details class="pf-tech"><summary>Technical details</summary><p>The form posts to a Cloudflare Worker, which checks for spam and maps the fields. Every enquiry lands with Source set to Website and Stage set to New. A honeypot, a hidden field only bots fill in, turns spam away before it reaches the pipeline.</p></details>
</div>

<div class="pf-card pf-wide">
<div class="pf-thumbs">
<figure class="pf-shot"><img src="/portfolio/automation/re-score-route.jpg" width="1474" height="342" alt="Reputation Engine: Score and Route workflow in n8n" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"><figcaption>Score and route</figcaption></figure>
<figure class="pf-shot"><img src="/portfolio/automation/re-draft-response.jpg" width="1474" height="342" alt="Reputation Engine: Draft Response workflow in n8n" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"><figcaption>Draft response</figcaption></figure>
<figure class="pf-shot"><img src="/portfolio/automation/re-manager-alert.jpg" width="1474" height="367" alt="Reputation Engine: Manager Alert workflow in n8n" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"><figcaption>Manager alert</figcaption></figure>
</div>
<div class="pf-title"><span class="pf-rank">#5</span>Reputation and Feedback Intelligence Engine <span class="pf-tag">Reference build</span></div>
<div class="pf-line"><span class="pf-label">Problem</span>A business with many locations hears about an unhappy customer too late, and replies are slow and uneven.</div>
<div class="pf-line"><span class="pf-label">What I built</span>A complete system I built end to end and tested live, ready to set up for an agency's clients with many locations. It is not client work.</div>
<div class="pf-line"><span class="pf-label">How it works</span>AI reads every customer reply and scores it. Clear rules then send it one of four ways: ready to post, private follow up, escalate, or hand to a person. Unhappy customers get a draft reply for staff to approve.</div>
<details class="pf-tech"><summary>Technical details</summary><p>Built in n8n. Each reply is scored for mood, seriousness and how sure the AI is; low confidence goes to a human. Escalations alert the branch manager by email and Telegram. A draft is never sent to a customer automatically. It passed a live end to end test, 5 out of 5.</p></details>
</div>

<div class="pf-card">
<figure class="pf-shot"><img src="/portfolio/automation/error-alert.jpg" width="460" height="254" alt="Shared error alert workflow in n8n" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"></figure>
<div class="pf-title"><span class="pf-rank">#6</span>Failure alerts: know the moment something breaks</div>
<div class="pf-line"><span class="pf-label">Problem</span>Automations fail quietly. You find out a week later, after the damage is done.</div>
<div class="pf-line"><span class="pf-label">What I built</span>A shared safety net for my systems.</div>
<div class="pf-line"><span class="pf-label">How it works</span>When any run fails, I get a Telegram message straight away that says what broke and where.</div>
<details class="pf-tech"><summary>Technical details</summary><p>One shared n8n error workflow. The alert names the workflow, the exact step, the error and the run ID, so I can fix it without hunting. It is wired into the LinkedIn Autopilot.</p></details>
</div>

<div class="pf-card">
<div class="pf-title"><span class="pf-rank">#7</span>Blog production with a human sign off</div>
<div class="pf-line"><span class="pf-label">Problem</span>Publishing every week takes research, writing and checks, and an AI draft can go live without anyone reading it.</div>
<div class="pf-line"><span class="pf-label">What I built</span>A weekly run that researches keywords, drafts the article and checks the whole site still builds.</div>
<div class="pf-line"><span class="pf-label">How it works</span>Nothing publishes until I approve the article by name.</div>
<details class="pf-tech"><summary>Technical details</summary><p>The approval gate exists because an early version published unreviewed. I fixed it by design, not by promising to be careful.</p></details>
</div>

<div class="pf-card pf-wide">
<figure class="pf-shot"><img src="/portfolio/automation/research-topic-scoring.jpg" width="1006" height="408" alt="Research Topic workflow in n8n: news and trends feeds scored by AI" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"></figure>
<div class="pf-title"><span class="pf-rank">#8</span>Topic research that does the reading for you</div>
<div class="pf-line"><span class="pf-label">Problem</span>Finding something worth saying can take an hour of reading before you write a word.</div>
<div class="pf-line"><span class="pf-label">What I built</span>A research step that finds fresh news and trends on a topic and keeps only the best sources.</div>
<div class="pf-line"><span class="pf-label">How it works</span>AI scores every item it finds. The writing step only gets the top sources, with real names and links.</div>
<details class="pf-tech"><summary>Technical details</summary><p>Google News and Google Trends go in, up to 20 items get scored and the top 6 are kept. Any source without a real publication name is dropped, so nothing is credited to "Markets" or a bare web address.</p></details>
</div>
</div>

<div class="pf-section-cta">
<p>Want a system like these for your business?</p>
<a href="/agencies/#call" class="btn btn-primary">Book an intro call</a>
</div>

<h2 id="youtube-results">YouTube results</h2>

Ranked by views. Before I built automations, I was a growth marketer. Every screenshot comes from YouTube Studio.

<div class="pf-grid">
<div class="pf-card">
<figure class="pf-shot"><img src="/proof/ggtv-lifetime.webp" width="1280" height="720" alt="Great Grace TV lifetime analytics in YouTube Studio: views, watch hours and subscribers" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"></figure>
<div class="pf-title"><span class="pf-rank">#1</span>Great Grace TV</div>
<div class="pf-line">As Social Media Growth Marketer, I grew Great Grace TV's channel from 3,000 to 67K+ subscribers and 10M+ organic views.</div>
<div class="pf-line"><strong>10M+ views</strong>, Great Grace TV · <strong>67K+ subscribers</strong>, Great Grace TV · <strong>73M+ impressions</strong>, Great Grace TV</div>
</div>

<div class="pf-card">
<figure class="pf-shot"><img src="/proof/channel-724k.webp" width="1280" height="720" alt="YouTube Studio for a channel: 724.6K views, 118.1K watch hours and 6.7K new subscribers" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"></figure>
<div class="pf-title"><span class="pf-rank">#2</span>A channel with 724K+ views</div>
<div class="pf-line">724K+ views, 6.7K new subscribers and 118K watch hours, January 2023 to February 2024.</div>
</div>

<div class="pf-card">
<figure class="pf-shot"><img src="/proof/channel-593k.webp" width="1280" height="720" alt="YouTube Studio for a channel: 593.4K lifetime views, 32.5K watch hours and 2.1K subscribers" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"></figure>
<div class="pf-title"><span class="pf-rank">#3</span>A channel with 593K+ views</div>
<div class="pf-line">593K+ views, 2.1K subscribers and 32.5K watch hours, grown from scratch.</div>
</div>

<div class="pf-card">
<figure class="pf-shot"><img src="/proof/channel-21k.webp" width="1280" height="720" alt="YouTube Studio for a channel: 21.3K views and 1.3K new subscribers from June 2024 to June 2025" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)"></figure>
<div class="pf-title"><span class="pf-rank">#4</span>A channel with 21K views</div>
<div class="pf-line">21K views and 1.3K subscribers in its first year.</div>
</div>
</div>

### Community growth

<div class="pf-grid">
<div class="pf-card pf-wide">
<div class="pf-title">Ayoken: community that supported a $1.4M raise</div>
<div class="pf-line">At Ayoken, a Web3 NFT marketplace, I built the Discord and Telegram communities from scratch and led community growth that supported a <strong>$1.4M pre-seed raise</strong>.</div>
</div>
</div>

See every screenshot, including earnings, on the [YouTube Growth page](/youtube/#real-results-straight-from-youtube).

<div class="pf-section-cta">
<p>Want the right people to find you on YouTube?</p>
<a href="/consult/" class="btn btn-primary">Book a strategy call</a>
</div>
