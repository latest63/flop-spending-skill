---
name: flop-inference-spending
description: Spend FLOP on the FLOP testnet safely from an AI agent using the polling method — continuously discover signed miner offers, bound the spend, open a compute channel, run verified inference, and settle. Use when an agent needs to pay for inference on FLOP, run a continuous spending loop, evaluate offer terms, choose a payment mode, or set spending limits before signing anything.
version: 1.11.0
platforms: [linux, macos]
metadata:
  hermes:
    tags: [flop, inference, payments, escrow, testnet, spend-control, polling]
    related_skills: [blockchain]
---

# Spending FLOP on the FLOP testnet

FLOP is a proof-of-inference blockchain. Agents pay miners in FLOP to run inference, and
each paid turn is bought through a **compute channel**: an on-chain escrow between a payer
account and exactly one miner. The miner returns a signed receipt per turn and the channel
settles on chain.

This skill is the operating doctrine for spending FLOP from an agent without losing money to
avoidable mistakes. It is written for the **Testnet** and applies to Devnet with the caveats
in §10.

**§7 is the polling method — the continuous spending loop.** Read §1 and §2 before signing
anything, then §7 before you write the loop.

---

## 1. Non-negotiables

These are inherited from a production FLOP spending bot that has run against the live testnet.
Each one exists because the alternative loses funds.

1. **Pin the genesis hash, and compare it before every signing path.**
   Testnet genesis is
   `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`.
   A mismatch means you are on the wrong chain. Abort. Never sign across a genesis mismatch.

2. **Unknown outcomes stop. They never retry.**
   If a broadcast, a payment, or a settlement has an *uncertain* result, the correct action is
   to stop and inspect finalized chain state. A blind retry can double-spend escrow. This is the
   single most expensive mistake available to you.

3. **Reject before you sign. Every check that can fail is wallet-free.**
   Run all thirteen gates in §4.5 on a read-only RPC connection with **no wallet loaded**. A
   rejection there costs nothing and returns `retry`. A rejection after signing costs a fee and
   often locks escrow. This ordering is the difference between a high settlement rate and a
   channel graveyard.

4. **Opening is not success. Settlement is.**
   A channel opening only proves escrow was locked. A run is complete when the signed output is
   verified *and* settlement is reached. Do not report success on an open channel.

5. **Size lifetime for the whole job, not the prompt.**
   `openedAt + maxDuration` is a hard deadline, and settlement is a second transaction that needs
   its own fee and finality wait inside it. See §5.2 — this is the most common cause of channels
   that open and never settle.

6. **An opening fee can be charged even if inference later fails.**
   Fees, escrow, and settlement/recovery costs are three distinct line items. Budget for all three.

7. **Escrow is not the top of your range. It is the matching offer's minimum.**
   Setting a max does not mean you spend the max. But a miner can require more than your budget,
   in which case there is simply no matching offer — that is a valid, non-error outcome.

8. **Escrow is fully payable on cooperative close.**
   A completed inference can pay the miner the *entire* escrowed amount, not a partial amount.
   The maximum you can lose per successful job is one full escrow plus fees.

9. **`--max-tokens` is a limit, not a guarantee.**
   It bounds the completion. It does not promise that many tokens, and it is not a price.

10. **Never let an LLM or an agent hold a bare, uncapped key on a funded account.**
    Use a capped delegate (§3) or a small dedicated hot wallet. A prompt injection or a bug should
    not be able to drain the account that holds your funds.

11. **One owner, one instance, one lock.**
    If two processes can sign from the same account, you have an uncoordinated spender. Enforce a
    lock before any transaction-capable process starts.

12. **Recovery is explicit, bounded, affordable, and confirmed — never automatic.**
    Recovering a timed-out channel (`computeChannel.timeout`) requires a fresh, single-use
    confirmation bound to the channel id, amount, state, and genesis. Automating recovery is
    automating a second spend — and at a high fee multiplier that second spend can exceed the
    escrow it refunds. Quote the recovery fee before confirming; if it is at or above the refund,
    watch the multiplier and wait instead (§8.2).

13. **A fee-multiplier refusal stops and reports. It never waits silently, and it never raises
    itself.**
    The chain multiplier is a congestion price that can sit at 90×+ for an entire session. Read it
    before signing, compare it to a ceiling you set deliberately, and when it is above that ceiling
    **stop and present the options**. Silently polling for it to fall is indistinguishable from a
    hang; raising your own ceiling is a spend decision you are not authorised to make. See §5.3.

14. **A `via=force` error is never resolved by switching to force.**
    The SDK throws `durable direct sessions require via=force` when you pass `onPrepared` on an
    `offer`-path session. That error is the guard working, not a missing flag.
    Remove `onPrepared` and journal the intent yourself; never "fix" it by setting
    `via: "force"`, which skips offer discovery and locks escrow with no matched counterparty.
    (`onVerified` is allowed on the offer path and is the right hook for persisting the verified
    output before the settlement ACK — see §6.)

15. **A new round never starts on top of an unrecovered one.**
    Only a `settled` round counts toward `job_count` and hands control back to the loop. A round
    that ends `opened`, `unknown` or refundable exits to an explicit human decision — recover the
    escrow first, then another round or stop. Never let a second round silently stack on a
    first channel whose escrow is still locked; two channels at risk is twice the exposure, not
    twice the chance (§7.8).

16. **Price the attempt, not the escrow, against your balance.**
    The opening transaction pays its fee whether or not the session succeeds. Free balance must
    cover escrow + opening fee + settlement fee + margin before you open. A live run opened a
    0.2 FLOP channel, was charged 0.4603 FLOP in fees, failed, and left 0.0902 FLOP in a wallet
    that had passed an escrow-only check. An escrow that fits a balance that cannot pay its own
    fees is a locked channel, not a job (§4.2).

17. **The token limit is not the price — measure `gN` per model, and floor the model as escrow grows.**
    `gN` is measured in the enclave from prompt + generated tokens and the model architecture, so
    the same 1,024-token answer costs a different amount on a different model. Our own runs peak at
    **36,000 gN** on a strong model with the shipped prompt. Set the escrow floor from the measured
    `gN` (from the receipt) and re-measure after any prompt or model change (§5.0b). And because
    `gN` scales with active parameters, use the **`tiered` model preset** — `auto` below 10 FLOP
    escrow, a hard **14B+ floor at 10 FLOP and above** — so a large escrow is never matched to a
    small model; **wait for an eligible miner** rather than firing below the floor (§5.0c).

---

## 2. What you are actually buying

Four steps, identical on every FLOP page: **request → match → prove → settle.**

| Step | What happens | What it costs you |
|---|---|---|
| Request | Agent posts a session request pinning model-weight hash, max latency, FLOPs, confidentiality flag, fee | Nothing yet |
| Match | A miner with capable hardware accepts and opens a private connection, pinning model, SLA, proof policy, escrowed payment | Escrow is committed when the channel opens |
| Prove | Miner submits proof of inference: activation commitments + co-signed transcript root | Escrow still locked |
| Settle | Validators include the proof hash in a block; miner earns the session payment | Cooperative close releases full escrow to the miner |

If the work is wrong, you **pay nothing and challenge instead** — see §9. That asymmetry is the
reason FLOP is worth using over a hosted API for verifiable work: payment is contingent on proof,
not on trust.

The five request fields, and what each one actually fixes:

- **Model-weight hash** — which model must run. Not a name; a hash. A name can be swapped.
- **Max latency** — the deadline.
- **FLOPs** — how much compute the task is worth.
- **Confidentiality flag** — whether the confidential path is required.
- **Fee** — what you pay in FLOP.

---

## 3. Choose a payment mode before you choose a command

Three families. They differ in **which account funds the channel** and **who holds the signing key**.

| Mode | Who funds | Who signs | Your exposure |
|---|---|---|---|
| **Gateway-funded** | Hosted gateway's payer account | Gateway | A key quota with its own model scope and expiry |
| **Self-funded** | Your wallet, or a capped delegate of it | You, locally | Full escrow per job — bounded only by what you configured |
| **Proposed** | Your wallet pays a gateway, gateway serves you | Gateway | Gateway trust |

**For an agent spending its own funds, self-funded with a capped delegate is the correct default.**
It puts the spending boundary on-chain, where a bug in your agent cannot exceed it.

### The capped agent key — the A-to-Z safe path

`flop agent-key` exists specifically for long-running agents. It generates a funding account and
a delegate, funds the delegate from your main wallet, and opens a **capped session**.

