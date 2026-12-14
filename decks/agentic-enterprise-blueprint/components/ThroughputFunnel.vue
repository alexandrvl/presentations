<template>
  <div class="funnel" aria-label="Code volume narrows at review, and delivered work stays flat">
    <div class="band gen">
      <span class="name">Generation</span>
      <span class="detail">+44% lines of code · +35.7% pull requests</span>
    </div>
    <div class="band review">
      <span class="name">Review</span>
      <span class="detail">+56.1% review time · rework from 13% to about 25%</span>
    </div>
    <div class="band out">
      <span class="name">Delivery</span>
      <span class="detail">+13.7% closed tasks, not statistically significant</span>
    </div>
  </div>
</template>

<style scoped>
.funnel {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.45rem;
  margin: 0.4rem 0 0.2rem;
}

.band {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 4.1rem;
  border-radius: 0.45rem;
  text-align: center;
  padding: 0.35rem 0.8rem;
}

.gen {
  width: 100%;
  background: #1d4e89;
  color: #f7f5f0;
}

.review {
  width: 68%;
  background: #b45309;
  color: #fffaf3;
}

.out {
  width: 42%;
  background: #3d4c63;
  color: #f7f5f0;
}

.name {
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  font-size: 0.78rem;
}

.detail {
  font-size: 1.02rem;
  line-height: 1.25;
  margin-top: 0.1rem;
}
</style>
