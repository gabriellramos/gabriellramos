<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,100:24283b&height=145&section=header&text=Gabriel%20Ramos&fontSize=44&fontColor=7aa2f7&animation=fadeIn&fontAlignY=42&desc=Arquitetura%20%E2%80%A2%20Backend%20%E2%80%A2%20Rust&descAlignY=68&descSize=17&descColor=c0caf5" alt="Gabriel Ramos — Arquitetura, Backend, Rust" />
</p>

<p align="right">
  <a href="README.md"><img src="https://img.shields.io/badge/PT--BR-ativo-7aa2f7?style=flat-square" alt="Português (ativo)" /></a>
  <a href="README.en.md"><img src="https://img.shields.io/badge/EN-English-24283b?style=flat-square" alt="Read in English" /></a>
</p>

**Entrego soluções de tecnologia de ponta a ponta**: arquitetura, backend, frontend e integração com bancos de dados.
Hoje tenho focado em **Rust e backend**.

Uso IA para acelerar a entrega, sem abrir mão de entender cada decisão técnica e de assumir a responsabilidade pelo resultado e pelo impacto no negócio.

---

### 🚀 Open Source em destaque

#### [rust-asterisk-manager](https://github.com/gabriellramos/rust-asterisk-manager) — Biblioteca Rust para Asterisk Manager Interface (AMI)

<p align="left">
  <a href="https://crates.io/crates/asterisk-manager"><img src="https://img.shields.io/crates/v/asterisk-manager?style=flat-square&color=7aa2f7&label=crates.io" alt="Crates.io version" /></a>
  <a href="https://crates.io/crates/asterisk-manager"><img src="https://img.shields.io/crates/d/asterisk-manager?style=flat-square&color=9ece6a&label=downloads" alt="Crates.io downloads" /></a>
  <a href="https://docs.rs/asterisk-manager"><img src="https://img.shields.io/docsrs/asterisk-manager?style=flat-square&color=bb9af7&label=docs.rs" alt="Docs.rs" /></a>
  <a href="https://github.com/gabriellramos/rust-asterisk-manager/actions/workflows/rust.yml"><img src="https://github.com/gabriellramos/rust-asterisk-manager/actions/workflows/rust.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/gabriellramos/rust-asterisk-manager/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License" /></a>
</p>

- **Arquitetura assíncrona com Tokio:** tarefas dedicadas (`Reader`, `Writer` e `Dispatcher`) evitando deadlocks, API baseada em `Stream` e coleta automática de ações que retornam listas de eventos (ex.: `PJSIPShowEndpoints`)
- **Módulo `resilient` para produção:** reconexão automática, heartbeat configurável, watchdog de autenticação e streams infinitos de eventos com métricas opcionais
- **Tipagem forte + OpenAPI:** ações, eventos e respostas fortemente tipados, com feature opcional `docs` para gerar schemas OpenAPI/Swagger via `utoipa`

<p align="left">
  <a href="https://github.com/gabriellramos/rust-asterisk-manager">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=gabriellramos&repo=rust-asterisk-manager&theme=tokyonight&hide_border=true" alt="Pin rust-asterisk-manager" />
  </a>
</p>

---

### 🌐 Projetos em produção

#### [larissaramos.com.br](https://larissaramos.com.br) — Site institucional para clínica de fisioterapia (Florianópolis)

<p align="left">
  <a href="https://larissaramos.com.br"><img src="https://img.shields.io/badge/Site%20ao%20vivo-larissaramos.com.br-9ece6a?style=flat-square&logo=vercel&logoColor=white" alt="Site ao vivo" /></a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
</p>

- Deploy contínuo na Vercel a cada push na `main`
- SEO local estruturado (JSON-LD `MedicalClinic`, sitemap)
- Internacionalização completa em `pt-BR`, `en` e `es`
- Rastreamento de conversões no Google Ads e GA4 nos botões de contato

<details>
  <summary>🖼️ <strong>Ver capturas de tela (larissaramos.com.br)</strong></summary>
  <br />

| Início (Hero) | Sobre Mim & Banner de Cookies |
| :---: | :---: |
| <a href="assets/screenshots/larissaramos-hero.png"><img src="assets/screenshots/larissaramos-hero.png" alt="Larissa Ramos — Página inicial" width="420" /></a> | <a href="assets/screenshots/larissaramos-about.png"><img src="assets/screenshots/larissaramos-about.png" alt="Larissa Ramos — Sobre Mim" width="420" /></a> |

