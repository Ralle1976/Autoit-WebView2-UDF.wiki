# WV2_Animation Extension

Animation extension for WebView2 UDF using Anime.js.

## Overview

WV2_Animation provides CSS, SVG, and DOM animation capabilities for AutoIt applications via WebView2 and Anime.js 3.2.1.

## Features

- **Property Animations**: translate, rotate, scale, opacity, colors
- **Timeline System**: Sequence multiple animations with offsets
- **Stagger Effects**: Animate multiple elements with staggered delays
- **Easing Presets**: Built-in easing constants and custom Anime.js easing strings
- **JS Wrapper Helpers** (`animation-wrapper.js`): `WV2Anim.drawPath`, `WV2Anim.morphPath`, `WV2Anim.animateNumber`, `WV2Anim.shake`, `WV2Anim.pulse`, `WV2Anim.bounce`, `WV2Anim.fadeIn`/`fadeOut`, `WV2Anim.slideInLeft`/`slideInRight`
- **Optional CSP Hardening**: Pass `$bCSP = True` to `_WV2Anim_Init()` to lock down external hosts except the Anime.js CDN

## Installation

1. Copy `Extensions/WV2_Animation/` (and core `Include/` + `bin/` DLLs) to your project
2. Include the main file:

```autoit
#include "Extensions\WV2_Animation\Include\WV2_Animation.au3"
```

## Quick Start

```autoit
#include <GUIConstantsEx.au3>
#include "Extensions\WV2_Animation\Include\WV2_Animation.au3"

; Create GUI
Local $hGUI = GUICreate("Animation Demo", 800, 600)
GUISetState(@SW_SHOW)

; Initialize WV2_Animation
Local $aWebView = _WV2Anim_Init($hGUI, 10, 10, 780, 580)
If @error Then Exit MsgBox(16, "Error", "Init failed")

; Add HTML element
_WV2Anim_SetHTML('<div class="box" style="width:100px;height:100px;background:#3B82F6;"></div>')

; Animate it using a [Property, Value] pair array
Local $aProps[2] = ["translateX", 300]
_WV2Anim_Animate(".box", $aProps, 1000, $WV2ANIM_EASE_OUTELASTIC)

; Main loop
While GUIGetMsg() <> $GUI_EVENT_CLOSE
    Sleep(10)
WEnd

_WebView2_Close($aWebView)
```

## API Reference

### Initialization

#### `_WV2Anim_Init`
Initializes WebView2 with Anime.js.

