<div align="center">
  <img src="assets/aegis-logo.jpeg" alt="AEGIS Terminal" width="84" />
  <h1>AEGIS Terminal</h1>
  <p><strong>Native Rust &amp; Tauri developer workspace, WebGL2 terminal, inline Git diff viewer, and performance observatory.</strong></p>

  <p>
    <a href="https://github.com/Bishnu-Prasad-Rath/AEGIS-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/Bishnu-Prasad-Rath/AEGIS-releases?style=flat-square&label=Latest&color=7C5CFF" alt="Latest Release" />
    </a>
    <a href="https://github.com/Bishnu-Prasad-Rath/AEGIS-releases/releases">
      <img src="https://img.shields.io/github/downloads/Bishnu-Prasad-Rath/AEGIS-releases/total?style=flat-square&color=22D3EE" alt="Downloads" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-24292f?style=flat-square" alt="Platforms" />
    <img src="https://img.shields.io/badge/License-Proprietary-475569?style=flat-square" alt="License" />
  </p>

  <p>
    <a href="https://github.com/Bishnu-Prasad-Rath/AEGIS-releases/releases/latest"><strong>Download Latest Release</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Bishnu-Prasad-Rath/AEGIS-releases/issues/new/choose">Report a Bug</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Bishnu-Prasad-Rath/AEGIS-releases/releases">Changelog</a>
  </p>
</div>

<br />

<div align="center">
  <img src="assets/hero.png" alt="AEGIS Terminal Workspace" width="100%" />
</div>

---

## Preview

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/git-diff.png" alt="Native Git Graph and Inline Diff Viewer" width="100%" />
      <br />
      <sub><strong>Native Git Graph &amp; Inline Diff</strong></sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/observatory.png" alt="AEGIS Performance Observatory" width="100%" />
      <br />
      <sub><strong>AEGIS Performance Observatory</strong></sub>
    </td>
  </tr>
</table>

---

## Download

Grab the installer for your OS from the [**Latest Release**](https://github.com/Bishnu-Prasad-Rath/AEGIS-releases/releases/latest):

| Platform | Architecture | Format |
| :--- | :--- | :--- |
| **Windows** | `x86_64` | `.exe` (NSIS Setup) / `.msi` |
| **macOS** | Apple Silicon (`arm64`) / Intel (`x86_64`) | `.dmg` |
| **Linux** | `x86_64` | `.AppImage` / `.deb` |

> **Auto-Updates:** AEGIS checks for signed updates natively under **Settings → About → Check for updates**.

---

## Key Capabilities

* **WebGL2 Terminal Engine:** Hardware-accelerated xterm.js + native PTY backend with multi-shell support (PowerShell, CMD, Bash, Zsh, WSL) and zero-flicker resizing.
* **CodeMirror 6 + Managed LSP:** Built-in language server diagnostics, custom binary path overrides, and one-click toolchain management across Rust, TypeScript, Python, C/C++, Go, and more.
* **Native Git Graph & Inline Diff:** Far-left metro branch visualization, commit inspector cards, and syntax-highlighted unified/split diff tabs.
* **AEGIS Observatory:** Live hardware telemetry, Web Vitals inspection, and multi-phase HTTP load testing built straight into the workspace.
* **Command Palette & Spaces:** Instant keyboard-driven switching across files, full-text workspace search, commands, and isolated project Spaces.

---

## First-Launch Note (Unsigned Binaries)

* **Windows:** If SmartScreen displays *"Windows protected your PC"*, click **More info → Run anyway**.
* **macOS:** If Gatekeeper blocks launch, run `xattr -cr /Applications/AEGIS\ Terminal.app` or allow it under **System Settings → Privacy & Security**.

---

## Reporting Issues

Before opening a bug report, open **Settings → About → Export diagnostics** inside AEGIS and attach the generated report to your [GitHub Issue](https://github.com/Bishnu-Prasad-Rath/AEGIS-releases/issues/new/choose).

---

<p align="center">
  <sub>&copy; 2026 Bishnu Prasad Rath. All rights reserved. This repository hosts official binary releases and issue tracking for AEGIS Terminal.</sub>
</p>
