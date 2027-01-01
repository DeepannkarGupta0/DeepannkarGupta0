<p align="center">
  <img src="assets/cover.png" alt="Deepankar Gupta — Manga Profile, Vol. 01" width="100%" />
</p>

> **Namaste! Main Deepankar hoon.** Full-stack & mobile developer from Raipur, India. I build web apps, Flutter apps and LLM agents with LangGraph, RAG and MCP tools.

## CONTENTS

| Ch. | Title | What's inside |
|:---:|---|---|
| 01 | [ORIGIN](#chapter-1-origin) | Who's behind the keyboard |
| 02 | [ARSENAL](#chapter-2-arsenal) | Languages, AI, web & mobile |
| 03 | [FEATURED WORKS](#chapter-3-featured-works) | Helpdesk Agent · Unwearable · ChaosByDesign |
| 04 | [SIDE STORIES](#chapter-4-side-stories) | Research, AI experiments & more builds |
| 05 | [BATTLE RECORD](#chapter-5-battle-record) | Experience & wins |
| 06 | [TO BE CONTINUED](#chapter-6-to-be-continued) | Contact & links |

<img src="assets/ch1.png" alt="Chapter 1 — Origin" width="100%" />

## Chapter 1: ORIGIN

**Deepankar Gupta** — a second-year B.Tech (Biomedical Engineering) student at NIT Raipur who likes building real products: React and Next.js web apps, Flutter mobile apps and LLM agents.

| STAT | VALUE |
|---|---|
| **Class** | Full-Stack & Mobile Developer |
| **Guild** | NIT Raipur — B.Tech, Biomedical Engineering (2025–2029) |
| **Current roles** | Part-Time CTO at Eventology (event production marketplace) · 2026 - Present, Remote · Software Developer Intern (Winter Internship) at Grainkart Private Limited · Dec 2026 - Present, Hybrid Raipur |
| **Main quests** | LLM agents (LangGraph, RAG, MCP) · Flutter (Android / iOS / Web) · React & Next.js · on-device ML |
| **Languages** | English + Hindi |

*Namaste! Main Deepankar hoon. Yahan apne projects aur build logs share karta hoon.*

<img src="assets/ch2.png" alt="Chapter 2 — Arsenal" width="100%" />

## Chapter 2: ARSENAL

| SKILL TREE | MOVES |
|---|---|
| **Languages** | TypeScript · JavaScript · Python · Dart · Kotlin · C++ · SQL · MATLAB |
| **AI / LLM** | LangGraph · RAG & citations · MCP tools · prompt engineering · structured JSON · guardrails · PII redaction · Gemini / OpenRouter / OpenAI APIs · PyTorch · scikit-learn · ONNX |
| **Web & backend** | React 19 · Next.js 15/16 · Tailwind · Framer Motion · Three.js / R3F / GLSL · GSAP · Web Audio · Node.js · Express 5 · FastAPI · REST · WebSockets · Firebase · Supabase / PostgreSQL · Razorpay · Clerk |
| **Mobile** | Flutter (Riverpod, GoRouter) · Jetpack Compose |

<img src="assets/ch3.png" alt="Chapter 3 — Featured Works" width="100%" />

## Chapter 3: FEATURED WORKS

### 01 · HR/IT Helpdesk Agent

<table>
<tr>
<td width="38%" valign="top">
  <img src="assets/panel-helpdesk.png" alt="Manga panel: helpdesk robot answering with source citations" width="100%" />
</td>
<td valign="top">

**"Answered — with source."**

An open-source LLM agent that answers HR and IT policy questions from real policy documents.

- **LangGraph** state graph · **policy RAG** with source citations
- **MCP tool server** (leave balance lookup)
- **Prompt-injection guardrails** and **PII redaction**
- **Voice** input & output
- **10/10 test checks pass**

[**Code →**](https://github.com/DeepannkarGupta0/goaified-hr-helpdesk-agent) · [**3m 44s demo →**](https://deepannkargupta0.github.io/goaified-helpdesk-demo/)

</td>
</tr>
</table>

### 02 · Unwearable

<table>
<tr>
<td width="38%" valign="top">
  <img src="assets/panel-unwearable.png" alt="Manga panel: streetwear hoodie in a design canvas" width="100%" />
</td>
<td valign="top">

**"Design it. Wear it."**

A streetwear commerce platform with a 4-step HTML5 Canvas design builder.

- **Next.js 16** · **React 19** · **TypeScript**
- Clerk auth · Supabase PostgreSQL with RLS (row-level security)
- Razorpay checkout with verified webhooks
- 4-step HTML5 Canvas design builder
- Forked twice by other developers

*Code is in a private repo.*

</td>
</tr>
</table>

### 03 · ChaosByDesign

<table>
<tr>
<td width="38%" valign="top">
  <img src="assets/panel-chaos.png" alt="Manga panel: ferrofluid spikes reacting to sound waves" width="100%" />
</td>
<td valign="top">

**"Sound → liquid."**

A raymarched ferrofluid WebGL visualizer that reacts to live audio.

- **Three.js** · **GLSL** · **Vite**
- Raymarched SDF ferrofluid: 28-peak dipole swarm, droplets, glass refraction
- Web Audio coil tap: audio analysis **r = 0.849**, **0 ms lag**
- Drag-and-drop audio files + live mic input

[**Live demo →**](https://chaos-by-design-two.vercel.app) · [**Code →**](https://github.com/DeepannkarGupta0/AudioVisualizer)

</td>
</tr>
</table>

<img src="assets/ch4.png" alt="Chapter 4 — Side Stories" width="100%" />

## Chapter 4: SIDE STORIES

- **Wound App — offline wound triage** *(winter research project · 4-person team · doctor-in-the-loop)*: 2,837-row manifest with patient-grouped splits; 5 on-device ONNX models trained and exported — wound-type gate **77.9% acc / 0.820 macro-F1** on a 458-image duplicate-free grouped split, LR-ASPP tissue segmentation val mDice **0.556** (**0.545** with flip-TTA), TWA attributes ensemble test mean acc **0.629**, binary wound mask val Dice **0.850**; Flutter + Kotlin ONNX Runtime; **99 passing tests**; **94 MB** float16 offline APK, phone-tested. [Code →](https://github.com/DeepannkarGupta0/Wound_app)
- **ATHLETE//ZERO & PulsePlay AI** — event-driven real-time React UIs; four-persona prompt architecture returning structured JSON; the orchestrator keeps streaming LLM output off the UI thread. [Code →](https://github.com/DeepannkarGupta0/cricketsimulator)
- **Healthify Bridge** — native Android app (Kotlin, Jetpack Compose, MVVM) reading nutrition, step and weight data through the Health Connect API.
- **NyanaLens** — case-centric legal intelligence app that turns court judgment PDFs into clear action points (AI for Bharat hackathon). [Live →](https://ai-for-bharat-xi.vercel.app) · [Code →](https://github.com/DeepannkarGupta0/NyanaLens)
- **PlanWise** — turns 2D floor plans into 3D structural and material analysis (Prompt-thon IIIT NR). [Code →](https://github.com/DeepannkarGupta0/makanprint)
- **EquiLens** — AI bias detection and ethics auditing platform (GDG). [Code →](https://github.com/DeepannkarGupta0/EquiLens)
- **Swiggy Tiffin Zone** — 30-day tiffin-plan feature prototype for students (Food for Thought 2.0). [Live →](https://swiggy-tiffin-zone.vercel.app) · [Code →](https://github.com/DeepannkarGupta0/swiggy-tiffin-zone)

- **Sundales Studio** - multi-route marketing site with scroll-driven Three.js scenes, GSAP choreography and a Resend contact pipeline (Next.js 16, R3F, Lenis). [Live](https://www.sundalestudio.in)
- **Pre-Movement Intention Detection** *(research · 2025 - Present)* - end-to-end DSP pipeline for a 32-channel EEG + 3-channel EMG dataset (filtering, ICA, energy-operator onset detection, pre-movement epochs); MRCP / ERD-ERS features; benchmarking SVM, random forest, CNN and EEGNet (Python, NumPy, SciPy, MNE, PyTorch).
- **Iko - Camera-Free Eye Control for XR Headsets** *(2026 · research stage)* - initiator & applicant; submitted an i-Hub Chhattisgarh SSIP Cycle 2 (Idea Stage) proposal on 15 Dec 2026 requesting ₹2,50,000 for a PoC comparing a ~₹2,000 electrode gaze module against a ~₹45,000 camera eye-tracker.
- **Project Chip - portable electrochemical potentiostat** *(2026)* - low-cost cyclic-voltammetry instrument (Raspberry Pi + LMP91000EVM, MCP4922 DAC / MCP3204 ADC, Python); team received a ₹25,000 NIT Raipur seed grant.

**More repos →** [github.com/DeepannkarGupta0](https://github.com/DeepannkarGupta0?tab=repositories)

<img src="assets/ch5.png" alt="Chapter 5 — Battle Record" width="100%" />

## Chapter 5: BATTLE RECORD

### Experience

**Part-Time CTO — Eventology** · `2026 – Present` · Remote

Event production marketplace.

- Built a **Flutter multiplatform client** (Android, iOS, Web) with Riverpod, GoRouter and responsive shells collapsing to mobile layouts below 960 px.
- Built a **Node.js / TypeScript / Express 5** backend running a **14-node LangGraph.js** workflow with specialist search, human approval gates and Firestore state.
- Firebase Auth with custom-claims RBAC, Firestore security rules and Razorpay milestone escrow; **300+ automated tests** with zero analyzer issues.
- Redesigned the Flutter studio and Next.js site (**30 routes**) live on Vercel; built a Three.js 3D Event Studio (AI planner, custom components, dot-to-dot rooms, engineering drawings, CC0 library, exports) and partner-only Android builds.
- Team raised **₹2,00,000+** in idea-phase funding from **iHub Chhattisgarh**; led engineering from pitch prototype to working product.

**Software Developer Intern (Winter Internship) — Grainkart Private Limited** · `Dec 2026 – Present` · Hybrid, Raipur

- Building the **GrainKart app** for rice mill owners in React Native (Expo, TypeScript): 15 Canva screens, background scans, in-app notifications and GSTIN-aware settings (mill / enterprise / government account types), audited BIS/ISO report rules, the real grain-scan API wired, on-phone PDF reports and a demo Android APK built.

**Freelance Software Projects** · `2025 – Present`

- Delivered a Flutter event-management MVP for a paying client and production websites with Next.js, React and Tailwind on Vercel.

### Wins

- Team raised **₹2,00,000+** idea-phase funding, iHub Chhattisgarh (2026)
- **₹25,000** NIT Raipur seed grant (Project Chip — portable electrochemical potentiostat)
- **Winner**, Make-A-Thon (Shri Shankaracharya Institute, Bhilai)
- **NASA Space Apps nominee**, NIT Raipur
- **i-Hub SSIP Cycle 2** application submitted, Dec 2026 (Iko - eye-controlled AR glasses)
- Participant - ISTEX (MANIT Bhopal), CodeUtsava 9.0, Climathon

<img src="assets/ch6.png" alt="Chapter 6 — To Be Continued" width="100%" />

## Chapter 6: TO BE CONTINUED...

| FIND ME | LINK |
|---|---|
| **LinkedIn** | [linkedin.com/in/deepankar-gupta-52b254319](https://www.linkedin.com/in/deepankar-gupta-52b254319) |
| **Email** | [varungupta010307@gmail.com](mailto:varungupta010307@gmail.com) |
| **GitHub** | [github.com/DeepannkarGupta0](https://github.com/DeepannkarGupta0) |
| **YouTube** | [Kal Se Better · @deepannkargupta](https://www.youtube.com/@deepannkargupta) |
| **Threads / Instagram** | [@kal.se.bettter](https://www.threads.com/@kal.se.bettter) |
| **X** | [@vrun00](https://x.com/vrun00) |

> **Open to:** remote part-time projects, AI/LLM full-stack work and paid trial tasks.
>
> **Next chapter:** whatever I break and rebuild tomorrow.

<sub>Vol. 01 · 2026 edition · manga art drawn in HTML/CSS and rendered with headless Chrome</sub>
