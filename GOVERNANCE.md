# Governance — Informational Fork Protocol (IFP)

**Classification:** RESEARCH  
**Claim level:** 0 (hypothesis / protocol design only)  
**Governing source:** [ADL-Governance](https://github.com/beyond-repair/ADL-Governance)  
**Canonical physics definitions:** [ware-constant-phenomenology](https://github.com/beyond-repair/ware-constant-phenomenology)

## Allowed uses
- Protocol design and documentation of the Informational Fork Protocol (ZDP, DCH, TFM).
- Instrumentation script (`final_verification.py`) for computing Computational Burden Inequality under stated assumptions.
- Companion notes to the Ware Constant framework.

## Forbidden claims
- No claim that non-local informational retrieval has been experimentally demonstrated.
- No claim that T_Red / T_CIS violations have been observed in production systems.
- No claim that the Ware Constant W ≈ 0.08 is empirically measured beyond the derivation in the canonical repository.
- No product, production, or validated physics status.

## CI / Tests
- GitHub Actions workflow (`.github/workflows/ci.yml`) present. Runs pytest across Python 3.10–3.12 on push/PR to main.
- Latest observed: success on main head `436e6d6af76a5e368b7c681060a7e80c76660336` (run 45081730564, 2026-11-22).
- `final_verification.py` runtime is the Python 3.10+ standard library.
- `pip install -e ".[dev]"` then `pytest -q` checks the burden inequality, Landauer bound, screening formula, and CLI. Green tests / CI are not experimental validation.
- Prior: Sweep-627 (2026-11-03) local pytest 13 passed; demo CLI arithmetic confirmed.

## Lifecycle
- RESEARCH until experimental validation evidence is supplied and claim level raised under ADL-Governance CLAIM_VALIDATION.md.
- Do not promote to ACTIVE without evidence beyond arithmetic CI/tests.

## Sweep lock
- Sweep-128 (2026-09-08): docs lock complete; classification RESEARCH confirmed.
- Sweep-627 (2026-11-03): re-audit — RESEARCH / Claim-0 confirmed; tests green locally; no claim elevation; no CI by policy (later superseded by addition of ci.yml).
- Sweep-2026-11-30-1016: CI confirmed green; docs synced; RESEARCH / Claim-0 retained; no claim elevation.
