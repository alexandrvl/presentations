<template>
  <figure>
    <svg viewBox="0 0 760 170" aria-hidden="true">
      <path
        d="M20 140 C 120 140, 180 130, 280 70 C 340 36, 390 28, 430 34 C 490 44, 530 90, 590 108 C 660 128, 700 112, 740 100"
        fill="none"
        stroke="#1d4e89"
        stroke-width="4"
        stroke-linecap="round"
      />
      <circle cx="410" cy="32" r="7" fill="#b45309" />
      <line x1="410" y1="40" x2="410" y2="78" stroke="#b45309" stroke-width="2" />
    </svg>
    <div class="axis">
      <span>Installation</span>
      <span class="here">You are here</span>
      <span>Deployment</span>
    </div>
  </figure>
</template>

<style scoped>
figure { margin: 0; }
svg { width: 100%; height: 8.5rem; display: block; }
.axis {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  font-weight: 700;
  font-size: 1rem;
}
.here { text-align: center; color: #9a3412; }
.axis span:last-child { text-align: right; color: #1d4e89; }
</style>
