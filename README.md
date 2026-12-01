<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="wwTwin logo">
</p>

<h1 align="center">wwTwin</h1>

<p align="center">
  <b>A chat that does things for you in your own browser.</b>
</p>

<p align="center">
  <a href="https://wwt.d2wolab.com/en/download">Download</a> ·
  <a href="#install">Install</a> ·
  <a href="#first-run">First run</a> ·
  <a href="#faq">FAQ</a>
</p>

<!-- DEMO GIF: add assets/demo.gif here when the recording is ready.
<p align="center"><img src="assets/demo.gif" width="720" alt="Asking wwTwin in one line, the site opening in the browser, and the result arriving in the chat"></p>
-->

Tell wwTwin what you do in the browser, in one line. It opens the site, looks things up and tells you the result. If you need it again and again, save it as an automation: it runs at the time or on the condition you set and sends what it finds to Slack, Telegram, Discord or your PC.

> **Status:** first stable release, [v0.1.0](https://github.com/d2wolab/wwtwin-releases/releases/tag/v0.1.0). Questions or problems: [open an issue](https://github.com/d2wolab/wwtwin-releases/issues).
>
> This repository hosts installers and update files only; source code is not published here.

## Install

**Easiest:** open **https://wwt.d2wolab.com/en/download**. It offers the right file for your computer.

Or download from the [latest release](https://github.com/d2wolab/wwtwin-releases/releases/latest):

| Computer | File | First open |
|---|---|---|
| Windows 10 or 11 (64-bit) | [`workworktwin-windows-x64-setup.exe`](https://github.com/d2wolab/wwtwin-releases/releases/latest/download/workworktwin-windows-x64-setup.exe) | The build is not code-signed yet, so Windows may show **"Windows protected your PC"**. Click **More info → Run anyway**. |
| Mac with Apple silicon or Intel | [`workworktwin-macos-universal.dmg`](https://github.com/d2wolab/wwtwin-releases/releases/latest/download/workworktwin-macos-universal.dmg) | Drag **workworktwin** into Applications and open it. When macOS says it was downloaded from the Internet, click **Open**. The Mac app is signed and notarized by Apple. |

- **No administrator rights needed.** On Windows it installs for your user only.
- After installing, the app is listed as **workworktwin** (Start menu, Applications, the installed apps list). It is the same app as wwTwin.
- To visit sites, wwTwin uses **BrowserTwin**, a separate browser you install once. The first run walks you through it ([see below](#first-run)).

## Why wwTwin

- **It works in your own browser, on your PC.** Sites open in a browser on your computer, so it works with the sites you can sign in to yourself. You can watch it happen.
- **Ask once, or keep it running.** "Find the lowest price for this across three shops" is done right away. "Every morning at 9, sum up yesterday's orders" becomes an automation.
- **Saved automations run with no AI cost.** AI is used when you ask for something, or when an automation is made or fixed. Before anything is saved it runs once as a test, and you see one alert exactly as it will arrive.
- **Your sign-ins stay on your PC.** Site usernames, passwords and cookies stay in the browser on your computer and are not sent to our server.
- **Alerts where you already are.** Slack, Telegram, Discord, any webhook, or PC notifications. Sign in on the web with the same Google account to see from your phone what your PC did.
- **The app is free.** AI runs on your own AI key, and you pay the AI provider directly.

## First run

1. **Sign in.** Click **Continue with Google** and sign in yourself in your web browser. wwTwin never asks for or receives your Google password.
2. **Set up the browser.** wwTwin opens the BrowserTwin download page and moves on by itself once BrowserTwin is installed.
3. **Add your AI key.** Get an API key from an AI provider (Anthropic, Google or another one the app lists) and paste it in **Settings › Chat & AI**. The key stays on this PC.
4. **Connect an alert channel** (optional) in **Settings › Alerts**.

wwTwin starts with your PC so that automations can run. The first screen says so, with a **Turn off** button; you can change it later in **Settings › General**.

### About BrowserTwin

Browser tasks run through **BrowserTwin**, a free local agent browser that drives your own Chrome in a separate profile. You can take over at any time and hand it back. Your everyday Chrome profile, its cookies, history and saved passwords are not touched.

[Install BrowserTwin](https://github.com/d2wolab/wwt-lite-releases#install) (0.1.0-beta.7 or later). It runs on Windows 10/11 (x64) and on Macs with Apple silicon and macOS 13.5 or later. On a Mac where it cannot run (an Intel Mac, or macOS before 13.5), wwTwin suggests another browser on the first run.

## Try it

After the setup, type a line in the chat, for example:

```text
Check whether the fever medicine is in stock on the order site.
```

```text
Every morning at 9, put yesterday's orders into a table and send it to Slack.
```

```text
Tell me once when this product drops below $50.
```

The site opens in BrowserTwin and you see it being checked. For anything you want repeated, wwTwin runs a test first and shows you the alert before you save it.

wwTwin is for looking things up, comparing, tidying and alerting. Do not hand it ordering, paying, booking, posting or anything else that leaves something on a site.

## Updates

wwTwin checks for a new version once a day. When there is one, the version in the status bar at the bottom of the window shows **Update**. Click it, then click **Update now** (**Settings › About › Updates**). Nothing is installed until you click.

To stop the daily check, turn off **Check automatically** in the same place. You can always click **Check for updates** yourself.

## Uninstall

Before you uninstall, you can remove everything wwTwin kept on this PC: **Settings › About › Delete this PC's data → Delete everything**. It deletes automations, history and settings, the AI key, bot tokens and sign-in, and auto-start, and removes this PC from your account. Your account and other PCs stay.

- **Windows:** Settings › Apps › Installed apps › **workworktwin** › Uninstall. The uninstaller asks whether to delete the app data as well.
- **Mac:** quit wwTwin from the menu bar, then move **workworktwin** from Applications to the Trash.

What stays if you only uninstall the program:

| What | Windows | Mac |
|---|---|---|
| Automations, history, settings | `%APPDATA%\com.d2wolab.workworktwin` (unless you ticked delete in the uninstaller) | `~/Library/Application Support/com.d2wolab.workworktwin` |
| AI key, alert tokens, sign-in | Credential Manager, under `workworktwin` | Keychain, under `workworktwin` |
| BrowserTwin and its profile | Stays; it is a separate app with its own uninstall | Same |

## What gets installed

| Item | Windows | Mac |
|---|---|---|
| The app | `%LOCALAPPDATA%\workworktwin\workworktwin.exe` | `/Applications/workworktwin.app` |
| Shortcuts | Start menu (and the desktop, if you choose) | — |
| Open-source notices | `THIRD-PARTY-NOTICES.txt` in the install folder | inside the app; also **Settings › About › Open source** |
| Your data | `%APPDATA%\com.d2wolab.workworktwin` | `~/Library/Application Support/com.d2wolab.workworktwin` |
| Secrets (AI key, tokens, sign-in) | Credential Manager | Keychain |
| Start with the PC | an entry named `workworktwin` (turn off in **Settings › General**) | an auto-start entry (same switch) |

## FAQ

**Which computers does it run on?**
Windows 10 and 11 (64-bit), and macOS on Apple silicon and Intel. On a phone, sign in on the web to see what your PC did.

**Do my site passwords go to a server?**
No. Site usernames, passwords and cookies stay in the browser on your PC. Sign in to sites yourself in BrowserTwin; wwTwin does not ask for them. Our server is used for Google sign-in, your list of PCs, delivering alerts and control from your phone.

**What is "my AI key"?**
An API key you get directly from an AI provider (Anthropic, Google or another one the app lists). Your chats go straight from your PC to that provider, and you pay the provider for AI. wwTwin does not provide AI of its own.

**Does every run cost money?**
No. Automations run and alert at no cost. AI is used only when you ask for something, or when an automation is made or fixed.

**What happens when my PC is off?**
The work is done on your PC, so it runs while your PC and browser are on. If a scheduled time was missed while it was off, the most recent one runs once when the PC is back on (if it was missed within the last 6 hours). Anything older is not run and shows in History as not done.

**Can I rely on what the AI did?**
AI answers can be wrong. Check the test run and the sample alert before you save, and check the result yourself for anything important.

**Windows shows "Windows protected your PC".**
The Windows build is not code-signed yet. Click **More info → Run anyway**. You can check the file against `SHA256SUMS.txt` first:

```powershell
Get-FileHash .\workworktwin-windows-x64-setup.exe -Algorithm SHA256
```

```bash
shasum -a 256 workworktwin-macos-universal.dmg
```

**Which sites does it work with?**
Sites you can open in your browser and sign in to yourself. Do not use it where a site's terms forbid automated access.

## Terms, privacy and licenses

- [Terms of Service](https://wwt.d2wolab.com/en/terms)
- [Privacy Policy](https://wwt.d2wolab.com/en/privacy)
- Open-source components and their licenses: in the app, **Settings › About › Open source**, or `THIRD-PARTY-NOTICES.txt` in the install folder.
- Security problems: please do not post them in a public issue. Use **Contact** in **Settings › About**.
- Help: https://wwt.d2wolab.com/en/help
