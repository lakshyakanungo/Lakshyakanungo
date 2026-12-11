# Hi there, I'm Lakshya Kanungo 👋

I am a **Full Stack AI Engineer** building end-to-end production applications along with the AI features inside them: agents, retrieval pipelines, and the evals that check they work.

I enjoy deep-diving into performance bottlenecks, and I give LLM features the same care as the rest of the system: **measured, observable, and tested**.

---

### 🤖 What I'm Focusing On these days...

* **Agentic Development:** Designing tool-using agents and multi-step reasoning flows with function calling, structured outputs, guardrails, and human-in-the-loop checkpoints. I also use AI coding agents in my daily workflow, with spec-first prompts, small reviewable diffs, and tests as the safety net.
* **AI Workflow Automation:** Turning repetitive engineering and business processes into reliable LLM pipelines, with retries, fallbacks, background jobs, and clear handoffs between deterministic code and model calls.
* **Retrieval-Augmented Generation (RAG):** Building ingestion → chunking → embedding → retrieval → generation pipelines, tuning chunking strategies, hybrid search, and reranking, and grounding answers with source citations.
* **Evals & Quality:** Building golden datasets, LLM-as-judge scoring, and regression suites so prompt or model changes are checked against evidence, not gut feel. I also track latency, token cost, and retrieval quality alongside correctness.

### 🛠️ Toolbox

| Area | Tools |
| --- | --- |
| **Languages** | Ruby, Java, Python, JavaScript, TypeScript, SQL |
| **Backend** | Ruby on Rails, Spring Boot, FastAPI, PostgreSQL, Sidekiq / background jobs |
| **Frontend** | React.js, streaming UIs, Markdown rendering |
| **AI / LLM** | Claude Code, Codex, LLM APIs, embeddings, tool / function calling, structured outputs, LangChain, MCP |
| **Retrieval** | Pinecone, Supabase (pgvector), hybrid search, reranking |
| **Cloud** | AWS (Lambda, EC2, EventBridge), Docker, Grafana |
| **Quality** | Eval datasets, LLM-as-judge, prompt regression tests, tracing & cost monitoring |

---

### 🧪 Featured Projects

#### 📂 [HackerNews RAG Application](https://github.com/lakshyakanungo/hackernews-rag-app)
An AWS-hosted retrieval-augmented generation pipeline that scrapes, indexes, and queries Hacker News articles.
* **Stack:** React.js, Ruby on Rails, AWS Lambda, Supabase, Pinecone
* **Pipeline:** Serverless scraping → chunking & embedding → vector search in Pinecone → grounded generation
* **Key Feature:** Streams structured, Markdown-formatted AI responses with inline source citations, so every answer can be traced back to the articles it came from.

#### 📂 [Content Publishing Platform](https://github.com/lakshyakanungo/content-management-platform)
A robust CMS designed for seamless editorial workflows.
* **Stack:** React.js, Ruby on Rails, PostgreSQL
* **Key Feature:** Full article versioning with instant rollbacks, scheduled posting, and automated URL redirection.

---

### 🔭 Currently Exploring

* Multi-agent orchestration and agent memory patterns
* Running evals in CI to catch prompt and model regressions before they ship
* Cutting LLM latency and cost with caching, smaller models, and smarter retrieval

---

### 🤝 Connect with Me

* 💼 [LinkedIn](https://www.linkedin.com/in/lakshyakanungo/)
* 🌐 [Portfolio](https://lakshya-kanungo.netlify.app/)
* 📧 [lakshyaislearning@gmail.com](mailto:lakshyaislearning@gmail.com)
