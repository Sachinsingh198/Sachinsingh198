<div align="center">

<img src="https://drive.google.com/uc?export=view&id=1yRg8j-rQSe0tiGsIJJR5z-lWgwCTVCFl" alt="Sactus profile banner" width="100%" />

# 👨‍💻 Sactus

**B.Tech CSE Student · AI Systems Builder**
Python · React · LangGraph · RAG · Voice AI · Multilingual NLP

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=2EA043&center=true&vCenter=true&width=700&lines=Building+AI+for+Hindi+%26+Garhwali+speakers;Enterprise-grade+RAG+with+LangGraph+%26+Guardrails;Voice-first+healthcare+for+rural+Uttarakhand;Always+shipping%2C+always+learning)](https://github.com/Sachinsingh198)

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sachinsingh198)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sachinsinghfarshwan1234@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sachin-singh-155883287/)
![Profile Views](https://komarev.com/ghpvc/?username=Sachinsingh198&label=Profile%20Views&color=2EA043&style=for-the-badge)

![Open to Collaborate](https://img.shields.io/badge/🤝_Collaborations-Open-FF8C00?style=flat-square)
![Learning](https://img.shields.io/badge/📚_Learning-Active-DC143C?style=flat-square)
![Location](https://img.shields.io/badge/📍_Uttarakhand,_India-2EA043?style=flat-square)

[👋 About](#-about-me) · [🚀 Projects](#-featured-projects) · [🛠️ Stack](#️-tech-stack) · [📊 Stats](#-github-stats) · [🗺️ Roadmap](#️-roadmap) · [🤝 Contact](#-lets-build-something-together)

</div>

---

## 👋 About Me

I build AI for people that mainstream software often overlooks, starting with the Hindi and Garhwali-speaking communities of Uttarakhand's Garhwal Himalaya. I'm a B.Tech CSE student at the **Institute of Technology, Gopeshwar** (VMSB Uttarakhand Technical University), and I care about systems that are useful, culturally grounded, tested and observable.

- 🩺 **Now building:** Project Sanjeevani, an AI health triage platform for rural communities
- 🧠 **Also working on:** an enterprise-grade RAG system with guardrails and observability
- 🎙️ **Exploring:** Indic-language speech AI (multilingual STT/TTS and voice consultation flows)
- 📚 **Learning:** advanced RAG patterns, system design
- 🤝 **Open to:** collaborations, especially in Indic-language AI and open source
- 📫 **Reach me:** [email](mailto:sachinsinghfarshwan1234@gmail.com) or [LinkedIn](https://www.linkedin.com/in/sachin-singh-155883287/)

---

## 🚀 Featured Projects

### ⭐ Sanjeevani: AI Rural Health Triage
*Healthcare that speaks your language.*

My capstone project: an AI-powered rural health advisory and triage platform for **Hindi and Garhwali-speaking communities**.

- 🗣️ **Multilingual voice consultation** in Hindi and Garhwali
- 🩺 **LangGraph triage logic** backed by a Qdrant RAG knowledge base
- 👥 **Three roles:** patients, ASHA (community health) workers, and admins
- 🌿 **Ayurvedic remedy suggestions**, eye screening, and offline patient logging
- 🎨 **Himalayan design system:** deodar-pine green, aipan-art ochre CTAs, mountain-ridge motifs, tilak-style triage badges

```mermaid
flowchart LR
    A[🎙️ Voice input<br/>Hindi / Garhwali] --> B[STT]
    B --> C[🧭 LangGraph triage]
    C <--> D[(📚 Qdrant<br/>knowledge base)]
    C --> E[🩺 Triage tier +<br/>advice]
    E --> F[🔊 TTS response]
```

![React](https://img.shields.io/badge/-React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/-Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/-Tailwind_v4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![LangGraph](https://img.shields.io/badge/-LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Qdrant](https://img.shields.io/badge/-Qdrant-DC244C?style=flat-square)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)

[**→ Explore the repo**](https://github.com/Sachinsingh198/Sanjeevani)

---

### 🧠 Enterprise-Grade RAG Application
A modular RAG system engineered for reliability rather than demos.

- 🔀 **LangGraph orchestration:** planner → retriever → responder pipeline with explicit state
- 🛡️ **NeMo Guardrails + Colang:** custom `self_check_input` rail that blocks off-topic queries
- 🌐 **Portkey AI gateway** in front of Groq-hosted `gpt-oss-20b`
- 📚 **Qdrant** vector store with Gemini and FastEmbed embeddings
- 🔭 **Observability** with Logfire and LangSmith

```mermaid
flowchart LR
    Q[User query] --> G{🛡️ Guardrails}
    G -- off-topic --> X[Blocked]
    G -- allowed --> P[Planner] --> R[Retriever] --> S[Responder]
    R <--> V[(Qdrant)]
    S --> A[Answer]
```

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/-LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![NeMo](https://img.shields.io/badge/-NeMo_Guardrails-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Qdrant](https://img.shields.io/badge/-Qdrant-DC244C?style=flat-square)
![Groq](https://img.shields.io/badge/-Groq-F55036?style=flat-square)
![Portkey](https://img.shields.io/badge/-Portkey-000000?style=flat-square)
![Logfire](https://img.shields.io/badge/-Logfire-E520E9?style=flat-square&logo=pydantic&logoColor=white)

[**→ Explore the repo**](https://github.com/Sachinsingh198/EnterpriseGradeRagApplication)

---

### More projects

| Project | What it is | Stack |
| --- | --- | --- |
| 🎥 [**Custom Video Broadcaster**](https://github.com/Sachinsingh198/Custom-Video-Broadcaster) | <!-- TODO: one line on what it does and how viewers connect --> Custom-built video broadcasting project | JavaScript · HTML · CSS |
| 🔐 [**TrustSnare**](https://github.com/Sachinsingh198/TrustSnare) | <!-- TODO: one line on what TrustSnare does --> Security-focused project | Python |

---

## 🛠️ Tech Stack

| | |
| --- | --- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind_v4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white) |
| **AI / LLM** | ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![NeMo Guardrails](https://img.shields.io/badge/NeMo_Guardrails-76B900?style=flat-square&logo=nvidia&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![Portkey](https://img.shields.io/badge/Portkey-000000?style=flat-square) ![Gemini](https://img.shields.io/badge/Gemini_Embeddings-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) |
| **Observability & tools** | ![Logfire](https://img.shields.io/badge/Logfire-E520E9?style=flat-square&logo=pydantic&logoColor=white) ![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) |

---

## 📊 GitHub Stats

<div align="center">

<img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=Sachinsingh198&show_icons=true&theme=tokyonight&hide_border=true" />
<img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sachinsingh198&layout=compact&theme=tokyonight&hide_border=true" />

<img alt="GitHub streak" src="https://streak-stats.demolab.com?user=Sachinsingh198&theme=tokyonight&hide_border=true" />

</div>

---

## 🎨 How I Build

| Principle | In practice |
| --- | --- |
| 🏔️ **Local context first** | Interfaces, colour and imagery drawn from Garhwali culture |
| 🗣️ **Voice over text** | Voice-first flows for users who may not read or type comfortably |
| 🛡️ **Safe by design** | Guardrails and triage tiers so AI never over-reaches in health contexts |
| 🔭 **Observable systems** | If I can't trace it, I can't trust it |

---

## 🗺️ Roadmap

- [ ] 🎙️ Upgrade Sanjeevani's voice stack for natural Hindi & Garhwali TTS/STT
- [ ] 🌐 Automatic language detection and better Garhwali conversational support
- [ ] 🎨 Roll the Himalayan design system across every page
- [ ] 🧪 Harden the RAG app: guardrails, evals, and production observability
- [ ] 🤝 Contribute to open source in the Indic-language AI space

<details>
<summary><b>🧩 Current focus map</b></summary>

```mermaid
graph TB
    A[💻 Current Work] --> B[AI & Machine Learning]
    A --> C[Web Development]
    A --> D[Language Tech]

    B --> B1[🧠 Agentic RAG with LangGraph]
    B --> B2[🛡️ Guardrails & Observability]
    B --> B3[🩺 Health Triage Logic]

    C --> C1[⚛️ React 19 + Vite Apps]
    C --> C2[🎨 Design Systems]

    D --> D1[🎙️ Hindi / Garhwali Voice AI]
    D --> D2[🌐 i18n & Translation]

    style A fill:#2EA043,color:#fff
    style B fill:#FF6B6B,color:#fff
    style C fill:#4ECDC4,color:#fff
    style D fill:#FFD93D,color:#000
```

</details>

---

## 🤝 Let's Build Something Together

If you work on Indic-language AI, voice interfaces, healthcare tech for underserved communities, or reliable RAG systems, I'd love to talk.

[![Email](https://img.shields.io/badge/Say_Hello-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sachinsinghfarshwan1234@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sachin-singh-155883287/)
[![GitHub](https://img.shields.io/badge/Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sachinsingh198)

<div align="center">

### 🌟 *"Build things that matter to the people closest to you, then make them work everywhere."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20,24,25&height=120&section=footer" width="100%" alt="" />

</div>
