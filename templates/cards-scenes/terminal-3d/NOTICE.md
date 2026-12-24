# 三窗飞行终端 · Terminal flythrough

这个模板改编自 video-shotcraft（https://github.com/Vincentwei1021/video-shotcraft ，Apache License 2.0）的镜头卡：

- `demos/camera/terminal-3d/Terminal3D.tsx`

上游版本：91678a4e27c034be1143b043f92bb5b7b56951ed (2026-12-23)。Apache-2.0 全文见 `LICENSE-video-shotcraft-Apache-2.0.txt`。

## 改了什么

- 从 Remotion 合成改成 OGraf v1 图形（达芬奇 21 等软件可直接加载），画面只取决于播放头位置。
- 用 ograf/_kit 里自己写的兼容层代替 Remotion（插值、缓动、弹簧等按标准公式实现，没有使用 Remotion 的代码）。
- 共享件（Polish / Look 等）的字体换成包里的字体，并支持透明背景。
- 窗口内容改为一行一站，最多 6 站。默认三站沿用原卡的机位和飞行时刻，每多一站增加 90 帧。
- 标题栏保留实际站号，去掉固定路径和终端名。每站可填命令和最多六行输出，行首加 * 可以强调结果。第二窗进度总数可以改，设为 0 隐藏。
- 命令根据长度调整打字速度。长行按窗口宽度缩小，竖屏按短边缩放窗体。提示符和进度图标用矢量形状，避免特殊字符缺字。
- 颜色、字号和字体可调。透明模式去掉底色、网格、背光和反射。片尾按剪辑点统一上飘淡出。

## 打包进来的第三方内容

- React、React DOM、scheduler：MIT License，见 `LICENSE-react-MIT.txt`。
- Noto Sans SC：SIL Open Font License 1.1，见 `fonts/OFL-NotoSansSC.txt`。
- JetBrains Mono：SIL Open Font License 1.1，见 `fonts/OFL-JetBrainsMono.txt`。
