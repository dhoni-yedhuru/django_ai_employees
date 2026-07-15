# 🌬️ CoolBreeze AC — AI-Powered Customer Support System

> Build a production-ready multi-agent AI support system from scratch. Real agents. Real decisions. Real deployment.

![CoolBreeze AC Banner](https://img.shields.io/badge/CoolBreeze%20AC-AI%20Support%20System-00BFFF?style=for-the-badge&logo=wind&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![Claude](https://img.shields.io/badge/Powered%20by-Claude%20AI-D4A843?style=flat-square)
![Railway](https://img.shields.io/badge/Deploy-Railway-0B0D0E?style=flat-square&logo=railway)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## What You're Building

This is not a chatbot tutorial. This is an **autonomous AI workforce** — a fleet of AI agents that collaborate, reason, assess risk, and make decisions for a fictional AC company called **CoolBreeze AC**, running 24/7 without human intervention.

By the end, you'll have deployed a complete system that includes:

| Agent | Role |
|---|---|
| 🤖 **Maya** | Front-line support agent. Handles queries, checks orders, verifies delivery status, decides when to escalate |
| 🧑‍💼 **Manager Agent** | Reviews escalated cases, weighs evidence, makes refund decisions |
| 🔍 **Risk Agent** | Analyses fraud patterns, scores risk, delivers a verdict to the manager |
| 📚 **RAG System** | Grounds every agent in real company documents and policies — no hallucination |
| 📊 **Live Dashboard** | Streaming UI where staff monitor every agent decision in real time |
| 🚀 **Railway Deployment** | The whole system live on a public URL |

---

## System Architecture

```
Customer Query
      │
      ▼
┌─────────────┐
│    Maya     │  ◄── RAG: CoolBreeze policies, product docs, FAQs
│ Support AI  │
└──────┬──────┘
       │ Escalate?
       ▼
┌─────────────┐     ┌──────────────┐
│   Manager   │────►│  Risk Agent  │
│    Agent    │◄────│  (fraud scan)│
└──────┬──────┘     └──────────────┘
       │
       ▼
  Decision: Approve / Deny / Escalate to Human
       │
       ▼
┌─────────────┐
│    Live     │
│  Dashboard  │  ◄── Staff monitors every step in real time
└─────────────┘
```

---

## Features

### 🤖 Maya — Your AI Support Agent
- Understands natural language customer queries
- Looks up order status and delivery information
- Retrieves answers from CoolBreeze policy documents via RAG
- Decides autonomously when a case needs human-level escalation
- Hands off full context to the manager — no information lost

### 🧑‍💼 Manager Agent
- Receives escalated cases with full history
- Requests a fraud/risk assessment from the Risk Agent
- Weighs the verdict and makes a refund or resolution decision
- Produces a structured decision record for the dashboard

### 🔍 Risk Agent
- Analyses order history, customer behaviour, and patterns
- Scores fraud likelihood
- Returns a clear verdict: Low / Medium / High risk
- Feeds its assessment directly into the manager's decision flow

### 📚 RAG System (Retrieval-Augmented Generation)
- Ingests real CoolBreeze AC documents: warranty policies, return policies, product manuals, FAQs
- Chunks, embeds, and indexes them into a vector store
- Gives every agent factual, document-grounded answers
- Eliminates hallucination on policy questions

### 📊 Live Streaming Dashboard
- Real-time feed of every agent action and decision
- Staff can watch Maya, the manager, and the risk agent collaborate live
- Shows escalation reasons, risk scores, and final outcomes
- Built for actual support team use

### 🚀 Production Deployment
- Fully containerised and ready for Railway
- Environment variable configuration
- Live on a real public URL — not just localhost

---

## Tech Stack

| Layer | Technology |
|---|---|
| AI Agents | Claude API (Anthropic) |
| Agent Framework | Custom multi-agent orchestration |
| RAG / Vector Search | Embeddings + vector store |
| Backend | Python (Django) |
| Streaming | Server-Sent Events (SSE) |
| Dashboard | HTML/JS live frontend |
| Deployment | Railway |

---

## Project Structure

```
django_ai_employees/
├── dj_ai_employee_main/         # Django project config
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── orders/                      # Orders Django app
│   ├── fixtures/
│   │   ├── demo_data.json       # Sample order data
│   │   └── fraud_test_data.json # Fraud scenario test data
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py                # Order data models
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── support/                     # AI Support Django app
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── agents.py                # Maya, Manager & Risk agents
│   ├── apps.py
│   ├── event_queue.py           # SSE event streaming
│   ├── models.py                # Support case models
│   ├── tests.py
│   ├── tools.py                 # Agent tools (order lookup etc.)
│   ├── tracking_data.py         # Delivery tracking data
│   ├── urls.py
│   └── views.py
│
├── templates/                   # Django HTML templates
│   ├── support/
│   │   ├── conversation_detail.html
│   │   ├── dashboard_base.html
│   │   └── dashboard.html       # Live monitoring dashboard
│   ├── login.html
│   ├── order_detail.html
│   └── orders_list.html
│
├── .env                         # Environment variables
├── .gitignore
├── manage.py
├── Procfile                     # Railway deployment config
├── requirements.txt
└── test_claude.py               # Claude API connection test
```

---

## Quickstart

### Prerequisites

- Python 3.11+
- An [Anthropic API key](https://console.anthropic.com/)
- [Railway account](https://railway.app/) (for deployment)

### 1. Clone & install

```bash
git clone https://github.com/your-username/django_ai_employees.git
cd django_ai_employees
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:

```env
ANTHROPIC_API_KEY=your_key_here
```

### 3. Ingest company documents into the RAG system

```bash
python rag/ingest.py
```

### 4. Run the system

```bash
python manage.py runserver
```

### 5. Open the dashboard

Visit `http://localhost:8000/dashboard` to watch your agents work in real time.

---

## How the Agents Collaborate

Here's what happens when a customer submits a query:

1. **Maya receives the query** and checks the RAG system for relevant policy answers.
2. **Maya checks order status** using the customer's order ID.
3. If Maya cannot resolve it, she **escalates to the Manager Agent** with full context.
4. **The Manager Agent asks the Risk Agent** to assess the customer's account for fraud signals.
5. **The Risk Agent returns a verdict** (Low / Medium / High risk) with supporting reasoning.
6. **The Manager makes a decision**: approve the refund, deny it, or flag for a human agent.
7. **Every step streams to the dashboard** in real time.

---

## Example Agent Interaction

```
[MAYA] Customer #4821 is requesting a refund for order #CBA-9034.
       Reason: "AC unit stopped working after 3 weeks."
       Policy check → Warranty covers defects within 12 months. ✓
       Escalating to Manager with full context.

[RISK] Analysing account #4821...
       Order history: 1 previous order, no refund history.
       Risk score: LOW (12/100)
       Verdict: No fraud indicators detected.

[MANAGER] Risk verdict received: LOW.
          Warranty policy confirms coverage.
          Decision: APPROVE full refund of $349.00.
          Issuing confirmation to customer.

[DASHBOARD] ✅ Case #4821 resolved — Refund approved — 47 seconds
```

---

## Deployment on Railway

### One-click deploy

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template)

### Manual deploy

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

Set your environment variables in the Railway dashboard:

```
ANTHROPIC_API_KEY=your_key_here
```

Your system is now live at `https://your-project.railway.app`.

---

## Course Modules

This repository accompanies a step-by-step course. Each module builds on the last:

| Module | What You Build |
|---|---|
| 1 | Project setup & CoolBreeze company context |
| 2 | Maya — your first AI support agent |
| 3 | Order lookup & tool use |
| 4 | RAG system — ingesting & querying company documents |
| 5 | Escalation logic & the Manager Agent |
| 6 | The Risk Agent & fraud assessment |
| 7 | Agent collaboration & multi-agent orchestration |
| 8 | Live streaming dashboard |
| 9 | Deployment on Railway |
| 10 | Production hardening & monitoring |

---

## What Makes This Different

Most AI tutorials build demos. This builds a **system** — one that reflects how production AI agents actually work:

- **Agents specialise.** Maya handles customers. The manager makes decisions. The risk agent assesses fraud. Each has a clear role and scope.
- **Agents collaborate.** No agent works in isolation. They pass context, request assessments, and feed each other's decisions.
- **Grounded in documents.** The RAG system means agents answer from real policy documents, not hallucinated knowledge.
- **Observable.** The streaming dashboard gives staff visibility into every decision. Not a black box.
- **Deployed.** A real URL. Not just localhost.

---

## Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a pull request

---

## License

[MIT](LICENSE) — free to use, modify, and deploy.

---

## Acknowledgements

Built with [Claude](https://anthropic.com) by Anthropic. Deployed on [Railway](https://railway.app).

---

## Author

<p align="center">
  <strong>Built & Developed by Dhoni Yedhuru</strong>
</p>

---

<p align="center">
  <strong>CoolBreeze AC</strong> — <em>Keeping customers cool, automatically.</em>
</p>
