<template>
  <div class="stack">
    <article class="top">
      <h3>Identity</h3>
      <p>A token of 5–30 minutes, from Vault, not a shared service account. It dies with the task. GitHub push protection is the backstop.</p>
    </article>
    <article class="base">
      <h3>Sandbox</h3>
      <p>A microVM, off the host network. Snyk or Sonar on the path in. Packages only from your own registry.</p>
    </article>
  </div>
</template>

<style scoped>
.stack { display: flex; flex-direction: column; gap: 0.45rem; margin-top: 0.2rem; }
article {
  border-radius: 0.55rem;
  padding: 0.75rem 1rem;
}
.top {
  width: 86%;
  margin-left: 7%;
  background: #1d4e89;
  color: #f7f5f0;
}
.base {
  background: #1a2332;
  color: #f7f5f0;
}
h3 { margin: 0 0 0.2rem; font-size: 1.2rem; }
p { margin: 0; font-size: 1.08rem; line-height: 1.35; }
</style>
