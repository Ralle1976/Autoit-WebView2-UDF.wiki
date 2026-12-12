# Installation Guide

This guide covers the complete setup of the WebView2 UDF for AutoIt3.

---

## System Requirements

### Operating System

| OS | Support | Notes |
|----|---------|-------|
| Windows 11 | ✅ Full | WebView2 pre-installed |
| Windows 10 | ✅ Full | WebView2 usually pre-installed |
| Windows 8.1 | ⚠️ Runtime support ended by Microsoft | No updates or security fixes |
| Windows 7 SP1 | ⚠️ Runtime support ended by Microsoft | No updates or security fixes |
| Windows Server 2016+ | ✅ Supported | Manual Runtime install may be required |

### Software Requirements

| Component | Minimum Version | Download |
|-----------|-----------------|----------|
| AutoIt | 3.3.16.1 | [autoitscript.com](https://www.autoitscript.com/) |
| WebView2 Runtime | Latest Evergreen | [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/) |

### Disk Space

| Component | Size |
|-----------|------|
| WebView2 Runtime | ~150 MB |
| UDF Files + DLLs | ~5 MB |

---

## Step 1: Install WebView2 Runtime

### Check if Already Installed

**Windows 10/11** usually have WebView2 pre-installed. Check via:

1. Settings → Apps → Installed Apps
2. Search for "WebView2"

Or use this AutoIt code:
```autoit
#include "Include\WebView2_Runtime.au3"

If _WebView2Runtime_IsInstalled() Then
    MsgBox(64, "Info", "WebView2 Runtime v" & _WebView2Runtime_GetVersion() & " installed")
Else
    MsgBox(48, "Warning", "WebView2 Runtime not found!")
EndIf
```

### Automatic Installation (Recommended)

Use the built-in installation helper:

```autoit
#include "Include\WebView2_Runtime.au3"

If Not _WebView2Runtime_IsInstalled() Then
    If Not _WebView2Runtime_CheckAndPromptInstall() Then
        MsgBox(16, "Error", "WebView2 Runtime is required!")
        Exit
    EndIf
EndIf
```

This will:
1. Detect missing Runtime
2. Show a dialog asking to install
3. Download and run the Evergreen Bootstrapper
4. Wait for installation to complete

### Manual Installation

1. Download the Evergreen Bootstrapper:
   https://developer.microsoft.com/microsoft-edge/webview2/

2. Run with administrator privileges:
   ```batch
   MicrosoftEdgeWebview2Setup.exe /silent /install
   ```

3. Verify installation in Apps settings

---

## Step 2: Download UDF Files

### Option A: Clone Repository

```bash
git clone https://github.com/Ralle1976/Autoit-WebView2-UDF.git
```

### Option B: Download ZIP

1. Go to [Releases](https://github.com/Ralle1976/Autoit-WebView2-UDF/releases)
2. Download the latest release ZIP
3. Extract to your project folder

---

## Step 3: Copy Include & DLL Files

Copy the `Include/` folder (all 22 `.au3` files) and the DLLs from `bin/` to your project:

```
YourProject/
├── Include/
│   ├── WebView2_Native.au3          # Core functions (includes the other UDF files)
│   ├── WebView2_Runtime.au3         ; Runtime detection
│   ├── WebView2_Callbacks.au3       ; COM callbacks
│   ├── WebView2_Events.au3          ; Navigation event, registered once per instance
│   ├── WebView2_WebMessage.au3      ; WebMessage event, queue, and per-instance callback
│   ├── WebView2_CreateHandlers.au3  ; Completed handlers for environment and controller
│   ├── WebView2_Notify.au3          ; Helper DLL notification window and creation wait
│   ├── WebView2_UserDataFolder.au3  ; Pre-creation validation of user data folder
│   ├── WebView2_COM.au3             ; COM interfaces
│   ├── WebView2_Execute.au3         ; Script execution
│   ├── WebView2_ScriptQueue.au3     ; Per-call completion handler and answer queue
│   ├── WebView2_Json.au3            ; JSON string literals for script arguments and results
│   ├── WebView2_Dom.au3             ; Page interaction: wait for, read, fill and click elements
│   ├── WebView2_DomScripts.au3      ; Script templates sent by WebView2_Dom.au3
│   ├── WebView2_Dialog.au3          ; Answer JavaScript dialogs (alert, confirm, prompt)
│   ├── WebView2_NewWindow.au3       ; Decide what window.open() / target="_blank" does
│   ├── WebView2_Navigation.au3      ; Decide what top-level navigation does
│   ├── WebView2_FrameNavigation.au3 ; Decide what frame navigation does
│   ├── WebView2_Frames.au3          ; Frame events and per-instance policy table
│   ├── WebView2_Reentrancy.au3      ; Guards against blocking calls inside UDF callbacks
│   ├── WebView2_Capture.au3         ; PNG/JPEG capture of rendered content
│   ├── WebView2_Script.au3          ; Script injection into every document
│   ├── WebView2Helper_x64.dll       ; 64-bit helper (optional)
│   ├── WebView2Helper_x86.dll       ; 32-bit helper (optional)
│   ├── WebView2Loader_x64.dll       ; 64-bit loader
│   └── WebView2Loader_x86.dll       ; 32-bit loader
└── YourScript.au3
```

**Important:** The correct architecture DLL is automatically selected based on your AutoIt version.
Copy the whole `Include/` folder: `WebView2_Native.au3` includes the other UDF files by relative path.

The helper DLL (`WebView2Helper*.dll`) is optional (and depends on the Visual C++ 2015-2022 Redistributable, `VCRUNTIME140.dll`). Without it, the UDF creates the control using its AutoIt-native handlers (`WebView2Helper.dll not found, using fallback mode`), verified on x64 and x86 with `Example_TwoInstances.au3 /nohelper /proof`. To run without it intentionally, set `$WV2_USE_HELPER_DLL = False` after the include and before the first `_WebView2_Create()`.

The UDF refuses helper DLLs from earlier versions (requiring the `WV2Helper_GetHandlerResult` export) and falls back to AutoIt-native handlers with a console message (`is older than this UDF, the handlers of AutoIt take over`). Update `bin/` together with `Include/`.

The UDF searches for both DLLs **only** in the script directory, in a `bin` folder next to it or up to three levels above it, and in an `Include` folder next to it or one level above it — never in `System32` or the user profile directory. A relative path passed to `_WebView2_GetLoaderDll()` resolves from `@ScriptDir`, never from the working directory.

---

## Step 4: Verification

Run this test script to verify everything works:

```autoit
#include <GUIConstantsEx.au3>
#include "Include\WebView2_Runtime.au3"
#include "Include\WebView2_Native.au3"

; Step 1: Check Runtime
ConsoleWrite("=== WebView2 Installation Test ===" & @CRLF)

Local $sVersion = _WebView2Runtime_GetVersion()
If $sVersion <> "" Then
    ConsoleWrite("[OK] Runtime installed: v" & $sVersion & @CRLF)
Else
    ConsoleWrite("[ERROR] Runtime NOT installed!" & @CRLF)
    Exit 1
EndIf

; Step 2: Test WebView2 Creation
Local $hGUI = GUICreate("WebView2 Test", 800, 600)
GUISetState(@SW_SHOW)

Local $aWebView = _WebView2_Create($hGUI, 0, 0, 800, 600)
If @error Then
    ConsoleWrite("[ERROR] WebView2 creation failed: " & @error & @CRLF)
    Exit 2
Else
    ConsoleWrite("[OK] WebView2 created successfully!" & @CRLF)
EndIf

; Step 3: Test Navigation
_WebView2_Navigate($aWebView, "https://www.autoitscript.com")
ConsoleWrite("[OK] Navigation started" & @CRLF)

ConsoleWrite("=== All tests passed! ===" & @CRLF)

; Event loop
While GUIGetMsg() <> $GUI_EVENT_CLOSE
    Sleep(10)
WEnd

_WebView2_Close($aWebView)
```

For a self-verifying non-interactive smoke test (`Exit 0` only when all 16 checks pass):

```batch
AutoIt3_x64.exe Examples\Example_LiveSmoke.au3 output\smoke
AutoIt3_x64.exe Examples\Example_PageInteraction.au3 /proof output\page
```

---

## Troubleshooting Installation

### Error 1: WebView2Loader.dll not found

**Symptoms:**
- `@error = 1` from `_WebView2_Create()`
- "DLL not found" message

**Solution:**
1. Verify that `WebView2Loader_x64.dll` (for 64-bit AutoIt) or `WebView2Loader_x86.dll` (for 32-bit AutoIt) is in `Include/`, `bin/`, or the script directory. The UDF does not search `System32` or user profile folders.
2. Check file permissions.
3. Copy the DLL into the script directory if needed.

### Error 2: Runtime not installed

**Symptoms:**
- `@error = 2` from `_WebView2_Create()`
- `_WebView2Runtime_IsInstalled()` returns `False`

**Solution:**
```autoit
_WebView2Runtime_CheckAndPromptInstall()
```

Or download manually from Microsoft: https://developer.microsoft.com/microsoft-edge/webview2/

### Error 3: Environment creation failed

**Symptoms:**
- `@error = 3` from `_WebView2_Create()`

**Possible Causes:**
- User data folder permissions
- Corrupted WebView2 installation

**Solution:**
```autoit
; Use custom user data folder (recommended under @LocalAppDataDir for app-specific state)
Local $sUserDataFolder = @LocalAppDataDir & "\MyApp\WebView2Data"
DirCreate($sUserDataFolder)
Local $aWebView = _WebView2_Create($hGUI, 0, 0, 800, 600, $sUserDataFolder)
```

### Error 3 or 4 from `_WebView2_Create()`

**Symptoms:**
- `@error = 3` (environment) or `4` (controller) from `_WebView2_Create()`
- `@extended = 2`: the step did not answer within 60 seconds
- Any other `@extended`: a small number (1, 3, 4, 5) names an internal UDF step that failed; anything else is the runtime HRESULT
- `@error = 4` with `@extended = 0x800700AA`: the browser process of the user data folder from an earlier host is still alive and refuses new creations

**Solutions:**
1. A user data folder that is a file or lies below one is refused with `@error = 7` before the runtime starts. Use a writable folder.
2. `@extended = 2` on a busy machine: each step waits 60 seconds (`$WV2_CREATE_TIMEOUT`). Close heavy background tasks.
3. Use the matching `WebView2Helper_x64.dll` / `WebView2Helper_x86.dll` from `bin/` of this release.
4. `@error = 6`: a second instance was created from inside a WebView2 callback while the first was still initializing. Create instances sequentially.
5. `@extended = 0x800700AA`: after a crash, the runtime can refuse a new start in the same folder for up to a minute. Wait briefly and retry (see "Error 3 or 4" in [Troubleshooting](Troubleshooting)).

---

## Next Steps

- [Quick Start](Quick-Start) - Create your first WebView2 application
- [API Reference](API-Reference) - Explore all 52 UDF functions
- [Examples](Examples) - Learn from code examples and `/proof` suites
