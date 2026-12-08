# syllabus.md — LLM 101 (AI Engineer Interview Prep)

> Provided by learner on 2026-11-21. Scope: 8 modules, ~7 days.

## Module 1 — What Is a Large Language Model (Conceptual Layer)
- What "language modeling" actually means
- Next-token prediction intuition
- Why predicting the next token leads to reasoning-like behavior
- Emergence & scale laws (intuition, not research-heavy)
- Foundation models vs task-specific models
- Generative vs representation models

## Module 2 — Transformer Architecture (System Layer)
- Why RNNs failed at scale
- Attention mechanism intuition
- Self-attention explained visually
- Multi-head attention purpose
- Encoder-only vs Decoder-only vs Encoder-Decoder
- Why decoder-only models dominate LLMs
- Context window & positional encoding
- KV cache intuition (important for engineering)

## Module 3 — Tokenization & Embeddings (Representation Layer)
- What is tokenization (BPE, WordPiece intuition)
- Why tokenization matters for cost
- Tokens vs words
- Embeddings as vector representations
- Semantic similarity intuition
- Why embeddings power RAG
- Dimensionality intuition (not linear algebra heavy)

## Module 4 — Training Paradigm (Learning Layer)
- Pretraining objective
- Massive data + self-supervision
- Fine-tuning vs instruction tuning
- RLHF intuition
- Alignment vs capability
- Why models hallucinate (probabilistic generation)

## Module 5 — Inference Mechanics (Runtime Layer)
- Temperature, top-k, top-p
- Deterministic vs stochastic decoding
- Beam search intuition
- Log probabilities
- Why sampling affects reliability
- Context length limits
- Token streaming

## Module 6 — Model Ecosystem & Types
- Proprietary vs open-weight models
- API-based vs self-hosted
- Small vs large models
- Quantization intuition
- MoE intuition (high level)
- Multimodal models
- Reasoning models vs chat models

## Module 7 — Evaluation & Benchmarks
- What benchmarks actually measure
- MMLU, GSM8K, HumanEval (high level)
- Why benchmarks can mislead
- Latency vs accuracy trade-offs
- Cost per 1K tokens thinking

## Module 8 — Limitations & Failure Modes
- Hallucination types
- Context loss
- Prompt sensitivity
- Data contamination
- Overconfidence
- Distribution shift
- Security risks (prompt injection basics)
