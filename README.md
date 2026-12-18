# Rishbha Jain

**Applied AI and Machine Learning Engineer building evaluated LLM systems, reliable agents, and multimodal products.**

UC Berkeley MIMS · AI evaluation · RAG · multi-agent systems · model fine-tuning · real-time voice AI

[Portfolio](https://rishbhajain.github.io) · [LinkedIn](https://www.linkedin.com/in/rishbha-j/)

## Selected engineering work

| Project | Recruiter-visible evidence |
|---|---|
| [BuildYourOwnRAG](https://github.com/RishbhaJain/BuildYourOwnRAG) | Production-style hybrid RAG service with FastAPI, Docker, CI, evaluation, latency observability, authentication, and rate limiting. The checked-in 100-question benchmark reports **55.00% Exact Match** and **65.86% token F1** with paired bootstrap confidence intervals. A 30-case retrieved-context safety suite reports **100% attack recall** and **93.3% benign pass rate**. |
| [Evaluated A2A Multi-Agent Router](https://github.com/RishbhaJain/a2a-multi-agent-system) | Routes math, hashing, vision, browser, code, and memory tasks with abstention, timeouts, circuit breakers, bulkheads, cancellation, and Prometheus telemetry. Versioned CI gates report **100% task success** on 44 golden cases, 176 prompt-robustness cases, and 9 constrained-execution cases, with a **0% unsafe-action rate**. |
| [Inclusive Voice Agent](https://github.com/RishbhaJain/inclusive-voice-agent) | Real-time LiveKit and Twilio voice agent with adaptive endpointing and NHTSA-grounded answers. Its offline regression suite passes **130/130 turn-taking decisions** and **16/16 NHTSA context tests**; Render and Railway deployment configurations are included. |
| [Gemma 3n QLoRA Experiment](https://github.com/RishbhaJain/Google-Gemma-3n-Kaggle-challenge) | Configuration-driven fine-tuning and held-out evaluation with pinned model and dataset revisions, leakage and provenance checks, paired quality intervals, latency and VRAM diagnostics, and synthetic CPU CI. Real GPU comparison fields remain explicitly pending rather than being replaced with synthetic claims. |

## Research

[Contamination Audit](https://github.com/RishbhaJain/contamination-audit) studies whether published benchmark-decontamination descriptions are reproducible. Across otherwise plausible implementations, unspecified choices change flagged MATH-500 counts by up to **11.6×**, while flagged sets overlap at only **Jaccard 0.08–0.22**. The repository includes a paper-to-script map, reproducible artifacts, and 22 tests covering silent failure modes.

## Featured multimodal demo

### [Storytelling with Jev](https://storytelling-with-jev.vercel.app/demo)

A UC Berkeley computer-vision group project where a written story becomes a live, pencil-rendered 3D world that remembers earlier pages.

[Live demo](https://storytelling-with-jev.vercel.app/demo) · [How it works](https://storytelling-with-jev.vercel.app/how-it-works) · [Experiments](https://storytelling-with-jev.vercel.app/labs) · [Team repository](https://github.com/yoonoolee/storytelling-with-jev)

## Engineering themes

- **Evaluation:** versioned datasets, deterministic metrics, paired confidence intervals, failure attribution, regression gates
- **Reliability and safety:** abstention, prompt-injection filtering, timeouts, circuit breakers, bounded concurrency, authentication
- **ML systems:** retrieval and reranking, QLoRA experiments, FastAPI services, Docker, CI, observability, deployment configs
- **Research integrity:** explicit limitations, reproducible artifacts, and pending results left pending

## Ownership

BuildYourOwnRAG, the A2A router, Inclusive Voice Agent, and the Gemma experiment are individual engineering repositories. Contamination Audit and Storytelling with Jev are collaborations; their repositories and artifacts document the shared work.
