# WV2_Chart Extension

Data visualization extension for WebView2 UDF using Chart.js 4.4.1.

## Overview

WV2_Chart integrates Chart.js into AutoIt applications via WebView2, enabling interactive charts with minimal code.

## Features

- **6 Chart Types**: Line, Bar, Pie, Doughnut, Radar, Polar Area
- **Real-time Updates**: Update chart data dynamically
- **Theming**: Light/Dark mode support
- **Events**: Click callbacks for interactivity
- **Optional CSP Hardening**: Pass `$bCSP = True` to `_WV2Chart_Init()` to lock down external hosts except the Chart.js CDN
- **CDN-based**: Chart.js 4.4.1 loaded from jsDelivr CDN (no local JS bundle needed)

## Installation

1. Copy `Extensions/WV2_Chart/` (and core `Include/` + `bin/` DLLs) to your project
2. Include the main file:

```autoit
#include "Extensions\WV2_Chart\Include\WV2_Chart.au3"
```

## Quick Start

```autoit
#include <GUIConstantsEx.au3>
#include "Extensions\WV2_Chart\Include\WV2_Chart.au3"

; Create GUI
Local $hGUI = GUICreate("Chart Demo", 800, 600)
GUISetState(@SW_SHOW)

; Initialize WV2_Chart
Local $aWebView = _WV2Chart_Init($hGUI, 10, 10, 780, 580)
If @error Then Exit MsgBox(16, "Error", "Init failed")

; Create Line Chart: $aDatasets is a 2D array [n][0]=Label, [n][1]=Data-Array, [n][2]=Color (optional)
Local $aLabels[5] = ["Jan", "Feb", "Mar", "Apr", "May"]
Local $aSalesData[5] = [65, 59, 80, 81, 56]
Local $aDatasets[1][2] = [["Sales", $aSalesData]]

_WV2Chart_Create("chart1", $WV2CHART_TYPE_LINE, $aLabels, $aDatasets)

; Main loop
While GUIGetMsg() <> $GUI_EVENT_CLOSE
    Sleep(10)
WEnd

_WebView2_Close($aWebView)
```

## API Reference

### Initialization

#### `_WV2Chart_Init`
Initializes WebView2 with Chart.js.

```autoit
$aWebView = _WV2Chart_Init($hGUI, $iX, $iY, $iWidth, $iHeight [, $sTheme = "light" [, $bCSP = False]])
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `$hGUI` | Handle | Parent GUI handle |
| `$iX`, `$iY` | Integer | Position |
| `$iWidth`, `$iHeight` | Integer | Size |
| `$sTheme` | String | `"light"` or `"dark"` (default: `"light"`) |
| `$bCSP` | Boolean | (Optional) `True` injects a strict Content-Security-Policy meta tag allowing only inline code and the Chart.js CDN (default: `False`) |

### Chart Creation

#### `_WV2Chart_Create`
Creates a new chart.

```autoit
_WV2Chart_Create($sId, $sType, $aLabels, $aDatasets [, $aOptions = Default])
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sId` | String | Unique chart ID |
| `$sType` | String | Chart type constant (`$WV2CHART_TYPE_*`) |
| `$aLabels` | 1D Array | X-axis labels |
| `$aDatasets` | 2D Array | `[n][0]` = Dataset label, `[n][1]` = 1D numeric data array, `[n][2]` = Background color (optional) |
| `$aOptions` | String | JSON string with Chart.js options (optional) |

### Chart Types

| Constant | Value | Description |
|----------|-------|-------------|
| `$WV2CHART_TYPE_LINE` | `"line"` | Line chart |
| `$WV2CHART_TYPE_BAR` | `"bar"` | Bar chart |
| `$WV2CHART_TYPE_PIE` | `"pie"` | Pie chart |
| `$WV2CHART_TYPE_DOUGHNUT` | `"doughnut"` | Doughnut chart |
| `$WV2CHART_TYPE_RADAR` | `"radar"` | Radar chart |
| `$WV2CHART_TYPE_POLAR` | `"polarArea"` | Polar area chart |

### Data Updates

#### `_WV2Chart_Update`
Updates a chart with new labels and datasets.

```autoit
_WV2Chart_Update($sId, $aLabels, $aDatasets)
```

#### `_WV2Chart_UpdateDataset`
Fast update for a single dataset (ideal for real-time updates).

```autoit
_WV2Chart_UpdateDataset($sId, $iDatasetIndex, $aData)
```

#### `_WV2Chart_GetChartData`
Reads the current chart data as JSON (experimental).

```autoit
Local $sJson = _WV2Chart_GetChartData($sId)
```

### Theming

#### `_WV2Chart_SetTheme`
Switches between light and dark mode (`$WV2CHART_THEME_LIGHT` / `$WV2CHART_THEME_DARK`).

```autoit
_WV2Chart_SetTheme("dark")  ; or "light"
```

### Events

#### `_WV2Chart_OnClick`
Registers a global click callback function reference for chart clicks.

```autoit
_WV2Chart_OnClick(_MyClickHandler)

Func _MyClickHandler($sChartId, $iDatasetIndex, $iDataIndex)
    ConsoleWrite("Clicked: " & $sChartId & " dataset=" & $iDatasetIndex & " index=" & $iDataIndex & @CRLF)
EndFunc
```

### Cleanup

#### `_WV2Chart_Destroy`
Removes a single chart.

```autoit
_WV2Chart_Destroy($sId)
```

#### `_WV2Chart_Clear`
Removes all charts.

```autoit
_WV2Chart_Clear()
```

## Examples

### Multi-Dataset Chart

```autoit
Local $aLabels[4] = ["Q1", "Q2", "Q3", "Q4"]
Local $aData2023[4] = [100, 120, 115, 130]
Local $aData2024[4] = [110, 125, 140, 155]

Local $aDatasets[2][3] = [ _
    ["2023", $aData2023, "#3B82F6"], _
    ["2024", $aData2024, "#10B981"] _
]

_WV2Chart_Create("comparison", $WV2CHART_TYPE_BAR, $aLabels, $aDatasets)
```

### Real-time Update

```autoit
; In timer or loop
Local $aNewData[5] = [Random(50,100,1), Random(50,100,1), Random(50,100,1), Random(50,100,1), Random(50,100,1)]
_WV2Chart_UpdateDataset("realtime", 0, $aNewData)
```

### Custom Chart.js Options

```autoit
Local $sOptions = '{"responsive":true,"plugins":{"title":{"display":true,"text":"Custom Chart"}}}'
_WV2Chart_Create("custom", $WV2CHART_TYPE_LINE, $aLabels, $aDatasets, $sOptions)
```

## See Also

- [Home](Home) - Main documentation
- [WV2React Framework](WV2React-Framework) - UI components
- [WV2_Animation](WV2_Animation) - Animation extension
