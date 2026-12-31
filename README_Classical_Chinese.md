[English](README.md) | [简体中文](README_Simplified_Chinese.md) | [繁體中文](README_Classical_Chinese.md)

# Windows 藍屏暨更新界面仿擬器

[**下載最新版 win-screens.html**](https://github.com/Anan-up/Windows-Blue-Screen-Update-Webpage/releases/latest/download/win-screens.html) · [覽源碼](win-screens.html)

取此一檔，以瀏覽器啟之，則 Windows 三代之藍屏與更新界面，凡六景，皆可觀焉。式樣、腳本悉具其中，雖離線亦可用。所示惟影像耳，無重啟電腦、安裝更新之事。

## 擇景

點面板之鈕，或按數字鍵 `1` 至 `6`，即見其景。欲觀 Windows 10 之藍屏，按 `3`，繼按 `→`，則見其更新之景。用手機者，可展屏下之控制欄而擇之。

| 版本 | 藍屏 | 更新 |
| --- | --- | --- |
| Windows 7 | **1** `#s7-bsod`<br>列記憶體傾印之文及停止碼 `0x000000D1` | **2** `#s7-update`<br>黑底藍色進度條 |
| Windows 10 | **3** `#s10-bsod`<br>有愁容、二維碼及停止碼 | **4** `#s10-update`<br>藍底白字，凡三行，示更新之進度 |
| Windows 11 | **5** `#s11-bsod`<br>藍色愈深，附二維碼及求助網址 | **6** `#s11-update`<br>底色深，以環示進度 |

欲開卷即見某景，於檔址之末綴以相應之片段，如 `win-screens.html#s11-update`。

## 操作之法

| 所欲為 | 按鍵 | 滑鼠或觸屏 |
| --- | --- | --- |
| 易 Windows 版本 | `↑` `↓` | 上下滑之，文長可捲者則捲其文 |
| 易藍屏、更新之景 | `←` `→` | 左右滑之 |
| 隱顯面板 | `H` | 既隱，輕點畫面一次則復現 |
| 入退全螢幕（視瀏覽器而定） | 按 `F` 入或退，亦可按 `Esc` 退出 | 雙擊畫面 |

凡示進度者，拖移滑桿，即停於所選之處。按 `P` 可暫停或續行，按 `R` 則自 0% 重始。分頁隱時，進度亦止。

## 案影

![Windows 三代之藍屏及更新界面](project_screenshot.png)

## 版權

[MIT](LICENSE)
