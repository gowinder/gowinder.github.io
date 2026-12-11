# I Built the Undo Button Before the Importer: Notes from HelpFerry



## First, what this is

[HelpFerry](https://helpferry.com) is a help centre product I built, and the selling point is not a prettier editor — it is that it actually moves your stuff off the old system. The stack is one sentence: Cloudflare Workers with Hono, data in D1, images in R2, admin and marketing pages rendered as HTML inside the Worker, no frontend framework. The whole move, written out, is on the [migration page](https://helpferry.com/migration).

The part that ate the time was not the pages but the importer. This post is only about the importer: why file upload sits in front, why I wrote undo before I wrote the import, and how a semantic similarity threshold got pushed from 0.40 to 0.50.

[Video: How do I migrate a Helpjuice knowledge base without losing articles, images or old URLs?](https://www.youtube.com/watch?v=-UiggJRX4Hk)

## The entry points that need no API key went first

Six kinds of sources. In code order, the first two are file upload and public-site crawl, and only then four API connectors: HelpDocs, Helpjuice, Zendesk, Intercom.

Upload takes a ZIP of HTML or Markdown, a single page, or a CSV — for the CSV you do not tell me which column is the title, I score synonyms and map it myself, then show the chosen mapping in the preview. Crawl goes sitemap-first, 50 pages at most, robots.txt honoured all the way down, and the start page and every image checked against loopback, private ranges and `.internal`, so there is no SSRF hole.

That order was not arbitrary. The easy mistake is assuming the user already has an admin API key from the old platform. People work the other way round: they think the thing might be useful, they drop a few files in to see, and they will not file for permissions first. They ask for the key once they have decided to move. So the entry point that takes the friction of "just try it" to zero has to come first; the four connectors are for people already committed.

## Rails first, importer second

The normal order is: make it able to import, then worry about what happens when it imports wrong. I did it backwards.

The pipeline is stage, preview, confirm, commit, with a one-hour undo window after commit. No preview, nothing lands — rule one. The identity key is the source page's own URL, so re-running the same archive cannot grow a second copy — rule two. A failure touches nothing: staging only writes staging rows and unreferenced R2 objects, and a half-finished commit rolls itself back — rule three. Undo is not delete-and-restart; it refuses to touch an article that a human edited after the import, because silently discarding someone's edit is worse than leaving one article and saying so in the flash message.

Idempotency is the one I watched hardest. Import 50 Markdown pages and you get 50 published articles, 50 source mappings, 50 redirects and 50 search documents. Upload the same archive again and staging reports 50 skips, commit runs 0, and the site still has 50 articles. That number looks boring, but it is the foundation the product stands on: people re-upload, they edit one file and send it again, they hit back twice on the preview page and then click confirm.

The other rails went in just as early. Connector API keys never touch the database; they live in memory for a single run, with a 15-minute TTL. Every image is rehosted to R2, 5 MB per image and 300 images per job, and an image that fails to rehost is dropped with a visible warning rather than left hot-linked to the old host — that welds someone else's domain into your product. Redirects are written only for published targets, because a redirect into a draft is a 404 with extra steps, and the system's own routes — home, search, article, collection, media, sitemap, robots — are never overwritten.

## No generative model in the search path

There are two ways to get help centre search wrong. One is lexical-only: the user rephrases and finds nothing. The other is to drop a generative model in, which answers fluently and makes the answer up.

I went with Typesense plus Cloudflare's `@cf/baai/bge-small-en-v1.5`, 384 dimensions. Document vectors are computed once at index time, a query costs exactly one query vector, and the vector path only runs when the lexical one finds nothing. No generative model sits anywhere on the search path, and a test enforces it: a generative model id appearing under `src/lib/search/` fails the build.

Then the most expensive calibration in the product. Eight articles as the corpus, nine paraphrases that share no words with any article, three exact-term controls, five out-of-domain controls asking about things this knowledge base does not contain — and a sweep of the cosine floor. At 0.40 all nine paraphrases hit, but four of the five out-of-domain questions returned something: it was answering "kubernetes cluster autoscaling" with a billing article. At 0.45 the leakage was down to two. At 0.48 that run showed zero, but an earlier build leaked two at 0.48, and a floor 0.02 away from a cliff is not worth shipping. So it sits at 0.50: six of nine paraphrases, five of those ranked first, zero out-of-domain leakage.

I accept the price: one paraphrase fewer than 0.48. Between finding nothing and finding nonsense, I pick nothing. And the boundary of that measurement matters — those numbers come from the D1 fallback engine on preview, which has no Typesense credentials; in production the Typesense path is more conservative and only triggers the vector step when lexical search returns fewer than two hits.

## Three things I only learned after launch

One: the IndexNow key file was a 404. After launch I went to check it and `/<key>.txt` would not open. It took a while to establish it was not a routing bug — any other `.txt` hits the route fine — but that the key existed only in a Worker secret slot, nobody knew the public filename, and the public copy had never been fetched. Ownership in IndexNow is proven by GETting that file and comparing the body; if the file cannot be verified, the submission goes into the sea. After committing it as a static file, the first five URLs returned HTTP 202 with a zero-byte body — 202 means accepted, not indexed, and that distinction is in the log. The real read-back: Google has indexed 5 of 5; the last 28 days show 90 impressions and 0 clicks; twelve more pages are excluded for good reasons — six noindex, six canonicalised away.

Two: I have never run the four API connectors against a real account. The build environment cannot reach those four sites, so HelpDocs, Helpjuice, Zendesk and Intercom were written from their public API docs and verified against fixtures shaped like those docs. A fixture proves my parsing and pagination are self-consistent; it does not prove the other side returns that shape today. The first run with a real key is the exam, especially Zendesk's one-row-per-language exports and Intercom's `parent_type`.

Three: the single-request ceiling. Commit runs in one request, hard-capped at 1,000 pages, and 50 pages take about 4 seconds locally. Hit 1,000 on a cold start and one request may well not finish; the job fails and rolls back entirely — safe, but the user waited for nothing. Chunked commit is not implemented: a debt, not a design.

## Last thing

Building this importer changed what "migration tool" means to me. People are not buying speed. They are buying the ability to take it back when it goes wrong. Undo, idempotency and preview matter far more than connecting two more sources.

The last time you moved data from one platform to another, did you find out something was missing after the move — or did you know beforehand that you could undo it?

