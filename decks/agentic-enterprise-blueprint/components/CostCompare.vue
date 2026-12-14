<template>
  <div class="row">
    <article>
      <h3>Claude on the API, with cache</h3>
      <p class="num">$0.57</p>
      <p>per million tokens after a 99.3% prefix-cache hit. Below the cluster’s $2.83 infrastructure cost.</p>
    </article>
    <article class="amber">
      <h3>vLLM and GLM, with rework</h3>
      <p class="num">−40%</p>
      <p>total cost over 28 days, once repair time is counted. Local fixes were 75% of commits, versus 46%.</p>
    </article>
  </div>
</template>

<style scoped>
.row { display: grid; grid-template-columns: 1fr 1fr; gap: 0.8rem; }
article {
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-radius: 0.55rem;
  padding: 0.75rem 0.9rem 0.85rem;
}
h3 { margin: 0; font-size: 1.12rem; }
.num {
  margin: 0.25rem 0 0.2rem;
  font-family: "Source Serif 4", Georgia, serif;
  font-size: 2.6rem;
  line-height: 1;
  font-weight: 700;
  color: #1d4e89;
}
.amber .num { color: #9a3412; }
article > p:last-child { margin: 0; font-size: 1.05rem; line-height: 1.35; color: #3d4c63; }
</style>
