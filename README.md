# Hi, I'm Al Muhammed Yazeen 👋

**AI Systems Engineer · Backend & Distributed Systems** — Kochi, India

I build production multi-tenant SaaS, agentic LLM workflows (LangGraph, MCP) and event-driven microservices (gRPC, Kafka, SQS). I've shipped **three live products** and care about the unglamorous parts: concurrency, latency, observability and evals.

🟢 **Open to AI Engineer / Backend Engineer roles** · [Email](mailto:yazeen.dev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yazeen-gp-69b321255) · [Live: Schedulux](https://app.schedulux.xyz) · [Live: Nurons](https://nurons.me)

---

## 🚀 Featured Projects

### ⚡ [Schedulux](https://github.com/cjmatrix/Schedulux) — No-code multi-agent AI booking builder · [Live](https://app.schedulux.xyz)
**What it is:** a platform that lets a dentist, salon, auto shop or hotel owner put an AI booking and customer-support agent on their website without writing code. They paste their site URL (or describe the business), refine the agent by chatting with an AI architect, test it in a sandbox, and go live with one `<script>` tag. The deployed agent doesn't just answer questions: it checks availability, holds slots, verifies customers by SMS OTP and books real appointments.

- **Architecture:** 7 NestJS + Python microservices over gRPC (<20ms), Kafka and SQS + Lambda; Crawl4AI with a Redis Claim Check to get around the 256KB SQS limit.
- **Agents:** two LangGraph systems, a builder (RFC 6902 delta patching, human-in-the-loop) and a parallel fan-out runtime with 10 gRPC MCP tools, TOON serialization (~60% fewer tokens), <5ms fast-paths and Gemini → Groq failover.
- **Correctness:** no double-booking, via Redis Lua slot locks, pure-write MongoDB transactions and unique indexes.
- **Performance:** P95 cut from **2,466ms to ~150–250ms** at 100 VUs on 2 vCPU, with public and admin gateways isolated.
- **Observability and evals:** OpenTelemetry tail-based sampling (100% of errors kept) into OpenSearch and Grafana; RAGAS evals in LangSmith (~0.89 precision and recall); zero-secret K3s + Terraform GitOps with Doppler.

`NestJS` `Python` `LangGraph` `FastMCP` `gRPC` `Kafka` `SQS` `MongoDB` `Redis` `Qdrant` `K3s` `Terraform`

### 🧠 [Nurons](https://github.com/cjmatrix/Dendrite) — AI-native cognitive workspace · [Live](https://nurons.me)
**What it is:** a study and knowledge workspace for students, researchers and engineers. Users upload PDFs and books and chat with an AI that answers from their own sources, branch off tangent chats that inherit the parent's context, follow visual learning roadmaps, and turn any answer into a spaced-repetition flashcard so it actually sticks. Entire folder setups can be shared with one link.

- **Hybrid RAG:** semantic chunking, dense + BM25, LlamaParse OCR and Voyage AI reranking, with a two-tier Redis + Qdrant semantic cache (>0.90 similarity) that cuts external search calls.
- **Memory:** a 5-tier system covering branch-aware history, rolling summaries, triple-collection Qdrant RAG, background user profiling and SM-2 spaced-repetition flashcards.
- **Reliability:** Transactional Outbox across MongoDB and Qdrant, 3 isolated BullMQ worker pools, magic-byte validation, prompt guardrails, Paddle billing, Prometheus/Loki/Grafana.

`Node.js` `React` `Qdrant` `BullMQ` `Redis` `Gemini` `Voyage AI` `AWS`

### 🖥️ [NexGen PC Builder](https://github.com/cjmatrix/Nexgen-PC-builder) — AI e-commerce platform · [Live](https://nexgenpc.xyz)

**What it is:** a full-stack online store for PC hardware with a custom PC builder. Users browse components, assemble a build, ask AI for a budget build that is checked for compatibility, and pay with PayPal. It also has wallets, coupons, referrals, order tracking and an admin panel.

- Gemini paired with a rule-based validator to generate budget PC builds free of socket, TDP and clearance conflicts.
- Overselling prevented at checkout with MongoDB transactions, Redis Pub/Sub, SSE order streaming and BullMQ workers.

`Node.js` `React 19` `MongoDB` `Redis` `BullMQ` `Gemini`

---

## 🛠️ Tech I Work With

| | |
|:--|:--|
| **AI / LLM** | LangGraph, MCP (FastMCP), Hybrid RAG, Cross-Encoder Reranking, RAGAS, LangSmith, Voyage AI, Gemini, Groq, Guardrails |
| **Backend** | Node.js, NestJS, Express, Python (AsyncIO), gRPC / Protobuf, Kafka, AWS SQS + Lambda, BullMQ, Redis, SSE |
| **Architecture** | Clean Architecture, DDD, CQRS, Transactional Outbox, Multi-Tenancy, RBAC, OAuth 2.0, Circuit Breakers |
| **Data** | MongoDB, PostgreSQL, Qdrant, OpenSearch, Redis |
| **Cloud / DevOps** | AWS (EC2, S3, CloudFront, SQS, Lambda), Docker, Kubernetes (K3s, HPA, KEDA), Terraform, GitHub Actions |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Loki, k6 |
| **Frontend** | TypeScript, React 19, TanStack Query, Redux Toolkit, Zustand, Tailwind |

---

## 🎓 Currently

**Full-time software engineering program @ [Brototype](https://www.brototype.com), Kochi** (Oct 2025 – Present)
An intensive, hands-on program where learning means shipping real projects, with weekly task reviews. I use it to go deep on AI and distributed systems, which is where Schedulux and Nurons came from:

- Multi-tenant Clean Architecture/DDD services with strict tenant isolation, heavy work moved to async Kafka / SQS / BullMQ pipelines
- Deployed on AWS with Docker, K3s, Terraform and GitHub Actions, autoscaled with HPA and KEDA
- k6 load tests with OpenTelemetry, Prometheus and Grafana to find and remove tail-latency bottlenecks

**B.Tech, Computer Science & Engineering** — Government College of Engineering Kannur (2025)

---

## 📫 Let's talk

Hiring for an AI or backend role, or want to talk agents, RAG or distributed systems? Email me at **yazeen.dev@gmail.com** or message me on [LinkedIn](https://www.linkedin.com/in/yazeen-gp-69b321255).
