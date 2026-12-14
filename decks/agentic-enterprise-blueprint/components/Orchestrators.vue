<template>
  <div class="row">
    <article>
      <h3>LangGraph</h3>
      <p class="job">Decides the next step</p>
      <p>A supervisor calls a worker. <code>interrupt()</code> stops before a delete, a payment, or a send. A checkpointer keeps the thread.</p>
    </article>
    <article>
      <h3>Temporal</h3>
      <p class="job">Keeps the run alive</p>
      <p>The model call is an activity. The wait for a person is a workflow signal. It costs nothing if the worker dies, and it survives a restart.</p>
    </article>
    <article>
      <h3>Airia</h3>
      <p class="job">Decides what is allowed</p>
      <p>Policies, an MCP gateway, a human approval, and an audit trail. This is the company control plane, not a library in the repo.</p>
    </article>
  </div>
</template>

<style scoped>
.row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 0.7rem;
}
article {
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-top: 6px solid #1d4e89;
  border-radius: 0.5rem;
  padding: 0.75rem 0.8rem 0.85rem;
  min-height: 11rem;
}
article:last-child { border-top-color: #9a3412; }
h3 { margin: 0; font-size: 1.35rem; }
.job {
  margin: 0.2rem 0 0.45rem;
  color: #1d4e89;
  font-weight: 700;
  font-size: 1.02rem;
}
article:last-child .job { color: #9a3412; }
p { margin: 0; font-size: 1.02rem; line-height: 1.35; color: #3d4c63; }
code {
  font-family: "IBM Plex Mono", ui-monospace, monospace;
  font-size: 0.92rem;
  color: #1a2332;
  background: #e7f0f8;
  padding: 0.05rem 0.28rem;
  border-radius: 0.2rem;
}
</style>
