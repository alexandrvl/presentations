<template>
  <div class="split">
    <figure>
      <svg viewBox="0 0 280 150" aria-hidden="true">
        <circle cx="140" cy="75" r="34" fill="#1a2332" />
        <circle cx="140" cy="75" r="52" fill="none" stroke="#b45309" stroke-width="3" stroke-dasharray="5 4" />
      </svg>
      <figcaption>
        <strong>Raw compute</strong>
        <span>One model. High spend. Nothing else to connect.</span>
      </figcaption>
    </figure>
    <figure>
      <svg viewBox="0 0 280 150" aria-hidden="true">
        <g stroke="#1d4e89" stroke-width="2" fill="none">
          <line x1="140" y1="75" x2="70" y2="38" />
          <line x1="140" y1="75" x2="210" y2="36" />
          <line x1="140" y1="75" x2="48" y2="108" />
          <line x1="140" y1="75" x2="230" y2="112" />
          <line x1="140" y1="75" x2="140" y2="22" />
          <line x1="70" y1="38" x2="210" y2="36" />
          <line x1="48" y1="108" x2="230" y2="112" />
        </g>
        <g fill="#1d4e89">
          <circle cx="140" cy="75" r="16" />
          <circle cx="70" cy="38" r="9" />
          <circle cx="210" cy="36" r="9" />
          <circle cx="48" cy="108" r="9" />
          <circle cx="230" cy="112" r="9" />
          <circle cx="140" cy="22" r="8" />
        </g>
      </svg>
      <figcaption>
        <strong>A networked system</strong>
        <span>Tools, memory, other agents, and a feedback loop.</span>
      </figcaption>
    </figure>
  </div>
</template>

<style scoped>
.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.8rem;
}

figure {
  margin: 0;
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-radius: 0.55rem;
  padding: 0.3rem 0.6rem 0.7rem;
}

svg {
  width: 100%;
  height: 8.2rem;
  display: block;
}

figcaption {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

strong {
  font-size: 1.15rem;
}

span {
  font-size: 1.02rem;
  line-height: 1.3;
  color: #3d4c63;
}
</style>
