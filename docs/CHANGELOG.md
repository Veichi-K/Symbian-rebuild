# Changelog / 变更日志

## 2026-12-24 — Independent workers and input

[Four measurement tables](devlog/2026-12-24-independent-workers.md) cover input, file reads, conversion, image decoding and application launches. Three incomplete runs remain excluded.

新增跨进程文件及图像服务、输入桥和统一主页的测量结果。三组未通过记录单列原因。

## 2026-12-24 — Read-only file and application tests

[Seven guest observations and one host layout study](devlog/2026-12-24-file-service.md) cover document recovery, normal image cleanup and local file requests. Cross-process file service remains unverified.

新增七组客体记录和一项宿主布局研究。双进程文件服务仍待通过。

## 2026-12-24 — Character and process integration

[Published nine observations](devlog/2026-12-24-integration.md) with separate original and replay verdicts for the held-key experiment. No additional code or firmware was distributed.

增加四个模块的测量表，说明独立程序、重放修正与共享页边界。

## 2026-12-23 — Native guest measurements

Published [19 observations across six modules](../results/) and the [review method](devlog/2026-12-23-native-apps.md). The release separates successful paths, expected refusals and unverified capabilities. No new software or images were released.

新增六个模块的测量表与复核记录，区分正常路径、预期拒绝和未验范围。未新增源码或镜像。

## 2026-12-22 — Initial curated research publication

- Added bilingual [development history](HISTORY.md), [architecture](ARCHITECTURE.md) and [roadmap](ROADMAP.md).
- Published four retrospective development records, the historical native CONE screenshot, and an accepted E32 strict-format validator source snapshot with synthetic tests.
- Checked all original source hashes against the historical acceptance certificate; reran 19 synthetic cases successfully.
- Retained private materials and excluded proprietary images, SDK, corpus and internal logs.
- Not a system distribution or stable release.

Historical dates in development records identify the underlying research, not the dates of public Git commits.

## 2026-12-22 — Governance setup

- Added component-level license policy and standard text library; candidate assignments remain explicit-review decisions.
- Added upstream revision references, provenance ledger, acknowledgements and contribution/security/disclaimer guidance.
- Documented the private-to-public release workflow; no upstream fork or outreach was performed.

## 2026-12-22 — Explicit independent-material license grants

- Approved Apache-2.0 for the eleven listed E32 validator code/test files and CC BY 4.0 for the specified original textual documentation.
- Added the exact scope, component LICENSE/NOTICE and attribution guidance. No source bytes or historic screenshot changed; upstream, third-party material, firmware and unlisted files are excluded.

## 2026-12-22 — 独立工具复核 / Independent tools

- 公开 [11 月工具的历史摘要与复核边界](devlog/2026-11-11-host-tools.md)。重跑公开 E32 测试，19 项通过。
- Published [historical tool measurements and a layout limitation](devlog/2026-11-11-host-tools.md). All 19 public E32 tests passed again.

## 2026-12-22 — 虚拟机验证 / Guest verification

- [八项复跑与八组历史观测](devlog/2026-12-22-guest-results.md)分列两个镜像，记录只读限制及服务失败。
- Published [eight repeat runs and eight archived observations](devlog/2026-12-22-guest-results.md) with image and disk identities, service failures and [component provenance](upstream/UPSTREAM.md). No code or system images were added.

## 2026-12-22 — BAFL 只读增补 / Additional BAFL run

- 在首批八次复跑后，补记签名、数值、压缩 Unicode 和缺失相对 ID 的真实读回。
- Added a [separate guest run](devlog/2026-12-22-guest-results.md) for resource signatures, numeric fields, compressed Unicode and a missing relative ID.

## 2026-12-24 · Directory selection / 目录选择

[Guest observations](devlog/2026-12-24-directory-selection.md) cover file selection, pending navigation, application recovery and service checks. Added four tables of measurements.

新增四份测量表，记录真实目录选择、待决导航、应用恢复与服务校验。

## 2026-12-25 · Document sessions / 文档会话

[File selection and worker sessions](devlog/2026-12-25-document-sessions.md) adds three tables covering 12 accepted runs. The home view and the two-generation service were tested separately.

新增三份测量表，覆盖 12 组通过复核的运行。主页选择与两代服务分别验证。

## 2026-12-25 · File handoff and settings / 文件交接与配置服务

[Eight guest runs](devlog/2026-12-25-file-handoff.md) cover opening a selected file, restoring its location, normal worker exits and a separate same-boot settings check.

