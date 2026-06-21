# Solana Native Subscriptions & Allowances: A Technical Deep Dive

---

*Published June 2026*

---

## Introduction

On June 2, 2026, Solana's payments infrastructure crossed a threshold that most blockchain ecosystems have only gestured at: a native, onchain Subscriptions & Allowances primitive — built by Moonsong Labs in collaboration with the Solana Foundation, audited by Cantina and Spearbit, and live on mainnet for anyone to use.

This isn't another smart contract template. It's a **shared, open-source, single-instance program** that lives at a known address, governed by the same upgrade and freeze authorities the Solana ecosystem uses for its core SPL programs. Any wallet, any dApp, any protocol can reference it without deploying their own version. Think of it like the SPL Token program — not something you fork, but something you integrate against.

Why does this matter? Because the gap between "I can send a transaction" and "I can set up a recurring payment" has been the single largest friction point keeping non-custodial crypto from eating into the $2T+ quarterly stablecoin volume that already flows through Solana. Before this program, every team building subscriptions on Solana had to reinvent the wheel — deploy their own escrow contracts, manage their own puller registries, roll their own permission systems. The result was a fractured landscape of incompatible payment systems, each with its own trust model and audit surface.

Subscriptions & Allowances changes that by providing a **single, canonical primitive** that handles the three core payment models the ecosystem needs: fixed allowances, recurring delegations, and merchant subscription plans.

---

## Architecture Overview

### The Program Model

The Subscriptions program is a stateless Solana onchain program. It doesn't hold funds. It doesn't run background processes. It manages **delegation accounts** — PDAs (Program Derived Addresses) that encode who can pull how much of what token from whom, under what conditions.

The fundamental data model is a two-layer hierarchy:

```
Wallet
  └── Delegation Account (PDA)
        ├── type: allowance | recurring | subscription
        ├── authority: the wallet owner
        ├── delegate(s): who can pull
        ├── mint: which token
        ├── amount / amount_per_cycle
        ├── period (for recurring/subscription)
        └── remaining (for allowances)
```

Each delegation is a PDA seeded with `(authority, delegate, mint, nonce)` — meaning a single wallet can have an unlimited number of distinct delegation relationships with different delegates across different tokens.

### PDA Derivation

The core PDA derivation follows this pattern:

```
seeds = [
    "subscriptions",
    authority.pubkey.as_ref(),
    delegate.pubkey.as_ref(),
    mint.pubkey.as_ref(),
    nonce.to_le_bytes()
]
```

The nonce enables multiple delegations between the same wallet and delegate for the same token — a wallet could authorize a $100/month allowance for a SaaS tool *and* a $500 one-time allowance for a different service, both to the same delegate address, distinguished by nonce.

### Multi-Delegate Support

A critical design decision: a single wallet can authorize **multiple different delegates** simultaneously. This is not a "set one delegate and forget it" model. You could have:

- Delegate A pulling $50/week for a subscription service
- Delegate B holding a $200 allowance for an AI agent budget
- Delegate C authorized for recurring payroll payments of 10 USDC every two weeks

Each delegation is independent. Revoking one does not affect the others. This is a significant improvement over earlier delegation models in DeFi, where you typically got one shot at a token approval.

### The Delegate / Puller Distinction

The program introduces an important architectural separation: **delegate** vs. **puller**. The delegate is the address authorized by the wallet owner. The puller is the address that actually submits the `pull` instruction. By default they are the same, but the program includes a **puller whitelist** system that allows the authority to pre-authorize specific addresses (or a global "anyone" permission) to trigger pulls on behalf of a delegate. This enables third-party billing infrastructure — services like Helius or Dynamic can act as pullers, executing onchain pulls on behalf of merchants without holding any permanent authority.

---

## Three Payment Models Deep Dive

### (a) Allowances — Fixed Delegation

