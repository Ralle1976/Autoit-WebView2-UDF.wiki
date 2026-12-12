# WebView2 UDF for AutoIt3

Welcome to the official documentation for the **WebView2 UDF** — a native Microsoft Edge WebView2 integration for AutoIt3 applications using direct COM interfaces without third-party ActiveX dependencies.

![WebView2 Banner](https://img.shields.io/badge/WebView2-Native%20COM-blue?style=for-the-badge&logo=microsoft-edge)
![AutoIt](https://img.shields.io/badge/AutoIt-3.3.16+-green?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-10%20|%2011-0078D6?style=for-the-badge&logo=windows)

---

## What is WebView2?

WebView2 is a Microsoft control that embeds modern web content (HTML5, CSS3, ES6+) in native Windows applications using the Microsoft Edge (Chromium) rendering engine.

### Key Benefits

| Feature | Description |
|---------|-------------|
| **Native COM Integration** | Direct COM interface via `WebView2Loader.dll` (x86/x64) — no ActiveX/OCX |
| **Modern Web Standards** | Full HTML5, CSS3, ES6+, React, Vue, and Angular support |
| **Bidirectional Bridge** | Sync/async `ExecuteScript`, `WebMessage` callbacks/polling, and value pollers |
| **DOM Page Interaction** | Wait for, read, fill, and click elements by CSS selector (`WebView2_Dom.au3`) |
| **Host Policy Controls** | Script dialogs, new windows, top-level navigation, and frame navigation policies |
| **Multi-Instance & Capture** | Per-instance events/queues and PNG/JPEG viewport capture |
| **Developer Tools** | Built-in Chrome DevTools (`F12`) and GPU acceleration |

---

## Quick Links

### Getting Started
- [Installation](Installation) - Setup guide, DLL search paths, and verification
- [Quick Start](Quick-Start) - Your first WebView2 application in 5 minutes
- [Examples](Examples) - Runnable code examples and `/proof` verification demos

### Reference & Architecture
- [API Reference](API-Reference) - Complete documentation of all 52 UDF functions
- [JavaScript Communication](JavaScript-Communication) - WebMessage bridge, script injection, and polling patterns
- [Page Interaction](API-Reference#page-interaction-webview2_domau3) - Read, fill, and click page elements by CSS selector
- [Architecture, Security & Testing](Architecture-Security-and-Testing) - 22 UDF modules, trust model, offline tests, and roadmap
- [Troubleshooting](Troubleshooting) - Common errors, HRESULTs, and solutions
- [FAQ](FAQ) - Frequently asked questions

### Showcase & Extensions
- [SQLiteManager](SQLiteManager) - Full-featured SQLite database manager showcase
- [WV2React Framework](WV2React-Framework) - 29 UI components + Grid + Map with Dual-Mode rendering (DOM / React 18)
- [WV2_Chart](WV2_Chart) - Chart.js data visualization
- [WV2_Animation](WV2_Animation) - Anime.js animations

---

## Architecture Overview

```
┌────────────────────────────────────────────────────────────────────┐
│                       Your AutoIt Application                      │
├────────────────────────────────────────────────────────────────────┤
│                         WebView2 UDF Layer                         │
│  WebView2_Native.au3 (umbrella include for 22 modular Include/*.au3)│
│  - Lifecycle & Navigation: Create, Navigate, WaitForNavigation     │
│  - JS Bridge & DOM: ExecuteScript, ScriptQueue, Json, Dom, Script  │
│  - Policies & Events: Dialog, NewWindow, Navigation, Frames, Events│
│  - Helpers: Runtime, Capture, UserDataFolder, Notify, Reentrancy   │
├────────────────────────────────────────────────────────────────────┤
│     WebView2Helper.dll (optional C helper) & WebView2Loader.dll    │
├────────────────────────────────────────────────────────────────────┤
│              Microsoft Edge WebView2 Runtime (Chromium)            │
└────────────────────────────────────────────────────────────────────┘
```

For full module descriptions, security rules, and test suites, see [Architecture, Security & Testing](Architecture-Security-and-Testing).

---

## Extensions

### WV2React Framework

Provides **29 UI components** plus **Grid** and **Map** extensions with **Dual-Mode Rendering**:

| Category | Components |
|----------|------------|
| **Basic Input (7)** | Button, Input, Textarea, Checkbox, Radio, Switch, Select |
| **Extended (5)** | DatePicker, TimePicker, ColorPicker, Slider, FileUpload |
| **Navigation (4)** | Tabs, Breadcrumb, Pagination, Stepper |
| **Feedback (5)** | Alert, Progress, Spinner, Toast, Modal |
| **Display & Layout (8)** | Badge, Avatar, Tag, Divider, StatCard, Accordion, Chart, TreeView |
| **Special Modules** | Grid (`WV2React_Grid.au3`), Map (`WV2React_Map.au3` via Leaflet.js) |

See [WV2React Framework](WV2React-Framework) for full documentation.

### WV2_Chart (Chart.js)

Interactive charts (`line`, `bar`, `pie`, `doughnut`, `radar`, `polarArea`) with real-time dataset updates, Light/Dark themes, click callbacks, and optional CSP hardening. See [WV2_Chart](WV2_Chart).

### WV2_Animation (Anime.js)

CSS/SVG/DOM animations, timelines, stagger effects, easing presets, and optional CSP hardening. See [WV2_Animation](WV2_Animation).

---

## Requirements

| Component | Version | Notes |
|-----------|---------|-------|
| **Windows** | 10 / 11 (or Server 2016+) | Microsoft ended WebView2 Runtime support for Windows 7/8.1 |
| **AutoIt** | 3.3.16.1+ | x86 and x64 supported |
| **WebView2 Runtime** | Evergreen | Usually pre-installed on Windows 10/11 |

---

## Repository Structure

```
Autoit-WebView2-UDF/
├── Include/            # 22 core UDF files (WebView2_Native.au3 includes the core modules)
├── bin/                # WebView2Loader*.dll & WebView2Helper*.dll (x86/x64) + SDK nupkg
├── src/                # C source & CMake/batch build scripts for WebView2Helper.dll
├── ReactFramework/     # WV2React UI Framework (DOM/React 18 dual-mode)
├── Extensions/         # WV2_Chart (Chart.js) & WV2_Animation (Anime.js)
├── SQLiteManager/      # Full-featured SQLite database manager showcase
├── Examples/           # Runnable demos & self-verifying /proof scripts
├── scripts/            # Static hygiene, SDK vtable/protocol, and UDF rule checks
└── tests/              # Dependency-free Node.js offline tests & AutoIt self-tests
```

---

## Minimal Example

```autoit
#include <GUIConstantsEx.au3>
#include "Include\WebView2_Native.au3"
#include "Include\WebView2_Runtime.au3"

; Check runtime
If Not _WebView2Runtime_IsInstalled() Then
    _WebView2Runtime_CheckAndPromptInstall()
    Exit
EndIf

; Create GUI
Local $hGUI = GUICreate("WebView2 Browser", 1024, 768)
GUISetState(@SW_SHOW)

; Create WebView2
Local $aWebView = _WebView2_Create($hGUI, 0, 0, 1024, 768)
If @error Then Exit MsgBox(16, "Error", "WebView2 creation failed: " & @error)

; Navigate
_WebView2_Navigate($aWebView, "https://www.autoitscript.com")

; Event loop
While GUIGetMsg() <> $GUI_EVENT_CLOSE
    Sleep(10)
WEnd

_WebView2_Close($aWebView)
```

---

## Support & License

- **GitHub Issues**: [Report bugs or request features](https://github.com/Ralle1976/Autoit-WebView2-UDF/issues)
- **Security Reports**: [Private Security Advisories](https://github.com/Ralle1976/Autoit-WebView2-UDF/security/advisories/new)
- **AutoIt Forums**: [Community support](https://www.autoitscript.com/forum/)
- **License**: MIT License — see [LICENSE](https://github.com/Ralle1976/Autoit-WebView2-UDF/blob/main/LICENSE)