新增八组客体测量，覆盖打开所选文件、返回原位置、工作进程正常退出及单独的同次启动配置读回。

## 2026-12-25 · Settings across boots / 跨启动配置

[Ten observations](devlog/2026-12-25-image-handoff-and-restart.md) cover settings after a normal host exit, read-only block I/O, normal worker exits and separate viewer paths.

十组观测覆盖宿主正常退出后的配置读回、只读块设备、工作进程正常退出和独立查看器路径。

## 2026-12-26 · Image and document session / 同次启动图文会话

[Four read-only runs](devlog/2026-12-26-image-and-document-session.md) cover the image service, recovery from a damaged file, document selection and one combined session.

四次只读实测覆盖图像服务、损坏文件报错后恢复、文档选择与同次启动切换。

## 2026-12-26 · Reader selection / 文档选择

[Five completed runs](devlog/2026-12-26-document-selection.md) include image recovery, two combined builds and a two-page document list that marks unavailable entries.

五次完成的只读实测覆盖图片报错后恢复、两个版本的图文联测和跨页文档选择。

## 2026-12-27 · Document layout / 正文排版

[Two guest sessions and a host study](devlog/2026-12-27-document-layout.md) cover support hints, single-page text and reading position after resizing.

新增两次客体会话和一项宿主研究，覆盖文件支持提示、单页正文与尺寸切换后的阅读位置。

## 2026-12-27 · Page turns and file selection / 正文翻页与列表回位

[Guest and host measurements](devlog/2026-12-27-page-turns.md) cover a two-page document, two rounds of opening images and text, and a separate five-file layout study.

新增短文两页往返、两轮图文切换与独立五文件排版对照。

## 2026-12-28 · Local text reader / 独立正文阅读器

[Four generated files](devlog/2026-12-28-local-reader.md) cover direct reads, conversion, page turns and return to the list. The note records a mismatch between capture dimensions and payload length.

四份自造文件覆盖直接读取、转码、翻页与返回列表。测量说明单列了截图尺寸与载荷长度的差异。

## Reader and menu measurements

2026-12-28 · 双页目录、阅读位置与键盘导航

A standalone ARM32 reader listed seven generated text files on two pages. Four selections produced four reads in the application. Returning from a document restored the list page. In a separate launcher session, ten keystrokes and two taps opened two existing applications and returned to the menu. The new reader entry still shows a preview.

独立 ARM32 阅读器将七份自造文本分成两页。四次选文对应四次应用读取，退出正文后回到原列表页。另一轮启动器测试通过十次按键和两次触控打开两个既有应用，并分别返回目录。新增阅读器入口仍停留在预览。

| Observation / 观察项 | Result / 结果 |
|---|---|
| Read-only emulator sessions / 只读模拟器会话 | 9 runs · 699 block reads · 11,022,336 bytes · 0 block writes |
| Standalone reader / 独立阅读器 | 91 bytes on 2 pages · 71 bytes on 4 pages, separate fixtures |
| File service / 文件服务 | 23 UTF-8 bytes → 23 UTF-16 units → 46 bytes delivered |
| Captured rows / 截图行 | 79 P6 files · 539 × 1079 · 1,617 active bytes in 1,620 bytes per row |
| Sampled body and menu pixels / 正文与菜单抽查像素 | 388,193 of 608,896 at 1,617 bytes per row · 608,896 at 1,620 |
| Host menu library / 宿主菜单库 | 3 C functions · 6 relocated files · 16 checks per consumer path |

The earlier service transfer of the 91-byte file remains unresolved. The standalone reader accessed files directly. Capture comparisons cover selected regions. A host exporter wrote the active bytes of each row correctly in memory. The emulator exporter and full display still need verification. On an ARM64 Mac a relocated static library passed both default and named-component lookup. Visible desktop windows and mobile hardware remain untested.

原服务传送 91 字节长文的问题仍未解决。独立阅读器走直接读文件路径。截图仅核对选定区域，宿主导出工具已在内存中逐行写出有效字节，模拟器导出器及整屏显示仍待验证。ARM64 Mac 上移位后的静态库通过默认查找和指定组件查找。可见桌面窗口和移动硬件尚未测试。

