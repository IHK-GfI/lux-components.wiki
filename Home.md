# LUX-Components

- [LUX-Components](#lux-components)
  - [Demos](#demos)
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
    - [Tenant-Module](#tenant-module)
  - [Util](#util)

## Demos

- [Develop](https://lux-demo-dev.applicationplatform.gfi.ihk.de)
- [Master](https://lux-demo.applicationplatform.gfi.ihk.de)

Die Demo kann auch lokal ausgeführt werden:

- LUX-Components via Git herunterladen.
- In das entsprechende Verzeichnis wechseln.
- `npm install` ausführen.
- `ng serve` ausführen.
- <http://localhost:4200/> öffnen.
- Ausprobieren!

## Update Guide

Details sind auf der [Update Guide](update-guide)-Seite beschrieben.

## Theme

Das LUX-Theme ist ein eigenständiges Projekt [lux-components-theme](https://github.com/IHK-GfI/lux-components-theme) und wird als Abhängigkeit ins LUX-Componentsprojekt eingebunden.

## Config

Die LUX-Components können über die globale Konfiguration angepasst werden.
Details befinden sich auf der [Config](config)-Seite.

## Layout

Es wird empfohlen, das Layout mit den Components aus dem [Layout-Module](#layout-module) zu erstellen.
Die Anwendung sollte mit [lux-card](lux‐card)s und [lux-layout-card-row](lux‐layout‐card‐row)s strukturiert werden.
Für Formularelemente (z.B. [lux-input](lux‐input)) gibt es die [lux-layout-form-row](lux‐layout‐form‐row).

## Modules

### Action-Module

- [lux-button](lux‐button)
- [lux-link](lux‐link)
- [lux-link-plain](lux‐link‐plain)
- [lux-menu](lux‐menu)

### Common-Module

- [lux-badge](lux‐badge)
- [lux-label](lux‐label)
- [lux-message-box](lux‐message‐box)
- [lux-progress](lux‐progress)
- [lux-table](lux‐table)
- [lux-textbox](lux‐textbox)

### Directives-Module

- [luxAriaDescribedby](luxariadescribedby)
- [luxAriaExpanded](luxariaexpanded)
- [luxAriaHasPopup](luxariahaspopup)
- [luxAriaHidden](luxariahidden)
- [luxAriaLabel](luxarialabel)
- [luxAriaRole](luxariarole)
- [luxBadgeNotification](luxbadgenotification)
- [luxInfiniteScroll](luxinfinitescroll)
- [luxRipple](luxripple)
- [luxTabIndex](luxtabindex)
- [luxTooltip](luxtooltip)

### Error-Module

- [lux-error-page](lux‐error‐page)
- [lux-http-error](lux‐http‐error)

### File-Preview-Module

- [lux-file-preview](lux‐file‐preview)

### Filter-Module

- [lux-filter-form](lux‐filter‐form)

### Form-Module

- [lux-autocomplete](lux‐autocomplete)
- [lux-checkbox](lux‐checkbox)
- [lux-chips](lux‐chips)
- [lux-datepicker](lux‐datepicker)
- [lux-file-input](lux‐file‐input)
- [lux-file-list](lux‐file‐list)
- [lux-file-upload](lux‐file‐upload)
- [lux-input](lux‐input)
- [lux-radio](lux‐radio)
- [lux-select](lux‐select)
- [lux-slider](lux‐slider)
- [lux-textarea](lux‐textarea)
- [lux-toggle](lux‐toggle)

### Html-Module

- [lux-html](lux‐html)

### Icon-Module

- [lux-icon](lux‐icon)
- [lux-image](lux‐image)

### Layout-Module

- [lux-accordion](lux‐accordion)
- [lux-app-content](lux‐app‐content)
- [lux-app-footer](lux‐app‐footer)
- [lux-app-header](lux‐app‐header)
- [lux-app-header‐ac](lux‐app‐header‐ac)
- [lux-card](lux‐card)
- [lux-checkbox-container‐ac](lux‐checkbox‐container‐ac)
- [lux-divider](lux‐divider)
- [lux-layout-card-row](lux‐layout‐card‐row)
- [lux-layout-form-row](lux‐layout‐form‐row)
- [lux-list](lux‐list)
- [lux-master-detail](lux‐master‐detail)
- [lux-panel](lux‐panel)
- [lux-stepper](lux‐stepper)
- [lux-stepper-large](lux‐stepper‐large)
- [lux-tabs](lux‐tabs)
- [lux-tile](lux‐tile)

### Lookup-Module

- [lux-lookup-autocomplete](lux‐lookup‐autocomplete)
- [lux-lookup-combobox](lux‐lookup‐combobox)
- [lux-lookup-label](lux‐lookup‐label)

### Markdown-Module

- [lux-markdown](lux‐markdown)

### Pipes-Module

- [luxPropertyFromObject](luxpropertyfromobject)
- [luxRelativeTimestamp](luxrelativetimestamp)
- [luxRenderProperty](luxrenderproperty)

### Popup-Module

- [lux-dialog](lux‐dialog)
- [lux-snackbar](lux‐snackbar)

### Tenant-Module

- [lux‐tenant-logo](lux‐tenant-logo)

## Util

Details sind auf der [Util](util)-Seite beschrieben.
