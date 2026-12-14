<template>
  <ol>
    <li v-for="step in steps" :key="step.name">
      <strong>{{ step.name }}</strong>
      <span>{{ step.line }}</span>
    </li>
  </ol>
</template>

<script setup lang="ts">
const steps = [
  { name: 'Prototype', line: 'v0 or Lovable. A clickable slice the same week.' },
  { name: 'Specification', line: 'Spec Kit or Kiro. Bounds live in AGENTS.md.' },
  { name: 'Generation', line: 'Claude Code or Codex writes only what the spec allows.' },
  { name: 'Verification', line: 'A Langfuse or Braintrust eval blocks the merge.' },
]
</script>

<style scoped>
ol {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 0.55rem;
  margin: 0.4rem 0 0;
  padding: 0;
  counter-reset: step;
}
li {
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-top: 6px solid #1d4e89;
  border-radius: 0.5rem;
  padding: 0.7rem 0.7rem 0.8rem;
  min-height: 8.5rem;
}
li:last-child { border-top-color: #b45309; }
strong {
  display: block;
  font-size: 1.15rem;
  margin-bottom: 0.35rem;
}
span {
  display: block;
  font-size: 1.02rem;
  line-height: 1.35;
  color: #3d4c63;
}
li::before {
  counter-increment: step;
  content: counter(step);
  display: block;
  width: 1.5rem;
  height: 1.5rem;
  border-radius: 999px;
  background: #1d4e89;
  color: #f7f5f0;
  font-weight: 700;
  font-size: 0.85rem;
  line-height: 1.5rem;
  text-align: center;
  margin-bottom: 0.45rem;
}
li:last-child::before { background: #b45309; }
</style>
