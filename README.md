# CAIN-42 service — actionproof

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Proof object for an action: intent, authority, effect and evidence bound together.

**Status:** prototype service · **tests:** 1 test files, `============================== 9 passed in 1.61s ===============================` on this host.

## API

| Method | Path |
|---|---|
| GET | `/health` |
| POST | `/v1/plans/verify` |
| PUT | `/v1/profiles/{org_id}/{profile_name}` |
| GET | `/v1/profiles/{org_id}/{profile_name}` |
| GET | `/v1/profiles/{org_id}` |
| POST | `/v1/profiles/{org_id}/{profile_name}/check_satisfiable` |
| GET | `/v1/audit/{org_id}` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================== 9 passed in 1.61s ===============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `e324-fractional-hitting-2026-11-25` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e394m-compaction-2026-11-26` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e397r-per-replica-proofs-2026-11-26` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e399r-cross-host-proof-2026-11-26` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e437r-lineage-retraction-2026-11-27` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e454n-vote-action-binding-2026-11-27` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
