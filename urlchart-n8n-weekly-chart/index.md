# 在 n8n 里把周报画成图发出去，我踩了三个坑



## 拼一条 URL 就把图拿了

我想做的事很小。每周一早上，把 Google Sheets 里那五行数据画成一张柱图，同时发到 Gmail 和 Slack。

不想塞无头浏览器去截图。

[UrlChart](https://urlchart.com) 是我自己做的图表 API，渲染这步就是拼一条 GET：

`https://urlchart.com/chart?cht=bvs&chs=720x360&chd=t:12,19,0,22,31&chl=Mon|Tue|Wed|Thu|Fri`

出来的就是这张。720×360，9.5 KB。

![UrlChart 渲染出来的每周新增注册柱图](weekly-signups-chart.png)

HTTP Request 节点把输出设成 `responseFormat: file`，二进制就落在 `data` 上。

实测同一条 URL，缓存命中 0.82 秒，冷渲染 1.6 到 2.3 秒。免费档 1,000 次/月，周报加日报一个月才 31 次。真机跑通了：

[Video: How to send weekly chart reports from Google Sheets to Gmail and Slack with n8n](https://www.youtube.com/watch?v=1UdXSGpicko)

## 坑一：串行连线会把图片吃掉

第一版我把节点串成一条线：HTTP Request → Gmail → Slack → Drive。

跑起来 Slack 和 Drive 都报 `expects ... binary file 'data'`。Gmail 那步是成功的。

Gmail v2.1 和 Slack v2.3 输出的是自己的消息 JSON，不会把上游的 binary 往下透传。从第二个节点起，图就没了。

改成从 `Render OK?` 并行分三路，三个目的地各拿一次上游的 `data`。

![n8n 画布：检查点之后并行分三路](n8n-workflow-parallel.jpg)

## 坑二：手动点 Execute 测不出周环比

模板里的周环比，靠 `$getWorkflowStaticData('global')` 记上一周的总数。

我点 Execute 跑了两遍，两次都说没有基线。第一反应是代码写错了，看了半天没毛病。

真相是 n8n 只在正式定时执行时把 static data 落盘，手动 Execute 不写。手动点一万次也建不出基线。

录视频那次，我先往库里预置了 `lastTotal=71`，才跑出报告里那句 `+13 (+18.31%)`。图是真的，基线是我设的。

![Slack 频道里收到的周报和柱图](report-delivery-gmail-slack.jpg)

## 坑三：模板中心连拒我三次

模板我想投到 n8n 官方模板中心。

12 月 1 日审稿人回信，理由是 `too basic`，建议加个 YouTube 讲解便签。我照做了，节点从 5 个扩到 22 个，视频也嵌进了画布。

12 月 3 日，workflow 24078 还是被拒，理由还是 `too basic`。

那就不投了。JSON 放 [UrlChart 的 n8n 指南页](https://urlchart.com/guides/n8n)，谁要谁自己导入。

---

三个坑里最费时间的是第二个。不是难，是它不报错。

你也在 n8n 里拼过图表 URL 吗，踩到过别的坑？

