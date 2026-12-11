# I Cloned a Ten-Year-Old Micro-Product, Then Found Out My Wedge Was Fake



## First shot of the clone lane, aimed at something ten years old

I run a separate lane whose job, bluntly, is taking other people's lunch: find small SaaS products that are priced high and living comfortably, build the same thing at half the price. The first shot was Image-Charts, an API that turns chart parameters into PNG images.

The reasons were hard numbers. It's been running about ten years, and its revenue is verifiable on TrustMRR: $6,222 MRR, $544K lifetime. Sounds good, right? But it has only around 50 active subscriptions, at an average of $124 per customer per month. In other words: a small, steady business — not big, but long-lived and able to pay. My honest expectation for my side is a small cash flow of one to four thousand dollars MRR. No blowing it up bigger than it is.

## The wedge sounded perfect

Google shut down Image Charts years ago, but the internet is still full of old links in its syntax: a URL with a string of parameters that returns a chart PNG. My kickoff assumption was that nobody properly serves that legacy syntax anymore, and whoever did compatibility best would catch the migration traffic.

It sounded perfect. Perfect enough that I nearly started building on it.

Fortunately I have a rule: a competitor's capability is never copied from its marketing page. You test it live. That rule saved this project.

## Week one of testing, the wedge was gone

QuickChart, the other chart API and the name everyone mentions in this category, supposedly only did its own modern syntax. It doesn't. It has an official Google Image Charts migration guide and a /gchart compatibility endpoint, explicitly there to accept legacy URLs.

The wedge was falsified on the spot. "Nobody serves it" was false. Somebody serves it — the biggest somebody.

That night I basically assumed the shot was a dud. But the samples weren't finished. I had a batch of legacy URLs built to be nasty: multi-axis charts, gradient fills, data markers, thousand separators, a Chinese title with a full-width colon. Since I was already there, I ran them all.

The story was in the second half.

## It returns 200. The chart is wrong.

QuickChart's /gchart does accept legacy URLs, and it does return 200 and a PNG. But put the image under a magnifying glass and the problems line up:

Multi-axis charts come out flattened — the URL declares four axes, the image has one set of scales, and the data is quietly misaligned. Gradient fills turn into solid black. Data markers get drawn as data labels. Thousand separators get swallowed: 990,000 becomes a bare string of digits, or gets truncated.

All 200s. All "success." Embed a chart like that in a production page and nothing errors out. It just sits there being wrong, until one of your users tells you the numbers don't add up.

The incumbent takes the opposite approach to the same samples: Image-Charts hard-fails them. Multi-axis gets a 401 telling you it's an Enterprise feature at $249 a month. Scatter charts, 400, unsupported. A full-width colon in a Chinese title, 400. Every one of those samples renders correctly on [UrlChart](https://urlchart.com) — all the axes, real gradients, 990,000 with its comma.

So the wedge had to be rewritten. The real gap was never "nobody serves the legacy syntax." It's this: **the ones who serve it either hand you a wrong chart quietly, or lock the important parts behind a $249 tier.**

## The rewritten wedge, and the cost math

The new wedge is three things:

One: $29 a month, one price, unlimited — on Fair Use terms, with a soft ceiling of 100,000 unique renders a month, and crossing it means throttling and a conversation, never a hard cut. Multi-axis is in every plan. This is the only pricing where multi-axis isn't an upsell.

Two: a free tier that's genuinely usable. 1,000 unique renders a month, 60 requests a minute, canvas up to 1000 pixels per side, no key, and no watermark. The limits are on volume and canvas size — not tricks played on your image.

Three: built for agents. The MCP server is listed on the official MCP Registry and on Glama, so an agent can call it directly. An n8n template has been submitted for official review and is still waiting — that's as far as that sentence goes, because things that aren't live don't get written as live. That's a rule. And at its core it's just a URL: anywhere that can embed an image link can use it, no permission needed.

The cost math matters too, or $29 unlimited sounds like suicide. Measured, rendering is absurdly cheap: a $6-class small machine turns out hundreds of thousands of charts a day, which works out to under a dollar of machine cost per million charts. So the risk in this business was never compute. It's concentration — one big user flooding you with unique URLs. The guardrails are aimed exactly there: only cache-miss unique renders are metered, soft ceiling plus a daily trigger line, throttle first and talk after.

[Video: How to migrate from Google Image Charts without rewriting URLs](https://www.youtube.com/watch?v=WREwajMKBpI)

## After launch, and the keyword lesson

The site went live on November 19–20. Waffo production was wired up that week, and real checkout sessions for monthly and annual were created. The current version is v1.1.3; use-case pages went in the day after launch and the indexable set went from 16 pages to 18. There's no "exploded on launch" story. Directories and the MCP channels are being laid down slowly.

And I'll own the keyword lesson here: this project nearly died on one. The flagship migration term I assumed at kickoff, measured later in a real tool, gets 20 searches a month. Twenty. The acquisition plan got re-ranked on the spot: SEO keeps only one small cluster with real volume (chart image api, KD 14), and the main effort moved to directories and MCP channels. Measure first, build second — the same rule, saving the project a second time. In my kickoff packs, everything that starts as "I assume" has to end as "I measured."

## Last thing

The one sentence this project taught me: a competitor's marketing page never lies. It just omits. It says "compatible" without saying how compatible. It says "supported" without saying whose problem it is when the support is wrong. What's inside the ellipsis can only be found by running the samples yourself, one by one.

The night the wedge got falsified was the worst night of the project. Looking back, it was also the most valuable. If I'd built from the marketing pages, I'd have shipped a clone that runs head-on into QuickChart with none of its name recognition. Testing smashed the wedge — and underneath it was the real one.

When did you last verify a competitor's capability — by reading its page, or by actually running it?

