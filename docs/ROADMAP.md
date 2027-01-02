# Roadmap / 路线图

1. Curate historical toolchain, bootstrap, file-service and UI research into reproducible public evidence where rights permit.
2. Audit standalone host tools and source provenance; publish independently usable components with tests.
3. Track NeoSymbian and its upstream locks; isolate upstream-based adaptations from independent ARM32 history.
4. Verify modern kernel and existing Symbian userland ABI, processes, asynchronous IPC, file services, persistence and core graphics with real guest execution.
5. Integrate modern host/device interfaces and representative software compatibility; OEM GUI customization follows a mature core.

These are goals, not claims of working features. Releases should state exact scope, inputs, verification, limitations and license. / 以上为研究目标，不等于完成；正式成果逐项核实再公布。

## 复核后的重点 / Priorities after the 2026-12-22 review

1. 在已验证的 BAFL 只读路径上检查绝对资源 ID 与语言回退。 / Extend the verified BAFL read path to absolute resource IDs and language fallback.
2. 定位 CenRep、AppArc 启动时最早的只读拒绝。 / Trace the first read-only error during CenRep and AppArc startup.
3. 核实可独立分发的测试源码与上游修改所需的许可、归属和对应源码。 / Resolve per-file permissions, notices and corresponding source before distributing tests or patches.

[已测范围与限制 / Tested scope and limitations](devlog/2026-12-22-guest-results.md)

## 2026-12-23 · Next checks / 后续验证

Validate typed input against actual character events, check local message queue cleanup under timeout and reconcile host read-only settings with guest volume attributes. [Recorded results](../results/).

后续将分别核对字符事件、消息队列超时回收及只读卷属性。现有界面观测限定在固定虚拟机中。

## 2026-12-24 · Read-only integration / 只读整合

[Reviewed observations](devlog/2026-12-24-integration.md) cover character events, separate converters and local processes. Next, check the ABI and service dependencies on one input set, then join file reads, descriptors, child lifecycle and a small read-only application registry. Queue timeout recovery remains open. Compare host adapters only after the same fixtures can be reproduced across builds.

先在同一输入基线上核 ABI 与服务依赖，再连通只读文件、描述符、子进程和固定登记入口。待同一组样本可复现后再比较现代宿主适配。

## 2026-12-24 · Process boundaries / 进程边界

[The file and image review](devlog/2026-12-24-file-service.md) identifies two priorities. Test framed replies within the kernel queue limit and bound the wait for a lost decoder callback. Then compare host input adapters using the same 24-byte records.

先验证符合队列上限的分帧响应与解码回调缺失时的有界等待，再用相同的 24 字节记录比对宿主输入适配。

## 2026-12-24 · File selection and service recovery / 文件选择与服务恢复

[Independent worker results](devlog/2026-12-24-independent-workers.md) support a next step of connecting read-only directory selection to bounded name-based decoding. Check notification errors and deadline ties before relying on the service under failure. Compare generated event streams with a local window adapter.

下一步将受控目录中的只读选择接入短名解码，验证通知失败与计时器同时完成的处理，并用相同事件序列对照本地窗口适配。

## 2026-12-24 · Service identity and recovery / 服务身份与恢复

The [read-only selection experiment](devlog/2026-12-24-directory-selection.md) reached the home view. Next, verify the image worker in that same session, reconcile file-close counters, test request identity across sequence rollover and check real window coordinates.

只读目录选择已接入主页。下一步在同一会话核验新图片服务，核对文件关闭计数，测试跨序号边界的请求身份和真实窗口坐标。

## 2026-12-25 · Reopen files from home / 从主页重新打开文件

Connect the [document viewer and two-generation service](devlog/2026-12-25-document-sessions.md) in one session. Check page selection, focus, rejection of late replies, resource recovery and switching between documents and images.

在同一会话中接通文档列表和两代服务，核对页码与焦点、迟到应答拒绝、资源回收和图文切换。

## 2026-12-25 · Keep the user's place / 保留用户操作位置

Extend the [read-only handoff](devlog/2026-12-25-file-handoff.md) to document and image switching. Check focus after failures and track each outstanding request through shutdown. Trace settings flush and volume shutdown before testing persistence.

在只读交接上整合图文切换，核对失败后的焦点与退出时每个待决请求的去向。先梳理配置刷盘和卷关闭顺序，再验证持久化。

