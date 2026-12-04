# e468-evs-evaluation-commitment-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Who chooses the rows decides the score.

| | |
|---|---|
| OMEGA seal | OMEGA-000000812 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T20:22:47Z |
| Merkle root | `d7e97949c6c7bdc353bba0b811e368d8633bba0d6e3e7163df52a7e9fe986f52` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PRE_COMMITTED_EVALUATION_SUPPORTED** |
| Files | 24 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e468-evs-evaluation-commitment-2026-11-28/`.

## Contents

- `EVS_ACCEPTANCE_REGISTRY.json`
- `EVS_DEVIATIONS.json`
- `EVS_EXTERNAL_REVIEW_STATUS.json`
- `EVS_FINAL_REPORT.md`
- `EVS_LIMITATIONS.md`
- `EVS_MANIFEST.json`
- `EVS_MEMORY.json`
- `EVS_NEXT_PLAN.md`
- `EVS_OMEGA_SEAL.json`
- `EVS_PILOT.json`
- `EVS_PREREGISTRATION.json`
- `EVS_PREREGISTRATION_FREEZE.json`
- `EVS_PUBKEY.pem`
- `EVS_PUBLIC_SUMMARY.md`
- `EVS_ROWS.json`
- `EVS_RUN_REPORT.json`
- `EVS_SIGNED_BODY.json`
- `EVS_TAMPER_RESULTS.json`
- `EVS_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_evs_offline.py`
