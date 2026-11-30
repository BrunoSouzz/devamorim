<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <section
    id="skills"
    class="section-reveal relative scroll-mt-20 overflow-hidden bg-slate-50 py-20 text-slate-900 transition-colors duration-300 dark:bg-[#09090b] dark:text-white"
  >
    <div class="max-w-6xl mx-auto px-6 relative z-10">
      <div class="mb-12 flex flex-col items-center text-center">
        <div
          class="mb-3 flex items-center gap-2 font-mono text-xs text-slate-500 dark:text-zinc-500 sm:text-sm"
        >
          <span class="text-slate-500 dark:text-slate-500">bruno@portfolio:~$</span>
          <span class="text-indigo-600 dark:text-indigo-400 font-semibold">ls --skills</span>
          <span class="terminal-blink h-3.5 w-1 bg-indigo-500"></span>
        </div>
        <h2
          class="mb-4 text-3xl font-mono font-bold tracking-tight text-slate-900 dark:text-white sm:text-4xl md:text-5xl"
        >
          Competências Técnicas
        </h2>
        <p
          class="mx-auto max-w-2xl text-sm leading-relaxed text-slate-600 dark:text-zinc-400 sm:text-base"
        >
          Tecnologias que utilizei em projetos pessoais e acadêmicos.
        </p>
      </div>

      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
        <article
          v-for="skill in skills"
          :key="skill.name"
          class="rounded-lg border border-slate-200 bg-white/70 p-5 transition-colors duration-300 hover:border-indigo-500/50 dark:border-zinc-800 dark:bg-zinc-900/35 dark:hover:border-indigo-500/50"
        >
          <h3 class="mb-3 font-mono text-sm font-bold text-slate-900 dark:text-white">
            {{ skill.name }}
          </h3>
          <ul class="space-y-2">
            <li
              v-for="project in skill.projects"
              :key="project"
              class="flex items-start gap-2 text-xs leading-relaxed text-slate-600 dark:text-zinc-400"
            >
              <span class="mt-1.5 h-1.5 w-1.5 shrink-0 rounded-full bg-indigo-500"></span>
              {{ project }}
            </li>
          </ul>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
const skills = [
  { name: 'Vue.js', projects: ['DocsFlow', 'HyperSave', 'Expense Monitor'] },
  { name: 'JavaScript', projects: ['Spectra I.A', 'HyperSave', 'Expense Monitor', 'VitalMen'] },
  { name: 'Python', projects: ['DocsFlow', 'Spectra I.A', 'Organizador de Arquivos', 'VitalMen'] },
  { name: 'Node.js', projects: ['DocsFlow', 'HyperSave', 'Expense Monitor', 'Neuroguia'] },
  { name: 'Tailwind CSS', projects: ['DocsFlow', 'HyperSave', 'Expense Monitor'] },
  { name: 'TypeScript', projects: ['DocsFlow'] },
  { name: 'FastAPI', projects: ['DocsFlow'] },
  { name: 'Flask', projects: ['Spectra I.A', 'VitalMen'] },
  { name: 'PostgreSQL', projects: ['Neuroguia', 'NutriExpress', 'VitalMen'] },
  { name: 'Dart', projects: ['Neuroguia'] },
  { name: 'Flutter', projects: ['Neuroguia'] },
  { name: 'Java', projects: ['NutriExpress'] },
  { name: 'Spring Boot', projects: ['NutriExpress'] },
  { name: 'HTML', projects: ['Spectra I.A', 'VitalMen'] },
  { name: 'CSS', projects: ['Spectra I.A', 'VitalMen'] },
]
</script>