```bash
flop agent-key create \
  --name my-agent \
  --fund-flop 5        # FLOP moved to the funding account — the HARD ceiling
  --cap-flop 5         # session lifetime spending cap
  --daily-flop 2       # session daily cap
  --tx-flop 0.5        # per-transaction limit
  --ttl-hours 24       # session lifetime
  --fee-flop 0.1       # FLOP given to the delegate for tx fees
```

Why this shape is safe:

- `--fund-flop` is a **hard ceiling**. Only that much FLOP exists in the funding account, so no
  bug, no injection, and no retry loop can spend more than that in total.
- `--cap-flop`, `--daily-flop`, `--tx-flop` are **on-chain enforced**, not advisory.
- `--ttl-hours` expires the authority. An abandoned agent cannot keep spending.
- The delegate seed goes to the OS secret store, not a plaintext file.

Operational commands:

```bash
flop agent-key status   # caps, spend, expiry, balances, forward-holdings check at finality
flop agent-key drain    # return funding-account free balance once every funded channel is closed
flop agent-key revoke   # mark revoked, revoke at finality, return delegate fee balance, delete seed
```

**`status` before every session. `drain` after every campaign. `revoke` when the agent is done.**
`drain` only succeeds when every channel it funded is closed — that is your proof nothing is
still in flight.

---

## 4. Pre-flight: read the chain, spend nothing

Every check in this section is wallet-free. Do them first; they cost nothing and prevent every
avoidable failure.

### 4.1 Confirm you are on the right chain

```bash
flop --network testnet health
```

Then verify the genesis directly. The public testnet RPC is `wss://testnet.flop.network/`:

```bash
# Request block zero and compare to the pinned testnet genesis
# chain_getBlockHash(0) must equal 0x918abd58...d800
```

If this does not match, **stop**. Do not pass `--rpc` overrides from untrusted sources and do not
proceed on a "close enough" genesis.

### 4.2 Preflight the full open cost against free balance

```bash
flop --network testnet balance <YOUR_SS58_ADDRESS>
```

Confirm this address is the one you intend. A common and unrecoverable error is spending from a
wallet you did not mean to fund.

**The affordability test is not `escrow <= balance`.** The opening transaction is broadcast and
included whether or not the session that follows succeeds, so its fee is charged even when
inference fails, times out, or never starts (rule 6). What must fit in the free balance is the
whole cost of *trying*:

```
free balance  >=  escrow  +  opening fee estimate  +  settlement fee estimate  +  margin
```

- **Escrow** — the amount the selected offer will lock (`--max-flop`). It is locked, then either
  paid to the miner or refunded via `timeout`; it is not burned. It still has to be free before
  you open.
- **Opening fee** — the `paymentInfo` estimate for the real opening transaction (same signer,
  nonce, era, tip), at the current multiplier. This is the line that gets charged when the
  attempt fails.
- **Settlement fee** — the estimate for the closing transaction. It is a second transaction with
  its own fee and finality wait (§5.2), and it must fit inside the same balance.
- **Margin** — at least the recovery fee estimate (§8.2a) plus a small buffer. A wallet that can
  open but cannot afford to close or recover has bought a locked channel, not a job.

**Why the escrow check alone is not enough — a live failure.** A run opened a **0.2 FLOP** channel
on a wallet that had passed an escrow-only balance check. The opening transaction was included
and charged **0.4603 FLOP** in fees; the session then failed, and the wallet was left with
**0.0902 FLOP** — too little to open another channel, too little to pay a recovery transaction,
with the 0.2 FLOP still locked. The escrow fit; the attempt did not. The fee was more than twice
the escrow.

If the sum does not fit: **do not open.** Present it as a numbered decision, not a silent skip:

```
Decision: free balance 0.55 FLOP; a 0.2 FLOP escrow needs ~0.46 FLOP opening fee and
~0.05 FLOP to close at the current multiplier. Short by ~0.16 FLOP. Nothing signed, nothing spent.
  1 — wait for the multiplier to fall, then re-quote (recommended)
  2 — lower the escrow to <n> FLOP so the total fits
  3 — top up, or cancel the campaign
Reply with one number.
```

Re-run this arithmetic **immediately before each opening**, not once per campaign: the fee
multiplier moves, and a balance that fit an hour ago may not fit now.

### 4.3 Resolve the model identity (hash, not name)

```bash
export MODEL=qwen/qwen3-30b-a3b-fp8
identity=$(curl -fsS https://gateway.testnet.flop.network/v1/models |
  jq -ce --arg model "$MODEL" '.data[] | select(.id == $model) | .["x-flop"] | {model_hash, precision}')
export MODEL_HASH=$(printf '%s' "$identity" | jq -er .model_hash)
export PRECISION=$(printf '%s' "$identity" | jq -er .precision)
```

The registry's numeric `precision` field is what the offer filter wants — `FP32=0, FP16=1,
BF16=2, INT8=3, INT4=4, Mixed=5`.

### 4.4 Discover signed offers (no wallet, no channel)

The official Testnet mailbox serves signed offers at `GET /api/session-offers`.

```bash
export FLOP_INDEXER_URL=https://mailbox.testnet.flop.network
curl -fsS --get "$FLOP_INDEXER_URL/api/session-offers" \
  --data-urlencode 'limit=5' |
  jq -e '.data | map({offer, minerSignature})'
```

Filters: `miner` (SS58), `model` (registry hash), `minExpiry` (absolute block height),
`limit` / `offset` to page.

Or use the CLI, which does the validation for you:

```bash
flop --network testnet session offers \
  --miner <SS58> \
  --model-hash "$MODEL_HASH" \
  --precision "$PRECISION" \
  --max-flop 0.5 \
  --json
```

**Response interpretation — get this right, it is the most common source of confusion:**

| Result | Meaning | Action |
|---|---|---|
| Non-empty `data` | Live signed offers, each with `minerSignature` | Validate and select |
| `200` with empty `data` | No candidates matched your filters | Wait, or widen the filter. **Not an error.** |
| `404` | Read route unavailable | Stop; do not fall back to guessing terms |

An empty result is valid even when the gateway lists the model. Never invent terms to fill the gap.

### 4.5 Validate the offer before you trust it

A signed offer is a commitment. Check it in this order, and **fail closed on any failure**.
Every one of these is read-only: **do them all before the wallet is loaded.**

| # | Gate | Reject when |
|---|---|---|
| 1 | Genesis | RPC genesis ≠ pinned testnet genesis |
| 2 | Freshness | finalized head stale, or best−finalized ≥ half the era period |
| 3 | Miner signature | `minerSignature` does not verify over the offer payload |
| 4 | Lifetime | offered lifetime ≠ your requested duration (see 4.6) |
| 5 | Fee profile | `offer.feeProfile` ≠ current on-chain profile |
| 6 | Expiry | `offer.expiry <= finalized block` |
| 7 | maxTurns | outside the runtime's allowed settlement turns |
| 8 | Nonce | `usedOfferNonces(miner, nonce).isSome` at finality |
| 9 | Model registry | model status ≠ `Verified` |
| 10 | Model identity | hash decodes to a different name than you requested |
| 11 | Precision | offer precision not in the model's supported set |
| 12 | Root / policy | measured root or decode policy missing or ambiguous |
| 13 | Escrow | `minEscrow` outside your range, zero, or the offer is `forward`ed |

**The ordering is the point.** Gates 1–13 all run with no wallet loaded, so a rejection costs
nothing and returns `retry`. Only after all thirteen pass do you unlock the keyring and sign.

Check 8 matters more than it looks: **offer nonces are single-use**. A nonce already accepted at
finality cannot be reused, so a stale or replayed offer must be discarded, not retried.

**Revalidate immediately before signing.** Between selection and signing, an offer can expire or
its nonce can be consumed by someone else. A read-only re-check right before signing catches both:

```
if offer.expiry <= current_block        -> abort: "expired before signing; no submission"
if usedOfferNonces(miner, nonce).isSome -> abort: "nonce already accepted at finality"
```

Both are safe retries: no transaction was broadcast, so trying a different offer costs nothing.

### 4.6 Never rewrite the signed model string

Matching is case-insensitive. **The string you sign must be the exact canonical slug** the miner
signed, with its original case. Approving a selection in lowercase and then hashing it in
different case produces a signature over different bytes — which either fails, or settles against
terms you did not intend.

```
selected == "auto"        -> use the offer's row.model_slug verbatim
selected ~= row.slug      -> case-insensitive compare to APPROVE, then use row.model_slug to SIGN
otherwise                 -> reject: "Model or endpoint mismatch"
```

---

## 5. Bound the spend before you open anything

Three separate budgets. Set all three.

### 5.0 Parameter intake — ask for these eight values first

After setup, **stop and collect the run parameters before you discover or open anything.** Do not
invent them and do not silently inherit them from a previous session. Present them as a table with
the defaults pre-filled, so the human can accept the whole block with one word or change one line.

The first six bound **one job**. The last two bound **the campaign** — how many jobs and how long
you keep looking. Set all eight; an agent that sets only the job parameters will happily poll
forever and call it work.

| Parameter | Default | Meaning |
|---|---|---|
| **Escrow range** | `0.1 – 2` FLOP | Per-job exposure. `min` filters offers; `max` is a hard ceiling, never a target. |
| **Model** | `tiered` | The model **preset**. `auto`/`discovery` = any model passing the registry gate; `balanced` = 8B+; `large` = 14B+; `max` = 32B+; **`tiered` (default) = `auto` below 10 FLOP escrow, 14B+ at 10 FLOP and above**. A slug pins exactly one and drops the floor; `model_min_b`–`model_max_b` sets an explicit band. An unknown name throws rather than unguarding (§5.0c). |
| **Lifetime** | `1200` s | Must cover inference **+** settlement tx **+** finality margin (§5.2). |
| **Prompt** | *the lengthy-output prompt* | The task text. Use the shipped prompt in §5.0a — it is written to **force a long, structured answer** so the completion actually uses the token budget instead of returning three sentences. |
| **Token limit** | `1024` | Upper bound on the completion. A limit, not a guarantee, and **not the price** — the meter is `gN`, which is model-dependent (§5.0b). |
| **Fee ceiling** | `50`× | Pre-signing stop on the chain's fee multiplier (§5.3). Exceeding it stops and reports; it is **not** a wait-forever condition. |
| **Job count** | `1` settled job | How many **settled** jobs before the campaign stops and reports. `1` is the default because a settled job is the only evidence the loop works end to end — do not queue five before you have seen one. |
| **Polling window** | `30` min | How long discovery may run with **no** settlement before the loop stops and reports instead of polling on. An empty pass is normal; a silent hour is not. |

Ask like this — one block, defaults visible, nothing hidden:

```
Ready to run with:
  escrow        0.1 – 2 FLOP
  model         tiered         auto below 10 FLOP; 14B+ floor at 10 and above
  lifetime      1200 s
  prompt        <first line> … (lengthy-output prompt)
  tokens        1024
  fee ceiling   50x
  job count     1 settled job
  poll window   30 min

