# Assignment Gamma (Agentic AI, AI4015)

| Question | File | What it is |
|---|---|---|
| Q1 (CLO3) | `Q1_Class_Activity_Solutions.pdf` | Worked solutions of Class Activities 1.3 (MCP) and 1.4 (A2A) |
| Q1 (CLO3) | `Q1_Activity_1_and_2_Solutions.pdf` | Worked solutions of Activity 1 (Class Activity 2: LoRA, TrafficMind.AI) and Activity 2 (traffic agents, attention) |
| Q2 (CLO4) | `Q2_Activity_1_LoRA_TrafficMind.ipynb` | Activity 1 in code: LoRA forward pass, memory, gradient step with gradient check, TrafficMind.AI parameters and memory, evaluation and guardrail harness |
| Q2 (CLO4) | `Q2_Activity_2_Traffic_Agents_Attention.ipynb` | Activity 2 in code: simple reflex vs model-based agents, global state-space form, self-attention |
| Q2 (CLO4) | `Q2_Activity_1.3_MCP_SmartCity.ipynb` | Activity 1.3 in code: analytical model, asyncio MCP client/server simulation, Gantt chart, Monte Carlo check |
| Q2 (CLO4) | `Q2_Activity_1.4_A2A_Airport.ipynb` | Activity 1.4 in code: analytical model, asyncio A2A agents (JSON-RPC, tasks, retries), Q8 case enumeration, Monte Carlo check |
| Q3 (CLO4) | `Q3_Local_Market_Monitoring_LangGraph.ipynb` | Multi-agent local market monitoring system (LangGraph, RAG, Qwen3 via Ollama, memory, inter-agent messages) with evaluation |
| Q3 (CLO4) | `Q3_Workflow_and_Results_Report.pdf` (+ `.html`) | Workflow diagram, design, and comparison of results |

All five notebooks are saved with their outputs; they ran without errors.

## Requirements to re-run

- Python 3.12, plus: `numpy pandas matplotlib scipy scikit-learn rank-bm25 nbformat`
- Q3: `langgraph==1.3.1 langgraph-sdk==0.4.15 langsmith==0.16.10 langchain-core langchain-ollama`
- Q3 LLM: [Ollama](https://ollama.com) with `ollama pull qwen3:1.7b`. Without it, the notebook falls back to rule-based logic for the LLM steps.
- Run time: Q2 notebooks take a few seconds each. Q3 takes about 2 minutes (longer the first time Ollama loads the model).

The Q3 data is synthetic, with injected incidents, and the tool latencies are simulated. See section 7 of the report.
