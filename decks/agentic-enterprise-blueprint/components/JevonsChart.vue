<template>
  <figure>
    <svg viewBox="0 0 760 160" aria-hidden="true">
      <line x1="40" y1="16" x2="40" y2="140" stroke="#1a2332" stroke-width="2" />
      <line x1="40" y1="140" x2="730" y2="140" stroke="#1a2332" stroke-width="2" />
      <path d="M50 28 C 200 40, 360 90, 700 128" fill="none" stroke="#1d4e89" stroke-width="4" stroke-linecap="round" />
      <path d="M50 128 C 220 120, 380 70, 700 24" fill="none" stroke="#b45309" stroke-width="4" stroke-linecap="round" />
    </svg>
    <div class="axis">
      <span class="price">Token price, down 84%</span>
      <span class="spend">Enterprise spend, up 5.4×</span>
    </div>
  </figure>
</template>

<style scoped>
figure { margin: 0; }
svg { width: 100%; height: 8.2rem; display: block; }
.axis {
  display: flex;
  justify-content: space-between;
  font-weight: 700;
  font-size: 1.05rem;
}
.price { color: #1d4e89; }
.spend { color: #9a3412; }
</style>
