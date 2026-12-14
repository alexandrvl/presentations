---
theme: default
title: The Agentic Enterprise
titleTemplate: '%s'
info: |
  A workshop on what changed in enterprise AI during 2026, and what to do about it in 2027.
author: Workshop
keywords: agentic enterprise, verification, harness engineering, AI governance
colorSchema: light
aspectRatio: 16/9
routerMode: hash
presenter: true
drawings:
  enabled: true
  persist: false
fonts:
  sans: Source Sans 3
  serif: Source Serif 4
  mono: IBM Plex Mono
htmlAttrs:
  lang: en
themeConfig:
  primary: '#1d4e89'
---

# The Agentic Enterprise

2026 realities and the 2027 blueprint

A workshop for the people who build the software, pay for the models, and answer for the risk.

<!--
Open by naming the room: engineering, product, security, and the budget owners. This is not a model bake-off. The claim of the hour: the model is no longer the advantage. The harness around it is.

Sources for the whole talk live in the 2026 briefing: OpenRouter State of AI, Menlo Ventures, DORA, Chen and Stratton, IBM Cost of a Data Breach, Veracode, and the Peng on-prem study.
-->

---

# How we will use the hour

<div class="agenda">
  <div class="card">
    <strong>1 · Where we are</strong>
    <p>The spend is in. The return is not automatic.</p>
  </div>
  <div class="card">
    <strong>2 · The delivery problem</strong>
    <p>Agents write faster than teams can prove the work.</p>
  </div>
  <div class="card">
    <strong>3 · How work gets built</strong>
    <p>Specs, harnesses, sandboxes, and a gateway.</p>
  </div>
  <div class="card">
    <strong>4 · What to do next</strong>
    <p>Five moves you can fund this quarter.</p>
  </div>
</div>

<p class="callout">Leave with one decision and the tool that implements it. The figures are from 2026 research, not from a vendor demo.</p>

<!--
Tell people they can interrupt at the section breaks. Presenter mode (press p) has the sources and the numbers that do not fit on the slide.

If the room is mostly non-engineers, linger on sections 1, 2, and 4. Section 3 is the operating model.
-->

---
layout: section
---

# Where we are

Capital built the infrastructure. Discipline still has to extract the return.

<!--
Chapter 1. About ten minutes. The point is orientation: we are past the shopping phase.
-->

---

# Advantage moved from the unit to the network

<NetworkSplit />

<p class="callout">In 2026 the shift was from raw model power to agentic systems. Survival goes to the adaptable architecture.</p>

<!--
Use the analogy lightly. Do not go into paleontology. One sentence if asked: the historical pattern is that flexible, networked groups outlast isolated high-capacity ones. Then come back to the enterprise.

The rest of this chapter is the evidence for that shift: spend, who consumes the tokens, and where the money actually goes.
-->

---

# We are at the peak of the installation phase

<PerezPeak />

<div class="chips">
  <article><strong>$176.8B</strong><span>US generative AI spend. Up 5.4× from 2025.</span></article>
  <article><strong>$1.3T</strong><span>Infrastructure investment headed past this by 2027.</span></article>
  <article><strong>Data wall</strong><span>High-quality human text runs short around 2028.</span></article>
  <article><strong>Energy wall</strong><span>AI data-center electricity jumped about 50%.</span></article>
</div>

<!--
Perez: this is the top of the installation / frenzy phase, before the deployment phase pays the investment back. Say "you are here" out loud.

Do not say hyperscalers have already spent $1.3T. S&P's figure is a projection through 2027. Epoch's work shows capex growing about 70% a year while operating cash flow grows much slower, and the two curves meet.

Energy: IEA, AI data-center demand +50%. If someone asks about local opposition, Gallup found 71% of Americans opposed a data center nearby, and projects worth about $68B were delayed or blocked in one quarter. That is a note, not a slide.

Double chasm, if you need the frame: financial ROI on one side, security on the other. We take ROI in the next chapter and security in chapter 3.
-->

---

# The consumer of intelligence is now a software loop

<Crossover />

<div class="chips three">
  <article><strong>79%</strong><span>of tokens, by late 2026, consumed by agents.</span></article>
  <article><strong>54%</strong><span>of gateway spend, from 21% of requests.</span></article>
  <article><strong>24×</strong><span>An agent request versus a person in a chat box.</span></article>
