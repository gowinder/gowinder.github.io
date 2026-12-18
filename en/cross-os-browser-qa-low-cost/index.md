# Real Cross-OS Browser Testing on the Cheap: One Mac and Two VMs



## Start with the bill

Cross-OS browser testing sounds expensive. Turns out three things I already had were enough: a Mac for macOS, a Windows 11 ARM VM inside UTM, and a Linux sandbox. No cloud device farm, no rented rack.

The expensive part is not the money. It is the channels and the cleanup.

## One wire per OS

macOS is the easy end: `safaridriver -p 4445` and `geckodriver --port 4444` on the real machine, driving Safari 27 and Firefox 161 through W3C WebDriver pointer sequences. The Safari window the user already has open stays untouched. No quit, no reused session.

Windows 11 ARM lives in UTM behind passwordless SSH. One SSH call runs the whole script, because too many short connections get `sshd` to drop you. Inside, Node plus CDP with `--headless=new` runs the browser quietly, and headless also dodges the blank first `printToPDF` you get in a non-interactive session.

Linux goes through Simular Box: `npx -y @simular-ai/box@1.1.1 exec --box <box-id>` runs the script, then `sleep` puts the box to rest and a second `box ls` read confirms `asleep`. The box uses its own temporary `--user-data-dir`, and every PID my run creates gets recorded.

![Three-OS channel commands and isolation rules: local macOS drivers, UTM Win11 ARM over passwordless SSH plus CDP, Linux box exec, cleanup by PID or CommandLine](three-os-channel-topology.png)

## Linux tripped first

The first design was an SSH reverse tunnel with a local forwarded port. A curl probe came back `PORT_CLOSED`, and `ss -ltnp` showed nothing listening: the frpc inside the box was not up, or the box was asleep.

That round I logged the seventh channel as BLOCKED (channel). The first six channels still stood, but the seventh did not count toward the pass rate, and "never connected" was not written up as "passed". Switching to `box exec` got it to 7/7, with the harness file-for-file SHA-256 identical to local, reused with zero edits.

Closing out means `SHA256SUMS`: `sha256sum -c` passes line by line, and four exported artifacts hash the same across all seven channels. `~/Downloads` held 143 files before the run and diffed identical after it.

![Linux tunnel hit PORT_CLOSED and was logged BLOCKED; box CLI exec brought it to 7/7, verified with SHA256SUMS](linux-blocked-vs-box-cli.png)

## Two bugs that were not bugs

First, the download directory. Point Chrome's download dir under `~/.cache/` and a Blob download stalls at a zero-byte `.crdownload`: `receivedBytes` is full, yet `state` says `canceled`. One run left 33 zero-byte corpses behind. Point the same fixture at `/tmp` and three out of three runs land on disk. The app was fine; the fixture had stepped on the cache disk. Artifacts move into the evidence directory afterwards.

Second, Safari. It does not expose `PerformanceResourceTiming.responseStatus`, so WebDriver cannot read the document's HTTP status. Fine, do not trust one browser's account of itself: probe 18 routes with curl, then cross-check each route with CDP, and only accept the answer when both agree.

![Pitfall comparison: download dir under cache left 33 zero-byte .crdownload files with state=canceled, fixed by /tmp; Safari lacks responseStatus so curl plus CDP cross-checks](crdownload-zero-byte-trap.png)

## Cleanup is harder than assertions

On Windows, never `taskkill /IM msedge.exe` and never `pkill chrome`. You will take the user's own browser down with you. Kill by PID, or match precisely on `CommandLine like *<case-dir>*`. Same on the Mac: the user's existing Safari process was deliberately left running.

On Linux, delete only your own temp directory, then read back to confirm the box is asleep, and note in the report which PIDs were untouched and which files were identical before and after.

Let the script clean up after itself. Memory is not a plan.

## Write it down only if it actually ran

Both products publish the real matrix on `/pricing`. For [TagLint](https://taglint.com/pricing/), five channels passed: Windows 11 ARM Edge 158 hit 8/8 expected name-collision suffixes, Ubuntu Chrome triaged 20 files and 203 pages, and Safari 27 counts as core only, with the collision and drag suite still PENDING. For [SpecBookLog](https://specbooklog.com/pricing/), the 948-page book ran in 1.60 s, 2.29 s, 3.02 s, 2.02 s and 2.17 s across five channels; Safari did 255 pages in 857 ms with `yellowOnlyClicks = 0` over 24 clicks.

What was not tested stays `UNMEASURED`: Chrome and Firefox on Windows, mobile, Firefox offline reload, parse memory peak, PWA install on Safari and Firefox. A few rounds of original screenshots and logs never made it into the repo either, so those get the same treatment. No "should be fine" filler.

![Verified numbers for TagLint and SpecBookLog across five real channels, next to the grey UNMEASURED boundaries](verified-vs-unmeasured-matrix.png)

## The cost sheet

Hardware cost: zero, and the saved budget buys coffee. What actually costs time is channel debugging, fixture paths, process cleanup, and leaving `UNMEASURED` honestly in the matrix. Get those three right and one laptop is a cross-OS test rig. Next time you only rerun three commands.

