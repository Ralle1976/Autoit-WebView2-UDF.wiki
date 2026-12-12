# Architecture, Security & Testing

This page summarizes the internal module layout, security trust model, automated verification suites, and project roadmap for **Autoit-WebView2-UDF**.

---

## Core UDF Architecture (`Include/`)

Including `Include\WebView2_Native.au3` pulls in the modular UDF stack:

| Module | Responsibility |
|--------|----------------|
| `WebView2_Native.au3` | Umbrella include, lifecycle (`_WebView2_Create`, `_WebView2_Close`), navigation, focus, bounds, zoom, DevTools, WebMessage public APIs |
| `WebView2_COM.au3` | Raw COM interface definitions, vtable calls, wide-string helpers |
| `WebView2_Runtime.au3` | Runtime detection, version lookup, Evergreen Bootstrapper/Standalone install helpers |
| `WebView2_Callbacks.au3` | COM callback handlers (AutoIt-native & optional helper DLL bridge) |
| `WebView2_CreateHandlers.au3` | Completed handlers for `CreateCoreWebView2Environment` and `CreateCoreWebView2Controller` |
| `WebView2_Notify.au3` | Internal notification window for `WebView2Helper.dll` wakeup & creation wait loops |
| `WebView2_UserDataFolder.au3` | Pre-creation validation refusing user data folders that are files or lie beneath a file |
| `WebView2_Events.au3` | Per-instance shared navigation event table and cleanup |
| `WebView2_WebMessage.au3` | Per-instance `WebMessageReceived` handler, 64-entry FIFO queue, and document source tracking |
| `WebView2_Execute.au3` | `_WebView2_ExecuteScript()` and `_WebView2_ExecuteScriptAsync()` |
| `WebView2_ScriptQueue.au3` | Per-call completion handler and request table (`_WebView2_ScriptQueuePending()`) |
| `WebView2_Json.au3` | `_WebView2_JsonEscape()`, `_WebView2_JsonQuote()`, and `_WebView2_JsonUnquote()` |
| `WebView2_Dom.au3` | 8 CSS-selector DOM helpers (`_WebView2_WaitForElement`, `_WebView2_SetElementValue`, `_WebView2_ClickElement`, etc.) |
| `WebView2_DomScripts.au3` | Parameterized JS templates executed by `WebView2_Dom.au3` |
| `WebView2_Dialog.au3` | `_WebView2_SetScriptDialogCallback()` for `alert`, `confirm`, `prompt`, and `beforeunload` |
| `WebView2_NewWindow.au3` | `_WebView2_SetNewWindowPolicy()` (`"deny"`, `"allow"`, `"browser"`, or callback) |
| `WebView2_Navigation.au3` | `_WebView2_SetNavigationPolicy()` for top-level document navigation |
| `WebView2_FrameNavigation.au3` | `_WebView2_SetFrameNavigationPolicy()` for `<iframe>` navigation |
| `WebView2_Frames.au3` | Two-layer frame event registration (`ICoreWebView2_4` / `ICoreWebView2Frame2` / `ICoreWebView2Frame7`) |
| `WebView2_Reentrancy.au3` | Callback depth counter; refuses blocking waits inside UDF callbacks (`@error = 4`, `@extended = 0x80010001`) |
| `WebView2_Capture.au3` | `_WebView2_CapturePreview()` PNG/JPEG stream capture |
| `WebView2_Script.au3` | `AddScriptToExecuteOnDocumentCreated`, removal, and `_WebView2_InjectValuePoller()` |

### Helper DLL (`src/` and `bin/`)

`WebView2Helper.c` provides an optional C COM handler DLL (`WebView2Helper_x86.dll` / `WebView2Helper_x64.dll` in `bin/`). Rebuilding from source requires Visual Studio Build Tools + CMake via `src\build_helper.bat` (or `src\compile_helper.bat` from a VS Developer Command Prompt). If no matching-version helper DLL is found (or `$WV2_USE_HELPER_DLL = False`), the UDF falls back cleanly to AutoIt-native COM handlers.

---

## Security & Trust Model

