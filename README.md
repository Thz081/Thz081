# ![Tacyo Henrique — Full Stack Development, DevOps and Applied AI](circuitos-github.png)

**Full Stack Developer · DevOps & DevSecOps · Generative AI**

For three years, I was one of the main developers building applications at my technical high school in Brazil. I worked on tools to help students request documents, search school materials and follow sports competitions. I also helped build prototypes that use sensors to make classroom noise visible and detect nearby obstacles.

[Engineering work](#engineering-work) · [Tech stack](#tech-stack) · [Project directory](#project-directory)

## Engineering work

### 01 · [ETE Conectada](https://github.com/erickgustavo2025/ETE-CONECTADA)

**How can students track a document request from submission to review?**

Our team built a portal where students request proof of enrollment and staff manage the documents. I worked on PDF layouts, signature placement and QR codes. I also automated database checks and security analysis in GitHub Actions. The workflow is under development pending institutional approval for official issuance.

[Document templates](https://github.com/erickgustavo2025/ETE-CONECTADA/pull/148) · [PostgreSQL checks](https://github.com/erickgustavo2025/ETE-CONECTADA/pull/12) · [Security automation](https://github.com/erickgustavo2025/ETE-CONECTADA/pull/25) · [CI permissions](https://github.com/erickgustavo2025/ETE-CONECTADA/pull/22)

### 02 · [ETE Gamificada](https://github.com/erickgustavo2025/ETE-Gamificada)

**How can an AI assistant answer questions using a school’s own materials?**

I helped build **Oráculo GIL**, an assistant within a platform that combines quests and a virtual economy. The retrieval-augmented generation (RAG) pipeline extracts text, splits it into passages and uses embeddings to find relevant context in MongoDB Atlas. The project includes Gemini integration and a Hugging Face embedding service.

[My RAG implementation](https://github.com/erickgustavo2025/ETE-Gamificada/commit/ba3fa88f422ff9577fefa00acd2695f2d22992c1) · [Vector search](https://github.com/erickgustavo2025/ETE-Gamificada/blob/main/backend/src/services/RAGService.js) · [Hugging Face service](https://github.com/erickgustavo2025/ETE-Gamificada/blob/main/backend/src/services/HuggingFaceService.js)

### 03 · [Intergil](https://github.com/tacyohenrique/PROJETO-INTERGIL) · 2025 & 2026

**How do organizers keep team registrations, penalties and scores in sync?**

I worked on two editions of this sports competition platform. Organizers manage teams and penalties, and participants can follow results and standings. I extended pull request checks to test the application and build Docker images without publishing them.

[CI changes](https://github.com/tacyohenrique/PROJETO-INTERGIL/pull/24) · [Integration workflow](https://github.com/tacyohenrique/PROJETO-INTERGIL/actions)

## Education & scholarships

I studied **Systems Development** at ETE Advogado José David Gil Rodrigues as part of Brazil’s technical high school program. I also pursued **DevOps** training through FAP at Aponti, in partnership with Softex and MCTI, covering CI/CD and DevSecOps.

- **2026 · Espaço Cria** — My main project as a scholarship recipient was ETE Conectada. I also helped develop a conveyor system for inventory tracking with RFID.
- **2025 · FACEPE / Mediotec** — I worked on the backend of [Semáforo Sensorial](https://github.com/tacyohenrique/PROJETO-SEMAFORO), a visual noise indicator designed to support students with sensory sensitivities.

## Tech stack

**Languages & web**

![Languages & web](https://skillicons.dev/icons?i=ts,js,java,python,react,nextjs,nodejs,express,fastapi)

TypeScript · JavaScript · Java · Python · React · Next.js · Node.js · Express · FastAPI

**Data & AI**

![Data & AI](https://skillicons.dev/icons?i=postgres,mysql,mongodb,sqlite)

PostgreSQL · MySQL · MongoDB Atlas · SQLite · Gemini · Hugging Face · RAG · Embeddings

**DevOps & automation**

![DevOps & automation](https://skillicons.dev/icons?i=linux,git,docker,kubernetes,terraform,ansible,githubactions)

Linux · Git · Docker · Kubernetes · Terraform · Ansible · GitHub Actions · CI/CD · GHCR

**Testing & hardware**

![Testing & hardware](https://skillicons.dev/icons?i=vitest,cpp,arduino)

Vitest · Playwright · pytest · C++ · Arduino · ESP32

## Project directory

**Two results you can check**

- [Women in Science](https://github.com/tacyohenrique/mulheres-na-ciencia/pull/19) · I reduced uncompressed JavaScript on direct quiz visits by **71.4%** in a local Chromium benchmark. A [keyboard-friendly map](https://github.com/tacyohenrique/mulheres-na-ciencia/pull/14) makes all 15 biographies available without WebGL.
- [EletivaGil](https://github.com/tacyohenrique/EletivaGil/pull/3) · Two simultaneous requests for one remaining spot now yield one confirmed enrollment. The MySQL integration test also covers cancellation and re-enrollment.

<details>
<summary><strong>Applications & automation</strong></summary>

- [EletivaGil](https://github.com/tacyohenrique/EletivaGil) — Protecting the last available spot under concurrent requests.
- [EleicaoGil](https://github.com/tacyohenrique/EleicaoGil) — Testing the full voting workflow through to PDF reports.
- [Mulheres na Ciência](https://github.com/tacyohenrique/mulheres-na-ciencia) — Keyboard access to all 15 biographies and a lighter quiz.
- [Tripmaster AI](https://github.com/tacyohenrique/Tripmaster-AI) — Travel planning with Gemini and Groq, with offline provider tests.
- [JC Montagem](https://github.com/tacyohenrique/JC-Montagens) — A business website for a furniture assembly company in Pernambuco.
- [P.E.M](https://github.com/tacyohenrique/P.E.M) — A study portal with automated curriculum checks.
- [MonarcasBot](https://github.com/tacyohenrique/MonarcasBot) — WhatsApp automation and group RPG commands.
- [Monarcas API](https://github.com/tacyohenrique/monarcas-api) — A rendering API for character cards and battle scenes.

</details>

<details>
<summary><strong>Accessibility & physical computing</strong></summary>

- [Projeto Acessibilidade](https://github.com/tacyohenrique/Projeto-Acessibilidade) — Arduino proximity and noise alerts that keep sampling while active.
- [Semáforo Sensorial](https://github.com/tacyohenrique/PROJETO-SEMAFORO) — A team project that makes classroom noise levels visible.
- **EcoMonitor** — I built an ESP32 prototype for air-quality monitoring and audible alerts for possible fire indicators. I also explored whether CO₂ readings near discarded food could help flag waste. The idea was exploratory and the original code is not available online.

</details>

<details>
<summary><strong>Infrastructure, APIs & coursework</strong></summary>

- [Biblioteca DevOps](https://github.com/tacyohenrique/biblioteca-devops) — Two FastAPI services with Docker Compose, Terraform and Ansible.
- [Sistema Biblioteca](https://github.com/tacyohenrique/sistema-biblioteca) — Regression testing in a library management fork.
- [API Data e Hora](https://github.com/tacyohenrique/api-data-hora) — Testing date boundaries between UTC and Recife time.
- [ALPHATECH IaC](https://github.com/tacyohenrique/ALPHATECH-IAC) — Terraform and Docker lab with automated validation.
- [FAP · Desenvolvimento web](https://github.com/tacyohenrique/PROJETOS-E-ATIVIDADES-DO-FAP) — Web development exercises and a guest sign-in demo.
- [FAP-IAC](https://github.com/tacyohenrique/FAP-IAC) — Original coursework behind the ALPHATECH lab.

</details>