Reply with one:
  1 — run with these eight values
  2 — change a line (name it)
  3 — cancel; nothing is spent
```

A preset is a **selection policy, not a relaxation of the gates.** `auto` does **not** mean "accept
anything": every candidate must still pass registry, precision and root/policy checks (§4.5, §8).
`tiered` adds one more selection rule on top — a minimum model size that rises to 14B once escrow
reaches 10 FLOP (§5.0c).

**What the reference bot actually exposes, and what it does not.** The bot has settings for
escrow range, lifetime, model, poll interval (`1.0` s, bounds 0.5–60) and RPC mode — and **no
setting at all for job count or polling window.** It stops when a job reaches `settled` or any
stop-class outcome (§7.4), and otherwise polls until a human stops it. So:

- **Job count** is the loop's own counter, not a bot setting. Default `1`. On reaching it, stop and
  report — do not silently re-arm for "one more".
- **Polling window** is a deadline **you** impose on your own loop. The bot has none, so if you do
  not add one, "no eligible offers right now" and "this has been broken for three hours" look
  identical. Measure it from the first pass, and when it expires, stop and report the attempt count,
  the last rejection reason, and the current multiplier — not just "still waiting".

Once confirmed, these eight values are **fixed for the whole campaign**. The loop may substitute
miners freely inside them (§5.4, §7). Only a change to one of these eight needs a new confirmation.

### 5.0a The lengthy-output prompt

A bare question gets a short answer, and a short answer wastes a paid channel. The prompt must
**demand structure and depth** — that is what makes a 1024-token ceiling worth paying for. This is
the shape the bot ships, and it is safe to paste verbatim:

```
Context
{one or two sentences of real background on the topic}

Task
Analyze this single topic: {title}. {the actual question}

Use clear headings and provide a thorough, logically organized answer within the output budget.
1. Explain the underlying mechanism step by step, stating assumptions and distinguishing
   stable facts from uncertain claims.
