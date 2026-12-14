<template>
  <ol>
    <li>
      <strong>Persistent host</strong>
      <span>Herdr or Rex. The session survives a closed lid.</span>
    </li>
    <li>
      <strong>Phone-sized status</strong>
      <span>OSC 7501. Approve from Claude remote control or the Grok Build app.</span>
    </li>
    <li>
      <strong>Three places to run</strong>
      <span>A cloud VM, E2B or Daytona, or the laptop over Tailscale.</span>
    </li>
  </ol>
</template>

<style scoped>
ol {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.7rem;
  margin: 0.3rem 0 0;
  padding: 0;
}
li {
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-radius: 0.55rem;
  padding: 0.85rem 0.85rem 0.95rem;
  min-height: 8rem;
  position: relative;
}
li:not(:last-child)::after {
  content: '';
  position: absolute;
  right: -0.55rem;
  top: 50%;
  width: 0.45rem;
  height: 3px;
  background: #1d4e89;
}
strong { display: block; color: #1d4e89; font-size: 1.15rem; margin-bottom: 0.35rem; }
span { display: block; font-size: 1.05rem; line-height: 1.35; }
</style>
