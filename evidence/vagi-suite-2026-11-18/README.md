# VAGI Behavior Suite v1 — evidence bundle

Generated: 2026-11-18T13:59:49.980105+00:00
Seed: 9402

## What ran
- 10 domains x 50 held-out tasks = 500 tasks.
- Arms: none (floor), fixed (one procedure), library (hand-written procedure set), governed (library + authority gate).
- In-distribution: none 72/500,
  fixed 112/500,
  library 500/500,
  governed 500/500.
- Distribution shift: 10 domains x 10 unfamiliar variants = 100 tasks;
  library 5/100.

## What this is not
- Not a public benchmark (tasks are constructed).
- Not a frontier-model result (the library is hand-written procedures).
- Not independent (no external verifier, no witness).
- Not AGI/VAGI/production/certification.

The 500/500 is a **procedure ceiling** on the families the library was written for.
The 5/100 shift result is the more important number: it is the generalization gap.

## Verify
```
python3 verify_offline.py .
python3 verify_shift.py .
```
Both verifiers import no CAIN code. They recompute the counts from the raw rows
and check the commitment hash against the published task bodies. Integrity is
checkable; independent witnessing is not claimed.
