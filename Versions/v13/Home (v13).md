## LUX-Components

- [LUX-Components](#lux-components)
- [Demo](#demo)
- [Update Guide](#update-guide)
- [Theme](#theme)
- [Config](#config)
- [Layout](#layout)
- [Modules](#modules)
  - [Action-Module](#action-module)
  - [Common-Module](#common-module)
  - [Directives-Module](#directives-module)
  - [Error-Module](#error-module)
  - [File-Preview-Module](#file-preview-module)
  - [Filter-Module](#filter-module)
  - [Form-Module](#form-module)
  - [Html-Module](#html-module)
  - [Icon-Module](#icon-module)
  - [Layout-Module](#layout-module)
  - [Lookup-Module](#lookup-module)
  - [Markdown-Module](#markdown-module)
- [Pipes-Module](#pipes-module)
  - [Popup-Module](#popup-module)
- [Util](#util)

## Demo

Live-Demo vom Zweig (develop):

- <https://lux-demo-dev.applicationplatform.gfi.ihk.de>

Live-Demo vom Zweig (master):

- <https://lux-demo.applicationplatform.gfi.ihk.de>

Die Demo kann auch lokal ausgeführt werden:

- LUX-Components via Git herunterladen.
- In das entsprechende Verzeichnis wechseln.
- npm install ausführen.
- ng serve ausführen.
- <http://localhost:4200/> öffnen.
- Ausprobieren!

## Update Guide

Details sind auf der [Update Guide](update-guide)-Seite beschrieben.

## Theme

Das LUX-Theme ist ein eigenständiges Projekt [lux-components-theme](https://github.com/IHK-GfI/lux-components-theme) und wird als Abhängigkeit ins LUX-Componentsprojekt eingebunden.

## Config

Die LUX-Components können über die globale Konfiguration angepasst werden.
Details befinden sich auf der [Config](config-(v13))-Seite.

## Layout

Es wird empfohlen, das Layout mit den Components aus dem [Layout-Module](#layout-module) zu erstellen.
Die Anwendung sollte mit [lux-card](lux‐card-(v13))s und [lux-layout-card-row](lux‐layout‐card‐row-(v13))s strukturiert werden.
Für Formularelemente (z.B. [lux-input](lux‐input-(v13))) gibt es die [lux-layout-form-row](lux‐layout‐form‐row-(v13)).

## Modules

### Action-Module

- [lux-button](lux‐button-(v13))
- [lux-link](lux‐link-(v13))
- [lux-menu](lux‐menu-(v13))

### Common-Module

- [lux-badge](lux‐badge-(v13))
- [lux-label](lux‐label-(v13))
- [lux-message-box](lux‐message‐box-(v13))
- [lux-progress](lux‐progress-(v13))
- [lux-table](lux‐table-(v13))

### Directives-Module

- [luxAriaDescribedby](luxariadescribedby-(v13))
- [luxAriaExpanded](luxariaexpanded-(v13))
- [luxAriaHasPopup](luxariahaspopup-(v13))
- [luxAriaHidden](luxariahidden-(v13))
- [luxAriaLabel](luxarialabel-(v13))
- [luxAriaRole](luxariarole-(v13))
- [luxBadgeNotification](luxbadgenotification-(v13))
- [luxInfiniteScroll](luxinfinitescroll-(v13))
- [luxRipple](luxripple-(v13))
- [luxTabIndex](luxtabindex-(v13))
- [luxTooltip](luxtooltip-(v13))

### Error-Module

- [lux-error-page](lux‐error‐page-(v13))
- [lux-http-error](lux‐http‐error-(v13))

### File-Preview-Module

- [lux-file-preview](lux‐file‐preview-(v13))

### Filter-Module

- [lux-filter-form](lux‐filter‐form-(v13))

### Form-Module

- [lux-autocomplete](lux‐autocomplete-(v13))
- [lux-checkbox](lux‐checkbox-(v13))
- [lux-chips](lux‐chips-(v13))
- [lux-datepicker](lux‐datepicker-(v13))
- [lux-file-input](lux‐file‐input-(v13))
- [lux-file-list](lux‐file‐list-(v13))
- [lux-file-upload](lux‐file‐upload-(v13))
- [lux-input](lux‐input-(v13))
- [lux-radio](lux‐radio-(v13))
- [lux-select](lux‐select-(v13))
- [lux-slider](lux‐slider-(v13))
- [lux-textarea](lux‐textarea-(v13))
- [lux-toggle](lux‐toggle-(v13))

### Html-Module

- [lux-html](lux‐html-(v13))

### Icon-Module

- [lux-icon](lux‐icon-(v13))
- [lux-image](lux‐image-(v13))

### Layout-Module

- [lux-accordion](lux‐accordion-(v13))
- [lux-app-content](lux‐app‐content-(v13))
- [lux-app-footer](lux‐app‐footer-(v13))
- [lux-app-header](lux‐app‐header-(v13))
- [lux-card](lux‐card-(v13))
- [lux-divider](lux‐divider-(v13))
- [lux-layout-card-row](lux‐layout‐card‐row-(v13))
- [lux-layout-form-row](lux‐layout‐form‐row-(v13))
- [lux-list](lux‐list-(v13))
- [lux-master-detail](lux‐master‐detail-(v13))
- [lux-panel](lux‐panel-(v13))
- [lux-stepper](lux‐stepper-(v13))
- [lux-stepper-large](lux‐stepper‐large-(v13))
- [lux-tabs](lux‐tabs-(v13))
- [lux-tile](lux‐tile-(v13))

### Lookup-Module

- [lux-lookup-autocomplete](lux‐lookup‐autocomplete-(v13))
- [lux-lookup-combobox](lux‐lookup‐combobox-(v13))
- [lux-lookup-label](lux‐lookup‐label-(v13))

### Markdown-Module

- [lux-markdown](lux‐markdown-(v13))

## Pipes-Module

- [luxPropertyFromObject](luxpropertyfromobject-(v13))
- [luxRelativeTimestamp](luxrelativetimestamp-(v13))
- [luxRenderProperty](luxrenderproperty-(v13))

### Popup-Module

- [lux-dialog](lux‐dialog-(v13))
- [lux-snackbar](lux‐snackbar-(v13))

## Util

Details sind auf der [Util](util-(v13))-Seite beschrieben.
