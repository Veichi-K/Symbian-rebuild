# Two pages of files, one page of text
## 文件列表有两页，打开的正文各占一页

2026-12-27 · [Guest measurements / 客体实测](../../results/system-reconstruction/system-ui/reading-2026-12-27.tsv) · [Host measurements / 宿主实测](../../results/source-reimplementation/host-tools/reading-2026-12-27.tsv)

The browser now marks the same unavailable entries as the reader. In each of two read-only QEMU sessions, we selected two unavailable files before opening a supported one. Both taps kept the browser on its list. Neither started the reader or sent a read request. The next tap started one reader, which displayed three short documents in sequence.

文件浏览器与阅读器现在对同一组文件显示不支持提示。两次 QEMU 只读会话都先点选两个不支持的文件。浏览器停留在列表，没有启动阅读器或发送读取请求。接着点选可读文件，启动的同一个阅读器先后显示了三份短文。

| Selection / 选读顺序 | List page / 列表页 | UTF-8 bytes / 原文所占字节 | UTF-16 units / 代码单元 | Response frames / 响应帧 |
|---|---|---:|---:|---:|
| 1 | First / 第一页 | 28 | 19 | 2 |
| 2 | Second / 第二页 | 12 | 12 | 1 |
| 3 | First / 第一页 | 49 | 38 | 3 |

The second build uses a Rust layout routine in the ARM32 reader. We checked 447 sampled positions across four body redraws against the fixture text and glyph shapes. The last document was drawn twice. All three documents fit on one page each. A separate longer sample did not reach the display stage and is excluded from the table. Page turns within a document remain unverified in the guest.

第二个版本把 Rust 排版函数接入 ARM32 阅读器。按样本文本和字形核对了四次正文绘制中的 447 个采样点。末篇绘制了两次，三份短文各自都能放在一页内。另一次较长样本未能交付到显示环节，未计入表格。客体内正文翻页仍待验证。

## Keeping a reading position / 改变尺寸后保留阅读位置

A separate C++ host reader tracks an offset in UTF-16 code units. An independent C caller selected a page, resized the canvas and returned to the original size. The page, offset and RGB bytes matched on all 117 routes across three layouts. A final empty line after a newline can share a page with the preceding text on a larger canvas.

独立的宿主阅读器用 UTF-16 代码单元索引记录阅读位置。C 调用程序在三种尺寸间切换后返回原尺寸。117 条路径的页码、阅读位置和 RGB 字节全部一致。换到较大的画布后，末尾换行形成的空行可以和前文显示在同一页。

The macOS SDK caller reproduced the saved output digest of a manual Linux ARM64 build with identical input order. The unified Linux build was not run. Three macOS composite views were drawn in memory using eight programmatic button actions. We tested no live windows, physical input, Windows or Android devices. The guest sessions used injected touches and generated documents. Neither run recorded an interaction during a pending read.

Mac SDK 按相同顺序处理样本，完整输出摘要与 Linux ARM64 手工构建的历史记录一致。Linux 统一构建尚未运行。Mac 端通过八次程序化按钮动作在内存中绘制了三幅组合视图。没有测试真实窗口、实体输入、Windows 或 Android 设备。客体使用自造文档与注入触摸，两次会话都没有记录到读取尚未完成时的前台操作。

[Project measurements and attribution / 来源与署名](../governance/PROVENANCE.md) · [Research catalogue / 研究目录](../../results/README.md)