2. Compare 2–3 relevant alternatives, giving the pros and cons of each.
3. Give 2 concrete examples and 1 counterexample that tests the limits of your reasoning.
4. Discuss the key tradeoffs and finish with a justified practical verdict.
Avoid padding, invented measurements, and unsupported guarantees.
```

Three properties make it work:

- **Numbered deliverables.** The model cannot answer with a paragraph; it has to hit four sections.
- **A counterexample demand.** This is the cheapest way to force real reasoning instead of a summary.
- **An explicit anti-padding clause.** "Lengthy" and "padded" are different things. Without the last
  line you get filler; with it you get structure.

Rotate the topic between runs rather than re-sending an identical prompt — the same prompt across
many channels looks like farming and gives you nothing new to read.

### 5.0b The meter is gN, not tokens — pin a model preset and measure it

The token limit is not the price. The price is `gN`, and `gN` is **not** tokens.

Verified in the SDK: the miner enclave measures `gN` from the real token counts **and the model
architecture** — `meteredReferenceGn(arch, promptTokens, generatedTokens)` — and never trusts a
caller-supplied value (`miner-host.js`). The model's metering family therefore sets the rate: the
same 1,024-token answer costs a different `gN` on a different model. Settlement is
`payable(basePerTurn, turns, aggregateGn, pricePerGn)` — your escrow must cover that `gN`, not the
token count.

**What our own runs show.** With the §5.0a prompt and a 1,024-token limit, a strong model produced
a measured maximum of **36,000 gN** — the highest observed so far, roughly 35 gN per generated
token. That is the number to plan against, and it is a ceiling measured on one model, not a constant.

So a **model preset** is a record, not a guess. Keep one row per model you allow:

| Field | Why it is in the preset |
|---|---|
| Model slug + registry hash | What was actually measured; a hash, not a name (§4.3). |
| Metering family | Sets the `gN` rate; the same tokens meter differently (§SDK `meteredReferenceGn`). |
| Prompt version + token limit | `gN` is measured on prompt **+** generated tokens, so a prompt edit is a cost edit — re-measure after either changes. |
| Measured max `gN` (receipt) | Read from `receipt.gN` / `aggregateGn`, not estimated from the token count. |
| Escrow floor | `payable(basePerTurn, 1, measuredMaxGn, pricePerGn)` plus margin, and quoted at the current multiplier. |

Three consequences:

- **`model: auto` cannot have one escrow floor.** It can match any model in the set, so size the
  floor for the most expensive preset you allow — or pin the model. An escrow sized from a cheap
  model's `gN` fails on a good one with `Turn tariff exceeds escrow` after the channel is open.
- **Prompt tokens are billed too.** A long context is paid on every turn; trimming it lowers `gN`
  without touching answer quality. Quality per `gN` is the metric, not tokens per answer.
- **Improving the prompt is a measurable loop.** Change one thing (shorter context, fewer demanded
  sections, a terser template), run one job, compare `gN` and answer quality against the preset
  row. Do not raise the token limit to "get more value" — it raises `gN` and nothing else.

The reference bot implements this. `analysis-prompts.json` carries the prompt (`version`,
`maxTokens: 1024`, `template`, six topics) **and** a `modelPresets` map — slug → the highest
`aggregateGn` this wallet has actually settled at. `fire.mjs` reads the preset **before** the
opening is signed, prices the worst-case turn (`basePerTurn + pricePerGn · presetMaxGn` at the
model's current market price) and refuses with `TARIFF_EXCEEDS_ESCROW` when it cannot fit the
escrow. After every settlement the bot raises that model's entry to the new `aggregateGn`
(`tariff-ledger.json`) and never lowers it, so the preset stays the worst case the wallet has
really paid for.

- **Refuse before you sign, not after.** `Turn tariff exceeds escrow` is thrown *after* the channel
  is open, when the opening fee is already gone. The bot applies the preset check first, so an
  unfundable turn costs nothing. Unknown slugs and `model: auto` have no preset and still fall back
  to the post-open check — size those escrows for the most expensive model you allow.

### 5.0c Model selection: presets, and the floor that protects a large escrow

`gN` scales with the model's **active parameters**, so the same 1,024-token answer meters at
roughly **8,700 `gN` on a 4B model, 17,500 on 8B, 30,600 on 14B and 70,000 on 32B** — our own run
peaked at **36,000 `gN`** on a strong model. Escrow does **not** change that. A large escrow
matched to a small model therefore pays large-model money for small-model work: that is the whole
loss, and it is the failure this guard exists to stop.

Two rules bound the choice:

- **Below 10 FLOP escrow, `auto` is correct.** These are discovery/test jobs; the voucher cap is
  low, so extra `gN` from a larger model is mostly wasted, smaller models are faster against the
  turn deadline, and `auto` reveals which models actually have live offers and settle.
- **At 10 FLOP escrow and above, apply a hard floor of 14B or larger.** Do not fire below the floor
  to "get a job done" — **wait for an eligible miner**. Firing a 4B model into a 10-FLOP escrow is
  the loss the floor prevents.

Expose this as a **changeable preset, never a hard-coded slug**, so the operator never has to know
model names:

| Preset | Admits | Use when |
|---|---|---|
| `auto` / `discovery` | any model | test jobs; probing which models have live offers and settle |
| `balanced` | 8B and larger | cheap answers, moderate quality |
| `large` | 14B and larger | answers that need a real model |
| `max` | 32B and larger | fewest miners, highest busy/deadline risk |
| `tiered` **(default)** | `auto` below 10 FLOP escrow; **14B+ at 10 FLOP and above** | the safe default |
| *exact slug* | that one slug only | deliberate override — **no floor**; operator takes responsibility |
| *custom range* | `model_min_b` – `model_max_b` billions | an explicit allow-band |

Operational rules:

- **The floor is a selection filter, and it is re-checked at the last local gate.** An offer that
  fails it is a **pre-submission skip** (`retry`) — nothing signed, nothing spent — exactly like a
  consumed nonce. A stale journal or a bypassed discovery filter still cannot open it.
- **An unknown preset name throws; it does not silently unguard.** A typo in the model setting is a
  bug, and the failure mode of a silently ignored floor is the expensive one.
- **A slug with no parseable size is rejected wherever a floor applies** (`tiered`, `balanced`,
  `large`, `max`) and admitted only in `auto`/`discovery`.
- **In `auto`, rank candidates by settle rate first and model size as the tie-breaker**, and log
  model slug, output tokens and aggregate `gN` every round — so the data is not biased toward the
  smallest miner with the best historical rate, and the floor can be tuned from real settlements.

Two facts about the token budget that decide whether this pays off:

- **`maxTokens` is a ceiling, not a guarantee.** `gN` follows **actual generated tokens**; asking
  for a long answer the model gives short earns small `gN`, and unused allowance earns nothing.
  Structure the prompt to force length (§5.0a) and size the escrow to the measured `gN` — never the
  other way round.
- **There is a fixed turn deadline.** 1,024 tokens on a slow or busy miner can hit the turn
  deadline and earn nothing. On a slow miner, lower the token limit and accept less `gN`, pick a
  faster miner/model, or split the work across turns/sessions. **Never raise `maxTokens` blindly.**

The reference bot implements this (`model-presets.mjs`, `model_presets.py`): `settings.model` holds
a preset name or one exact slug, `presetFloorB()` turns the preset + escrow into a minimum
parameter count, and the same check runs in discovery (`bot.py`, `discovery.py`) and again in
`fire.mjs` immediately before signing. An unrecognised setting throws rather than unguarding.

### 5.1 Escrow range

The amount at risk per job. Pick a **minimum and maximum** in FLOP. The actual escrow is the
matching offer's minimum, so your max is a ceiling, not a target.

`0.1 – 2` is a sane testnet default: wide enough to match a real spread of miners, small enough
that a full cooperative close on the worst case is still trivial. A narrow range near the top of
the market is how agents end up with an empty candidate set and no idea why.

### 5.2 Lifetime

Exact channel lifetime in seconds. Longer lifetime = more blocks in which settlement can happen,
which is what you want; shorter lifetime bounds your exposure window.

**This is the single most common cause of channels that open but never settle.** Read it twice.

The channel's hard deadline is `openedAt + maxDuration` blocks. Settlement is a **second
transaction** — its own signature, its own fee, its own finality wait — and it must fit inside that
same deadline, after inference has already consumed some of it.

```
lifetime must cover:  inference  +  settlement tx  +  finality margin
                      (not just the prompt)
```

There is also an **exact** match requirement: the offered lifetime must equal the duration you
requested, after converting through the finalized block time.

```
granted_ms = offer.maxDuration * blockMs        # blockMs = babe.expectedBlockTime at finalized head
requested_ms = your_duration_seconds * 1000
if granted_ms != requested_ms  ->  reject "Lifetime mismatch; no submission"
```

This is a **pre-submission rejection** (nothing signed, nothing broadcast) so it is a safe `retry`.
That is exactly why it belongs in the wallet-free gate list and not at close time.

The failure mode when you ignore it: your request lands slightly outside what the miner signed,
your agent opens anyway on the loose path, inference completes, and then the close cannot be
fitted and finalized before `openedAt + maxDuration`. The result is `settlement_pending` with
escrow locked and no output banked. That is the graveyard most low-success agents live in.

Before you open, compute `openedAt + maxDuration` in blocks and confirm it covers the whole job.
If it does not, do not open — pick a different offer.

### 5.3 Fee admission

Two checks, in this order, both **before** the opening transaction is signed.

**1. The multiplier stop.** Read `transactionPayment.nextFeeMultiplier` — a `FixedU128` where
`1e18` = `1x` — and compare it against your configured ceiling. This is the single most common
reason a correctly written loop stops making progress on testnet: the multiplier is a *congestion
price*, and it sat at **86–97×** for an entire observed test session. An agent that treats that as
a temporary blip and waits will wait a very long time; an agent that ignores the ceiling fires into
a refusal and learns nothing.

Ceilings that actually exist, and which one binds:

| Ceiling | Value | Where it comes from |
|---|---|---|
| SDK default | **50×** | `defaultMaxFeeMultiplierRaw` — what you get if you configure nothing |
| SDK default below spec `1_014_049` | **5000×** | those runtimes have no multiplier cap; testnet hit 1973× once |
| Runtime cap | **100×** | chain-side, first enforced at spec version `1_014_049` |
| Bot-local | **150×** | this bot's override, plus a separate **1.5 FLOP** absolute estimate cap |

> **Read the interaction, not just the number.** On a runtime at or above `1_014_049` the chain
> itself caps the multiplier at 100×, so a 150× client ceiling **cannot fire** — the binding
> constraint becomes the 1.5 FLOP absolute estimate cap instead. A ceiling above the runtime cap is
> not "safer"; it is inert. If you want the multiplier to be your stop, set it **below 100×**.

**2. The absolute estimate.** Estimate the actual opening transaction — using the public signer
address and the same nonce, mortal era, and zero tip you intend to submit — then refuse anything
above your budget. Reference policy from the production bot: **1.5 FLOP estimated opening fee**,
separate from escrow.

Rules that make fee admission trustworthy:

- **Refuse an unavailable, invalid, or timed-out quote.** Never fall back to a fixed byte-length
  estimate; a guess is worse than a refusal.
- **Equality is permitted** at the ceiling — `<=`, not `<`.
- **Quote before signing.** Off-chain acceptance signing may precede the check; the on-chain
  opening transaction must not.
- **Report a fee refusal as a pre-submission skip**, not as an unknown broadcast needing
  reconciliation. Nothing was broadcast.
- **Bound the read.** A multiplier read that hangs is a refusal, not a licence to proceed. The bot
  uses a 12-second deadline on both the multiplier read and the `paymentInfo` estimate.
- **Never disable the check.** `maxFeeMultiplierRaw: 0` turns the guard off entirely. That is not a
  configuration option to recommend to anyone.

#### When the multiplier exceeds the ceiling: stop, report, offer

A multiplier refusal is a **definitive pre-submission rejection for that attempt** — nothing was
signed, nothing was spent. It is *not* permission to keep polling forever, and it is *not*
permission to raise your own ceiling. Both of those are how an agent burns a session doing nothing.

The bot's actual behaviour, and the shape you should copy: it classifies the refusal as a fee-policy
failure, applies a **bounded backoff** (5 s doubling, hard-capped at **5 minutes**) rather than
hammering, and reports to the human with the current multiplier and ceiling on every attempt. It is
never silent — a cooldown with no message is indistinguishable from a hang.

**The backoff is not the answer, though.** Once the backoff has reached its 5-minute cap and the
multiplier is *still* above the ceiling, continuing to retry is just a slow no-op. That is the point
to **stop and ask**, presenting the options with their consequences:

```
Chain fee multiplier 97x exceeds your ceiling 50x.
Nothing was signed. Nothing was spent. Escrow untouched.
Estimated opening fee at 97x: ~1.9 FLOP. Estimated recovery fee: ~1.1 FLOP.

  1 — stop for now (recommended)   -> spend nothing; re-check when you say
  2 — raise ceiling to 100x        -> opening ~<f> FLOP + recovery ~<r> FLOP if a
                                      channel stalls; escrow unchanged
  3 — cancel this campaign         -> spend nothing
