# 把 948 页施工规范书塞进一个标签页：Safari 先翻车，279 条假删除是我自己写的



## 先说这是个什么

[SpecBookLog](https://specbooklog.com) 是我做的一个纯浏览器工具：把 CSI MasterFormat 的施工规范书 PDF 拖进去，直接吐出 submittal log。不做上传，因为这类文件通常压在 NDA 和记录管理要求底下，客户连"能不能传到你的服务器"这一关都过不去。

公开样本我用了三本：加州 DGS 的 master spec 255 页、密苏里 OA 的规范书 173 页、UFGS 二十章合订 948 页，合计 1,376 页。下面这些数字全部来自这三本，测不出来的我写测不出来。

[Video: 60s overview: spec book in, submittal log out](https://www.youtube.com/watch?v=04rP1zR2f5w)

## 第一刀砍掉的不是功能，是另一个 worker

另一个产品里我把 pdfjs 整个从依赖里删了，自己抽内容流。这里反过来，`pdfjs-dist` 必须留着——规范书的版式太脏，自研解析器在这种文本上划不来。

但 pdf.js 默认会起一个嵌套 worker，多拉 1.2 MB，还得给 CSP 的 `connect-src` 开个口子（工具页是 `'none'`）。我的做法是把它装进当前这个 Worker：直接 import worker 模块，挂到 `globalThis.pdfjsWorker` 上。pdf.js 会先查这个全局变量，查到了就不再读 `workerSrc`。额外的网络请求是零。

第二刀是并发。Worker 里的 `concurrency` 我硬写成 1，串行队列，没有例外。理由很朴素：一个标签页里同时解析两本 100 MB 的规范书，就是这个标签页炸内存的标准姿势。`ArrayBuffer` 走 transfer list 转移，不做第二份拷贝；调用方的 buffer 先 `slice()` 一份再转，免得被 detach 掉。

连 xlsx 导出都没引第三方库。Procore 要 21 列，节号 `03 30 00` 必须保留前导零、必须存成文本，所以我用 `TextEncoder` 自己拼 OOXML，再按 PKZIP 打包。省下的不只是一个依赖的体积，还有"这个库会不会偷偷发请求"这类要重新审一遍的问题。

## 99.70% 是页码回读率，不是准确率

1,376 页加权下来，页码回读 99.70%。这个数字最容易被读成"解析准确率 99.7%"，它不是。

它的意思是机械校验：抽出来的每一条 submittal 都记了 `source_page`，跑完之后回到那一页的文本里，看那段文字是不是真的在原处。948 页那本 99.59%，255 页和 173 页两本都是 100.00%。173 页那本里有 4 个低文本页，我标成 possible scans，不猜它是什么。

真准不准只能靠人。36 行抽样审计：QA 关着的时候精确率 96.77%，QA 打开反而掉到 83.33%——这也正是默认关掉它的原因，界面上明写排除了多少条。召回那边手标 6 个章节拿到 81/81，但这只是 spot check，不能拿去代表 1,376 页。三本样本的页数、条目数和两档 QA 的对比都摆在[CSI 规范书解析基准页](https://specbooklog.com/benchmarks/csi-spec-book-parser-benchmark)上，我没有把它们四舍五入成一句好听话。

[Video: Read-back: click any row, land on the exact page](https://www.youtube.com/watch?v=bOJ6ZAeWVFI)

## 279 条假删除，算法一行没改

Addendum diff 是我最得意也最丢人的一块。

一本 797 页的规范书 T2505-01，Addendum 5 只有 7 页，里面只重印了一节 `00 41 13`。我拿这 7 页去和整本比，用的是"整本替换"的默认口径：包里没提到的每一节，全都变成"被删除"。279 条 REMOVED，一条都不真。

坑不在 diff 算法，在作用域假设。同样的错在另外三本上分别是 165、141、86 条，形状完全一样。改成"仅重叠章节"口径——包里没重印的节属于 out of scope，进 `skippedSections`，绝不报 REMOVED——四条同时归零。修复是改默认作用域，解析器一行没动。

顺手说两个我故意不做的事。标题行解析不出来的时候，那一节静默退出比对，宁少报不假报。标题 typo 修正会读成一增一删，我没有加模糊匹配去糊它——糊出来的结果是两个不同的 submittal 被静默合成一行，那种错没人看得出来。

[Video: Addendum diff: one addendum, +3 page offset](https://www.youtube.com/watch?v=q1Hl93PzVGQ)

五支视频的完整播放列表（涵盖 QA 开关与 Procore / Autodesk Build 导出）在这里：[SpecBookLog 播放列表](https://www.youtube.com/playlist?list=PLTcRFPXgqzTg)。

## 浏览器里跑 948 页，Safari 先白屏

同样那本 948 页 UFGS 合订本，引擎单跑 1.97 秒。放进 Chromium 标签页、边解析边渲染，11.7 到 29.0 秒。五到十八倍，多出来的全是 DOM 和排版。

五端真机：macOS Chrome 158 是 1.60 秒，Safari 27.0.1 2.29 秒，Firefox 160 3.02 秒，Windows 11 ARM 的 Edge 158 2.02 秒，Ubuntu 24.04 的 Chrome 157 2.17 秒。

但 Safari 第一轮是翻车的。快速连翻页面，屏幕上只剩黄色高亮，正文一片空白——上一页还没渲完，虚拟列表就把下一页挂上去了。改成串行双缓冲：上一页渲完再释放、再挂载下一页。第二轮 24 次快速翻页，`yellowOnlyClicks = 0`，这一关才算过。

欠的账我自己说清楚：代码里到今天没有文件体积硬上限，内存峰值仍是未测项，真实双版本的整本 addendum 对照也还没跑。原始验收目录在临时目录里，早没了，仓库只留了结论矩阵——所以谁也别替我宣称"有截图存档"。

## 最后

这几个数字里，最贵的教训不是 99.70%，也不是 Safari 那个白屏，是我一度以为把整本拿去和 7 页的包比是"更彻底"的做法。彻底和正确之间没有换算关系，越彻底只是错得越整齐。

你手上那份"看起来很全面"的对账口径，最后一次被人证明是对的，是什么时候？

