# Roadmap

## Not implemented yet

- **Holds / authorizations** — reserving funds without moving them (e.g. an authorization hold at checkout that's later captured or released). Today, the package only has immediate, final movements (`deposit()`, `withdraw()`, `transferTo()`); there is no "reserve this amount, decide later" primitive. If your application needs this now, model it explicitly in your own tables until it ships here — don't simulate a hold with, say, a withdrawal you might reverse, since that briefly moves real money and shows up as a real ledger entry rather than a pending authorization.
- **Fees** attached to a transfer or transaction — a built-in way to split one logical movement into a principal amount plus a fee leg. Today, a fee is just another entry you record yourself (e.g. a second `withdraw()` with your own `'fee'` type) alongside the movement it relates to.
- **Per-wallet or per-holder spending limits** — velocity/limit checks (e.g. "at most 1000.00 per day") beyond the minimum-balance floor this package already enforces. `min_balance` (see [[Wallets]]) covers "never below X"; it does not cover "no more than X per period."

None of the three above are mentioned anywhere else in this wiki as if they existed — if you're looking for them and didn't find them described elsewhere, that's because they aren't there yet, not because the documentation missed them.

## What "pre-1.0" means for you

This package is pre-1.0 (see [[Installation]]'s upgrading section): the public API, while already fairly complete and exercised by a large test suite (including the concurrency suite described in [[How It Works]]), may still change in a minor version bump before `1.0`. Pin a specific minor version and read release notes before upgrading, particularly around the idempotency fingerprint's version (a bump there can turn an old, still-pending retry key into a reported conflict rather than a replay — see [[Idempotency]] and [[Installation]]).

## Next

[[Home]] has the full map of this wiki. If one of the above would unblock something you're building, the package's issue tracker is the place to say so.
