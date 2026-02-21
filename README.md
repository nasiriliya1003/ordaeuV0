# ORDAEU: Self-Improving Multi-Agent Architecture for Financial Assistants

## Quick Start

```bash
# 1. Create virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure API key
cp .env.example .env
# Edit .env: set OPENAI_API_KEY=your_key

# 4. (Optional) Add PDF documents for RAG
mkdir -p src/docs
# Copy financial PDF documents into src/docs/

# 5. Run the assistant
python src/main.py

# 6. Run experiments (n=5 per test case)
python experiments/run_all.py

# 7. Generate paper tables
python experiments/analyze.py

# 8. Run tests
pytest tests/ -v
```

---

## Architecture: ORDAEU Control Loop

```
User Input
    │
    ▼
┌─────────────────────────────────────────────┐
│  1. OBSERVE  – load profile, history, docs  │
│  2. REASON   – guardrail + intent routing   │
│  3. DECIDE   – build agent context          │
│  4. ACT      – invoke specialized agent     │
│  5. EVALUATE – Critic computes 5 metrics    │
│  6. UPDATE   – persist memory + adapt       │
└─────────────────────────────────────────────┘
    │
    ▼
Response → User
```

## Six Specialized Agents

| Agent | File | Responsibility |
|-------|------|---------------|
| Registration | agents/registration.py | Profile collection (state machine, no LLM) |
| Financial Planner | agents/financial_planner.py | Budgets, debt, savings, loan calculations |
| Market Research | agents/market_research.py | Affordability checks, product search |
| Monitor | agents/monitor.py | Health scores, alerts, goal tracking |
| Critic | agents/critic.py | Computes 5 evaluation metrics |
| Guardrail | agents/guardrail.py | Input validation, session integrity |

## Three-Tier Memory

| Tier | Class | Storage | Scope |
|------|-------|---------|-------|
| Ephemeral | EphemeralMemory | Python dict | Single turn |
| Short-Term | ShortTermMemory | deque(50) | Session |
| Long-Term | LongTermMemory | SQLite + ChromaDB | Persistent |

**Importance-gated persistence**: only writes scoring ≥ 0.7 go to long-term memory.

## Adaptation Engine (5 Triggers)

| Trigger | Threshold | Action | Paper Success Rate |
|---------|-----------|--------|-------------------|
| Low groundedness | < 0.7 | Query expansion | 78% |
| Tool failures | > 2 | Exponential backoff | 92% |
| High iterations | > 5 | Simplification | 100% |
| High hallucination | > 0.3 | Stricter grounding | 85% |
| Low confidence | < 0.6 | Clarification request | 94% |

## Project Structure

```
ordaeu/
├── config/config.yaml      # All thresholds and settings
├── src/
│   ├── agents/             # 6 specialized agents
│   ├── memory/             # 3-tier memory system
│   ├── orchestrator/       # ORDAEU control loop
│   ├── adaptation/         # Threshold triggers + actions
│   ├── RAG/                # ChromaDB indexer + retriever
│   ├── db/                 # SQLite helpers
│   └── utils/              # LLM factory, logger, config
├── tests/                  # TC001–TC005
├── experiments/            # run_all.py + analyze.py
└── data/                   # SQLite DB + ChromaDB (auto-created)
```

## Key Design Decisions

1. **No LLM during registration** — state machine prevents infinite loops (the HW2 failure)
2. **Shared state dict** — agents communicate through state, not direct calls
3. **Single config.yaml** — all thresholds in one place
4. **Importance-gated memory** — 60% DB size reduction vs naive persistence
5. **Cached retriever** — achieves 80.9% RAG latency reduction
