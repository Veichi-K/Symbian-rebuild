# Provenance ledger / 来源台账

Publication is organized by provenance, not by build success alone.

| Public material | Origin | Verification | License status |
|---|---|---|---|
| `docs/devlog/2026-10-22-SR-013.md` through `2026-10-29-SR-046.md` | Curated summaries of independent historical ARM32 work using historical Symbian/QEMU references | Original report SHA-256 values and scope in each record | Original listed text, CC BY 4.0; third-party rights excluded |
| `independent/e32-tooling/e32strict/` | Independently implemented Python E32 checker; WB-SRC-008 accepted 2026-11-18, source format facts verified against historical E32 layout | Original-source SHA-256 ledger, 19 synthetic tests on 2026-12-22; original 141-image corpus not supplied | Apache-2.0 for listed verified independent code and tests |
| `independent/cone-demo/sr046-native-cone.png` | Historical capture of own test program in real ARM QEMU guest; original S60-Reborn title | Screenshot identity documented in SR-046 | Published evidence; screenshot/font/other possible third-party rights not granted under CC BY 4.0 text license |
| `README.md`, `docs/upstream/SOURCES.md`, `docs/`, governance files | Project-authored curated documentation; links to separately owned third-party resources | Reviewed for references and boundaries | CC BY 4.0 for listed project-authored text |
| `LICENSES/*.txt` | Standard license text copies, pinned SPDX source | Canonical origins in LICENSES/README.md | Reference texts; not project-specific grants |
| `docs/upstream/UPSTREAMS.lock.tsv` | Verified upstream public commit references | Commit identities checked | Metadata only; not source archive or complete build lock |

Effective grants and explicit exclusions: [LICENSE-GRANTS.md](../../LICENSES/LICENSE-GRANTS.md).

Component-specific ledger: [E32 validator provenance](../../independent/e32-tooling/e32strict/PROVENANCE.md).

## For future releases / 后续登记要求

Each new asset should record: original module/author, historical task/date, source or reproducible recipe, original hash and release hash, upstream URL and fixed revision, modification summary, license identifier and retained notices, actual verification result, remaining limitations, public/private decision, and release commit. For downstream/derived files, include source availability and any required corresponding source information.

Never publish internal agent prompts, personal paths, recordings, private corpora, device identifiers, secrets or third-party binaries without authorization. Own compilation alone does not establish ownership of the input code.

## 2026-12-22 · 独立工具 / Independent tools

[SR-032, SR-033 and SR-068](../devlog/2026-11-11-host-tools.md) record original host-side measurements, acceptance hashes and December checks. The source and inputs remain excluded. The [license register](../../LICENSES/LICENSE-GRANTS.md) is unchanged.

本次只公布独立工具的验收摘要和测试事实。新增日志未列入已有授权，工具源码及输入未随附。

## 2026-12-22 · 上游路线 / Upstream-based experiments

[Guest measurements](../devlog/2026-12-22-guest-results.md) distinguish eight new runs from eight archived observations. [Component sources](../upstream/UPSTREAM.md) identify original authorship boundaries and adaptations. Images, raw captures, programs, patches and test data are excluded. Neither new development record is listed in the existing license grants.

两篇新日志只发布研究事实。上游实现与本项目改动分别登记，原始数据与代码不随附。已有软件及文字授权范围不变。

### BAFL 增补 / BAFL supplement

The [same-day supplement](../devlog/2026-12-22-guest-results.md) reports an additional read-only run on image B. It distinguishes an existing ROM resource from a synthetic resource compiled for the test. Neither resource nor the test program is distributed.

增补只列实测事实与哈希，区分 ROM 既有资源与自建测试资源，未增加授权。

## 2026-12-22 · Four historical independent source components

The maintainer separately approved Apache-2.0 for four verified source files. Original GPT-Codex contributions and the 2026-11-11 review are recorded by task identifier. Their original and released SHA-256 values are identical. They are organized in the [results catalogue](../../results/) with specific test scope and limitations. Original inputs, private acceptance records, newer guest binaries and other candidate materials are not distributed.

## 2026-12-23 · Native guest observations

