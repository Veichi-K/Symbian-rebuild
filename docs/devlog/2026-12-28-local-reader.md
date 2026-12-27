# When a page fits but the capture does not
## 正文对得上，截图尺寸为何仍待查

2026-12-28 · [Guest measurements / 客体测量](../../results/system-reconstruction/system-ui/local-reader-2026-12-28.tsv) · [Host measurements / 宿主测量](../../results/source-reimplementation/host-tools/local-reader-2026-12-28.tsv)

A standalone ARM32 reader opened a 91-byte UTF-8 document in a read-only emulator session. The first page held three rows and the second held two. Moving back restored the first page. The application's read counter advanced once per selection and stayed at four after all four files had been opened.

在一次只读模拟器会话中，独立 ARM32 阅读器打开了 91 字节的 UTF-8 文档。首页显示三行，第二页两行，返回后首页内容一致。每次选文时应用读取计数增加一次，四份文档共四次，翻页期间计数保持不变。

### What the reader established / 阅读结果

The app reads directly from a file, calls the Rust converter and layout routines, and passes the projected rows to the C++ drawing code. An independent calculation from the input bytes reproduced the line and page ranges. At 44 columns and three rows per page the two longer examples each used two pages. Characters missing from the bitmap font used a fallback mark. The earlier service transfer of the longer file still has no successful delivery on record.

应用直接读文件，调用 Rust 转码和排版组件，再由 C++ 绘制投影后的行。根据输入字节独立复算，行页范围吻合。按每行 44 列、每页三行，短文和长文各占两页。字形表缺少的字符用占位符显示。原有服务传送长文的问题仍未解决。

### Why the capture is still open / 截图为何仍待验

The initial state and 14 input actions matched the expected sequence. Each of the 14 captured P6 files declared 539 × 1079 pixels but carried 3,237 extra bytes. For the nine reading views we reconstructed a 352 × 36 text region from the expected rows and glyph masks. The declared width yielded 74,377 matches across 114,048 pixels. Interpreting each row as 540 RGB triples matched all 114,048. The second calculation diagnoses a possible row pitch discrepancy. It cannot establish the correct display width, the cause or the accuracy of the entire frame.

初始状态及 14 次操作符合预期。14 张 P6 截图均声明 539 × 1079 像素，载荷各多 3,237 字节。对九个正文画面，按预期行和字形掩码复算 352 × 36 的正文区域。采用声明宽度时，114,048 个像素中有 74,377 个匹配。按每行 540 个 RGB 三元组解释时全部吻合。这项对照提示按行取数可能存在偏差，尚无法确定正确显示宽度、原因或整帧质量。

### Host comparison / 宿主对照

On an ARM64 Mac, two offscreen reader instances followed the same 15 states. Their output matched the expected BGRA and RGBA bytes. A retained copy of the first page preserved its pixels after a page turn and again after the reader closed. Two PNG round trips matched the input pixels. The host used a different canvas and page layout. Live macOS windows, Windows, Android and physical devices remain untested.

在 ARM64 Mac 上，两个离屏阅读会话按相同的 15 个状态运行，BGRA 与 RGBA 字节均与预期一致。保留的首页图像在翻页与关闭后仍能读回相同像素，两张 PNG 解码后的像素也与原件一致。宿主使用不同画布和分页规则。macOS 实际窗口、Windows、Android 和真机仍待验证。

[Sources and scope / 来源与范围](../governance/PROVENANCE.md)
