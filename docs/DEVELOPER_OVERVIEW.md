# OptiMode — Developer Overview

**Your participation. Your choice.**  
Future by Fie · Community Credits concept

## 1. The opportunity

OptiMode explores an optional Community Credits layer for social platforms. A participating user can switch the feature ON or OFF. Under the current proposal, credits attributed to eligible community activity are divided **70% to the participating user and 30% to the platform**.

The idea is to test whether ordinary community participation can be recognised through a transparent, opt-in reward model. This is a product hypothesis, not a validated market advantage or proven business model.

## 2. What exists today

The repository contains a small, runnable browser demonstration. It illustrates the opt-in setting and the proposed allocation using fictional values.

- Participation is OFF by default.
- A slider simulates eligible community actions.
- The demo uses 10 fictional credits per simulated action.
- The calculation allocates 70% to the user and the remainder to the platform.
- Opting out produces zero credits.
- The UI labels the experience as a concept prototype and states that no real earnings are generated.

**Live demo:** https://future-by-fie.github.io/OptiMode/

## 3. Technical implementation

The current implementation is deliberately lightweight:

| Area | Implementation |
|---|---|
| Runtime | Browser-based JavaScript ES modules |
| Build / dev server | Vite 6 |
| Calculation model | `src/credits.mjs` |
| UI rendering | `src/main.mjs` |
| Styling / page | `src/style.css`, `index.html` |
| Tests | Node.js built-in test runner |
| CI | GitHub Actions: install, test and build |

The calculation module exports `splitCredits` and `awardDemoCredits`. It validates non-negative safe integers and uses integer arithmetic. The platform receives the remainder after the user's share is calculated, avoiding fractional credits and ensuring the split sums to the original total.

## 4. What is not implemented

This is not a live rewards, payments or attribution system. The repository currently has no:

- User accounts, authentication or backend
- Real activity tracking or social-platform integration
- Persistent balances or transaction ledger
- Wallet, redemption, cash-out or payment processing
- Fraud detection, moderation or dispute handling
- Advertising attribution or blockchain/token functionality

All displayed credits are synthetic and exist only for the demonstration. Client-side calculations must never be trusted for real balances.

## 5. Product and business questions

Before a production design can be selected, the team needs to resolve:

1. What precisely qualifies as an eligible contribution?
2. Who verifies activity, and how are bots, collusion and abuse handled?
3. Who funds the credits?
4. Are credits non-transferable points, redeemable benefits or monetary value?
5. How are reversals, disputes, moderation and transparent audit trails handled?
6. What are the platform's operating costs and sustainable economics?

The proposed 70/30 allocation is a distribution hypothesis, not evidence of profitability. Any real-world reward or redemption model needs appropriate legal, tax, consumer, privacy and payments review.

## 6. Suggested development path

### Phase 1 — Strengthen the concept demo
- Expand tests for edge cases, rounding and large values.
- Document the rounding policy and credit lifecycle.
- Add keyboard and screen-reader checks.
- Validate the concept with a narrowly defined platform/community use case.

### Phase 2 — Define a trusted event model
- Specify eligible events and server-side verification.
- Design an auditable ledger and idempotent event processing.
- Define fraud controls, moderation, reversals and disputes.
- Keep user consent and opt-out semantics explicit.

### Phase 3 — Evaluate a pilot architecture
- Select one integration context and a pilot partner.
- Define privacy boundaries, retention and access control.
- Model funding, operating costs and any redemption obligations.
- Only then decide whether a backend, integration API or payment provider is appropriate.

These are proposed steps, not existing capabilities or commitments.

## 7. A good first contribution to discuss

A contained engineering task would be a deterministic edge-case test table for the allocation model, including zero values, rounding boundaries, large safe integers and invalid inputs. Discuss the task and collaboration terms before submitting code.

## 8. Collaboration and rights

This repository is public for viewing and evaluation. **No open-source license is currently granted.** Public visibility does not grant permission to copy, redistribute, modify or commercially exploit the code, documentation, designs or other original materials.

Do not submit pull requests or other contributions before a collaboration arrangement has been agreed in writing. Any ownership, licensing, confidentiality, compensation or commercial participation must be discussed and agreed separately before work begins.

See [Collaboration & intellectual property](../COLLABORATION.md). Third-party dependencies remain subject to their own licenses. This overview is informational and is not legal advice.