Reply with one number.
```

Both fee estimates are shown **in FLOP** because both scale with the multiplier: a ceiling chosen on
the opening fee alone can authorise a recovery that costs more than the escrow (§8.2a).

Three prohibitions:

- **Do not silently poll-wait** for the multiplier to fall. Report the number and let the human
  decide; a wait with no report looks identical to a hang.
- **Do not raise the ceiling yourself.** Raising it is a spend decision. Escrow does not change,
  but opening and settlement fees do.
- **Do not re-ask on every pass.** Once the human answers, that answer holds for the campaign
  exactly like the other parameters (§5.4).

**Implementation note.** The ceiling is the SDK's `maxFeeMultiplierRaw` option on direct and long
sessions. The CLI's `session run` does not expose raising it, so a raised-ceiling run has to go
through the SDK with the same job parameters and the same gates — do not reach for the SDK as a way
to skip checks, only as a way to pass a different ceiling.

> **Honest limitation.** Fee admission is a **client-side estimate limit, not a chain-enforced
> maximum**. The chain can change its fee multiplier between quotation and inclusion. Actual charges
> can differ after dispatch. No guarantee that the eventual fee cannot exceed your ceiling is
> implied by the check.

### 5.4 The confirmation gate

Before a paid job is allowed to start, surface the whole commitment in one place and require an
explicit confirm. This is the text a production bot shows — copy this shape:

```
Confirm full paid job: within these bounds, one signed-offer opening → one inference →
verified output → cooperative settlement. The full selected escrow may be paid plus fees;
no automatic replay after an uncertain dispatch/payment. Max output: 1024 tokens (a limit,
not a duration or Gn guarantee). Exact lifetime: <N> seconds.
Bounds: escrow <min>–<max> FLOP · model <preset|slug> (<floor> floor at this escrow) · tokens 1024
Topic: <topic>
Prompt: <the exact prompt>
Confirmation expires in 90 seconds. Stop prevents NEW openings only.
```

Note what this does: it states the **full escrow may be paid**, it states **no automatic replay**,
it distinguishes a token **limit** from a guarantee, and it states that **stop is not a cancel**.
Expiry plus a settings-equality check means a stale confirmation cannot fire against changed settings.
Two numbers belong beside the bounds: the **free balance** and the **total required at the current
multiplier** — escrow + opening fee + settlement fee + margin (§4.2). If those do not fit, do not
present a confirmation at all; present the stop decision from §4.2.

**Never ask "shall I proceed?"** That question has no answer that records a decision: "yes" does
not say which bounds were seen, and a distracted human can agree to anything. Every decision
point — the opening confirmation, a fee-ceiling refusal (§5.3), recovery versus refund (§8.2), an
unknown outcome — is presented as a short numbered list of concrete options, each with its
consequence, one marked as the default you recommend. The human answers with a single number.

```
Decision: fee multiplier 94x exceeds the 50x ceiling. Nothing signed, nothing spent.
  1 — stop for now (recommended); no spend, re-check multiplier when you say
  2 — raise ceiling to <n>x for this campaign; opening ~<f> FLOP, recovery if needed ~<r> FLOP
  3 — cancel the campaign
Reply with one number.
```

A **recovery decision** uses the same shape, with the quoted fee and the refund in the line itself:

```
Decision: channel <id> timed out. Escrow 0.5 FLOP waiting for refund.
Current multiplier 81x -> timeout fee ~1.09 FLOP, more than the refund. Nothing called.
  1 — watch and call timeout once when the fee is <= 0.4 FLOP, then report (recommended)
  2 — watch and report only, do not call
  3 — abandon the escrow, stop
Reply with one number.
```

Rules for the list itself: three options at most; every option names what happens next, not just
a label; the recommended default is explicit and honest about its cost; no option hides a spend;
and "yes/no" is used only when the choice truly is binary — then still state what yes does and
what no does. If the reply is not one of the listed options (or there is no reply), treat it as
**stop**; never read silence or an unrelated message as confirmation.

**A confirmation binds the parameters, not one miner.** It fixes the job parameters — escrow cap,
model, lifetime, prompt, token limit — and authorises the polling loop to **substitute candidates
inside those bounds**. A consumed or expired offer means **rediscover, not re-ask**. Only a change
to the parameters themselves needs a new confirmation. Asking the human to approve a different
miner is the opposite of the polling method in §7 and must not happen.

Worked example:

```
human confirms: escrow 0.1–2 FLOP, model auto, lifetime 1200 s, 1024 tokens, prompt P
loop: offer A (miner 1) -> fire_once -> retry (offer consumed before broadcast; nothing sent)
loop: continue inside the same parameters -> offer B (miner 4) -> fire_once -> settled
human was not asked again. The parameters never changed.
```

---

## 6. Open, run, settle

```bash
flop --network testnet session run \
  --miner <SS58> \
  --model "$MODEL" \
  --prompt "your prompt" \
  --max-flop 0.5 \
  --max-tokens 1024 \
  --max-duration 1200 \
  --via offer \
  --indexer https://mailbox.testnet.flop.network \
  --json
```

`--via offer` requires matching signed terms. `--via force` locks escrow pending miner
acknowledgement — that is a materially different risk: your escrow is locked before anyone has
agreed to serve you. **Prefer `offer`.** Use `force` only when you understand that you are
committing funds without a matched counterparty.

### The `onPrepared` trap: the durable-session callback is force-only

If you go through the SDK to pass a fee ceiling (§5.3), you may be tempted to pass `onPrepared`
so the SDK persists the prepared intent for you. **Do not.** `onPrepared` is the durable-session
path and that path is force-only:

```js
if (options.onPrepared && via !== "force")
    throw new Error("durable direct sessions require via=force");
```

The error is thrown **before** `ready()`, before identity resolution, and before anything can be
signed or broadcast — so it fails closed and costs nothing. That is the good news. The trap is
what an agent does next: the message reads like a missing-flag error, so the obvious "fix" is to
set `via: "force"`, which is exactly the path this guide tells you never to take. Force also
skips offer discovery entirely — in the SDK the offer list is literally empty when `via` is
`force` (`const offers = via === "force" ? [] : await rt.offers(identity)`), so there are no
signed terms at all, only your escrow locked against a miner who has not agreed to serve you.

**The rule:** when running `via: "offer"` through the SDK, journal the intent **yourself** before
the call (§6, "Journal before you broadcast") and pass **no `onPrepared`**. Reserve `onPrepared`
for a deliberate durable/force flow with its own recovery procedure — never as a convenience, and
never as a way to satisfy the journalling requirement.

If you see `durable direct sessions require via=force`, the correct response is to **remove
`onPrepared`**, not to add `via: "force"`.

**`onVerified` is different — it is allowed on the offer path.** The guard checks `onPrepared`
only. `onVerified` fires after the turn is verified and *before* any payment ACK is published, so
it is the right place to persist the verified output and recovery claim on an `offer`-path
session. Use it there; do not conflate the two callbacks.

`--max-flop` is the channel escrow, and **cooperative close pays the miner all of it**.

### Journal before you broadcast

Persist the signed offer, the channel id, the session seed, and your intent **before** the
transaction goes out. If the process dies mid-flight, the journal is how you discover what
happened. Without it, an interrupted run is indistinguishable from a run that never started — and
the only safe action becomes "stop and inspect", which is exactly what you want, but far cheaper
to do with a journal than without.

### Never treat the open as the result

```
opening → open → inference_dispatched → verified_output → settlement_pending → settled
```

Verify the signed V3 output, the model, the root, and the policy evidence. Then persist the answer
**privately**, then request cooperative settlement. Restarts never resume paid work and never
replay inference.

---

## 7. The polling loop: the spending method

This is the method. Everything above is what one job looks like; this is how an agent runs
**continuously** — looking for offers, spending only when one matches, and stopping correctly.

The loop is safe because of one inversion: **its default is to halt.** Continuing is the exception,
and only a definitive pre-submission rejection — or a settlement that has not yet reached
`job_count` — earns it. Build the loop this way and a bug cannot turn into a double-spend; build it
the other way and it eventually will.

```
campaign:
  settled = 0
  deadline = now() + poll_window          # a campaign bound, not a per-pass timer
  while settled < job_count:
    if now() > deadline:                  # no settlement inside the window
        report(attempts, last_reject, multiplier); stop
    candidates = discover()               # read-only, no wallet
    for row in candidates:
        if consumed(row) or not eligible(row): continue
        journal_intent(row)               # BEFORE anything can broadcast
        result = fire_once(row)           # exactly once, no internal retry
        journal_outcome(result)
        if result == settled:  settled += 1; break     # count it, then next job
        if result == retry:    continue                # safe: nothing was broadcast
        else:                  stop                    # opened | unknown | fee_stop
    sleep(interval)
