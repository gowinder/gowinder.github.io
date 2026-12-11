# Three things that broke when I put weekly chart reports inside n8n



## A GET URL is all it takes

The goal was small. Every Monday morning, turn five rows in Google Sheets into one bar chart, and send it to Gmail and Slack.

I did not want to stuff a headless browser into the workflow just to screenshot a chart. Too heavy.

[UrlChart](https://urlchart.com) is my own chart API, so the render step is just a GET:

`https://urlchart.com/chart?cht=bvs&chs=720x360&chd=t:12,19,0,22,31&chl=Mon|Tue|Wed|Thu|Fri`

This comes back. 720×360, 9.5 KB.

![Weekly signups bar chart rendered by UrlChart](weekly-signups-chart.png)

In the HTTP Request node, set the output to `responseFormat: file` and the binary lands on `data`, ready for whatever comes next. The node is set to retry three times with a 20 second timeout, because a report that silently skips a week is worse than a report that arrives late.

Same URL, measured: 0.82s on a cache hit, 1.6 to 2.3s cold. The free tier allows 1,000 renders a month. A weekly report plus a daily one is 31 renders a month.

The sheet side is boring on purpose. A `Metrics` tab, labels in column A, values in column B. That week one of the rows was `Wed 0`, and the chart just draws a gap there.

I ran the whole thing on a real machine and recorded it:

[Video: How to send weekly chart reports from Google Sheets to Gmail and Slack with n8n](https://www.youtube.com/watch?v=1UdXSGpicko)

## Pit one: serial wiring eats the image

My first version chained the nodes in a line: HTTP Request → Gmail → Slack → Drive.

Slack and Drive both failed with `expects ... binary file 'data'`. Gmail went through fine.

Took me a while to see it. Gmail v2.1 and Slack v2.3 output their own message JSON. They do not pass the upstream binary along. From the second node on, the image is gone.

The fix was fanning out from the `Render OK?` IF node into three parallel branches, so each destination reads `data` for itself. Nothing gets copied or re-uploaded on the way. They all point at the same binary the render step produced.

![n8n canvas: three parallel branches after the check](n8n-workflow-parallel.jpg)

## Pit two: Execute never shows week over week

The template tracks last week's total in `$getWorkflowStaticData('global')`.

I hit Execute twice and both runs said there was no baseline. My first guess was a broken expression. I read it a few times. Nothing wrong.

The actual reason: n8n only persists static data on production executions. Manual Execute does not write it. So a thousand manual runs still build no baseline.

For the recording I preloaded `lastTotal=71` into the database to get the real `+13 (+18.31%)` line in the report. The rendering path is real. The baseline is one I set.

![The weekly report landing in a Slack channel](report-delivery-gmail-slack.jpg)

## Pit three: three rejections from the template gallery

I figured I would submit the template to n8n's gallery.

On December 1 the reviewer said `too basic` and suggested adding a YouTube explainer sticky note. So I did. Five nodes became 22, and the video above went into the canvas.

On December 3, workflow 24078 was rejected again. Same reason, `too basic`.

So I stopped. The JSON sits on the [UrlChart n8n guide](https://urlchart.com/guides/n8n) now. Copy it, import it, run it. Less work than waiting on a review that has said no twice for the same reason.

---

Of the three, the second one cost the most time. Not because it is hard, but because nothing errors.

If you have built chart URLs inside n8n, what broke for you?

