# Packing 948 Pages of Spec Books Into One Browser Tab: Safari Broke First, and the 279 False Deletions Were Mine



## First, what this is

[SpecBookLog](https://specbooklog.com) is a browser-local tool I built: drag a CSI MasterFormat spec book PDF in, get a submittal log out. There is no upload, because these files usually sit under NDAs and records-management rules, and a lot of buyers can't clear the question "may this leave our network" at all.

I used three public samples: California DGS's master spec at 255 pages, Missouri OA's spec book at 173 pages, and a twenty-chapter UFGS compilation at 948 pages — 1,376 pages total. Every number below comes from those three. Where I haven't measured something, I say so.

[Video: 60s overview: spec book in, submittal log out](https://www.youtube.com/watch?v=04rP1zR2f5w)

## The first thing I cut wasn't a feature, it was another worker

On a different product I removed pdfjs from the dependencies entirely and wrote my own content-stream extractor. Here it's the other way around: `pdfjs-dist` has to stay. Spec book layout is too hostile, and hand-rolling a parser against this text isn't a trade I'd take twice.

But pdf.js spawns a nested worker by default. That's another 1.2 MB to download, and it means opening a hole in the tool page's `connect-src 'none'` CSP. So I installed the worker inside the worker I already have: import the worker module directly and attach it to `globalThis.pdfjsWorker`. pdf.js checks that global first and never reads `workerSrc` if it's there. Extra network requests: zero.

The second cut is concurrency. I hard-coded `concurrency = 1` in the Web Worker — a serial queue, no exceptions. The reasoning is simple: parsing two 100 MB spec books at once in one tab is the textbook way to run that tab out of memory. `ArrayBuffer`s move over a transfer list, never a second copy, and the caller's buffer gets `slice()`d first so it isn't detached underneath the caller.

I didn't even pull in a library for xlsx export. Procore wants 21 columns, and section numbers like `03 30 00` have to keep their leading zeros and stay text, so I build the OOXML with `TextEncoder` and pack it as PKZIP myself. What that saves isn't just bundle weight. It's not having to re-audit whether some dependency quietly phones home.

## 99.70% is a page read-back rate, not accuracy

Weighted across 1,376 pages, page read-back is 99.70%. That number is very easy to read as "99.7% parsing accuracy." It isn't.

What it means is mechanical: every extracted submittal records its `source_page`, and after the run I go back to that page's text and check whether the quoted passage is actually there. The 948-page book lands at 99.59%; the 255- and 173-page books are both 100.00%. The 173-page book has 4 low-text pages, which I label as possible scans rather than guessing what they are.

Whether the output is genuinely right only a human can say. On a 36-row sampled audit, precision was 96.77% with QA off and dropped to 83.33% with QA on — which is exactly why it defaults to off, with the excluded count printed on screen. For recall, six hand-labelled sections came back 81/81, but that's a spot check, not a claim about 1,376 pages. Page counts, entry counts, and the two QA modes side by side are all on the [CSI spec book parser benchmark page](https://specbooklog.com/benchmarks/csi-spec-book-parser-benchmark); I didn't round any of it into a nicer sentence.

[Video: Read-back: click any row, land on the exact page](https://www.youtube.com/watch?v=bOJ6ZAeWVFI)

## 279 false deletions, and I didn't touch the algorithm

The addendum diff is the part I'm both proudest of and most embarrassed by.

Take `T2505-01`, a 797-page spec book whose Addendum 5 is a 7-page packet reprinting exactly one section, `00 41 13`. I compared that packet against the whole book under the default "full-book replacement" scope: every section the packet never mentions reads as deleted. 279 REMOVED rows, not one of them real.

The bug wasn't in the diff algorithm. It was in the scope assumption. The same mistake on three more books produced 165, 141, and 86 rows, identical in shape. Switching to an "overlapping sections only" scope — sections not reprinted in the packet are out of scope, they go to `skippedSections` and are never reported as REMOVED — took all four to zero at once. The fix was changing a default, not the parser.

Two things I deliberately don't do. When a section's title line won't parse, that section silently drops out of the comparison; I'd rather under-report than invent. And when a title typo gets corrected, it reads as one ADDED plus one REMOVED, because I didn't add fuzzy matching to paper over it. Fuzzy matching there silently merges two different submittals into one row, and nobody ever catches that.

[Video: Addendum diff: one addendum, +3 page offset](https://www.youtube.com/watch?v=q1Hl93PzVGQ)

All five videos, including the QA toggle and the Procore / Autodesk Build exports, are in one playlist: [SpecBookLog playlist](https://www.youtube.com/playlist?list=PLTcRFPXgqzTg).

## 948 pages in a browser tab, and Safari went blank first

Same 948-page UFGS compilation: 1.97 seconds in the engine alone. Inside a Chromium tab, parsing and rendering as it goes, 11.7 to 29.0 seconds. Five to eighteen times the engine, and all of the difference is DOM.

Five real machines: macOS Chrome 158 at 1.60 s, Safari 27.0.1 at 2.29 s, Firefox 160 at 3.02 s, Edge 158 on Windows 11 ARM at 2.02 s, Chrome 157 on Ubuntu 24.04 at 2.17 s.

But Safari failed its first round. Flip pages quickly and the screen showed yellow highlights over empty white — the virtual list mounted the next page before the previous one had finished painting. The fix was a serial double buffer: finish and release the current page, then mount the next. Second round, 24 rapid page turns, `yellowOnlyClicks = 0`. That's when I let myself call it passed.

The outstanding debts, in my own words: there is still no hard file-size cap in the code, peak memory is unmeasured, and a real two-revision whole-book addendum comparison hasn't been run. The original acceptance output lived in a temp directory that no longer exists, so all the repo holds is the conclusion matrix — nobody gets to claim I have screenshots.

## Last thing

Of all these numbers, the expensive lesson wasn't the 99.70% and it wasn't the Safari blank screen. It was that I once believed comparing a whole book against a 7-page packet was the "more thorough" approach. Thorough and correct have no exchange rate. More thorough just means you're wrong more neatly.

When was the last time someone proved your most comprehensive-looking reconciliation was actually right?