<sub>Clique em uma imagem para ampliar.</sub>
</details>

<br />

#### [humanitylink.online](https://www.humanitylink.online/) — Consultoria estratégica de RH remota (Argentina, Uruguai e Brasil)

<p align="left">
  <a href="https://www.humanitylink.online/"><img src="https://img.shields.io/badge/Site%20ao%20vivo-humanitylink.online-7aa2f7?style=flat-square&logo=googlechrome&logoColor=white" alt="Site ao vivo" /></a>
  <img src="https://img.shields.io/badge/i18n-ES%20%7C%20PT%20%7C%20EN-24283b?style=flat-square" alt="Multilíngue ES, PT, EN" />
</p>

- Site multilíngue (`es`, `pt` e `en`) com foco em atendimento 100% remoto para PMEs e profissionais
- Catálogo estruturado de 5 frentes de serviço (Recrutamento, Carreira/CV, Folha, Administração de Pessoal e RH externo)
- Metodologia em 4 etapas, FAQ interativo em acordeão e fluxos diretos de contato via WhatsApp
- Aviso de conformidade com a Lei de Proteção de Dados Pessoais da Argentina (Lei 25.326)

<details>
  <summary>🖼️ <strong>Ver capturas de tela (humanitylink.online)</strong></summary>
  <br />

| Início (Hero) | Identidade | Serviços |
| :---: | :---: | :---: |
| <a href="assets/screenshots/humanitylink-hero.png"><img src="assets/screenshots/humanitylink-hero.png" alt="Humanity Link — Página inicial" width="280" /></a> | <a href="assets/screenshots/humanitylink-identity.png"><img src="assets/screenshots/humanitylink-identity.png" alt="Humanity Link — Nossa identidade" width="280" /></a> | <a href="assets/screenshots/humanitylink-services.png"><img src="assets/screenshots/humanitylink-services.png" alt="Humanity Link — Serviços" width="280" /></a> |

<sub>Clique em uma imagem para ampliar.</sub>
</details>

---

### 🧭 Como eu trabalho

- Desenho a arquitetura antes de escrever código, com fronteiras claras entre apresentação, domínio e infraestrutura
- Decido com base em trade-offs (custo, escala, manutenção), não só em tendência
- Trato a IA como ferramenta de aceleração: reviso, testo e entendo o que entra no código

---

### ⚡ Stack

| Categoria | Tecnologias |
| :--- | :--- |
| **Backend / Sistemas** | ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Tokio](https://img.shields.io/badge/Tokio-1a1b27?style=flat-square&logo=rust&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white) |
| **Front-end** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **Dados** | Integração com bancos relacionais |
| **QA & Automação** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white) |
| **Telefonia** | ![Asterisk](https://img.shields.io/badge/Asterisk-F6821F?style=flat-square&logo=asterisk&logoColor=white) |
| **Ferramentas** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |

---

### 📈 Estatísticas

<p align="center">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=gabriellramos&show_icons=true&hide_border=true&theme=tokyonight" alt="Estatísticas do GitHub" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=gabriellramos&langs_count=8&hide=css,php,vhdl&exclude_repo=gabriellramos/eReserva,gabriellramos/program-web,gabriellramos/prova-embarcados-gabriel&hide_border=true&theme=tokyonight&layout=compact" alt="Linguagens mais usadas" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gabriellramos/gabriellramos/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/gabriellramos/gabriellramos/output/github-contribution-grid-snake.svg" />
  <img alt="Animação do grafo de contribuições" src="https://raw.githubusercontent.com/gabriellramos/gabriellramos/output/github-contribution-grid-snake.svg" />
</picture>

---

### 👥 Contato

<p align="left">
  <a href="https://www.linkedin.com/in/gabriel-ramos-nascimento"><img src="https://img.shields.io/badge/LinkedIn-Gabriel%20Nascimento-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:gabrielramosnascimento195@gmail.com"><img src="https://img.shields.io/badge/Email-gabrielramosnascimento195%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <sub>Feito com ❤️ por Gabriel Ramos Nascimento</sub>
</p>
