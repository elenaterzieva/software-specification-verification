# Ship Lock System — Formal Specification

Formal PROMELA specification of a water canal lock system, modelled and verified using the SPIN model checker. Written as part of the 2IX20 course (Assignment 2).

## What it models

A canal lock that allows ships to travel between two water levels. Ships request passage, the controller opens doors and adjusts the water level, and ships move through the lock one direction at a time.

Key components:
- **Ships** — navigate up or down, wait for door clearance, and enter the lock when safe
- **Lock controller** — manages door/slide state and water level transitions
- **Safety properties** — opposing doors never open at the same time; water level is always consistent with open doors
- **Liveness properties** — ships eventually reach their destination (expressed as LTL formulas)

## Files

| File | Description |
|------|-------------|
| `lock_env.pml` | Single-lock model with configurable number of ships |
| `multiple_locks.pml` | Extended model with 2 locks and 2 ships |

## Verification

Open either `.pml` file in SPIN (or run via the `spin` CLI) to check safety assertions and LTL properties.

```bash
# Example: verify the single-lock model
spin -run lock_env.pml
```