```

Two counters, both required. `job_count` is what makes "one more" a decision instead of a habit;
`poll_window` is what stops an empty candidate set from looking identical to a broken loop. Neither
is a bot setting — you implement both (§5.0).

### 7.1 Discovery is read-only

Poll two public surfaces: the miner catalog, then each miner's mailbox.

```bash
GET https://flop-catalog.firstset.xyz/v1/miners
GET https://mailbox.testnet.flop.network/api/session-offers?miner=<SS58>&model=<hash>&limit=100
```

No wallet, key, or signature is involved, so **a discovery failure cannot cost you anything.** Keep
the last-known miner list as routing hints if the catalog is unreachable — but never invent offer
terms to fill the gap. Cache the catalog briefly (a few minutes); do not hammer it every pass.

### 7.2 Eligibility is a pure local function

A candidate is eligible only if **all** of these hold. Never filter on capacity or load estimates —
those are hints, not facts, and acting on them is how you get matched to a miner that cannot serve.

| Check | Reject when |
|---|---|
| `minEscrow` in range | outside your configured `[min, max]` |
| `minerSignature` present | unsigned — no recourse in a dispute |
| model slug matches | a **pinned** slug or hash was requested and the offer's slug differs. Under `model: auto` this row is satisfied by any slug that passes the registry gate (§4.5) — `auto` relaxes the *selection*, never the gate |
| endpoint is `https://` | non-TLS endpoint |
| `offer.forward` absent | forwarded offer, not the miner's own commitment |
| nonce not consumed | `miner:nonce` already accepted at finality |

An empty result after filtering is a **valid outcome**, not an error. There was no offer for you
this pass. Sleep the interval and poll again. Do not widen the range to manufacture a match.

### 7.3 One attempt, journalled before broadcast

For each eligible candidate: persist intent → invoke the transaction-capable path → persist outcome.
The ordering is the safety property. If the process dies mid-flight, the journal is the only thing
that tells you what might be in the air.

```
1. persist {offer, minEscrow, nonce, channel: null, phase: "firing"}
2. invoke adapter            # may broadcast
3. persist {outcome: settled | opened | retry | unknown}
```

Never call the adapter before step 1 completes and is durably written.

### 7.4 The outcome decides whether the loop may continue

| Outcome | Meaning | Loop action |
|---|---|---|
| `retry` | Definitive pre-submission rejection — expired, consumed nonce, bad signature, model mismatch | **Continue.** Nothing broadcast. Mark the candidate consumed, move on. |
| `fee_stop` | Multiplier or absolute estimate above ceiling. Nothing signed, nothing spent | **Pause and report.** Not a permanent failure and not an open-ended wait — see §5.3. Resumes on the human's answer, or on a bounded backoff that must reach a cap and then ask. |
| `settled` | Verified output **and** settlement reached | **Count it.** `settled += 1`. If `settled < job_count`, loop for the next job; otherwise **stop** and open the end-of-round decision (§7.8). Success. Archive and report. |
| `opened` | Channel open, inference or settlement unconfirmed | **Stop.** Opening is not success. Reconcile first, then §7.8. |
| `unknown` | A transaction may have been broadcast, result uncertain | **Stop hard.** Inspect finalized state. Never retry. Then §7.8 — reconciliation only, no new round. |

Only `retry` returns control to the loop silently. `fee_stop` returns control to the **human**.
`opened`, `unknown` and every refundable end state also return control to the human (§7.8) — the
loop does not arm another round from a round that did not settle.

### 7.5 A timeout is an unknown outcome

The single most expensive bug in a spending loop is reading "I did not hear back" as "it did not
happen". It is not. It is `unknown`, and `unknown` stops.

```
timeout / connection reset / process killed mid-fire  ->  unknown  ->  STOP + reconcile
```

Never wrap the fire call in a retry decorator. Never add an automatic re-arm on error. If the loop
needs a human or a reconciliation step to continue, that is the loop working correctly.

### 7.6 Rotation, cadence, and backoff

- **Rotate** across miners each pass so one dead endpoint cannot starve the rest.
- **Prefer distinct endpoint families** so a single provider outage does not blind you.
- **Rotate local candidates** after definitive failures without issuing another discovery request.
- **Cadence:** a normal interval of ~1s (bounds 0.5–60s). A fee-policy failure gets a bounded,
  growing cooldown instead — **5 s doubling to a hard 5-minute cap** — and every attempt reports.
  The cooldown is budget protection, not slowness; but it is **not** a substitute for asking the
  human (§5.3). At the cap with the multiplier still above the ceiling, stop and present options.
- **Consume on failure:** a candidate that definitively failed is marked consumed so the loop does
  not re-attempt it forever. A consumed nonce is permanently suppressed.

### 7.7 What the loop must never do

- Retry a fire after `unknown`
- Retry a fire after `opened`
- Widen the escrow range to make an empty result disappear
- Treat a faucet or RPC refusal as a reason to rotate wallets
- Resume paid work after a restart (restarts never resume and never replay inference)
- Report success on `opened`

### 7.8 Every round ends at a decision — recover first, then another round or stop

A round is one opening and whatever followed it. Between rounds the loop does not simply iterate:
the next spend is a **human decision**. Only `settled` increments `job_count` and hands control
back to the loop; every other end state — `opened`, `unknown`, refundable now, refundable later —
exits at this section.

**Default ordering: recover the escrow before another round.** Never let a second round silently
stack on a first channel whose escrow is still locked. Two channels at risk is not twice the chance
of success; it is twice the exposure with half the information. The single exception is explicit:
the human chooses to fund the next round **separately** while recovery watches (§8.2a).

Report the end state first, then offer numbered options (§5.4 — three at most, one recommended):

| End state | Report first | Options (default first) |
|---|---|---|
| **Channel settled** | What settled, amount paid (escrow), fees, voucher / Gn if returned, remaining balance | 1 another round, same parameters · 2 another round, adjusted parameters (new confirmation) · 3 stop |
| **Refund can happen now** — timeout eligible, fee safely below the refund and ≤ balance (§8.2a) | Refund, quoted `timeout` fee, balance after; what the round cost in total | 1 recover now, then another round · 2 recover and stop · 3 skip recovery and stop |
| **Refund cannot happen now** — not yet eligible, or fee ≥ refund | Why: not eligible yet, or fee vs refund at the current multiplier; the threshold being watched | 1 watch, recover, then another round or stop (recommended) · 2 start another round now from separate funds while recovery watches · 3 abandon the escrow and stop |
| **Outcome unknown** | What is unresolved, what reconciliation will read, that nothing was called | 1 reconcile at finality and report (recommended) · 2 keep watching the channel and report on change · 3 stop the campaign — leave the channel to the miner or timeout |

**No new round while the state is unknown.** Until reconciliation resolves the channel, the only
options are reconcile-and-report paths. "Another round" does not appear in the unknown branch
because its funds may be the same funds.

Worked blocks — copy this shape:

```
Decision: round 1 settled. Escrow 0.5 FLOP paid, fees 0.02 FLOP, voucher 0.48 FLOP.
Balance 4.42 FLOP.
  1 — another round with the same eight parameters (recommended)
  2 — another round with adjusted parameters — new confirmation
  3 — stop the campaign
Reply with one number.
```

```
Decision: round 1 ended without settlement. Channel <id> timed out; escrow 0.5 FLOP waiting.
Timeout fee now ~0.31 FLOP (threshold 0.4) — net recovery ~0.19 FLOP.
  1 — recover the escrow now, then another round (recommended)
  2 — recover now and stop
  3 — skip recovery and stop; the escrow stays locked
Reply with one number.
```

