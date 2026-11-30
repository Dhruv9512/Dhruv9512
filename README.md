# Hi, I'm Dhruv 👋

I'm a Python and AI backend developer in Ahmedabad. Most of my time goes into multi-agent systems and RAG pipelines, and the part I care about is the unglamorous half: what happens when the model is unsure, when the data is messy, when a wrong answer costs someone real money.

Right now I'm an AI/ML Engineer at **Amilek Consultancy**, where I've shipped agent systems to actual clients rather than demos. Before that I worked on a live RAG SaaS at BCS Network.

Currently looking for AI/ML Engineer or Python backend roles. If you're hiring, I'd love to talk.

📫 [LinkedIn](ADD_YOUR_LINKEDIN_URL) · [Portfolio](ADD_YOUR_PORTFOLIO_URL) · dhruvsharma56780@gmail.com

---

## Things I've built

### 🏢 Digital Tenant Communication System
*Multi-agent AI ticketing for a German property manager*

A property manager was drowning in tenant emails. I built a system that reads each one, works out what it's about, finds the right property and tenant in a database of 21,000+ records, and opens the right ticket with the right tradesperson attached.

Eight classification agents live inside Zammad, plus an external matching agent that can query the property database (in-ticket agents can't). Matching runs as a cascade: email, then phone, then surname and address. If it's still ambiguous after that, a human decides. The system never guesses, which was the whole point.

Every LLM call gets logged with model, tokens and cost, and inference runs in EU-region Azure OpenAI for GDPR.

`Zammad` · `Azure OpenAI` · `Supabase` · `Microsoft Graph`

### 🤖 AI HR Assistant
*Role-aware assistant for our company HRMS* → [my-hrms-automation](https://github.com/Dhruv9512/my-hrms-automation)

Employees ask about leave, attendance and salary in plain English or Hinglish, and the assistant answers from their own data only. HR and Admin see more. It can also take actions like approving leave, but always confirms before it executes anything.

Built as a multi-agent n8n workflow with role routing, tool calling, PII redaction, and a Claude-to-Gemini fallback so a provider outage doesn't take HR offline.

`n8n` · `Multi-agent` · `Role-based access` · `PII redaction`

### 📄 DocuGyan
*Document intelligence platform* → [Backend](https://github.com/Dhruv9512/DocuGyan-Backend) · [Shared Models](https://github.com/Dhruv9512/DocuGyan-Shared-Models)

An async pipeline for making sense of messy documents. PyMuPDF handles the clean ones, vision LLMs take over on complicated layouts, and everything feeds a Corrective RAG pipeline on Milvus.

The chat layer, DocuChat, is a stateful LangGraph agent using BM25 plus dense retrieval together. Hybrid retrieval was the thing that finally stopped it from confidently inventing answers.

`Django` · `LangGraph` · `Celery` · `Milvus` · `BM25` · `Groq`

### 🗺️ Webmap
*Production RAG SaaS at BCS Network* → [webmap.network](https://webmap.network)

Worked across the document intelligence and knowledge base pipelines on a platform with real enterprise users. Built multi-model support so users could switch LLM providers without losing conversation context, plus real-time sync between user data and the AI backend. A lot of this was fixing production bugs under sprint pressure, which taught me more than any side project has.

`Django REST` · `WebSockets` · `LangChain` · `Milvus` · `Celery`

### 🔧 Mechanic Setu
*On-demand mechanics* → [Live](https://mechanicsetu.netlify.app) · [Partner app](https://setu-partner.netlify.app) · [Repo](https://github.com/Dhruv9512/Mechanic-Setu)

If your vehicle breaks down, this finds you a mechanic nearby and notifies them in real time. Two apps: one for drivers, one for partners. WebSockets for live job alerts, Celery and Redis for the background work, JWT for auth.

`Django` · `DRF` · `Django Channels` · `Celery` · `WebSockets`

---

## What I work with

AI agents are the main thing. Designing them, wiring several together into multi-agent systems, and orchestrating the whole flow so each agent does one job well and hands off cleanly to the next. Most of my work is figuring out where the boundaries between agents should sit and what happens when one of them is wrong.

I build these with LangGraph and LangChain, plus a lot of n8n for agent workflows, with RAG where they need to ground answers in real documents, and guardrails and evaluation through RAGAS and LangSmith.

Within that, three problems get most of my attention.

**Keeping it secure.** Role checks so an agent only sees what the person asking is allowed to see. PII redaction before anything reaches a model. Row-level security on the data layer, and region-pinned inference where compliance demands it.

**Keeping the API bill sane.** Logging every LLM call with agent, model, tokens and cost, so spend is visible instead of a month-end surprise. Sending cheap work to cheap models and saving the expensive ones for what genuinely needs them. Provider fallback so an outage doesn't take the system down with it.

**Making it fit the business.** Putting agents inside the tools a company already runs on, like Zammad, a CRM, a mailbox or an HRMS, instead of asking everyone to learn something new.

Underneath all of it: Python with Django, DRF and FastAPI, plus Celery and Channels for async work. I've used Milvus and Qdrant for vectors, though once you understand the retrieval side the database itself is mostly interchangeable, so I'll work with whatever a project already runs. Alongside those, MySQL, Redis, Supabase and Postgres.

Python is home, but I ship in Node and React when a project needs a frontend or a JS service. Deployed on Render, Vercel, Netlify and Supabase Edge Functions.

---

## A bit more

I'm working full-time at Amilek Consultancy while doing my MCA at Shreyarth University, where I also finished my BCA with 8.72 CGPA. Somewhere in between I take freelance work, mostly AI automation and backend builds.

Happy to talk about agent architectures, why RAG evaluation is harder than it looks, or anything you're building. My inbox is open.
