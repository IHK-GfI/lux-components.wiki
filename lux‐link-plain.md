# LUX-Link-Plain

[[/lux-action/lux-link-plain/assets/lux-link-plain.png]]

- [LUX-Link-Plain](#lux-link-plain)
  - [Overview / API](#overview--api)
    - [Allgemein](#allgemein)
    - [Allgemein](#allgemein-1)
    - [@Output](#output)
  - [Beispiele](#beispiele)
    - [1. Normale Links](#1-normale-links)
    - [2. Links mit Icons](#2-links-mit-icons)

## Overview / API

### Allgemein

| Name     | Beschreibung    |
| -------- | --------------- |
| import   | LuxActionModule |
| selector | lux-link-plain  |

### Allgemein

| Name             | Typ     | Beschreibung                                                                                                                                                            |
| ---------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| luxHref          | string  | Der Href-Inhalt (z.B. http://www.ihk-gfi.de). Wenn der luxHref ohne http beginnt, navigiert der LuxLink innerhalb der Angular-Applikation (also auf andere Components). |
| luxBlank         | boolean | Ermöglicht es, externe Links in einem neuen Tab zu öffnen.                                                                                                              |
| luxLabel         | string  | Bestimmt das Label, welches in dieser Component angezeigt werden soll.                                                                                                  |
| luxIconName      | string  | Name des Font-Awesome oder Material Icons.                                                                                                                              |
| luxIconShowRight | boolean | Gibt an, ob das Icon rechts angezeigt wird.                                                                                                                             |
| luxTagId         | string  | [LUX-Tag-Id](luxTagId#direkte-konfiguration) für die automatischen Tests.                                                                                               |
| luxDisabled      | boolean | Gibt an, ob das Element deaktiviert ist.                                                                                                                                |

### @Output

| Name       | Typ                   | Beschreibung                                                                                          |
| ---------- | --------------------- | ----------------------------------------------------------------------------------------------------- |
| luxClicked | EventEmitter \<Event> | Event welches beim Klick auf den Button ausgelöst wird und einen Clicked-Event als Parameter enthält. |

## Beispiele

### 1. Normale Links

[[/lux-action/lux-link-plain/assets/example1.png]]

Html

```html
<p>Lorem ipsum dolor sit amet, <lux-link-plain luxLabel="consetetur" luxHref="http://www.ihk-gfi.de"></lux-link-plain> sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.</p>
```

### 2. Links mit Icons

[[/lux-action/lux-link-plain/assets/example2.png]]

Html

```html
<p>
  Lorem ipsum dolor sit amet, <lux-link-plain luxLabel="consetetur" luxHref="http://www.ihk-gfi.de" luxIconName="lux-interface-link"></lux-link-plain> sadipscing
  elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
</p>
<p>
  Lorem ipsum dolor sit amet, <lux-link-plain luxLabel="consetetur" luxHref="http://www.ihk-gfi.de" luxIconName="lux-interface-link" [luxIconShowRight]="true"></lux-link-plain> sadipscing
  elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
</p>
```