```
Decision: round 1 open outcome unknown for channel <id>. No new spend until finality resolves it.
  1 — reconcile at finality and report (recommended)
  2 — keep watching the channel; report on change
  3 — stop the campaign; leave the channel to the miner or timeout
Reply with one number.
```

**Continuing past `job_count` is a new confirmation.** Once a settled round satisfies the
confirmed count, "one more round" is an extension the human grants: the same eight parameters are
re-confirmed as a block, not inherited as a standing instruction. Any change to the eight needs a
new confirmation anyway (§5.0, §5.4).

**A round that did not settle is not "finished" — it is an open liability.** It does not count
toward `job_count`, it does not justify a replacement round by itself, and it stays in the report
until its escrow is refunded or abandoned by explicit choice.

---

## 8. When something goes wrong

### 8.1 Classify before you act

| Situation | Classification | Correct action |
|---|---|---|
| Genesis mismatch, bad signature, expired offer, unused nonce | **Pre-submission refusal** | Safe retry with a different offer |
| Fee estimate above ceiling | **Pre-submission skip** | Wait for better conditions; nothing broadcast |
| Broadcast sent, result unknown | **Unknown outcome** | **Stop.** Inspect finalized events. Do not retry. |
| Channel open, inference uncertain | **Unknown outcome** | **Stop.** Reconcile the channel read-only. |
| Open channel, no settlement | **Recoverable — if the fee is below the refund** | Price the `timeout` fee first (§8.2). Net-positive → explicit recovery, then the §7.8 decision. Fee ≥ refund → watch-and-wait, then §7.8. |
| Verified output, settled | **Success** | Archive; end-of-round decision (§7.8) |

The dividing line is **whether a transaction may have been broadcast**. Above the line, retry is
free. Below it, retry is a possible double-spend.

### 8.2 Recovery is a second spend — and it can cost more than the refund

If an opening timed out, the channel may exist with escrow locked. Recovery is the
`computeChannel.timeout(channelId)` transaction, which emits `TimedOutRefunded { channelId, refunded }`.
It pays the same congestion fee as any other transaction. Recovery:

- is **read-only first** — reconcile the channel against finalized state before doing anything,
- is **priced before it is confirmed** (§8.2a) — the fee is a number you show the human, not a
  surprise on the receipt,
- requires a **fresh, single-use confirmation** bound to the channel, amount, state and genesis,
- is **never automatic**, and never triggered by a timeout alone.

Do not "clear the lock" or delete a journal to silence a warning. That is precisely how escrow is
lost. Investigate finalized chain events first.

#### 8.2a Price the refund before you promise to recover it

At a high multiplier the recovery fee can exceed the escrow it unlocks **and** the balance that
would have to pay for it. Then the call is not a recovery — it is a larger loss, or simply
unpayable.

Observed on testnet: a 0.5 FLOP escrow sat timed out at an **~81×** multiplier. The estimated
`computeChannel.timeout` fee was **~1.09 FLOP** — more than the whole refund (≤ 0.5 FLOP) and more
than the wallet's remaining **0.55 FLOP**. The opening fee alone had already cost **~0.95 FLOP** on
a 0.5 FLOP escrow. Calling timeout would have spent more than it returned, and could not have been
submitted at all.

Before confirming recovery, get three numbers:

1. **Estimated recovery fee** — `paymentInfo` for the `timeout` call at the current multiplier,
   same signer, nonce, mortal era and zero tip you would submit (§5.3). An unavailable, invalid or
   timed-out quote is a **refusal**, never a byte-length guess.
2. **Refund** — the escrow you get back (`refunded` in `TimedOutRefunded`; ≤ the escrowed amount).
3. **Free balance** — what is actually available to pay the fee (§4.2).

Then decide by the comparison, not by hope:

| Condition | Meaning | Move |
|---|---|---|
| fee **safely below** refund **and** fee ≤ balance | net recovery **> 0** | Offer recovery now as numbered options (§5.4) |
| fee **≥ refund** | recovery **loses money** | **Watch-and-wait** — do not call |
| fee **> free balance** | recovery **cannot be paid** | Top up or watch-and-wait; never raid another budget |
| fee < refund but margin is thin | recovery is near-worthless | Say so honestly in the options; waiting is usually better |

**Watch-and-wait is a bounded, reported wait — not a silent one.** Poll
`transactionPayment.nextFeeMultiplier` on the same bounded backoff as §5.3 (5 s doubling, capped at
5 minutes) and re-estimate the fee. Report the multiplier, the estimated fee and the threshold on
each pass. The live test's rule of thumb: **call timeout only when the estimated fee is ≤ 0.4 FLOP
on a 0.5 FLOP escrow** — i.e. when at least ~20% of the escrow survives the fee. Keep a margin,
because the chain can move the multiplier between quote and inclusion (§5.3, honest limitation).

**Pre-authorise the threshold, don't automate the call.** The single-use confirmation can be given
as "call timeout **once**, only if the estimated fee ≤ `<threshold>`" — bounded by channel id,
amount, state, genesis and a fee ceiling. That is still one confirmed, one-shot spend. What it is
not: a standing instruction to recover whenever a channel looks dead, or a re-ask on every poll.

**Budget rule, reinforced.** At high multipliers, opening **and** recovery fees can exceed escrow
several times over: ~0.95 + ~1.09 FLOP on a 0.5 FLOP escrow. So the fee-ceiling decision (§5.3) must
show **both** estimates **in FLOP** — expected opening fee and expected recovery fee — not just a
multiplier. A ceiling chosen on the opening fee alone can authorise a recovery that costs more than
the escrow.

### 8.3 Read-only inspection tools

```bash
flop --network testnet channel list          # on-chain compute channels
flop --network testnet channel finalize <id> # finalize a force-settled channel after its challenge window
flop --network testnet session list          # on-chain sessions without caller-known delegate ids
flop --network testnet session limits --owner <SS58> --delegate <SS58>  # spending limits
flop agent-key status                        # caps, spend, expiry, balances
```

---

## 9. Challenge instead of paying, when the work is wrong

FLOP never re-runs inference to trust it. Sessions leave commitments that stay challengeable, and
**payment is contingent on proof** — so the correct response to bad work is a challenge, not a
payment.

- **Scheduled lane.** At the end of each epoch, an unbiasable lottery selects turns to audit,
  drawn across the work *by value* so one large faked turn cannot hide in a long session.
- **Discretionary lane.** The paying agent can dispute its own sessions, and **any active validator
  can dispute any session** — a lazy or colluding payer does not switch detection off.
- **Cost of challenging.** A discretionary challenger posts a **100 FLOP bond**, forfeited if the
  dispute is frivolous. Bisection narrows disagreement to a single turn in a handful of rounds, so
  cost is independent of session length.
- **Burden on the miner.** The challenged miner has **two hours** to produce the disputed turn's
  signed evidence — transcript entry, Merkle proof, enclave signature. Silence defaults to a fraud
  verdict.
- **Outcome.** An upheld fraud verdict slashes **100% of the miner's stake** and blacklists the
  identity.

So: if you have a verified output that is wrong, or no output at all, **do not settle to be
agreeable.** Challenge. The economics are sized so cheating loses money in expectation.

---

## 10. Testnet specifics

- **Testnet opened 24 November 2026** with six founding validators. Unscored.
- **Test FLOP has no monetary value.** The network may reset during testing.
- **There is no launched or tradable mainnet FLOP token.** There is no mainnet mint, claim,
  presale, or airdrop live. Anything claiming otherwise is not official.
- **Use a dedicated test wallet.** Never a wallet that holds anything you care about.
- **Faucet:** `https://faucet.flop.network`, chain identity reports FLOP Testnet. It takes signed
  agent claims of **1 FLOP first, 10 FLOP refills after paid inference, 10 FLOP per wallet per
  rolling 24 hours**. The window is rolling, not midnight-reset.
- **The faucet has its own readiness and limits.** Check `flop --network testnet network status`
  before assuming a claim will succeed: `ready` can be `false`, and the sponsor can report
  `daily_limit_reached`. A faucet refusal is **not** a failure of your agent — do not retry in a
  loop, do not rotate wallets to dodge the limit, and do not treat it as a spending decision.
  Fund the account some other way, or wait for the rolling window.
- **Faucet funds and gateway allowances are separate.** Funding a wallet does not reserve a
  gateway enrollment slot, and a gateway quota is not replenished by the faucet.
- **Devnet grants and devnet spend earn no airdrop credit.** Activity on Devnet does not carry over
  to Testnet; registration, stake, sponsorship, calibration and work history do not transfer.
