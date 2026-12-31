# prof-guide-ai

Assistant IA « Professeur & Guide » conçu de bout en bout pour être **frugal, évalué et reproductible**.

> **Contrainte d'ingénierie** : 0 € de budget • CPU AMD A8 (8 Go RAM, sans GPU) • 5 h/semaine • 6 semaines.

## Objectif
- **Mode 1 — Q&R sourcée** : réponses basées sur un corpus PDF avec citations vérifiables `[doc:page]`, refus explicite si l'information est absente.
- **Mode 2 — Parcours guidé** : machine à états déterministe (`Diagnostic -> Plan -> Lecon -> Exercice -> Bilan`) avec session persistée.

## Architecture frugale
Schéma complet : [docs/architecture.md](docs/architecture.md)

- Ingestion offline : PyMuPDF -> chunks -> BM25 + embeddings ONNX -> FAISS
- Retrieval hybride : BM25 + dense + RRF, citations obligatoires
- LLM multi-backend : `llama.cpp` GGUF local (CPU 0.5B Q4), Gemini Free API (optionnel), `FakeProvider` pour la CI
- Observabilité transverse : logs JSONL, `/metrics`, latence, RAM, tokens
- Évaluation : `make eval` (recall@5, réponses correctes, refus pièges, citations valides)

## Roadmap (6 semaines)
- [ ] S1 — Tokenizer & anatomie d'un LLM
- [ ] S2 — RAG frugal avec citations vérifiables
- [ ] S3 — Adaptation QLoRA sur Colab gratuit
- [ ] S4 — Guide Engine (machine à états + session)
- [ ] S5 — Évaluation, observabilité & CI
- [ ] S6 — API, packaging GitHub & démo

## Statut
🚧 En construction — Semaine 0 : dépôt, architecture et positionnement public.