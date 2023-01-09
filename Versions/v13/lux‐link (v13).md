[[/lux-action/lux-link/assets/lux-link.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [Allgemein](#allgemein-1)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Normale Links](#1-normale-links)
  - [2. Raised Links](#2-raised-links)
  - [2. Links mit Icons](#2-links-mit-icons)
- [Zusatzinformationen](#zusatzinformationen)
  - [Konfigurationsoptionen](#konfigurationsoptionen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxActionModule  |
| selector      | 1.1.15  | lux-link         |

### Allgemein
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxHref | string | 1.1.5 | Der Href-Inhalt (z.B. http://www.ihk-gfi.de). Wenn der luxHref ohne http beginnt, navigiert der LuxLink innerhalb der Angular-Applikation (also auf andere Components). | undefined |
| luxBlank | boolean | 1.5.6 | Ermöglicht es, externe Links in einem neuen Tab zu öffnen. | false |
| luxLabel | string | 1.7.11 | Bestimmt das Label, welches in dieser Component angezeigt werden soll. | undefined |
| luxColor | 'primary', 'accent, 'warn', '' | 1.7.11 | Diese Property definiert die Farben der Component.  | '' |
| luxRaised | boolean | 1.7.11 | Gibt an, ob der Button hervorgehoben wird. | undefined |
| luxIconName | string | 1.7.11 | Name des Font-Awesome oder Material Icons. | undefined |
| luxIconShowRight | boolean | 11.8.0 | Gibt an, ob das Icon rechts angezeigt wird. | false |
| luxTagId | string | 1.7.11 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxDisabled | boolean | 1.7.11 | Gibt an, ob das Element deaktiviert ist. | undefined |
| luxRounded | boolean | 1.7.11 | Gibt an, ob ein runder Button verwendet werden soll. | undefined |
| luxIconAlignWithLabel | boolean | 1.7.11 | Entfernt die vertikale Zentrierung des Icons, so dass es mit dem Label ausgerichtet ist. | undefined |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxClicked | EventEmitter <any> | 1.5.16 | Event welches beim Klick auf den Button ausgelöst wird und einen Clicked-Event als Parameter enthält. |  |

## Beispiele

### 1. Normale Links
[[/lux-action/lux-button/assets/example1.png]]

Html
```
<lux-link [luxRaised]="false" luxLabel="Lorem ohne" luxHref="http://www.ihk-gfi.de"></lux-link>
<lux-link [luxRaised]="false" luxLabel="Lorem primary" luxHref="http://www.ihk-gfi.de" luxColor="primary"></lux-link>
<lux-link [luxRaised]="false" luxLabel="Lorem accent" luxHref="http://www.ihk-gfi.de" luxColor="accent"></lux-link>
<lux-link [luxRaised]="false" luxLabel="Lorem warn" luxHref="http://www.ihk-gfi.de" luxColor="warn"></lux-link>
```

### 2. Raised Links
[[/lux-action/lux-button/assets/example2.png]]

Html
```
<lux-link [luxRaised]="true" luxLabel="Lorem ohne" luxHref="http://www.ihk-gfi.de"></lux-link>
<lux-link [luxRaised]="true" luxLabel="Lorem primary" luxHref="http://www.ihk-gfi.de" luxColor="primary"></lux-link>
<lux-link [luxRaised]="true" luxLabel="Lorem accent" luxHref="http://www.ihk-gfi.de" luxColor="accent"></lux-link>
<lux-link [luxRaised]="true" luxLabel="Lorem warn" luxHref="http://www.ihk-gfi.de" luxColor="warn"></lux-link>
```

### 2. Links mit Icons
[[/lux-action/lux-button/assets/example3.png]]

Html
```
<lux-link [luxRaised]="true" luxIconName="fa-save" luxLabel="Lorem ohne" luxHref="http://www.ihk-gfi.de"></lux-link>
<lux-link [luxRaised]="true" luxIconName="fa-save" luxLabel="Lorem primary" luxColor="primary" luxHref="http://www.ihk-gfi.de"></lux-link>
<lux-link [luxRaised]="true" luxIconName="fa-save" luxLabel="Lorem warn" luxColor="warn" luxHref="http://www.ihk-gfi.de"></lux-link>
<lux-link [luxRaised]="true" luxIconName="fa-save" luxLabel="Lorem accent" luxColor="accent" luxHref="http://www.ihk-gfi.de"></lux-link>
```

## Zusatzinformationen

### Konfigurationsoptionen
Durch Nutzung der [LUX-Components-Config](config-(v13)) kann für diese Component bestimmt werden, dass der Text immer in Großbuchstaben ausgegeben wird. 
Will man die LuxButtons als Ausnahmen für die Ausgabe in Großbuchstaben hinzufügen, muss der Selektor "lux-button" dem Config-Module übergeben werden.

Standardmäßig werden die Texte der Buttons immer in Großbuchstaben angezeigt.
