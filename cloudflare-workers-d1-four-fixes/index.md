# 把 Node 的写法搬进 Workers，我一共踩了四个坑



## 一开始只是想少写点初始化代码

一堆小项目共用一个 Worker，三个 D1 库，一个 R2 桶。项目都不大，平时也没人管，直到并发上来，首屏开始随机 500。我原本以为这些限制离我很远。

## 坑一：模块作用域里缓存了一个 Promise

schema 初始化只想跑一次，所以我写了个 `let schemaPromise = null`。第一个请求建 Promise，后面的请求全部复用它。

本地单请求永远测不出来。上线后 `/v1/calendar` 和 `/v1/projects` 一起打进来，就开始随机 500，报错原文是下面这句。更麻烦的是它不总是复现，刷新几次又好了，很容易被当成网络抖动。

`This promise was created by a request that has since ended`

修法很小。只记一个布尔值，别记 Promise：`await` 跑完再置 `schemaReady = true`。DDL 全是幂等的（`IF NOT EXISTS`、重复列已经 catch），所以现在允许多个请求各自跑一遍。

结论不是「别用 Promise」，是 Workers 的模块作用域会跨请求活着。

![git show 出来的修正 diff：删掉 schemaPromise，改成布尔标记](promise-cache-diff.png)

## 坑二：一个 /healthz 把 D1 并发踩满

`/healthz` 要报三个库的表行数，我顺手 `Promise.all` 了 11 条 `COUNT(*)`。`env.DB` 那一侧正好 6 条——D1 每个请求最多 6 个并发连接，一脚踩满。

改成每个库只发 1 条合并子查询，`SELECT (SELECT COUNT(*) FROM a) AS a, ...`，总并发从 11 降到 3。合并失败才逐表顺序降级。三个库各一条，响应结构没变，前端和巡检脚本都不用改。另外加了 `?lite=1`，给高频监控一个完全不碰 DB 的探活。

`healthz` 是最容易被监控每 30 秒打一次的接口。它一慢，看起来就像整个站点挂了。

## 坑三：(name, at) 把查询规划器钉死在 SCAN

那张埋点表是 [Mass Rename](https://massrename.com) 的。读法全是 `WHERE at >= ?`，索引却建在 `(name, at)` 上。

它不报错，只是慢：`SCAN events USING COVERING INDEX idx_events_name_at`。

最反直觉的地方在于，加上 `idx_events_at` 之后，带 `GROUP BY name` 的那条查询还是 SCAN。规划器觉得全扫旧索引更便宜。必须把 `idx_events_name_at` 删掉，它才切过去。我也试过往上堆更多索引，结果规划器选哪条路更难猜。

2026-12-10 在本地 20 万行合成数据上跑，每查 20 次取均值：Q1 从 7.245 ms 到 0.052 ms，Q4 从 12.135 ms 到 3.805 ms。这是本地合成表，不是线上生产表。

顺带的好处是写侧。删掉旧索引后，每次 `INSERT` 的二级索引写放大从 2 条降到 1 条。这张表每次点击都写一行，写比读更贵。

![sqlite3 里三步 EXPLAIN QUERY PLAN：从 SCAN 切到 SEARCH](d1-explain-scan-to-search.png)

## 坑四：workers_dev 忘了关，WAF 白配

自定义域上了，WAF 限流也配了，`workers_dev` 还开着。源 Worker 于是有第二个入口，绕过 Zone 的 WAF 直打。

关掉它，顺手 `preview_urls = false`。但另一头会反噬：`env.preview` 会继承顶层的 `false`，预览直接没地址；`routes` 也会被继承，预览部署会指到生产域。所以 preview 里要把 `workers_dev` 单独写回 `true`，路由也显式覆盖。两个环境对齐之后，预览既有自己的地址，也不会去抢生产路由。

![license-service 的 wrangler.jsonc diff：preview 单独写回 workers_dev true](preview-workers-dev-diff.png)

![两条 curl：workers.dev 返回 404，自定义域返回 200](workers-dev-404-vs-custom-200.png)

这一步没有任何报错。它不会坏，只会让你以为配好了。

## 顺手提醒：preview 的 robots.txt

Cloudflare 账号级的 managed robots / Content-Signal，我在 preview 的 worker host 上真见过一次，我们自己的 robots.txt 被顶掉了。

生产复测是另一回事：robots.txt 是我们自己的文本，四家 AI UA 打首页全是 200。别把 preview 的结论带去生产，也别看自定义域返回 200 就当过了——`curl -I` 一下自己的 `/robots.txt`。

## 四个坑没一个要升套餐

全是写法问题。Workers 不是 Node，D1 也不是 Postgres，把它们当对方用，报错会非常安静。

写完我又翻了一遍代码，确认模块作用域里没有留着第二个 Promise。如果你也在 Worker 里写过 Node 风格的缓存，可以先搜一遍模块顶层。

