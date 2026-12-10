+++
title = "Ledgerline: a trading journal that enforces your rules"
date = 2026-12-10T12:00:00+01:00
draft = false
aliases = ["/posts/trade-desk-case-study/"]
description = "Case study: a trading journal that checks each trade against the account's own rules at the moment it is logged. Self hosted n8n in Docker on WSL2, Cloudflare Tunnel and Access, Google Sheets, a Telegram bot and OpenAI. Architecture, DevOps decisions and sample data."
summary = "A trading journal that checks each trade against the account's own rules at the moment it is logged, with a web dashboard and a Telegram bot on one record. Architecture and DevOps decisions, with sample data."
tags = ["n8n", "devops", "automation", "telegram", "cloudflare", "google-sheets", "openai", "case-study"]
categories = ["Automation"]
showReadingTime = true
showWordCount = false
caseStudy = true
preloadPoster = "ledgerline-demo-poster.jpg"

[video]
  name = "Ledgerline demo walkthrough (sample data)"
  description = "A 58 second silent walkthrough of Ledgerline with invented sample data: the dashboard, the instrument library, rule enforcement, reports and the Telegram bot."
  mp4 = "ledgerline-demo.mp4"
  poster = "ledgerline-demo-poster.jpg"
  duration = "PT58S"
  width = 1920
  height = 1080
+++

