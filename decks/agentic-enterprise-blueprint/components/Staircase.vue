<script setup lang="ts">
const steps = [
  'Budget review time and evals, not only licenses',
  'One gateway. No model keys inside applications',
  'Non-production runs in E2B, Modal, or a microVM',
  'Tokens of 5–30 minutes, issued from Vault',
  'Spec Kit or Kiro on anything that ships',
  'OpenTelemetry traces and an AIBOM in git',
]
</script>

<template>
  <ol class="steps">
    <li v-for="(step, index) in steps" :key="step">
      <span class="n">{{ index + 1 }}</span>
      <span>{{ step }}</span>
    </li>
  </ol>
</template>

<style scoped>
.steps {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column-reverse;
  gap: 0.35rem;
}

.steps li {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  min-height: 2.35rem;
  background: #1d4e89;
  color: #f7f5f0;
  border-radius: 0.35rem;
  padding: 0.25rem 0.75rem;
  font-size: 1.02rem;
  line-height: 1.2;
  font-weight: 600;
}

.steps li:nth-child(1) { width: 100%; }
.steps li:nth-child(2) { width: 92%; margin-left: 8%; }
.steps li:nth-child(3) { width: 84%; margin-left: 16%; }
.steps li:nth-child(4) { width: 76%; margin-left: 24%; }
.steps li:nth-child(5) { width: 68%; margin-left: 32%; }
.steps li:nth-child(6) { width: 60%; margin-left: 40%; }

.n {
  width: 1.4rem;
  height: 1.4rem;
  border-radius: 999px;
  background: #f6f4ef;
  color: #1d4e89;
  display: grid;
  place-items: center;
  font-size: 0.85rem;
  flex: none;
}
</style>
