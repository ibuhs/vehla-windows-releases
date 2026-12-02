<p align="center">
  <img src="assets/vehla-logo.png" alt="Vehla" width="128" height="128">
</p>

<h1 align="center">Vehla for Windows</h1>

<p align="center">
  <strong>Press Alt+Space, type, and press Enter.</strong><br>
  A fast, keyboard-first launcher with clipboard history, snippets, notes, AI, screenshots, dictation, and window tools.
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

## Installing

Vehla is **code-signed** by **Kaila Consulting Inc**, the company behind Kaila
Labs. The signature tells Windows who published the app and that the file
hasn't been changed since.

**1. Run the installer**

Open the file you downloaded. Setup takes a few seconds and doesn't ask for an
administrator password. Vehla installs for your Windows account only, then
opens a short welcome guide.

**2. If Windows or your browser still shows a warning**

Vehla's certificate is new, and Windows builds trust in a publisher as more
people install its apps. Until then you may still see a warning.

- **"Windows protected your PC":** click **More info**, check that the
  publisher is **Kaila Consulting Inc**, then click **Run anyway**.
- **Edge, "isn't commonly downloaded":** hover over the download, click **⋯**
  and choose **Keep**.
- **Chrome:** click **Keep** in the downloads list.

If a warning says the publisher is **unknown**, or names anyone else, don't
run the file. Download it again from this page.

<details>
<summary><strong>Optional: check that your download is genuine</strong></summary>

<br>

Right-click the installer, choose **Properties**, and open the **Digital
Signatures** tab. It should list **Kaila Consulting Inc**. Or, in PowerShell,
run:

```powershell
Get-AuthenticodeSignature "$env:USERPROFILE\Downloads\Vehla-Setup-x64.exe" | Format-List Status, SignerCertificate
```

The status should be `Valid`. Vehla checks the same signature, and the file's
SHA-256 fingerprint, on every automatic update before installing it.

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
- **Clipboard history:** type `clip`. Pin favorites, or filter with `clip images`, `clip links`, or `clip text`. It keeps copied files too, and can leave out passwords and card numbers.
- **Snippets:** type `/` to browse them, or set a trigger like `;date` that expands in any app.
- **Notes and Scratchpad:** `notes` for quick notes. In `scratchpad`, every line is calculated.
- **Kanban, Diagrams, and Mind Map:** `kanban` opens your boards, `diagram` a flowchart editor, and `mindmap` a map of connected ideas.
- **Calculator and conversions:** `2 * (3 + 4)`, `10 km to mi`, `100 usd to eur`, `#ff8800`.
- **Timers:** `timer 10m tea`, `remind me in 20 min to stretch`, `pomodoro`.
- **Windows:** `left half`, `maximize`, `save layout work`, then `layout work` to restore it. The Snap Wheel arranges your other windows around the one you snap.
- **System:** `volume 40`, `keep awake 2h`, `wifi off`, `audio output`, `emoji fire`.
- **Browser bookmarks and history:** `bm` or `hist` and a few words.
- **Your own commands:** make a keyword that opens a link or runs a command in **Settings → Workflows**, and open folders with a dot, such as `.downloads`.
- **GIFs:** `gif party` in the palette, or `;party` wherever you're typing. It needs a free GIPHY key.
- **Mac-style shortcuts:** turn on *Alt for common Ctrl shortcuts* in Settings, and Alt+C, Alt+V, Alt+Z, Alt+T, Alt+W, and more work like Command on a Mac.

### More tools, each with its own page in Settings

- **Capto:** screenshots, scrolling captures, screen and GIF recording, an annotation editor, and text recognition. Type `capto`.
- **Flow:** dictate into any app. Speech is recognized on your PC.
- **Hyperkey:** turn Caps Lock into a modifier key and give every key a command, app, file, or folder.
- **Hot Corners:** rest the pointer in a corner of the screen to run a command.
- **See Through:** hold a shortcut to see behind the window in front.
- **Focus Curtain:** dims everything except the window you're working in.
- **Zoom & Draw:** freeze the screen, zoom in, and draw on it while you present.
- **Triggers:** run a command when an app opens, a display is connected, or at a time of day.
- **Teleprompter, Presentation Mode, Break Reminders, Background Sounds, and Clack** (mechanical keyboard sounds as you type).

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

- **On your PC:** clipboard history, notes, snippets, boards, captures, and
  the file index are stored only in `%LOCALAPPDATA%\Vehla`.
- **API keys:** encrypted with your Windows account (DPAPI) and never leave
  your PC, except to reach the provider you chose.
- **AI requests:** only what you ask goes to the provider you picked. With
  Ollama or LM Studio, nothing leaves your PC.
- **Dictation:** Flow recognizes speech on your PC. Nothing you say leaves it.
- **Browser bookmarks and history:** read from the browsers on your PC when
  you search them, and never sent anywhere.
- **Lookups you ask for:** currency rates come from open.er-api.com, `define`
  sends the word to dictionaryapi.dev, and GIF searches go to GIPHY with your
  own key.
- **Downloads:** Vehla downloads a small update file from Amazon S3 and the
  installers from GitHub. Speech models, sound packs, and the diagram editor
  are downloaded when you first ask for them.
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
