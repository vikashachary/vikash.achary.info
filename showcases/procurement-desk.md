# The Procurement Desk: Policy-First Negotiation Agent

Kaggle competition: [The Procurement Desk](https://www.kaggle.com/competitions/the-procurement-desk) · Author: Vikash Achary · Apache License 2.0
**Stack:** Python, TF-IDF / cosine retrieval, Gemini Flash

## Outcome

- Public leaderboard score of **1.00000 (rank #1, 100% exact match)**, from a 0.94127 baseline through 0.99510 (rank #23).
- Full submission generated in ~1.5 seconds on CPU with no network calls.
- On a 40-thread sample: 100% exact-match accuracy and 60% automated decision coverage (40% escalated).

## What I built

- A policy-first grounded decision engine with precedent vector retrieval. It processes 2,000 multi-turn supplier negotiation threads against an 80-file markdown playbook and emits one structured decision per thread (`ACTION:REASON:COUNTER_PRICE`).
- Typed in-memory Python domain models covering 15 categories, 40 suppliers, 9 dated amendments, and 8 precedents, with precedents retrieved from a local, zero-dependency TF-IDF / cosine similarity index.
- A threat-and-sanitization layer for prompt-injection attempts and banned contract terms, plus a multi-turn fact normalizer for Indian number notation, written amounts, volume tiers, promotions, and mid-thread corrections.
- The playbook's 7-step precedence procedure enforced with `decimal.Decimal` and strict ROUND_HALF_UP, and a Kaggle local-model / Gemini Flash adapter with automatic failover and token telemetry.

[Back to portfolio](../README.md)