Full policy: [SECURITY.md](https://github.com/Ralle1976/Autoit-WebView2-UDF/blob/main/SECURITY.md).

### Key Rules

1. **Page Output Is Untrusted**: Everything arriving from `window.chrome.webview.postMessage`, `_WebView2_GetElementText()`, `_WebView2_GetElementValue()`, `_WebView2_GetElementAttribute()`, `_WebView2_GetElementProperty()`, or dialog arguments (`_WebView2_SetScriptDialogCallback()`) is untrusted content. Never pass it unvalidated into `Execute()`, `Run()`, `ShellExecute()`, SQL statements, or file paths.
2. **Always Escape AutoIt -> JS Values**: Never concatenate raw variables into JS string literals. Always use `_WebView2_JsonQuote()` (which escapes `\`, `"`, all control characters `U+0000..U+001F`, and `U+2028`/`U+2029`) and decode text returns with `_WebView2_JsonUnquote()`.
3. **Restricted DLL Search Path**: The UDF searches only the script folder, `bin/` (next to the script or up to 3 levels above), and `Include/` (next to the script or 1 level above). It never falls back to `System32` or user profile directories.
4. **Creation Result Integrity**: Window messages only wake the creation wait loop; environment and controller pointers are retrieved directly from the handler owned by the UDF (`WV2Helper_GetHandlerResult`), preventing cross-process message forgery.
5. **User Data Folder Isolation**: Default folder is `@AppDataDir & "\WebView2UDF"`, which is shared across UDF applications in the same user profile. Pass a dedicated path under `@LocalAppDataDir` for confidential state or multi-instance isolation.
6. **Navigation & Frame Policies**: `_WebView2_SetNavigationPolicy()` governs only the top-level document; frames must be controlled separately with `_WebView2_SetFrameNavigationPolicy()`.
7. **Opt-In CSP in Extensions**: `_WV2Chart_Init()` and `_WV2Anim_Init()` accept `$bCSP = True` to inject a restrictive Content-Security-Policy meta tag locking down external hosts except the pinned CDN.

---

## Testing & CI Verification

The repository ships both dependency-free offline checks and live AutoIt self-verifying suites:

### Offline Checks (`tests/run-tests.js`)

Run with Node.js 18+:

```bash
node tests/run-tests.js
node tests/run-tests.js --skip-git
```

Covers:
- **Public safety scan**: scans tracked files for secrets, tokens, local profile paths, and build artifacts.
- **AutoIt static analysis** (`tests/lib/au3-analyzer.js`): balanced block keywords, duplicate functions, `#include` resolution, and raw JS string interpolation guard.
- **JS & bridge tests** (`tests/lib/js-bridge-tests.js`): VM syntax check across all `.js` files, `SQLiteManager` XSS/ERD sanitization tests, JSON helper checks, and `WebView2Helper.c` COM refcount checks.
- **Script injection tests** (`tests/lib/script-injection-tests.js`): validates `_WebView2_InjectValuePoller()` behavior and path-injection rejection.
- **Page interaction tests** (`tests/lib/page-interaction-tests.js`, `page-rules-tests.js`, `page-text-tests.js`): tests `WebView2_DomScripts.au3` templates against a JS object model.
- **Extension CSP tests** (`tests/lib/extension-csp-tests.js`): verifies default-off CSP opt-in and tag placement.
- **Surface/docs alignment** (`tests/lib/udf-surface-tests.js`): verifies 1:1 alignment across all 22 `Include/*.au3` files, 52 documented functions, README tables, and `API-Reference`.

### Protocol, Rule & AutoIt Self-Tests (`scripts/run_checks.py`)

```bash
python scripts/run_checks.py
python scripts/run_checks.py --au3check <path-to-Au3Check.exe> --autoit3 <path-to-AutoIt3.exe>
```

- `scripts/check_public_hygiene.py`: zero-leak hygiene scan (enforced in GitHub Actions workflow `.github/workflows/hygiene.yml`).
- `scripts/check_protocol.py`: verifies COM vtable indices, structs, and helper message IDs against the WebView2 SDK header (`bin/webview2.nupkg`).
- `scripts/check_udf_rules.py`: enforces UDF invariants (no `wParam`/`lParam` pointer decoding, no system/profile DLL fallback).
- `tests/au3/*SelfTest.au3`: 17 browser-free AutoIt unit test files using fake COM/frame/instance kits.

### Live Runtime `/proof` Examples

Self-verifying browser examples (`Examples/Example_LiveSmoke.au3`, `Example_PageInteraction.au3 /proof`, `Example_ScriptDialogs.au3 /proof`, `Example_NavigationPolicy.au3 /proof`, `Example_FrameNavigation.au3 /proof`, `Example_NewWindow.au3 /proof`, `Example_TwoInstances.au3 /proof`, `Example_WebMessage.au3 /proof`, `Example_ScriptQueue.au3 /proof`, `Example_ScriptInjection.au3 /proof`, `Example_CreationMessage.au3`) run against the live WebView2 Runtime on both x86 and x64 and return exit code `0` only when all checks and screenshot captures pass.

---

## Roadmap Summary

Full details: [ROADMAP.md](https://github.com/Ralle1976/Autoit-WebView2-UDF/blob/main/ROADMAP.md).

- **Current Scope**: Complete modular COM UDF (`Include/WebView2_*.au3`), C helper DLL (`src/WebView2Helper.c`), DOM interaction, policy controls, script queue, reentrancy guard, extensions (`WV2_Chart`, `WV2_Animation`, `WV2React`), and `SQLiteManager`.
- **Near-Term Priorities**: Compatibility with Evergreen WebView2 Runtime releases and AutoIt 3.3.16+, reproducible x86/x64 helper builds, and COM/event-loop fixes.
- **Future Extension Hooks**: Per-instance policies, frame-name allow-lists, origin allow-lists for messages, downloads/`PrintToPdf`/cookies/profiles modules, and DOM setters for text/attributes/properties plus frames/shadow DOM.
- **Non-Goals**: ActiveX wrappers, third-party browser engines, or bundling heavy runtime dependencies into the core UDF.