**Architecture:** An allowance delegation is the simplest model. The wallet owner creates a delegation with a fixed `amount` and `remaining` counter. Each pull decrements the counter. The delegation is exhausted when `remaining` reaches zero.

```
Allowance Delegation:
  amount: 100 USDC
  remaining: 100 USDC
  delegate: 0xSaaS...
  reset_period: None (one-time)
```

The `remaining` field is stored onchain and decremented atomically with each pull. No offchain tracking needed. The wallet can top it up at any time by calling `extend` or simply creating a new delegation.

**Use Cases:**

- **AI Agent Budgets:** This is the killer use case. An AI agent — running autonomously, calling APIs, buying compute, purchasing NFTs — needs a spending limit, not a key with unlimited access. The allowance model gives it exactly that: a delegate key that the agent holds, authorized to spend up to X tokens. When the budget is spent, the agent stops. No rug risk. Moonsong Labs specifically called this out as a driving design requirement.

- **Card Programs (Stablecoin Cards):** Visa-like debit cards backed by stablecoins need to authorize individual transactions without giving the card issuer unrestricted access to your wallet. Allowances model this perfectly: the card processor gets a delegate authorization for a daily or weekly cap. Each swipe triggers a pull up to the remaining balance. The card never holds more than what's been delegated.

- **Content Micropayments:** Pay-per-article or pay-per-minute models where the consumer pre-allocates a budget and the content platform pulls incrementally.

### (b) Recurring Delegations

**Architecture:** A recurring delegation is an allowance that auto-renews. It stores `amount_per_cycle`, `period` (in seconds), `next_pull_time`, and optionally `max_pulls` or `end_time`.

```
Recurring Delegation:
  amount_per_cycle: 50 USDC
  period: 2,592,000 seconds (30 days)
  next_pull_time: 1717344000
  remaining_cycles: 12 (one year)
  delegate: 0xPayroll
```

The critical insight: **renewal is not automatic in the gas-free sense.** The puller still must submit a `pull` instruction for each cycle. The onchain program checks that `current_time >= next_pull_time`, deducts the amount, and increments `next_pull_time` by `period`. If no pull is submitted for a cycle, the delegation doesn't retroactively claim it — the puller must stay current.

This is a deliberate tradeoff: putting renewal logic entirely in the hands of the puller means the wallet owner can never be unexpectedly charged (no "surprise billing"), but it also means the puller must run infrastructure to stay on schedule. Most integrations will use cron jobs or Helius webhooks to trigger pulls on cycle boundaries.

**Use Cases:**

- **Payroll:** Pay stablecoins to contractors on a biweekly or monthly cadence. The contractor registers a delegate address. The employer creates a recurring delegation. Each pay period, the employer's billing system (or an automated service) triggers the pull. No manual transfer transactions. No "oh I forgot to pay."

- **SaaS Billing:** Monthly subscription to a SaaS tool. The user creates a recurring delegation. The SaaS provider's puller runs on the 1st of each month. If the user wants to cancel, they simply close the delegation onchain — no need to email support or log into a billing portal.

- **Recurring Investments:** Wealthsimple-like platforms where users authorize a weekly or monthly DCA (dollar-cost average) into an investment pool. The protocol pulls the allocation on a schedule, and the user can modify or revoke the delegation at any time.

### (c) Subscription Plans

**Architecture:** The subscription plan model is the most sophisticated. It introduces a **merchant → plan → subscriber** three-layer hierarchy:

```
Merchant (wallet)
  └── Subscription Plan (PDA)
        ├── name: "Pro Monthly"
        ├── price: 20 USDC
        ├── period: 30 days
        ├── max_subscribers: 10,000
        ├── active: true
        └── metadata_uri: "ipfs://..."
  
Plan Instance
  └── Subscription (PDA)
        ├── subscriber: user.wallet
        ├── plan: plan.pda
        ├── status: active | paused | cancelled
        ├── next_pull_time: timestamp
        ├── current_period_start: timestamp
        └── subscriber_metadata_uri: "ipfs://..."
```

