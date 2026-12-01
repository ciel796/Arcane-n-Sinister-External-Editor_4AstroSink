# MikuMikuWorld4AstroSink 0.796.2

MikuMikuWorld4AstroSink 是一个面向 Project SEKAI 自制谱面的谱面编辑器与预览/视频导出工具，基于 MikuMikuWorld 改造。本版本汇总了 **0.796.0 → 0.796.2** 期间的全部更新。

- 发布页：https://github.com/ciel796/Arcane-n-Sinister-External-Editor_4AstroSink/releases
- 运行平台：Windows x64，便携版，无需安装
- 许可证：AGPL-3.0-only

## 下载与启动

1. 下载 `MikuMikuWorld4AstroSink-v0.796.2-win64.zip`。
2. 解压到任意目录，保留 `res`、`ffmpeg.exe` 和运行库 DLL。
3. 运行 `MikuMikuWorld4AstroSink.exe`。

`ffmpeg.exe` 用于官方视频导出和背景视频解码，不能删除。

## 0.796.0 → 0.796.2 更新内容

### 启动页与视觉

- 启动页的作词、作曲、编曲、Vo.、谱面标签**始终使用日文**，不随界面语言变化。
- 启动页标题字号调整；tag 黑框上下略微加粗，长度改为跟随 tag 文字长度，短文字不会保留过长黑条。
- 启动页难度块从封面背后滑入；顶部扫光亮度降低并完整移出画面。
- 时间轴所有等级的小节线、分音线亮度略微提高。

### 时间轴与编辑

- 视图菜单新增“显示节拍辅助数字”。关闭后隐藏 `1'1` 等分音辅助数字，整数小节编号始终显示。
- 插入空白节窗口首次打开使用稳定尺寸；分音下拉列表绘制在模态窗口上方，不再被压到后面。
- 右键菜单中的“缓动类型 / 中继点类型 / Flick 类型 / Hold 类型”四个入口在一级菜单中每行两个，使用固定窄单元格；二级选项菜单恢复为普通的一行一项。
- 分割普通 Hold 时，前一段尾判和新一段头判默认设为 `Hidden`；Guide Hold 保持 Guide 类型。
- 支持 Hold / Guide 相互转换，快捷键默认 `Ctrl+H`。
- Hi-Speed、Note Speed、BPM、SE 音量等数值使用可读小数输出，避免 `81.7` 显示为 `81.69999969`；SUS 导出同样写入干净的十进制数值。
- Note 重合时，左上角显示“重合: N 处”，同一 tick 位置只计一次；悬停重合警告框时显示该处叠了什么，包括普通 Tap、金色 Tap、Flick、Trace、Hold 头/尾、中继点和 Guide，并带 `overlapped` 后缀。
- 新增“格式复制”（`Ctrl+Shift+C`，编辑菜单和右键菜单）：
  - 复制选中音符及其 tick 范围内的全部 Hi-Speed 和 SE Volume。
  - 粘贴时音符、变速、SE 一起随预计落点移动。
  - 右侧显示 Hi-Speed 虚化提示框，左侧显示 SE 虚化提示框，均带指向目标小节线的虚线。
  - 点击确认后一起落下；同 tick 已有事件会被覆盖。
  - 单独复制/粘贴 Hi-Speed 或 SE 也使用同样的虚化提示框，确认后才写入。
  - 普通 `Ctrl+C` / `Ctrl+V` 逻辑保持不变。
- 框选 Hi-Speed / SE 时按 tick 范围遍历全部事件，不再只选择当前屏幕内可见的控件；滚动后仍可批量选中屏幕外的事件。
- 异色 Hold 重叠、双方均有判定点且一方有头判另一方无头判时，会显示判定失效警告。
- 高速（>50）下带 Trace 头或无头无尾判的 Hold 会显示判定丢失警告。

### 预览信息框

