<p align="center">
  <img src="assets/vehla-logo.png" alt="Vehla" width="128" height="128">
</p>

<h1 align="center">Vehla for Windows</h1>

<p align="center">
  <strong>Press Alt+Space, type, and press Enter.</strong><br>
  A fast, keyboard-first launcher with clipboard history, snippets, notes, AI, and window tools.
</p>

<p align="center">
  <a href="https://github.com/ibuhs/vehla-windows-releases/releases/latest"><img alt="Latest beta" src="https://img.shields.io/github/v/release/ibuhs/vehla-windows-releases?label=beta&color=8b5cf6"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <img alt="x64 and ARM64" src="https://img.shields.io/badge/arch-x64%20%7C%20ARM64-555">
</p>

---

Thanks for testing Vehla! This is a **beta**: things may break, and your
feedback shapes what ships. Vehla updates itself, so once it's installed you'll
always have the newest beta.

## Download

| Your PC | Installer |
| --- | --- |
| Most Windows PCs (Intel or AMD) | [**Vehla-Setup-x64.exe**](https://github.com/ibuhs/vehla-windows-releases/releases/latest/download/Vehla-Setup-x64.exe) |
| Snapdragon and other ARM PCs, such as Copilot+ PCs and Surface Pro X | [**Vehla-Setup-arm64.exe**](https://github.com/ibuhs/vehla-windows-releases/releases/latest/download/Vehla-Setup-arm64.exe) |

Not sure which one you need? Open **Settings → System → About** and look at
**System type**. If it says *x64-based processor*, get x64. If it says
*ARM-based processor*, get ARM64.

**Requirements:** Windows 10 version 2004 or newer, or Windows 11. No
administrator rights needed.

## Installing: Windows will warn you, and that's expected

During the beta, Vehla isn't **code-signed** yet. Signing is a paid certificate
that tells Windows who published an app. Without it, Windows and your browser
don't recognize Vehla and show warnings. The warnings don't mean anything is
wrong with the file. Signed builds are planned before the public launch.

**1. If your browser blocks the download**

- **Edge:** "Vehla-Setup-x64.exe isn't commonly downloaded." Hover over the
  download, click **⋯** and choose **Keep**. Then click **Show more** and
  choose **Keep anyway**.
- **Chrome:** click **Keep** (or **Download unverified file**) in the downloads
  list.

**2. When Windows shows "Windows protected your PC"**

This is Microsoft Defender SmartScreen. Click **More info**, check that the app
is `Vehla-Setup-x64.exe` (or `-arm64.exe`), then click **Run anyway**.

**3. Finish setup**

The installer takes a few seconds and doesn't ask for an administrator
password. Vehla installs for your Windows account only, then opens a short
welcome guide.

> [!NOTE]
> **Smart App Control:** on some Windows 11 PCs, Smart App Control blocks
> unsigned apps entirely, with no "Run anyway" button. If that happens, wait
> for a signed build or contact us. Turning off Smart App Control changes
> security settings for your whole PC, so we don't recommend it just for Vehla.

<details>
<summary><strong>Optional: check that your download is genuine</strong></summary>

<br>

Every installer's SHA-256 fingerprint is published in Vehla's update file at
<https://vehla.s3.us-east-2.amazonaws.com/windows/update.json>. In PowerShell,
run:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Vehla-Setup-x64.exe" -Algorithm SHA256
```

The hash it prints should match the `sha256` value for your installer
(ignoring upper and lower case). Vehla runs this same check on every
automatic update before installing it.

</details>

## Getting started

| Press | To |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>Space</kbd> | Show or hide the palette, from any app |
| <kbd>Enter</kbd> | Open the selected app, file, folder, or command |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> | See every action for the selected result |
| <kbd>Ctrl</kbd> + <kbd>/</kbd> | Open the full command reference |
| <kbd>Ctrl</kbd> + <kbd>,</kbd> | Open Vehla Settings |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd> | Run AI actions on text you've selected in any app |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Space</kbd> | Snap Wheel, for arranging windows |
| <kbd>Esc</kbd> | Go back, then close |

Vehla lives in the system tray. Right-click its icon for Settings, updates, and
Quit.

### Things to try

- **Launch anything:** type part of an app, file, or folder name.
- **Clipboard history:** type `clip`. Pin favorites, or filter with `clip images`, `clip links`, or `clip text`.
- **Snippets:** type `/` to browse them, or set a trigger like `;date` that expands in any app.
- **Notes and Scratchpad:** `notes` for quick notes. In `scratchpad`, every line is calculated.
- **Kanban:** `kanban` opens your boards, and `todo buy milk` adds a card.
- **Calculator and conversions:** `2 * (3 + 4)`, `10 km to mi`, `#ff8800`.
- **Timers:** `timer 10m tea`, `remind me in 20 min to stretch`, `pomodoro`.
- **Windows:** `left half`, `maximize`, `save layout work`, then `layout work` to restore it.
- **System:** `volume 40`, `keep awake 2h`, `wifi off`, `emoji fire`.
- **Mac-style shortcuts:** turn on *Alt for common Ctrl shortcuts* in Settings, and Alt+C, Alt+V, Alt+Z, Alt+T, Alt+W, and more work like Command on a Mac.

### AI

Vehla works with **OpenAI, Claude, Gemini, DeepSeek, and OpenRouter** using
your own API key. It also works with **Ollama and LM Studio**, which run models
entirely on your PC with no key needed. Pick a provider in **Settings → AI**.
Then type a question in the palette and press Enter, or click the chat button
at the bottom of the palette.

## Updates

Vehla checks for a new beta shortly after it starts and every few hours. When
one is ready, a notification offers **Restart to Update**. Click it, and Vehla
closes, updates, and reopens in a few seconds. Your settings, notes, and
history stay put. You can also check any time from the tray menu or
**Settings → About**.

## Your privacy

- **On your PC:** clipboard history, notes, snippets, boards, and the file
  index are stored only in `%LOCALAPPDATA%\Vehla`.
- **API keys:** encrypted with your Windows account (DPAPI) and never leave
  your PC, except to reach the provider you chose.
- **AI requests:** only what you ask goes to the provider you picked. With
  Ollama or LM Studio, nothing leaves your PC.
- **Updates:** Vehla downloads a small update file from Amazon S3 and the
  installers from GitHub.
- **No tracking:** Vehla has no analytics, telemetry, or ads.

## Uninstall

Open **Settings → Apps → Installed apps**, find **Vehla**, and choose
**Uninstall**. This also removes Vehla from startup. Your data stays in
`%LOCALAPPDATA%\Vehla` in case you reinstall. Delete that folder to remove it
too.

## Feedback and bugs

Please [open an issue](https://github.com/ibuhs/vehla-windows-releases/issues/new)
with what you did, what you expected, and what happened instead. Include your
Vehla version from **Settings → About**, your Windows version, and whether
your PC is x64 or ARM64. Screenshots help a lot.

---

<p align="center"><sub>Vehla for Windows · Beta · © 2026 Kaila Labs</sub></p>
