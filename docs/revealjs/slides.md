<!-- .slide: data-background-color="#0f172a" class="dark" data-state="title" -->

<div style="height:100%;display:flex;flex-direction:column;justify-content:center">
<span class="kicker" style="color:#a5b4fc">SYP · Project Proposal</span>
<h1>Rapid<span style="color:#818cf8">flow</span></h1>
<p class="lead">The AI marketing agent that learns your brand and turns it into short-form video ads.</p>
<p class="small muted" style="margin-top:2em">Florian · 2026</p>
</div>

Note:
One sentence: Rapidflow helps small brands produce short-form video ads without a production team.

---

<span class="kicker">The market</span>

## E-commerce brands live on short-form video

<div class="columns">
<div>

- Small & mid-sized **e-commerce** and **consumer brands**
- Customers discover products on **TikTok, Instagram, YouTube**
- They need a steady stream of **ads** and **organic content**
- Made by in-house marketers, UGC creators or agencies

</div>
<div>
<div class="grid g3" style="margin-top:0.2em">
<div class="card" style="text-align:center"><h3>TikTok</h3><p>ads + organic</p></div>
<div class="card" style="text-align:center"><h3>Reels</h3><p>ads + organic</p></div>
<div class="card" style="text-align:center"><h3>Shorts</h3><p>ads + organic</p></div>
</div>
<div class="grid" style="margin-top:0.6em;gap:0.45em">
<div class="card"><h3>Who uses Rapidflow</h3><p>Marketing employees · marketing managers · UGC creators</p></div>
<div class="card"><h3>Who decides</h3><p>Company management – time and cost saved</p></div>
</div>
</div>
</div>

---

<span class="kicker">The problem</span>

## Every video is made by hand

<div class="flow">
<div class="step"><b>Research</b>ideas & trends</div>
<div class="arrow">→</div>
<div class="step"><b>Script</b>concept & copy</div>
<div class="arrow">→</div>
<div class="step"><b>Assets</b>images, clips, product shots</div>
<div class="arrow">→</div>
<div class="step"><b>Film & edit</b>cut, captions, audio</div>
<div class="arrow">→</div>
<div class="step"><b>Review</b>quality & brand check</div>
</div>

<div class="equation" style="margin:0.9em 0 0.5em">
<div class="term"><span class="v">5</span><span class="l">videos / week</span></div>
<div class="op">×</div>
<div class="term"><span class="v">3–5 h</span><span class="l">per video</span></div>
<div class="op">=</div>
<div class="term"><span class="v big" style="font-size:1.8em">15–25 h</span><span class="l">production work / week</span></div>
</div>

<p class="small muted">Small & mid-sized brands on TikTok, Instagram and YouTube often lack the people and budget for this. Figures are initial estimates, to be verified through interviews.</p>

Note:
Target users: marketing employees and managers at SMEs, plus UGC creators.

---

<span class="kicker">The idea</span>

## One app for the whole video pipeline

<div class="flow accent">
<div class="step"><b>Brand Scan</b>paste a URL</div>
<div class="arrow">→</div>
<div class="step"><b>Brand Kit</b>colors, fonts, logos</div>
<div class="arrow">→</div>
<div class="step"><b>Assets</b>products, characters, scenes</div>
<div class="arrow">→</div>
<div class="step"><b>Video</b>template + script + voiceover</div>
<div class="arrow">→</div>
<div class="step"><b>Analytics</b>what performs?</div>
</div>

<div class="columns" style="margin-top:0.8em">
<div class="card"><h3>⚡ Automatic workflow</h3><p>The AI agent picks the format, writes the script and prompts and generates the video.</p></div>
<div class="card"><h3>✎ Manual workflow</h3><p>The user controls each step: edit the script, swap assets, regenerate parts.</p></div>
</div>

<p class="small muted" style="margin-top:0.8em">↺ Performance data flows back into future content recommendations.</p>

---

<span class="kicker">Scope</span>

## What Rapidflow does – and doesn't

<div class="grid g3">
<div class="card"><span class="num">1</span><h3>Brand Scan & Brand Kit</h3><p>Extract colors, fonts, logos from a website.</p></div>
<div class="card"><span class="num">2</span><h3>Asset generation</h3><p>Images, products, characters in a reusable library.</p></div>
<div class="card"><span class="num">3</span><h3>Video templates</h3><p>UGC, unboxing, before/after, POV.</p></div>
<div class="card"><span class="num">4</span><h3>Script & voiceover</h3><p>Generated scripts, prompts and voiceovers.</p></div>
<div class="card"><span class="num">5</span><h3>Auto & manual mode</h3><p>Let the agent run, or take control.</p></div>
<div class="card"><span class="num">6</span><h3>Performance analysis</h3><p>Views, likes, engagement → better ideas.</p></div>
</div>

<p class="small" style="margin-top:0.9em"><strong style="color:var(--bad)">✕ Not in scope:</strong> <span class="muted">auto-posting · long-form video · replying to comments · ad budgets & campaigns · full account management</span></p>

Note:
Success = each feature demonstrated with a test account and documented test cases, e.g. concept → MP4 export.

---

<span class="kicker">Risks</span>

## What could go wrong

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Poor image / video quality | <span class="pill med">Medium</span> | <span class="pill high">High</span> | Manual editing, regenerate single assets |
| Incorrect or unsuitable scripts | <span class="pill med">Medium</span> | <span class="pill high">High</span> | Review & edit before generating |
| External AI services unavailable | <span class="pill med">Medium</span> | <span class="pill high">High</span> | Error handling, clear failure messages |
| AI API costs too high | <span class="pill med">Medium</span> | <span class="pill med">Medium</span> | Monitor usage, limit requests |
| User / brand data exposed | <span class="pill low">Low</span> | <span class="pill high">High</span> | Access control, secure storage |

---

<span class="kicker">Technology & team</span>

## How it's built

<div class="arch" style="margin-top:0.4em">
<div class="box"><b>Angular</b><span>Frontend · TypeScript</span></div>
<div class="link">REST&nbsp;→</div>
<div class="box"><b>Express.js</b><span>Backend API · TypeScript</span></div>
<div class="link">→</div>
<div class="stack">
<div class="box"><b>PostgreSQL</b><span>users, brands, projects, assets</span></div>
<div class="box ext"><b>AI APIs</b><span>scripts, images, video, voice</span></div>
<div class="box ext"><b>Analytics APIs</b><span>video performance</span></div>
</div>
</div>

<div class="grid g3" style="margin-top:1em">
<div class="card"><h3>Web app</h3><p>Runs in the browser, no installation.</p></div>
<div class="card"><h3>No custom models</h3><p>External AI APIs – faster and cheaper.</p></div>
<div class="card"><h3>Florian · 37–76 h</h3><p>Free tiers and low-cost services preferred.</p></div>
</div>

---

<!-- .slide: data-background-color="#0f172a" class="dark" -->

<div style="height:100%;display:flex;flex-direction:column;justify-content:center">
<span class="kicker" style="color:#a5b4fc">Rapidflow</span>
<h1>Thank you!</h1>
<p class="lead">Questions?</p>
</div>
