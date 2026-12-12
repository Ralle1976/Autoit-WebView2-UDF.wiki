# WV2React Framework

Das WV2React Framework ist eine Erweiterung fuer die WebView2 UDF, die moderne UI-Komponenten und ein React-inspiriertes Programmiermodell bereitstellt.

## Ueberblick

WV2React ermoeglicht die Erstellung moderner Web-basierter Benutzeroberflaechen in AutoIt-Anwendungen. Das Framework bietet:

- **29 vorgefertigte UI-Komponenten** (plus Grid- und Map-Module)
- **Dual-Mode Rendering** (DOM API oder React 18)
- **Light/Dark Mode Theming**
- **Bidirektionales Event-System**
- **Grid mit Sortierung, Filterung, Paginierung** (`WV2React_Grid.au3`)
- **Leaflet.js Kartenintegration** (`WV2React_Map.au3`)

## Render-Modi

Das Framework unterstuetzt zwei Rendering-Engines:

| Modus | Beschreibung | Vorteile |
|-------|--------------|----------|
| **dom** (Standard) | Vanilla JavaScript mit DOM API | 0 KB Overhead, schnellerer Load |
| **react** | React 18 mit Virtual DOM | Deklarativ, effiziente Updates |

### Wann welchen Modus verwenden?

- **DOM-Modus**: Einfache UIs, Performance-kritische Anwendungen, wenige dynamische Updates
- **React-Modus**: Komplexe UIs, viele dynamische Updates, deklarative Programmierung bevorzugt

## Installation

### 1. Framework kopieren

Kopieren Sie den `ReactFramework` Ordner (zusammen mit `Include/` und den DLLs aus `bin/`) in Ihr Projekt:

```
MeinProjekt/
├── MeinScript.au3
├── Include/                   ; Core WebView2 UDF + DLLs
└── ReactFramework/
    ├── Include/
    │   ├── WV2React_Core.au3
    │   ├── WV2React_Grid.au3
    │   ├── WV2React_Map.au3
    │   ├── WV2React_UI.au3
    │   └── js/
    │       ├── all-components.js
    │       ├── components/
    │       ├── dom/           ; DOM API Komponenten
    │       └── react/         ; React Komponenten
    └── Examples/
```

### 2. DLLs bereitstellen

Stellen Sie die WebView2-DLLs aus dem `bin/` Verzeichnis im Skript-Verzeichnis, `bin/` oder `Include/` bereit:

- `WebView2Loader_x64.dll` / `WebView2Loader_x86.dll`
- `WebView2Helper_x64.dll` / `WebView2Helper_x86.dll` (optional, AutoIt-nativer Fallback vorhanden)

### 3. Framework einbinden

```autoit
#include "ReactFramework\Include\WV2React_Core.au3"
```

## Grundlegende Verwendung

### Minimales Beispiel

```autoit
#include <GUIConstantsEx.au3>
#include <WinAPI.au3>
#include "ReactFramework\Include\WV2React_Core.au3"

; GUI erstellen
Local $hGUI = GUICreate("WV2React Demo", 800, 600)
GUISetState(@SW_SHOW)

; Framework initialisieren
; Parameter: $hGUI, $x, $y, $width, $height, $theme, $primaryColor, $renderMode
; $renderMode: "dom" (Standard, 0 KB Overhead) oder "react" (React 18)
Local $oWebView = _WV2React_Init($hGUI, 0, 0, 800, 600, "light", "#3B82F6", "dom")
If @error Then Exit MsgBox(16, "Fehler", "WebView2 konnte nicht initialisiert werden")

; Event-Handler registrieren
_WV2React_OnEvent(_OnComponentEvent)

; Komponente erstellen: _WV2React_CreateComponent($sType, $sId, $aOptions)
Local $aOptions[2] = ["text", "Klick mich!"]
_WV2React_CreateComponent("button", "myButton", $aOptions)

; Hauptschleife (WICHTIG: Mit Message-Pump!)
Local $tMSG = DllStructCreate("hwnd;uint;wparam;lparam;dword;int[2]")
While True
    If GUIGetMsg() = $GUI_EVENT_CLOSE Then ExitLoop

    ; Windows Messages verarbeiten (KRITISCH fuer WebView2!)
    While DllCall("user32.dll", "bool", "PeekMessageW", "struct*", $tMSG, "hwnd", 0, "uint", 0, "uint", 0, "uint", 1)[0]
        DllCall("user32.dll", "bool", "TranslateMessage", "struct*", $tMSG)
        DllCall("user32.dll", "lresult", "DispatchMessageW", "struct*", $tMSG)
    WEnd

    _WV2React_ProcessEvents()
    Sleep(10)
WEnd

_WebView2_Close($oWebView)

Func _OnComponentEvent($sType, $sComponentId, $sData)
    ConsoleWrite("Event: " & $sType & " von " & $sComponentId & @CRLF)
EndFunc
```

