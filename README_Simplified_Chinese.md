[English](README.md) | [简体中文](README_Simplified_Chinese.md) | [繁體中文](README_Classical_Chinese.md)

# Windows 蓝屏与更新界面模拟器

[**下载最新版 win-screens.html**](https://github.com/Anan-up/Windows-Blue-Screen-Update-Webpage/releases/latest/download/win-screens.html) · [查看源码](win-screens.html)

下载后双击文件，即可在浏览器中演示六种 Windows 蓝屏和更新界面。所有样式和脚本都在这一个文件里，可以离线使用。页面只模拟画面，不会重启电脑或安装更新。

## 选择界面

点击面板上的编号按钮，或按数字键 `1`–`6`。例如，先按 `3` 查看 Windows 10 蓝屏，再按 `→` 切换到同一版本的更新界面。手机上可展开底部控制栏选择界面。

| 版本 | 蓝屏 | 更新 |
| --- | --- | --- |
| Windows 7 | **1** `#s7-bsod`<br>经典文本蓝屏，显示内存转储信息和停止代码 `0x000000D1` | **2** `#s7-update`<br>黑底蓝色进度条 |
| Windows 10 | **3** `#s10-bsod`<br>`:(` 表情、二维码和停止代码 | **4** `#s10-update`<br>蓝底白字，分三行显示更新提示和百分比 |
| Windows 11 | **5** `#s11-bsod`<br>深蓝背景、二维码和支持网址 | **6** `#s11-update`<br>深色背景和环形进度条 |

在文件地址末尾加上对应的片段，即可直接打开指定界面，例如 `win-screens.html#s11-update`。

## 操作方法

| 操作 | 键盘 | 鼠标或触屏 |
| --- | --- | --- |
| 切换 Windows 版本 | `↑` `↓` | 上下滑动，内容可滚动时优先滚动 |
| 切换蓝屏和更新界面 | `←` `→` | 左右滑动 |
| 显示或隐藏面板 | `H` | 隐藏后单击或轻触模拟画面即可恢复 |
| 切换全屏（需浏览器支持） | 按 `F` 切换，按 `Esc` 退出 | 双击模拟画面 |

在带有进度的界面中，拖动滑块可将画面暂停在指定百分比。按 `P` 暂停或继续，按 `R` 从 0% 重新开始。切到其他标签页后，模拟进度会暂停。

## 项目截图

![Windows 7、10、11 的蓝屏和更新界面](project_screenshot.png)

## 许可证

[MIT](LICENSE)
