<p align="center">
  <img width="100%" src="https://repository-images.githubusercontent.com/1345151627/e026ac20-be27-4320-bd1b-769cb3287e81" alt="Windows Screen Simulator · Anan Island pixel art">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20with-HTML-32699a?style=flat-square&amp;labelColor=1e3553" alt="Built with · HTML">
  <img src="https://img.shields.io/badge/Screens-6%20simulations-137768?style=flat-square&amp;labelColor=1e3553" alt="Screens · 6 simulations">
</p>

<p align="center">
  <strong><a href="#user-content-guide">Guide</a> · <a href="win-screens.html">Source</a> · <a href="LICENSE">License</a> · <a href="https://github.com/Anan-up#user-content-01-studio">Anan Island</a></strong><br>
  <sub>English · <a href="README_Simplified_Chinese.md">Simplified Chinese</a> · <a href="README_Classical_Chinese.md">Traditional Chinese</a></sub>
</p>

<a name="guide"></a>

# Windows Screen Simulator

[**Download win-screens.html**](https://github.com/Anan-up/Windows-Blue-Screen-Update-Webpage/releases/latest/download/win-screens.html) · [View source](win-screens.html)

Open the downloaded file in a browser to simulate six Windows blue screens and update screens. The HTML, CSS and JavaScript all run offline. The page never restarts your computer or installs updates.

## Choose a screen

Select a numbered button or press `1`–`6`. For example, press `3` for the Windows 10 blue screen, then `→` to see its update screen. On mobile, expand the control bar at the bottom to see the buttons.

| Version | Blue screen | Update screen |
| --- | --- | --- |
| Windows 7 | **1** `#s7-bsod`<br>Text-mode crash dump, STOP `0x000000D1` | **2** `#s7-update`<br>Blue progress bar on black |
| Windows 10 | **3** `#s10-bsod`<br>Sad face, QR code and stop code | **4** `#s10-update`<br>Three lines of white text on blue |
| Windows 11 | **5** `#s11-bsod`<br>Deeper blue with a QR code and support address | **6** `#s11-update`<br>Circular progress indicator on a dark background |

To open a specific screen, append its fragment to the file address, as in `win-screens.html#s11-update`.

## Controls

| Action | Keyboard | Mouse or touch |
| --- | --- | --- |
| Change Windows version | `↑` `↓` | Swipe vertically unless the content scrolls |
| Switch between blue screen and update | `←` `→` | Swipe horizontally |
| Show or hide controls | `H` | Click or tap the simulation once to restore hidden controls |
| Toggle full screen, where supported | `F` to toggle, `Esc` to exit | Double-click the simulation |

On screens with progress, drag the slider to pause at a chosen percentage. Press `P` to pause or resume, or `R` to restart at 0%. Progress stops while the tab is hidden.

## Preview

![The blue screen and update screen for each Windows version](project_screenshot.png)

## License

[MIT](LICENSE)
