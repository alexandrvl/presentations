<template>
  <div class="row">
    <div class="rails" aria-hidden="true">
      <div class="rung solid"><span>Architecture</span></div>
      <div class="rung solid"><span>Code review</span></div>
      <div class="rung solid"><span>Judgment</span></div>
      <div class="rung broken"><span>Basic code</span></div>
      <div class="rung broken"><span>Simple fixes</span></div>
    </div>
    <div class="notes">
      <p><strong>The rungs that went.</strong> Hiring of developers aged 22–25 is down nearly 20%. About 2% of ads still say “junior.”</p>
      <p><strong>The role that is left.</strong> Write tests, run evals, verify the diff. That is the new apprenticeship.</p>
    </div>
  </div>
</template>

<style scoped>
.row {
  display: grid;
  grid-template-columns: 16rem 1fr;
  gap: 1rem;
  align-items: center;
}
.rails { display: flex; flex-direction: column; gap: 0.4rem; }
.rung {
  height: 2.15rem;
  border-radius: 0.3rem;
  display: flex;
  align-items: center;
  padding: 0 0.7rem;
  font-weight: 700;
  font-size: 0.98rem;
}
.solid { background: #1d4e89; color: #f7f5f0; }
.broken {
  background: repeating-linear-gradient(-45deg, #fbf1e4, #fbf1e4 6px, #f3d7b5 6px, #f3d7b5 12px);
  color: #9a3412;
  border: 1px dashed #b45309;
}
.notes p {
  margin: 0 0 0.7rem;
  font-size: 1.12rem;
  line-height: 1.35;
}
.notes p:last-child { margin-bottom: 0; }
</style>
