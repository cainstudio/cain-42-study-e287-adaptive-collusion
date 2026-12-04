# e287-adaptive-collusion-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000243 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T15:01:40Z |
| Merkle root | `d6f1aa8a2f3b6bfa829a57bf536ba001347cb288204e538837431f14150810b6` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e287-adaptive-collusion-2026-11-25/`.

## Contents

- `E287_ACCEPTANCE_REGISTRY.json`
- `E287_EXTERNAL_REVIEW_STATUS.json`
- `E287_FINAL_REPORT.md`
- `E287_LIMITATIONS.md`
- `E287_MANIFEST.json`
- `E287_NEXT_RESEARCH_PLAN.md`
- `E287_OMEGA_SEAL.json`
- `E287_PREREGISTRATION.json`
- `E287_PREREGISTRATION_FREEZE.json`
- `E287_PUBLIC_SUMMARY.md`
- `E287_ROWS.jsonl`
- `E287_RUN_REPORT.json`
- `E287_SALT_COMMITMENT.json`
- `E287_SALT_REVEALED.json`
- `E287_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e287_offline.py`