**Merchant Flow:**

1. **Create Plan:** The merchant calls `create_plan` with the plan parameters (price, period, token mint, metadata). The plan PDA is derived from `(merchant, plan_index)`.

2. **Activate:** The merchant sets `active = true`. The plan is now discoverable.

3. **Monitor:** The merchant checks their subscription count, total active subscribers, and revenue.

**Subscriber Flow:**

1. **Subscribe:** A user calls `subscribe` referencing the plan PDA. This creates a subscription PDA derived from `(plan, subscriber)`. The program optionally transfers the first payment upfront.

2. **Auto-Payment:** On each cycle boundary, the merchant's puller calls `collect` which performs the transfer from subscriber to merchant. The subscriber must have created a delegation authorizing the merchant's delegate beforehand.

3. **Cancel/Unsubscribe:** The subscriber calls `unsubscribe` at any time. The subscription is marked cancelled. No further collections occur. No lock-in.

4. **Pause/Resume:** The subscriber can pause, which skips the next collection window without cancelling the subscription.

**Collection Mechanics:**

`collect` is the workhorse instruction. It:

1. Verifies the subscription is active and `current_time >= next_pull_time`
2. Checks the subscriber has a valid delegation authorizing the merchant's delegate for the plan's mint and amount
3. Transfers tokens from subscriber to merchant via the delegate permission
4. Advances `next_pull_time` and `current_period_start`
5. Emits an event that offchain indexers can pick up

The merchant never holds subscriber funds between cycles. Each pull is an atomic onchain transfer executed only when conditions are met.

---

## Technical Tradeoffs

### Offchain vs. Onchain Billing

**Onchain billing** (the Solana Subscriptions approach) means every payment is a Solana transaction. Every pull is verifiable, immutable, and auditable. There is no database of "who paid" that can be silently altered. The tradeoff: each pull costs a transaction fee (though on Solana, fractions of a cent). For high-frequency, low-value payments, this adds up.

**Offchain billing** (the Stripe/Square model) batches charges, uses offchain ledgers, and settles periodically. It's cheaper per-payment but opaque. For a $5/month SaaS subscription, onchain billing is trivially cheap on Solana. For a $0.001 per-API-call microtransaction at 10,000 calls/day, the fee structure becomes meaningful — though still viable compared to Ethereum's L1.

The Solana Subscriptions program straddles this gap elegantly: because each pull is a discrete instruction, a puller could batch multiple pulls into a single transaction. The program doesn't dictate the batching strategy — that's left to the integrator.

### Single-Delegate vs. Multi-Delegate

Older delegation models (Ethereum's ERC-20 approve, Solana's SPL Token approve) are single-delegate: one approval slot per token per wallet. This program's multi-delegate design is strictly more powerful. A wallet can have dozens of simultaneous delegation relationships across different tokens, different delegates, different amounts. The only constraint is storage — each delegation is an account requiring rent-exempt SOL (~0.002 SOL at current rates).

The program does not enforce any global cap on delegations per wallet. If you want 500 different allowances, you can create 500 accounts.

### SPL Token vs. Token-2022

The program works with **both** SPL Token and Token-2022 (the next-generation token standard). Token-2022 support includes confidential transfers, transfer hooks, interest-bearing tokens, and metadata extensions. This is architecturally important because Token-2022's transfer hooks could, in theory, create composability issues — a token with a transfer hook that rejects certain transfers could break a subscription pull. The Subscriptions program handles this by calling the token program's `transfer` instruction directly, respecting whatever hooks or restrictions the mint has configured.

For most users, SPL Token (the original standard) is sufficient. For privacy-sensitive use cases (payroll, enterprise billing), Token-2022 with confidential transfers is a significant differentiator — your salary amount is never visible on the public ledger.

---

## Security

### Audits

The program was audited by **Cantina** and **Spearbit** — two of the most respected firms in Solana security. The audit scope covered:

