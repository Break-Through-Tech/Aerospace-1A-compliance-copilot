# Audit report: audit_report_full

Generated 2026-12-01T14:45:47+00:00 for 54 Starhawk SRS requirements. Model `gpt-4.1-mini-2025-04-14` (temperature 0.0, seed 42); embeddings `Qwen/Qwen3-Embedding-0.6B`; LLM cache mode `use`; API calls: 235, answers replayed from the LLM cache: 20. Report format version 1.

> **About the verdicts.** These are Output Contract v1 review labels. They judge whether each requirement is clearly written and traceable to NPR 7150.2D and NASA-HDBK-2203 topic 5.09, not whether the flight software complies. **ACCEPTABLE**: the review found no quality issues. **NEEDS_REVIEW**: the review found at least one quality issue for a person to look at. **UNDETERMINED**: the review could not decide. **NOT_ASSESSED**: every review attempt failed, so a person must review it.

## Summary

| Verdict | Requirements |
|---|---:|
| ACCEPTABLE | 36 |
| NEEDS_REVIEW | 17 |
| UNDETERMINED | 0 |
| NOT_ASSESSED | 1 |

**Gaps:** 39 (QUALITY_ISSUE 38, NOT_ASSESSED 1).

**Quality issues by code:** UNDEFINED_TERM 9, ALLOCATION_UNCLEAR 9, VAGUE_CRITERION 6, MISSING_QUALIFICATION_PROVISIONS 4, UNSPECIFIED_RESPONSE 4, MISSING_ACCEPTANCE_CRITERIA 4, UNVERIFIABLE_ABSOLUTE 1, INCOMPLETE_TRACEABILITY 1.

**By severity:** MAJOR 23, MINOR 15. 28 need input from a stakeholder.

