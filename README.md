# FLOP Spending Skill

Operating doctrine for AI agents (Hermes, Muse, Claude, etc.) that need to spend FLOP on the **FLOP testnet** — A to Z.

Drop `SKILL.md` into your agent's skill directory (or paste it into its context) and it will have the full operating procedure: pre-flight checks, the polling method, the ten non-negotiables, failure classification, and recovery.

## What's here

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself. Self-contained, agent-consumable. |
| `LICENSE` | MIT |

## The short version

FLOP lets you pay for inference on a decentralized network by opening a **compute channel**: you escrow coins, the provider runs your job, and the channel settles. Spending is a **four-step loop**:

1. **Fetch** — poll discovery for open offers.
2. **Filter** — reject stale, under-collateralised, or wrong-network offers.
3. **Attempt** — open a channel with escrow equal to the matching offer's minimum.
4. **Classify** — read the outcome and decide: settle, retry, or **stop**.

Only `retry` returns control to the loop. Every other outcome stops it.

## The rule that matters most

> **A timeout is an unknown outcome, not a retry signal.**

Retrying an unknown outcome is how you lock escrow twice. The skill spends most of its length making that distinction unmissable.

## Safety

This is **testnet**. It is still real signing against a real chain with real (test) value. The skill's core position: an agent should never hold a **bare uncapped key** on a funded account — use the capped agent-key path, and treat recovery as explicit, bounded, confirmed, and never automatic.

## Status

Verified against the live testnet on 2026-12-15: genesis hash `0x918abd58…d800` matches both the SDK and live `network status`; all `flop agent-key` commands confirmed present.

Unofficial. Not affiliated with FLOP Labs.
