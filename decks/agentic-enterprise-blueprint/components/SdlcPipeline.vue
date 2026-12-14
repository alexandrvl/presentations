<template>
  <div class="pipe">
    <section>
      <h3>Pull request</h3>
      <p><strong>Sonar</strong> quality gate</p>
      <p><strong>Snyk</strong> on the lockfile</p>
      <p><strong>Dependabot</strong> opens the fix</p>
    </section>
    <div class="arrow" aria-hidden="true" />
    <section>
      <h3>Image</h3>
      <p><strong>Trivy</strong> blocks critical and high</p>
      <p><strong>Docker Scout</strong> scans the image</p>
    </section>
    <div class="arrow" aria-hidden="true" />
    <section>
      <h3>Registry</h3>
      <p><strong>Nexus</strong> proxies libraries</p>
      <p><strong>Harbor</strong> stores the image</p>
    </section>
    <div class="arrow" aria-hidden="true" />
    <section class="falcon">
      <svg viewBox="0 0 64 72" aria-hidden="true">
        <path d="M32 4 L56 16 V36 C56 52 32 68 32 68 C32 68 8 52 8 36 V16 Z" fill="#163e6e" stroke="#f7f5f0" stroke-width="3" />
        <path d="M18 42 L32 24 L46 42" fill="none" stroke="#f7f5f0" stroke-width="3" stroke-linejoin="round" />
        <path d="M22 50 L32 38 L42 50" fill="none" stroke="#f7f5f0" stroke-width="3" stroke-linejoin="round" />
      </svg>
      <div>
        <h3>Falcon</h3>
        <p>Admission controller blocks the image.</p>
        <p>The sensor watches the container.</p>
      </div>
    </section>
  </div>
</template>

<style scoped>
.pipe {
  display: grid;
  grid-template-columns: 1.15fr 0.35rem 1fr 0.35rem 1fr 0.35rem 1.25fr;
  gap: 0.35rem;
  align-items: stretch;
}
section {
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-radius: 0.5rem;
  padding: 0.7rem 0.7rem 0.8rem;
}
h3 {
  margin: 0 0 0.4rem;
  font-size: 1.12rem;
  color: #1d4e89;
}
p { margin: 0.18rem 0; font-size: 0.98rem; line-height: 1.3; }
.arrow {
  align-self: center;
  width: 0;
  height: 0;
  border-top: 7px solid transparent;
  border-bottom: 7px solid transparent;
  border-left: 8px solid #1d4e89;
}
.falcon {
  background: #1a2332;
  border-color: #1a2332;
  color: #f7f5f0;
  display: grid;
  grid-template-columns: 3.2rem 1fr;
  gap: 0.45rem;
  align-items: center;
}
.falcon h3 { color: #f7f5f0; margin: 0 0 0.25rem; }
.falcon p { font-size: 0.95rem; }
svg { width: 100%; height: 4.2rem; }
</style>
