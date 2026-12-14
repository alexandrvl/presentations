<template>
  <figure class="jcurve">
    <svg viewBox="0 0 760 200" class="curve" role="img" aria-label="Productivity dips, then rises above the starting baseline">
      <line x1="36" y1="16" x2="36" y2="168" stroke="#1a2332" stroke-width="2" />
      <line x1="36" y1="168" x2="740" y2="168" stroke="#1a2332" stroke-width="2" />
      <line x1="36" y1="78" x2="740" y2="78" stroke="#8a93a3" stroke-width="1.5" stroke-dasharray="6 6" />
      <path
        d="M36 78 C 130 78, 170 84, 240 120 C 310 158, 380 164, 460 122 C 550 72, 630 28, 730 16"
        fill="none"
        stroke="#1d4e89"
        stroke-width="4"
        stroke-linecap="round"
      />
      <circle cx="348" cy="156" r="6" fill="#b45309" />
    </svg>
    <div class="axis">
      <span>Start</span>
      <span class="tax">Verification tax</span>
      <span class="mature">Platform maturity</span>
    </div>
  </figure>
</template>

<style scoped>
.jcurve {
  margin: 0.2rem 0 0;
}

.curve {
  width: 100%;
  height: 11.5rem;
  display: block;
}

.axis {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  font-size: 0.95rem;
  font-weight: 700;
  margin-top: 0.15rem;
}

.axis span:nth-child(2) {
  text-align: center;
  color: #9a3412;
}

.axis span:nth-child(3) {
  text-align: right;
  color: #1d4e89;
}
</style>