### React-Modus aktivieren

```autoit
; React-Modus - laedt React 18 CDN (~130 KB)
Local $oWebView = _WV2React_Init($hGUI, 0, 0, 800, 600, "light", "#3B82F6", "react")
```

## API-Referenz

### Core-Funktionen (`WV2React_Core.au3`)

#### `_WV2React_Init`
Initialisiert das Framework.

```autoit
$oWebView = _WV2React_Init($hGUI, $iX, $iY, $iWidth, $iHeight, $sTheme = "light", $sPrimaryColor = "", $sRenderMode = "dom")
```

| Parameter | Typ | Beschreibung |
|-----------|-----|--------------|
| `$hGUI` | Handle | GUI-Handle |
| `$iX`, `$iY` | Integer | Position |
| `$iWidth`, `$iHeight` | Integer | Groesse |
| `$sTheme` | String | `"light"` oder `"dark"` |
| `$sPrimaryColor` | String | Hex-Farbe (z.B. `"#3B82F6"`) |
| `$sRenderMode` | String | `"dom"` (Standard) oder `"react"` |

#### `_WV2React_CreateComponent`
Erstellt eine UI-Komponente.

```autoit
_WV2React_CreateComponent($sType, $sId, $aOptions = Default)
```

| Parameter | Typ | Beschreibung |
|-----------|-----|--------------|
| `$sType` | String | Komponententyp (z.B. `"button"`, `"card"`, `"grid"`, `"map"`) |
| `$sId` | String | Eindeutige Komponenten-ID |
| `$aOptions` | Array / JSON-String | Optional: Key-Value Paare oder JSON-String fuer Optionen |

#### `_WV2React_UpdateComponent`
Aktualisiert eine Komponente.

```autoit
_WV2React_UpdateComponent($sId, $aData)
```

#### `_WV2React_GetComponentState`
Fragt den aktuellen Komponenten-Status ab.

```autoit
Local $sState = _WV2React_GetComponentState($sId)
```

#### `_WV2React_DestroyComponent`
Entfernt eine Komponente.

```autoit
_WV2React_DestroyComponent($sId)
```

#### `_WV2React_SetTheme`
Wechselt zwischen Light und Dark Mode.

```autoit
_WV2React_SetTheme("dark")  ; oder "light"
```

#### `_WV2React_SetPrimaryColor`
Setzt die Primaerfarbe fuer alle Komponenten.

```autoit
_WV2React_SetPrimaryColor("#10B981")  ; Gruen
```

## Verfuegbare Komponenten (`WV2React_UI.au3`)

Die 29 Komponenten unter `ReactFramework/Include/js/dom/components/` bzw. `react/components/` koennen direkt ueber die typisierten Helper-Funktionen in `WV2React_UI.au3` erstellt werden (inklusive `#include "ReactFramework\Include\WV2React_UI.au3"`):

### Basis-Eingabe (7)

| Komponente | UI-Helper | Optionen / Parameter |
|------------|-----------|----------------------|
| WV2Button | `_WV2React_CreateButton($sId, $sText, ...)` | text, variant, size, icon |
| WV2Input | `_WV2React_CreateInput($sId, ...)` | type, placeholder, label, value |
| WV2Textarea | `_WV2React_CreateTextarea($sId, ...)` | placeholder, label, value, rows |
| WV2Checkbox | `_WV2React_CreateCheckbox($sId, $sLabel, ...)` | label, checked |
| WV2Radio | `_WV2React_CreateRadioGroup($sId, $sLabel, $aOptions, ...)` | label, options, value |
| WV2Switch | `_WV2React_CreateSwitch($sId, $sLabel, ...)` | label, checked |
| WV2Select | `_WV2React_CreateSelect($sId, $sLabel, $aOptions, ...)` | label, options, value, placeholder |

### Erweiterte Eingabe (5)

| Komponente | UI-Helper | Optionen / Parameter |
|------------|-----------|----------------------|
| WV2DatePicker | `_WV2React_CreateDatePicker($sId, ...)` | label, value, min, max |
| WV2TimePicker | `_WV2React_CreateTimePicker($sId, ...)` | label, value |
| WV2ColorPicker | `_WV2React_CreateColorPicker($sId, ...)` | label, value |
| WV2Slider | `_WV2React_CreateSlider($sId, ...)` | label, value, min, max, step |
| WV2FileUpload | `_WV2React_CreateFileUpload($sId, ...)` | label, accept, multiple |

### Navigation (4)