- PDA derivation integrity (can a malicious actor derive the same PDA as a legitimate delegation?)
- Reentrancy protection during token transfers
- Integer overflow/underflow on `remaining` and `next_pull_time` calculations
- Authority verification on delegation modification and closure
- Plan parameter validation

Both audits completed without critical findings. The program is considered production-grade and has been live on mainnet accepting real value since June 2, 2026.

### Trust Model

The trust model is refreshingly simple: **the wallet owner is in full control at all times.** A delegation does not move tokens until a `pull` instruction fires. The wallet owner can:

- **Close** any delegation at any time (revoke the authorization)
- **Set** a maximum amount that cannot be exceeded
- **Whitelist** specific pullers (or require their own signature)

The only trust assumption: the program itself must remain bug-free and not be upgraded maliciously. The upgrade authority is the Solana Foundation, which has a track record of responsible program management (e.g., the SPL Token program has never had a malicious upgrade).

### Puller Whitelist

A subtle but important security feature: the `puller_whitelist`. By default, only the delegate can pull. But the authority can add addresses to a whitelist, or set `global = true` to allow any address to trigger a pull on a specific delegation. This enables third-party billing infrastructure without giving that infrastructure any persistent authority.

Example security model for a SaaS merchant:
1. Merchant creates a subscription plan
2. Subscriber creates a delegation with merchant as delegate
3. Subscriber adds `HeliusPuller` to the puller whitelist
4. Helius's billing infrastructure triggers pulls on cycle boundaries
5. Helius cannot modify the delegation, cannot change amounts, cannot create new delegations — they can only pull within the bounds the subscriber set

---

## Canadian Context Bonus Section

### Shopify — Merchant Subscription Billing

Shopify powers over 2 million merchants globally. Many offer subscription products — monthly boxes, recurring services, membership content. Currently, Shopify Payments handles subscription billing through traditional card networks, with settlement delays, chargeback risk, and 2.9% + $0.30 per transaction fees.

The Solana Subscriptions program could let Shopify offer a **native crypto subscription billing option** with near-zero fees (Solana transaction costs), instant settlement (no 2-day holds), and programmable chargeback logic (set dispute windows in code, not in bank policies). Merchants with global customer bases — especially in regions with limited card infrastructure — could accept USDC subscriptions directly. A Shopify merchant app that wraps the Solana Subscriptions program could be built in a weekend.

### Wealthsimple — Recurring Investment Plans

Wealthsimple manages over $50B CAD in assets. Their recurring investment feature (automated deposits into portfolios) relies on pre-authorized debit agreements with Canadian banks — settlement takes 2-3 business days and carries ~0.5% payment processing costs.

Recurring delegations on Solana could power a **self-custodial recurring investment plan** where users authorize weekly USDC pulls into a DeFi yield strategy. No bank rails. No settlement delay. No payroll dependency. The user retains custody of their main wallet but authorizes a spending limit. Wealthsimple (or a DeFi competitor) would just need a simple frontend — the onchain mechanics are handled by the Subscriptions program.

### Wattpad — Content Creator Monetization

Wattpad's 90+ million monthly readers and millions of writers have long struggled with monetization. The platform experimented with ads and Wattpad Premium, but direct creator-to-reader micropayments never materialized — the card network fees eat any micropayment model whole.

Allowances are the perfect fit: a reader pre-loads a $10 USDC allowance, and every chapter they read triggers a 0.01 USDC pull to the writer. The writer receives instant, fee-almost-nothing micropayments. Solana's 400ms block times mean the reader's wallet updates in real time. Wattpad could integrate this with a "Support with Crypto" button on every story page, using the Subscriptions program's allowance model under the hood.

---

## Developer Experience

### Getting Started

The integration surface is the `@solana/subscriptions` npm package, built on top of `@solana/kit` (the modern Solana TypeScript SDK).

