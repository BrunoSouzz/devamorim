# DevAmorim — Portfólio Pessoal

Portfólio de Bruno Amorim com apresentação, competências, projetos, certificados e formas de contato.

🔗 **Site:** [devamorim.vercel.app](https://devamorim.vercel.app)

## Tecnologias

- [Vue 3](https://vuejs.org/) com Composition API
- [Vite](https://vite.dev/) para desenvolvimento e build
- [Tailwind CSS 4](https://tailwindcss.com/) pelo plugin oficial do Vite
- JavaScript

## Estrutura

```text
devamorim/
├── public/
│   ├── certificates/
│   ├── BrunoCV.pdf
│   └── favicon.ico
├── src/
│   ├── assets/
│   │   ├── css/tailwind.css
│   │   └── images/
│   ├── components/
│   │   ├── button.vue
│   │   ├── certificatecard.vue
│   │   ├── footer.vue
│   │   ├── navbar.vue
│   │   ├── projectcard.vue
│   │   └── projectmodal.vue
│   ├── sections/
│   │   ├── about.vue
│   │   ├── certificate.vue
│   │   ├── contact.vue
│   │   ├── hero.vue
│   │   ├── projects.vue
│   │   └── skills.vue
│   ├── App.vue
│   └── main.js
├── index.html
├── vite.config.js
└── package.json
```

O Tailwind CSS 4 é integrado em `vite.config.js` com `@tailwindcss/vite`. Os estilos globais e a variante de tema escuro ficam em `src/assets/css/tailwind.css`.

## Executar localmente

Requer uma versão do Node.js compatível com o campo `engines` do `package.json`.

```sh
npm install
npm run dev
```

## Build e validação

```sh
npm run build
npm run preview
npm run lint
```

O deploy de produção é feito pela Vercel.