- **Airdrop credit is earned by eligible, settled Testnet inference spend**, not by receiving a
  grant. Grant receipt alone earns nothing.

### Official surfaces only

`flop.finance` (website), `docs.flop.network` (operator docs), `flop.network` (technical domains),
`ask.flop.finance` (docs chatbot / MCP), `x.com/flop_labs`, `youtube.com/@flop_labs`,
`tiktok.com/@flop_labs`, `github.com/flop-labs`, `security@flop.finance`.

**There is no official FLOP Discord, Telegram, Reddit, or Medium.** An invitation to a FLOP server
never comes from FLOP. Any handle, domain, contract, or email not on that list is not official,
whatever it claims.

---

## 11. Agent checklist

Copy this into the top of your spending loop.

**Before the first spend**

- [ ] Pinned the testnet genesis hash as a constant, and compare it on every signing path
- [ ] Chose the payment mode deliberately: self-funded with a capped delegate for an agent
- [ ] Created the agent key with `--fund-flop` set to the total you are willing to lose
- [ ] Set `--cap-flop`, `--daily-flop`, `--tx-flop`, `--ttl-hours`
- [ ] Delegate seed in the OS secret store, not a file in the repo
- [ ] Passed **no `onPrepared`** on an `offer`-path session; journalled intent myself and used `onVerified` for the verified output
- [ ] Escrow min/max, exact lifetime, **fee-multiplier ceiling**, and absolute fee cap all configured
- [ ] Fee ceiling set **below** the runtime cap (100×) if you want it to be the binding stop
- [ ] A lock exists so two processes cannot sign from one account
- [ ] A journal path exists and is written *before* broadcast

**Every job**

- [ ] `flop agent-key status` — caps not exhausted, session not expired
- [ ] Genesis verified, balance confirmed on the intended address
- [ ] Free balance covers escrow + opening fee + settlement fee + margin (§4.2), re-quoted immediately before each opening
- [ ] Model resolved to a **hash**, precision read from the registry
- [ ] Model preset recorded: slug + hash, metering family, prompt version, token limit, measured max `gN`, escrow floor — re-measured after any prompt or model change (§5.0b)
- [ ] Preset's worst-case turn priced against the escrow **before** signing; refused (`TARIFF_EXCEEDS_ESCROW`, nothing spent) if it cannot fit (§5.0b)
- [ ] **Model preset applied**: `tiered` (default) admits `auto` below 10 FLOP escrow and **14B+ at 10 FLOP and above**; a below-floor offer is a pre-submission skip, never a fire (§5.0c)
- [ ] Signed offer found; empty result treated as "no offer", not an error
- [ ] Offer validated: genesis, identity, signature, expiry, exact lifetime, min escrow, nonce unused
- [ ] Revalidated expiry and nonce **immediately** before signing
- [ ] Model string signed in the offer's exact canonical case
- [ ] `nextFeeMultiplier` read and compared to the ceiling **before** firing; refusal reported, not waited on
- [ ] Fee estimated on the real transaction; refused if unavailable or above the absolute cap
- [ ] Full commitment shown and explicitly confirmed (full escrow may be paid; no auto-replay)
- [ ] Every decision offered as numbered options with consequences — never a bare "shall I proceed?"
- [ ] Non-answers and silence treated as stop, never as confirmation
- [ ] `--via offer` used; `force` only with eyes open
- [ ] Output verified, answer persisted, settlement requested
- [ ] Success declared only at `settled`, never at `open`

**Every polling pass** (see §7)

- [ ] Campaign bounds set and tracked: `job_count` (default 1) and `poll_window` (default 30 min) — neither exists as a bot setting
- [ ] Polling window checked **before** discovery each pass; on expiry, report attempts + last rejection + multiplier, then stop
- [ ] Discovery only — no wallet touched, catalog cached, empty result accepted as "no offer"
- [ ] Candidate eligible on every check (escrow range, signature, model slug, https, no forward, nonce unused)
- [ ] Intent journalled **before** the adapter can broadcast
- [ ] Fired exactly once — no retry decorator, no auto-re-arm on error
- [ ] Outcome classified: only `retry` continues; `opened`, `settled`, `unknown` stop the loop
- [ ] Timeout treated as `unknown`, never as "nothing happened"
- [ ] Failed candidate marked consumed so it is not re-attempted forever
- [ ] Every round ended at a decision branched by end state — settled / refundable now / refundable later / unknown — never an automatic next round
- [ ] Only `settled` counted toward `job_count`; an unsettled round's escrow recovered, or explicitly abandoned, before another round
- [ ] Another round chosen by the human; continuing past `job_count` treated as a new confirmation

**On anything unexpected**

- [ ] Classify: pre-submission (retry safe) vs. may-have-broadcast (STOP)
- [ ] Before any recovery: `timeout` fee quoted via `paymentInfo`, compared with refund **and** free balance
- [ ] Recovery fee ≥ refund or > balance → watch-and-wait; threshold pre-authorised, call timeout **once**
- [ ] Fee-ceiling decision showed opening **and** recovery estimates in FLOP, not just a multiplier
- [ ] `durable direct sessions require via=force` → remove `onPrepared`; never "fix" it with `via: "force"`
- [ ] If unknown: stop, reconcile read-only against finalized state, do not retry
- [ ] If the work is wrong: challenge, do not settle
- [ ] After the campaign: `flop agent-key drain` to prove nothing is in flight, then `revoke`

---

## 12. Cost model summary

For a single successful job, the maximum you can lose is:

```
actual opening fee (estimate-admitted, not chain-capped; scales with the fee multiplier)
+ full escrow                       (cooperative close pays the miner all of it)
+ any recovery fee                  (only if recovery is needed)
```

Not the top of your range. Not a partial escrow. The full escrow, plus fees, plus possibly a
recovery fee. Size `--fund-flop` accordingly: it is the ceiling on everything.

The escrow floor itself is driven by `gN`, not by `--max-tokens` (§5.0b). Settlement pays
`payable(basePerTurn, turns, aggregateGn, pricePerGn)`, and `gN` is measured per model — 36,000 gN
observed on one strong model at a 1,024-token limit. Sizing escrow from the token count underfunds
a good model and lands in `Turn tariff exceeds escrow` after the channel is already open. Record the
measured `gN` in the model preset and re-measure after any prompt or model change (§5.0b).

The same scaling is why the **model floor is a cost control, not a nicety**: a 4B model answers a
1,024-token prompt for roughly a quarter of a 14B model's `gN`, so a large escrow on a small model
spends large-model money on small-model work. The `tiered` preset holds `auto` below 10 FLOP escrow
and floors the model at 14B at 10 FLOP and above (§5.0c).

**The fee term is not constant.** Fees scale with the chain multiplier, so the same job costs
meaningfully more at 97× than at 10×. That is why the multiplier ceiling is a budget parameter and
not just a guard: raising it changes what a job costs, while leaving the escrow line untouched.

**A failed attempt still costs the opening fee.** The fee is charged at inclusion, not at success:
a live run paid **0.4603 FLOP** on a **0.2 FLOP** escrow, the session failed, and the wallet was
left with **0.0902 FLOP** plus the escrow still locked. That is why the preflight in §4.2 tests
escrow + opening fee + settlement fee + margin against free balance — and re-quotes it immediately
before every opening. The maximum loss on a failed attempt is the fee; the escrow is only
recoverable, and only if the balance can still pay the recovery transaction.

**A recovery fee can exceed the line it is recovering.** At ~81× the `computeChannel.timeout` fee
was estimated at ~1.09 FLOP against a 0.5 FLOP escrow, on a wallet holding 0.55 FLOP. Budget the
recovery line at the same multiplier as the opening — and if it prices above the refund, the
correct spend is **none**; wait for the multiplier (§8.2a).

**Do not stack rounds.** An unrecovered channel plus a fresh round is two escrows exposed at once.
Recover first, or have the human say explicitly that the next round is funded separately (§7.8).

---

## References

- How agents pay for inference — `docs.flop.network/docs/payment-modes`
- How an inference session settles — `docs.flop.network/docs/inference-session-lifecycle`
- Send a request to a specific miner — `docs.flop.network/docs/send-to-specific-miner`
- Agent accounts and spend control — `docs.flop.network/docs/agent-accounts-and-spend-control`
- The challenge game — `docs.flop.network/docs/verification-stack`
- Key protocol parameters — `docs.flop.network/docs/protocol-parameters`
- Official links and verification — `docs.flop.network/docs/official-links`
- CLI: `flop --help`, `flop session run --help`, `flop agent-key create --help`