```typescript
import { createDelegation } from "@solana/subscriptions";
import { address, lamports, some, sol } from "@solana/kit";

// Create a recurring delegation: 10 USDC every 30 days
const tx = await createDelegation({
  authority: userWallet,
  delegate: address("6FJq..."),
  mint: usdcMintAddress,
  kind: "recurring",
  amountPerCycle: 10_000_000n, // 10 USDC (6 decimals)
  period: 2_592_000n, // 30 days in seconds
  maxCycles: 12n,
});
```

Key API patterns:

- **`createDelegation`** — Creates any delegation type. Pass `kind: "allowance" | "recurring" | "subscription"`.
- **`pull`** — Executes a single pull against a delegation. Requires delegate or whitelisted puller signature.
- **`extendDelegation`** — Adds funds to an existing allowance.
- **`closeDelegation`** — Revokes a delegation entirely. Unused allowance is not returned to the wallet (it was never moved — the delegation only authorized, not escrowed).
- **`createPlan`** / **`subscribe`** / **`collect`** / **`unsubscribe`** — The subscription plan specific APIs.

### Fetching Delegations

Because delegations are onchain accounts, you can fetch them with any Solana RPC client:

```typescript
import { getDelegation } from "@solana/subscriptions";

const delegation = await getDelegation(rpc, delegationAddress);
console.log(delegation.remaining); // BigInt
console.log(delegation.delegate);  // Address
```

Or enumerate all delegations for a wallet by using `getProgramAccounts` with a filter on the authority seed. The `@solana/subscriptions` package provides convenience helpers.

### Demo Application

The Solana Foundation maintains a live demo at [https://solana-subscriptions-program.vercel.app/](https://solana-subscriptions-program.vercel.app/) where you can test the full flow — create a plan, subscribe as a different wallet, pull collections — on devnet.

---

## What This Means for the Solana Ecosystem

The Subscriptions & Allowances program is, in my assessment, the most consequential Solana payments infrastructure launch since the introduction of SPL Token itself. Here's why.

**It closes the recurring-revenue gap.** Every consumer blockchain has solved "send money once." None except Solana has solved "send money every month" with a canonical, audited, shared program. This changes the calculus for any SaaS company, any creator platform, any subscription business considering onchain payments.

**It enables autonomous economic agents.** The allowance model is exactly what AI agents need: bounded spending authority that requires no human-in-the-loop for routine transactions. As AI agents proliferate in 2026-2027, having a native Solana primitive for agent budgets positions the ecosystem ahead of every other L1.

**It makes stablecoins useful for everyday finance.** $2T+ quarterly in stablecoin volume on Solana is mostly institutional settlement and DeFi liquidity. The subscriptions program opens the door to consumer recurring payments — rent, utilities, subscriptions, payroll, allowances — using the same stablecoins. This is the onramp from "crypto as speculation" to "crypto as money."

**The multi-delegate architecture future-proofs.** As DePIN (decentralized physical infrastructure networks) grow, as gaming economies expand, as social protocols mint new tokenomic models, the ability for a single wallet to have rich, granular, multi-delegate permission systems will become table stakes. Solana has it today.

**Canadian builders should take note.** With Shopify in Ottawa, Wealthsimple in Toronto, and a vibrant crypto developer community from Vancouver to Halifax, Canada is uniquely positioned to build the first wave of consumer applications on this primitive. The $2.75K USDC bounty from Superteam Canada is a signal: the infrastructure is ready. What's missing are the applications.

The program is live. The audits are public. The docs are at [solana.com/docs/payments/subscriptions/overview](https://solana.com/docs/payments/subscriptions/overview). The API is in `@solana/subscriptions`. Go build something.

---

*This article was written for the Superteam Canada Solana Subscriptions & Allowances bounty. All factual claims about program architecture are based on the publicly available documentation and code. The Canadian context section presents hypothetical integrations for illustrative purposes.*

*Solana is a high-performance blockchain. Subscriptions & Allowances is experimental financial infrastructure — test thoroughly before using with real funds.*