| Komponente | UI-Helper | Optionen / Parameter |
|------------|-----------|----------------------|
| WV2Tabs | `_WV2React_CreateTabs($sId, $aTabs, ...)` | tabs, active |
| WV2Breadcrumb | `_WV2React_CreateBreadcrumb($sId, $aItems)` | items |
| WV2Pagination | `_WV2React_CreatePagination($sId, $iTotal, ...)` | total, perPage, current |
| WV2Stepper | `_WV2React_CreateStepper($sId, $aSteps, ...)` | steps, active |

### Feedback (5)

| Komponente | UI-Helper | Optionen / Parameter |
|------------|-----------|----------------------|
| WV2Alert | `_WV2React_CreateAlert($sId, $sMessage, ...)` | message, type, title, dismissable |
| WV2Progress | `_WV2React_CreateProgress($sId, ...)` | value, label, color |
| WV2Spinner | `_WV2React_CreateSpinner($sId, ...)` | size, color |
| WV2Toast | `_WV2React_ShowToast($sMessage, ...)` | message, type, duration |
| WV2Modal | `_WV2React_CreateModal($sId, $sTitle, $sContent, ...)` | title, content, showClose |

### Anzeige & Spezial (8)

| Komponente | UI-Helper | Optionen / Parameter |
|------------|-----------|----------------------|
| WV2Badge | `_WV2React_CreateBadge($sId, $sText, ...)` | text, variant |
| WV2Avatar | `_WV2React_CreateAvatar($sId, ...)` | src, name, size |
| WV2Tag | `_WV2React_CreateTag($sId, $sText, ...)` | text, color, removable |
| WV2Divider | `_WV2React_CreateDivider($sId, ...)` | text, orientation |
| WV2StatCard | `_WV2React_CreateStatCard($sId, $sTitle, $sValue, ...)` | title, value, icon, change, positive |
| WV2Accordion | `_WV2React_CreateAccordion($sId, $aItems, ...)` | items, multiple |
| WV2Chart | `_WV2React_CreateChart($sId, $sType, $sDataJson)` | type, dataJson |
| WV2TreeView | `_WV2React_CreateTreeView($sId, $sNodesJson)` | nodesJson |

