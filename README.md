# 🧠 3+1 Topological Seam AI Memory Engine

[![GitHub License](https://img.shields.io/github/license/333universe/3plus1-ai-seam-memory)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Unit Tests](https://img.shields.io/badge/tests-passing-success.svg)](tests/)

An advanced, production-grade episodic memory compression and safety-guardrail engine for LLM-driven agents. The engine models the trajectory of conversational states using a **3+1 Conserved Barycentric Simplex**, enforcing strict memory limits and reliable, latency-minimized factual grounding without suffering from context-bloat or sliding-window forgetting.

---

## 🔮 Core Architecture Overview

In standard retrieval-augmented setups, conversational context grows unbounded ($O(N)$), causing severe attention dilution (the model "forgets" initial system rules) and unpredictable latency. 

Our system maps every input, context snippet, and agent thought onto a conserved $3$-dimensional simplex inside a $4$-dimensional vector space governed by the following mathematical conservation law:

$$E + B + C + O = 1.0000$$

Where:
- **$E$ (Epistemic Grounding)**: Factual context density pulled from verified databases.
- **$B$ (Behavioral Constraints)**: Explicit system limits, structural rules, or safety guardrails.
- **$C$ (Cognitive State)**: The generated reasoning token sequence.
- **$O$ (Observer Damping)**: Permanent stabilizer constant ($O = 0.0001$).

By forcing the coordinates to sum strictly to $1.0000$, any growth in active dialogue ($C$) triggers automated context compression in the other fields to prevent memory saturation.

---

## 🛠️ Main Components

1. **MetaContextStore (`ai_adapter/meta_context_store.py`)**:
   * Implements multi-scale episodic memory.
   * Groups old turns into highly condensed **Depth-2 Meta-Blocks**.
   * Employs **Shock-Constraint Pinning** to lock critical behavioral boundaries ($B$) in working memory.

2. **VoidRAGGate (`ai_adapter/void_rag_gate.py`)**:
   * Evaluates prompts before calling the LLM to identify any **H2 Epistemic Voids** (factual deficits where $E$ drops too low).
   * Automatically blocks ungrounded prompts and formulates retrieval queries to fetch missing knowledge dynamically.

3. **DriftMonitor (`ai_adapter/drift_monitor.py`)**:
   * Audits agent thoughts and triggers an auto-stabilizing guardrail whenever the trajectory shears off grounding anchors.

---

## 🚀 Getting Started

### 1. Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/333universe/3plus1-ai-seam-memory.git
cd 3plus1-ai-seam-memory
pip install -q google-genai
```

### 2. Run Foundation Unit Tests
Ensure the mathematical engine properties are preserved perfectly across all adapters:
```bash
python -m unittest discover -s tests -v
```

### 3. Run Memory Retention Benchmarks
To observe the retention differences under heavy, multi-turn workloads:
```bash
python benchmarks/run_memory_retention.py
```

### 4. Run Live AI Agent Loop Demo
To run the live conversational agent guided by the engine (can run locally with a mock dry-run or securely using your Gemini API Key in Google Colab Secrets):
```bash
python examples/live_agent_demo.py
```
