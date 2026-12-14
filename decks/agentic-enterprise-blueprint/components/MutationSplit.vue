<template>
  <div class="row">
    <article>
      <h3>One change. Did a test notice?</h3>
      <p class="orig"><span class="mono">return user.age &gt;= 18</span></p>
      <p class="killed">Killed · <span class="mono">&gt;=</span> became <span class="mono">&gt;</span>. A test failed.</p>
      <p class="survived">Survived · the function became <span class="mono">return true</span>. Every test still passed.</p>
      <p class="tools">Stryker for TypeScript and .NET. PIT for Java. mutmut for Python.</p>
    </article>
    <article>
      <h3>How to schedule it</h3>
      <ol>
        <li>The test asserts the spec, not the value the agent just returned.</li>
        <li>On the pull request, mutate only the diff. Report it.</li>
        <li>Nightly, run the module. Fail a few points under today’s score.</li>
        <li>A survivor in business logic is the agent’s next task.</li>
      </ol>
    </article>
  </div>
</template>

<style scoped>
.row { display: grid; grid-template-columns: 1.15fr 1fr; gap: 0.75rem; }
article {
  background: #fffdf8;
  border: 1px solid #d9d2c5;
  border-radius: 0.55rem;
  padding: 0.75rem 0.85rem 0.85rem;
}
h3 { margin: 0 0 0.45rem; font-size: 1.15rem; }
p, li { font-size: 1.02rem; line-height: 1.35; }
.orig {
  margin: 0 0 0.4rem;
  background: #1a2332;
  color: #f7f5f0;
  border-radius: 0.35rem;
  padding: 0.4rem 0.6rem;
}
.killed { margin: 0.25rem 0; color: #1f6b4a; font-weight: 700; }
.survived { margin: 0.25rem 0 0.45rem; color: #9a3412; font-weight: 700; }
.tools { margin: 0; color: #3d4c63; }
ol { margin: 0; padding-left: 1.2rem; }
li { margin: 0.28rem 0; }
.mono {
  font-family: "IBM Plex Mono", ui-monospace, monospace;
  font-size: 0.95rem;
  font-weight: 700;
}
.orig .mono { color: #f7f5f0; }
.killed .mono, .survived .mono {
  background: #f3efe6;
  color: #1a2332;
  padding: 0.05rem 0.28rem;
  border-radius: 0.2rem;
}
</style>
