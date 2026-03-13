# 🌌 SocialPilot: Enterprise Agentic Marketing Engine

> **Hyper-scalable, autonomous social media orchestration. Built for the algorithmic era.**

SocialPilot isn't just a scheduling tool; it's a production-grade, multi-agent topology designed to run your brand's digital presence on autopilot. By leveraging stateful graph routing and context-aware LLMs, it fundamentally replaces legacy marketing workflows with an AI-native engine that thinks like a CMO and executes with machine precision.

![Dashboard Preview](socialpilot_dashboard_mockup_1772870940932.png)

---

## 🔥 The Paradigm Shift in Distribution

The legacy approach to social media is dead. Fragmented tools, reactive posting, and manual context switching drain engineering and creative resources. **SocialPilot** introduces a seamless, API-first control plane powered by autonomous cognitive agents.

- **Algorithmic Arbitrage**: Real-time trend detection across social graphs to capitalize on micro-cultures before they peak.
- **Agentic Guardrails**: Robust LLM-based safety classification prevents brand misalignment and PR liabilities with zero latency.
- **Human-in-the-Loop (HITL)**: Asynchronous approval gateways ensure human oversight only when confidence thresholds demand it.
- **Self-Optimizing Growth**: Continuous feedback loops extract ROI narrative and refine agent prompts dynamically.

---

## 🏗️ Core Architecture & Topology

At the heart of SocialPilot is a **Stateful Directed Acyclic Graph (DAG)** orchestration layer. We utilize `langgraph` to manage memory, state, and complex routing across a specialized "Crew" of localized LLM agents.

### 🧠 The Specialist Crew

| Sub-Agent | Cognitive Domain | Model Infrastructure |
| :--- | :--- | :--- |
| **The Orchestrator** | Master Routing, Supervisor & Context Parsing | Claude 3.5 Sonnet |
| **Trend Analyzer** | Pattern Recognition, NLP & Vectorized Signals | GPT-4o / O1 |
| **Creative Engine** | Multi-modal Content Generation & Persona Alignment | Claude 3.5 Sonnet |
| **Safety Protocol** | Ethics, Brand Compliance & Risk Mitigation | GPT-4o |
| **Data Oracle** | Quantitative Analysis & Growth Trajectory | GPT-4o |

---

## 🚀 Ignition & Deployment

### 1. Environment Synchronization
Clone the repo and configure your deterministic environment variables:
```bash
cp .env.example .env
# Set MOCK_MODE=true for rapid local iteration without burning tokens.
```

### 2. Spin Up the Control Plane

**Backend Engine (FastAPI + CORS Middleware)**:
```bash
python -m uvicorn app.main:app --reload
```

**Intelligence Dashboard (Glassmorphism Next-Gen UI)**:
```bash
python run_dashboard.py
```

---

## 📡 Control Plane Protocols (API)

SocialPilot operates via a highly decoupled, RESTful interface designed for modern edge infrastructure.

### `POST /client/profile`
Inject a brand's DNA (tonality, psychographics, vectors). Primes the agent's semantic memory.

### `POST /run`
Trigger a full autonomous workflow invocation. Supported payload types:
- `campaign`: Full Pipeline (Discovery → Generation → Safety Protocol → Scheduling).
- `engagement`: Autonomous bidirectional response loop (DMs/Comments).
- `analytics`: Post-mortem data extraction and predictive modeling.

### `POST /approve/{id}`
The HITL override. Instantly unblock stateful agents waiting in the human approval queue.

---

## 🛠️ Stack & Infrastructure
- **Agent Orchestration**: `langgraph`
- **Sub-Agent Execution**: `crewai`
- **High-Performance API**: `fastapi`
- **Frontend Layer**: Vanilla HTML/JS with Advanced Glassmorphism CSS & Pulse Animations
- **Foundation Models**: OpenAI GPT-4o + Anthropic Claude 3.5 Ecosystem

---

**Architected & Maintained by**: Ismail Sajid — Principal AI Architect & Expert DevOps Engineer  
*"Building the foundation for AGI-driven software."*
