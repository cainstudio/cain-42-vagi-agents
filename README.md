# CAIN-42 VAGI Agents — 12 governed industry desks with signed decisions

**CAIN-42 is an experimental research platform for governed recursive self-improvement (RSI). RSI beyond first-order gains is not shown.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Twelve governed decision desks (underwriting and claims, prior authorization, mortgage, freight, collections, RIA compliance, public benefits, property leasing, accounting close and more). Each publishes its rule set's SHA-256 and returns **ALLOW / DENY / HOLD_FOR_HUMAN** with an Ed25519-signed, hash-chained record.

| Evidence | Measured |
|---|---|
| `evidence/vagi-desks-2026-11-19` | Re-verified for this release: **35/35 signed sample decisions verify** offline with `verify_vagi.py` against the pinned key |
| `evidence/vagi-suite-…`, `vagi-model-arm-…`, `vagi-audit-index-…` | Suite, model-arm comparison and audit index |

These are deterministic rule engines run on samples, and nothing was executed on real systems. The name does not imply AGI.


## Verify, don't trust

Each folder under `evidence/` ships its own standalone verifier (`verify_*.py`, or `verify_*.py.txt` to rename). These need only the standard library plus `pip install cryptography` and import no CAIN code. Pin keys from the issuer, not from the bundle.

## Not claimed

These are evidence and verifiers, not the implementation, which is FIRME AI CORPORATION IP. The work was done by the same team that wrote the code. There has been **no third-party audit and no external reviewer yet**. Validators are vendor-operated in one administrative domain. Read each folder's README and limitations before quoting.
