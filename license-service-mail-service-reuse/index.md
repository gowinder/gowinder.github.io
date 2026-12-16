# 三个产品共用一套签发服务之后，我先摔的是金额闸门这一跤



## 先说结论

省下来的不只是重复代码，还有每个产品各自那层隔离。以前每个项目自己算号、自己发信、自己记台账，一个项目判错只坏它自己。现在三个产品共用一张注册表、一个 Worker、一份 D1 台账，闸门写错一次，三处一起错。

## 一个产品接进来，要填的东西不多

`productId`、key 前缀、一对独立的 ECDSA P-256 密钥、Waffo 商品闸门（标价 + 币种）、结账链接、支持邮箱。注册表现在是五个条目，真正上线的是三个：GTA 6 Contract、[TagLint](https://taglint.com)、[SpecBookLog](https://specbooklog.com)；另外两条是空占位，不算数。

前缀会进签名载荷。所以 `TAGL-` 开头的 key 拿到 SpecBookLog 必然验不过，不是配置对不对的问题，是签名字节就不一样。多产品共用一台签发端，能不经配置就成立的隔离只剩这一层。浏览器那边也简单：`importKey('raw', 公钥, P-256)` 再 `verify` 一次，key 全程不出本机。

## 1 美元实单验收，四步

一，独立单品店铺配 `minAmount: '1.00'`，闸门从「精确等于 69.00」变成闭区间 `[1.00, 69.00]`。

二，Waffo 后台建一次性券：立减 68，兑换上限 1，只限该商品。

三，从生产站真付 1 美元。Webhook 首投就要 200 加 `outcome: issued`，邮件进箱，把正文那把 97 字符的 key 粘回生产站离线激活，再让 `/api/licence/lookup` 返回同一把 key。

四，立刻停用券，刷新回读确认商品回到 69。留着就是给人白拿。

不写死 69 的原因在共享店那边：gta6contract 没配 `minAmount`，实付必须精确等于 2.99，否则同店其它产品的订单会串过来签。这个「不配就是精确等号」的分支，比优惠码本身更值得留一句注释。

![金额闸门的实测输出：69.00 与 1.00 都签发，0.99 和 69.01 都落到 ignored-amount-mismatch](amount-gate-tests.png)

比较用整数微单位（BigInt，1e-6），不用 `Number()`。别觉得这是洁癖。`'100.00' <= '69.00'` 按字典序是 true；浮点减法 `69.00 - 68.99` 拿到 `0.010000000000005116`。字符串和浮点都能在没人盯着的地方放一笔进来，或者掐一笔出去。闸门还是 fail-closed：判断错就返回 200 加 `ignored-amount-mismatch`，Waffo 认为投递成功，买家拿不到 key。仓库里没有一笔被吞掉的实单日志——按代码就是这个形状，所以我们先把它改成整数比较。

![同一段换算逻辑：字符串与浮点比较 vs 1e-6 微单位 BigInt 的真实输出](to-minor-units-compare.png)

这套 SOP 在两个产品上各跑了一遍。第二遍数字对得上：标价 69、券减 68、实付 1、首投 200、lookup 一致、券 1/1 用完即停。一次顺手做了退款回收，退款后 lookup 变 404；另一次全程没退款。复用的验收标准就在这儿——第二个产品不用改代码。

## mail-service 接到哪一步了

老实说不是一键大一统。

Key 交付邮件现在仍然由 license-service 自己 `env.EMAIL.send()` 发。TagLint 和 SpecBookLog 那边，`mail.craftstead.app` 只出现在 CSP 白名单和文档里，代码里没有 `/send` 调用。真走的只有 [PopHonest](https://pophonest.com) 和 HelpFerry，而 PopHonest 的 key 体系是自建的 `PH1-`，它只接了发信。还有个产品的 transport 三档写好了，生产提交值仍停在 `mock`。

发信端就两个真坑。一是双通道同请求内切换：主腿挂了，10 秒超时让位给第二条腿，两条都挂才返回 502 和最后一条腿的错误。二是幂等键：同一个 project、同一个 key 的并发请求，第二个不是发第二封，而是等飞行中那次落定再复用它的结果。outbox 不存正文——正文里是 key，存了等于把发过的每把钥匙再抄一份。

非生产环境主题强制加 `[preview]`，调用方自己已经带了同标签就不叠加。这条看着小，混进生产的预警邮件里就不好笑了。

![mail-service 的三份测试：同请求内切腿、飞行中幂等、preview 前缀且不叠加](mail-service-failover-idempotency.png)

两个服务都是公开 `/health`，不带任何 token。

![两条 curl 打 /health，两个 Worker 都回 ok](health-endpoints-check.png)

## 收尾

复用的验收不是代码合并了，是第二个产品上线那天没人需要改代码。你上一次复用基建，第二个产品上线改了几行？

