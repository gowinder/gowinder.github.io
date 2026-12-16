# One Licence Service, Three Products — The Amount Gate Is Where Reuse Bites



## The short version

What I deleted was not just duplicate code. I deleted the cushion each product used to have. Before, every project generated its own keys, sent its own mail, wrote its own ledger, and when one project got something wrong only that project broke. Now three products share one registry, one Worker and one D1 ledger. Get the gate wrong once and all three are wrong.

## What it actually takes to onboard a product

A `productId`, a key prefix, its own ECDSA P-256 keypair, the Waffo gate (list price plus currency), a checkout link, a support address. The registry has five entries. Three are live: GTA 6 Contract, [TagLint](https://taglint.com), [SpecBookLog](https://specbooklog.com). The other two are empty placeholders.

The prefix is part of the signed payload, so a key starting with `TAGL-` cannot validate on SpecBookLog. Not a config mistake you can fix; the signed bytes differ. When several products share one signing service, this is the only isolation that holds without trusting configuration. The browser side is small too: `importKey('raw', pubkey, P-256)` then one `verify`. The key never leaves the machine.

## The one dollar acceptance run, in four steps

Step one. A single-product store sets `minAmount: '1.00'`, so the gate changes from "exactly 69.00" to the closed interval `[1.00, 69.00]`.

Step two. Create a one-time coupon in Waffo: 68 off, redemption limit 1, this product only.

Step three. Pay one real dollar on the production site. The webhook must return 200 with `outcome: issued` on the very first delivery. The mail lands in the inbox. Paste the 97-character key from that mail back into the production site, activate offline, then ask `/api/licence/lookup` for the same key.

Step four. Disable the coupon immediately and re-read the product page to confirm it is back at 69. Leaving it live means giving the product away.

Why not hardcode 69: the shared store. gta6contract has no `minAmount`, so its charge must equal 2.99 exactly, otherwise a sibling product's order gets signed on the wrong endpoint. That "no floor means exact equality" branch deserves the comment more than the coupon does.

![Real test output: 69.00 and 1.00 both issue, 0.99 and 69.01 both land on ignored-amount-mismatch](amount-gate-tests.png)

Amounts are compared as integer micro-units (BigInt, 1e-6), not with `Number()`. This is not fussiness. `'100.00' <= '69.00'` is true if you compare strings. `69.00 - 68.99` gives `0.010000000000005116` in floats. Strings and floats can both let an order through, or kill one, while nobody is watching. The gate is also fail-closed: a wrong decision returns 200 with `ignored-amount-mismatch`, Waffo records a successful delivery, and the buyer gets no key. There is no logged case of a swallowed order, only the code shape that would do it, so we moved to integer comparison.

![The same conversion logic: string and float comparison next to 1e-6 BigInt micro-units](to-minor-units-compare.png)

I ran that SOP twice, on two products. The second run produced the same numbers: list price 69, coupon 68, charged 1, first delivery 200, lookup matched, coupon used 1/1 then disabled. One of them also went through a refund, after which lookup returns 404; the other was never refunded. That is the bar for reuse, and the second product needed no code change.

## How far mail-service actually got

Honestly: not a single switch.

Key delivery mail still goes out from license-service itself, via `env.EMAIL.send()`. On TagLint and SpecBookLog, `mail.craftstead.app` only appears in the CSP allowlist and in docs. There is no `/send` call in either codebase. What really uses the service is [PopHonest](https://pophonest.com) and HelpFerry, and PopHonest signs its own `PH1-` keys, so it only borrowed the mail path. One more product has all three transports wired up while its committed production value still reads `mock`.

Two things in the mail path were worth the work. One is in-request failover: if the primary leg hangs, a 10 second timeout hands over to the second leg, and only when both fail do you get a 502 with the last leg's error. The other is the idempotency key: two concurrent requests with the same project and key do not produce two emails. The second waits for the in-flight attempt to settle and reuses its result. The outbox stores no body, because the body contains the licence key, and storing it would mean keeping a second copy of every key ever sent.

Non-production subjects are forced to carry `[preview]`, and a subject the caller already tagged is not tagged twice. Small rule, but preview alerts leaking into the production inbox is not funny.

![Three mail-service test files: in-request failover, in-flight idempotency, preview tag that never stacks](mail-service-failover-idempotency.png)

Both services expose a public `/health` with no token at all.

![Two curl calls to /health, both Workers answering ok](health-endpoints-check.png)

## Closing

The test for reuse is not that the code merged. It is that the day the second product shipped, nobody had to edit anything. Last time you reused infrastructure, how many lines did the second product change?

