<div align="center">

# Sudipta Acharya (PhD)

### Senior Artificial Intelligence Researcher

**Reliable Agentic AI · Multi-Agent Systems · LLMs & RAG · Optimization**

MITACS Accelerate Researcher with Nokia Bell Labs  
University of Ottawa · SCVIC & NEXTCON Lab

[LinkedIn](https://www.linkedin.com/in/sudipta-acharya-ml/) · [Publications / ORCID](https://orcid.org/0000-0002-8716-8214)

</div>

---

I design and build **agentic AI and multi-agent LLM systems**, combining software development, semantic reasoning, and evaluation to turn high-level intent into verified, executable software. My current work focuses on network automation and digital twins for AI-native 6G, with a broader background in machine learning, software security, and computational biology.

## What I build

- **Agent workflows:** LLM orchestration with explicit tools, constraints, verification, and human oversight.
- **Intent-driven automation:** translating natural-language network goals into deployable configurations.
- **Network digital twins:** generating and testing executable models from semantic specifications.
- **Knowledge assistants:** retrieval-augmented generation (RAG) grounded in telecom standards.

## Explore the code

### [NucleiPilot](https://github.com/Acharya320/NucleiPilot) · Agentic AI for security testing

A Python prototype that selects follow-up vulnerability checks using evidence, business importance, and a fixed testing budget. The LLM proposes actions; deterministic code checks scope, approved templates, and budget before Nuclei runs a check and code verifies the evidence.

**Inside:** rule-based and LLM planners, controlled local demonstrations, decision traces, tests, and recorded comparisons.

### [declarative-agents](https://github.com/Acharya320/declarative-agents) · Research working fork

My working fork for agent research experiments. The [upstream framework](https://github.com/Nokia-Bell-Labs/declarative-agents), created by Petar Djukic / Nokia Bell Labs, defines tools, states, transitions, signals, and budgets in YAML and executes them through a Go runtime.

## Selected research and prototypes

| Project | What it does | Collaboration / output |
| --- | --- | --- |
| **NDT Factory** | Uses multiple LLM agents to generate and verify executable network digital twins from semantic specifications. Generated twins are compiled, tested, and cached for deterministic execution. | With Petar Djukic and Burak Kantarci; Nokia Bell Labs / uOttawa collaboration. IEEE GLOBECOM 2026. |
| **Intent2QoS** | Translates natural-language network intent into deployable traffic-shaping configurations. | With Burak Kantarci. IEEE ICC 2026. [Preprint](https://arxiv.org/abs/2601.18974) |
| **TM Forum Standards Assistant** | A LangChain-based RAG prototype I developed for question answering grounded in TM Forum specifications. | Applied prototype for navigating telecom standards. |
| **Autogenic Network Management** | A standards-informed roadmap for networks that generate and evolve automation software under human oversight. | With Petar Djukic, Takai Eddine Kennouche, and Burak Kantarci. IEEE Network, 2026. [Preprint](https://arxiv.org/abs/2607.06786) |

## Technical toolkit

| Area | Tools and methods |
| --- | --- |
| Development | Python, Go, YAML |
| AI systems | Large language models, multi-agent systems, LangChain, RAG, semantic reasoning |
| Networking | Intent-based networking, network digital twins, network automation |
| Applied ML | Similarity learning, sentence transformers, multi-objective optimization, clustering |

## Background in AI for software security

At Queen's University's [L1NNA Research Laboratory](https://l1nna.com/), I contributed to collaborative work on explainable assembly-code understanding for reverse engineering and vulnerability analysis ([Asm2Seq](https://doi.org/10.1145/3592623)), automated Software Bills of Materials ([SBOM generation](https://arxiv.org/abs/2403.08799)), and obfuscation-resilient malware and phishing detection. My earlier applied ML research also covered gene selection and clustering in computational biology.

**Selected security publication:** *Toward a Robust Detection of PowerShell Malware against Code Mixing and Obfuscation by Using Sentence Transformer and Similarity Learning*, with Zhiwei Fu, Leo Song, Steven H. H. Ding, and Furkan Alaca. ACM Transactions on Privacy and Security, 2025. [DOI](https://doi.org/10.1145/3771542)

[View my complete publication history](https://orcid.org/0000-0002-8716-8214)

---

I enjoy making complex research ideas accessible to students and practitioners. Connect with me on [LinkedIn](https://www.linkedin.com/in/sudipta-acharya-ml/) to discuss agentic AI, applied ML, or network automation.
