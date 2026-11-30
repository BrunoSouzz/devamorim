<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <section
    id="projetos"
    class="section-reveal relative scroll-mt-20 overflow-hidden bg-slate-50 py-20 text-slate-900 transition-colors duration-300 dark:bg-[#09090b] dark:text-white"
  >
    <div class="max-w-6xl mx-auto px-6 relative z-10">
      <div class="mb-12 flex flex-col items-center text-center">
        <div
          class="mb-3 flex items-center gap-2 font-mono text-xs text-slate-500 dark:text-zinc-500 sm:text-sm"
        >
          <span class="text-slate-400 dark:text-slate-600">bruno@portfolio:~$</span>
          <span class="font-semibold text-indigo-600 dark:text-indigo-400">ls --projects</span>
          <span class="terminal-blink h-3.5 w-1 bg-indigo-500"></span>
        </div>
        <h2
          class="mb-4 text-3xl font-mono font-bold tracking-tight text-slate-900 dark:text-white sm:text-4xl"
        >
          Projetos em Destaque
        </h2>
        <p
          class="mx-auto max-w-2xl text-sm leading-relaxed text-slate-600 dark:text-zinc-400 sm:text-base"
        >
          Clique em um card para ver os detalhes e acessar os links do projeto.
        </p>
      </div>

      <div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
        <ProjectCard
          v-for="(project, index) in myProjects"
          :key="index"
          :title="project.title"
          :description="project.description"
          :tags="project.tags"
          @open="emit('open-project', project)"
        />
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import ProjectCard from '@/components/projectcard.vue'
import spectraImage from '@/assets/images/projects/Spectra.png'
import vitalmenImage from '@/assets/images/projects/Vitalmen.png'
import neuroguiaImage from '@/assets/images/projects/neuroguia.png'
import hypersafeImage from '@/assets/images/hypersafe.png'
import fileorganizer from '@/assets/images/projects/fileorganizer.png'
import expensemonitor from '@/assets/images/projects/expense.png'
import docsflowImage from '@/assets/images/projects/docsflow.png'

const emit = defineEmits(['open-project'])

