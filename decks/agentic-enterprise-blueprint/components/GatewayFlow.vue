<template>
  <div class="flow">
    <div class="node">Applications <span>no model API keys in the repo</span></div>
    <div class="arrow" aria-hidden="true" />
    <div class="node gate">Gateway <span>OpenRouter, or a proxy you run</span></div>
    <div class="fork">
      <div class="node">
        <strong>Hard reasoning</strong>
        <span>Claude, or another frontier model</span>
      </div>
      <div class="node">
        <strong>Bulk and sensitive</strong>
        <span>vLLM, or a cheap API model</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.flow { display: flex; flex-direction: column; align-items: center; gap: 0.3rem; }
.node {
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-radius: 0.4rem;
  padding: 0.4rem 0.7rem;
  text-align: center;
  font-weight: 700;
  width: 100%;
}
.gate { background: #1d4e89; color: #f7f5f0; border-color: #1d4e89; }
.node > span { display: block; font-weight: 600; font-size: 0.85rem; color: #3d4c63; }
.gate span { color: #d6e4f2; }
.arrow {
  width: 0;
  height: 0;
  border-left: 7px solid transparent;
  border-right: 7px solid transparent;
  border-top: 8px solid #1d4e89;
}
.fork { display: grid; grid-template-columns: 1fr 1fr; gap: 0.4rem; width: 100%; }
.fork .node { font-weight: 500; }
strong { display: block; font-size: 0.95rem; }
span { display: block; color: #3d4c63; font-size: 0.9rem; font-weight: 600; }
</style>
