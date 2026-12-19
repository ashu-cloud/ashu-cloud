<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=190&section=header&text=Ashu%20Panchal&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Backend%20%C2%B7%20Distributed%20Systems%20%C2%B7%20Real-Time%20AI&descAlignY=60&descSize=19&animation=fadeIn" width="100%"/>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashu-panchal-24b5bb189/)
[![LeetCode](https://img.shields.io/badge/LeetCode_1834-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/AshuPanchal/)
[![CodeChef](https://img.shields.io/badge/CodeChef_3%E2%98%85_1635-5B4638?style=for-the-badge&logo=codechef&logoColor=white)](https://www.codechef.com/users/ashu_cloud_29)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ashupanchal8360@gmail.com)

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=800&color=A78BFA&center=true&vCenter=true&multiline=false&repeat=true&width=640&height=44&lines=Backend+%26+Distributed+Systems+%7C+Go+%C2%B7+Kafka+%C2%B7+Redis;Real-Time+Voice+AI+%26+Speculative+RAG+Pipelines;Prev.+Backend+Intern+%40+Credes+%7C+B.Tech+IT+'27" alt="Typing SVG" />

</div>

---

### 👋 About Me

- **Focus:** Production backend engineering, distributed systems, and low-latency AI/RAG infrastructure (`Go`, `Python`, `TypeScript`, `Kafka`, `Redis`, `PostgreSQL`).
- **Education:** B.Tech in Information Technology @ JSS Academy of Technical Education, Noida (`2023–2027`) ·
- **Problem Solving:** **`1,000+`** DSA problems solved in C++ · LeetCode Peak **`1834`** (Top 6.5% globally) · CodeChef **`1635` (3★)**
- **Open To:** Software Engineering Internships & 2027 New Grad SWE Roles (Backend, Distributed Systems, Applied AI/Infrastructure) · Relocation across India (`ashupanchal8360@gmail.com`).

---

### 💼 Experience

#### **Credes** — Backend Developer Intern *(May 2026 – Nov 2026 · Remote)*
- **Security & Testing:** Identified a critical RS256 JWT algorithm-confusion flaw (HMAC public-key downgrade); built a **Testcontainers E2E security suite** surfacing **9 vulnerabilities & 2 functional bugs** across 5 production Go microservices pre-deployment.
- **Database Hardening:** Audited Supabase architecture and patched a severe **Row Level Security (RLS)** flaw exposing core promotion tables to unauthorized `DELETE` operations via the public anon key.
- **Distributed Dispatch & Scheduling:** Engineered a **60s bounded dispatch FSM** across 3 microservices (`Redis GEORADIUS`, 30s soft-holds, atomic gRPC `ReserveWorker`), achieving **zero orphaned matches** under concurrent load.
- **State Transitions & Routing:** Built an atomic worker deactivation cascade resolving **6 cross-entity transitions** in one server call and a Haversine multi-hub scheduling algorithm across up to 4 hubs, cutting unserviceable assignments by **60%** in the Delhi NCR pilot.

---

### 🚀 Featured Systems & Projects

#### 🎙️ [VoxAssess](https://interview-platform-pink.vercel.app/) — Real-Time Voice AI & RAG Platform &nbsp; [![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=flat-square&logo=vercel&logoColor=white)](https://interview-platform-pink.vercel.app/)
`Go` · `TypeScript` · `Next.js` · `WebSockets` · `pgvector` · `Redis` · `PostgreSQL` · `Deepgram` · `ElevenLabs`
- **Streaming Voice Agent (Go):** Piped LLM output directly into sentence-level TTS, cutting first-audio latency from **`754 ms → 274 ms` (2.8x faster)** across 20 controlled trials.
- **Speculative RAG Pipeline:** Embedded live speech in real time and preloaded `pgvector` context into Redis before the user finished speaking, slashing retrieval latency from **`45.4 ms → 0.6 ms`**.
- **Agent Safety & Evaluation:** Architected adaptive follow-up planning with voice barge-in handling and a **5-way parallel LLM-as-a-Judge** pipeline (`5x` faster) on a PostgreSQL transactional outbox with citation grounding to block **100% of hallucinated quotes**.

#### ⚙️ [DeployHub](https://github.com/ashu-cloud/Deployhub) — Automated Cloud Deployment Platform
`Python` · `FastAPI` · `Kafka` · `Redis` · `PostgreSQL` · `Docker` · `AWS S3` · `Caddy` · `PgBouncer`
- Architected a **5-microservice** deployment platform via Kafka choreography, running untrusted GitHub builds inside isolated Docker sandboxes (`512 MB RAM / 1 CPU`).
- Eliminated duplicate builds across **16 concurrent webhook replays** using HMAC-SHA256 verification, atomic Redis delivery-ID claims, and per-project build locks (verified exactly 1 queued build).
- Protected PostgreSQL under **`500–2,000` concurrent requests** via PgBouncer pool isolation and enabled **`200–500 ms` instant rollbacks** using immutable S3 artifacts.

#### 🚕 [UrbanPrime](https://github.com/ashu-cloud/Urban-prime) — Real-Time Ride-Hailing Microservices
`Go` · `gRPC` · `Protobuf` · `Redis` · `PostgreSQL` · `Centrifugo` · `APISIX` · `OSRM` · `Stripe` · `Docker`
- Sustained **`1,667` GPS updates/sec at `24 ms` P95 latency** across `5,000` drivers by streaming gRPC location updates through in-memory Redis and Centrifugo WebSockets with zero DB writes.
- Prevented stranded charges and stuck trips across **6 Go microservices** via a distributed Saga that rolls back Stripe holds and driver assignments on failure.
- Guaranteed zero lost trip events during crashes with automatic recovery and **Dead-Letter Queue (DLQ)** routing on Redis Streams.

#### Other Notable Builds
- **[TradePulse](https://github.com/ashu-cloud/trading-core-backend)** ([Live](https://trading-core-frontend.onrender.com/auth)): Fintech trading platform (`Node.js`, `Express`, `React`, `MongoDB`, `WebSockets`) with a 4-state order FSM, ACID double-entry ledger, and ~80% fewer external API calls via caching.
- **[Postly](https://github.com/ashu-cloud/Postly--ai-publishing-system-backend-)** ([Live API](https://postly-ai-publishing-system-backend.onrender.com)): Async AI publishing engine (`BullMQ`, `Redis`, `PostgreSQL`, `GPT-4o`, `Claude`) cutting latency from `2000 ms → 400 ms (-80%)` with dual-LLM failover.
- **[PrepPath](https://github.com/ashu-cloud/PrepPath)** ([Live](https://www.prep-pathlearning.me/)): AI learning platform (`Next.js`, `PostgreSQL`, `Drizzle`, `Gemini`, `Groq/LLaMA`) with NDJSON streaming and provider failover.
- **[PanelPilot](https://github.com/ashu-cloud/PanelPilot)**: Browser automation agent (`FastAPI`, `Playwright`, `browser-use`, `Groq`) with 32 deterministic offline tests.

---

### 🛠️ Technical Skills

| Category | Technologies |
| :--- | :--- |
| **Languages** | `Golang` `Python` `TypeScript` `JavaScript` `C++ (OOP)` `SQL` |
| **Backend & Systems** | `Go (Gin)` `FastAPI` `Node.js` `Express.js` `gRPC + Protobuf` `REST` `WebSockets` `Kafka` `Redis Streams` `Casbin RBAC` |
| **Databases & Caching** | `PostgreSQL` `PostGIS` `MongoDB` `Redis` `Drizzle ORM` `Prisma` `SQLAlchemy` `PgBouncer` `ACID Transactions` |
| **AI & Voice** | `Deepgram` `ElevenLabs` `pgvector (RAG)` `Groq` `OpenAI` `Claude` `Gemini` `LLM Evaluation` `Async Pipelines` |
| **Frontend** | `React.js` `Next.js` `Shadcn UI` `SWR` `SSR & Optimization` |
| **Infra & DevOps** | `Docker` `AWS S3` `GitHub Actions CI/CD` `Caddy` `APISIX` `Centrifugo` `Linux` `Git` `Vercel` |
| **Core CS** | `DSA` `System Design` `Distributed Systems` `OOP` `Operating Systems` `Computer Networks` |

---

### 📊 GitHub Activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=ashu-cloud&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=A78BFA&icon_color=A78BFA&text_color=C9D1D9&include_all_commits=true&count_private=true" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ashu-cloud&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=A78BFA&text_color=C9D1D9&langs_count=8" height="165"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=ashu-cloud&bg_color=0D1117&color=A78BFA&line=A78BFA&point=ffffff&area=true&hide_border=true&area_color=A78BFA" width="95%"/>

</div>

---

<div align="center">

**Ashu Panchal** · Delhi, India (Open to Relocation)  
📩 **ashupanchal8360@gmail.com** · 🔗 [LinkedIn](https://www.linkedin.com/in/ashu-panchal-24b5bb189/)

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=ashu-cloud&style=for-the-badge&color=A78BFA&label=PROFILE+VIEWS)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=110&section=footer" width="100%"/>
