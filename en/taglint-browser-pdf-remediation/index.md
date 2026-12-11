# The Hard Part of Fixing a PDF in the Browser Isn't the Fix. It's Daring to Write the File Back.



## Starting point: I deleted pdfjs-dist from the dependency list

[TagLint](https://taglint.com) is a PDF accessibility checker that runs entirely in the browser. Drop a PDF in, it tells you which PDF/UA items the file still fails, fixes the ones it can, and writes the finished bytes back to your own disk. Nothing you feed it ever touches a server of mine.

The counterintuitive consequence of that positioning is that pdfjs-dist is not in my dependencies. Almost everyone who works with PDFs has the same reflex: start with pdf.js. It renders, it extracts text, it makes thumbnails.

But I didn't want rendering. I wanted a deterministic rewrite. A rendering layer hands me pixels and internal state I can't fully see. I wanted the content stream, a few dictionary entries, and every other byte going back out unchanged. So what's left in my dependency list is pdf-lib and fflate, plus a content-stream extractor I wrote myself. No canvas, no extra megabyte of worker to download.

The cost is obvious: I can't see the page. I'll never tell you "the reading order in this table looks wrong" — only which node in the structure tree is missing what. I accept that trade, because when the repair happens in a browser, the most expensive thing was never compute. It's whether you dare write the result back to a user's disk.

[Video: How to Check If a PDF Is Accessible (PDF/UA) Without Uploading It](https://www.youtube.com/watch?v=4ZduMWbeV5o)

## I don't trust my own output

That sentence is the hardest constraint in the whole product.

When a repair finishes, the file always "looks right" in memory. But "looks right" means nothing at the moment of the write: write it wrong and the original is gone, and there's no server-side copy to roll back to, because there's no server. So I did two things.

First, after every rewrite, the engine silently reads its own output back. It re-parses the bytes it just produced and checks the claims one by one — did the things I said I fixed actually get fixed, is the page count right, does the structure tree still connect. No progress bar, no animation. The user never sees it.

Second, if that read-back fails, the output is discarded and the original bytes are handed back untouched, with one line on screen: `Verification failed — original preserved`. Not "partially successful." Not "repaired with warnings." The repair did not happen. I would rather a user think the tool didn't help than have them discover three days later that the file won't open and the original is already overwritten.

Cross-browser writing is the same instinct extended. On Chromium it uses the File System Access API: pick a directory, and files go into `remediated/` serially at O(1) memory, repaired and dropped as we go. Safari and Firefox have no such API, so it degrades to a streaming, split-volume ZIP: at most 50 files or 150 MB per volume, whichever comes first, each volume's object URL revoked before the next. It sounds clumsy, and that's the point: damage has a ceiling of one volume.

There's also a trap you'll hit: case-insensitive filesystems. A `CON.pdf` in the batch goes out as `_CON.pdf`. A `report.pdf` collision becomes `report (2).pdf`. Skip it in the ledger and the user comes back next morning asking where their file went.

## Three kinds of files I refuse to touch

The line is firm. Scanned documents, encrypted or signed files, and complex multi-column merged tables are always skipped, byte-for-byte preserved, and flagged with the reason.

The reason isn't that it's impossible. It's that doing it wrong is worse than not doing it. Repairing a scan means OCR and reflow, which is no longer fixing a PDF — it's producing a new document. An encrypted or signed file breaks the moment you change one byte, and the user is the one who submits that file somewhere and eats the consequence when the signature turns out dead. Reflowing merged tables is a bottomless pit; I've seen too many tools ship a file whose element order is technically correct and whose reading experience is nonsense.

So I don't do best effort. I do an explicit refusal. Skipping isn't failure; it's me telling you this one I can't do, and your original is still there. The feature list ends up narrower than my competitors', and everything I cut is everything I can't stand behind.

## I deliberately built only the first half

The industry standard for accessible PDFs is Matterhorn 1.1: 31 checkpoints, 136 failure conditions. Split apart, those 136 are 87 machine-testable, 47 that require human judgment, and 2 that the spec itself leaves without a test procedure.

TagLint currently covers 18 machine checks, 9 of which can autofix, plus 2 advisory checks that also write automatically. The rest have to be completed by a human in the workbench — writing `/Alt` for a figure, setting `/Scope` on a header cell. The 47-item official manual checklist is a tickable ledger too; the exported CSV carries input and output SHA-256, the verdict, and the reviewer.

In other words, this is the first half of a two-stage workflow. The first stage is triage plus batch machine repair. The second is final verification in PAC 2026 or veraPDF, plus human review. I have never written "one click, 100% compliant" on the site, and I never will. Any tool that claims it is either lying to you, or the "compliance" it means isn't the compliance you need. The second case is more common.

The [PDF/UA checker comparison page](https://taglint.com/benchmarks/pdf-ua-checker-comparison) lays out which layer owns what, including exactly which 18 checks are covered. Stating your coverage clearly prevents more support arguments than two extra checks ever will.

## Three sets of numbers, deliberately kept apart

I have three sets of measurements. They are not interchangeable, and I never blend them.

The first: 20 synthetic fixtures, 201 pages, 7 serial runs, median 11.77 **milliseconds**, range 9.82 to 17.48 ms. Yes, milliseconds. This measures the engine's deterministic rewrite, with no rendering and no UI, on one reference machine, December 7, 2026, with nothing running in parallel.

The second: a real browser load test, 20 mixed PDFs, 203 pages, serial scan in 36 milliseconds, 17 files ready and 3 auto-skipped (one each: signed, scanned, complex merged table). After the batch repair, findings dropped from 162 to 27, and all 17 passed read-back verification. This one is end to end, including triage and disk writes.

The third: the POC reference implementation from the validation phase, on a 226-page real document, in 1.14 seconds. It's a different baseline — bigger, more realistic samples — but it isn't the same measurement as either of the above. Converting it into a per-page time for the 201-page fixture is wrong.

On real hardware, five combinations are verified: Edge 158 on Windows 11 ARM, Chrome 158 / Firefox 161 / Safari 27 on macOS, and Chrome 157 and 158 on Ubuntu 24.04. Untested combinations get no badge. A blank cell is a lot cheaper than a false one.

## Last thing

Before building this, I assumed the hard part was parsing PDFs. Afterwards I learned it's deciding when not to act. Fixing something is a capability; saying "I can't fix this one, here's your original back" is discipline — and here, discipline is the scarcer of the two.

I still can't tell you the line is drawn in the right place. Skipping three file types, covering only 18 checks, handing final verification to someone else — that's throwing away half of a very sellable "one-click compliance" story on purpose. But every time I see `Verification failed — original preserved`, I think the trade was worth it.

If a tool promised to make your PDF 100% compliant in one click, would your first reaction be relief — or would you want to know what makes it so sure?

