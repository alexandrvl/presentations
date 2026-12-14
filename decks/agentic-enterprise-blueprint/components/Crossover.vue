<template>
  <figure>
    <svg viewBox="0 0 760 160" aria-hidden="true">
      <path d="M20 30 C 180 40, 320 70, 380 88 C 460 112, 560 130, 740 138 L 740 150 L 20 150 Z" fill="#1a2332" opacity="0.9" />
      <path d="M20 138 C 160 128, 300 100, 380 82 C 480 58, 600 36, 740 28 L 740 150 L 20 150 Z" fill="#1d4e89" opacity="0.85" />
      <line x1="400" y1="18" x2="400" y2="150" stroke="#9a3412" stroke-width="2" stroke-dasharray="4 4" />
    </svg>
    <div class="axis">
      <span>Human chat</span>
      <span class="mark">6 Feb 2026</span>
      <span>Agent loops</span>
    </div>
  </figure>
</template>

<style scoped>
figure { margin: 0; }
svg { width: 100%; height: 8rem; display: block; }
.axis {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  font-weight: 700;
  font-size: 1rem;
}
.axis span:first-child { color: #1a2332; }
.mark { text-align: center; color: #9a3412; }
.axis span:last-child { text-align: right; color: #1d4e89; }
</style>