The [six module tables](../../results/README.md) and [review notes](../devlog/2026-12-23-native-apps.md) publish original measurements. The clients used the [fixed build and kernel](../upstream/UPSTREAMS.lock.tsv). Input capability work was based on [virtio_input.cpp](https://github.com/NeoSymbian/kernel/blob/6bbd51cbbd4b2b326beeb49065fb71ebefb9e809/baseport/arm64/virt_assp/virtio_input.cpp). Local service observations used a diagnostic variant of [NeoNet](https://github.com/NeoSymbian/neohw/blob/360e3efa3c939a47a8c6137e63fb60ce1a0aaf56/symbian/neonet/src/lib.rs). Both source files carry Apache-2.0 identifiers. Neither the source nor the changes are included here. The [existing grants](../../LICENSES/LICENSE-GRANTS.md) are unchanged.

## 2026-12-24 · Bounded text and process probes

The [integration review](../devlog/2026-12-24-integration.md) and four tables contain measurements and technical notes. The [fixed upstream set](../upstream/UPSTREAMS.lock.tsv) supplies the build and kernel baseline. One input image incorporates the previously described virtio input adaptation. The Rust build used the target configuration and cached core and compiler builtins associated with [neohw](https://github.com/NeoSymbian/neohw/tree/360e3efa3c939a47a8c6137e63fb60ce1a0aaf56). No new redistribution grant covers these programs, fonts, inputs or test tooling.

本次仅发布测量事实和技术说明。相关程序、字形、输入和工具未增加分发授权。

## 2026-12-24 · File reads, launchers and host layout

The [review](../devlog/2026-12-24-file-service.md) reports project measurements on the [pinned build and kernel](../upstream/UPSTREAMS.lock.tsv), including the input variant described above. The queue bound comes from the fixed [message queue interface](https://github.com/NeoSymbian/kernel/blob/6bbd51cbbd4b2b326beeb49065fb71ebefb9e809/kernel/eka/include/e32msgqueue.h). The separate input fixture measures a proposed event format. The [license grants](../../LICENSES/LICENSE-GRANTS.md) are unchanged.

本次仅发布项目测量事实与研究说明。运行环境依赖 NeoSymbian，宿主事件格式为独立夹具。未发布程序、上游材料、日志、位图、字形、磁盘或固件，未扩展许可范围。

## 2026-12-24 · Independent worker measurements

The [worker review](../devlog/2026-12-24-independent-workers.md) describes project experiments on the [pinned NeoSymbian environment](../upstream/UPSTREAMS.lock.tsv) and the previously documented input adaptation. The new tables contain observations and hashes. The [existing grants](../../LICENSES/LICENSE-GRANTS.md) are unchanged.

新增内容限项目自有测量与说明。上游平台、原生接口及工具链保留原有归属。未新增源码、字形、图片样本、原始串口、磁盘或固件分发。

## 2026-12-24 · Directory and service observations

[Directory selection](../devlog/2026-12-24-directory-selection.md) records project-owned observations over the [existing platform](../upstream/UPSTREAMS.lock.tsv). The release adds measured facts and explanatory text. No new grants, binaries, sources, raw logs, images or firmware are included.

本次记录项目实验测量与说明。系统、接口及工具链沿用上游归属，不新增授权或分发源码、二进制、原始日志、镜像与固件。

## 2026-12-25 · File selection and worker sessions

[Reviewed observations](../devlog/2026-12-25-document-sessions.md) and [three tables](../../results/README.md) record the project's measurements on the [existing upstream platform](../upstream/UPSTREAMS.lock.tsv). The identifiers describe the tested inputs. The [existing grants](../../LICENSES/LICENSE-GRANTS.md) are unchanged. This update distributes no guest source, firmware, binaries, images, fonts or raw traces.

本次发布项目实测事实与研究说明。上游平台及工具归属保持不变。哈希用于标识测试输入，许可范围不变，未发布客体源码、固件、二进制、镜像、字形或原始日志。

## 2026-12-25 · File handoff and settings

[Reviewed observations](../devlog/2026-12-25-file-handoff.md) and [three tables](../../results/README.md) record the project's measurements on the [existing upstream platform](../upstream/UPSTREAMS.lock.tsv). The identifiers describe the tested inputs. The [existing grants](../../LICENSES/LICENSE-GRANTS.md) are unchanged. This update distributes no guest source, firmware, binaries, images, fonts or raw traces.

本次发布项目实测事实与研究说明。上游平台及工具归属保持不变。哈希用于标识测试输入，许可范围不变，未发布客体源码、固件、二进制、镜像、字形或原始日志。

## 2026-12-25 · Image handoff and restart

[Project observations](../devlog/2026-12-25-image-handoff-and-restart.md) and [four tables](../../results/README.md) describe measurements on the [existing NeoSymbian platform](../upstream/UPSTREAMS.lock.tsv), including a comparison of two derivative kernels. The [existing grants](../../LICENSES/LICENSE-GRANTS.md) are unchanged.

本次仅发布项目实测事实与研究说明，包括两个 NeoSymbian 衍生内核的对照。测试输入以摘要标识。授权范围不变，未发布客体源码、二进制、固件、镜像或原始日志。

## 2026-12-26 · Viewer lifecycle measurements

The [study](../devlog/2026-12-26-image-and-document-session.md) and [two tables](../../results/README.md) report project observations on the [existing platform](../upstream/UPSTREAMS.lock.tsv). The [existing grants](../../LICENSES/LICENSE-GRANTS.md) are unchanged.

本次增量仅含项目研究说明与测量事实。保留现有平台和工具归属，未发布源代码、测试素材、固件、二进制、磁盘或原始日志。

### 2026-12-26 · Selection measurements / 选读实测

The [report](../devlog/2026-12-26-document-selection.md) summarizes measurements from generated fixtures on the [existing platform](../upstream/UPSTREAMS.lock.tsv). The tables contain counts and observations only. No source, binaries, fonts, firmware or raw traces are included in this update. [License terms](../../LICENSE.md) remain unchanged.

本次新增自造样本的脱敏统计及观测说明。底层平台沿用既有来源和许可，未新增授权。

### 2026-12-27 · Reading position / 阅读位置

The [research note](../devlog/2026-12-27-document-layout.md) and two tables contain project observations only. The guest reader is a project adaptation on the [NeoSymbian platform](../upstream/UPSTREAMS.lock.tsv). The host reflow logic was written independently. The display experiments depend on existing glyphs and platform frameworks. This update includes no code, SDK, binaries, fonts, images or raw logs. [Existing grants](../../LICENSES/LICENSE-GRANTS.md) are unchanged.

本次发布限项目自有测量与说明。客体应用沿用既有平台，宿主重排逻辑独立编写，显示实验依赖既有字形及系统框架。保留原有许可，未新增许可指定。

### 2026-12-27 · Two-page reading / 双页阅读

The [study](../devlog/2026-12-27-page-turns.md) and its two tables report observations on generated samples. The guest programs use the [NeoSymbian platform](../upstream/UPSTREAMS.lock.tsv). The project wrote the text layout and host navigation logic. The display depends on existing glyphs and Apple frameworks. Publication covers the research note and aggregate measurements only. [License register](../../LICENSES/LICENSE-GRANTS.md)

本次只发布项目研究说明和自造样例的测量统计。客体使用既有平台，正文排版与宿主导航由项目编写。上游实现、字形、平台组件和测试介质均保留原有权属。

## 2026-12-28 · Local reader / 独立正文阅读器

The [research note](../devlog/2026-12-28-local-reader.md) and its two tables summarize project measurements of generated text. The independent reader uses the [NeoSymbian platform](../upstream/UPSTREAMS.lock.tsv), existing Symbian interfaces and a legacy font. Host measurements depend on Apple frameworks. This entry covers the original account and aggregate data only. [License register](../../LICENSES/LICENSE-GRANTS.md)

本次公开项目自行撰写的研究说明和统计。独立阅读器使用既有平台、系统接口和字形。上游代码、字体、平台组件、测试介质和原始图像均保留各自权属。

## Reader navigation

2026-12-28 · [Measurements / 测量记录](../CHANGELOG.md#reader-and-menu-measurements)

The guest results describe project adaptations on [NeoSymbian](../upstream/UPSTREAMS.lock.tsv) using existing Symbian interfaces and emulator facilities. The portable menu and row writer were developed independently for the project. This update publishes the contributors’ own account and aggregate measurements within the [existing text grant](../../LICENSES/LICENSE-GRANTS.md). The code, UI assets, captures, fonts, firmware and test media are excluded.

客体测量涉及基于 NeoSymbian 的项目适配、既有 Symbian 接口和模拟器。宿主菜单和逐行写出组件由项目独立开发。本次仅在既有文字授权范围内公开项目自行撰写的说明和统计，保留原署名与许可。

## Reading measurements

The [reading comparison](../CHANGELOG.md#host-reading-and-delivery) reports measurements on project-created text. The guest observations use the existing NeoSymbian-derived research environment. The separate host session and navigation work uses local macOS frameworks. This update adds project-authored text under the existing documentation grant. It distributes no application binaries, platform assets or guest sources.

[阅读对照](../CHANGELOG.md#host-reading-and-delivery)使用项目自造文本。客体观察依托既有 NeoSymbian 衍生研究环境，独立宿主会话与导航使用本机 macOS 框架。本次仅增补既有文档授权下的原创说明，未分发应用二进制、平台资源或客体源码。

## Page export measurements

The [page comparisons](../CHANGELOG.md#portable-page-export) use synthetic documents and an independent host reader. The Linux values come from saved output. The separate NeoSymbian-derived guest path supplies no pixels for this comparison. This entry covers the written observations only.

[页面比较](../CHANGELOG.md#portable-page-export)采用自造文本与独立宿主阅读器。Linux 数据来自保存的输出。NeoSymbian 衍生客体的交付结果单列，未用作像素依据。本次公开内容限测量说明。

## Reading positions and image restoration

The [reading-position observations](../CHANGELOG.md#independent-reading-positions) came from independent host code and synthetic text and image fixtures. The scale values were supplied to an offscreen renderer. Physical display density and guest interaction were outside the measurements. Only the written observations are published here.

[阅读位置与图像恢复记录](../CHANGELOG.md#independent-reading-positions)来自自研宿主组件和自造图文样例。离屏渲染使用指定的比例，未测物理屏幕密度或客体交互。此次公开内容仅含研究说明。

## Reading recovery and host pixel comparison

The [reading recovery note](../CHANGELOG.md#resume-after-reordering) describes independent host components tested with synthetic documents. The Mac tests produced new buffers. The Linux comparison used retained output from a separate run. The published contribution is the project’s written account under the [existing documentation grant](../../LICENSES/LICENSE-GRANTS.md). It includes no application sources, fonts, raw buffers or guest materials.

[续读记录](../CHANGELOG.md#resume-after-reordering)来自自研宿主组件与自造文档。Mac 重新生成缓冲，Linux 对照取自先前独立运行。本次按既有文档许可发布项目原创说明，未包含程序源码、字形、原始缓冲或客体材料。

## Reading position and picture previews

The [host measurements](../CHANGELOG.md#reading-across-hosts) use project-authored readers and synthetic text and images. Both ARM64 hosts ran fresh builds of the shared component. Only macOS ran the hidden window checks. This entry publishes original research text under the existing CC BY 4.0 grant. It includes no code, fixtures, fonts, buffers or guest software.

[宿主测试记录](../CHANGELOG.md#reading-across-hosts)来自项目自研阅读组件及自造图文。两个 ARM64 宿主均重新编译并运行共享组件，隐藏窗仅在 macOS 验证。本次依照既有 CC BY 4.0 授权发布原创研究文字，未包含代码、样本、字体、像素缓冲或客体软件。

## Native reading measurements / 原生阅读测量

The [session report](../CHANGELOG.md#native-reading-session) describes project-authored test texts, two matching builds of an ARM32 application and a reanalysis of one recorded emulator run. The host measurements came from separate builds. This release covers original explanatory text under the existing CC BY 4.0 grant. It contains no firmware, capture files, source package or third-party fonts.

[本次测量](../CHANGELOG.md#native-reading-session)使用项目自造样文、两次一致的 ARM32 应用构建及一次既有模拟器运行的复核结果。宿主测量来自独立构建。本次按既有 CC BY 4.0 授权发布项目原创说明，未附固件、截屏、源码包或第三方字体。

## File-list reading measurements / 文件列表阅读测量

The [file-list report](../CHANGELOG.md#native-file-list) uses project-authored samples and an independent review of a recorded read-only emulator session. Pixel counts cover the application window. The existing CC BY 4.0 grant covers this original text. No capture, font, source code or disk image accompanies the report.

[文件列表报告](../CHANGELOG.md#native-file-list)依据项目自造样文和对既有只读模拟器会话的独立复核。像素统计仅覆盖应用窗口。原创说明沿用既有 CC BY 4.0 授权，未附截图、字体、源代码或磁盘镜像。

## Mixed reading measurements / 图文阅读测量

The [reading report](../CHANGELOG.md#native-mixed-reading) summarizes two separate read-only emulator runs. Image counts cover only the three displayed image regions. The existing CC BY 4.0 grant applies to the original explanatory text. This update includes no files from the test environment.

[阅读报告](../CHANGELOG.md#native-mixed-reading)分别说明两次只读模拟器运行的结果。像素统计仅涵盖三次图像显示区域。原创说明沿用现有 CC BY 4.0 授权，本次更新未附测试环境中的文件。

## Page restoration measurements / 续读测量

The [page restoration report](../CHANGELOG.md#multi-document-ipc) describes a single emulator session. The comparison counts only the application area, using the stored row spacing of the captures. The existing CC BY 4.0 grant covers the original research text. No implementation, captures, logs or system images accompany it.

[续读报告](../CHANGELOG.md#multi-document-ipc)记录一次模拟器会话。比对按截图的实际行距读取，仅统计应用区域。原创研究文字沿用现有 CC BY 4.0 授权，本次未附实现代码、截图、日志或系统镜像。

## Two reading positions / 两份阅读位置

The [bookmark measurements](../CHANGELOG.md#two-bookmarks) come from two archived runs with project-created samples. The pixel count includes only the application region in 13 and 15 frames respectively. The original explanatory text follows the existing CC BY 4.0 grant. This update distributes no captures, application binaries, fonts or firmware.

[书签测量](../CHANGELOG.md#two-bookmarks)取自两次使用项目自造样例的既有运行记录。像素数仅统计两组各 13 帧和 15 帧中的应用区域。原创说明沿用既有 CC BY 4.0 授权，本次未分发截图、应用程序、字体或固件。

## Document versions and reader builds / 文档版本与阅读器构建

The [reading-position report](../CHANGELOG.md#document-versions) describes our own measurements of sample files, repeat builds and an offline comparison. The text is covered by the existing CC BY 4.0 grant. This update distributes no binaries, source archives, fonts, images or device software.

[阅读位置报告](../CHANGELOG.md#document-versions)记录项目对样例文件、重复构建和离线对照的独立测量。文字沿用既有 CC BY 4.0 授权。本次更新未分发二进制、源码包、字体、图片或设备软件。

## Reading handoff and compatibility checks / 阅读交接与兼容性核对

The [host measurements](../CHANGELOG.md#reading-handoff) use project-created samples. We thank the qembian contributors for the MIT-licensed [ordinal](https://github.com/emgfc/qembian/blob/debcf0e8758983bef07d370a21ce4217b33b131b/tools/dso_ordinals.py) and [execution table](https://github.com/emgfc/qembian/blob/debcf0e8758983bef07d370a21ce4217b33b131b/tools/exec_table.py) tools used in isolated compatibility checks. We also thank afeimod for the focus-handling example in [nokia-an 0.4.3](https://github.com/afeimod/nokia-an/blob/ff7fae4adf604c02d13abdcf8385d05735a250ae/app/src/main/java/com/nokia/ultra/MainActivity.java) (GPL-3.0-only, design reference only).

[续读测量](../CHANGELOG.md#reading-handoff)采用项目自造样例。感谢 qembian 贡献者提供两项 MIT 工具，供隔离核对导入序号与调用表。感谢 afeimod 提供失焦处理的设计参考。此次更新只发布项目撰写的说明，沿用 CC BY 4.0。第三方代码和素材均未随文分发，原许可保持不变。详见[上游记录](../upstream/UPSTREAM.md)。