[Provenance / 来源](governance/PROVENANCE.md#reader-navigation) · [Next steps / 下一步](ROADMAP.md#return-to-the-same-page)

## Host reading and delivery

2026-12-29 · Two synthetic UTF-8 texts followed the same conversion rule. The read-only guest file service and the independent Mac reader took different paths.

| Sample / 样例 | UTF-16LE | Guest file service / 客体文件服务 | Mac host / 宿主 · 152 × 160 |
| --- | ---: | --- | --- |
| 23 bytes | 46 bytes | Delivery confirmed, both pages visited / 已交付并浏览两页 | 4 pages / 页 |
| 91 bytes | 182 bytes | Read and converted, zero body frames returned / 已读并转码，返回正文帧为零 | 10 pages / 页 |

The Mac test opened the converted fixtures locally. After a round trip through the file list and Home, it recovered the selected file and the reading position. The hidden window test compared 28 RGB frames with reference bytes across 14 distinct pages. It exercised button actions programmatically. Visible interaction and other desktop or mobile platforms remain untested.

两份自造文件在不同画布上分页数不同。Mac 直接读取已转换的样例，经文件列表返回首页后，可恢复所选文件及阅读页。隐藏窗口用程序调用按钮，逐字核对 14 个不同页面的 28 帧 RGB。客体长文仍缺交付和正常退出证据。可见窗口与真实键鼠操作待测。

## Portable page export

2026-12-29 · Can a reader save the same page after its installation and document folders move? We moved a Mac ARM64 command-line reader, reversed the order of the document mappings and compared its output with saved results from an earlier Linux ARM64 run.

| Measurement / 测量 | Result / 结果 |
| --- | --- |
| Existing reading sequence / 原有阅读流程 | 164 actions, 84 RGB frames / 164 次操作，84 帧 |
| Sequence with page export / 含导出的流程 | 200 actions, 60 files / 200 次操作，60 个文件 |
| Complete P6 files compared / 整文件逐字节比较 | 60 of 60 matched across seven reference pages / 七个参考页，60 份全部一致 |
| No file written / 未写入 | 16 attempts on the list and 8 requests for existing names / 列表页 16 次，同名文件 8 次 |

Each 152 × 160 page has 72,960 RGB bytes. The comparison included the P6 header. For example, after returning from page two of the long sample and reopening it, the reader restored the UTF-16 offset of 12. The Mac package also passed independent C and C++ consumer tests after relocation. The archived Linux build used a manual compiler invocation. Linux CMake installation, visible windows and physical input remain untested.

将 Mac ARM64 命令行阅读器与样例目录搬迁，反转配置顺序，仍能回到长文第二页，起点为第 12 个 UTF-16 单元偏移。每帧含 72,960 字节 RGB，比较覆盖 P6 文件头和全部像素。这次复用了 Linux ARM64 手工构建的历史输出。Mac 端独立 C 与 C++ 调用已验证，Linux 的 CMake 安装、可见窗口与真实输入仍待测。客体长文交付状态未变。

## Independent reading positions

2026-12-30 · Two independent sessions opened the same synthetic document on an ARM64 Mac. One reader turned to page two, switched list pages and reopened the document. The other stayed on page one. Closing the first session left the second reader on its original page.

| Check / 检查 | First session / 会话一 | Second session / 会话二 |
| --- | ---: | ---: |
| Page / 当前页 | 2 of 10 | 1 of 10 |
| UTF-16 offset / 起始偏移 | 12 | 0 |

The command-line and in-memory Mac views agreed on 136 bookmark observations across eight runs. A separate hidden-window check used programmatic button actions. All 96 comparisons after switching from original size to fit and back reproduced the same bitmap at the chosen render scale. These checks cover in-memory state. Reopening a new session starts a fresh reading history.

在 ARM64 Mac 上，两个会话打开同一份自造长文。第一个会话跨列表页返回后仍停在正文第二页，关闭它也没有改变另一个会话的阅读位置。八组运行中，命令行与 Mac 离屏界面的 136 条书签观察一致。独立的离屏图像测试在三种指定比例下由原图切到适配再恢复，96 次位图对照全部一致。隐藏窗口仅通过程序调用控件。实体键盘、可见窗口、跨进程保存和客体长文交付仍待验证。

<a id="resume-after-reordering"></a>
## 2026-12-30 · Resuming a document after the list changes / 文件重排后接着读

A file moved from the second list page to the first when two other files were renamed. An earlier reader searched only the old page. The Mac reader now treats that page as a hint and looks up the document by its stable identifier. After a round trip through both lists, it reopened the same third page of text at UTF-16 offset 16. All 72,960 RGB bytes matched the original page.

The caller keeps the bookmark in memory and supplies the document version. When the version changes, selecting that document starts it on page one, even if the window already remembers page two. Selecting another file leaves the restart pending. These checks used programmatic actions in hidden windows. Saving across process restarts and visible keyboard navigation remain open.

A separate comparison used the existing host SDK. We compared 74 buffers from two Mac ARM64 builds with saved Debian ARM64 outputs. All bytes matched, including the padding in 56 four-channel buffers. This measurement covers the common SDK. The new recovery controls were tested on Mac only.

两份文件改名后，另一个文档从列表第二页移到了第一页。旧版只在原页查找。现在阅读器按稳定标识找到它，在两种目录顺序之间往返后仍打开正文第三页，UTF-16 偏移为 16，72,960 字节 RGB 与原页一致。

书签由调用方保存在内存中，文档版本也由调用方提供。窗口曾停在第二页时，换版后首次选择该文档会从首页开始。先读其他文档不会消除这次提示。测试通过程序调用隐藏窗口控件完成，跨进程保存和前台键盘操作仍待验证。

另用既有宿主 SDK 对照两种 Mac ARM64 构建与 Debian ARM64 留存的 74 份缓冲，所有字节一致，包括 56 份四通道缓冲的行尾填充。新增续读功能仅在 Mac 验证。

<a id="reading-across-hosts"></a>
## 2026-12-31 · Switching from text to pictures and back / 看图后回到原来的段落

Two hidden Mac windows opened the same sample text at different positions. In one window we changed the reading width, viewed a BMP and a PNG, then returned to the text. The reader kept its UTF-16 offset of 81 and reproduced the whole page buffer. The second window stayed at offset 162. The test invoked the controls programmatically. Visible interaction and saving progress across launches remain untested.

An independent C11 caller exposed a packaging error. The installed headers declared two bookmark functions that the library omitted. After adding their existing implementation, we moved the installation and built fresh callers on ARM64 macOS and Debian. A renamed file moved between list pages and reopened at offset 12. Its new title changed the pixels, so we compared it with a direct open under the new name. The two frames matched. Restoring the old name reproduced the original frame.

The C++17 caller also reproduced nine page buffers and three state tables on both hosts in regular and instrumented builds. These are host measurements. Delivery of a long document by the original Symbian service remains unconfirmed.

两扇隐藏的 Mac 窗口打开同一篇样文，停在不同段落。第一扇窗调整阅读宽度，查看 BMP 和 PNG 后回到正文，UTF-16 偏移仍为 81，整页像素与切换前一致。第二扇窗一直停在偏移 162。测试由程序调用控件，前台交互与跨启动保存进度仍待验证。

独立 C11 调用方发现安装头声明的两个书签函数没有编入库。补入已有实现后，我们在 ARM64 版 macOS 和 Debian 上搬移安装目录，重新构建调用方。文件改名后移到另一列表页，重新打开仍停在偏移 12。标题变化会改变像素，因此我们将恢复结果与直接打开新文件名的同页比较，两帧完全一致。恢复旧名后，整页又与原帧一致。

两个宿主的普通构建和插桩构建中，C++17 调用方输出的九份页面缓冲、三份状态表也逐一匹配。原 Symbian 服务能否完整交付长文仍待验证。

<a id="native-reading-session"></a>
## 2026-12-31 · Returning to a page in a native app / 原生应用如何回到上次读到的位置

In a read-only QEMU session, a standalone ARM32 Symbian application read four small documents once each. After visiting the multilingual and empty samples, it reopened the longer and shorter texts at UTF-16 offsets 67 and 19. Moving back a page in the longer text changed its next opening position to 0. No disk writes were observed. This tests memory within one process. Delivery through the older service and persistence across restarts remain open.

The capture header says 539 pixels per row. The payload occupies 540 RGB triples per row. Across 12 text views, the declared width gave 97,469 matching pixels out of 152,064 in the text area. Using the observed row spacing matched all 152,064. The original captures still have inconsistent headers. Unsupported characters use fallback marks.

Separately, closing a hidden Mac window while a document was absent from the list could drop its bookmark. The caller can now retain missing entries separately and check versions on restore. After relocating the host libraries, C11 and C++17 consumers on ARM64 macOS and Debian produced byte-identical output across 60 page buffers in regular and instrumented builds. Visible window interaction remains untested.

在 QEMU 只读会话中，独立 ARM32 Symbian 应用各读一次四篇自造样文。浏览多语言样文和空文后，长短文分别回到 UTF-16 偏移 67 和 19。把长文翻回前一页后，再次打开从 0 开始。没有观测到磁盘写入。进度保留在同一进程内，旧服务长文交付和重启后恢复仍待验证。

截图头声明每行 539 像素，实际数据每行占 540 个 RGB 三元组。按声明宽度读取，12 个正文区域合计 152,064 个像素中有 97,469 个符合预期。按实测行跨度读取，全部匹配。原始截图的头部仍有偏差，字形表未覆盖的字符显示为替代符。

另在 Mac 隐藏窗口中发现，文档暂时移出目录时关闭窗口，可能丢失该文档的书签。现在调用方可以单独保留缺项，恢复前核对版本。安装目录搬移后，ARM64 macOS 与 Debian 的 C11、C++17 调用方在普通及插桩构建中共生成 60 对逐字节相同的页面缓冲。可见窗口交互仍待实测。

<a id="native-file-list"></a>
## 2026-12-31 · Four documents in the file browser / 在文件浏览器里阅读四份文档

In a recorded read-only QEMU session, the same ARM32 Symbian app displayed a file list and opened four sample documents. The list sorted the names differently from the standalone reader. Looking up each name by its stable ID kept both reading positions intact. After visiting the multilingual and empty samples, the long and short documents reopened at UTF-16 offsets 67 and 19. All six returns led back to the expected rows. The app exited normally without a disk write.

We reconstructed the 480 × 704 app window from the sample texts and drawing rules. Across 19 captures, all 6,420,480 pixels matched when each row occupied 540 RGB triples. Using the declared width of 539 produced 1,362,115 mismatches. The capture format remains an open issue. Unsupported glyphs still display as question marks.

一次只读 QEMU 会话记录显示，同一个 ARM32 Symbian 应用可以列出并打开四份样文。文件列表与独立阅读器的排序不同。应用按文件名找到稳定标识，分别保存阅读位置。浏览多语言样文和空文后，长短文重新打开时分别回到 UTF-16 偏移 67 和 19。六次返回均回到对应行，应用正常退出，未观测到磁盘写入。

我们根据样文和绘制规则重建了 480 × 704 的应用窗口。按实际每行 540 个 RGB 三元组读取，19 帧共 6,420,480 个像素全部匹配。按图像头声明的 539 像素读取，1,362,115 个像素不符。截图格式仍待修正，缺失字形仍显示为问号。

<a id="native-mixed-reading"></a>
## 2027-01-01 — Reading text and images in one folder / 同目录图文阅读

In one read-only emulator session, the file list held four sample documents and three image files. After the decoder reported an error on a damaged BMP, the reader returned to the selected row and opened a valid BMP again. The two BMP views and one PNG view matched all 371,424 pixels computed from the original samples. An earlier run had stopped because a background check sampled the image itself. The check now uses the drawn rectangle.

在一次只读模拟器会话中，文件列表包含四份样文和三个图像文件。损坏的 BMP 触发解码错误后，阅读器回到原选中行，并能再次打开正常 BMP。两次 BMP 和一次 PNG 的显示区域共 371,424 个像素，均与按原样图计算的像素一致。此前一次运行因背景检查取到了图内像素而中止。修订后的检查根据实际绘制矩形选点。

In a separate run, the text service delivered a 91-byte sample as 182 bytes of UTF-16LE in six frames after one retry. The reader displayed both pages, returned to the list and exited normally. This single observation leaves timing under other conditions open. Both tests used project-created files. Physical devices and reading positions across restarts remain untested.

在另一次独立运行中，正文服务将 91 字节样文转为 182 字节 UTF-16LE，重试一次后完成六帧交付。阅读器显示了两页正文，返回列表并正常退出。其他调度条件下的交付时限仍待验证。两项测试均使用项目自造文件，未测试真机或跨启动续读。

<a id="multi-document-ipc"></a>
## Returning to a page after switching documents / 切换文档后回到原页

In one read-only emulator session, the reader opened a long sample, a short sample and a Unicode sample through a separate text service. After viewing an image and reopening the long sample, the reader returned to page two. Its captured frame matched the earlier page byte for byte. Each of the four opens used a fresh service process. The reader exited normally and the disk recorded no writes.

在一次只读模拟器会话中，阅读器通过独立正文服务依次打开长文、短文和 Unicode 样文。查看图片后重开长文，阅读器回到第二页，截图与先前该页逐字节一致。四次打开各使用一个新的服务进程。阅读器正常退出，磁盘写入计数为零。

We compared the entire 480 × 704 application area in 15 captures against the expected layout and pixels for these project-created samples. All 5,068,800 pixels matched. The test used three registered document paths and placeholder glyphs for unsupported characters. Arbitrary folders, complete Unicode rendering, physical devices and restoration after a restart remain untested.

我们按自造样文和图片的预期布局，逐一核对 15 帧中 480 × 704 的应用区域，5,068,800 个像素全部一致。测试使用三条预先登记的文档路径，缺少的字形仍以替代符显示。任意目录、完整 Unicode 渲染、真机及跨启动续读均未验证。

<a id="two-bookmarks"></a>
## Two bookmarks and image error recovery / 双书签与图片错误恢复

In two read-only emulator sessions, the reader opened a long sample and a short one, turned to the second page of each, then reopened them in reverse order. The short sample resumed at UTF-16 offset 19 and the long sample at 67. In both sessions, each restored page matched its earlier capture byte for byte.

在两次只读模拟器会话中，阅读器先后将长文和短文翻至第二页，再按相反顺序打开。短文恢复到 UTF-16 单元偏移 19，长文恢复到 67。两次会话中，恢复后的页面截图都与各自先前的截图逐字节相同。

The first session included an empty document. The application displayed one blank page locally without starting a text service for it. In the second, a sample bitmap failed to decode. Returning to the list kept that file selected. A valid bitmap then opened normally, and both reading positions survived.

第一次会话还打开了一份空文档。应用在本地显示一个空白页，这一步没有启动正文服务。第二次会话中，一张样图解码失败，返回列表后仍选中该文件。随后另一张正常图片成功打开，两份文档的阅读位置也都保留了下来。

We checked the 480 × 704 application area in 28 captures against independently reconstructed pixels. All 9,461,760 pixels matched. These observations cover fixed samples within each session. Cross-restart persistence and physical devices remain untested.

我们独立重绘了 28 帧中 480 × 704 的应用区域，逐一核对的 9,461,760 个像素全部一致。结果仅覆盖固定样文在各次会话内的表现，跨启动保存和真机运行仍待验证。

<a id="document-versions"></a>
## Reading positions after a document changes / 文档换版后的阅读位置

The Mac preview now has a self-test for changing the sample directory while the reader is open. An unchanged document reopened at its saved position. When the long document changed version, the reader showed a notice and opened the new text on page one. A temporarily missing document kept its place through a handoff between processes. These checks used project-created files and no visible windows.

Mac 预览应用增加了阅读期间切换样例目录的自检。同版文档恢复到原来的位置。长文换版后，阅读器显示更新提示，从新版第一页打开。文档暂时缺失时，应用在进程交接中保留了原位置。测试使用项目自造文件，全程没有显示窗口。

We also built two ARM32 reader variants and the companion application twice on an Apple silicon Mac. Each pair of E32 files matched byte for byte. Four Rust object files came from earlier builds. The new binaries have yet to run in the emulator. In an offline comparison, an older screenshot differed from the expected rendering of five new glyphs at 174 pixels. The checker correctly rejected that screenshot as evidence for the new build.

我们还在 Apple 芯片 Mac 上分别构建了两版 ARM32 阅读器及配套应用，每版两次生成的 E32 文件逐字节一致。构建复用了四个已有 Rust 对象。新程序尚未在模拟器中运行。离线对照发现，旧截图与五个新增字形的预期画面相差 174 个像素，验收工具据此拒绝了旧截图。

<a id="reading-handoff"></a>
## Reading across processes on macOS / 在 macOS 进程间续读

One process passed four sample documents and their reading positions to a second process. The receiver reopened them in reverse order. The long and short samples returned to the second page at offsets 67 and 19 in UTF-16 code units. The Unicode and empty samples opened on page one. Both builds produced the same 263 bytes. A consistency check now rejects a record that claims multiple pages for empty text.

两个 Mac 进程交接了四篇样例正文和阅读位置。接收端逆序打开文档，长文和短文均回到第二页，从文首计的偏移分别为 67 和 19 个 UTF-16 码元。含多种字符的样例和空文均回到第一页。普通版与插桩版输出的 263 字节完全一致。编解码器现在会拒绝把空文标为多页的记录。

The test used fixed layout data. Separately, four ARM32 builds shared the same 199 imports. The latest reader executable matched across two fresh builds. Target execution, live focus changes and persistent bookmarks remain unverified.

宿主测试使用固定排版数据。另行核对的四版 ARM32 程序具有相同的 199 项导入，最新版两次重新构建的可执行文件逐字节相同。新程序的目标端运行、实际焦点切换和跨启动书签仍待验证。
