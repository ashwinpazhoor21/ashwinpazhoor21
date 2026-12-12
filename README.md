# Ashwin Pazhoor

Software engineer at IBM and Master of Computer Science student at the University of Illinois Urbana-Champaign.

At IBM I build LLM agent systems for enterprise operations: multi-agent orchestration with LangGraph, tool routing over MCP and REST, retrieval, and the evaluation that decides whether an agent is ready to ship. Before that I interned on IBM i performance, working on low-level C in the operating system and on Python infrastructure for benchmarking IBM Power systems.

On my own time I build search and data systems end to end, and I try to finish them properly: tests, CI, a write-up, and results that can be reproduced from the repository.

## Selected projects

### [CodeLocator](https://github.com/ashwinpazhoor21/Code-Locator)

Given a bug report, ranks the files of a Python repository by how likely they are to need the fix. It fuses BM25 over code-aware tokens with code embeddings using reciprocal rank fusion. On 150 real issues from SWE-bench Lite, the hybrid puts the right file in the top 10 for 90% of them, 7 to 11 points above keyword search at every cutoff. It ships as a CLI, a Python API and a web app, with an incremental index and every result table reproducible from saved runs.

Python · PyTorch · sentence-transformers · Streamlit

### [StreetFill](https://github.com/ashwinpazhoor21/StreetFill)

Tracks which streets in a city you have run and plans loop routes over the ones you haven't. A pipeline builds a SQLite street pack from OpenStreetMap and USGS elevation, a matcher snaps noisy Apple Health GPS traces to street segments, and a route generator searches a weighted graph for loops within 5% of a target distance. Standard-library Python with 398 tests in CI; the iPhone app will be ported from it.

Python · SQLite · OpenStreetMap · GitHub Actions

### [FocusOS](https://github.com/ashwinpazhoor21/FocusOS)

A macOS menu bar app that samples the frontmost application, rebuilds the day into focus sessions in a local SQLite database, and reports the longest focus block, context switches and the split between deep work, shallow work and distraction.

Swift · AppKit · SwiftUI · SQLite

## Background

- **IBM.** Software Engineer, 2026 to present. Software Engineering Intern, 2025.
- **University of Illinois Urbana-Champaign.** Master of Computer Science, expected 2027. Artificial intelligence, machine learning and distributed systems.
- **University of California, Santa Cruz.** B.S. Computer Science, 2026.
- **Tech4Good Lab, UC Santa Cruz.** AI/ML research, 2024. LLM evaluation pipelines and retrieval-augmented systems.
- **NASA.** Systems Engineering Intern, 2024. Simulation-based modeling and validation.

## Skills

| Area | What I work with |
|---|---|
| **Languages** | Python, C, C++, Swift, JavaScript, TypeScript, SQL, MATLAB |
| **LLM agents** | LangGraph, LangChain, Model Context Protocol (MCP), multi-agent orchestration, tool routing, retrieval-augmented generation, agent and LLM evaluation, watsonx, OpenAI API |
| **Machine learning and retrieval** | PyTorch, sentence-transformers, Hugging Face, embeddings, vector databases, BM25, rank fusion, reinforcement learning (PPO, DQN), Apple Vision |
| **Backend** | REST APIs, FastAPI, WebSockets, Django, Flask, SQLite, Firebase, Google Cloud Platform |
| **Systems and infrastructure** | Operating-system performance work in C on IBM i and IBM Power, benchmarking and profiling, multithreading and concurrency, Docker, Kubernetes, Ansible |
| **Apps and frontend** | SwiftUI, AppKit, React, Streamlit, Chrome extensions (Manifest V3) |
| **Engineering practice** | Git, GitHub Actions, pytest, test automation, regression testing |

## Contact

[LinkedIn](https://www.linkedin.com/in/ashwin-pazhoor-4220a2219/)