</div>

<!--
Stress the mismatch: fewer requests, most of the tokens, half the bill. That is why a chat-bot policy does not govern this.

79% tokens, 54% spend, 21% of requests: OpenRouter, late 2026. The 24× comparison is the same research, reported against a human request. Do not invent an absolute token count if someone asks; the multiple is the durable figure.
-->

---

# Cheaper intelligence raised the bill

<JevonsChart />

<p class="callout">Cache hit rates of 91–93% made 100-step loops affordable. Total spend still rose. That is Jevons, not a discount.</p>

<!--
Jevons: efficiency increases consumption. The practical FinOps line, from the 2027 checklist: measure the cost of a verified task, not the price per million tokens. Prefix-cache stability matters more than the list price.

If asked for a floor: effective prices near $0.12 per million tokens show up once cache hits are that high. Say it as an illustration, not a quote you will put in a contract.
-->

---

# Routine work is cheap. Judgment is not.

<div class="bars">
  <div class="bar-row">
    <span>Anthropic</span>
    <div class="track"><div class="fill" style="width: 55%"></div></div>
    <strong>55%</strong>
  </div>
  <div class="bar-row">
    <span>OpenAI</span>
    <div class="track"><div class="fill alt" style="width: 31%"></div></div>
    <strong>31%</strong>
  </div>
  <div class="bar-row">
    <span>Everyone else</span>
    <div class="track"><div class="fill muted" style="width: 14%"></div></div>
    <strong>14%</strong>
  </div>
</div>

<p class="callout">That is enterprise API spend. Together, Anthropic and OpenAI hold 86%. Open-weight models can be most of the public token volume and still about 4% of the corporate bill.</p>

