<template>
  <div class="row">
    <article>
      <div class="frozen" aria-hidden="true">
        <span>Year 1</span><span>Year 2</span><span>Year 3</span><span>Year 4</span><span>Year 5</span>
      </div>
      <h3>The plan that died</h3>
      <p>A static roadmap cannot track how fast models change. 41% of architecture leaders say the function is not ready.</p>
    </article>
    <article>
      <div class="live" aria-hidden="true">
        <div class="core">Core</div>
        <div class="chip">LeanIX map</div>
        <div class="chip">Lock tests</div>
        <div class="chip">Transform + Kiro</div>
      </div>
      <h3>Options, on a brownfield</h3>
      <p>LeanIX or Ardoq holds the map. AWS Transform extracts the rules. Kiro drafts the service. FINOS CALM checks the design in CI.</p>
    </article>
  </div>
</template>

<style scoped>
.row { display: grid; grid-template-columns: 1fr 1fr; gap: 0.8rem; }
article {
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-radius: 0.55rem;
  padding: 0.7rem 0.8rem 0.8rem;
}
.frozen, .live { display: flex; gap: 0.3rem; margin-bottom: 0.55rem; min-height: 3.2rem; align-items: center; }
.frozen span {
  flex: 1;
  text-align: center;
  background: #e6e1d6;
  color: #3d4c63;
  border-radius: 0.25rem;
  font-size: 0.78rem;
  font-weight: 700;
  padding: 0.55rem 0.1rem;
}
.core {
  width: 4.2rem;
  height: 3.2rem;
  border-radius: 0.4rem;
  background: #1a2332;
  color: #f7f5f0;
  display: grid;
  place-items: center;
  font-weight: 700;
  font-size: 0.85rem;
}
.chip {
  background: #1d4e89;
  color: #f7f5f0;
  border-radius: 0.35rem;
  padding: 0.4rem 0.45rem;
  font-size: 0.78rem;
  font-weight: 700;
  line-height: 1.2;
}
h3 { margin: 0 0 0.25rem; font-size: 1.15rem; }
p { margin: 0; font-size: 1.02rem; line-height: 1.35; color: #3d4c63; }
</style>