```autoit
$aWebView = _WV2Anim_Init($hGUI, $iX, $iY, $iWidth, $iHeight [, $sInitialHTML = "" [, $bCSP = False]])
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `$hGUI` | Handle | Parent GUI handle |
| `$iX`, `$iY` | Integer | Position |
| `$iWidth`, `$iHeight` | Integer | Size |
| `$sInitialHTML` | String | (Optional) Initial HTML body content |
| `$bCSP` | Boolean | (Optional) `True` injects a strict Content-Security-Policy meta tag allowing only inline code and the Anime.js CDN (default: `False`) |

### Basic Animation

#### `_WV2Anim_Animate`
Animates one or more properties using a `[Property, Value, ...]` array.

```autoit
_WV2Anim_Animate($sSelector, $aProperties [, $iDuration = 1000 [, $sEasing = "easeOutQuad"]])
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sSelector` | String | CSS selector (e.g., `".box"`, `"#myId"`) |
| `$aProperties` | Array | 1D array of `[Property, Value]` pairs, e.g. `["translateX", "250px", "rotate", "360deg"]` |
| `$iDuration` | Integer | Duration in milliseconds (default: `1000`) |
| `$sEasing` | String | Easing function name or constant (default: `"easeOutQuad"`) |

#### `_WV2Anim_AnimateEx`
Extended animation with a raw JSON options string for full Anime.js configuration.

```autoit
_WV2Anim_AnimateEx($sSelector, $sJsonOptions)
```

### Easing Constants (`WV2_Animation.au3`)

| Constant | Value |
|----------|-------|
| `$WV2ANIM_EASE_LINEAR` | `"linear"` |
| `$WV2ANIM_EASE_INQUAD` | `"easeInQuad"` |
| `$WV2ANIM_EASE_OUTQUAD` | `"easeOutQuad"` |
| `$WV2ANIM_EASE_INOUTQUAD` | `"easeInOutQuad"` |
| `$WV2ANIM_EASE_INCUBIC` | `"easeInCubic"` |
| `$WV2ANIM_EASE_OUTCUBIC` | `"easeOutCubic"` |
| `$WV2ANIM_EASE_INOUTCUBIC` | `"easeInOutCubic"` |
| `$WV2ANIM_EASE_INEXPO` | `"easeInExpo"` |
| `$WV2ANIM_EASE_OUTEXPO` | `"easeOutExpo"` |
| `$WV2ANIM_EASE_INOUTEXPO` | `"easeInOutExpo"` |
| `$WV2ANIM_EASE_INELASTIC` | `"easeInElastic"` |
| `$WV2ANIM_EASE_OUTELASTIC` | `"easeOutElastic"` |
| `$WV2ANIM_EASE_INOUTELASTIC` | `"easeInOutElastic"` |
| `$WV2ANIM_EASE_SPRING` | `"spring(1, 80, 10, 0)"` |

### Timeline

#### `_WV2Anim_Timeline`
Creates a new timeline and returns its ID string.

```autoit
$sTimelineId = _WV2Anim_Timeline($bAutoplay = True)
```

#### `_WV2Anim_TimelineAdd`
Adds an animation step to a timeline.

```autoit
_WV2Anim_TimelineAdd($sTimelineID, $sSelector, $aProperties [, $iDuration = 1000 [, $sEasing = "easeOutQuad" [, $iOffset = 0]]])
```

| Offset (`$iOffset`) | Meaning |
|---------------------|---------|
| `0` | Immediately after previous step |
| `"+=500"` | 500 ms after previous step ends |
| `"-=200"` | 200 ms overlap with previous step |

#### Timeline Controls

```autoit
_WV2Anim_TimelinePlay($sTimelineID)
_WV2Anim_TimelinePause($sTimelineID)
_WV2Anim_TimelineRestart($sTimelineID)
_WV2Anim_TimelineReverse($sTimelineID)
```

### Stagger Effects

#### `_WV2Anim_Stagger`
Animates multiple elements with a staggered delay between targets.

```autoit
_WV2Anim_Stagger($sSelector, $aProperties [, $iDelay = 100 [, $iDuration = 1000 [, $sEasing = "easeOutQuad"]]])
```

### HTML, JS & Control

```autoit
_WV2Anim_SetHTML($sHTML)
_WV2Anim_ExecuteJS($sScript)
_WV2Anim_Stop($sSelector)
_WV2Anim_StopAll()
```

### JavaScript Wrapper Helpers (`Extensions/WV2_Animation/Include/js/animation-wrapper.js`)

When `animation-wrapper.js` is loaded alongside `WV2_Animation.au3`, additional helper methods are available via `_WV2Anim_ExecuteJS()`:

```autoit
; Built-in effects
_WV2Anim_ExecuteJS("WV2Anim.shake('.box', 15, 500)")
_WV2Anim_ExecuteJS("WV2Anim.pulse('.box', 1.2, 600)")
_WV2Anim_ExecuteJS("WV2Anim.bounce('.box', 60, 1000)")
_WV2Anim_ExecuteJS("WV2Anim.fadeIn('.box', 800)")
_WV2Anim_ExecuteJS("WV2Anim.fadeOut('.box', 800)")
_WV2Anim_ExecuteJS("WV2Anim.slideInLeft('.box', 100, 800)")
_WV2Anim_ExecuteJS("WV2Anim.slideInRight('.box', 100, 800)")

; SVG & counter helpers
_WV2Anim_ExecuteJS("WV2Anim.drawPath('#logo-path', 2000, 'easeInOutQuad')")
_WV2Anim_ExecuteJS("WV2Anim.morphPath('#path1', 'M 10 10 L 90 90', 1500)")
_WV2Anim_ExecuteJS("WV2Anim.animateNumber('#counter', 0, 100, 2000, 0)")
```

## Examples

### Chained Animation (Timeline)

```autoit
Local $sTimeline = _WV2Anim_Timeline(False)
Local $aStep1[2] = ["translateX", 250]
Local $aStep2[2] = ["rotate", "1turn"]
Local $aStep3[2] = ["scale", 1.5]

_WV2Anim_TimelineAdd($sTimeline, ".box", $aStep1, 500)
_WV2Anim_TimelineAdd($sTimeline, ".box", $aStep2, 500)
_WV2Anim_TimelineAdd($sTimeline, ".box", $aStep3, 300)
_WV2Anim_TimelinePlay($sTimeline)
```

### Stagger Grid

```autoit
; Animate .grid-item elements with 50 ms delay between each
Local $aProps[2] = ["opacity", 1]
_WV2Anim_Stagger(".grid-item", $aProps, 50, 500, $WV2ANIM_EASE_OUTQUAD)
```

## Performance Tips

1. **Use transforms** (`translateX`, `translateY`, `rotate`, `scale`) over layout properties for GPU-accelerated rendering.
2. **Add `will-change: transform`** in CSS for frequently animated elements.
3. **Avoid animating** layout properties (`width`, `height`, `margin`) when transforms work.

## See Also

- [Home](Home) - Main documentation
- [WV2React Framework](WV2React-Framework) - UI components
- [WV2_Chart](WV2_Chart) - Chart extension