// Lista de dados dos meus projetos
const myProjects = ref([
  {
    title: 'Spectra I.A',
    description:
      'Um chatbot inteligente, desenvolvido com Python e Flask, utilizando a API do gemini para fornecer respostas automáticas.',
    tags: ['Python', 'HTML', 'CSS', 'JavaScript', 'Flask', 'Gemini API'],
    githubLink: 'https://github.com/BrunoSouzz/Spectra-AI-Assistant',
    liveLink: 'https://spectra-ai-assistant.vercel.app',
    image: spectraImage,
    details:
      'Assistente conversacional que combina uma interface web simples com Python, Flask e a API Gemini para responder perguntas de forma rápida e natural.',
  },
  {
    title: 'Organizador de Arquivos',
    description: 'Utilitário automatizado para organizar e categorizar arquivos em pastas de forma rápida e eficiente.',
    tags: ['Python', 'Automation', 'File Management', 'Utility'],
    githubLink: 'https://github.com/BrunoSouzz/file_organizer',
    liveLink: 'https://file-organizer.vercel.app/',
    image: fileorganizer,
    details: 'Aplicação desenvolvida em Python para limpeza e estruturação automática de diretórios, facilitando a gestão e o agrupamento de arquivos por categorias.',
  },
  {
    title: 'HyperSave',
    description:
      'HyperSave é uma aplicação desenvolvida para facilitar o download e gerenciamento de vídeos e áudios a partir de diferentes plataformas, oferecendo uma experiência simples, rápida e intuitiva.',
    tags: ['Node.js', 'Express', 'Tailwindcss', 'JavaScript', 'Vue.js', 'ytdl-core'],
    githubLink: 'https://github.com/BrunoSouzz/HyperSave',
    liveLink: 'https://hyper-save.vercel.app/',
    image: hypersafeImage,
    details:
      'Aplicação web para baixar e gerenciar vídeos e áudios de diferentes plataformas, com uma experiência rápida construída em Vue, Node.js e Tailwind CSS.',
  },
  {
    title: 'DocsFlow',
    description: 'Sistema full-stack de triagem fiscal e extração estruturada de dados financeiros em PDFs com FastAPI, Google Gemini (Structured Outputs + Model Fallback), Vue 3, TypeScript e exportação direta para Excel (.xlsx).',
    tags: ['Python', 'vue.js', 'Node.js', 'Vite', 'tailwindcss', 'TypeScript', 'FastAPI', 'Google Gemini API'],
    githubLink: 'https://github.com/BrunoSouzz/DocsFlow',
    liveLink: 'https://docsflow-xi.vercel.app/',
    image: docsflowImage,
    details: 'O DocFlow AI é um workspace de produtividade financeira projetado para eliminar a digitação manual de documentos fiscais. O usuário envia lotes de PDFs (ou testa instantaneamente via Live Demo), acompanha a extração paralela dos campos críticos — fornecedor, CNPJ, data de emissão, categoria e valor total —, audita itens sinalizados com baixa confiança e exporta uma planilha consolidada pronta para fechamento contábil ou ERP.',
  },
  {
    title: 'Expense Monitor (Monitoramento de Despesas)',
    description: 'Aplicativo para monitoramento de despesas, permitindo aos usuários registrar, categorizar e analisar seus gastos de forma eficiente.',
    tags: ['Javascript', 'vue.js', 'Node.js', 'Cors', 'tailwindcss', 'electron'],
    githubLink: 'https://github.com/BrunoSouzz/expense_monitor',
    liveLink: 'https://expense-monitor-bay.vercel.app/',
    image: expensemonitor,
    details: 'Aplicativo desktop desenvolvido com Electron e Vue.js, permitindo aos usuários registrar, categorizar e analisar suas despesas de forma eficiente, com uma interface intuitiva e recursos de visualização de dados.',
  },
  {
    title: 'Neuroguia',
    description:
      'Um projeto proposto pela faculdade para ser feito em grupo, o objetivo é criar um aplicativo para ajudar pessoas com deficiências cognitivas a se orientarem melhor no dia a dia. As ferramentas utilizadas incluem Dart e Flutter para o desenvolvimento do aplicativo, e Node.js para o backend.',
    tags: ['Dart', 'Flutter', 'Node.js', 'PostgreSQL'],
    githubLink: 'https://github.com/neuro-guia',
    image: neuroguiaImage,
    details:
      'Aplicativo pensado para apoiar pessoas com deficiências cognitivas na organização e orientação de tarefas do dia a dia.',
  },
  {
    title: 'NutriExpress',
    description:
      'API REST desenvolvida para gerenciamento de pedidos e produtos de um serviço de alimentação saudável, aplicando arquitetura em camadas e persistência de dados.',
    tags: ['Java', 'Spring Boot', 'JPA', 'PostgreSQL', 'REST API'],
    githubLink: 'https://github.com/BrunoSouzz/NutriExpress',
    details:
      'API REST para gerenciar pedidos e produtos de um serviço de alimentação saudável, com arquitetura em camadas e persistência de dados.',
  },
  {
    title: 'VitalMen',
    description:
      'Um projeto proposto pela faculdade para ser feito em grupo, o objetivo é criar um site para os homens saberem mais sobre saúde e bem-estar proprio. As ferramentas utilizadas incluem HTML, CSS e JavaScript no frontend. Python, Flask no backend. PostgreSQL no banco de dados.',
    tags: ['Python', 'Flask', 'HTML', 'CSS', 'JavaScript', 'PostgreSQL'],
    githubLink: 'https://github.com/BrunoSouzz/VitalMen-Project',
    image: vitalmenImage,
    details:
      'Plataforma acadêmica de saúde e bem-estar masculino, com frontend web, API em Flask e persistência de dados em PostgreSQL.',
  },
])
</script>