- 信息框采用游戏内 HUD 风格：圆角外框、标题页签、内嵌底板和文字行。
- 时间、缩放时间、拍号、BPM、Hi-Speed、SE 音量可分别显示/隐藏。
- 数值恢复原颜色：时间白色、缩放时间橙色、拍号黄色、BPM 绿色、变速红色、SE 青色。
- “预览信息”标题支持自定义文字，也可以取消显示。
- 外框颜色可整体自定义，包含外框、标题页签、边框和内侧底板；支持 Alpha 透明。
- 颜色预设包含 EASY / NORMAL / HARD / EXPERT / MASTER / APPEND、谱面自定义难度颜色和透明。
- 透明预设会隐藏外框与标题，只保留内层文字。
- 信息框支持右下角拖拽调整横向/纵向尺寸，尺寸会保存到配置。
- 信息框在启动页隐藏，启动页结束后淡入。

### FEVER 与技能特效

- 预览可选显示 FEVER 特效和技能特效。
- FEVER 触发区间内显示边缘光效和 `FEVER` 标识。
- 技能触发时显示技能光效和 `SKILL Lv.x` 标识。
- 技能等级默认 4，可在 1–4 调整；官方视频导出同样支持。

### 背景图片 / 背景视频

- 预览背景支持图片或视频。
- 视频支持毫秒级“视频偏移”拖动条，用于调整视频出现时间。
- 背景亮度滑块同时作用于图片和视频。
- 视频未开始、已结束或解码失败时显示黑底。
- 启动页不播放视频，只使用原有静态背景/封面，不影响启动页。
- 视频通过随包附带的 `ffmpeg.exe` 解码，官方视频导出也支持背景视频。

### 官方视频导出

- 支持开场动画、淡入淡出、完整谱面或指定小节范围导出。
- 截取范围会一致应用到谱面、BGM、Note SE、打击特效和 ALL PERFECT 结尾。
- 截取范围默认隐藏 ALL PERFECT 结尾，也可显式开启。
- 支持背景图片/视频、预览信息框、FEVER/技能特效、HUD、判定特效等导出。
- 导出使用 `ffmpeg.exe` 和 FFmpeg 原始帧管道，输出 H.264/AAC MP4。

### 工程与发布

- 项目、窗口标题、EXE 文件属性、CMake 工程名统一为 `MikuMikuWorld4AstroSink`。
- 版本号 0.796.2。
- Release 仅包含运行所需文件：EXE、运行库、`ffmpeg.exe`、`res`、许可证和说明；不包含源码、PDB、自动保存目录或本机配置。
- 旧 `MikuMikuWorld4SS` 可执行文件和旧名称已移除。

## 基本快捷键

| 功能 | 快捷键 |
| --- | --- |
| 播放/暂停 | `Space` |
| 复制 | `Ctrl+C` |
| 格式复制（音符 + 变速 + SE） | `Ctrl+Shift+C` |
| 粘贴 | `Ctrl+V` |
| 翻转粘贴 | `Ctrl+Shift+V` |
| 撤销/重做 | `Ctrl+Z` / `Ctrl+Y` |
| Hold / Guide 转换 | `Ctrl+H` |
| 全选 | `Ctrl+A` |
| 打开设置 | `Ctrl+,` |

## 发布包

- 文件名：`MikuMikuWorld4AstroSink-v0.796.2-win64.zip`
- 包含：`MikuMikuWorld4AstroSink.exe`、运行库 DLL、`ffmpeg.exe`、`res`、`Licenses`、README 和发布说明。
- 不包含：源码、PDB、`autosave`、`library`、本机 `app_config.json`。

## 许可证与致谢

本项目按 **AGPL-3.0-only** 发布。使用了并改造了以下项目：

- [crash5band/MikuMikuWorld](https://github.com/crash5band/MikuMikuWorld)（MIT）
- [TootieJin/pjsekai-overlay-APPEND](https://github.com/TootieJin/pjsekai-overlay-APPEND)（AGPL）

完整许可证文本见发布包内 `LICENSE` 和 `Licenses` 目录。
