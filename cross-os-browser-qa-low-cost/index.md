# 跑完三端真机才知道，最贵的是清理和留白



## 先说钱

跨系统真机测试听着贵。跑下来发现手上这三样就够：一台 Mac 管 macOS，一个 UTM 里的 Windows 11 ARM，再加一个 Linux 沙盒。没买云设备，也没租远程机房。云端真机农场报价按月、按并发、按分钟，我一周只跑两三次，跑完还要上传夹具、拉回产物核对哈希，算下来不划算。

费时间的不是钱，是通道和收尾。

## 三端各接一条线

macOS 直接用系统驱动：`safaridriver -p 4445`、`geckodriver --port 4444`，跑的是真机上的 Safari 27 和 Firefox 161，走 W3C WebDriver 的真实指针序列。用户已经开着的 Safari 窗口，不动、不 quit、不复用会话。

Windows 11 ARM 在 UTM 里，开免密 SSH 直连，一次 SSH 把整段脚本跑完。短连接开多了会把 `sshd` 重置，所以宁可在里面多待几秒。机内用 Node 加 CDP，`--headless=new` 静默跑；走 headless 还能避开非交互会话第一次 `printToPDF` 出空白的问题。

Linux 交给 Simular Box：`npx -y @simular-ai/box@1.1.1 exec --box <box-id>` 跑脚本，跑完 `sleep` 让它休眠，再 `box ls` 回读确认 `asleep`。盒里用独立的临时 `--user-data-dir`，自己的进程 PID 自己记。

![三端通道命令与隔离规范：macOS 本机驱动、UTM Win11 ARM 免密 SSH + CDP、Linux box exec，清理只按 PID / CommandLine](three-os-channel-topology.png)

## Linux 端先摔了一跤

第一版方案是 SSH 反向隧道，配了个本地转发端口。探活时 `curl` 直接回 `PORT_CLOSED`，`ss -ltnp` 里什么都没有：盒里 frpc 没起，盒本身也可能睡了。

那一轮第 7 端就老实记 BLOCKED（通道）。前 6 端照常成立，但第 7 端不参与通过率，也不把「没连上」写成「通过」。换成 `box exec` 才补齐 7/7，而且 harness 逐文件 SHA-256 和本地一致，零改动复用。

收尾靠 `SHA256SUMS`：`sha256sum -c` 逐行 OK，4 个导出产物在七端哈希完全一致。测前 `~/Downloads` 里 143 个文件，测完 diff 完全一致。

![Linux 端隧道 PORT_CLOSED 记 BLOCKED，改用 box CLI exec 后 7/7 通过，并用 SHA256SUMS 自校验](linux-blocked-vs-box-cli.png)

## 两个不是 bug 的 bug

一个是下载目录。把 Chrome 的下载目录设在 `~/.cache/` 下面，Blob 下载会停在 0 字节的 `.crdownload`：`receivedBytes` 明明收满了，`state` 却是 `canceled`。现场一次攒了 33 个 0 字节残骸。目录换到 `/tmp`，同一份夹具连跑 3 次全部落盘。不是应用坏了，是夹具踩了缓存盘。产物再迁回证据目录。

另一个是 Safari。它不暴露 `PerformanceResourceTiming.responseStatus`，WebDriver 那边拿不到文档的 HTTP 状态码。那就别信单一浏览器的自述：18 条路径先用 curl 打一遍，再用 CDP 逐路由交叉证明，两边对得上才算数。

![踩坑对比：下载目录在缓存盘导致 33 个 0 字节 .crdownload state=canceled，改 /tmp 恢复；Safari 缺 responseStatus 改用 curl + CDP 交叉校验](crdownload-zero-byte-trap.png)

## 清理比断言更难

Windows 上清理，千万别 `taskkill /IM msedge.exe` 或者 `pkill chrome`，用户自己开着的浏览器会一起被带走。按 PID，或者按 `CommandLine like *<case-dir>*` 精确匹配，才安全。Mac 这边同理，用户既有的 Safari 进程刻意没退。

Linux 盒里也一样，跑完只删自己的临时目录，再回读确认已经休眠；报告里写清哪个 PID 没碰、哪些文件测前测后一致。

脚本自己收尾，别指望人记得。

## 真跑过的才写上去

两个产品的 `/pricing` 都挂了实测矩阵。[TagLint](https://taglint.com/pricing/) 五端里，Windows 11 ARM Edge 158 的命名冲突 8/8 命中，Ubuntu Chrome 跑完 20 文件 203 页，Safari 27 只算核心流，命名冲突和拖拽套件还挂在 PENDING。[SpecBookLog](https://specbooklog.com/pricing/) 五端 948 页分别是 1.60 s、2.29 s、3.02 s、2.02 s、2.17 s，Safari 255 页 857 ms，24 次点击 `yellowOnlyClicks = 0`。

没测的就写 `UNMEASURED`：Windows 上的 Chrome 和 Firefox、移动端、Firefox 断网重载、解析内存峰值、Safari 和 Firefox 的 PWA 安装。还有几轮原始截图和日志没跟着仓库留下，也照实标，不拿「应该没问题」凑数。

![TagLint 与 SpecBookLog 五端真机实测通过数字，以及标灰的 UNMEASURED 边界](verified-vs-unmeasured-matrix.png)

## 成本账

硬件成本为零，省下的预算刚好买咖啡。真正花时间的是通道调试、夹具路径、进程清理，还有把 `UNMEASURED` 老老实实留在矩阵里。这三样做好，一台笔记本就是一套跨系统测试机。下次复测照这三条命令再跑一遍就行，不用重新搭环境。

