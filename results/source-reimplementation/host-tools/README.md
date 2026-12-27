# Host tools / 宿主工具

[Results / 成果目录](../../README.md)

## 2026-12-27 · Reading position / 阅读位置

Four generated texts were laid out at three canvas sizes. Each row covers the same test cases on one host. The Linux row comes from the manual build.

四份自造文本分别在三种画布尺寸下重排。两行数据对应不同宿主上的同一组样例，Linux 数据来自手工构建。

[Measurements / 实测表](reading-2026-12-27.tsv) · [Method and limits / 方法与边界](../../../docs/devlog/2026-12-27-document-layout.md)

## 2026-12-27 · File layout and offscreen navigation / 文件排版与离屏导航

[Measurements / 测量表](page-turns-2026-12-27.tsv) · [Study and limitations / 研究说明](../../../docs/devlog/2026-12-27-page-turns.md)

## 2026-12-28 · Pixel layout / 像素布局

The reader shared one control path for two byte orders. On macOS, the offscreen checks also covered row padding and image ownership across page changes and close.

同一控制器支持两种字节顺序。macOS 离屏对照还检查了行尾填充和翻页、关闭后的图像副本。

[Measurements / 测量表](local-reader-2026-12-28.tsv) · [Method / 方法](../../../docs/devlog/2026-12-28-local-reader.md)