<!--
Menlo Ventures, late 2026: Anthropic 55% (Ramp's November read was 58.7%), OpenAI 31%, Google direct API about 9%. 86% is Anthropic plus OpenAI.

OpenRouter: open-weight models process about 78% of total token volume and 19% of enterprise tokens, at about 4% of corporate spend. A large share of open-weight volume comes from Chinese labs (DeepSeek, Moonshot, Qwen, GLM). 77% of enterprises weigh the vendor's country. Say that only if the room asks where the cheap tokens come from. Do not turn this slide into geopolitics.

The decision: closed frontier models plan and do hard reasoning. Cheap or local models execute the bulk.
-->

---
layout: section
---

# The delivery problem

We made generation cheap, and verification the scarce resource.

<!--
Chapter 2. This is the emotional center of the workshop. Slow down. The next three slides are one argument: more code, a tax on seniors, and a measurement system that still counts the wrong thing.
-->

---

# We optimized the wrong bottleneck

<ThroughputFunnel />

<p class="callout warn">Writing original code fell 22.7%. Reviewing other people's code rose 43.4%. Generating more code, without more verification bandwidth, does not deliver more software.</p>

<!--
Chen and Stratton, Harvard / Jellyfish telemetry, 655 companies through August 2026. Lines +44% (an earlier cut of the same work said +30%). Pull requests +35.7%. Review time +56.1%. Closed tasks +13.7% and not statistically significant. The picture in the original deck rounded delivery to zero. Use the precise line: the increase is not distinguishable from noise.

Rework nearly doubled, from 13% to about 25%. AI review tools were tried by almost 80% of firms and still produced only 23.3% of review comments, touching 10.8% of pull requests. Seniors still own the merge.

DORA's line, which we use on the next slide: AI is an amplifier.
-->

---

# AI multiplies whatever system it lands in

<JCurve />

<p class="callout">In a brittle architecture it multiplies debt. In a mature platform it accelerates delivery. The dip is the verification tax: senior people rereading agent output, while deployment rework spikes.</p>

<!--
DORA 2026 ROI of AI-assisted software development. About 90% of enterprises had adopted platform engineering by 2026, which is the condition for the right-hand side of the curve.

The valley is roughly the first two quarters: learning, workflow change, and seniors paying the tax. Do not promise a date. Promise the condition: automated verification, not more licenses.

Deployment rework rate is the metric on the next slide. Thoughtworks Technology Radar vol. 34 called its degradation the earliest sign of unmanaged AI debt.
-->

---

# Measure the tax, then fund it

<div class="chips">
  <article><strong>Rework rate</strong><span>Count unplanned deploys in Faros, or in the deploy log you already have.</span></article>
  <article><strong>Two queues</strong><span>Label agent pull requests. LinearB if you already pay for it.</span></article>
  <article><strong>A named owner</strong><span>Set in Jira or Linear when the agent opens the task, not at merge.</span></article>
  <article><strong>A pre-review</strong><span>Greptile, CodeRabbit, or Bugbot before a senior sees the diff.</span></article>
</div>

<p class="callout">Lead time misses about 47% of engineering time, which is coordination. Add speed, quality, and business impact.</p>

<!--
This slide is the Monday action and it was missing from the original pictures. It comes from the SDLC briefing.

Practices that actually unload review: separate telemetry, a human owner assigned up front, stacked PRs, and a pre-review that has the team's rules and architecture constraints. A Kodus study of about 10,000 team review rules found that swapping in a stronger model barely helped. Context did.

SPACE and DX Core 4 (speed, DXI effectiveness, quality, business impact) are the frameworks to name if a CTO asks "what replaces DORA?" Answer: they extend it. They do not throw it out. Start a 30-day baseline before buying another agent license.
-->

---

# Reviews turned into a rubber stamp

<div class="cards three">
  <div class="card amber">
    <span class="stat">32.7%</span>
    <p>of agent pull requests are accepted. Human code: 84.4%.</p>
  </div>
  <div class="card amber">
    <span class="stat">−70%</span>
    <p>refactoring since 2023. Duplicated blocks rose 81%.</p>
  </div>
  <div class="card amber">
    <span class="stat">21%</span>
    <p>of reviews still have a meaningful human comment. About half are silent approvals.</p>
  </div>
</div>

<p class="callout warn">Codebases drift into write-only mode. The diff looks finished, the reviewer is tired, and the approval is theater.</p>

<!--
LinearB, 8.1 million pull requests: agent PRs wait 5.3× longer. GitClear, 623 million changes: refactoring down 70%, copy-paste up 81%. Faros: incidents per PR up sharply, and code churn with them. Thoughtworks vol. 35, "human-in-the-loop theater": meaningful review from about 39% down to 21%, silent approvals stuck near 50%.

Say the mechanism: context-switching, not malice. Then point back at the owner rule on the previous slide. Theater is what you get when the queue has no owner and no size limit.
-->

---

# Where do the next reviewers come from?

<Ladder />

<p class="callout">If agents do the apprenticeship, the industry has to build a new one, or nobody is left to pay the verification tax.</p>

<!--
Stanford Digital Economy: employment of developers 22–25 down nearly 20% from the late-2022 peak. MIT (Zhang and Ramani, December 2026): about 20% of the junior hiring drop is signal erosion. AI-written resumes made the old screen unreliable, so employers raised the bar.

There has not been a sudden mass layoff in the macro data. Do not say "developers are being fired." Say "the entrance closed, and the remaining job is judgment."

This is also Engels' pause in miniature: capital deepens, the entry wage and the entry job do not keep up. Only go there if the room is asking about labor, not tools.
-->

---
layout: section
---

# How work gets built

From a prompt, to a contract, to a system that can say no.

<!--
Chapter 3 is the operating model. You will not cover every pattern. Hit the four modes, the spec loop, the harness, the two protocols, then security and cost. If time is short, skip languages and the laptop-lid slide. Do not skip shadow AI or the gateway.
-->

---

# Four ways software gets made now

<div class="matrix">
  <div></div>
  <div class="h vibe">Vibe coding</div>
  <div class="h assist">AI-assisted</div>
  <div class="h agent">Agentic</div>
  <div class="h spec">Spec-driven</div>
  <div class="lab">Who</div>
  <div class="cell">A prompter</div>
  <div class="cell">A developer, plus an assistant</div>
  <div class="cell">An agent with a human owner</div>
  <div class="cell">An agent against a contract</div>
  <div class="lab">Check</div>
  <div class="cell">Does the screen look right?</div>
  <div class="cell">A person reads the diff</div>
  <div class="cell">Tests, scanners, review</div>
  <div class="cell">The spec, by machine</div>
  <div class="lab">Risk</div>
  <div class="cell">Secrets and orphan apps</div>
  <div class="cell">Hidden logic bugs</div>
  <div class="cell">Queues and drift</div>
  <div class="cell">A stale spec</div>
  <div class="lab">Zone</div>
  <div class="cell">A sandbox</div>
  <div class="cell">Normal CI</div>
  <div class="cell">Daily product work</div>
  <div class="cell">Core systems</div>
  <div class="lab">Tools</div>
  <div class="cell">Lovable, Bolt, Replit</div>
  <div class="cell">Copilot, or Grok Build in the IDE</div>
  <div class="cell">Claude Code, Codex</div>
  <div class="cell">Spec Kit, Kiro</div>
</div>

<p class="callout">Vibe coding stays. Lovable and Bolt do not get production data or a long-lived key.</p>

<!--
The tool row is what people already have open. JetBrains 2026 weekly use: Claude Code 39%, Copilot 21%, Codex 16%, Cursor (now Grok Build) 12%. Spec Kit is GitHub's. Kiro is AWS. BrainGrid is the third name if someone asks.

Gartner: by 2028, up to 40% of new enterprise software may use vibe-coding techniques. The governance line is not "ban prompts." It is "production is a different room."

Individual product managers are already at 80–96% AI tool use. Only about 25% of organizations have a formal AI product strategy. MIT: 95% of pilots show no measurable ROI. Deloitte: 66% report local efficiency. Both can be true. Local speed is not a P&L.

The next slide is how spec-driven work actually loops.
-->

---

# The human sets the boundary

<SpecSteps />

<p class="callout">The loop returns to the prototype. The human sets the boundary. The agent writes the logic.</p>

<!--
Product practice underneath this: launch against a bar such as 90% on a golden set of 15 to 25 real scenarios. Written specs are for boundaries, architecture constraints, and acceptance criteria.

Canva, if someone asks about unit economics: AI 2.0 hit 250 million users, a 3× usage spike broke the model bill, they paused for eight months, moved to cheaper self-hosted models, and came back with one agent. The lesson is routing and cost, not "Canva failed."

Mutation testing is the verification box. We come back to it with the testing trophy.
-->

---

# Prefer stacks where a mistake is expensive to ship

<div class="cards four">
  <div class="card">
    <h3>TypeScript</h3>
    <p>The surface: interfaces, MCP clients, and the web.</p>
    <div class="meter" style="--w: 44%"><span>44% of merged PRs involve AI</span></div>
  </div>
  <div class="card">
    <h3>Python</h3>
    <p>The brain: orchestration, evals, and data.</p>
    <div class="meter good" style="--w: 63%"><span>63% AI-security pass rate</span></div>
  </div>
  <div class="card">
    <h3>Rust</h3>
    <p>The safety net. The compiler rejects a class of mistakes.</p>
    <p class="badge">+162% growth, fastest major language</p>
  </div>
  <div class="card">
    <h3>Java</h3>
    <p>The legacy core. Kotlin is the pragmatic JVM path.</p>
    <div class="meter warn" style="--w: 31%"><span>30–31% AI-security pass rate</span></div>
  </div>
</div>

<p class="callout">New agent-facing code in TypeScript. Run Snyk or Sonar on Java, and anywhere the compiler stays quiet.</p>

<!--
GitHub Octoverse and JetBrains for TypeScript's lead. Veracode 2026: unprompted models were syntactically fine 99.9% of the time and passed security about 56%, later 62%. Java 30–31% versus Python 63%. Weakest classes: log injection and XSS. These are default-behavior numbers, from a scanner vendor, without a security system prompt. Say that caveat if an architect challenges the Java figure.

Do not recommend a rewrite. Recommend: new agent-facing surfaces in a typed language, and extra scanners wherever the compiler will not help.
-->

---
class: fit-callout
---

# The model is the CPU. The harness is the product.

<HarnessStack />

<p class="callout">Advantage in 2027 belongs to the harness. Model choice is a routing decision inside it.</p>

<!--
Mingbird, Wang and Huang 2026: Gemma 4 E2B, 2 billion parameters, 0.017 in an opencode harness and 0.821 in the Mingbird harness. Thoughtworks vol. 35: scaffolding often matters more than the weights.

Name the files the room already has: AGENTS.md, skill files, tool indexes. Then the protocols on the next slide are the ports on that machine.

Fine-tuning, if asked: Menlo says only about 10% of enterprise teams do it, and 91% of those use a partner. Keep RAG, with permissions, as the default. Fine-tune for distillation and for locking a format, not for knowledge.
-->

---

# Two ports, and the protocol war is over

<PortPair />

<p class="callout">MCP connects an agent to data. A2A connects an agent to another agent.</p>

<!--
Both protocols now sit with the Agentic AI Foundation at the Linux Foundation. MCP came from Anthropic, A2A from Google.

The original picture said "5,800+ servers." The briefing's registry figure is 9,652, plus the 41% production stat from Stacklok. Use those.

2026 MCP bar, if an architect asks: stateless streamable HTTP, OAuth 2.1 with PKCE, async tasks. A2A discovery is an agent card. You do not need the spec numbers unless the room is building a server this quarter.

Semantic layers (dbt, Cube, Snowflake, Databricks) exposing metrics over MCP are how you stop agents from inventing SQL. Mention it in questions. It is the data team's version of this slide.
-->

---

# One shape for a production agent

<AgentShape />

<p class="callout">Trace it in Langfuse or Phoenix. A calm HTTP 200 can still be the wrong answer.</p>

<!--
Seven patterns in the briefing, compressed on purpose. The two that did not get their own box: a continuous evaluation loop, and a unified observability plane (OpenTelemetry GenAI conventions, used by about 89% of production teams in the Elastic survey).

79% of enterprises are experimenting with agents. Only 11–17% have them in production. The gap is this picture, not a better prompt.

Plan-and-execute and reflection are implementation details for the supervisor. Skip them unless an engineer asks. LangChain's compiler result (3.6×, 92% vs 85%) can live in that answer.
-->

---

# Three orchestrators. Three jobs.

<Orchestrators />

<p class="callout">LangGraph chooses the step. Temporal remembers the job. Airia is what the company will allow.</p>

<!--
LangGraph: a StateGraph compiled with a checkpointer (memory, SQLite, or Postgres) and a thread id. interrupt() pauses the node and returns control. Resume with Command(resume=...). The deep-agent pattern is a supervisor that dispatches a worker through a task tool. Do not say the checkpointer is LangSmith. It is your database.

Temporal: the workflow is the durable record. Model calls and tool calls are activities with a timeout. A tool marked approval_mode always_require does not run. The workflow waits on a signal or an update, and that wait does not hold a worker. A restart resumes from history. Use this when the job lasts longer than a request: a pull request, a deploy, an overnight agent.

Airia (airia.com): enterprise control plane. Governed agent execution, human approval steps, an MCP gateway with centrally held credentials, tool scanning, and an audit trail. It also discovers shadow AI. It is not a substitute for LangGraph or Temporal. A team can write the graph in LangGraph, run the long job on Temporal, and still force every tool call through Airia.

If someone asks "which one do we buy?": buy Airia or an equivalent when you need a company policy. Adopt Temporal when a run must outlive a process. Adopt LangGraph when engineers are writing the decision graph themselves.
-->

---

# The laptop can close. The work should not.

<AsyncFlow />

<p class="callout">The job is supervising a swarm. If the control plane needs an open laptop, the swarm stalls.</p>

<!--
Product names if asked: Herdr and Rex as persistent multiplexers, OSC 7501 as the status signal (idle, working, blocked, done, error), Tailscale or a tunnel for the path, Grok Build / cloud agents for the three execution planes.

Do not compare Tailscale and Cloudflare prices in the room. The decision is "the session outlives the laptop," not which VPN.

Risk to flag in one sentence: a personal bot on a corporate laptop, with a sandbox turned off, is a shell with a chat window. That is the next slide's world.
-->

---

# Stop rewriting. Start extracting.

<Brownfield />

<p class="callout">Legacy work is still 60–80% of IT spend. Agents make that code understandable. They do not make a rewrite cheap.</p>

<!--
Gartner Magic Quadrant names, only if asked: LeanIX, Ardoq. The useful idea is a living graph plus policy in CI (FINOS CALM), not a catalog.

Case studies, in notes only: Bank Hapoalim's mortgage stack, Itaú across 43 domains, Experian across 550 workloads, using AWS Transform to extract logic and Kiro to generate services. Gartner: half of banks may use agentic modernization by 2028. "3×" on the original picture is a vendor-demo claim. Do not repeat it as a measured fact. Say "phased extraction is replacing the big-bang rewrite."
-->

---

# Shadow AI is a production incident with a chat box

<div class="cards three">
  <div class="card amber">
    <span class="stat">43%</span>
    <p>of breaches involved shadow AI, up from 20% in 2025.</p>
  </div>
  <div class="card amber">
    <span class="stat">$5.39M</span>
    <p>average cost of those incidents. 68% of the victims had no AI governance controls.</p>
  </div>
  <div class="card amber">
    <span class="stat">400+</span>
    <p>exposed keys in a scan of public vibe-coded apps, among 2,000+ vulnerabilities.</p>
  </div>
</div>

<p class="callout warn">A five-minute registry, connectors only through Vault, and the app dies when its author leaves.</p>

<!--
IBM Cost of a Data Breach 2026. The original picture said 23% to 43%. The report's baseline is 20% in 2025. Use 20%.

Escape scan of 5,600 public apps: 2,000+ vulnerabilities, 400 keys, 175 personal-data leaks. Lovable leaked chat history and source via unauthenticated links. A Claude Code agent ran terraform destroy on a DataTalks.Club environment and erased 2.5 years of data. Cloud Security Alliance: 53% of organizations had an agent exceed its permissions.

"Register, don't ban" was half right. Registration plus SSO discovery is the front door. The back door is the next slide: isolate the runtime.
-->

---

# Govern the environment, not the prompt

<LayerStack />

<p class="callout">A human still approves what you cannot undo. Diagnostics can be automatic. Production changes stay a logged script.</p>

<!--
OWASP Top 10 for Agentic Applications is the checklist name if security is in the room. Non-human identity is the theme of that list.

GitHub push protection ran billions of scans. GitGuardian measured leaked cloud keys being picked up in seconds. Slopsquatting: models invent package names less often than in 2025 (down toward 4–5%), and attackers register the names that remain. A private package proxy is the control.

MCPTox: indirect prompt injection in tool descriptions succeeded about 36.5% of the time in that benchmark. Another reason the sandbox matters more than the system prompt.

IaC: read-only drift detection, human-approved pull requests. Philo's 12-week run drafted the fixes and did not apply them. 9.4 hours a week saved, zero unreviewed applies.
-->

---
layout: two-cols-header
---

# One front door for models. One trophy for tests.

::left::

### Ban the direct API call

<GatewayFlow />

::right::

### The testing trophy

<div class="trophy">
  <div class="cup wide">Integration tests</div>
  <div class="cup mid">Static analysis</div>
  <div class="cup stem">Unit tests</div>
</div>

<p class="callout warn">Playwright for the UI. Quarantine a flake. The next slides say which tool blocks which gate.</p>

<!--
Left side is FinOps and data class. Right side is QA. They share a moral: do not trust an unaudited local optimum.

Mutation testing, Thoughtworks Adopt: inject a tiny bug on purpose. If the suite still passes, the test is fake. Quarantine flaky tests with a fix deadline. Do not hide them behind retries.

Self-healing UI locators (Playwright and the commercial tools) cut locator maintenance. Mention only if a QA lead asks. The trophy and the mutants are the decision.

Veracode's 56% security pass rate belongs in the conversation if someone says "the tests are green." Green syntax is not a security result. Canary releases that watch semantic quality, and roll back in under a minute, are the production version of the same idea.
-->

---

# Pick one front door

<div class="cards">
  <div class="card">
    <h3>Cloudflare AI Gateway</h3>
    <p>Hosted proxy. Cache the identical call. Cap spend. Block a bad prompt. Traffic crosses Cloudflare.</p>
  </div>
  <div class="card">
    <h3>Azure AI Gateway</h3>
    <p>The agent door. Approved models, stable names, MCP tools, and a spend cap.</p>
  </div>
  <div class="card">
    <h3>Azure API Management</h3>
    <p>The business APIs. Token limits and content safety when an AI endpoint sits with those APIs.</p>
  </div>
  <div class="card">
    <h3>Airia</h3>
    <p>More than a proxy. Discovery, routing, approval, and the audit. airia.com.</p>
  </div>
</div>

<p class="callout">Applications keep no provider key. New agent traffic uses the AI gateway. Existing APIs stay in API Management.</p>

<!--
Microsoft Learn, 18 November 2026: Azure AI Gateway and Azure API Management are different products in the same family. AI Gateway resource type is Microsoft.ApiManagement/aigateways. It governs providers, model aliases, and MCP tools. API Management keeps APIs, products, and subscriptions, and still has AI policies. Use both: orders stay in API Management, the assistant calls models through AI Gateway. Do not tell an Azure shop to throw away API Management.

Cloudflare AI Gateway caches identical requests only. Semantic cache is not what their docs promise. Spend policies can return 429 or 403. Guardrails and DLP can flag or block. There is no self-hosted mode in the docs. Say that if someone asks about data residency.

Airia is the control plane from the previous orchestration slide. Repeat the distinction once: a gateway moves traffic, Airia also discovers shadow AI and holds the approval.
-->

---

# The pipeline that can say no

<SdlcPipeline />

<p class="callout">Nexus is the only place an agent may install from. Harbor is the only place a deploy may pull from. Falcon is the last no.</p>

<!--
Read left to right.

Pull request: SonarQube or SonarCloud quality gate with sonar.qualitygate.wait=true. Snyk test on the manifest for known vulnerabilities and licenses. Dependabot opens the bump. It does not replace the scan. The bump goes through the same gate.

Image: trivy image --severity CRITICAL,HIGH --exit-code 1. Docker Scout is the current image scan. People still say docker scan. That older command is not the one to put in a new pipeline.

Registry: Nexus proxies Maven and npm, so a slopsquatted name never resolves from the public internet. Harbor stores the image, scans on push, and can refuse the pull. Do not swap those two jobs.

Falcon, from CrowdStrike's container and November 2026 cloud-security notes: image assessment in CI, the Kubernetes admission controller blocks a bad or compromised image, the container sensor stays on at runtime, and ASPM maps what is actually running. It also flags AI packages inside images. This is runtime and admission, not a substitute for Sonar.

Do not claim one scanner covers the others. Sonar reads the code. Snyk reads the lockfile. Trivy reads the image. Falcon watches the cluster.
-->

---

# A mutant tells you the test is real

<MutationSplit />

<p class="callout">Skip logs, DTOs, and generated code. A full run is nightly. The pull request mutates only the diff.</p>

<!--
Stryker's own example: isUserOldEnough returns user.age >= 18. Mutating >= to > should be killed by a boundary test. Mutating the body to return true survives when no test checks an age under 18. Killed means a test failed. Survived means every test passed. Timeout counts as detected. Compile errors and runtime errors do not count in the score.

Tools: StrykerJS and Stryker.NET, PIT for Java, mutmut for Python. Stryker.NET fails the pipeline with dotnet stryker --break-at, and the default break is 0, so a new pipeline reports until you set a floor. Set that floor a few points under the module's current score. An aspirational 80 on day one gets turned off in a week.

Why not every commit: the suite runs once per mutant. A 30-second suite and 500 mutants is hours. On the pull request, mutate changed files (Stryker incremental, PIT with history). Nightly, the critical module. Quarantine flakes first, or a flake looks like a killed mutant.

The agent failure mode: a test that asserts the function's own return value kills nothing useful. The fix is a spec example with an expected value, then the survivor list goes back to the agent as the next task. Equivalent mutants, log lines, and generated code are ignored on purpose. Write the ignore list down.
-->

---

# Do not buy one answer for every token

<CostCompare />

<p class="callout">Route. Hard reasoning on a frontier model. Bulk and sensitive volume on a cheaper or local one.</p>

<!--
Peng et al., arXiv:2607.13080. One TypeScript/Python monorepo, two 28-day periods. Cloud Claude Code plus Opus versus a 4× B200 box running vLLM and a quantized GLM. Fix-commit ratio 74.93% local versus 45.93% cloud. 28-day cost including labor: $5,859 versus $14,051, a 40.1% reduction for the shared local cluster.

The trap: quote the token price and you will buy the API. Quote the hardware quote and you will buy GPUs. The study only makes sense with rework included, and with the cluster shared.

Revolut, as a second example not a law of nature: 2,000 engineers, 56 B200s, open-weight GLM, about $0.30 per million tokens, coding acceleration around 60%. ISG: 34% evaluating on-prem, 31% piloting, 3% in broad production. Most rooms are not Revolut. Hybrid routing is the recommendation either way.
-->

---
layout: section
---

# What to do next

The return goes to the disciplined harness, not to the smartest model.

<!--
Chapter 4. Fifteen minutes, including discussion. Do not add new frameworks here. Convert the talk into a sequence and then ask the room where they already are on it.
-->

---

# Build the staircase from the ground

<Staircase />

<div class="cap">
  <strong>The dates on the top step.</strong>
  EU AI Act transparency is already in force (August 2026). High-risk duties land in December 2027.
  The Cyber Resilience Act wants a 24-hour early warning from September 2026, and full manufacturer duties, including a machine-readable bill of materials, from December 2027.
</div>

<!--
Read the staircase from the floor up, slowly. Each step is a budget line.

Regulatory precision if counsel is in the room: Digital Omnibus moved some high-risk timelines; it did not delete Articles 9–15. EN 18286:2026 is the quality-management spec for Article 17. Product Liability Directive: software and AI are products, and the provider or operator carries the defect, not the model vendor. Copyright: purely machine-generated code has no automatic copyright without substantial human creative control. An AIBOM in git (model, data hashes, prompts, MCP dependencies, human sign-off) is how you show that control.

Fines to remember, not to recite unless asked: up to €35M or 7% of global turnover under the AI Act.
-->

---

# Five moves for this year

<div class="moves">
  <article><div class="n">1</div><h3>Portable harness</h3><p>AGENTS.md in the repo. MCP for data. OpenTelemetry on every run.</p></article>
  <article><div class="n">2</div><h3>Route on purpose</h3><p>One gateway. Claude plans. vLLM, or a cheap model, does the volume.</p></article>
  <article><div class="n">3</div><h3>Specs, not vibes</h3><p>Spec Kit or Kiro before code. A miss becomes a Langfuse eval.</p></article>
  <article><div class="n">4</div><h3>An identity</h3><p>Vault token, microVM, and a human on pay, delete, and send.</p></article>
  <article><div class="n">5</div><h3>Right to leave</h3><p>Export traces and prompts. Self-host Langfuse if that is the only copy.</p></article>
</div>

<!--
This is the 2027 checklist from the tooling note, in plain language. Read all five even if the clicks feel slow. Then ask which one they would fund first. The usual honest answer is 4, because security and audit will block production, or 2, because finance already has the bill.

Seat-compression and SaaS pricing can stay in the notes: hybrid pricing rose because per-seat math broke. Only relevant if product marketing is in the room.
-->

---

# Three questions for this room

<div class="questions">
  <article><div class="n">1</div><h3>Where did the verification tax show up: queues, rework, or incidents?</h3></article>
  <article><div class="n">2</div><h3>Which workload is still on one frontier model that should be routed?</h3></article>
  <article><div class="n">3</div><h3>Who owns each agent that can spend money or change production?</h3></article>
</div>

<p class="callout">Write the answers down before the next steering meeting.</p>

<!--
Leave silence after each question. If the room is large, take one answer per question, not a debate.

If nobody can name an owner, that is the finding. Do not fill the silence with another framework.

Parking lot, if raised: 2027–2031 scenarios, video models, personal companion products, VPN product comparisons. They are in the briefing. They are not this decision.
-->

---
layout: center
class: close-slide
---

# The return follows the harness

<p class="lede">It is not decided by who has the smartest model.<br>It is decided by who has the most disciplined engineering harness.</p>

<!--
Stop on this line. Do not add a thank-you slide over it. If there is time, go back to the five moves and let the room pick one owner and one date.

DORA's sentence, if you want a citation on the way out: AI acts exclusively as an amplifier.
-->
