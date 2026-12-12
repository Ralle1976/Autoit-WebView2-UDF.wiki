# Frequently Asked Questions

---

## General Questions

### What is WebView2?

WebView2 is a Microsoft control that embeds web technologies (HTML, CSS, JavaScript) in native applications using the Microsoft Edge (Chromium) rendering engine. It is the successor to the legacy Internet Explorer WebBrowser control.

### Why use WebView2 instead of IE WebBrowser?

| Feature | IE WebBrowser | WebView2 |
|---------|---------------|----------|
| **Engine** | Trident (IE) | Chromium (Edge) |
| **HTML5** | Limited | Full support |
| **CSS3** | Partial | Full support |
| **ES6+** | No | Full support |
| **Security** | End of life | Actively updated |
| **Performance** | Slow | GPU accelerated |
| **DevTools** | Basic | Chrome DevTools |

### What Windows versions are supported?

- Windows 10 ✅ (Runtime usually pre-installed)
- Windows 11 ✅ (Runtime pre-installed)
- Windows Server 2016+ ✅ (may require Runtime install)
- Windows 7 SP1 / 8.1 ⚠️ Microsoft has ended WebView2 Runtime support for these systems; the Runtime receives no updates or security fixes

### Is WebView2 free to use?

Yes! WebView2 is free for commercial and personal use. The Runtime is distributed by Microsoft at no cost.

---

## Technical Questions

### Can I use React/Vue/Angular with WebView2?

Yes! WebView2 supports all modern JavaScript frameworks:

```autoit
; Load your built React app
_WebView2_Navigate($aWebView, "file:///" & @ScriptDir & "/dist/index.html")
```

Just build your framework project and load the output files. Or use the built-in [WV2React Framework](WV2React-Framework) with no build step required.

### How do I pass data from AutoIt to JavaScript?

Use `_WebView2_ExecuteScript()` with `_WebView2_JsonQuote()` for text values, or `_WebView2_PostMessage()` for the WebMessage bridge:

```autoit
; Safe quoted string value
_WebView2_ExecuteScript($aWebView, "setName(" & _WebView2_JsonQuote("John") & ")")

; Complex data as JSON
Local $sJSON = '{"name": "John", "age": 30}'
_WebView2_ExecuteScript($aWebView, "setData(" & $sJSON & ")")
```

### How do I fill a form field?

Use the page interaction functions — they wait for, fill, and click page elements by CSS selector, so the page needs no script of its own:

```autoit
_WebView2_WaitForElement($aWebView, "#name", 10000)
_WebView2_SetElementValue($aWebView, "#name", 'O"Brien \ Admin')
_WebView2_ClickElement($aWebView, "#send")
```