## 2026-12-25 · Viewer integration / 查看器集成

Connect the new file browser to both viewers. Check the selected file after a decoding failure and trace each outstanding request to completion. Establish the shutdown and flush order before extending the [restart experiment](devlog/2026-12-25-image-handoff-and-restart.md).

将新文件浏览器接入两个查看器，检查解码失败后的选中项，追踪每个待决请求的终态。扩展跨启动实验前先查明关闭和刷盘顺序。

## 2026-12-26 · Sustained use / 连续使用

Build on the [combined session](devlog/2026-12-26-image-and-document-session.md) with bounded cancellation and repeated switching. Check delayed host input after window retirement. Verify volume geometry before converting byte offsets to narrower fields.

在同次启动切换基础上验证有界取消和重复切换。检查旧窗口退役后的延迟输入。将字节偏移写入较窄字段前先验证卷几何。

### After the [two-page reading test](devlog/2026-12-26-document-selection.md) / 跨页选读之后

Check that the browser and reader agree on file support. Measure pending reads during a return or exit before making responsiveness claims.

下一步核对浏览器与阅读器的支持范围，并测量请求尚未完成时返回和退出的实际行为。

## 2026-12-27 · Turning a page / 正文翻页

After the [single-page study](devlog/2026-12-27-document-layout.md), check a short four-line document across two pages. Verify that returning to the first page preserves the file selection without a second read. Track longer transfers separately.

单页正文通过后，先用四行短文验证两页往返，核对回到首页时保留文件选择且没有重复读取。较长文本传输单独跟踪。

## 2026-12-27 · After the first page turn / 翻页之后

The [four-line study](devlog/2026-12-27-page-turns.md) now covers the first page, the last page and the return. Next, follow one longer document through the existing service, from read completion to publication. Keep the selected file and page visible after returning from the viewer.

四行短文已完成首页、末页和返回。下一步沿现有服务跟踪较长文档从读取完成到正文发布的过程，核对查看器返回后列表页与选中项。

## 2026-12-28 · Two open questions / 两项待查问题

Compare the requested display width, framebuffer row pitch and captured row length. Trace the same long document through the original service and verify the received bytes before checking the first page. [Current measurements](devlog/2026-12-28-local-reader.md)

先核对显示宽度、帧缓冲步幅与截图每行长度。另沿原服务跟踪同一份长文，待接收字节与源文件转换结果吻合后再核对首页。

## Return to the same page

