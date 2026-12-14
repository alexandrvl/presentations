<template>
  <div class="row">
    <ol>
      <li><strong>Sandbox</strong><span>E2B, Modal, Daytona, or a microVM</span></li>
      <li><strong>Context</strong><span>AGENTS.md, SKILL.md, a hard token cap</span></li>
      <li class="cpu">The model · just the CPU</li>
      <li><strong>Ports</strong><span>MCP for data. A2A for other agents.</span></li>
      <li><strong>Trace</strong><span>OpenTelemetry GenAI on every run</span></li>
    </ol>
    <div class="call">
      <span class="stat">48×</span>
      <p>Same small model. Same tasks. Score from 0.017 to 0.821. Only the scaffold changed.</p>
    </div>
  </div>
</template>

<style scoped>
.row {
  display: grid;
  grid-template-columns: 1.3fr 0.9fr;
  gap: 0.8rem;
  align-items: stretch;
  margin-bottom: 0.15rem;
}
ol {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.22rem;
}
li {
  background: #e7f0f8;
  color: #1a2332;
  border-radius: 0.4rem;
  padding: 0.22rem 0.65rem;
}
li strong { display: block; font-size: 1.05rem; }
li span { display: block; font-size: 0.95rem; font-weight: 600; color: #3d4c63; }
.cpu span, .cpu strong { color: inherit; }
.cpu {
  background: #1d4e89;
  color: #f7f5f0;
  text-align: center;
  font-size: 1.15rem;
  font-weight: 700;
  padding-top: 0.55rem;
  padding-bottom: 0.55rem;
}
.call {
  background: #fbf1e4;
  border-radius: 0.55rem;
  padding: 0.9rem 1rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.stat {
  font-family: "Source Serif 4", Georgia, serif;
  font-size: 3.2rem;
  line-height: 1;
  color: #9a3412;
  font-weight: 700;
}
p {
  margin: 0.4rem 0 0;
  font-size: 1.08rem;
  line-height: 1.35;
}
</style>