> **Sicherheitshinweis:** Die UI-Bibliothek akzeptiert bewusst HTML in Feldern wie `text`, `content` und `icon`. Daten aus nicht vertrauenswuerdigen Webseiten oder Datenbanken duerfen nicht unescaped an diese Properties uebergeben werden (siehe [SECURITY.md](https://github.com/Ralle1976/Autoit-WebView2-UDF/blob/main/SECURITY.md)).

## Grid-Komponente (`WV2React_Grid.au3`)

Die Grid-Komponente bietet Sortierung, Filterung und Paginierung fuer tabellarische Daten.

### Grid erstellen

```autoit
#include "ReactFramework\Include\WV2React_Grid.au3"

; Spalten definieren
Local $aColumns[3][2] = [ _
    ["id", "ID"], _
    ["name", "Name"], _
    ["email", "E-Mail"] _
]

; Daten
Local $aData[2][3] = [ _
    [1, "Max Mustermann", "max@example.com"], _
    [2, "Anna Schmidt", "anna@example.com"] _
]

; Grid erstellen
_WV2React_CreateGrid("myGrid", $aColumns, $aData)
```

### Grid-Funktionen

```autoit
; Daten aktualisieren
_WV2React_UpdateGridData("myGrid", $aNewData)

; Auswahl abrufen
Local $aSelection = _WV2React_GetGridSelection("myGrid")

; Filtern
_WV2React_SetGridFilter("myGrid", "Suchbegriff")

; Sortieren
_WV2React_SortGrid("myGrid", "name", "asc")
```

## Map-Komponente (`WV2React_Map.au3`)

Integration von Leaflet.js fuer interaktive Karten.

### Karte erstellen

```autoit
#include "ReactFramework\Include\WV2React_Map.au3"

; Karte erstellen (Berlin, Zoom 12)
_WV2React_CreateMap("myMap", 52.52, 13.405, 12)

; Marker hinzufuegen: _WV2React_AddMapMarker($sMapId, $nLat, $nLng, [$sPopup], [$sColor], [$sMarkerId])
_WV2React_AddMapMarker("myMap", 52.52, 13.405, "Berlin", "#3B82F6", "marker1")

; Marker entfernen (ueber Marker-Index)
_WV2React_RemoveMapMarker("myMap", 0)

; Alle Marker loeschen
_WV2React_ClearMapMarkers("myMap")

; Kartenzentrum setzen
_WV2React_SetMapCenter("myMap", 48.137, 11.576)  ; Muenchen
```

## Theming

### Theme wechseln

```autoit
; Dark Mode aktivieren
_WV2React_SetTheme("dark")

; Light Mode aktivieren
_WV2React_SetTheme("light")
```

### Primaerfarbe aendern

```autoit
; Blau (Standard)
_WV2React_SetPrimaryColor("#3B82F6")

; Gruen
_WV2React_SetPrimaryColor("#10B981")

; Rot
_WV2React_SetPrimaryColor("#EF4444")

; Lila
_WV2React_SetPrimaryColor("#8B5CF6")
```

## Event-Handling

### Event-Handler registrieren

```autoit
_WV2React_OnEvent(_MeinEventHandler)

Func _MeinEventHandler($sEventType, $sComponentId, $sData)
    Switch $sEventType
        Case "click"
            ConsoleWrite("Klick auf: " & $sComponentId & @CRLF)
        Case "change"
            ConsoleWrite("Aenderung: " & $sData & @CRLF)
        Case "select"
            ConsoleWrite("Auswahl: " & $sData & @CRLF)
    EndSwitch
EndFunc
```

### Verfuegbare Events

| Event | Beschreibung | Komponenten |
|-------|--------------|-------------|
| click | Klick-Ereignis | Button, Badge, etc. |
| change | Wert geaendert | Input, Select, Checkbox, etc. |
| select | Element ausgewaehlt | Grid, Tabs |
| submit | Formular abgesendet | Form |
| close | Geschlossen | Modal, Toast |

## Technische Details

### Architektur

```
┌─────────────────────────────────────────────────────────────────┐
│                    AutoIt Anwendung                             │
├─────────────────────────────────────────────────────────────────┤
│                    WV2React_Core.au3                            │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ _WV2React_Init($renderMode = "dom" | "react")           │    │
│  └─────────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────────┤
│                    WebView2                                      │
│  ┌─────────────────────┐  ┌─────────────────────────────────┐   │
│  │ DOM-Modus           │  │ React-Modus                     │   │
│  │ js/dom/             │  │ js/react/                       │   │
│  │ - Vanilla JS        │  │ - React 18 CDN                  │   │
│  │ - 0 KB Overhead     │  │ - React.createElement()         │   │
│  │ - document.create() │  │ - Virtual DOM                   │   │
│  └─────────────────────┘  └─────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                    Tailwind CSS (CDN)                            │
└─────────────────────────────────────────────────────────────────┘
```

### Komponenten-Ordnerstruktur

```
Include/js/
├── all-components.js
├── components/
├── dom/                    ; DOM API Variante (Standard)
│   ├── all-components.js   ; Alle Komponenten gebundelt
│   └── components/         ; 29 einzelne Komponenten-Dateien
└── react/                  ; React Variante
    ├── all-components.js   ; React.createElement() Komponenten
    └── components/         ; 29 einzelne Komponenten-Dateien
```

## Wichtige Hinweise

### Message-Pump erforderlich

WebView2 benoetigt eine korrekte Windows Message-Verarbeitung. In einer eigenen Endlosschleife mit `GUIGetMsg()` sorgt die `PeekMessageW`-Schleife zusammen mit `_WV2React_ProcessEvents()` fuer zuverlaessige Event-Auslieferung:

```autoit
Local $tMSG = DllStructCreate("hwnd;uint;wparam;lparam;dword;int[2]")
While True
    If GUIGetMsg() = $GUI_EVENT_CLOSE Then ExitLoop

    While DllCall("user32.dll", "bool", "PeekMessageW", "struct*", $tMSG, "hwnd", 0, "uint", 0, "uint", 0, "uint", 1)[0]
        DllCall("user32.dll", "bool", "TranslateMessage", "struct*", $tMSG)
        DllCall("user32.dll", "lresult", "DispatchMessageW", "struct*", $tMSG)
    WEnd

    _WV2React_ProcessEvents()
    Sleep(10)
WEnd
```

### DLLs erforderlich

Die Loader-DLLs (und optionalen Helper-DLLs) fuer x86/x64 muessen im Skript-Verzeichnis, in `bin/` oder in `Include/` liegen.

## Beispiele

### Showcase

Die vollstaendige Showcase-Demo zeigt die UI-Komponenten mit Dual-Mode Switcher und Light/Dark Theme:

```
ReactFramework\Examples\ReactFramework_Showcase.au3
```

Startet im Vollbildmodus. Beenden mit `ESC` oder ueber das Menue.

### StandortManager

Ein Praxis-Beispiel mit Grid und Map:

```
ReactFramework\Examples\StandortManager.au3
```

## Siehe auch

- [API Reference](API-Reference)
- [JavaScript Communication](JavaScript-Communication)
- [Examples](Examples)
