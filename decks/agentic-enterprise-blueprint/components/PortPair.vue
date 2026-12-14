<template>
  <div class="pair">
    <article>
      <svg viewBox="0 0 80 90" aria-hidden="true">
        <line x1="40" y1="12" x2="40" y2="78" stroke="#1d4e89" stroke-width="3" />
        <polyline points="28,28 40,12 52,28" fill="none" stroke="#1d4e89" stroke-width="3" />
        <polyline points="28,62 40,78 52,62" fill="none" stroke="#1d4e89" stroke-width="3" />
      </svg>
      <div>
        <h3>MCP · down to tools and data</h3>
        <p>9,652 registry servers. 41% of software firms use it in production.</p>
        <p>Serve dbt or Cube metrics. Do not hand the agent a raw SQL account.</p>
      </div>
    </article>
    <article>
      <svg viewBox="0 0 110 70" aria-hidden="true">
        <line x1="12" y1="35" x2="98" y2="35" stroke="#1d4e89" stroke-width="3" />
        <polyline points="22,22 8,35 22,48" fill="none" stroke="#1d4e89" stroke-width="3" />
        <polyline points="88,22 102,35 88,48" fill="none" stroke="#1d4e89" stroke-width="3" />
      </svg>
      <div>
        <h3>A2A · across to another agent</h3>
        <p>Google’s protocol. Azure AI Foundry, Bedrock AgentCore, Agentforce.</p>
        <p>Publish an agent card. Authenticate both sides.</p>
      </div>
    </article>
  </div>
</template>

<style scoped>
.pair {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.8rem;
}
article {
  display: grid;
  grid-template-columns: 5.5rem 1fr;
  gap: 0.4rem;
  align-items: center;
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-radius: 0.55rem;
  padding: 0.7rem 0.8rem;
}
svg { width: 100%; height: 5.5rem; }
h3 { margin: 0 0 0.25rem; font-size: 1.12rem; }
p { margin: 0.15rem 0; font-size: 1.02rem; line-height: 1.3; color: #3d4c63; }
</style>