<style>
.ll-lede { font-size: 1.15rem; line-height: 1.6; color: var(--text-primary); margin: 0 0 0.5rem; }
.ll-role { display: inline-block; font-size: 0.85rem; font-weight: 600; letter-spacing: 0.02em; color: var(--accent-text); border: 1px solid var(--accent-text); border-radius: 99px; padding: 3px 12px; margin: 0.25rem 0 1.25rem; }
.ll-video { margin: 0 0 0.5rem !important; }
.ll-video video { display: block; width: 100%; height: auto; aspect-ratio: 16 / 9; border-radius: 10px; border: 1px solid var(--border-color); background: #0b0d12; }
.ll-note { font-size: 0.85rem; color: var(--text-muted); margin: 0.4rem 0 2rem; }
.ll-buckets { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; margin: 1rem 0 2rem; }
.ll-card { border: 1px solid var(--border-color); border-radius: 12px; padding: 1.1rem 1.15rem; background: var(--card-bg); min-width: 0; }
.ll-card h3 { font-size: 1.02rem !important; margin: 0 0 0.5rem !important; }
.ll-card p { font-size: 0.92rem; line-height: 1.55; margin: 0; color: var(--text-secondary); }
.ll-diagram { margin: 1rem 0 0.5rem; color: var(--text-primary); }
.ll-diagram svg { display: block; width: 100%; height: auto; }
.ll-diagram .bx { fill: var(--card-bg); stroke: var(--text-muted); stroke-width: 1.2; }
.ll-diagram .grp { fill: none; stroke: var(--text-muted); stroke-width: 1.2; stroke-dasharray: 6 5; }
.ll-diagram .t { fill: var(--text-primary); font: 600 15px system-ui, sans-serif; }
.ll-diagram .s { fill: var(--text-secondary); font: 400 12.5px system-ui, sans-serif; }
.ll-diagram .g { fill: var(--text-muted); font: 600 11.5px system-ui, sans-serif; letter-spacing: 0.06em; text-transform: uppercase; }
.ll-diagram .ln { stroke: var(--accent-text); stroke-width: 1.6; fill: none; }
.ll-diagram .ln.doc { stroke: var(--text-muted); stroke-dasharray: 5 4; }
.ll-diagram .ah { fill: var(--accent-text); }
.ll-diagram .ah.doc { fill: var(--text-muted); }
.ll-diagram .ll-dg-tall { display: none; }
@media (max-width: 767px) { .ll-diagram .ll-dg-wide { display: none; } .ll-diagram .ll-dg-tall { display: block; max-width: 380px; margin: 0 auto; } }
.ll-dec { border-left: 2px solid var(--accent-glow); padding: 0.1rem 0 0.1rem 1rem; margin: 1.25rem 0; }
.ll-dec h3 { margin: 0 0 0.4rem !important; font-size: 1.05rem !important; }
.ll-dec p { margin: 0.25rem 0 !important; }
.ll-gallery { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; margin: 1rem 0 2rem; }
.ll-gallery figure { margin: 0 !important; min-width: 0; }
.prose .ll-gallery img { margin: 0 !important; border: 1px solid var(--border-color); border-radius: 8px !important; cursor: zoom-in; background: #0b0d12; }
.ll-gallery figcaption { font-size: 0.85rem !important; font-style: normal !important; color: var(--text-secondary); margin-top: 0.45rem; }
.ll-cta { border: 1px solid var(--border-color); border-radius: 12px; padding: 1.25rem; background: var(--card-bg); text-align: center; margin: 2.5rem 0 1.5rem; }
.ll-cta p { margin: 0 0 0.9rem !important; font-size: 1.05rem; color: var(--text-primary); }
.ll-foot { font-size: 0.82rem; color: var(--text-muted); border-top: 1px solid var(--border-color); padding-top: 1rem; margin-top: 2rem; }
@media (max-width: 767px) {
  .ll-buckets, .ll-gallery { grid-template-columns: 1fr; }
}
</style>

<p class="ll-lede">Ledgerline is a trading journal that checks every trade against the account's own rules at the moment it is logged, from a web dashboard or a Telegram message.</p>

<span class="ll-role">Solo: architecture, automation, DevOps, product</span>

<figure class="ll-video">
<video controls preload="metadata" playsinline width="1920" height="1080" poster="ledgerline-demo-poster.jpg" aria-label="Ledgerline walkthrough, 58 seconds, no sound, sample data">
<source src="ledgerline-demo.mp4" type="video/mp4">
Your browser cannot play this video. The screenshots further down show the same screens.
</video>
</figure>
<p class="ll-note">Sample data shown. The accounts, trades, balances and rules in the video and screenshots are invented. 58 seconds, no sound.</p>

## The problem

Traders are told to follow a process, but most cannot prove they did. A spreadsheet journal can be edited quietly after the fact, and nothing checks the rules at the moment a trade is logged, so rule breaks only show up later, if at all.

## What I built

<div class="ll-buckets">
<div class="ll-card">
<h3>Rules checked at logging time</h3>
<p>Each account has its own rules: trading days, size limits and risk per trade. A trade is checked against them before it is saved. Rule changes apply forward only, so past trades keep the rules they were taken under.</p>
</div>
<div class="ll-card">
<h3>A worldwide instrument library</h3>
<p>100 instruments across futures, CFDs and forex, 39 of them verified against exchange specifications. Defaults follow the account type, specs can be edited, and changes are versioned so old trades keep the spec they used.</p>
</div>
<div class="ll-card">
<h3>Two interfaces, one record</h3>
<p>A web dashboard and a Telegram bot with 42 commands write to the same journal. A trade can be logged in one line, and the bot replies with a confirmation card before anything is saved.</p>
</div>
</div>

## Architecture

<div class="ll-diagram">
<svg class="ll-dg-wide" viewBox="0 0 1000 390" role="img" aria-labelledby="ll-dg-t ll-dg-d" xmlns="http://www.w3.org/2000/svg">
<title id="ll-dg-t">Ledgerline architecture</title>
<desc id="ll-dg-d">The Telegram bot and the web dashboard both connect through Cloudflare. The dashboard sits behind Cloudflare Access, and Cloudflare Tunnel carries traffic to a self hosted machine running WSL2. There, n8n runs in Docker, next to a small dashboard server that forwards to n8n. n8n reads and writes Google Sheets, the system of record, and calls OpenAI to parse plain language trade messages. Notion holds the documentation and is not in the request path.</desc>
<defs>
<marker id="ll-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker>
<marker id="ll-ad" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah doc" d="M0,0 L10,5 L0,10 z"/></marker>
</defs>
<text class="g" x="20" y="24">People</text>
<rect class="bx" x="20" y="40" width="200" height="70" rx="10"/>
<text class="t" x="36" y="68">Telegram bot</text>
<text class="s" x="36" y="90">one line trade logging</text>
<rect class="bx" x="20" y="200" width="200" height="70" rx="10"/>
<text class="t" x="36" y="228">Web dashboard</text>
<text class="s" x="36" y="250">behind Cloudflare Access</text>
<text class="g" x="270" y="24">Edge</text>
<rect class="bx" x="270" y="40" width="200" height="230" rx="10"/>
<text class="t" x="286" y="68">Cloudflare</text>
<text class="s" x="286" y="100">Access: zero trust login</text>
<text class="s" x="286" y="118">for the dashboard</text>
<text class="s" x="286" y="160">Tunnel: outbound only</text>
<text class="s" x="286" y="178">link to the host, no</text>
<text class="s" x="286" y="196">open inbound ports</text>
<text class="g" x="520" y="24">Self hosted, WSL2</text>
<rect class="grp" x="520" y="40" width="230" height="230" rx="12"/>
<rect class="bx" x="536" y="58" width="198" height="82" rx="10"/>
<text class="t" x="552" y="86">n8n in Docker</text>
<text class="s" x="552" y="108">workflows and rule checks,</text>
<text class="s" x="552" y="126">schedules, error handler</text>
<rect class="bx" x="536" y="182" width="198" height="70" rx="10"/>
<text class="t" x="552" y="210">Dashboard server</text>
<text class="s" x="552" y="232">validates, then forwards</text>
<text class="g" x="800" y="24">Services</text>
<rect class="bx" x="800" y="40" width="180" height="70" rx="10"/>
<text class="t" x="816" y="68">Google Sheets</text>
<text class="s" x="816" y="90">system of record</text>
<rect class="bx" x="800" y="130" width="180" height="70" rx="10"/>
<text class="t" x="816" y="158">OpenAI</text>
<text class="s" x="816" y="180">parses plain language</text>
<rect class="bx" x="800" y="300" width="180" height="70" rx="10"/>
<text class="t" x="816" y="328">Notion</text>
<text class="s" x="816" y="350">docs and runbooks</text>
<path class="ln" d="M220,75 L268,75" marker-end="url(#ll-a)"/>
<path class="ln" d="M220,235 L268,235" marker-end="url(#ll-a)"/>
<path class="ln" d="M470,95 L534,95" marker-end="url(#ll-a)"/>
<path class="ln" d="M470,217 L534,217" marker-end="url(#ll-a)"/>
<path class="ln" d="M635,182 L635,142" marker-end="url(#ll-a)"/>
<path class="ln" d="M734,78 L798,75" marker-start="url(#ll-a)" marker-end="url(#ll-a)"/>
<path class="ln" d="M734,120 L798,162" marker-end="url(#ll-a)"/>
<path class="ln doc" d="M635,270 L635,335 L798,335" marker-end="url(#ll-ad)"/>
<text class="s" x="20" y="335">Solid lines: request path.</text>
<text class="s" x="20" y="355">Dashed line: documentation only.</text>
</svg>
<svg class="ll-dg-tall" viewBox="0 0 360 700" role="img" aria-labelledby="ll-dgm-t ll-dgm-d" xmlns="http://www.w3.org/2000/svg">
<title id="ll-dgm-t">Ledgerline architecture</title>
<desc id="ll-dgm-d">The Telegram bot and the web dashboard both connect through Cloudflare. The dashboard sits behind Cloudflare Access, and Cloudflare Tunnel carries traffic to a self hosted machine running WSL2. There, n8n runs in Docker, next to a small dashboard server that forwards to n8n. n8n reads and writes Google Sheets, the system of record, and calls OpenAI to parse plain language trade messages. Notion holds the documentation and is not in the request path.</desc>
<defs>
<marker id="ll-m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0,0 L10,5 L0,10 z"/></marker>
<marker id="ll-md" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah doc" d="M0,0 L10,5 L0,10 z"/></marker>
</defs>
<rect class="bx" x="10" y="10" width="160" height="64" rx="10"/>
<text class="t" x="24" y="36">Telegram bot</text>
<text class="s" x="24" y="57">one line logging</text>
<rect class="bx" x="190" y="10" width="160" height="64" rx="10"/>
<text class="t" x="204" y="36">Web dashboard</text>
<text class="s" x="204" y="57">behind Access</text>
<rect class="bx" x="10" y="120" width="340" height="88" rx="10"/>
<text class="t" x="24" y="146">Cloudflare</text>
<text class="s" x="24" y="168">Access: zero trust login for the dashboard</text>
<text class="s" x="24" y="190">Tunnel: outbound only, no open inbound ports</text>
<text class="g" x="10" y="246">Self hosted, WSL2</text>
<rect class="grp" x="10" y="256" width="340" height="190" rx="12"/>
<rect class="bx" x="26" y="272" width="308" height="72" rx="10"/>
<text class="t" x="40" y="298">n8n in Docker</text>
<text class="s" x="40" y="320">workflows, rule checks, schedules, errors</text>
<rect class="bx" x="26" y="370" width="308" height="60" rx="10"/>
<text class="t" x="40" y="396">Dashboard server</text>
<text class="s" x="40" y="416">validates, then forwards to n8n</text>
<rect class="bx" x="10" y="500" width="160" height="64" rx="10"/>
<text class="t" x="24" y="526">Google Sheets</text>
<text class="s" x="24" y="547">system of record</text>
<rect class="bx" x="190" y="500" width="160" height="64" rx="10"/>
<text class="t" x="204" y="526">OpenAI</text>
<text class="s" x="204" y="547">language parsing</text>
<rect class="bx" x="100" y="612" width="160" height="64" rx="10"/>
<text class="t" x="114" y="638">Notion</text>
<text class="s" x="114" y="659">docs (dashed)</text>
<path class="ln" d="M90,74 L90,118" marker-end="url(#ll-m)"/>
<path class="ln" d="M270,74 L270,118" marker-end="url(#ll-m)"/>
<path class="ln" d="M180,208 L180,270" marker-end="url(#ll-m)"/>
<path class="ln" d="M300,370 L300,346" marker-end="url(#ll-m)"/>
<path class="ln" d="M90,446 L90,498" marker-start="url(#ll-m)" marker-end="url(#ll-m)"/>
<path class="ln" d="M270,446 L270,498" marker-end="url(#ll-m)"/>
<path class="ln doc" d="M180,446 L180,610" marker-end="url(#ll-md)"/>
</svg>
</div>
<p class="ll-note">Simplified. No hostnames, addresses or credentials are shown.</p>

## Engineering and DevOps decisions

<div class="ll-dec">
<h3>Google Sheets read quota storms</h3>
<p><strong>Problem:</strong> Several scheduled workflows and the bot read the same configuration at once, and bursts ran into the Google Sheets per minute read quota.</p>
<p><strong>Decision:</strong> A shared configuration cache that lives for 60 seconds, staggered schedules so jobs no longer start together, and retries with random jitter on every sheet read. The error handler stays quiet on background quota noise and sends one grouped alert per hour, and an <code>/errors</code> command shows recent errors on demand.</p>
<p><strong>Result:</strong> Reads are spread out instead of arriving in bursts, and an alert means something needs attention.</p>
</div>

<div class="ll-dec">
<h3>Safe change management</h3>
<p><strong>Problem:</strong> The journal is a live record, so a bad change can corrupt history or block logging during a session.</p>
<p><strong>Decision:</strong> Rules are versioned and changes apply forward only. Every deploy starts with a backup and a written rollback, releases are tagged in git in both repositories (the bot and the dashboard), and the automation engine is never restarted without explicit approval.</p>
<p><strong>Result:</strong> Any release can be traced to a tag and reversed, and old trades are never judged by new rules.</p>
</div>

<div class="ll-dec">
<h3>Testing</h3>
<p><strong>Problem:</strong> Rule checks, size math and message parsing touch real records, so regressions are expensive.</p>
<p><strong>Decision:</strong> Automated test suites for the bot cover the rule checks, the instrument library, parsing, formatting and the workflow graphs, and they run before every release.</p>
<p><strong>Result:</strong> 42 of 42 bot test suites passed at the last release.</p>
</div>

<div class="ll-dec">
<h3>Access and security</h3>
<p><strong>Problem:</strong> A private financial dashboard must not be reachable by anyone who finds its address.</p>
<p><strong>Decision:</strong> The dashboard sits behind Cloudflare Access, a zero trust login, and the host is reached only through Cloudflare Tunnel. No secrets live in the repositories or appear in logs and output, and a test gate must pass before go live.</p>
<p><strong>Result:</strong> Nothing on the host is exposed directly, and a leaked link is not enough to see data.</p>
</div>

<div class="ll-dec">
<h3>Multi account design</h3>
<p><strong>Problem:</strong> With several accounts, a trade logged to the wrong one quietly breaks every report.</p>
<p><strong>Decision:</strong> One account is active at a time, and its name appears on every confirmation card. Demo and paper commands are pinned to the forward test account, so practice trades never land in a funded account.</p>
<p><strong>Result:</strong> The target account is visible before every save, and practice stays separate from real records.</p>
</div>

## Screenshots

<div class="ll-gallery">
<figure><img src="ledgerline-01-dashboard.webp" width="1600" height="836" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)" alt="Ledgerline dashboard with sample data: net result from trades, account balance, drawdown buffer, win rate, rule adherence and this week's trading days"><figcaption>Dashboard</figcaption></figure>
<figure><img src="ledgerline-02-equity-curve.webp" width="1600" height="836" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)" alt="Equity curve for a sample account drawn above a dashed max loss floor, with summary statistics such as max drawdown below it"><figcaption>Equity curve with the max loss floor</figcaption></figure>
<figure><img src="ledgerline-05-instruments-search.webp" width="1600" height="836" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)" alt="Instrument library searched for nq: micro and standard Nasdaq 100 futures on CME with tick size, point value and a Verified status"><figcaption>Instrument library search</figcaption></figure>
<figure><img src="ledgerline-06-log-a-trade.webp" width="1600" height="836" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)" alt="Log a trade form for a long futures trade: direction, contracts, date, entry and exit prices, stop, planned risk and session"><figcaption>Log a trade</figcaption></figure>
<figure><img src="ledgerline-07-reports-and-gates.webp" width="1600" height="836" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)" alt="Reports and Gates page with sample data: stage and gate progress, and an edge ledger that filters paper, demo, one account or all history"><figcaption>Reports and gates</figcaption></figure>
<figure><img src="ledgerline-08-playbook-and-rules.webp" width="1600" height="836" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)" alt="Playbook and Rules page for a sample account: the rules in force, such as fixed trading days and writing trade ideas before a deadline, above the account limits editor"><figcaption>Playbook and rules</figcaption></figure>
<figure><img src="ledgerline-09-telegram-confirmation-card.webp" width="1600" height="836" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)" alt="Telegram style confirmation card for the one line message long 2 mym 44100 out 44130 stop 44080: it names the sample account, checks size and risk, shows the result and offers Log it or Cancel"><figcaption>Telegram confirmation card (mock up from the bot's own message code)</figcaption></figure>
<figure><img src="ledgerline-10-telegram-command-menu.webp" width="1600" height="836" loading="lazy" decoding="async" class="nozoom" onclick="openShotLightbox(this.src,this.alt)" alt="Telegram style command menu opening with the logging commands, such as /use, /log, /demo and /paper"><figcaption>Telegram command menu (mock up)</figcaption></figure>
</div>

## Stack

- n8n, self hosted in Docker on WSL2
- Cloudflare Tunnel and Cloudflare Access
- Google Sheets
- Telegram Bot API
- OpenAI
- Notion
- Git
- GitHub Actions
- Hugo

## What I'd do next

These are plans, not features that exist today.

- **Plan:** move the record from Google Sheets to Postgres, for real transactions, constraints and no read quota.
- **Plan:** a hosted deployment with uptime monitoring and alerting, so the system does not depend on one machine.
- **Plan:** multi user support, with separate data and access per trader.

<div class="ll-cta">
<p>Need something like this automated?</p>
<a href="/agencies/#call" class="btn btn-primary">Book a call</a>
</div>

<p class="ll-foot">Ledgerline is a working name. Sample data shown. This is a journal and process tool, not trading advice, and no performance claims are made.</p>
