# VPATS: Autonomous Multi-Agent Trading Platform

Personal project · NSE / BSE
**Stack:** Python 3.12, FastAPI, Gemini 2.5 Flash, Google TimesFM, ModernBERT, SQLite / DuckDB, Dhan Super Orders

This is a research and educational project; it does not report realized trading returns.

## Design

- An institutional-style multi-agent desk (Astra Council: 8 specialist agents) for Indian index options, with Google TimesFM probabilistic forecasts, ModernBERT routing (measured 0.015 ms, budget under 35 ms), and a FastAPI Mission Control dashboard.
- Off-market research and 5-minute Gemini 2.5 Flash opportunity reasoning are separated from a sub-40 ms live path that uses **0 LLM tokens** on the tick loop. Council arbitration is measured at 0.33 ms, with a process footprint under 300 MB RAM and 5% single-core CPU.

## Governance and safety

- The LLM is advisory-only: no broker API access or execution permissions, structured JSON verdicts, and a fail-closed local mathematical arbiter on timeout or malformed output.
- Python risk clamps include a ₹450 per-trade ceiling, a −₹900 daily-loss circuit breaker, and an 8% fee-drag reject.
- Every decision-to-outcome join (input snapshot, specialist votes, consensus, realized P&L net of Indian taxes) is journaled in a local SQLite WAL ledger. An emergency kill switch and broker-side Dhan Super Orders (entry + target + stop) mean exits survive a local disconnect.

## Screening and testing

- An FIH Dynamic Trend and relative-strength screener over 100+ stocks in under 5 seconds; a dual-confirmation ratchet cut false reversal flips by over 60% on documented examples (ICICIBANK 35→15, MCX 37→11).
- 78 unit and integration tests (~1.5 s) and a paper-trading engine with a 2.0 bps slippage model.

[Back to portfolio](../README.md)
