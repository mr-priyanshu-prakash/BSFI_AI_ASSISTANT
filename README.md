# BSFI_AI_ASSISTANT
This project implements a multi-tier AI assistant for BFSI customer support designed to deliver fast, accurate, and context-aware responses while remaining lightweight enough to run locally.

The system follows a three-stage decision pipeline:
	1.	Tier-1 (Semantic FAQ Matching)
User queries are embedded using MiniLM and compared against a curated FAQ dataset.
If similarity exceeds the threshold, the pre-validated answer is returned instantly.
	2.	Tier-2 (Small Language Model Response)
For moderately similar queries, a TinyLlama 1.1B quantized model generates a direct response, enabling low-latency inference on local hardware.
	3.	Tier-3 (RAG — Retrieval Augmented Generation)
When confidence is low, the system retrieves relevant policy and knowledge documents using FAISS vector search, injects the context into the prompt, and produces a grounded answer.

This hybrid approach balances speed, accuracy, and explainability, making it suitable for real-world BFSI support scenarios such as policy queries, account services, and regulatory information.