See [Page Interaction](API-Reference#page-interaction-webview2_domau3) in the API reference.

### How do I get data from JavaScript to AutoIt?

**Recommended: WebMessage bridge** (`window.chrome.webview.postMessage(...)`):

```autoit
_WebView2_SetMessageCallback($aWebView, "_OnWebMessage")

Func _OnWebMessage($sMessage, $sSource)
    ConsoleWrite("From " & $sSource & ": " & $sMessage & @CRLF)
EndFunc
```

Or pull messages manually with `_WebView2_PollWebMessage($aWebView)`. For third-party pages you do not control, use `_WebView2_InjectValuePoller()` or the DOM functions in `WebView2_Dom.au3`.

For legacy request/response polling via `_WebView2_ExecuteScript()`, decode string results with `_WebView2_JsonUnquote()`:

```autoit
If TimerDiff($iLastPoll) > 100 Then
    $iLastPoll = TimerInit()
    Local $sResult = _WebView2_ExecuteScript($aWebView, "getPendingAction()")
    If $sResult <> "null" And $sResult <> "" Then
        Local $sJson = _WebView2_JsonUnquote($sResult)
        ; Process $sJson
    EndIf
EndIf
```

### Can I use callbacks instead of polling?

Yes! The UDF provides AutoIt-native callbacks for:
- Web messages: `_WebView2_SetMessageCallback()` (push) or `_WebView2_PollWebMessage()` (pull)
- Navigation completion: `_WebView2_SetNavigationCallback()`
- Script dialogs (`alert`, `confirm`, `prompt`, `beforeunload`): `_WebView2_SetScriptDialogCallback()`
- Navigation / frame / new-window policies: `_WebView2_SetNavigationPolicy()`, `_WebView2_SetFrameNavigationPolicy()`, `_WebView2_SetNewWindowPolicy()`
- Asynchronous script execution: `_WebView2_ExecuteScriptAsync($aWebView, $sScript, "_OnAnswer")`

Keep callbacks fast and never call synchronous waiting UDF functions (`_WebView2_ExecuteScript()`, `_WebView2_*Element*`) inside a callback — they are refused immediately with `@error = 4`, `@extended = 0x80010001`.

### How do I debug JavaScript?

Use Chrome DevTools:

```autoit
_WebView2_OpenDevTools($aWebView)
```

Or press `F12` if you have configured an accelerator key.

### Can I control navigation, iframes, and popups?

Yes:
- Top-level navigation: `_WebView2_SetNavigationPolicy()` (`"deny"`, `"allow"`, origin allow-list array, or callback)
- Frame (`<iframe>`) navigation: `_WebView2_SetFrameNavigationPolicy()`
- New windows (`window.open()` / `target="_blank"`): `_WebView2_SetNewWindowPolicy()` (`"deny"`, `"allow"`, `"browser"`, or callback)

### Can I print from WebView2?

Use JavaScript's print function:

```autoit
_WebView2_ExecuteScript($aWebView, "window.print()")
```

### How do I capture screenshots or save a page as PDF?

For PNG/JPEG screenshots of the rendered viewport, use `_WebView2_CapturePreview($aWebView, "screenshot.png")`. PDF export (`PrintToPdf`) is listed as a future extension hook in [ROADMAP.md](https://github.com/Ralle1976/Autoit-WebView2-UDF/blob/main/ROADMAP.md); as a workaround, you can use `window.print()` to a PDF printer.

---

## Deployment Questions

### What files do I need to distribute?

```
YourApp/
├── YourApp.exe                # Compiled script
├── Include/                   # Or bin/ / script directory
│   ├── WebView2Loader_x64.dll
│   ├── WebView2Loader_x86.dll
│   ├── WebView2Helper_x64.dll # Optional (AutoIt-native fallback exists)
│   └── WebView2Helper_x86.dll # Optional
└── ui/                        # Your HTML/CSS/JS files
```

Note that `WebView2Helper*.dll` requires the Visual C++ 2015–2022 Redistributable (`VCRUNTIME140.dll`) if included.

### Do users need to install the WebView2 Runtime?

- **Windows 10/11**: Usually pre-installed
- **Windows 7/8.1**: Microsoft has ended WebView2 Runtime support there; an installed Runtime receives no updates or security fixes

Use `_WebView2Runtime_CheckAndPromptInstall()` to detect and prompt if needed.

### What's the Evergreen vs Fixed Version Runtime?

| Type | Description | Recommended |
|------|-------------|-------------|
| **Evergreen** | Auto-updates via Windows Update | ✅ Yes |
| **Fixed** | Specific version, you control updates | Enterprise only |

Use Evergreen for most applications.

### Can I bundle the Runtime with my app?

Yes, you can use the Evergreen Bootstrapper or Standalone Installer (`_WebView2Runtime_GetBootstrapperURL()` / `_WebView2Runtime_GetStandaloneURL()`):
1. Include `MicrosoftEdgeWebview2Setup.exe` with your app
2. Run it silently if Runtime is missing

---

## Common Issues

### Why does my app show a blank white screen?

1. Check that the HTML file path is correct
2. Verify the file exists
3. Use `file:///` with forward slashes for local files
4. Open DevTools (`_WebView2_OpenDevTools($aWebView)`) to check for JavaScript errors

### Why is `_WebView2_Create()` returning an error?

Check the error code:
- **1**: `WebView2Loader.dll` not found → Verify DLL is in script folder, `bin/`, or `Include/`
- **2**: Runtime missing → Install WebView2 Runtime
- **3**: Environment failed → Check `@extended` (2 = 60s timeout, else HRESULT) and folder permissions
- **4**: Controller failed → Check `@extended` (2 = 60s timeout, `0x800700AA` = previous process still closing, else HRESULT)
- **6**: Reentrant `_WebView2_Create()` called from inside a callback
- **7**: User data folder is a file or lies beneath a file

### Why did my ExecuteScript or polling return unexpected quotes?

`_WebView2_ExecuteScript()` returns a JSON-encoded result (strings include surrounding quotes and escaped characters). Always decode string results with `_WebView2_JsonUnquote($sResult)` before parsing or displaying.

### WebView2 is slow on first load

First-time initialization can take a couple of seconds as WebView2 starts the browser process. Subsequent navigations are fast.

---

## Feature Requests & Contributing

### Will you add feature X?

Please open an issue on GitHub:
https://github.com/Ralle1976/Autoit-WebView2-UDF/issues

Include:
- What feature you need
- Use case description
- Minimal example code if possible

### Can I contribute?

Yes! Pull requests are welcome. Please read [CONTRIBUTING.md](https://github.com/Ralle1976/Autoit-WebView2-UDF/blob/main/CONTRIBUTING.md), run `node tests/run-tests.js`, and follow the zero-leak hygiene rules.

---

## See Also

- [Troubleshooting](Troubleshooting) - Detailed problem solutions
- [API Reference](API-Reference) - All 52 UDF functions
- [Examples](Examples) - Code examples and `/proof` demos
- [Architecture, Security & Testing](Architecture-Security-and-Testing) - Internals, security rules, and tests