**Not assessed (a person must review these):** [SFMC-REQ-030](#sfmc-req-030).

## Requirements

| Requirement | Verdict | Gaps | Based on |
|---|---|---:|---|
| [SFMC-REQ-001](#sfmc-req-001) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §3.1.1](#hdbk-3-1-1) |
| [SFMC-REQ-002](#sfmc-req-002) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1.c](#hdbk-1-c) |
| [SFMC-REQ-003](#sfmc-req-003) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §3.1](#hdbk-3-1), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1](#hdbk-3-2-1) |
| [SFMC-REQ-004](#sfmc-req-004) | NEEDS_REVIEW | 2 | [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4) |
| [SFMC-REQ-005](#sfmc-req-005) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2.1.2](#hdbk-3-2-1-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1](#hdbk-3-1) |
| [SFMC-REQ-006](#sfmc-req-006) | NEEDS_REVIEW | 2 | [HDBK 5.09 §3.4](#hdbk-3-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [HDBK 5.09 §1.c](#hdbk-1-c) |
| [SFMC-REQ-007](#sfmc-req-007) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2](#hdbk-3-2) |
| [SFMC-REQ-008](#sfmc-req-008) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §3.2.1](#hdbk-3-2-1) |
| [SFMC-REQ-009](#sfmc-req-009) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1](#hdbk-1) |
| [SFMC-REQ-010](#sfmc-req-010) | NEEDS_REVIEW | 1 | [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9) |
| [SFMC-REQ-011](#sfmc-req-011) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §3.1.3](#hdbk-3-1-3) |
| [SFMC-REQ-012](#sfmc-req-012) | ACCEPTABLE | 0 | [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3) |
| [SFMC-REQ-013](#sfmc-req-013) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §3.2.1](#hdbk-3-2-1) |
| [SFMC-REQ-014](#sfmc-req-014) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3](#hdbk-3) |
| [SFMC-REQ-015](#sfmc-req-015) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-016](#sfmc-req-016) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [HDBK 5.09 §3.3](#hdbk-3-3), [HDBK 5.09 §3.4](#hdbk-3-4) |
| [SFMC-REQ-017](#sfmc-req-017) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1](#hdbk-3-1) |
| [SFMC-REQ-018](#sfmc-req-018) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3) |
| [SFMC-REQ-019](#sfmc-req-019) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2.1.2](#hdbk-3-2-1-2) |
| [SFMC-REQ-020](#sfmc-req-020) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.2.1.1](#hdbk-3-2-1-1), [HDBK 5.09 §3.4](#hdbk-3-4) |
| [SFMC-REQ-021](#sfmc-req-021) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4) |
| [SFMC-REQ-022](#sfmc-req-022) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.1.2](#hdbk-3-1-2) |
| [SFMC-REQ-023](#sfmc-req-023) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §3.2.1](#hdbk-3-2-1) |
| [SFMC-REQ-024](#sfmc-req-024) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-025](#sfmc-req-025) | NEEDS_REVIEW | 2 | [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8), [HDBK 5.09 §3.2.3.6](#hdbk-3-2-3-6) |
| [SFMC-REQ-026](#sfmc-req-026) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2.1.1](#hdbk-3-2-1-1), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1](#hdbk-3-2-1) |
| [SFMC-REQ-027](#sfmc-req-027) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-028](#sfmc-req-028) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.1.2](#hdbk-3-1-2) |
| [SFMC-REQ-029](#sfmc-req-029) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-030](#sfmc-req-030) | NOT_ASSESSED | 1 | checked against [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.2.1.13](#hdbk-3-2-1-13) |
| [SFMC-REQ-031](#sfmc-req-031) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.2](#hdbk-3-2-1-2), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3) |
| [SFMC-REQ-032](#sfmc-req-032) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2.1.1](#hdbk-3-2-1-1) |
| [SFMC-REQ-033](#sfmc-req-033) | NEEDS_REVIEW | 2 | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-034](#sfmc-req-034) | NEEDS_REVIEW | 2 | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-035](#sfmc-req-035) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3](#hdbk-3) |
| [SFMC-REQ-036](#sfmc-req-036) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4) |
| [SFMC-REQ-037](#sfmc-req-037) | NEEDS_REVIEW | 1 | [HDBK 5.09 §3.2.2.1](#hdbk-3-2-2-1) |
| [SFMC-REQ-038](#sfmc-req-038) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.2.1](#hdbk-3-2-1) |
| [SFMC-REQ-039](#sfmc-req-039) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §3.4](#hdbk-3-4) |
| [SFMC-REQ-040](#sfmc-req-040) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §1.b](#hdbk-1-b), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4) |
| [SFMC-REQ-041](#sfmc-req-041) | ACCEPTABLE | 0 | [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4) |
| [SFMC-REQ-042](#sfmc-req-042) | NEEDS_REVIEW | 2 | [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9) |
| [SFMC-REQ-043](#sfmc-req-043) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.2.1.1](#hdbk-3-2-1-1) |
| [SFMC-REQ-044](#sfmc-req-044) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2.1](#hdbk-3-2-1) |
| [SFMC-REQ-045](#sfmc-req-045) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.5](#hdbk-3-5), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.4](#hdbk-3-4) |
| [SFMC-REQ-046](#sfmc-req-046) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.5](#hdbk-3-5), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-047](#sfmc-req-047) | NEEDS_REVIEW | 1 | [HDBK 5.09 §3.4](#hdbk-3-4) |
| [SFMC-REQ-048](#sfmc-req-048) | NEEDS_REVIEW | 2 | [HDBK 5.09 §1.b](#hdbk-1-b) |
| [SFMC-REQ-049](#sfmc-req-049) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| [SFMC-REQ-050](#sfmc-req-050) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8), [HDBK 5.09 §1.b](#hdbk-1-b) |
| [SFMC-REQ-051](#sfmc-req-051) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.e](#hdbk-1-e) |
| [SFMC-REQ-052](#sfmc-req-052) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.3](#hdbk-3-1-3), [HDBK 5.09 §3.2.3](#hdbk-3-2-3), [HDBK 5.09 §3.2.3.6](#hdbk-3-2-3-6), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.2](#hdbk-3-2) |
| [SFMC-REQ-053](#sfmc-req-053) | NEEDS_REVIEW | 3 | [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3.2.2.3](#hdbk-3-2-2-3) |
| [SFMC-REQ-054](#sfmc-req-054) | ACCEPTABLE | 0 | checked against [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.3](#hdbk-3-3) |

## Requirement details

<a id="sfmc-req-001"></a>

### SFMC-REQ-001: ACCEPTABLE

> The SFMC shall display the spacecraft's current position to the pilot.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-001 is a clear, specific, and testable software requirement specifying that the SFMC software must display the spacecraft's current position to the pilot. It is supported by the SRS section 3.1 Navigation, which defines the Navigation System interface providing spacecraft position data and the Pilot Interface requiring display of spacecraft status information. The requirement aligns with the mission need MN-01 for pilot navigation capability. There is no explicit allocation to software in the SRS beyond the SFMC software scope, but the requirement is clearly within software responsibility. The requirement is well-written, unambiguous, and traceable. No undefined terms or vague criteria are present. No SWE linkage is justified by the supplied NPR passages, as none explicitly address this specific requirement. The Handbook guidance supports the need for clear, specific, and traceable software requirements, which this requirement satisfies.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §3.1.1](#hdbk-3-1-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-001 was assessed as acceptable with no quality issues found. It is clear, specific, testable, and traceable, with no gaps logged.

<a id="sfmc-req-002"></a>

### SFMC-REQ-002: ACCEPTABLE

> The SFMC shall update the displayed spacecraft position at least once every 500 milliseconds while the spacecraft is in Manual Flight, Autopilot, or Combat mode.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-002 specifies a clear, testable performance criterion for updating the displayed spacecraft position at a minimum frequency of twice per second during specified operational modes (Manual Flight, Autopilot, Combat). This is supported by the SRS section 3.1 Navigation, which defines the modes and the display of spacecraft position (e.g., SFMC-REQ-001 and SFMC-REQ-002). The modes Manual Flight, Autopilot, and Combat are defined in section 1.3 Operational Modes, providing necessary context. The requirement is specific, measurable, and consistent with the system's navigation function. No ambiguous terms or missing qualification provisions are identified. The requirement aligns with the Handbook guidance for SRS content (§1.b) on specifying performance and timing requirements and is consistent with the NPR passages on software requirements definition and validation. No direct linkage to the specified SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, or SWE-055 requirements is justified by the supplied NPR passages, as the requirement is a functional performance requirement rather than a process or management requirement. Therefore, no SWE links are assigned.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1.c](#hdbk-1-c)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-002 was assessed as acceptable and clearly specifies a measurable performance criterion for updating the displayed spacecraft position at least every 500 milliseconds during specified modes. No quality issues or gaps were identified by the tools.

<a id="sfmc-req-003"></a>

### SFMC-REQ-003: ACCEPTABLE

> The SFMC shall allow the pilot to select a navigation destination.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-003 is a clear, functional software requirement specifying that the SFMC software must allow the pilot to select a navigation destination. It is supported by the SRS section 3.1 Navigation, which includes related requirements for navigation destination selection and route calculation. The requirement is consistent with the system overview and pilot interface descriptions, which mention navigation controls and pilot commands. The requirement is verifiable and unambiguous, with no undefined terms or vague criteria. There is no explicit software allocation detail beyond the SFMC software responsibility, which is appropriate given the SRS scope. No direct NPR passages justify linking to SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, or SWE-055 for this specific requirement. The requirement aligns with mission need MN-01, which states the pilot must be able to navigate to a selected destination. Therefore, the requirement is acceptable with no quality issues.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §3.1](#hdbk-3-1), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1](#hdbk-3-2-1)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-003 states that the SFMC shall allow the pilot to select a navigation destination. The review found this requirement to be acceptable, clear, functional, verifiable, and consistent with related sections of the SRS and mission needs. There were no quality issues or gaps identified.

<a id="sfmc-req-004"></a>

### SFMC-REQ-004: NEEDS_REVIEW

> When the pilot selects a destination, the SFMC shall calculate a safe and efficient route to the destination.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-004 mandates that the SFMC calculate a safe and efficient route upon pilot destination selection. It is a valid software requirement but currently lacks definitions for key terms "safe" and "efficient route," which are noted as open items in the SRS. Additionally, the software allocation for this function is not specified. These issues affect clarity and verifiability, requiring stakeholder input to define terms and improve allocation details.
- **Supporting citations:** [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1](#hdbk-3-1), [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4), [HDBK 5.09 §3.1.1](#hdbk-3-1-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-004 states that when the pilot selects a destination, the SFMC shall calculate a safe and efficient route to the destination. The review found that the requirement is valid but needs further review due to major issues with undefined terms "safe" and "efficient route," which are currently ambiguous and listed as open items in the SRS. Additionally, the software allocation for the route calculation function is unclear, lacking specification of responsible software components. These gaps have been logged for further action.

**Gaps (2)**

- **SFMC-REQ-004-G1** UNDEFINED_TERM (MAJOR, needs stakeholder input): The requirement uses the terms "safe" and "efficient route" without defining what constitutes a safe or efficient route. The SRS explicitly lists "Definition of a safe route" as an open item (#1 in section 11), indicating these terms are currently undefined and ambiguous.
  - Evidence: "1. Definition of a **safe route**." (11. Open Items); "SFMC-REQ-004 — Route Calculation When the pilot selects a destination, the SFMC shall calculate a safe and efficient route to the destination." (3.1 Navigation)
  - Recommendation: Define the criteria for what constitutes a "safe" and "efficient" route within the SRS to remove ambiguity and enable verification and validation of this requirement.
  - Based on: [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4)
- **SFMC-REQ-004-G2** ALLOCATION_UNCLEAR (MINOR): The requirement states the SFMC shall calculate the route but does not specify the software components or modules responsible for this calculation. The SRS does not allocate this function explicitly to a software module or subsystem, which may hinder design and verification.
  - Evidence: "SFMC-REQ-004 — Route Calculation When the pilot selects a destination, the SFMC shall calculate a safe and efficient route to the destination." (3.1 Navigation); "The spacecraft contains the following major subsystems: - Mission Computer - Navigation System - Propulsion System - Weapons System - Defensive Systems - Communications System - Pilot Display and Controls - Vehicle Health Monitoring System The SFMC exchanges commands and status information with these subsystems through the spacecraft data network." (1.2 System Overview)
  - Recommendation: Specify the software allocation for route calculation within the SFMC software architecture to clarify responsibility and support design and testing.
  - Based on: [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4)

<a id="sfmc-req-005"></a>

### SFMC-REQ-005: ACCEPTABLE

> When Autopilot mode is enabled, the SFMC shall control the spacecraft propulsion system to follow the selected route.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-005 is a clear and verifiable software requirement specifying that the SFMC software shall control the spacecraft propulsion system to follow the selected route when Autopilot mode is enabled. The requirement is consistent with the SRS context, which defines Autopilot mode as the SFMC controlling the spacecraft toward a pilot-selected destination (SRS §1.3 Operational Modes). The requirement is well-scoped to software responsibility, as the SFMC sends propulsion commands to the Propulsion System (SRS §2.3). The requirement aligns with the mission need MN-01 (pilot navigation) and MN-02 (propulsion control). The requirement is stated without ambiguity or undefined terms, and the mode of operation (Autopilot) is clearly defined in the SRS. No allocation issues are identified since the SFMC software is responsible for controlling propulsion in Autopilot mode. The requirement is consistent with NASA-HDBK-2203-5.09 guidance on mode requirements (§3.2.1.2) and software requirements (§3.1). No direct NPR passages specifically mandate this requirement, so no SWE links are justified. Overall, the requirement is acceptable with no quality issues.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2.1.2](#hdbk-3-2-1-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1](#hdbk-3-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-005 was assessed as acceptable with no quality issues. It is clear, verifiable, well-scoped to software responsibility, and consistent with the SRS context and NASA guidance on mode requirements. No gaps were logged.

<a id="sfmc-req-006"></a>

### SFMC-REQ-006: NEEDS_REVIEW

> The autopilot shall deliver the spacecraft reasonably close to the selected destination.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-006 is a valid software requirement related to autopilot functionality. However, it is currently vague due to the undefined term "reasonably close," which impairs verifiability. Additionally, it lacks qualification provisions for verification and validation. These issues should be addressed by defining measurable criteria and specifying acceptance methods.
- **Supporting citations:** [HDBK 5.09 §3.4](#hdbk-3-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [HDBK 5.09 §1.c](#hdbk-1-c)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1.1](#hdbk-3-1-1)
- **Agent:** 3 tool calls (0 refused). Note: The review for requirement SFMC-REQ-006 found that it is a valid software requirement but needs further refinement. The phrase "reasonably close" is vague and lacks a measurable criterion, making the requirement unverifiable. Additionally, the requirement does not specify qualification provisions for verification and validation. These gaps have been logged for further action.

**Gaps (2)**

- **SFMC-REQ-006-G1** VAGUE_CRITERION (MAJOR, needs stakeholder input): The requirement uses the phrase "reasonably close" without defining what distance or tolerance is acceptable. This vagueness makes the requirement unmeasurable and unverifiable as stated.
  - Evidence: "SFMC-REQ-006 — Autopilot Arrival The autopilot shall deliver the spacecraft reasonably close to the selected destination." (3.1 Navigation); "2. Definition of an acceptable distance from a selected destination." (11. Open Items)
  - Recommendation: Define a quantitative and measurable criterion for "reasonably close" such as a maximum allowable distance or positional tolerance to the selected destination. This will enable verification and validation of the requirement.
  - Based on: [HDBK 5.09 §3.4](#hdbk-3-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2)
- **SFMC-REQ-006-G2** MISSING_QUALIFICATION_PROVISIONS (MINOR): The requirement does not specify how compliance will be verified or validated, such as test methods or acceptance criteria.
  - Evidence: "SFMC-REQ-006 — Autopilot Arrival The autopilot shall deliver the spacecraft reasonably close to the selected destination." (3.1 Navigation)
  - Recommendation: Include qualification provisions such as verification methods (e.g., simulation, testing) and acceptance criteria to demonstrate that the autopilot delivers the spacecraft within the defined acceptable distance.
  - Based on: [HDBK 5.09 §1.c](#hdbk-1-c)

<a id="sfmc-req-007"></a>

### SFMC-REQ-007: ACCEPTABLE

> The SFMC shall continuously monitor the status of the spacecraft's main engines.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-007 is a clear, specific, and testable functional software requirement that mandates continuous monitoring of the spacecraft's main engines by the SFMC. It is supported by the SRS context describing the Propulsion System interface (§2.3) which reports engine status to the SFMC, and the Propulsion requirements section (§3.2) where this requirement is explicitly stated. The requirement aligns with the mission need MN-02 for pilot monitoring and control of propulsion. The requirement is well-written, unambiguous, and appropriately scoped for software implementation. No ambiguous terms or missing acceptance criteria are identified. No direct linkage to the specified SWE requirements (SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, SWE-055) is justified based on the supplied NPR passages, as none explicitly address continuous monitoring of engine status. The requirement is consistent with NASA-HDBK-2203-5.09 guidance on SRS content (§3.1.2, §3.2, §3.4) emphasizing clarity, rationale, and traceability.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2](#hdbk-3-2)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-007 was assessed as acceptable with no quality issues found. It is clear, specific, testable, and consistent with the relevant NASA guidance and SRS context. No gaps were logged for this requirement.

<a id="sfmc-req-008"></a>

### SFMC-REQ-008: ACCEPTABLE

> The SFMC shall display a low-fuel warning when remaining fuel falls below 15 percent of usable fuel capacity.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-008 is a clear, specific, and verifiable software requirement specifying that the SFMC must display a low-fuel warning when fuel is below 15% of usable capacity. It is consistent with the SRS context describing the SFMC's role in monitoring propulsion system status and displaying information to the pilot (see §2.3 Propulsion System and §3.2 Propulsion). The requirement is well-written, unambiguous, and measurable, meeting NASA-HDBK-2203-5.09 guidance for clear and actionable requirements (§1 Minimum Recommended Content). No undefined terms or vague criteria are present. The requirement is appropriately allocated to software as it involves display logic based on propulsion system data. No SWE linkage is justified from the supplied NPR passages, as none explicitly address this specific functional requirement.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §3.2.1](#hdbk-3-2-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-008 was assessed as acceptable with no quality issues. It is clear, specific, verifiable, and consistent with the SRS context, meeting NASA guidance for software requirements. No gaps were logged.

<a id="sfmc-req-009"></a>

### SFMC-REQ-009: ACCEPTABLE

> When remaining fuel falls below 5 percent of usable fuel capacity, the SFMC shall display a critical-fuel warning and generate an audible alarm.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-009 is a clear, specific software requirement specifying a critical fuel warning and audible alarm when fuel falls below 5%. It is well supported by the SRS context in section 3.2 Propulsion, which defines related fuel warnings (e.g., SFMC-REQ-008 for low-fuel warning at 15%). The requirement is actionable, measurable, and consistent with the SRS scope. No ambiguous terms or missing acceptance criteria are present. Although it relates to safety-critical behavior, no explicit safety designation or traceability is provided in the SRS, but this is not mandatory. No NPR passages directly mandate this specific requirement or its safety constraints, so no SWE linkage is justified. The writing quality meets NASA-HDBK-2203-5.09 guidance for clarity and completeness.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1](#hdbk-1)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-009 states that when remaining fuel falls below 5 percent of usable fuel capacity, the SFMC shall display a critical-fuel warning and generate an audible alarm. The review found the requirement to be acceptable, clear, specific, actionable, and consistent with the SRS context, with no quality issues or gaps logged.

<a id="sfmc-req-010"></a>

### SFMC-REQ-010: NEEDS_REVIEW

> If the SFMC detects a failure of a main engine, it shall notify the pilot and take appropriate corrective action.

- **Software requirement:** YES
- **Review summary:** The requirement is a valid software requirement as it specifies software behavior upon engine failure detection. However, it lacks detail on the corrective actions to be taken, making it ambiguous and untestable. It needs refinement to specify the corrective actions clearly.
- **Supporting citations:** [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-010 states that the SFMC shall notify the pilot and take appropriate corrective action upon detecting a main engine failure. The review found that while it is a valid software requirement, it lacks specificity on what the corrective actions are, making it ambiguous and untestable. This gap has been logged for further attention.

**Gaps (1)**

- **SFMC-REQ-010-G1** UNSPECIFIED_RESPONSE (MAJOR, needs stakeholder input): The requirement states that the SFMC shall take "appropriate corrective action" upon detecting a main engine failure but does not specify what constitutes appropriate corrective action. This lack of specificity makes the requirement ambiguous and untestable, as it is unclear what actions the software must perform.
  - Evidence: "SFMC-REQ-010 — Engine Failure If the SFMC detects a failure of a main engine, it shall notify the pilot and take appropriate corrective action." (3.2 Propulsion)
  - Recommendation: Specify the exact corrective actions the SFMC must take upon detecting a main engine failure, including timing constraints, fallback modes, or safe states to ensure the requirement is verifiable and unambiguous.
  - Based on: [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9)

<a id="sfmc-req-011"></a>

### SFMC-REQ-011: ACCEPTABLE

> The SFMC shall display detected spacecraft within sensor range.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-011 is a clear, specific, and testable functional requirement specifying that the SFMC software must display detected spacecraft within sensor range. It is consistent with the SRS context, particularly section 3.3 Targeting and Weapons, where this requirement is listed among other targeting-related requirements. The requirement is well-scoped and traceable within the SRS. There is no explicit software allocation detail in the SRS beyond the SFMC responsibility, but this is typical for such a high-level requirement. No ambiguous terms or missing acceptance criteria are present. The requirement aligns with the mission need MN-03 for combat targeting and weapons operation. No applicable SWE linkage is justified by the supplied NPR passages, as none specifically address target display or sensor data presentation. The requirement meets NASA-HDBK-2203-5.09 guidance for SRS requirements quality and content.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §3.1.3](#hdbk-3-1-3)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-011 was assessed as acceptable with no quality issues. It is clear, specific, testable, consistent with the SRS context, and aligns with mission needs. No gaps were logged for this requirement.

<a id="sfmc-req-012"></a>

### SFMC-REQ-012: ACCEPTABLE

> The SFMC shall allow the pilot to designate a detected spacecraft as a target.

- **Software requirement:** YES
- **Review summary:** SFMC-REQ-012 is a clear, specific, and testable software requirement that specifies the SFMC must allow the pilot to designate a detected spacecraft as a target. It is supported by the SRS section 3.3 Targeting and Weapons and aligns with NPR-7150.2D SWE-051 requirement for software requirements analysis. The requirement is well-written and appropriately allocated to software.
- **Supporting citations:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-012 was assessed as acceptable with no quality issues. It is clear, specific, and testable, allowing the pilot to designate a detected spacecraft as a target, and it aligns with the relevant NPR-7150.2D clause for software requirements analysis. No gaps were logged for this requirement.

<a id="sfmc-req-013"></a>

### SFMC-REQ-013: ACCEPTABLE

> For a selected target, the SFMC shall display: - relative distance, - relative velocity, - target classification, and - targeting status.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-013 is a clear, specific, and testable functional software requirement specifying that the SFMC shall display key targeting information for a selected target, including relative distance, relative velocity, target classification, and targeting status. It aligns with the system's targeting and weapons functionality described in section 3.3 of the SRS. The requirement is well-scoped within the SFMC software boundary and is traceable to the mission need MN-03 for combat targeting and weapons operation. There are no ambiguous terms or missing acceptance criteria. No software allocation issues are identified. No applicable SWE references are found in the supplied NPR passages that directly support this specific requirement.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §3.2.1](#hdbk-3-2-1)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-013 states that the SFMC shall display relative distance, relative velocity, target classification, and targeting status for a selected target. The review found this requirement to be acceptable, clear, specific, and testable, with no quality issues or gaps identified.

<a id="sfmc-req-014"></a>

### SFMC-REQ-014: ACCEPTABLE

> The SFMC shall prevent a weapon from firing unless the pilot has authorized weapons operation.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-014 clearly specifies a software-controlled safety function to prevent weapon firing without pilot authorization. It is a functional software requirement related to weapons operation control, explicitly stated in the SRS section 3.3 Targeting and Weapons. The requirement is specific, testable, and traceable within the SRS context. There is no explicit allocation detail in the SRS about software versus hardware responsibility, but the SFMC is described as the primary onboard computer controlling weapons commands (Section 2.4 Weapons System). The requirement aligns with the system overview and operational modes, particularly Combat mode where weapons are enabled. No ambiguous terms or missing acceptance criteria are present. The requirement does not conflict with other requirements and is consistent with the SRS scope. No direct NPR passages mandate this exact requirement, and no SWE links (SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, SWE-055) are explicitly supported by the supplied NPR text for this specific requirement. Handbook guidance supports the need for safety-critical software requirements and traceability but does not provide a direct citation for this exact requirement. Therefore, the requirement is accepted as a valid software requirement with acceptable quality and no issues.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3](#hdbk-3)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-014 was assessed as acceptable with no quality issues. It clearly specifies a software-controlled safety function to prevent weapon firing without pilot authorization and is specific, testable, and traceable within the SRS context. No gaps were logged for this requirement.

<a id="sfmc-req-015"></a>

### SFMC-REQ-015: ACCEPTABLE

> The SFMC shall never permit the pilot to fire a weapon at a friendly spacecraft.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-015 is a clear, specific, and testable software requirement that mandates the SFMC software to prevent firing weapons at friendly spacecraft. It is appropriately allocated to software as it involves decision logic and control of weapons firing commands. The requirement is consistent with the SRS context, particularly the Weapons System interface and targeting requirements. No ambiguous terms or missing acceptance criteria are present. Although it is a safety-related requirement, the SRS does not explicitly mark it as such, but it aligns with safety principles described in the Handbook guidance (§3.2.1.4) about software safety requirements preventing hazards. No direct NPR passages specifically mandate this exact requirement, so no SWE linkage is justified.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-015 was assessed as acceptable with no quality issues. It is clear, specific, testable, and appropriately allocated to software, aligning with safety principles though not explicitly marked as safety-related in the SRS. No gaps were logged for this requirement.

<a id="sfmc-req-016"></a>

### SFMC-REQ-016: NEEDS_REVIEW

> The targeting system shall be extremely accurate.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-016 states that the targeting system shall be extremely accurate but lacks a quantitative definition of accuracy, acceptance criteria, and qualification provisions. The term 'extremely accurate' is vague and undefined, making the requirement untestable and ambiguous. The SRS open items acknowledge the need to define required targeting accuracy. To improve, the requirement should specify measurable accuracy criteria and verification methods.
- **Supporting citations:** [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [HDBK 5.09 §3.3](#hdbk-3-3), [HDBK 5.09 §3.4](#hdbk-3-4)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4), [HDBK 5.09 §3.3](#hdbk-3-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2.1.1.3](#hdbk-3-2-1-1-3)
- **Agent:** 3 tool calls (0 refused). Note: The review for requirement SFMC-REQ-016 found that it is assessed but needs review due to major issues: the term "extremely accurate" is vague and undefined, making the requirement untestable and ambiguous. It also lacks qualification provisions or acceptance criteria for verifying accuracy. These gaps have been logged accordingly.

**Gaps (3)**

- **SFMC-REQ-016-G1** VAGUE_CRITERION (MAJOR, needs stakeholder input): The requirement uses the term 'extremely accurate' without defining what level of accuracy is required or how it will be measured or verified. This makes the requirement vague and untestable.
  - Evidence: "SFMC-REQ-016 — Targeting Performance The targeting system shall be extremely accurate." (§3.3 Targeting and Weapons); "7. Required targeting accuracy." (# 11. Open Items)
  - Recommendation: Define the required accuracy quantitatively and specify how it will be measured and verified. Include acceptance criteria and qualification provisions to ensure the requirement is testable and verifiable.
  - Based on: [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2)
- **SFMC-REQ-016-G2** MISSING_QUALIFICATION_PROVISIONS (MAJOR): The requirement does not include any qualification provisions or acceptance criteria describing how the accuracy of the targeting system will be verified or validated.
  - Evidence: "SFMC-REQ-016 — Targeting Performance The targeting system shall be extremely accurate." (§3.3 Targeting and Weapons)
  - Recommendation: Add qualification provisions such as test methods, analysis, or demonstrations to specify how the targeting accuracy will be verified.
  - Based on: [HDBK 5.09 §3.3](#hdbk-3-3)
- **SFMC-REQ-016-G3** UNDEFINED_TERM (MINOR, needs stakeholder input): The term 'extremely accurate' is not defined in the SRS or glossary, leading to ambiguity.
  - Evidence: "SFMC-REQ-016 — Targeting Performance The targeting system shall be extremely accurate." (§3.3 Targeting and Weapons); "7. Required targeting accuracy." (# 11. Open Items)
  - Recommendation: Define or clarify the term 'extremely accurate' within the SRS or provide a reference to a definition to avoid ambiguity.
  - Based on: [HDBK 5.09 §3.4](#hdbk-3-4)

<a id="sfmc-req-017"></a>

### SFMC-REQ-017: ACCEPTABLE

> When the Defensive System identifies an incoming threat, the SFMC shall display a threat warning to the pilot.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-017 is a clear and specific software requirement that mandates the SFMC to display a threat warning to the pilot upon identification of an incoming threat by the Defensive System. It is well aligned with the system overview and the defensive systems described in the SRS, specifically section 3.4 Defensive Systems. The requirement is verifiable by observing the display behavior in response to threat detection. There are no ambiguous terms or vague criteria. The requirement is consistent with the SRS scope and does not conflict with other requirements. No software allocation issues are identified as the SFMC software is responsible for pilot display functions and interfaces with the Defensive Systems. No applicable SWE linkage is justified based on the supplied NPR passages, as none explicitly address threat warning display or defensive system interaction. The requirement meets NASA-HDBK-2203-5.09 guidance for safety-related software requirements by specifying a safety-critical function (threat warning) that supports safe system behavior and pilot awareness.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1](#hdbk-3-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-017 was assessed as acceptable with no quality issues or gaps. It is clear, specific, verifiable, consistent, and aligned with safety-related software guidance. No gaps were logged for this requirement.

<a id="sfmc-req-018"></a>

### SFMC-REQ-018: ACCEPTABLE

> The SFMC shall clearly indicate which incoming threat represents the greatest danger to the spacecraft.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-018 is a clear and specific software requirement that mandates the SFMC to indicate the highest priority threat to the spacecraft. It is supported by the SRS section 3.4 Defensive Systems context and aligns with the mission need MN-04 for spacecraft protection against external threats. The requirement is well-formed, unambiguous, and verifiable by the presence of threat warnings and prioritization display functions. There is no explicit software allocation detail in the SRS beyond the SFMC responsibility, but this is consistent with the SFMC's role as the mission computer managing defensive systems. No safety or quality issues were identified based on the supplied Handbook guidance or NPR passages. No SWE linkage is justified as the NPR passages do not explicitly address threat prioritization or defensive display requirements.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-018 was assessed as acceptable with no quality issues or gaps. It is clear, specific, and verifiable, and aligns with the mission need for spacecraft protection. No gaps were logged.

<a id="sfmc-req-019"></a>

### SFMC-REQ-019: ACCEPTABLE

> When the spacecraft enters Combat mode, the SFMC shall activate the defensive shields.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-019 is a clear, specific, and testable functional requirement specifying that the SFMC software shall activate defensive shields upon entering Combat mode. The SRS defines Combat mode in section 1.3 Operational Modes as a mode where targeting and defensive functions are enabled, supporting the context of this requirement. The requirement is consistent with the SRS structure and scope, and no ambiguous terms or missing acceptance criteria are present. There is no explicit software allocation detail beyond the SFMC responsibility, which is appropriate given the SRS scope. No direct NPR passages justify linking to the specified SWE IDs. The requirement aligns with Handbook guidance on mode requirements (§3.2.1.2) and functional requirements (§1.b).
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2.1.2](#hdbk-3-2-1-2)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-019 states that when the spacecraft enters Combat mode, the SFMC shall activate the defensive shields. The review found the requirement to be acceptable, clear, specific, and testable, with no quality issues or gaps. It aligns with relevant NASA handbook guidance on mode and functional requirements.

<a id="sfmc-req-020"></a>

### SFMC-REQ-020: ACCEPTABLE

> The SFMC shall automatically deploy countermeasures against incoming guided weapons when automatic defense is enabled.

- **Software requirement:** YES
- **Review summary:** The requirement clearly states a functional behavior for the SFMC software to automatically deploy countermeasures against incoming guided weapons when automatic defense is enabled. It is specific, actionable, and verifiable within the context of the Defensive Systems described in the SRS (Section 2.5 and 3.4 Defensive Systems). The requirement aligns with the system overview and operational modes, particularly Combat mode where defensive functions are enabled. There is no ambiguity or undefined terminology in the requirement text. The SRS provides supporting context about Defensive Systems including shields and automated threat countermeasures (Section 2.5), and related requirements such as threat warning and shield activation (SFMC-REQ-017, SFMC-REQ-019). The requirement is consistent with the mission need MN-04 (spacecraft must protect itself against external threats). No direct linkage to the specified SWE requirements (SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, SWE-055) is justified by the supplied NPR passages, as none explicitly address automatic countermeasure deployment or defensive software functions. The requirement is well-formed per NASA-HDBK-2203-5.09 guidance (§3.2.1.1) on general functional requirements and is traceable within the SRS structure. Therefore, the requirement is acceptable with no quality issues.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.2.1.1](#hdbk-3-2-1-1), [HDBK 5.09 §3.4](#hdbk-3-4)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-020 was assessed as acceptable with no quality issues. It clearly states a functional behavior for automatic deployment of countermeasures against incoming guided weapons when automatic defense is enabled, and it aligns well with the system context and mission needs. No gaps were logged for this requirement.

<a id="sfmc-req-021"></a>

### SFMC-REQ-021: NEEDS_REVIEW

> The SFMC shall respond quickly to dangerous threats.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-021 mandates that the SFMC respond quickly to dangerous threats, which is a valid software requirement related to defensive system functionality. However, the requirement is vague and incomplete because it lacks measurable timing criteria and does not specify the nature of the response. It also lacks clarity on software allocation and integration with hardware and operator roles. These deficiencies reduce the requirement's verifiability and design guidance. Stakeholder input is needed to define precise response times, specific defensive actions, and allocation details to improve requirement quality and enable effective implementation and verification.
- **Supporting citations:** [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-021 states that the SFMC shall respond quickly to dangerous threats. The review found that while it is a valid software requirement, it is vague and incomplete due to lack of measurable timing criteria, unspecified response actions, and unclear allocation of responsibility among software components and integration with hardware and operator roles. These gaps have been logged for further attention.

**Gaps (3)**

- **SFMC-REQ-021-G1** VAGUE_CRITERION (MAJOR, needs stakeholder input): The requirement uses the vague term "respond quickly" without specifying measurable timing constraints or criteria for what constitutes an acceptable response time. This makes the requirement untestable and ambiguous.
  - Evidence: "SFMC-REQ-021 — Defensive Response The SFMC shall respond quickly to dangerous threats." (3.4 Defensive Systems)
  - Recommendation: Specify precise, measurable timing requirements for the response to dangerous threats, such as maximum allowable latency or response time thresholds, to enable verification and validation.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **SFMC-REQ-021-G2** UNSPECIFIED_RESPONSE (MAJOR, needs stakeholder input): The requirement does not specify what actions or behaviors constitute the "response" to dangerous threats, leaving the software allocation and implementation unclear.
  - Evidence: "SFMC-REQ-021 — Defensive Response The SFMC shall respond quickly to dangerous threats." (3.4 Defensive Systems)
  - Recommendation: Define the specific defensive actions or software behaviors expected when responding to dangerous threats to clarify software responsibilities and enable design and verification.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **SFMC-REQ-021-G3** ALLOCATION_UNCLEAR (MINOR, needs stakeholder input): The requirement does not clarify which software components or subsystems are responsible for the response, nor how this integrates with hardware or operator roles.
  - Evidence: "SFMC-REQ-021 — Defensive Response The SFMC shall respond quickly to dangerous threats." (3.4 Defensive Systems)
  - Recommendation: Clarify the allocation of this requirement within the software architecture and its interaction with hardware and operator roles, per NPR-7150.2D clause 4.1.4.
  - Based on: [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4)

<a id="sfmc-req-022"></a>

### SFMC-REQ-022: ACCEPTABLE

> The SFMC shall allow the pilot to transmit messages to fleet command.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-022 is clearly stated and specifies that the SFMC software must enable the pilot to transmit messages to fleet command. This is supported by the SRS section 3.6 Communications, which describes the Communications System as allowing message exchange with fleet command and includes related requirements (e.g., SFMC-REQ-023 for message reception). The requirement is unambiguous, verifiable, and aligns with the system overview and mission needs (MN-05). There is no explicit NPR passage directly addressing this specific requirement, so no SWE linkage is justified. The writing quality is acceptable per NASA-HDBK-2203-5.09 guidance, with clear, precise language and appropriate scope.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.1.2](#hdbk-3-1-2)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-022 states that the SFMC shall allow the pilot to transmit messages to fleet command. The review found the requirement to be acceptable, clearly stated, unambiguous, verifiable, and aligned with system and mission needs, with no quality issues or gaps reported.

<a id="sfmc-req-023"></a>

### SFMC-REQ-023: ACCEPTABLE

> The SFMC shall notify the pilot when a new fleet message is received.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-023 specifies that the Starhawk Space Fighter Mission Computer (SFMC) shall notify the pilot upon receipt of a new fleet message. This is a clear, concise, and verifiable functional requirement related to the communications subsystem, as supported by the SRS section 3.6 Communications, which includes message transmission and reception capabilities. The requirement is well-scoped within the SFMC software boundary and aligns with the mission need MN-05 (pilot communication with fleet command). There is no explicit software allocation detail beyond the SFMC software, which is appropriate given the SRS context. The requirement is free of ambiguity, uses defined terms consistent with the SRS, and includes no escape clauses or unverifiable absolutes. No relevant NPR passages directly mandate this specific notification function, so no SWE linkage is justified. The requirement meets NASA-HDBK-2203-5.09 guidance for clear and complete software requirements (§3, §3.1.2).
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §3.2.1](#hdbk-3-2-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-023 was assessed as acceptable with no quality issues found. It is clear, concise, verifiable, and aligns with relevant guidance and mission needs. No gaps were logged for this requirement.

<a id="sfmc-req-024"></a>

### SFMC-REQ-024: ACCEPTABLE

> The SFMC shall allow the pilot to designate an outgoing message as an emergency message.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-024 is a clear, testable software requirement specifying that the SFMC must allow the pilot to mark outgoing messages as emergency messages. It is consistent with the communications subsystem context described in the SRS (Section 2.6 Communications System) and the related communications requirements (SFMC-REQ-022 and SFMC-REQ-023). The requirement is precise and unambiguous, with no undefined terms or vague criteria. There is no explicit software allocation detail beyond the SFMC software responsibility, which is appropriate given the SRS scope. No direct NPR passages specifically mandate this functionality, so no SWE linkage is justified. The requirement aligns with best practices for SRS writing per NASA-HDBK-2203-5.09 guidance on clarity and completeness (§3, §3.7).
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-024 was assessed and found to be acceptable with no quality issues. It is clear, testable, and aligns with best practices for software requirements specification according to NASA guidance.

<a id="sfmc-req-025"></a>

### SFMC-REQ-025: NEEDS_REVIEW

> All important communications shall be securely encrypted.

- **Software requirement:** YES
- **Review summary:** The requirement mandates secure encryption for all important communications but lacks a clear definition of 'important communications' and does not specify encryption standards or acceptance criteria. These omissions reduce clarity and verifiability, requiring stakeholder input to define terms and security protocols.
- **Supporting citations:** [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8), [HDBK 5.09 §3.2.3.6](#hdbk-3-2-3-6)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8), [HDBK 5.09 §3.2.3.6](#hdbk-3-2-3-6), [HDBK 5.09 §3.2.3.1](#hdbk-3-2-3-1), [HDBK 5.09 §3](#hdbk-3)
- **Agent:** 3 tool calls (0 refused). Note: The tools found that the requirement SFMC-REQ-025 mandates secure encryption for all important communications but has major quality issues: the term "important communications" is undefined, and there are no specified encryption standards or acceptance criteria. These gaps have been logged for further attention.

**Gaps (2)**

- **SFMC-REQ-025-G1** UNDEFINED_TERM (MAJOR, needs stakeholder input): The term 'important communications' is undefined in the SRS, which creates ambiguity about the scope of communications that must be encrypted. This is noted as an open item (#4) in the SRS section 11, indicating a lack of clarity and potential for inconsistent implementation.
  - Evidence: "4. Definition of "important communication"." (11. Open Items); "SFMC-REQ-025 — Secure Communications All important communications shall be securely encrypted." (3.5 Communications)
  - Recommendation: Define 'important communications' explicitly in the SRS to clarify which communications require encryption. This will improve requirement clarity, verifiability, and implementation consistency.
  - Based on: [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8)
- **SFMC-REQ-025-G2** MISSING_ACCEPTANCE_CRITERIA (MAJOR, needs stakeholder input): The requirement lacks specific acceptance criteria such as encryption standards, algorithms, or protocols to be used, making it difficult to verify compliance. The SRS does not specify how encryption should be implemented or tested.
  - Evidence: "SFMC-REQ-025 — Secure Communications All important communications shall be securely encrypted." (3.5 Communications); "9. Required cybersecurity algorithms and standards." (11. Open Items)
  - Recommendation: Specify the encryption standards, algorithms, and protocols to be used for securing communications, and define acceptance criteria for verification and validation.
  - Based on: [HDBK 5.09 §3.2.3.6](#hdbk-3-2-3-6)

<a id="sfmc-req-026"></a>

### SFMC-REQ-026: ACCEPTABLE

> The SFMC shall monitor the health of the Navigation, Propulsion, Weapons, Defensive, and Communications systems.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-026 is a clear, specific, and testable functional requirement that mandates the SFMC to monitor the health of key spacecraft subsystems: Navigation, Propulsion, Weapons, Defensive, and Communications. This is supported by the SRS section 3.6 Vehicle Health Monitoring, which includes related requirements SFMC-REQ-027 through SFMC-REQ-030 that detail fault display, logging, and notification, confirming the monitoring function is within the software scope. The requirement aligns with the system overview in section 1.2 that identifies these subsystems and their interaction with the SFMC. The requirement is consistent with NASA-HDBK-2203-5.09 guidance (§3.2.1 Functional Requirements) emphasizing clear, specific, and testable functional requirements. There is no explicit NPR passage directly addressing subsystem health monitoring to justify SWE linkage; therefore, no SWE links are assigned. The requirement is well-written, unambiguous, and traceable within the SRS context.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2.1.1](#hdbk-3-2-1-1), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1](#hdbk-3-2-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-026 was assessed as acceptable with no quality issues. It is clear, specific, testable, and consistent with the SRS and NASA-HDBK-2203 guidance. No gaps were logged for this requirement.

<a id="sfmc-req-027"></a>

### SFMC-REQ-027: ACCEPTABLE

> When a monitored subsystem reports a fault, the SFMC shall display the affected subsystem and the reported fault to the pilot within 1 second.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-027 specifies that the SFMC software must display fault information from monitored subsystems to the pilot within 1 second. This is a clear, testable, and time-bound fault management requirement consistent with the Vehicle Health Monitoring context described in the SRS (Section 3.6 Vehicle Health Monitoring). The requirement aligns with fault management best practices described in NASA-HDBK-2203-5.09 §3.2.1.9, which emphasize timely fault detection, reporting, and operator notification to maintain system safety and reliability. The 1-second display latency is a measurable performance criterion supporting fault response timeliness. The requirement is well-scoped, unambiguous, and traceable within the SRS context. No ambiguous terms or missing acceptance criteria are present. No direct NPR passages specifically mandate this exact requirement or timing, so no SWE linkage is justified. Overall, the requirement is well-written and appropriately allocated as a software requirement.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-027 states that when a monitored subsystem reports a fault, the SFMC shall display the affected subsystem and the reported fault to the pilot within 1 second. The review found the requirement to be acceptable, clear, testable, and consistent with fault management best practices, with no quality issues or gaps identified.

<a id="sfmc-req-028"></a>

### SFMC-REQ-028: ACCEPTABLE

> The SFMC shall record detected spacecraft faults in a mission fault log.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-028 specifies that the SFMC software must record detected spacecraft faults in a mission fault log. This is a clear, verifiable software requirement consistent with the SRS context describing fault management and logging (see SFMC-REQ-026, SFMC-REQ-027, SFMC-REQ-029). The requirement aligns with fault management best practices described in NASA-HDBK-2203-5.09 §3.2.1.9, which emphasize fault detection, reporting, and logging to support diagnostics and recovery. The requirement is well-scoped, unambiguous, and testable by verifying the presence of fault records in the mission fault log. No allocation to hardware or other system components is indicated or necessary, as the requirement clearly pertains to software functionality. No NPR passages directly mandate this specific logging function, so no SWE linkage is justified. Overall, the requirement is well-written and appropriate for the SFMC software.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.1.2](#hdbk-3-1-2)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-028 states that the SFMC shall record detected spacecraft faults in a mission fault log. The review found the requirement to be acceptable, clear, verifiable, and consistent with fault management best practices from NASA-HDBK-2203-5.09. There were no quality issues or gaps identified.

<a id="sfmc-req-029"></a>

### SFMC-REQ-029: ACCEPTABLE

> For each recorded fault, the mission fault log shall contain: - fault identifier, - affected subsystem, - time of detection, and - fault description.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-029 specifies that the mission fault log must record key fault details including identifier, affected subsystem, detection time, and description. This is a clear, verifiable software requirement consistent with the SRS context on fault logging (see SFMC-REQ-028 and SFMC-REQ-027). It aligns with fault management best practices described in NASA-HDBK-2203-5.09 §3.2.1.9, which emphasize fault logging with timestamps and relevant details for diagnostics and recovery. The requirement is well-written, unambiguous, and traceable within the SRS. No allocation issues or quality deficiencies are identified.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-029 mandates that the mission fault log must include the fault identifier, affected subsystem, time of detection, and fault description. The review found this requirement to be clear, verifiable, and consistent with fault management best practices, with an acceptable quality status and no identified issues.

<a id="sfmc-req-030"></a>

### SFMC-REQ-030: NOT_ASSESSED

> The SFMC shall immediately notify the pilot of all critical faults.

- **Software requirement:** UNCERTAIN
- **Review summary:** Not assessed: the automated review failed after 3 attempts (ValueError: Ungrounded answer: quality issue 1: SRS excerpt not found in the SRS: '3. Definition of a **critical fault**.'). Rerun or review this requirement by hand.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.2.1.13](#hdbk-3-2-1-13)
- **Agent:** 3 tool calls (0 refused). Note: The automated review for requirement SFMC-REQ-030 was not assessed due to a failure after three attempts, specifically because the definition of "critical fault" was not found in the SRS. This gap has been logged for further manual review.

**Gaps (1)**

- **SFMC-REQ-030-G1** NOT_ASSESSED: Not assessed: the automated review failed after 3 attempts (ValueError: Ungrounded answer: quality issue 1: SRS excerpt not found in the SRS: '3. Definition of a **critical fault**.'). Rerun or review this requirement by hand.

<a id="sfmc-req-031"></a>

### SFMC-REQ-031: ACCEPTABLE

> The pilot shall be able to place the SFMC into Emergency mode using a dedicated cockpit control.

- **Software requirement:** YES
- **Review summary:** The requirement clearly states that the pilot must be able to place the SFMC into Emergency mode via a dedicated cockpit control. The SRS defines Emergency mode in section 1.3 Operational Modes, describing its purpose and context. The requirement is consistent with the SRS scope and is verifiable by the presence of a dedicated control and mode transition capability. The requirement is well-written, unambiguous, and traceable to the system's operational modes. No software allocation issues are identified. No applicable SWE linkage is found in the supplied NPR passages. The requirement aligns with NASA-HDBK-2203-5.09 guidance on mode requirements (§3.2.1.2) which emphasizes defining modes and their transitions, including Emergency mode. Therefore, the requirement is acceptable with no quality issues.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.2](#hdbk-3-2-1-2), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-031 states that the pilot shall be able to place the SFMC into Emergency mode using a dedicated cockpit control. The review found the requirement acceptable, well-written, unambiguous, verifiable, and consistent with the SRS scope and NASA guidance on mode requirements. No quality issues or gaps were identified.

<a id="sfmc-req-032"></a>

### SFMC-REQ-032: ACCEPTABLE

> While operating in Emergency mode, the SFMC shall prioritize life-support, navigation, and propulsion functions over nonessential spacecraft functions.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-032 specifies that in Emergency mode, the SFMC software must prioritize critical functions such as life-support, navigation, and propulsion over nonessential functions. This is a clear, specific, and testable functional requirement that aligns with the system's operational modes described in the SRS (Section 1.3). The requirement is well-scoped within the software domain as it defines software behavior during Emergency mode. There is no explicit allocation to hardware or other system components, so the software allocation is clear. The requirement is consistent with the SRS content and does not contain undefined terms or ambiguous language. No SWE linkage is justified because the NPR passages provided do not explicitly address prioritization of functions in emergency modes or similar software requirements. The requirement meets the Handbook guidance for functional requirements (§3.2.1) by being specific, traceable, and testable.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2.1.1](#hdbk-3-2-1-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-032 was assessed as acceptable with no quality issues. It clearly specifies that the SFMC shall prioritize life-support, navigation, and propulsion functions over nonessential functions while operating in Emergency mode, meeting the criteria for a well-formed functional requirement. No gaps were logged for this requirement.

<a id="sfmc-req-033"></a>

### SFMC-REQ-033: NEEDS_REVIEW

> If the spacecraft is seriously damaged, the SFMC shall automatically determine the safest destination.

- **Software requirement:** YES
- **Review summary:** The requirement is a valid software requirement but lacks definition of the key term 'safest destination' and does not clarify software allocation for determining it. These issues affect clarity and verifiability and require stakeholder input to resolve.
- **Supporting citations:** [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1](#hdbk-3-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-033 is a valid software requirement but has quality issues: the term "safest destination" is not defined, making it ambiguous and unverifiable, and the software allocation for determining the safest destination is unclear. These gaps have been logged for further stakeholder input.

**Gaps (2)**

- **SFMC-REQ-033-G1** UNDEFINED_TERM (MAJOR, needs stakeholder input): The term 'safest destination' is not defined in the SRS or supporting context, making the requirement ambiguous and unverifiable.
  - Evidence: "5. Definition of a safe location during an emergency." (11. Open Items)
  - Recommendation: Define 'safest destination' explicitly in the SRS or glossary to ensure clarity and verifiability of this requirement.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **SFMC-REQ-033-G2** ALLOCATION_UNCLEAR (MINOR, needs stakeholder input): The requirement states that SFMC shall automatically determine the safest destination but does not specify how this determination is made or what inputs or subsystems are involved.
  - Evidence: "SFMC-REQ-033 — Emergency Navigation If the spacecraft is seriously damaged, the SFMC shall automatically determine the safest destination." (3.6 Emergency Operation); "The SFMC exchanges commands and status information with these subsystems through the spacecraft data network." (1.2 System Overview)
  - Recommendation: Clarify the software allocation by specifying which SFMC components or subsystems are responsible for determining the safest destination and what criteria or data are used.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)

<a id="sfmc-req-034"></a>

### SFMC-REQ-034: NEEDS_REVIEW

> The SFMC shall be capable of automatically flying the spacecraft to a safe location during an emergency.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-034 mandates automatic flight to a safe location during emergencies. It is a valid software requirement but suffers from ambiguity due to the undefined term 'safe location' and lacks clear software allocation details. These issues should be addressed to improve clarity and verifiability.
- **Supporting citations:** [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.4](#hdbk-3-4)
- **Agent:** 3 tool calls (0 refused). Note: The review of requirement SFMC-REQ-034 found that it is a valid software requirement but has quality issues. The term "safe location" is undefined in the SRS, creating ambiguity, and the requirement lacks clear allocation of software functions or interfaces responsible for the emergency automatic flight capability. These gaps have been logged for further attention.

**Gaps (2)**

- **SFMC-REQ-034-G1** UNDEFINED_TERM (MAJOR, needs stakeholder input): The term 'safe location' used in the requirement is undefined in the SRS. The Open Items section (#11) explicitly lists 'Definition of a safe location during an emergency' as unresolved, which creates ambiguity in the requirement's meaning and verification.
  - Evidence: "5. Definition of a safe location during an emergency." (11. Open Items)
  - Recommendation: Define 'safe location' clearly in the SRS to remove ambiguity and enable verification of the requirement.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **SFMC-REQ-034-G2** ALLOCATION_UNCLEAR (MINOR): The requirement states that the SFMC shall be capable of automatic flight to a safe location during an emergency but does not specify the software functions or interfaces involved in this capability. The SRS does not explicitly allocate this function to specific software components or describe the interaction with subsystems such as Navigation or Propulsion for emergency automatic flight.
  - Evidence: "SFMC-REQ-005 — Autopilot When Autopilot mode is enabled, the SFMC shall control the spacecraft propulsion system to follow the selected route." (3.1 Navigation); "SFMC-REQ-034 — Emergency Autopilot The SFMC shall be capable of automatically flying the spacecraft to a safe location during an emergency." (4. Emergency Operation)
  - Recommendation: Clarify software allocation by specifying which software modules or interfaces are responsible for implementing the emergency automatic flight capability.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)

<a id="sfmc-req-035"></a>

### SFMC-REQ-035: NEEDS_REVIEW

> The pilot shall always be able to override automatic spacecraft controls.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-035 mandates that the pilot must always be able to override automatic spacecraft controls, which is a critical safety and operational capability. The requirement is stated clearly but lacks definition of key terms such as "automatic spacecraft controls," lacks qualification provisions for verification, and does not clarify allocation between software and hardware. These issues introduce ambiguity and risk in implementation and testing. Addressing these issues by defining terms, adding acceptance criteria, and clarifying allocation will improve the requirement's quality and utility.
- **Supporting citations:** [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3](#hdbk-3)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.e](#hdbk-1-e), [HDBK 5.09 §1.c](#hdbk-1-c)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-035 states that the pilot shall always be able to override automatic spacecraft controls. The review found that the requirement needs further review due to major issues: the term "automatic spacecraft controls" is undefined, there are no qualification provisions for verifying the override capability, and the allocation of responsibility between software and hardware is unclear. These gaps have been logged for further action.

**Gaps (3)**

- **SFMC-REQ-035-G1** UNDEFINED_TERM (MAJOR, needs stakeholder input): The requirement uses the term "automatic spacecraft controls" without defining what specific controls or systems are included. The SRS does not provide a clear definition or scope for "automatic spacecraft controls," which leads to ambiguity in implementation and verification.
  - Evidence: "The pilot shall always be able to override automatic spacecraft controls." (SFMC-REQ-035); "The spacecraft supports the following operating modes: 1. Standby — spacecraft is powered but not performing a mission. 2. Manual Flight — the pilot directly controls spacecraft movement. 3. Autopilot — the SFMC controls the spacecraft toward a pilot-selected destination. 4. Combat — targeting and defensive functions are enabled. 5. Emergency — the SFMC prioritizes crew survival and spacecraft recovery." (1.3 Operational Modes)
  - Recommendation: Define "automatic spacecraft controls" explicitly within the SRS or link this term to specific subsystems or modes (e.g., Autopilot mode, automatic defensive countermeasures). Clarify the scope of pilot override to ensure unambiguous implementation and verification.
  - Based on: [HDBK 5.09 §3.1.2](#hdbk-3-1-2)
- **SFMC-REQ-035-G2** MISSING_QUALIFICATION_PROVISIONS (MAJOR, needs stakeholder input): The requirement does not specify how the pilot override capability will be verified or validated. There are no acceptance criteria or qualification provisions stated for this critical safety-related function.
  - Evidence: "The pilot shall always be able to override automatic spacecraft controls." (SFMC-REQ-035)
  - Recommendation: Add qualification provisions specifying how the pilot override functionality will be tested or demonstrated, including timing, reliability, and conditions under which override must be possible.
  - Based on: [HDBK 5.09 §1.c](#hdbk-1-c)
- **SFMC-REQ-035-G3** ALLOCATION_UNCLEAR (MINOR): The requirement does not specify whether the pilot override is a software responsibility alone or involves hardware or human factors considerations. The SRS does not allocate this requirement explicitly to software or hardware components.
  - Evidence: "The pilot shall always be able to override automatic spacecraft controls." (SFMC-REQ-035); "The SFMC shall receive pilot commands from the cockpit controls." (2.1 Pilot Interface)
  - Recommendation: Clarify the allocation of pilot override capability between software and hardware, and specify interfaces or mechanisms involved in the override process.
  - Based on: [HDBK 5.09 §3](#hdbk-3)

<a id="sfmc-req-036"></a>

### SFMC-REQ-036: ACCEPTABLE

> The SFMC shall become operational within 30 seconds after spacecraft computer power is applied.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-036 specifies a clear, testable performance requirement for the SFMC startup time, stating it shall become operational within 30 seconds after power application. This is a non-functional performance requirement consistent with the SRS section 5 Performance Requirements where SFMC-REQ-036 is listed. The requirement is specific, measurable, and traceable within the SRS. There is no ambiguous terminology or missing acceptance criteria. The requirement is software relevant as it defines a software operational timing constraint. No direct NPR SWE linkage is justified since the NPR passages provided do not explicitly address startup timing requirements. The Handbook guidance (NASA-HDBK-2203-5.09 §1.b and §3.2) supports that performance and timing requirements are appropriate content for an SRS. Therefore, the requirement is well-formed and acceptable.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-036 states that the SFMC shall become operational within 30 seconds after spacecraft computer power is applied. The review found the requirement to be acceptable, clear, testable, specific, measurable, and traceable, with no quality issues or ambiguities. It is consistent with the SRS performance requirements and supported by handbook guidance on performance and timing requirements.

<a id="sfmc-req-037"></a>

### SFMC-REQ-037: NEEDS_REVIEW

> The SFMC shall respond to pilot commands without noticeable delay.

- **Software requirement:** YES
- **Review summary:** The requirement is a valid software requirement but lacks a clear, measurable performance criterion for response time, making it vague and untestable. It needs refinement to specify an acceptable maximum response time.
- **Supporting citations:** [HDBK 5.09 §3.2.2.1](#hdbk-3-2-2-1)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2.2.1](#hdbk-3-2-2-1), [HDBK 5.09 §3](#hdbk-3)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-037 states that the SFMC shall respond to pilot commands without noticeable delay. The review found that while it is a valid software requirement, it lacks a clear, measurable performance criterion for response time, making it vague and untestable. A major quality issue was logged recommending specifying a measurable maximum response time to make the requirement testable and verifiable.

**Gaps (1)**

- **SFMC-REQ-037-G1** VAGUE_CRITERION (MAJOR, needs stakeholder input): The requirement states that the SFMC shall respond to pilot commands without noticeable delay but does not specify what constitutes a 'noticeable delay'. This makes the requirement vague and untestable as there is no quantitative or qualitative criterion for acceptable response time.
  - Evidence: "The SFMC shall respond to pilot commands without noticeable delay." (SFMC-REQ-037); "Maximum acceptable response time for pilot commands." (11. Open Items, item 8)
  - Recommendation: Specify a measurable maximum response time for pilot commands, for example, a maximum latency in milliseconds or seconds, to make the requirement testable and verifiable.
  - Based on: [HDBK 5.09 §3.2.2.1](#hdbk-3-2-2-1)

<a id="sfmc-req-038"></a>

### SFMC-REQ-038: ACCEPTABLE

> During normal operation, the SFMC shall update flight information displayed to the pilot at least 10 times per second.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-038 specifies a performance criterion for the SFMC software to update flight information displayed to the pilot at a minimum frequency of 10 Hz during normal operation. This is a clear, specific, and measurable software requirement consistent with the SRS content and structure. The requirement is supported by the SRS section 5 Performance Requirements, which includes SFMC-REQ-038 as the display update frequency requirement. The requirement is well-formed, unambiguous, and verifiable by observing the update rate of the pilot display. There is no explicit software allocation detail beyond the SFMC software responsibility implied by the SRS scope and system overview. No NASA SWE references are directly applicable based on the supplied NPR passages. The requirement aligns with NASA-HDBK-2203-5.09 guidance on SRS content and clarity (§3, §3.4).
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.2.1](#hdbk-3-2-1)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-038 states that during normal operation, the SFMC shall update flight information displayed to the pilot at least 10 times per second. The review found this requirement to be acceptable, clear, specific, measurable, and verifiable, with no quality issues or gaps identified. It aligns with relevant SRS content and NASA handbook guidance.

<a id="sfmc-req-039"></a>

### SFMC-REQ-039: ACCEPTABLE

> The SFMC shall operate continuously for missions lasting up to 72 hours.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-039 specifies that the Starhawk Space Fighter Mission Computer (SFMC) must operate continuously for missions lasting up to 72 hours. This is a clear, specific, and testable performance requirement related to mission duration. The full SRS context (Section 5 Performance Requirements) includes this requirement explicitly, supporting its clarity and completeness. There is no explicit software allocation detail in the SRS for this requirement, but it is clearly a software performance requirement. No ambiguous terms or undefined concepts are present. The requirement aligns with mission need MN-08, which states that the mission computer must remain operational throughout a mission. No SWE linkage is justified by the supplied NPR passages, as none explicitly address continuous operation duration requirements. The requirement is well-formed and consistent with NASA-HDBK-2203-5.09 guidance on SRS content and quality.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §3.4](#hdbk-3-4)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-039 was assessed as acceptable and clearly specifies that the SFMC shall operate continuously for missions lasting up to 72 hours. There were no quality issues or gaps found in the review.

<a id="sfmc-req-040"></a>

### SFMC-REQ-040: NEEDS_REVIEW

> The SFMC software shall never crash during a mission.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-040 states that the SFMC software shall never crash during a mission, which is a critical reliability requirement. However, it is expressed as an absolute, unverifiable statement lacking measurable acceptance criteria and allocation details. The requirement needs refinement to specify fault tolerance, error handling, and recovery mechanisms with measurable criteria to be verifiable and implementable.
- **Supporting citations:** [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §1.b](#hdbk-1-b), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1](#hdbk-1)
- **Agent:** 3 tool calls (0 refused). Note: The review for requirement SFMC-REQ-040 indicates that the requirement states the software shall never crash during a mission, which is an absolute and generally unverifiable statement. It lacks measurable acceptance criteria and does not specify software allocation details. Three gaps were logged related to these quality issues.

**Gaps (3)**

- **SFMC-REQ-040-G1** UNVERIFIABLE_ABSOLUTE (MAJOR, needs stakeholder input): The requirement states that the software shall never crash during a mission, which is an absolute statement that is generally unverifiable in practice because it implies zero probability of failure over the entire mission duration. This makes the requirement untestable and unrealistic as software can have faults or unexpected conditions.
  - Evidence: "SFMC-REQ-040 — Software Failure The SFMC software shall never crash during a mission." (§6 Reliability and Fault Tolerance)
  - Recommendation: Reformulate the requirement to specify acceptable reliability metrics, fault tolerance, error handling, and recovery mechanisms rather than an absolute prohibition on crashes. Include measurable criteria such as maximum allowable failure rate or required fault recovery capabilities.
  - Based on: [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **SFMC-REQ-040-G2** MISSING_ACCEPTANCE_CRITERIA (MAJOR, needs stakeholder input): The requirement lacks acceptance criteria or measurable parameters to verify compliance, such as definitions of what constitutes a crash, how to detect it, or how to demonstrate compliance during testing.
  - Evidence: "SFMC-REQ-040 — Software Failure The SFMC software shall never crash during a mission." (§6 Reliability and Fault Tolerance)
  - Recommendation: Add clear acceptance criteria that define how to verify that the software meets the reliability expectations, including test methods, fault injection, or monitoring during mission simulations.
  - Based on: [HDBK 5.09 §1.b](#hdbk-1-b)
- **SFMC-REQ-040-G3** ALLOCATION_UNCLEAR (MINOR): The requirement does not specify software allocation details such as which software components or modules are responsible for preventing crashes or how the software interacts with hardware or operator to achieve this goal.
  - Evidence: "SFMC-REQ-040 — Software Failure The SFMC software shall never crash during a mission." (§6 Reliability and Fault Tolerance)
  - Recommendation: Clarify the software allocation and interfaces related to fault tolerance and error handling to ensure traceability and implementation clarity.
  - Based on: [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4)

<a id="sfmc-req-041"></a>

### SFMC-REQ-041: ACCEPTABLE

> If a recoverable software fault occurs, the SFMC shall recover automatically without requiring pilot intervention.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-041 mandates automatic recovery from recoverable software faults without pilot intervention, which is a clear, testable, and safety-critical software fault management requirement. It is well supported by the SRS context in section 6 and aligns directly with NPR-7150.2D clause 4.1.4 on software safety constraints and mitigations. The requirement is appropriately allocated to software and meets quality criteria per NASA-HDBK-2203-5.09 guidance on fault management and software safety requirements.
- **Supporting citations:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.2.1.13](#hdbk-3-2-1-13)
- **Agent:** 2 tool calls (0 refused). Note: The review for requirement SFMC-REQ-041 found it to be acceptable with no quality issues. It is a clear and testable software fault management requirement that mandates automatic recovery from recoverable software faults without pilot intervention, aligning directly with NPR-7150.2D clause 4.1.4 and supported by the SRS context.

<a id="sfmc-req-042"></a>

### SFMC-REQ-042: NEEDS_REVIEW

> Recovery from a software fault shall not cause the loss of important mission data.

- **Software requirement:** YES
- **Review summary:** The requirement addresses fault recovery to prevent loss of important mission data, which is critical for mission success and safety. However, the term 'important mission data' is undefined, and the requirement lacks measurable acceptance criteria, reducing clarity and verifiability. No direct NPR SWE linkage is justified due to lack of explicit references. Improvements are needed to define key terms and acceptance criteria.
- **Supporting citations:** [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 3 tool calls (0 refused). Note: The review for requirement SFMC-REQ-042 indicates that it addresses fault recovery to prevent loss of important mission data, which is critical for mission success and safety. However, the term "important mission data" is undefined, and the requirement lacks measurable acceptance criteria, reducing clarity and verifiability. Two major quality issues were logged regarding these gaps.

**Gaps (2)**

- **SFMC-REQ-042-G1** UNDEFINED_TERM (MAJOR, needs stakeholder input): The term 'important mission data' is not defined in the SRS or supporting context, making the requirement ambiguous and unverifiable.
  - Evidence: "Definition of "important communication"." (11. Open Items, item 4)
  - Recommendation: Define 'important mission data' explicitly in the SRS or glossary to ensure clarity and verifiability of the requirement.
  - Based on: [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9)
- **SFMC-REQ-042-G2** MISSING_ACCEPTANCE_CRITERIA (MAJOR, needs stakeholder input): The requirement lacks acceptance criteria or measurable conditions to verify that recovery does not cause loss of important mission data.
  - Evidence: "Recovery from a software fault shall not cause the loss of important mission data." (6. Reliability and Fault Tolerance, SFMC-REQ-042)
  - Recommendation: Add specific acceptance criteria such as defining what data must be preserved, how data integrity is verified after recovery, and test methods.
  - Based on: [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9)

<a id="sfmc-req-043"></a>

### SFMC-REQ-043: ACCEPTABLE

> If a spacecraft subsystem becomes unavailable, the SFMC shall continue operating using the remaining available systems whenever possible.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-043 specifies that the SFMC software must continue operation using remaining available systems if a spacecraft subsystem becomes unavailable. This is a clear, testable, and traceable software requirement addressing fault tolerance and degraded operation. The SRS section 6 (Reliability and Fault Tolerance) context supports this requirement, and it aligns with the system's need for continuous operation (MN-08). The requirement is well-written, unambiguous, and consistent with the SRS scope. No SWE linkage is justified as the NPR passages for SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, and SWE-055 do not specifically address degraded operation or fault tolerance at this level. Handbook guidance (§3.2.1.9) supports the importance of fault management requirements but does not mandate a specific SWE linkage. Therefore, the requirement is acceptable with no quality issues.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3.2.1.1](#hdbk-3-2-1-1)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-043 states that if a spacecraft subsystem becomes unavailable, the SFMC shall continue operating using the remaining available systems whenever possible. The review found this requirement to be clear, testable, traceable, and acceptable with no quality issues. It addresses fault tolerance and degraded operation appropriately and aligns with relevant SRS context and handbook guidance.

<a id="sfmc-req-044"></a>

### SFMC-REQ-044: NEEDS_REVIEW

> The SFMC shall maintain a mission log.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-044 mandates that the SFMC maintain a mission log, which is a valid software requirement given the SFMC's role. However, the requirement lacks definition of the term 'mission log' and acceptance criteria necessary for verification. The allocation to software is implied but not explicitly justified. Additional clarification and detail are needed to improve requirement quality and enable effective implementation and validation.
- **Supporting citations:** [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2.1](#hdbk-3-2-1)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1.1](#hdbk-3-1-1), [HDBK 5.09 §3.5](#hdbk-3-5), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3.2.1](#hdbk-3-2-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-044 states that the SFMC shall maintain a mission log. The review found that while this is a valid software requirement, it has major issues including an undefined term "mission log," missing acceptance criteria for verification, and a minor issue regarding unclear allocation to software. These gaps have been logged for further attention.

**Gaps (3)**

- **SFMC-REQ-044-G1** UNDEFINED_TERM (MAJOR, needs stakeholder input): The requirement states that the SFMC shall maintain a mission log but does not define what constitutes a 'mission log' or specify its contents, format, or scope. This term is ambiguous without further elaboration, which is necessary for clear implementation and verification.
  - Evidence: "SFMC-REQ-044 — Mission Log The SFMC shall maintain a mission log." (7. Data Requirements); "SFMC-REQ-045 — Mission Log Events The mission log shall record: - changes in operating mode, - pilot commands, - detected faults, - weapons firing events, - emergency events, and - communications with fleet command." (7. Data Requirements)
  - Recommendation: Clarify the definition of 'mission log' within the SRS or by reference to a glossary or supporting document. Include details on the log's purpose, contents, format, and any constraints or performance requirements to ensure unambiguous understanding and verifiability.
  - Based on: [HDBK 5.09 §3.4](#hdbk-3-4)
- **SFMC-REQ-044-G2** MISSING_ACCEPTANCE_CRITERIA (MAJOR, needs stakeholder input): The requirement does not specify acceptance criteria such as how the mission log is maintained, performance requirements, storage capacity, or how completeness and integrity of the log are ensured. Without acceptance criteria, verification and validation of this requirement are not possible.
  - Evidence: "SFMC-REQ-044 — Mission Log The SFMC shall maintain a mission log." (7. Data Requirements); "SFMC-REQ-047 — Log Capacity The mission log shall contain sufficient storage for an entire mission." (7. Data Requirements)
  - Recommendation: Add explicit acceptance criteria for the mission log requirement, including storage capacity, data retention, update frequency, and integrity checks to enable verification and validation.
  - Based on: [HDBK 5.09 §3.4](#hdbk-3-4)
- **SFMC-REQ-044-G3** ALLOCATION_UNCLEAR (MINOR): The requirement states that the SFMC shall maintain a mission log but does not specify whether this is a software-only responsibility or if hardware or other subsystems are involved. The allocation of this requirement to software is implied but not explicitly justified.
  - Evidence: "SFMC-REQ-044 — Mission Log The SFMC shall maintain a mission log." (7. Data Requirements)
  - Recommendation: Explicitly state the allocation of the mission log maintenance to the SFMC software and clarify any hardware or subsystem dependencies if applicable.
  - Based on: [HDBK 5.09 §3.2.1](#hdbk-3-2-1)

<a id="sfmc-req-045"></a>

### SFMC-REQ-045: ACCEPTABLE

> The mission log shall record: - changes in operating mode, - pilot commands, - detected faults, - weapons firing events, - emergency events, and - communications with fleet command.

- **Software requirement:** YES
- **Review summary:** SFMC-REQ-045 specifies that the mission log shall record various event types including changes in operating mode, pilot commands, detected faults, weapons firing events, emergency events, and communications with fleet command. This requirement is clearly stated and supported by related requirements SFMC-REQ-044 (mission log maintenance), SFMC-REQ-046 (event time stamping), and SFMC-REQ-047 (log capacity), providing completeness and traceability within the SRS. The requirement is functional, specific, and testable as per NASA-HDBK-2203-5.09 §3.2.1 guidance. No ambiguous terms or missing acceptance criteria are present. No direct NPR passages justify linking to SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, or SWE-055 for this requirement. Therefore, the requirement is assessed as a valid software requirement with acceptable quality and no SWE links.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.5](#hdbk-3-5), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.4](#hdbk-3-4)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-045 was assessed as a valid software requirement with acceptable quality and no quality issues. It is clearly stated, functional, specific, testable, and supported by related requirements for completeness and traceability. No gaps were found that require logging.

<a id="sfmc-req-046"></a>

### SFMC-REQ-046: ACCEPTABLE

> Each mission-log entry shall include the spacecraft mission time at which the event occurred.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-046 specifies that each mission-log entry must include the spacecraft mission time of the event. This is a clear, specific, and verifiable software requirement related to data recording within the SFMC software. The full SRS context in section 7 Data Requirements (SFMC-REQ-044 to SFMC-REQ-047) supports this requirement by defining the mission log and its contents, including event times (SFMC-REQ-029 also mentions time of detection for faults). The requirement is well-written, unambiguous, and consistent with the SRS scope and definitions. There is no explicit software allocation issue since the mission log is a software function. No applicable SWE linkage is justified by the supplied NPR passages, as none specifically address mission log time stamping or data recording requirements. The requirement aligns with good SRS practices per NASA-HDBK-2203-5.09 guidance on clarity and completeness (§3, §3.1.2).
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.5](#hdbk-3-5), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-046 states that each mission-log entry shall include the spacecraft mission time at which the event occurred. The review found this requirement to be clear, specific, verifiable, and acceptable with no quality issues or gaps.

<a id="sfmc-req-047"></a>

### SFMC-REQ-047: NEEDS_REVIEW

> The mission log shall contain sufficient storage for an entire mission.

- **Software requirement:** YES
- **Review summary:** The requirement is a valid software requirement specifying mission log storage capacity. However, it lacks a clear, measurable criterion for 'sufficient storage,' which is necessary for verification and implementation. The SRS itself notes this as an open item, indicating incomplete specification. No direct NPR passages justify linking to SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, or SWE-055 for this requirement.
- **Supporting citations:** [HDBK 5.09 §3.4](#hdbk-3-4)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [HDBK 5.09 §3.5](#hdbk-3-5), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.1.1](#hdbk-3-1-1)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-047 states that the mission log shall contain sufficient storage for an entire mission. The review found that while it is a valid software requirement, it lacks a clear, measurable criterion for "sufficient storage," making it vague and unverifiable. This issue is noted as an open item in the SRS. The gap has been logged accordingly.

**Gaps (1)**

- **SFMC-REQ-047-G1** VAGUE_CRITERION (MAJOR, needs stakeholder input): The requirement states that the mission log shall contain sufficient storage for an entire mission but does not specify what 'sufficient storage' means. The SRS itself identifies this as an open item (#6 in section 11) indicating the required mission-log storage capacity is not defined. This lack of quantification makes the requirement vague and unverifiable.
  - Evidence: "SFMC-REQ-047 — Log Capacity The mission log shall contain sufficient storage for an entire mission." (Section 7.6); "6. Required mission-log storage capacity." (Section 11 Open Items)
  - Recommendation: Specify the exact storage capacity or criteria that define 'sufficient storage' for the mission log, such as maximum mission duration, expected event volume, or data size limits, to make the requirement measurable and verifiable.
  - Based on: [HDBK 5.09 §3.4](#hdbk-3-4)

<a id="sfmc-req-048"></a>

### SFMC-REQ-048: NEEDS_REVIEW

> The SFMC shall verify that the pilot is authorized before enabling spacecraft operation.

- **Software requirement:** YES
- **Review summary:** SFMC-REQ-048 requires the SFMC to verify pilot authorization before enabling spacecraft operation, addressing a critical security function. The requirement is a valid software requirement but lacks detail on the authorization method and verification approach, which impairs implementation and verification. It also lacks explicit traceability to mission needs. No direct SWE linkage is justified based on the supplied NPR passages.
- **Supporting citations:** [HDBK 5.09 §1.b](#hdbk-1-b)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3.3](#hdbk-3-3), [HDBK 5.09 §3.4](#hdbk-3-4), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-048 mandates that the SFMC verify pilot authorization before enabling spacecraft operation. The review found that the requirement is valid but needs more detail on how authorization is verified and lacks explicit traceability to mission needs. Two quality issues were logged regarding unspecified verification methods and incomplete traceability.

**Gaps (2)**

- **SFMC-REQ-048-G1** UNSPECIFIED_RESPONSE (MAJOR, needs stakeholder input): The requirement mandates verification of pilot authorization before enabling spacecraft operation but does not specify how this verification is to be performed or what constitutes authorization. This lack of detail makes the requirement difficult to implement and verify.
  - Evidence: "SFMC-REQ-048 — Pilot Authentication The SFMC shall verify that the pilot is authorized before enabling spacecraft operation." (§8. Security Requirements)
  - Recommendation: Specify the method of pilot authorization verification, including criteria for authorization, authentication mechanisms, and how the system responds to unauthorized attempts. Include qualification provisions for verification and validation of this requirement.
  - Based on: [HDBK 5.09 §1.b](#hdbk-1-b)
- **SFMC-REQ-048-G2** INCOMPLETE_TRACEABILITY (MINOR): The requirement does not include traceability to mission needs or higher-level requirements explicitly, although the SRS introduction mentions mission needs related to unauthorized control prevention.
  - Evidence: "SFMC-REQ-048 — Pilot Authentication The SFMC shall verify that the pilot is authorized before enabling spacecraft operation." (§8. Security Requirements); "MN-10 \| Unauthorized users must not be able to control the spacecraft." (# 10. Requirement Traceability)
  - Recommendation: Explicitly link this requirement to mission need MN-10 in the SRS to improve traceability.
  - Based on: [HDBK 5.09 §1.b](#hdbk-1-b)

<a id="sfmc-req-049"></a>

### SFMC-REQ-049: ACCEPTABLE

> The SFMC shall reject unauthorized commands received through the spacecraft communications system.

- **Software requirement:** YES
- **Review summary:** The requirement clearly specifies that the SFMC software must reject unauthorized commands received via the spacecraft communications system, which is a functional security requirement. The SRS context in section 2.6 Communications System and section 8 Security Requirements supports this allocation to software. The requirement is specific, testable, and traceable to mission need MN-10 (Unauthorized users must not be able to control the spacecraft). There are no ambiguous terms or missing acceptance criteria. The requirement aligns with NASA-HDBK-2203-5.09 guidance §1.b on including security and privacy requirements in the SRS. No direct NPR SWE references are justified as the requirement is a straightforward functional security requirement without explicit NPR passages on command authorization or rejection.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-049 states that the SFMC shall reject unauthorized commands received through the spacecraft communications system. The review found the requirement to be acceptable, specific, testable, and traceable to a mission need, with no quality issues or gaps identified.

<a id="sfmc-req-050"></a>

### SFMC-REQ-050: NEEDS_REVIEW

> The SFMC shall use state-of-the-art security techniques to protect the spacecraft from cyberattack.

- **Software requirement:** YES
- **Review summary:** The requirement mandates use of state-of-the-art security techniques to protect the spacecraft from cyberattack, which is a valid software requirement. However, it is vague and lacks specificity on the security methods, standards, and measurable criteria. It also lacks detail on response to attacks and software allocation. These deficiencies require clarification and elaboration to ensure the requirement is testable, verifiable, and implementable.
- **Supporting citations:** [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8), [HDBK 5.09 §1.b](#hdbk-1-b)
- **Checked against:** [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §1.b](#hdbk-1-b)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-050 mandates the use of state-of-the-art security techniques to protect the spacecraft from cyberattack. The review found the requirement valid but needing review due to vagueness in defining "state-of-the-art" techniques, lack of specification on response to attacks, and unclear allocation of security responsibilities within the software. These gaps have been logged for further action.

**Gaps (3)**

- **SFMC-REQ-050-G1** VAGUE_CRITERION (MAJOR, needs stakeholder input): The requirement uses the phrase "state-of-the-art security techniques" which is vague and not specific enough to be testable or verifiable. It lacks definition of what constitutes state-of-the-art, which algorithms, protocols, or standards are to be used, and how protection effectiveness is measured.
  - Evidence: "SFMC-REQ-050 — Security The SFMC shall use state-of-the-art security techniques to protect the spacecraft from cyberattack." (§8. Security Requirements); "9. Required cybersecurity algorithms and standards." (# 11. Open Items)
  - Recommendation: Specify explicit security requirements including the algorithms, protocols, encryption standards, authentication methods, and other security controls to be used. Define measurable criteria for security effectiveness and compliance with relevant standards.
  - Based on: [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8)
- **SFMC-REQ-050-G2** UNSPECIFIED_RESPONSE (MINOR, needs stakeholder input): The requirement does not specify how the SFMC should respond to detected cyberattacks or security breaches, nor does it specify monitoring, logging, or recovery actions.
  - Evidence: "SFMC-REQ-050 — Security The SFMC shall use state-of-the-art security techniques to protect the spacecraft from cyberattack." (§8. Security Requirements)
  - Recommendation: Include requirements for detection, logging, alerting, and response to cyberattacks to ensure comprehensive security coverage.
  - Based on: [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8)
- **SFMC-REQ-050-G3** ALLOCATION_UNCLEAR (MINOR): The requirement does not specify which software components or subsystems within the SFMC are responsible for implementing the security techniques.
  - Evidence: "SFMC-REQ-050 — Security The SFMC shall use state-of-the-art security techniques to protect the spacecraft from cyberattack." (§8. Security Requirements)
  - Recommendation: Clarify the software allocation for security functions, identifying which modules or interfaces are responsible for security enforcement.
  - Based on: [HDBK 5.09 §1.b](#hdbk-1-b)

<a id="sfmc-req-051"></a>

### SFMC-REQ-051: ACCEPTABLE

> The SFMC software shall execute on the Starhawk Flight Computer.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-051 specifies that the SFMC software must run on the Starhawk Flight Computer. This is a clear, specific, and testable software requirement that defines a hardware platform constraint. The full SRS identifies the Starhawk Flight Computer as the hardware platform for the SFMC software (Section 9 Constraints, SFMC-REQ-051). The requirement is consistent with the SRS scope and content guidance from NASA-HDBK-2203-5.09 §1.b, which recommends including hardware platform constraints in the SRS. There is no explicit NPR passage linking this requirement to SWE-050, SWE-051, SWE-184, SWE-053, SWE-054, or SWE-055, so no SWE links are justified. The requirement is well-written, unambiguous, and appropriately allocated as a software requirement specifying the execution platform.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §1.b](#hdbk-1-b), [HDBK 5.09 §1](#hdbk-1), [HDBK 5.09 §3.2](#hdbk-3-2), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §1.e](#hdbk-1-e)
- **Agent:** 2 tool calls (0 refused). Note: The requirement SFMC-REQ-051 states that the SFMC software shall execute on the Starhawk Flight Computer. The review found this requirement to be acceptable, clear, specific, and testable, with no quality issues. It aligns with NASA-HDBK-2203 guidance on including hardware platform constraints in software requirements. There were no SWE links identified for this requirement.

<a id="sfmc-req-052"></a>

### SFMC-REQ-052: ACCEPTABLE

> The SFMC shall communicate with spacecraft subsystems using the Starhawk spacecraft data network.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-052 specifies that the SFMC software must communicate with spacecraft subsystems via the Starhawk spacecraft data network. This is clearly stated in section 9 Constraints, requirement SFMC-REQ-052 of the SRS (Locator: '9. Constraints', Excerpt: 'The SFMC shall communicate with spacecraft subsystems using the Starhawk spacecraft data network.'). The SRS provides context in section 1.2 System Overview that the SFMC exchanges commands and status information with subsystems through the spacecraft data network, confirming the requirement's relevance and clarity. The requirement is specific, verifiable, and consistent with the system overview. No ambiguous terms or missing acceptance criteria are present. The Handbook guidance (§3.2.3.6) emphasizes the importance of communication interface requirements specifying protocols, data formats, and security, but the SRS does not detail these aspects here, which is acceptable at this level of requirement abstraction. No NPR passages directly mandate this specific communication interface requirement, so no SWE linkage is justified. Overall, the requirement is well-formed and suitable for software allocation.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.1.3](#hdbk-3-1-3), [HDBK 5.09 §3.2.3](#hdbk-3-2-3), [HDBK 5.09 §3.2.3.6](#hdbk-3-2-3-6), [HDBK 5.09 §3.2.1](#hdbk-3-2-1), [HDBK 5.09 §3.2](#hdbk-3-2)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-052 was assessed as acceptable with no quality issues or gaps. It clearly states that the SFMC shall communicate with spacecraft subsystems using the Starhawk spacecraft data network, and it is specific, verifiable, and consistent with the system overview. No gaps were logged for this requirement.

<a id="sfmc-req-053"></a>

### SFMC-REQ-053: NEEDS_REVIEW

> Authorized maintenance personnel shall be able to install updated SFMC software while the spacecraft is in Standby mode.

- **Software requirement:** YES
- **Review summary:** The requirement SFMC-REQ-053 specifies that authorized maintenance personnel must be able to install updated SFMC software while the spacecraft is in Standby mode. It is a valid software requirement but lacks definitions for key terms such as 'authorized maintenance personnel', does not include qualification provisions for verifying update installation, and does not clarify software allocation for the update process. No direct linkage to the specified SWE requirements is supported by the supplied NPR passages.
- **Supporting citations:** [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3.2.2.3](#hdbk-3-2-2-3)
- **Checked against:** [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.1.2](#hdbk-3-1-2), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3.7](#hdbk-3-7), [HDBK 5.09 §3.2.2.3](#hdbk-3-2-2-3)
- **Agent:** 3 tool calls (0 refused). Note: The review for requirement SFMC-REQ-053 found that it is a valid software requirement but has minor quality issues. The term "Authorized maintenance personnel" is undefined, qualification provisions for verifying software installation are missing, and the software allocation for the update process is unclear. These gaps have been logged for further attention.

**Gaps (3)**

- **SFMC-REQ-053-G1** UNDEFINED_TERM (MINOR, needs stakeholder input): The term 'Authorized maintenance personnel' is used but not defined or referenced elsewhere in the SRS, which may cause ambiguity about who qualifies as authorized personnel.
  - Evidence: "Authorized maintenance personnel shall be able to install updated SFMC software while the spacecraft is in Standby mode." (§9 Constraints)
  - Recommendation: Define or reference the criteria or authority that qualifies maintenance personnel as authorized to perform software updates to avoid ambiguity.
  - Based on: [HDBK 5.09 §3.7](#hdbk-3-7)
- **SFMC-REQ-053-G2** MISSING_QUALIFICATION_PROVISIONS (MINOR): The requirement does not specify how the installation of updated software will be verified or validated, lacking qualification provisions.
  - Evidence: "Authorized maintenance personnel shall be able to install updated SFMC software while the spacecraft is in Standby mode." (§9 Constraints)
  - Recommendation: Include qualification provisions such as verification methods (e.g., testing, demonstration) to confirm that software updates can be installed correctly in Standby mode.
  - Based on: [HDBK 5.09 §1.c](#hdbk-1-c)
- **SFMC-REQ-053-G3** ALLOCATION_UNCLEAR (MINOR, needs stakeholder input): The requirement does not clarify whether the software update installation is a software-only function or involves hardware or procedural elements, making software allocation unclear.
  - Evidence: "Authorized maintenance personnel shall be able to install updated SFMC software while the spacecraft is in Standby mode." (§9 Constraints)
  - Recommendation: Clarify the software allocation by specifying if the SFMC software itself must support the update installation process or if it is handled externally.
  - Based on: [HDBK 5.09 §3.2.2.3](#hdbk-3-2-2-3)

<a id="sfmc-req-054"></a>

### SFMC-REQ-054: ACCEPTABLE

> The SFMC shall verify the integrity and authenticity of a software update before installing it.

- **Software requirement:** YES
- **Review summary:** The requirement clearly states that the SFMC must verify both the integrity and authenticity of software updates prior to installation, which is a valid and necessary software requirement for security and reliability. The SRS section 9 Constraints includes this requirement explicitly as SFMC-REQ-054. The requirement is unambiguous, verifiable, and appropriately scoped for software implementation. There is no allocation ambiguity or missing qualification provisions noted in the SRS. Although the requirement relates to security, no specific NPR passages or SWE references directly address software update verification, so no SWE linkage is justified. The requirement aligns with good practice for software update security but lacks explicit verification methods in the SRS, which is acceptable at this stage given the draft status and no contradictory evidence. Overall, the requirement is well-written and suitable for software implementation.
- **Supporting citations:** none (the review cited no clause for a finding or SWE link)
- **Checked against:** [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [HDBK 5.09 §1.c](#hdbk-1-c), [HDBK 5.09 §3](#hdbk-3), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.3](#hdbk-3-3)
- **Agent:** 3 tool calls (0 refused). Note: The requirement SFMC-REQ-054 states that the SFMC shall verify the integrity and authenticity of a software update before installing it. The review found the requirement to be acceptable, clear, verifiable, and appropriately scoped, with no quality issues or gaps to log.

## Gap list

| Gap | Requirement | Type or code | Severity | Detail | Based on |
|---|---|---|---|---|---|
| SFMC-REQ-004-G1 | [SFMC-REQ-004](#sfmc-req-004) | UNDEFINED_TERM | MAJOR | The requirement uses the terms "safe" and "efficient route" without defining what constitutes a safe or efficient route. The SRS explicitly lists "Definition of a safe route" as an open item (#1 in section 11), indicating these terms are currently undefined and ambiguous. | [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4) |
| SFMC-REQ-004-G2 | [SFMC-REQ-004](#sfmc-req-004) | ALLOCATION_UNCLEAR | MINOR | The requirement states the SFMC shall calculate the route but does not specify the software components or modules responsible for this calculation. The SRS does not allocate this function explicitly to a software module or subsystem, which may hinder design and verification. | [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4) |
| SFMC-REQ-006-G1 | [SFMC-REQ-006](#sfmc-req-006) | VAGUE_CRITERION | MAJOR | The requirement uses the phrase "reasonably close" without defining what distance or tolerance is acceptable. This vagueness makes the requirement unmeasurable and unverifiable as stated. | [HDBK 5.09 §3.4](#hdbk-3-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2) |
| SFMC-REQ-006-G2 | [SFMC-REQ-006](#sfmc-req-006) | MISSING_QUALIFICATION_PROVISIONS | MINOR | The requirement does not specify how compliance will be verified or validated, such as test methods or acceptance criteria. | [HDBK 5.09 §1.c](#hdbk-1-c) |
| SFMC-REQ-010-G1 | [SFMC-REQ-010](#sfmc-req-010) | UNSPECIFIED_RESPONSE | MAJOR | The requirement states that the SFMC shall take "appropriate corrective action" upon detecting a main engine failure but does not specify what constitutes appropriate corrective action. This lack of specificity makes the requirement ambiguous and untestable, as it is unclear what actions the software must perform. | [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9) |
| SFMC-REQ-016-G1 | [SFMC-REQ-016](#sfmc-req-016) | VAGUE_CRITERION | MAJOR | The requirement uses the term 'extremely accurate' without defining what level of accuracy is required or how it will be measured or verified. This makes the requirement vague and untestable. | [HDBK 5.09 §3.2.1.1.4](#hdbk-3-2-1-1-4), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2) |
| SFMC-REQ-016-G2 | [SFMC-REQ-016](#sfmc-req-016) | MISSING_QUALIFICATION_PROVISIONS | MAJOR | The requirement does not include any qualification provisions or acceptance criteria describing how the accuracy of the targeting system will be verified or validated. | [HDBK 5.09 §3.3](#hdbk-3-3) |
| SFMC-REQ-016-G3 | [SFMC-REQ-016](#sfmc-req-016) | UNDEFINED_TERM | MINOR | The term 'extremely accurate' is not defined in the SRS or glossary, leading to ambiguity. | [HDBK 5.09 §3.4](#hdbk-3-4) |
| SFMC-REQ-021-G1 | [SFMC-REQ-021](#sfmc-req-021) | VAGUE_CRITERION | MAJOR | The requirement uses the vague term "respond quickly" without specifying measurable timing constraints or criteria for what constitutes an acceptable response time. This makes the requirement untestable and ambiguous. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-021-G2 | [SFMC-REQ-021](#sfmc-req-021) | UNSPECIFIED_RESPONSE | MAJOR | The requirement does not specify what actions or behaviors constitute the "response" to dangerous threats, leaving the software allocation and implementation unclear. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-021-G3 | [SFMC-REQ-021](#sfmc-req-021) | ALLOCATION_UNCLEAR | MINOR | The requirement does not clarify which software components or subsystems are responsible for the response, nor how this integrates with hardware or operator roles. | [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4) |
| SFMC-REQ-025-G1 | [SFMC-REQ-025](#sfmc-req-025) | UNDEFINED_TERM | MAJOR | The term 'important communications' is undefined in the SRS, which creates ambiguity about the scope of communications that must be encrypted. This is noted as an open item (#4) in the SRS section 11, indicating a lack of clarity and potential for inconsistent implementation. | [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8) |
| SFMC-REQ-025-G2 | [SFMC-REQ-025](#sfmc-req-025) | MISSING_ACCEPTANCE_CRITERIA | MAJOR | The requirement lacks specific acceptance criteria such as encryption standards, algorithms, or protocols to be used, making it difficult to verify compliance. The SRS does not specify how encryption should be implemented or tested. | [HDBK 5.09 §3.2.3.6](#hdbk-3-2-3-6) |
| SFMC-REQ-030-G1 | [SFMC-REQ-030](#sfmc-req-030) | NOT_ASSESSED |  | Not assessed: the automated review failed after 3 attempts (ValueError: Ungrounded answer: quality issue 1: SRS excerpt not found in the SRS: '3. Definition of a **critical fault**.'). Rerun or review this requirement by hand. | checked against [NPR 7150.2D 4.1.6 (SWE-054)](#npr-4-1-6), [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4), [NPR 7150.2D 4.1.3 (SWE-051)](#npr-4-1-3), [NPR 7150.2D 4.1.5 (SWE-053)](#npr-4-1-5), [NPR 7150.2D 4.1.2 (SWE-050)](#npr-4-1-2), [NPR 7150.2D 4.1.7 (SWE-055)](#npr-4-1-7), [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9), [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4), [HDBK 5.09 §3.2.1.13](#hdbk-3-2-1-13) |
| SFMC-REQ-033-G1 | [SFMC-REQ-033](#sfmc-req-033) | UNDEFINED_TERM | MAJOR | The term 'safest destination' is not defined in the SRS or supporting context, making the requirement ambiguous and unverifiable. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-033-G2 | [SFMC-REQ-033](#sfmc-req-033) | ALLOCATION_UNCLEAR | MINOR | The requirement states that SFMC shall automatically determine the safest destination but does not specify how this determination is made or what inputs or subsystems are involved. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-034-G1 | [SFMC-REQ-034](#sfmc-req-034) | UNDEFINED_TERM | MAJOR | The term 'safe location' used in the requirement is undefined in the SRS. The Open Items section (#11) explicitly lists 'Definition of a safe location during an emergency' as unresolved, which creates ambiguity in the requirement's meaning and verification. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-034-G2 | [SFMC-REQ-034](#sfmc-req-034) | ALLOCATION_UNCLEAR | MINOR | The requirement states that the SFMC shall be capable of automatic flight to a safe location during an emergency but does not specify the software functions or interfaces involved in this capability. The SRS does not explicitly allocate this function to specific software components or describe the interaction with subsystems such as Navigation or Propulsion for emergency automatic flight. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-035-G1 | [SFMC-REQ-035](#sfmc-req-035) | UNDEFINED_TERM | MAJOR | The requirement uses the term "automatic spacecraft controls" without defining what specific controls or systems are included. The SRS does not provide a clear definition or scope for "automatic spacecraft controls," which leads to ambiguity in implementation and verification. | [HDBK 5.09 §3.1.2](#hdbk-3-1-2) |
| SFMC-REQ-035-G2 | [SFMC-REQ-035](#sfmc-req-035) | MISSING_QUALIFICATION_PROVISIONS | MAJOR | The requirement does not specify how the pilot override capability will be verified or validated. There are no acceptance criteria or qualification provisions stated for this critical safety-related function. | [HDBK 5.09 §1.c](#hdbk-1-c) |
| SFMC-REQ-035-G3 | [SFMC-REQ-035](#sfmc-req-035) | ALLOCATION_UNCLEAR | MINOR | The requirement does not specify whether the pilot override is a software responsibility alone or involves hardware or human factors considerations. The SRS does not allocate this requirement explicitly to software or hardware components. | [HDBK 5.09 §3](#hdbk-3) |
| SFMC-REQ-037-G1 | [SFMC-REQ-037](#sfmc-req-037) | VAGUE_CRITERION | MAJOR | The requirement states that the SFMC shall respond to pilot commands without noticeable delay but does not specify what constitutes a 'noticeable delay'. This makes the requirement vague and untestable as there is no quantitative or qualitative criterion for acceptable response time. | [HDBK 5.09 §3.2.2.1](#hdbk-3-2-2-1) |
| SFMC-REQ-040-G1 | [SFMC-REQ-040](#sfmc-req-040) | UNVERIFIABLE_ABSOLUTE | MAJOR | The requirement states that the software shall never crash during a mission, which is an absolute statement that is generally unverifiable in practice because it implies zero probability of failure over the entire mission duration. This makes the requirement untestable and unrealistic as software can have faults or unexpected conditions. | [HDBK 5.09 §3.2.1.4](#hdbk-3-2-1-4) |
| SFMC-REQ-040-G2 | [SFMC-REQ-040](#sfmc-req-040) | MISSING_ACCEPTANCE_CRITERIA | MAJOR | The requirement lacks acceptance criteria or measurable parameters to verify compliance, such as definitions of what constitutes a crash, how to detect it, or how to demonstrate compliance during testing. | [HDBK 5.09 §1.b](#hdbk-1-b) |
| SFMC-REQ-040-G3 | [SFMC-REQ-040](#sfmc-req-040) | ALLOCATION_UNCLEAR | MINOR | The requirement does not specify software allocation details such as which software components or modules are responsible for preventing crashes or how the software interacts with hardware or operator to achieve this goal. | [NPR 7150.2D 4.1.4 (SWE-184)](#npr-4-1-4) |
| SFMC-REQ-042-G1 | [SFMC-REQ-042](#sfmc-req-042) | UNDEFINED_TERM | MAJOR | The term 'important mission data' is not defined in the SRS or supporting context, making the requirement ambiguous and unverifiable. | [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9) |
| SFMC-REQ-042-G2 | [SFMC-REQ-042](#sfmc-req-042) | MISSING_ACCEPTANCE_CRITERIA | MAJOR | The requirement lacks acceptance criteria or measurable conditions to verify that recovery does not cause loss of important mission data. | [HDBK 5.09 §3.2.1.9](#hdbk-3-2-1-9) |
| SFMC-REQ-044-G1 | [SFMC-REQ-044](#sfmc-req-044) | UNDEFINED_TERM | MAJOR | The requirement states that the SFMC shall maintain a mission log but does not define what constitutes a 'mission log' or specify its contents, format, or scope. This term is ambiguous without further elaboration, which is necessary for clear implementation and verification. | [HDBK 5.09 §3.4](#hdbk-3-4) |
| SFMC-REQ-044-G2 | [SFMC-REQ-044](#sfmc-req-044) | MISSING_ACCEPTANCE_CRITERIA | MAJOR | The requirement does not specify acceptance criteria such as how the mission log is maintained, performance requirements, storage capacity, or how completeness and integrity of the log are ensured. Without acceptance criteria, verification and validation of this requirement are not possible. | [HDBK 5.09 §3.4](#hdbk-3-4) |
| SFMC-REQ-044-G3 | [SFMC-REQ-044](#sfmc-req-044) | ALLOCATION_UNCLEAR | MINOR | The requirement states that the SFMC shall maintain a mission log but does not specify whether this is a software-only responsibility or if hardware or other subsystems are involved. The allocation of this requirement to software is implied but not explicitly justified. | [HDBK 5.09 §3.2.1](#hdbk-3-2-1) |
| SFMC-REQ-047-G1 | [SFMC-REQ-047](#sfmc-req-047) | VAGUE_CRITERION | MAJOR | The requirement states that the mission log shall contain sufficient storage for an entire mission but does not specify what 'sufficient storage' means. The SRS itself identifies this as an open item (#6 in section 11) indicating the required mission-log storage capacity is not defined. This lack of quantification makes the requirement vague and unverifiable. | [HDBK 5.09 §3.4](#hdbk-3-4) |
| SFMC-REQ-048-G1 | [SFMC-REQ-048](#sfmc-req-048) | UNSPECIFIED_RESPONSE | MAJOR | The requirement mandates verification of pilot authorization before enabling spacecraft operation but does not specify how this verification is to be performed or what constitutes authorization. This lack of detail makes the requirement difficult to implement and verify. | [HDBK 5.09 §1.b](#hdbk-1-b) |
| SFMC-REQ-048-G2 | [SFMC-REQ-048](#sfmc-req-048) | INCOMPLETE_TRACEABILITY | MINOR | The requirement does not include traceability to mission needs or higher-level requirements explicitly, although the SRS introduction mentions mission needs related to unauthorized control prevention. | [HDBK 5.09 §1.b](#hdbk-1-b) |
| SFMC-REQ-050-G1 | [SFMC-REQ-050](#sfmc-req-050) | VAGUE_CRITERION | MAJOR | The requirement uses the phrase "state-of-the-art security techniques" which is vague and not specific enough to be testable or verifiable. It lacks definition of what constitutes state-of-the-art, which algorithms, protocols, or standards are to be used, and how protection effectiveness is measured. | [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8) |
| SFMC-REQ-050-G2 | [SFMC-REQ-050](#sfmc-req-050) | UNSPECIFIED_RESPONSE | MINOR | The requirement does not specify how the SFMC should respond to detected cyberattacks or security breaches, nor does it specify monitoring, logging, or recovery actions. | [HDBK 5.09 §3.2.1.8](#hdbk-3-2-1-8) |
| SFMC-REQ-050-G3 | [SFMC-REQ-050](#sfmc-req-050) | ALLOCATION_UNCLEAR | MINOR | The requirement does not specify which software components or subsystems within the SFMC are responsible for implementing the security techniques. | [HDBK 5.09 §1.b](#hdbk-1-b) |
| SFMC-REQ-053-G1 | [SFMC-REQ-053](#sfmc-req-053) | UNDEFINED_TERM | MINOR | The term 'Authorized maintenance personnel' is used but not defined or referenced elsewhere in the SRS, which may cause ambiguity about who qualifies as authorized personnel. | [HDBK 5.09 §3.7](#hdbk-3-7) |
| SFMC-REQ-053-G2 | [SFMC-REQ-053](#sfmc-req-053) | MISSING_QUALIFICATION_PROVISIONS | MINOR | The requirement does not specify how the installation of updated software will be verified or validated, lacking qualification provisions. | [HDBK 5.09 §1.c](#hdbk-1-c) |
| SFMC-REQ-053-G3 | [SFMC-REQ-053](#sfmc-req-053) | ALLOCATION_UNCLEAR | MINOR | The requirement does not clarify whether the software update installation is a software-only function or involves hardware or procedural elements, making software allocation unclear. | [HDBK 5.09 §3.2.2.3](#hdbk-3-2-2-3) |

## Clause appendix

The full text of every NPR 7150.2D clause and Handbook 5.09 section cited or checked above, as the search used it.

<a id="npr-4-1-2"></a>

### NPR 7150.2D 4.1.2 (SWE-050)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall establish, capture, record, approve, and maintain software requirements, including requirements for COTS, GOTS, MOTS, OSS, or reused software components, as part of the technical specification.
>
> Note: The software technical requirements definition process is used to transform the baselined stakeholder expectations into unique, quantitative, and measurable technical software requirements that can be used for defining a design solution for the software end products and related enabling products. This process also includes validation of the requirements to ensure that the requirements are well-formed (clear and unambiguous), complete (agrees with customer and stakeholder needs and expectations), consistent (conflict free), and individually verifiable and traceable to a higher level requirement. Recommended content for a software specification can be found in NASA-HDBK-2203.

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-031](#sfmc-req-031), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-033](#sfmc-req-033), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-041](#sfmc-req-041), [SFMC-REQ-042](#sfmc-req-042), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-050](#sfmc-req-050), [SFMC-REQ-051](#sfmc-req-051), [SFMC-REQ-052](#sfmc-req-052), [SFMC-REQ-053](#sfmc-req-053), [SFMC-REQ-054](#sfmc-req-054)

<a id="npr-4-1-3"></a>

### NPR 7150.2D 4.1.3 (SWE-051)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall perform software requirements analysis based on flowed-down and derived requirements from the top-level systems engineering requirements, safety and reliability analyses, and the hardware specifications and design.

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-031](#sfmc-req-031), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-033](#sfmc-req-033), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-041](#sfmc-req-041), [SFMC-REQ-042](#sfmc-req-042), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-050](#sfmc-req-050), [SFMC-REQ-051](#sfmc-req-051), [SFMC-REQ-052](#sfmc-req-052), [SFMC-REQ-053](#sfmc-req-053), [SFMC-REQ-054](#sfmc-req-054)

<a id="npr-4-1-4"></a>

### NPR 7150.2D 4.1.4 (SWE-184)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall include software related safety constraints, controls, mitigations, and assumptions between the hardware, operator, and software in the software requirements documentation.

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-031](#sfmc-req-031), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-033](#sfmc-req-033), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-041](#sfmc-req-041), [SFMC-REQ-042](#sfmc-req-042), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-050](#sfmc-req-050), [SFMC-REQ-051](#sfmc-req-051), [SFMC-REQ-052](#sfmc-req-052), [SFMC-REQ-053](#sfmc-req-053), [SFMC-REQ-054](#sfmc-req-054)

<a id="npr-4-1-5"></a>

### NPR 7150.2D 4.1.5 (SWE-053)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall track and manage changes to the software requirements.

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-031](#sfmc-req-031), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-033](#sfmc-req-033), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-041](#sfmc-req-041), [SFMC-REQ-042](#sfmc-req-042), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-050](#sfmc-req-050), [SFMC-REQ-051](#sfmc-req-051), [SFMC-REQ-052](#sfmc-req-052), [SFMC-REQ-053](#sfmc-req-053), [SFMC-REQ-054](#sfmc-req-054)

<a id="npr-4-1-6"></a>

### NPR 7150.2D 4.1.6 (SWE-054)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall identify, initiate corrective actions, and track until closure inconsistencies among requirements, project plans, and software products.

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-031](#sfmc-req-031), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-033](#sfmc-req-033), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-041](#sfmc-req-041), [SFMC-REQ-042](#sfmc-req-042), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-050](#sfmc-req-050), [SFMC-REQ-051](#sfmc-req-051), [SFMC-REQ-052](#sfmc-req-052), [SFMC-REQ-053](#sfmc-req-053), [SFMC-REQ-054](#sfmc-req-054)

<a id="npr-4-1-7"></a>

### NPR 7150.2D 4.1.7 (SWE-055)

Source: https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=Chapter4

> The project manager shall perform requirements validation to ensure that the software will perform as intended in the customer environment.

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-031](#sfmc-req-031), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-033](#sfmc-req-033), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-041](#sfmc-req-041), [SFMC-REQ-042](#sfmc-req-042), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-050](#sfmc-req-050), [SFMC-REQ-051](#sfmc-req-051), [SFMC-REQ-052](#sfmc-req-052), [SFMC-REQ-053](#sfmc-req-053), [SFMC-REQ-054](#sfmc-req-054)

<a id="hdbk-1"></a>

### NASA-HDBK-2203 topic 5.09 §1 (Minimum Recommended Content)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 1. Minimum Recommended Content
> Minimum recommended content for the Software Requirements Specification.
> The following section outlines the minimum content for the Software Requirements Specification (SRS), consistent with the latest recommendations and best practices. The SRS provides a clear, detailed, and comprehensive definition of software requirements for a project, a Computer Software Configuration Item (CSCI), or a group of CSCIs. It serves as the foundation for design, implementation, verification, validation, and maintenance. This document reflects the results of decomposing user-defined requirements into detailed, actionable software requirements at a level sufficient for development and testing.
> An SRS may be structured into multiple volumes or sections, as appropriate, as long as the documentation collectively addresses the information specified below.

Used for: [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-051](#sfmc-req-051)

<a id="hdbk-1-b"></a>

### NASA-HDBK-2203 topic 5.09 §1.b (Minimum Recommended Content)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> b.
> Computer Software Configuration Item (CSCI) requirements
> – The CSCI requirements section is the core of the SRS, encompassing both functional and non-functional requirements for the software product. Each requirement should be specific, testable, and traceable. Provide requirements for each of the following requirement types:
> Functional Requirements
> – Define the software's behavior and operations in detail, including any specific conditions or constraints. This includes, but is not limited to:
> General Functional Requirements
> .
> Required States and Modes
> .
> Internal and External Data Requirements
> .
> Safety Requirements
> .
> Control System Requirements
> .
> Algorithm Requirements
> .
> Input/Output (I/O) Requirements
> , including data validation and error handling.
> Security and Privacy Requirements
> .
> Fault Management Requirements
> (hardware and software).
> Operating System Requirements
> .
> Board Support Package Requirements
> .
> Partitioning Requirements
> .
> Fault Tolerance and Common Mode Requirements
> .
> Non-Functional Requirements
> – Describe the software characteristics that impact how the software operates and behaves. Include:
> Performance and Timing Requirements
> – Include latency, throughput, response time, and other performance constraints.
> Software Quality Attributes
> – Specify quality characteristics for the -ilities (i.e., reliability, maintainability, availability, scalability, etc.).
> Design and Implementation Constraints
> – Highlight any constraints and limitations imposed by the system, hardware, standards, compliance, regulations, or tools.
> Computer Hardware Resource Utilization
> – Define memory, processor, storage, and other resource requirements.
> Interface Requirements
> – Detail the necessary interactions the software will have with systems, users, and devices for the following types of interfaces:
> External Software Interfaces
> – Describe how the software system interacts with external entities.
> Internal Software Interfaces
> – Identify interfaces between software components.
>
> User Interfaces
> – Specify how end-users will interact with the software, including accessibility considerations.
> System Interfaces
> – Detail interdependencies with system features or configurations.
> Hardware Interfaces
> – Describe how the software system interacts with the hardware components.
> Communication Interfaces
> – Specify protocols, data formats, and network requirements.
> Services Interfaces
> – Include requirements for connections to web services, APIs, or cloud platforms.
> User Requirements
> – Define user-specific needs, focusing on usability, personalization, and human-machine interaction.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-050](#sfmc-req-050), [SFMC-REQ-051](#sfmc-req-051)

<a id="hdbk-1-c"></a>

### NASA-HDBK-2203 topic 5.09 §1.c (Minimum Recommended Content)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> c.
> Qualification Provisions
> – Specify how the software requirements will be verified and validated during the development lifecycle. Include the qualification methods: Demonstration, Testing, Analysis, Inspection.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-053](#sfmc-req-053), [SFMC-REQ-054](#sfmc-req-054)

<a id="hdbk-1-e"></a>

### NASA-HDBK-2203 topic 5.09 §1.e (Minimum Recommended Content)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> e.
> Additional Requirements and Information
> – Include any other information necessary to describe the software requirements in full.
> Software requirements specifications need not be textual and may include representations in rigorous specification languages, graphical representations, or specifications suitable for requirements analysis tools or methodologies.

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-051](#sfmc-req-051)

<a id="hdbk-3"></a>

### NASA-HDBK-2203 topic 5.09 §3 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3. Guidance
> Writing a Software Requirements Specification (SRS) is a fundamental step in the software development lifecycle. The SRS provides a clear, standardized, and structured definition of what the software must accomplish to meet user and system goals. It emphasizes functionality, behavior, and constraints while acting as a bridge between stakeholders, developers, and testers. An SRS also serves as the authoritative reference for all subsequent development and lifecycle processes, which underscores its criticality. The following guidance incorporates best practices, industry standards, and lessons learned to ensure clarity, completeness, adaptability, and traceability in software projects—particularly in complex, safety-critical environments.
> When writing the SRS, it is important to capture specific, key information. Detailed guidance for capturing that information is provided in the sections below. Other sections, not listed below, that may be included in an SRS are:
> Audience, organization and contents of the SRS.
> Definitions, acronyms, abbreviations specific to the SRS.
> Summary of history of system development, operation, maintenance.
> Project sponsor, acquirer, user, developer, and support agencies.
> Current and planned operating sites.
> References.
> Appendices for supporting information like mockups, data models, or glossary.
> Because requirements change and evolve over the life of the project, the SRS is typically revised as the project progresses. Guidance for managing these changes can be found in
> SWE-053 - Manage Requirements Changes
> of this Handbook. Guidance for baselining and updating the SRS in preparation for life cycle milestone reviews can be found in Topic
> 7.08 - Maturity of Life Cycle Products at Milestone Reviews
> in this Handbook. Data on requirements volatility is tracked in the Software Metrics Report (see
> SWE-200 - Software Requirements Volatility Metrics
> for additional information).
>
> The following sections provide detailed guidance for implementing the Minimum Recommended Content of an SRS, highlighting examples, tips, and best practices for writing effective requirements.

Used for: [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-031](#sfmc-req-031), [SFMC-REQ-033](#sfmc-req-033), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-051](#sfmc-req-051), [SFMC-REQ-053](#sfmc-req-053), [SFMC-REQ-054](#sfmc-req-054)

<a id="hdbk-3-1"></a>

### NASA-HDBK-2203 topic 5.09 §3.1 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.1 Introduction
> The introductory section provides the foundational context for the SRS and provides essential background information. Use it to establish the purpose and scope of the software requirements and introduce the software system being built.

Used for: [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-033](#sfmc-req-033)

<a id="hdbk-3-1-1"></a>

### NASA-HDBK-2203 topic 5.09 §3.1.1 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.1.1     Purpose
> Specify the purpose of the SRS and how it contributes to the project’s lifecycle and stakeholders. Identify the document’s audience—such as developers, testers, system engineers, users, and acquirers.
> Example: “The purpose of this SRS is to define the software requirements for the XYZ Mission Control Software. The SRS serves as a blueprint for all development stages and a contractual reference for alignment between stakeholders.”

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-047](#sfmc-req-047)

<a id="hdbk-3-1-2"></a>

### NASA-HDBK-2203 topic 5.09 §3.1.2 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.1.2     Scope
> Describe the software product under development, including the scope of its goals, functions, and limitations. Highlight its relationship with the larger system or mission objectives. Discuss the problem domain and how the software addresses specific user needs.
> Example: "The software will allow ground controllers to monitor spacecraft telemetry in real-time and send corrective commands. The system will operate with a maximum latency of 5 seconds under nominal conditions but will not perform onboard diagnostics, as these are managed at the subsystem level."

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-053](#sfmc-req-053)

<a id="hdbk-3-1-3"></a>

### NASA-HDBK-2203 topic 5.09 §3.1.3 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.1.3     Software System Overview
> Provide an overview of the software system and its major components, including a high-level description of its functionality, context, and relationships with other systems or environments. The overview should allow the readers to quickly understand the software’s purpose and architecture before diving into the specific requirements. It should include:
> CSCI Identifier
> : CSCI name or other identifier (e.g., CSCI name and abbreviation/acronym)
> Key Functions/Capabilities
> : High-level summary of primary functions and components
> Product Perspective
> : How the software fits into the larger system.
> Product Functions
> : What the software will do.
> Background Information
> : Include supporting background information e.g.:
> Operating Environment
> : Supported hardware, software, and networks.
> User Classes and Characteristics
> : Define primary (e.g., mission operators) and secondary (e.g., maintenance personnel) user groups, highlighting their unique needs.
> Assumptions and Dependencies
> : External factors, constraints, or limitations that influence requirements.
> Design and Implementation Constraints
> : Any limitations (e.g., programming languages, frameworks)
> Interfaces
> : High-level summary of primary user interfaces, hardware interfaces, software interfaces, communication interfaces. (Note when software design interface descriptions will be captured in a separate
> 5.02 - IDD - Interface Design Description
> ,
> 5.13 - SwDD - Software Design Description
> , or Interface Requirements Specification/Document (IRS/IRD).)
> Example: “The software will run on Red Hat Enterprise Linux 8.4 and interact with satellite payloads through the SpaceWire communication bus. It assumes ground station connectivity and relies on an external API for mission planning schedules.”

Used for: [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-052](#sfmc-req-052)

<a id="hdbk-3-2"></a>

### NASA-HDBK-2203 topic 5.09 §3.2 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2 CSCI Requirements
> For purposes including, but not limited to, planning work, assigning resources, and understanding the size of the software, it is helpful to organize requirements by CSCIs. It is also helpful to understand the rationale behind a requirement to understand its intent; therefore, consider co-locating the "supporting requirements rationale", as described in Section 3.4 of this guidance, with each requirement.
> The SRS compiles both functional and non-functional requirements along with interface and user requirements to ensure completeness, usability, and alignment with user and technical needs. Each requirement should satisfy these characteristics: specificity, traceability, and testability.
> For each CSCI, include:
> Functional Requirements
> Non-functional Requirements
> Interface Requirements
> User Requirements

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-011](#sfmc-req-011), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-051](#sfmc-req-051), [SFMC-REQ-052](#sfmc-req-052)

<a id="hdbk-3-2-1"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1     Functional Requirements
> Functional requirements describe the specific behaviors, functions, and features a software system must perform — they define the core functions, features, and behaviors of the software from the user's perspective. These are the actions the system must perform to fulfill its intended purpose. Functional requirements are typically high-level and user focused and form the starting point for further analysis and refinement.
> Identify Functional Requirements to:
> Translate user needs into technical specifications.
> Define the scope of the system’s functionality.
> Guide developers in implementing features including:
> Descriptions of system behaviors under specific conditions.
> Descriptions of inputs, outputs, and processing logic.
> Specifications for user interactions, data handling, and system responses.
> Serve as a basis for test case development and requirements traceability matrices to ensure traceability from business goals to system behaviors.
> Tips for Writing Good Functional Requirements:
> T
> he following Best Practices
> should be
> implemented for each type of Functional Requirement in this section:
> Use clear and consistent language: Avoid ambiguity; use “shall” to indicate mandatory behavior.
> Follow a structured format: Include requirement ID, description, rationale, and acceptance criteria.
> Number each requirement for easy reference (e.g., FR-1, FR-2).
> Include use cases or user stories: Provide context for how the requirement supports user goals.
> Define inputs and outputs: Specify data types, formats, validation rules, and conditions including:
> Validity checks on the inputs.
> 214
> Relationship of outputs to inputs, including:
> 214
> Input/output sequences.
> Formulas for input to output conversion.
> Include exception and error handling: Describe how the system should behave under off-nominal situations including:
> 214
> Overflow.
> Communication facilities.
> Error handling and recovery.
> Relevant operational modes (nominal, critical, contingency).
>
> Exact sequence of operations.
> 214
> Effect of parameters.
> 214
> Ensure testability: Write requirements that can be verified through testing.
> Prioritize requirements: Identify which functions are critical vs. optional.
> Characteristics of Functional Requirements
> Specific: Clear and unambiguous (e.g., avoid subjective terms like “efficient” or “user-friendly”)
> User-focused: They describe how the system will respond to user inputs.
> Specific and verifiable/testable: Each requirement should be clear enough to be tested with defined success criteria.
> Behavioral: They define system behavior or operations under specific conditions.
> Traceable: Linked to user needs, business goals, or use cases.
> Complete: Cover all expected inputs, outputs, and scenarios.
> Common Types of Functional Requirements
> Authentication & Authorization: Role-specific access control Login, roles, permissions.
> Data Management: Create, read, update, delete (CRUD) operations.
> I/O Management: User interface and device responsiveness.
> Safety Features: Define emergency response triggers.
> Control Logic: How the system reacts to specific events or sequences.
> State Management: Support for operational modes like Idle, Active, or Contingency.
> Business Rules: Logic that governs how data is processed.
> Notifications: Emails, alerts, messages.
> Reporting: Generating and exporting reports.
> User Interfaces: What users can do on each screen or page.
> Examples of Functional Requirements
> ID
> Requirement Example
> FR-1
> The system shall allow users to log in using a username and password.
> FR-2
> The system shall send a confirmation email after successful registration.
> FR-3
> The system shall allow users to search for products by name or category.
> FR-4
> The system shall generate a monthly sales report in PDF format.
> FR-13
> The system shall support retrieval of historical mission data within 3 seconds for up to 1 million records
>
> Because functional requirements tend to be large in number, it may be helpful to organize them into groups or subsections appropriate for the software project. Include requirements for the following.

Used for: [SFMC-REQ-003](#sfmc-req-003), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-013](#sfmc-req-013), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-052](#sfmc-req-052)

<a id="hdbk-3-2-1-1"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.1 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.1        General Functional Requirements
> The general functional requirements need to be established to form a starting point for further analysis and refinement. Performing software requirements analysis ensures that the software component of a system fully aligns with top-level system requirements, safety analyses, and hardware constraints. It promotes clarity, completeness, and quality, reducing risks of integration failures, system anomalies, and downstream costs caused by requirement misalignment. Asking the following questions may be helpful when identifying these requirements:
> What functions need to be performed?
> Where do they need to be performed?
> How often? (also useful for performance and timing requirements)
> Under what operational and environmental conditions? (also useful for environmental requirements)
> 273
> As systems become more complex, general functional requirements are often decomposed into smaller, more manageable sub-requirements. This process is known as requirements decomposition. Some of these requirements may not be explicitly stated but inferred. These are referred to as derived requirements. Both the decomposed and derived requirements need to be captured as part of the functional requirements. Conversations with Stakeholders will typically help decompose the higher-level functional requirements and expose any derived requirements.
> Note: Additional requirements may be identified during the Design phase. These design requirements should be added to the SRS as they are understood and analyzed. The updated SRS should be included as part of the PDR and/or CDR review packages to allow the Stakeholders to validate the requirements changes.
> Expand the items below for additional information on decomposed and derived requirements.

Used for: [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-026](#sfmc-req-026), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-043](#sfmc-req-043)

<a id="hdbk-3-2-1-1-3"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.1.3 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.1.3             Summary of Relationships
> Type
> Origin
> Purpose
> Traceability
> Functional
> Directly from stakeholders
> Define what the system must do
> High-level
> Decomposed
> From functional requirements
> Break down into detailed, actionable parts
> Directly traceable to functional
> Derived
> Inferred from functional, constraints, or design
> Support or enable functional requirements
> Indirectly traceable

Used for: [SFMC-REQ-016](#sfmc-req-016)

<a id="hdbk-3-2-1-1-4"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.1.4 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.1.4             Best Practices
> Use requirements traceability matrices (RTMs) to link functional, decomposed, and derived requirements.
> Validate derived requirements with stakeholders to ensure alignment.
> Keep decomposition logical and hierarchical to maintain clarity.
> Ensure all derived and decomposed requirements are testable and measurable.
> See
> SWE-050 - Software Requirements
> and
> SWE-051 - Software Requirements Analysis
> .

Used for: [SFMC-REQ-004](#sfmc-req-004), [SFMC-REQ-016](#sfmc-req-016)

<a id="hdbk-3-2-1-2"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.2 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.2        State and Mode Requirements
> If the software is required to operate in more than one state or mode, having requirements that distinguish each state or mode is a necessity. Identify and define each state and mode. Each requirement or group of requirements should be correlated to the states and modes. The correlation may be documented in a table, an appendix, or by annotation of the requirements.
> State requirements define the behavior of a system based on its current condition or status (i.e., its state). A state represents a specific situation during the life of a system where certain conditions hold true. They specify how the system should behave in each state and how it should transition between states based on events or conditions. State requirements are used in systems with finite state machines, event-driven architectures, or workflow-based logic. There should be clearly define entry/exit conditions for each state.
> Mode requirements define the system’s behavior based on its operational context or configuration, often representing different levels of functionality or control. They specify how the system should behave in different modes of operation, such as normal, degraded, maintenance, or emergency. They are commonly used in safety-critical systems.
> The differences between State and Mode requirements are illustrated below:
> State vs. Mode: Key Differences
> Aspect
> State
> Mode
> Definition
> Current condition of the system
> Operational context or configuration
> Scope
> Often short-term and reactive
> Often long-term and strategic
> Trigger
> Events or conditions
> Commands, faults, or system decisions
> Example
> Idle, Active, Error
> Normal, Maintenance, Emergency
> Examples of states and modes include idle, ready, active, post-use analysis, training, degraded, emergency, backup, launch, testing, and deployment. To put these into context, the table shows an example of each.
> Example of State Requirements
> Example of Mode Requirements
> Elevator Control System
> State: Idle
>
> When the elevator is in the Idle state and receives a floor request, it shall transition to the Moving state.
> State: Moving
> While in the Moving state, the elevator shall ignore new requests for the current direction until it reaches the requested floor.
> State: Door Open
> The elevator shall remain in the Door Open state for 10 seconds before transitioning to Idle, unless a door obstruction is detected.
> Aircraft Flight Control System
> Mode: Normal Flight Mode
> In Normal Flight Mode, the system shall allow full autopilot control and respond to pilot inputs for navigation and altitude adjustments.
> Mode: Emergency Mode
> In Emergency Mode, the system shall disable autopilot and prioritize manual control inputs from the pilot.
> Mode: Maintenance Mode
> In Maintenance Mode, the system shall allow access to diagnostic tools and inhibit flight control operations.

Used for: [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-031](#sfmc-req-031)

<a id="hdbk-3-2-1-4"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.4 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.4       Safety Requirements
> While the SRS is not required to have a specific section that addresses the safety requirements, safety requirements are to be included in the SRS and designated (marked) as safety requirements.
> Software Safety Requirements define how the software must behave to prevent, detect, mitigate, or respond to hazardous conditions that could lead to injury, loss of life, environmental damage, or significant property loss. They are derived from the hazard analyses, system safety requirements, safety standards (e.g., ISO 26262, DO-178C, IEC 61508), program specification, risk assessments, vehicle or facility requirements, and interface requirements. See also Topic
> 8.10 - Facility Software Safety Considerations
> .
> Software Safety Requirements define the conditions, constraints, and behaviors necessary to avoid or mitigate hazards and reduce risk to an acceptable level.
> SWE-134 - Safety-Critical Software Design Requirements
> identifies the specific safety items that must be accounted for. They are:
> SWE-134 - Safety-Critical Software Design Requirements
> 3.7.3 If a project has safety-critical software or mission-critical software, the project manager shall implement the following items in the software:
> a. The software is initialized, at first start and restarts, to a known safe state.
> b. The software safely transitions between all predefined known states.
> c. Termination performed by software functions is performed to a known safe state.
> d. Operator overrides of software functions require at least two independent actions by an operator.
> e. Software rejects commands received out of sequence when execution of those commands out of sequence can cause a hazard.
> f. The software detects inadvertent memory modification and recovers to a known safe state.
> g. The software performs integrity checks on inputs and outputs to/from the software system.
> h. The software performs prerequisite checks prior to the execution of safety-critical software commands.
>
> i. No single software event or action is allowed to initiate an identified hazard.
> j. The software responds to an off-nominal condition within the time needed to prevent a hazardous event.
> k. The software provides error handling.
> l. The software can place the system into a safe state.
> The Safety Requirements should also include:
> Valid and invalid modes or states of operation (See section 3.2.1.2 above)
> All software related safety constraints between the hardware, operator, and software.
> When the software, hardware or operator performs a safety critical function, document the hardware, software, and operator roles in that function, the precedence, and the failure modes as well as any known constraints, controls, mitigations, conditions, timing constraints, limits, and wear-out factors that impact how software needs to respond.
> Software Safety Requirements should be designated (marked) as safety requirements and carry a unique identification or tag for traceability purposes (see
> SWE-052 - Bidirectional Traceability
> ). A way to mark and trace these requirements throughout the development and operational phases is needed to enable assessment of impacts and changes to the requirements. The unique identification or tag can be a special section in the requirements document, or a flag beside the requirement, or within a database. The method of identification is not important as long as it can be used for traceability and assessment.
> Identify Software Safety Requirements to:
> Protect human life and critical assets by ensuring safe system behavior.
> Prevent or mitigate hazards caused by software faults or failures.
> Ensure compliance with safety regulations and industry standards.
> Guide design decisions that prioritize safety-critical functionality.
> Support certification and audit processes for safety-critical systems.
> Software Safety Requirements are used to:
> Define safety-critical functions and their constraints.
> Specify fail-safe behaviors, redundancy, and error handling.
>
> Ensure traceability from hazards to software mitigations.
> Types and Examples of Software Safety Requirements
> Type
> Description
> Requirement Example
> Hazard Mitigation
> Prevent or reduce the impact of identified hazards.
> The system shall shut down the motor if temperature exceeds 100°C.
> Fail-Safe Behavior
> Define safe states in case of failure.
> The system shall enter a safe mode if communication with the central controller is lost.
> Redundancy and Monitoring
> Ensure backup or monitoring mechanisms.
> The system shall perform health checks on redundant sensors every 5 seconds.
> Error Detection and Handling
> Detect and respond to abnormal conditions.
> The system shall log and alert on checksum errors in sensor data.
> Timing and Watchdog Requirements
> Ensure timely execution of safety functions.
> The system shall reset if the main loop fails to execute within 100 ms.
> Access Control and Security
> Prevent unauthorized actions that could cause harm.
> Only authorized users shall be able to disable safety interlocks.

Used for: [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-012](#sfmc-req-012), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-017](#sfmc-req-017), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-019](#sfmc-req-019), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-021](#sfmc-req-021), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-031](#sfmc-req-031), [SFMC-REQ-033](#sfmc-req-033), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-040](#sfmc-req-040), [SFMC-REQ-041](#sfmc-req-041), [SFMC-REQ-042](#sfmc-req-042), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-049](#sfmc-req-049), [SFMC-REQ-050](#sfmc-req-050), [SFMC-REQ-054](#sfmc-req-054)

<a id="hdbk-3-2-1-8"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.8 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.8        Security and Privacy Requirements
> Security and Privacy Requirements are essential to ensure the integrity and protection of mission-critical data. Security requirements define the measures and controls a system must implement to protect data, resources, services, and operations from unauthorized (accidental or malicious) access, misuse (use, modification, destruction, or disclosure), or attacks. These include mechanisms for confidentiality, integrity, availability, authentication, and authorization.
> Privacy requirements define how the system must collect, store, process, and share personal or sensitive data in a way that respects user privacy and complies with legal and regulatory standards (e.g., GDPR, HIPAA, CCPA).
> Identify the Security and Privacy Requirements to:
> Protect sensitive data from unauthorized access or disclosure.
> Ensure system integrity, confidentiality, and availability under normal and adverse conditions.
> Comply with industry standards and regulations.
> Safeguard user data and ensure it is handled ethically and legally.
> Prevent security breaches, data leaks, and unauthorized access.
> Specific requirements in this area could include the need to:
> "Utilize certain cryptographical techniques;
> Keep specific log or history data sets;
> Assign certain functions to different modules;
> Restrict communications between some areas of the program;
> Check data integrity for critical variables."
> 214
> Be sure to define and implement requirements for the following Best Practices:
> Apply the principle of least privilege for access control.
> Require encryption for data at rest and in transit.
> Perform penetration testing and vulnerability scanning.
> Require audit trails and real-time monitoring.
> Ensure user consent and transparency in data collection and processing.
> Identify regulatory and industry standards to be implemented.
> Security and Privacy Requirements are used in:
> System architecture and design (e.g., secure communication protocols)
>
> Software development (e.g., input validation, encryption)
> Compliance and auditing (e.g., data retention policies, access logs)
> Risk management (e.g., threat modeling, vulnerability assessments)
> Characteristics of Security and Privacy Requirements
> Characteristic
> Description
> Preventive
> Designed to stop threats before they occur.
> Regulatory-driven
> Often required by laws or standards (e.g., GDPR, HIPAA).
> Cross-cutting
> Affect multiple layers of the system (UI, APIs, databases).
> Risk-based
> Prioritized based on threat likelihood and impact.
> Testable
> Must be verifiable through audits, tests, or simulations.
> Evolving
> Must adapt to new threats and compliance requirements.
> Examples of Security and Privacy Requirements
> Security Requirements
> The system shall require multi-factor authentication for all administrative users.
> All data in transit shall be encrypted using TLS 1.3.
> All user data shall be encrypted at rest and in transit.
> The software shall encrypt all communication channels using AES-256.
> Command sequences must be encrypted using AES-256 during transmission to prevent unauthorized control
> The system shall log all access to sensitive data and retain logs for 12 months.
> The application shall lock a user account after five consecutive failed login attempts.
> Privacy Requirements
> The system shall allow users to view, download, and delete their personal data.
> The system shall anonymize user data before sharing it with third-party analytics providers.
> The system shall request explicit consent before collecting location data.
> Personal data shall be stored only for the duration necessary to fulfill its intended purpose
> .

Used for: [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-050](#sfmc-req-050)

<a id="hdbk-3-2-1-9"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.9 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.9        Fault Management Requirements
> Fault Management Requirements define how a system must detect, isolate, report, and recover from faults (errors, failures, or abnormal conditions) in both hardware and software components. These requirements ensure that the system can continue operating safely and effectively, even when faults occur. This is critical for ensuring system resilience, reliability, and safety, especially in mission-critical or high-availability environments.
> Identify Fault Management requirements to:
> To minimize system downtime and maintain operational continuity.
> To prevent fault propagation that could lead to system-wide failures.
> To protect users, data, and equipment from harm or damage.
> To support diagnostics, maintenance, and recovery.
> To comply with safety and reliability standards (e.g., ISO 26262, DO-178C, IEC 61508).
> Be sure to define and implement requirements for the following Best Practices:
> Perform Failure Mode and Effects Analysis (FMEA) to identify potential faults and their impacts.
> Identify redundancy requirements (e.g., dual sensors, backup modules) for critical components.
> Require use of watchdog timers to detect software hangs or crashes.
> Design for graceful degradation—allow partial functionality when full operation is not possible.
> Include self-diagnostics and health monitoring features.
> Ensure fault logging and alerting mechanisms are in place and accessible.
> Fault Management requirements are used in:
> Embedded systems (e.g., avionics, automotive ECUs)
> Enterprise software (e.g., cloud services, databases)
> Industrial control systems (e.g., SCADA, robotics)
> Medical devices (e.g., infusion pumps, monitors)
> Characteristics of Fault Management Requirements
> Characteristic
> Description
> Proactive and Reactive
> Includes both fault prevention and fault response mechanisms.
> Cross-cutting
> Applies to hardware, software, and system-level behavior.
> Time-sensitive
> Often includes strict timing for detection and recovery.
> Safety-critical
>
> Essential in systems where faults can lead to harm or failure.
> Testable
> Must be verifiable through simulation, testing, or monitoring.
> Traceable
> Should be linked to risk assessments and system-level requirements.
> Examples of Fault Management Requirements
> Hardware Fault Management
> The system shall detect power supply failures and switch to backup power within 100 ms
> .
> The system shall isolate a faulty sensor and continue operation using redundant inputs
> .
> The system shall log all hardware faults with timestamps and severity levels
> .
> Software Fault Management
> The application shall restart the data processing module if it fails to respond within 5 seconds
> .
> The system shall validate all input data and reject malformed packets to prevent buffer overflows
> .
> The software shall enter a safe state if a critical exception is thrown during runtime
> .

Used for: [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-027](#sfmc-req-027), [SFMC-REQ-028](#sfmc-req-028), [SFMC-REQ-029](#sfmc-req-029), [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-041](#sfmc-req-041), [SFMC-REQ-042](#sfmc-req-042), [SFMC-REQ-043](#sfmc-req-043)

<a id="hdbk-3-2-1-13"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.1.13 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.1.13        Fault Tolerance and Common Mode Requirements
> Fault tolerance requirements
> specify how a system must continue to operate correctly even when one or more of its components fail. These requirements define the system’s ability to detect, isolate, and recover from faults without compromising safety or functionality.
> Common mode requirements
> address the need to identify, prevent, or mitigate failures that occur simultaneously across multiple components or subsystems due to a shared cause (e.g., power supply failure, software bug, environmental condition).
> Identify Fault Tolerance and Common Mode requirements to:
> To ensure system reliability and availability in the presence of faults.
> To prevent cascading failures and maintain safe operation.
> To identify and mitigate shared vulnerabilities that could lead to simultaneous failures.
> To support compliance with safety and reliability standards (e.g., ISO 26262, DO-178C, IEC 61508).
> Be sure to define and implement requirements for the following Best Practices:
> Require redundancy (hardware, software, data paths) with independent failure modes.
> Perform Failure Mode and Effects Analysis (FMEA) and Common Cause Analysis (CCA).
> Design for graceful degradation—maintain partial functionality when full operation is not possible.
> Implement diverse redundancy (e.g., different algorithms or hardware for the same function).
> Ensure physical and logical separation of redundant components.
> Fault Tolerance and Common Mode requirements are used in:
> Redundant systems (e.g., dual processors, backup sensors)
> Safety-critical applications (e.g., flight control, braking systems)
> Distributed systems (e.g., cloud infrastructure, autonomous vehicles)
> Embedded systems with real-time constraints
> Characteristics of Fault Tolerance and Common Mode Requirements
> Characteristic
> Fault Tolerance
> Common Mode
> Focus
> Recovery from individual faults
> Prevention of simultaneous failures
> Goal
> Maintain operation during faults
>
> Avoid shared points of failure
> Scope
> Component-level or subsystem-level
> System-wide or cross-component
> Design Strategy
> Redundancy, error detection, recovery
> Diversity, isolation, independence
> Testability
> Verified through fault injection and stress testing
> Verified through hazard and dependency analysis
> Criticality
> Essential for high-availability systems
> Crucial for safety-critical systems.
> Examples of Fault Tolerance and Common Mode Requirements
> Fault Tolerance Requirements
> The system shall continue operating in degraded mode if one of the redundant sensors fails.
> The software shall automatically restart the communication module if it becomes unresponsive for more than 2 seconds.
> The system shall detect memory corruption and switch to a backup memory bank.
> Common Mode Requirements
> The system shall not rely on a single power source for both primary and backup controllers.
> The software and hardware watchdogs shall be implemented independently to avoid common mode failure.
> The system shall isolate redundant communication channels to prevent simultaneous failure due to EMI.

Used for: [SFMC-REQ-030](#sfmc-req-030), [SFMC-REQ-041](#sfmc-req-041)

<a id="hdbk-3-2-2-1"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.2.1 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.2.1       Performance and Timing Requirements
> Performance and timing requirements specify measurable capacities and manageable volumes of activities for the system i.e., how fast or efficiently the system operates.
> Performance requirements
> define the acceptable limits for the system’s operational behavior under specific conditions. These constraints ensure the system meets expectations for speed, responsiveness, scalability, and resource usage.
> Timing Requirements
> focus specifically on time-related behavior, such as deadlines, latency, and real-time constraints.
> Identify Performance and Timing Requirements to:
> Ensure system responsiveness and reliability under expected and peak loads.
> Define measurable benchmarks for system performance.
> Guide architecture and design decisions to meet performance goals (e.g., need for load balancing, caching).
> Support scalability planning for future growth.
> Prevent bottlenecks and system failures under load.
> Enable performance testing and validation.
> Ensure compliance with real-time or mission-critical timing constraints.
> When capturing these requirements, define any requirements for speed, capacity, efficiency, and responsiveness. Consider including the following:
> Number of simultaneous users to be supported.
> Number of concurrent transactions and/or tasks to be supported.
> Amount of data to be processed within a specified time period (normal and peak loads).
> System response times.
> Failure recovery times.
> Output data availability.
> External hardware interface timing.
> Command execution timing.
> Maximum bandwidth throughput or capacity.
> Performance and Timing Requirements give the design team a set of parameters in which to design the software solution. These requirements are used to:
> Set quantitative targets for system behavior.
> Define acceptable thresholds for time-sensitive operations (e.g., latency, throughput, and resource usage.)
> Guide design trade-offs (e.g., speed vs. accuracy).
>
> Establish performance baselines for testing and validation.
> Examples of Performance and Timing Requirements
> Type
> Requirement Example
> Response Time
> The system shall respond to user input within 1.5 seconds 95% of the time under normal load.
> Throughput
> The system shall handle up to 1000 telemetry data points per second with no more than 2% packet loss under peak load.
> Latency
> Data packets shall be transmitted with a maximum latency of 50 milliseconds.
> Deadline
> The system shall complete sensor data processing within 100 ms of receipt.
> Real-Time Constraint
> The control system shall update actuator positions every 10 ms.
> Startup Time
> The application shall initialize and be ready for use within 5 seconds.
> Capacity
> The system shall support 1,000 concurrent users without degradation

Used for: [SFMC-REQ-037](#sfmc-req-037)

<a id="hdbk-3-2-2-3"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.2.3 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.2.3        Design and Implementation Constraints
> Design and Implementation Constraints are limitations or restrictions that affect how a software system is designed, developed, or implemented. These non-functional requirements must be adhered to during the software development lifecycle. They address constraints that "can be imposed by other standards, hardware limitations, etc."
> 214
> Document any constraints imposed by the system, hardware, standards, compliance, regulations, or tools.
> Identify Design and Implementation Constraints to:
> Ensure compliance with organizational, technical, or legal standards.
> Guide developers in making architectural and design decisions.
> Prevent rework by clarifying limitations early in the project.
> Align expectations among stakeholders, developers, and testers.
> Design and Implementation Constraints are used to:
> Set boundaries for design choices.
> Inform architecture and technology stack decisions.
> Highlight mandatory tools, platforms, or frameworks.
> Identify integration or interoperability requirements.
> Examples of Design and Implementation Constraints
> Here are some common examples of design and implementation constraints:
> Type
> Example of Constraints
> Hardware
> Must run on Raspberry Pi 4 with 4GB RAM.
> Software
> Must use PostgreSQL as the database.
> Programming Language
> Must be implemented in Java.
> Framework
> Must use React for the frontend.
> Security
> Must comply with HIPAA regulations.
> Performance
> Must support 1000 concurrent users.
> Integration
> Must integrate with existing SAP system.
> Deployment
> Must be containerized using Docker.
> Safety
> Must comply with the MISRA C coding standards for safety-critical systems.
> Additional "examples include requirements concerning
>
> Use of a particular [Computer Software Configuration Item] CSCI architecture or requirements on the architecture, such as required databases or other software units, use of standard, military, or existing components, or use of Government- or acquirer-furnished property (equipment, information, or software)
> Use of particular design or implementation standards, use of particular data standards, and use of a particular programming language
> Flexibility and expandability that must be provided to support anticipated areas of growth or changes in technology, threat, or mission."
> 214

Used for: [SFMC-REQ-053](#sfmc-req-053)

<a id="hdbk-3-2-3"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.3 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.3     Interface Requirements
> Interface requirements define how the software interacts with other systems, hardware, users, or other software components. These are critical for integration and interoperability as they define the boundaries and communication protocols between the system and its environment.
> Interface requirements cover all inputs and outputs for the software system to pass data to its appropriate location. There are a multitude of interface types that software systems may need to utilize to fulfill the software’s requirements. Some of the interfaces the software may have include external interfaces, internal interfaces, user interfaces, system interfaces, hardware interfaces, communication interfaces, and interfaces with services.
> Identify Interface requirements to:
> Ensure seamless integration with external systems or components.
> Define communication protocols and data exchange formats.
> Prevent compatibility issues during development and deployment.
> Support modularity and system scalability.
> Enable testing and validation of system interactions.
> To effectively define and manage end Interface requirements, be sure to perform the following Best Practices:
> Use Interface Definition Languages (IDLs)
> : For structured APIs (e.g., gRPC, Thrift, OpenAPI).
> Use diagrams
> : Include interface diagrams (e.g., context diagrams, sequence diagrams, interface mockups) to visualize interactions.
> Specify data formats
> : Clearly define input/output formats (e.g., JSON schema, XML structure).
> Include error handling
> : Describe how the system should respond to invalid inputs or failed connections.
> Document dependencies
> : Note any third-party systems, APIs, or hardware the interface depends on.
> Version control
> : Document versions of APIs, protocols, and interfaces to manage compatibility.
> Use consistent terminology
> : Align with industry standards and naming conventions and data types.
> Validate with stakeholders
>
> : Confirm interface expectations with developers, integrators, and end-users.
> Interface requirements are used to:
> Describe how the system connects to external systems or devices.
> Specify data formats, message structures, and protocols, reducing ambiguity.
> Define input/output behavior for each interface.
> Serve as a reference for developers and integrators.
> Note that interface specifications may be captured in a separate interface requirements document; in that case, a reference to the separate document needs to be included in the SRS.
> See also Topic
> 5.02 - IDD - Interface Design Description
> .

Used for: [SFMC-REQ-052](#sfmc-req-052)

<a id="hdbk-3-2-3-1"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.3.1 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.3.1       External Interface Requirements
> External Interface Requirements define how the software system interacts with external entities such as:
> Other software systems
> Hardware devices
> Users (via user interfaces)
> Communication networks
> Databases or storage systems
> Other external entities such as sensors and ground stations
> External Interface Requirements cover all inputs and outputs for the software system and expand on the interfaces. These requirements specify the data formats, protocols, communication methods, and interaction rules necessary for successful integration and interoperability. When capturing external interface requirements, consider including interfaces to items such as test equipment or transportation systems, CSCI-to-hardware, CSCI-to-CSCI, and/or CSCI-to-external facilities.
> Each external interface is identified by name and source.  Any identifying documentation, such as an ICD, is referenced for each interface.  An external interface diagram may be used as a description aid.
> Information such as the following is included, as applicable to the CSCI/system:
> Identifier (name).
> Description.
> Source (input) or destination (output).
> Valid range. Include Error handling and response codes.
> Units of measure.
> Timing.
> Data formats. (e.g., JSON, XML)
> Command formats.
> Type of interface, e.g., real-time data transfer, storage-and-retrieval of data.
> Authentication methods (e.g., OAuth2)
> Characteristics, e.g., data type, size, format, security, frequency, of data elements that the software must provide, store, send, access, receive.
> Characteristics of communication methods, e.g., message format, communication bands, transfer rate, API endpoints and protocols (e.g., REST, SOAP).
> Dependencies, versions, and Service Level Agreements (SLAs).
> Identify External Interface Requirements to:
> Ensure compatibility with external systems and components.
> Facilitate integration with external applications, APIs, platforms third-party services, hardware, or legacy systems.
>
> Define clear boundaries between the system and its environment.
> Support testing and validation of system interactions.
> Prevent miscommunication between development teams and external stakeholders.
> External Interface Requirements are used to:
> Describe how the system communicates with external components or entities.
> Specify input/output formats, data structures, and protocols.
> Define authentication, error handling, and data validation rules.
> Examples of External Interface Requirements
> The system shall integrate with the PayPal API to process online payments using REST over HTTPS.
> The Power Management Software must interface with onboard solar panel controllers to report real-time power generation to the telemetry subsystem.
> All external communication shall use HTTPS with TLS 1.3 encryption.
> See also Topic
> 5.02 - IDD - Interface Design Description
> .

Used for: [SFMC-REQ-025](#sfmc-req-025)

<a id="hdbk-3-2-3-6"></a>

### NASA-HDBK-2203 topic 5.09 §3.2.3.6 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.2.3.6       Communication interfaces
> Communication Interface Requirements describe how the software system exchanges data with other systems, components, or devices over a network or communication channel. These requirements define the protocols, data formats, timing, security, and error handling mechanisms used in communication. They are essential for ensuring interoperability, data integrity, and secure transmission between distributed systems.
> If not already covered in other areas, specify the various interfaces to communications. Define protocols, ports, and encryption standards including timeout, retry, and failover strategies. Also document any firewall and network configuration requirements.
> Identify Communication Interface Requirements to:
> Ensure reliable and secure data exchange between systems.
> Define communication protocols (e.g., HTTPS, MQTT, WebSocket) and standards to be used.
> Facilitate integration with external systems, services, or devices.
> Support scalability and performance in distributed environments.
> Prevent communication failures due to mismatched expectations.
> Communication Interface Requirements are used in client-server, distributed, or cloud-based systems to:
> Specify how data is transmitted (e.g., protocol, port, frequency).
> Define message formats, timing, and synchronization.
> Describe security mechanisms (e.g., encryption, authentication).
> Outline error detection and recovery strategies.
> Types of Communication Interface Requirements
> Type
> Description
> Examples
> Network Communication
> Data exchange over LAN/WAN/Internet.
> TCP/IP, UDP, HTTP, HTTPS.
> Message-Based Communication
> Asynchronous messaging between systems.
> MQTT, AMQP, Kafka, RabbitMQ.
> Remote Procedure Call (RPC)
> Invoking functions on remote systems.
> gRPC, XML-RPC, JSON-RPC.
> Web Services
> Communication via web-based APIs.
> REST, SOAP, GraphQL.
> Fieldbus/Industrial Protocols
> Used in embedded or industrial systems.
> CAN, Modbus, Profibus.
> Wireless Communication
>
> Data exchange over wireless protocols.
> Bluetooth, Wi-Fi, Zigbee, LoRa.
> Examples of Communication Interface Requirements
> Type
> Requirement Example
> Network Communication
> The system shall communicate with the central server over TCP/IP on port 443 using HTTPS.
> Message-Based Communication
> The application shall publish telemetry data to the sensor_data topic on MQTT broker every 5 seconds.
> Web Services
> The system shall consume weather data from
> https://api.weather.com/v3/forecast
> using REST and JSON.
> RPC
> The client shall invoke the getUserProfile(userId) method on the remote service using gRPC.
> Industrial Protocol
> The system shall read temperature values from a Modbus RTU slave device at address 0x01 every 2 seconds.

Used for: [SFMC-REQ-025](#sfmc-req-025), [SFMC-REQ-052](#sfmc-req-052)

<a id="hdbk-3-3"></a>

### NASA-HDBK-2203 topic 5.09 §3.3 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.3  Qualification Provisions
> Qualification Provisions are the planned methods, criteria, and conditions used to demonstrate that a software system or component meets its specified requirements. These provisions define the method for how each requirement will be verified or validated, typically through testing, analysis, inspection, or demonstration.
> So, in addition to the requirements themselves, their verification methods should be included in the SRS, either when the requirement is stated or in a separate verification matrix (if in a separate document, provide a reference.) For each requirement, clearly outline the methodology for verifying and validating requirements to ensure traceability and compliance. Maintain an SRS traceability matrix mapping requirements to tests (see
> SWE-052 - Bidirectional Traceability
> ).
> Types of Qualification Methods
> Method
> Description
> When Used
> Test
> Execute the system to observe behavior.
> Functional including safety, real-time performance, scalability, and interface requirements.
> Analysis
> Use models, simulations, or calculations.
> Performance, timing, or algorithmic requirements.
> Inspection
> Review documentation, code, or artifacts.
> Design, documentation, or coding standards.
> Demonstration
> Show functionality in a controlled environment.
> User interface, operational workflows, complex integration or edge cases.
> Examples of Qualification Provisions
> ID
> Requirement Example
> Qualification Rationale
> Qualification Method
> REQ-1
> The system shall encrypt all data at rest using AES-256.
> Inspection of configuration and analysis of encryption implementation.
> Inspection
> REQ-2
> The system shall respond to user input within 2 seconds.
> Test under simulated load conditions.
> Test
> REQ-3
> The system shall display a confirmation message after form submission.
> Demonstration during UI walkthrough.
> Demonstration
> REQ-4
> The software shall comply with coding standard XYZ.
> Inspection of source code and static analysis reports.
> Inspection, Analysis
> See also Topic
>
> 5.14 - Test - Software Test Procedures
> .

Used for: [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-048](#sfmc-req-048), [SFMC-REQ-054](#sfmc-req-054)

<a id="hdbk-3-4"></a>

### NASA-HDBK-2203 topic 5.09 §3.4 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.4  Rationale and Supporting Information
> Supporting rationale provides additional information to help clarify the intent of the requirements at the time they were written. The rationale should explain/justify why each requirement exists and its importance to mission success. The supporting rationale may be located with the requirements to which it applies. Consider including the following in the requirements rationale to provide context and justification:
> Reason for the requirement.
> Assumptions, e.g., requirement assumes availability of new technology development.
> Relationships, e.g., requirement is based on expectation for how users will interact with the software.
> Design constraints, e.g., requirements written based on trade studies or decisions made during the design phase.
> Supporting information referenced in external documentation.
> Guidance for
> SWE-050 - Software Requirements
> also provides information on requirements rationale.
> Example:
> Rationale: The real-time pressure monitoring requirement for propulsion systems is essential to prevent potential failures during orbital insertion due to fluctuating fuel chamber conditions.

Used for: [SFMC-REQ-001](#sfmc-req-001), [SFMC-REQ-002](#sfmc-req-002), [SFMC-REQ-005](#sfmc-req-005), [SFMC-REQ-006](#sfmc-req-006), [SFMC-REQ-007](#sfmc-req-007), [SFMC-REQ-008](#sfmc-req-008), [SFMC-REQ-009](#sfmc-req-009), [SFMC-REQ-010](#sfmc-req-010), [SFMC-REQ-014](#sfmc-req-014), [SFMC-REQ-015](#sfmc-req-015), [SFMC-REQ-016](#sfmc-req-016), [SFMC-REQ-018](#sfmc-req-018), [SFMC-REQ-020](#sfmc-req-020), [SFMC-REQ-023](#sfmc-req-023), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-032](#sfmc-req-032), [SFMC-REQ-034](#sfmc-req-034), [SFMC-REQ-035](#sfmc-req-035), [SFMC-REQ-036](#sfmc-req-036), [SFMC-REQ-037](#sfmc-req-037), [SFMC-REQ-038](#sfmc-req-038), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-043](#sfmc-req-043), [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047), [SFMC-REQ-048](#sfmc-req-048)

<a id="hdbk-3-5"></a>

### NASA-HDBK-2203 topic 5.09 §3.5 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.5  Additional Requirements and Information
> In order to build the software, there may be other requirements that must be complied with or information that is instrumental to the success of the project. They should be captured and documented also. They may include:
> Legal, regulatory, or compliance requirements.
> Use cases, scenarios, or workflows illustrating the requirements.
> Glossary of terms or abbreviations for clarity.
> References to related documents, policies, standards, or specifications.
> End of Life/Retirement/Decommissioning requirements.
> Supporting information (see IEEE 29148 section 9.6.20)

Used for: [SFMC-REQ-044](#sfmc-req-044), [SFMC-REQ-045](#sfmc-req-045), [SFMC-REQ-046](#sfmc-req-046), [SFMC-REQ-047](#sfmc-req-047)

<a id="hdbk-3-7"></a>

### NASA-HDBK-2203 topic 5.09 §3.7 (Guidance)

Source: https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695669/5.09+-+SRS+-+Software+Requirements+Specification

> 3.7  SRS Best Practices
> To comply with modern standards and effectively convey requirements:
> Use Clear and Precise Language
> : Write measurable, testable, and unambiguous requirements, avoiding vague terms like "efficient" or "easy to use."
> Align with Industry Standards
> : Follow frameworks such as ISO/IEC/IEEE 29148:2011 or similar for software requirement definitions.
> Visual Aids and Models
> : Enhance understanding using diagrams (e.g., UML models, data flow diagrams, or state machines) and prototyping where applicable.
> Enable Traceability
> : Maintain a requirements traceability matrix (RTM) to map requirements to design, code, and testing activities. Include system hazards, if applicable.
> Support Agile, Hybrid, or Traditional Workflows
> : Include flexibility in the SRS structure to accommodate iterative development or evolving requirements while maintaining version control.
> Use Requirements Management Tools
> : Leverage specialized tools (e.g., Jama Connect, DOORS, or JIRA) to manage complex requirements efficiently.
> Collaboration and Stakeholder Involvement
> : Engage users, developers, testers, and other stakeholders in reviewing the SRS for accuracy, completeness, and alignment with user needs.
> Incorporating best practices and modern methodologies ensures the SRS remains a living document that adapts to the dynamic needs of the project while fully supporting the development lifecycle. Keep the SRS consistent, concise, and focused on enabling successful delivery of the software solution.

Used for: [SFMC-REQ-022](#sfmc-req-022), [SFMC-REQ-024](#sfmc-req-024), [SFMC-REQ-039](#sfmc-req-039), [SFMC-REQ-053](#sfmc-req-053)