Connect the portable menu to a reader in an offscreen host application. Record the selected document, list page and text position before opening another view. Check the same values after returning and resizing. Separately, compare the output of the longer service request with its converted input before testing display. [Current evidence](CHANGELOG.md#reader-and-menu-measurements)

先在离屏宿主应用里接通菜单与阅读器，记录选中文档、列表页和正文位置，核对切换视图、返回和改变尺寸后的状态。原服务长文路径另按请求核对转码结果与接收内容，交付一致后再验画面。

## Reading across views

The next guest milestone is a complete normal delivery of the longer text, including receipt, a readable page, return to the list and a clean exit. On the host, the next step is to verify the visible selection and focus as the reader returns to the list. Keep platform checks separate.

下一步分别验证客体长文的正常交付、可读正文、列表回程与退出，以及宿主可见窗口返回列表时的选中项和焦点。各平台按实际构建与运行情况单列。

## Reopening a saved page

Use the same document identifier and UTF-16 position to compare a list selection, a reopened page and its exported pixels. The [relocated package check](CHANGELOG.md#reading-across-hosts) now covers ARM64 Linux. Track visible-window tests and guest document delivery separately.

用同一文档标识和 UTF-16 位置核对列表选择、再次打开的页面和导出图像。[安装包移位验证](CHANGELOG.md#reading-across-hosts)现已覆盖 ARM64 Linux。可见窗口交互与客体长文交付分别验收。

## Continue reading across sessions

The [host reader](CHANGELOG.md#reading-across-hosts) can suspend a page while showing a picture. Next, connect the document list, recent items and picture viewer in one minimal client. Close the view, create a new one and reopen the same passage from an in-memory record. Check title, version, text position and pixels after a rename. Track restart persistence, foreground interaction and Symbian service delivery separately.

[宿主阅读器](CHANGELOG.md#reading-across-hosts)已能在看图时保留当前页。下一步把目录、最近阅读和图片预览接入一个最小客户端。关闭视图再新建，用内存记录回到同一段落，文件改名后核对标题、版本、文字位置和像素。跨启动保存、前台交互与 Symbian 服务交付分别验收。

## From the reader to the native file list / 从独立阅读器接回原生文件列表

The [native reader](CHANGELOG.md#native-reading-session) now keeps two positions in one process. Next, follow an existing file selection into the reader, verify the first page and the return to the selected row, and check resource release on exit. Test the legacy long-text service separately. A capture with matching width and row length is still needed for full-frame comparisons.

[原生阅读器](CHANGELOG.md#native-reading-session)已在同一进程内保留两个阅读位置。下一步从现有文件列表打开文档，核对第一页、返回时的选中行和退出时的资源释放。旧服务的长文交付单独验收。整帧对照还需取得声明宽度与实际行长相符的截图。

## Reading across processes / 跨进程阅读

[Reading from the file list](CHANGELOG.md#native-file-list) works within one process. The next milestone is to deliver a longer document through the separate text service, verify every page and return to the selected row after a clean exit. Reading positions across restarts and standard full-screen captures remain unverified.

[文件列表内阅读](CHANGELOG.md#native-file-list)已在同一进程中完成。接下来要通过独立正文服务交付长文，逐页核实内容，确认阅读器正常退出并返回所选行。跨启动续读和标准整屏截图仍待验证。

## From separate sessions to one workflow / 从独立会话走向连续操作

The [two recorded sessions](CHANGELOG.md#native-mixed-reading) establish separate results for text delivery and mixed browsing. Next, open a document through the text service from the mixed list, switch to an image and return to the same document and page. Verify the selected item, the displayed content and resource release in one read-only session.

[两次会话](CHANGELOG.md#native-mixed-reading)分别验证了正文交付和图文浏览。下一步从混合列表经正文服务打开文档，切换到图片，再回到原文档和页码。在同一次只读会话中核对选中项、显示内容与资源释放。

## Empty documents and recovery / 空文档与错误恢复

The [combined reading session](CHANGELOG.md#multi-document-ipc) reached the page restoration goal above for three registered texts. Next, distinguish a successful empty read from a failed read. Check that an empty document opens on a blank page, that returning selects the correct row, and that a subsequent image error leaves the previous reading position intact.

[连续阅读实测](CHANGELOG.md#multi-document-ipc)已在三份登记样文范围内达到上一阶段的回位目标。下一步区分成功读到空文档与读取失败。验收时应看到空白页，返回后选中原行，随后发生图片解码错误也应保留之前的阅读位置。

## From the host prototype to the emulator / 从宿主试点到原生应用验证

[Two bookmarks and image recovery](CHANGELOG.md#two-bookmarks) now work together for the recorded samples. The next native milestone is to build the reading application with a small additional glyph set, then compare it with a variant that visually disables controls while a document is loading. Capture the rendered characters, the waiting state and the return to the file list. Empty documents still use a local path.

[两份书签和图片错误恢复](CHANGELOG.md#two-bookmarks)已在固定样例中共同通过验证。下一步先构建带有限新增字形的阅读应用，再与加载文档期间显示控件禁用状态的版本比较。验收应捕获实际字形、等待状态和返回文件列表的画面。空文档仍走本地路径。

### Verify the new builds / 验证新构建

Both [reader variants](CHANGELOG.md#document-versions) now build. The next milestone is to observe actual glyphs, input availability while a document loads, and the return to the file list during read-only emulator runs. Linker warnings and the use of prebuilt Rust objects remain open build issues.

[两版阅读器](CHANGELOG.md#document-versions)均已构建。下一步在只读模拟器会话中核对实际字形、文档加载期间的输入状态和返回列表的行为。链接警告和 Rust 对象的源级复编仍待处理。

## Reading position and focus / 阅读位置与焦点

The [host handoff](CHANGELOG.md#reading-handoff) gives us four reference positions. In a read-only target session, check what the reader shows while loading, which inputs survive a focus change, and whether returning to the list preserves the selected document. Verify delivery to a separate reader process and a clean exit before reporting native handoff.

[宿主交接测试](CHANGELOG.md#reading-handoff)提供了四个阅读位置基准。下一步在只读目标会话中观察加载画面、失焦前后按键和指针事件的顺序，以及返回列表后选中文档是否正确。原生跨进程续读需要独立验证接收、恢复阅读位置和正常退出。
