# Four Small Fixes That Stopped My Workers + D1 Setup From Falling Over



## It started as one shared Worker

A pile of small projects share one Worker, three D1 databases, and a single R2 bucket. Nothing is big. Nobody watches it. Then concurrency showed up and the first page load started returning 500s at random.

I assumed these limits were far away from me. They were not.

## Pit one: caching a Promise at module scope

Schema init should run once, so I wrote `let schemaPromise = null`. The first request creates the Promise. Every request after that reuses it.

A single local request never reproduces it. In production, `/v1/calendar` and `/v1/projects` landing together was enough to get a random 500:

`This promise was created by a request that has since ended`

The fix is tiny. Store a boolean, not a Promise. Set `schemaReady = true` only after the `await` finishes. Every DDL statement is idempotent (`IF NOT EXISTS`, duplicate column errors caught), so letting a few requests run it at once is fine.

The lesson is not "don't use Promises". It is that Workers module scope survives across requests, and a Promise does not.

![The fix from git show: schemaPromise removed, replaced by a boolean flag](promise-cache-diff.png)

## Pit two: one /healthz maxed out D1 concurrency

`/healthz` reports row counts for three databases, so I wrapped 11 `COUNT(*)` queries in `Promise.all` and moved on. The `env.DB` side alone fired 6 of them. D1 allows at most 6 concurrent connections per request. That is a full house.

Now each database sends one merged subquery, `SELECT (SELECT COUNT(*) FROM a) AS a, ...`, which takes total concurrency from 11 to 3. If the merge fails, it falls back to sequential per-table counts. I also added `?lite=1`, a liveness check that touches no database at all.

`healthz` is the endpoint your monitor hits every 30 seconds. When it is slow, the whole site looks down.

## Pit three: (name, at) pinned the planner to SCAN

The events table belongs to [Mass Rename](https://massrename.com). Every read is `WHERE at >= ?`. The index was on `(name, at)`.

It never errors. It is just slow: `SCAN events USING COVERING INDEX idx_events_name_at`.

The counterintuitive part: after adding `idx_events_at`, the query with `GROUP BY name` still did a SCAN. The planner decided a full scan of the old index was cheaper. Only after dropping `idx_events_name_at` did it switch over.

On 200,000 synthetic rows run locally on 2026-12-10, averaged over 20 runs per query: Q1 went from 7.245 ms to 0.052 ms, Q4 from 12.135 ms to 3.805 ms. That is a local synthetic table, not a production table.

There is a write-side bonus. Dropping the old index cut secondary index writes per `INSERT` from 2 to 1. This table writes a row on every click, so writes cost more than reads.

![Three EXPLAIN QUERY PLAN runs in sqlite3, going from SCAN to SEARCH](d1-explain-scan-to-search.png)

## Pit four: workers_dev was still on, so the WAF did nothing

The custom domain was live and WAF rate limiting was configured. `workers_dev` was still enabled. That gave the Worker a second entrance that bypasses the zone's WAF entirely.

Turning it off is one line, plus `preview_urls = false`. But the other side bites back: `env.preview` inherits the top-level `false` and loses its address, and it inherits `routes` too, so preview deploys point at the production domain. So preview gets its own `"workers_dev": true` and its own explicit route.

![The license-service wrangler.jsonc diff: preview gets its own workers_dev true](preview-workers-dev-diff.png)

![Two curl calls: workers.dev returns 404, the custom domain returns 200](workers-dev-404-vs-custom-200.png)

Nothing warns you here. It does not break. It just makes you think you are done.

## One more thing: robots.txt on preview

I did see Cloudflare's account-level managed robots / Content-Signal once, on a preview worker host. It replaced our own robots.txt.

Production was different when I retested: robots.txt was our own text, and four AI crawler user agents got 200 on the homepage. Do not carry a preview finding into production, and do not assume a 200 on the custom domain means `/robots.txt` is readable. Run `curl -I` on it.

## None of this needed a bigger plan

All four were code problems. Workers is not Node, and D1 is not Postgres. Use one like the other and the failures stay quiet.

After writing this I went back and checked the module scope again. No second Promise hiding up there.

