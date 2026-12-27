# One read, two pages
## 一次读取，两页正文

2026-12-27 · [Guest sessions / 客体会话](../../results/system-reconstruction/system-ui/page-turns-2026-12-27.tsv) · [Host comparison / 宿主对照](../../results/source-reimplementation/host-tools/page-turns-2026-12-27.tsv)

A four-line text fit on two pages in the ARM32 reader. The first page showed three lines, the next page one. Moving forward and back produced one file request in total. The response carried 23 UTF-16 units in two frames. We checked the text samples and navigation buttons against the generated input. The page number of the file list stayed separate from the page being read.

ARM32 阅读器把四行短文分成两页，首页三行，末页一行。前进并返回首页的全过程只提交了一次文件请求，两帧交付了 23 个 UTF-16 代码单元。我们按自造样本核对了正文采样点和翻页按钮。列表页与正文页分别记录。

## Four returns in one boot / 同一次启动，四次返回

In a second read-only QEMU session, one browser opened an image, then the document, and repeated that pair. Each image contained 4,096 pixels. Each document round included a trip to the last page and back. After each child exited, focus and the selected item returned to the browser. The recorded open and close counts progressed together from 2 to 8. The session finished with no recorded block writes or flushes.

在另一次 QEMU 只读会话中，同一个浏览器依次打开图片、短文、图片、短文。每幅图有 4,096 个像素，两次阅读均完成末页往返。每个子程序退出后，浏览器都恢复焦点和选中项。记录到的累计打开与关闭数从 2 对同步增加到 8 对，块写入与刷新均为零。

The reader and service currently support two document sessions in this flow. A separate attempt stopped at the second document’s first page because the observer expected the first session number again. A third round remains unverified. A longer 91-byte sample still has no successful delivery through that service.

这条路径中的阅读器与服务目前支持两次文档会话。另一次试验的观察程序仍期望第一轮编号，在第二次正文首屏停下。第三轮尚未验证。原服务也仍未成功交付另一份 91 字节样本。

## Five files through a separate program / 独立程序读取五个文件

A separate ARM32 program read five generated UTF-16LE files and recorded 78 results covering file reads, line and page ranges, moves, projected text rows, returns and closes. Both recorded guest runs matched the same host reference. In the later run, the shell immediately reported status zero. We have no direct record of the kernel’s exit type and reason. The output describes text rows, with a fallback for unsupported glyphs. This path uses direct file reads and leaves the longer service transfer open.

独立 ARM32 程序直接读取五份自造 UTF-16LE 文件，记录读取、行页区间、翻页、正文投影、回位与关闭共 78 项。两次客体输出都与宿主参考逐项一致。后一次由命令行立即读回状态 0，内核退出类型和原因缺少直接记录。正文投影使用占位字符处理缺少的字形。原服务的较长文本传输仍需独立验收。

## Reading the controls before drawing / 绘制前读取导航状态

On macOS, four transitions exposed stale Home button visibility until the next draw. The revised controller synchronizes navigation when queried. All 20 state checks now agree before and after drawing, and all 19 captured frames match the earlier reference. This was an offscreen check using programmatic actions. A separate two-reader comparison matched all 22 body crops but differed from its saved full frames. The cause is open.

在 macOS 上，打开和关闭图片或正文时共出现四次 Home 按钮可见状态滞后。修订后的控制器在查询时同步导航。20 个状态的绘制前后结果一致，19 帧均与先前参考相同。操作采用程序化离屏调用。另一次双阅读器对照的 22 个正文裁切全部吻合，完整画面摘要存在差异，原因待查。

The study covers generated files in an emulator and host memory. Live windows, physical input, Windows and Android remain untested. [Sources and scope](../governance/PROVENANCE.md)

本研究覆盖模拟器与宿主内存中的自造文件。真实窗口、实体输入、Windows 和 Android 仍待验证。[来源与范围](../governance/PROVENANCE.md)
