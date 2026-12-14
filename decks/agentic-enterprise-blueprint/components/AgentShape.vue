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
  { name: 'Gateway', line: 'OpenRouter, or a proxy you run. Cap spend. Redact.' },
  { name: 'Supervisor', line: 'LangGraph or the OpenAI Agents SDK. Narrow workers.' },
  { name: 'Retrieval', line: 'dbt or Cube over MCP. The caller’s permissions.' },
  { name: 'Human gate', line: 'A person approves a payment, a delete, or a send.' },
]
</script>

<style scoped>
ol {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.1rem;
  margin: 1.2rem 0 0.8rem;
  padding: 0;
}
li {
  background: #1d4e89;
  color: #f7f5f0;
  border-radius: 0.5rem;
  padding: 1.15rem 0.9rem;
  min-height: 9.5rem;
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
li:not(:last-child)::after {
  content: '→';
  position: absolute;
  right: -0.95rem;
  top: 50%;
  transform: translateY(-50%);
  color: #1a2332;
  font-weight: 700;
  z-index: 1;
}
li:last-child { background: #9a3412; }
strong { display: block; font-size: 1.12rem; margin-bottom: 0.3rem; }
span { display: block; font-size: 1rem; line-height: 1.3; }
</style>
