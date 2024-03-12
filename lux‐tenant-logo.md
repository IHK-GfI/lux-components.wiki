# LUX-Tenant-Logo

[[/lux-tenant-logo/lux-tenant-logo/assets/lux-tenant-logo.png]]

- [LUX-Tenant-Logo](#lux-tenant-logo)
  - [Overview / API](#overview--api)
    - [Allgemein](#allgemein)
    - [LuxTenantLogo](#luxtenantlogo)
    - [@Input](#input)
    - [@Output](#output)
  - [Beispiele](#beispiele)
    - [1. Tenant Logo in lux-app-header-ac](#1-tenant-logo-in-lux-app-header-ac)
    - [2. Tenant Logo mit automatischen Varianten](#2-tenant-logo-mit-automatischen-varianten)

## Overview / API

Diese Komponente soll wie eine Lookup Komponente benutzt werden, die eine Lookup-Url bereitstellt und je nach Bildschirmauflösung zwischen verschiedenen Varianten wechselt.

### Allgemein

| Name     | Beschreibung        |
| -------- | ------------------- |
| import   | LuxTenantLogoModule |
| selector | lux-tenant-logo     |

### LuxTenantLogo

### @Input

| Name                | Typ    | Beschreibung                                                                                                                                                                           |
| ------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| luxTenantKey        | string | Bestimmt den Schlüssel, der die unterschiedlichen Logos unterscheidet.                                                                                                                 |
| luxTenantVariant    | string | Bestimmt die Variante des Logos. Wird automatisch ermittelt wenn diese Property leer gelassen wird.                                                                                    |
| luxTenantLogoHeight | string | Bestimmt die Höhe des Bildes, hier können alle (CSS) bekannten Größen eingegeben werden. Beispiele: luxTenantLogoHeight="10%", luxTenantLogoHeight="10em", luxTenantLogoHeight="100px" |

### @Output

| Name                 | Typ                   | Beschreibung                                                         |
| -------------------- | --------------------- | -------------------------------------------------------------------- |
| luxTenantLogoClicked | EventEmitter \<Event> | Dieser Output-Emitter gibt das Click-Event auf dem lux-image wieder. |

## Beispiele

### 1. Tenant Logo in lux-app-header-ac

__Wichtig__:

Es kann entweder das Attribut __luxBrandLogoSrc__ der lux-app-header-ac Komponente benutzt werden oder die __lux-tenant-logo__ Komponente!

Um die lux-tenant-logo Komponente zu verwenden, muss das Attribut __luxHideBrandLogo__ auf __true__ gesetzt werden, ansonsten wird weiterhin das Attribut luxBrandLogoSrc verwendet.

[[/lux-tenant-logo/lux-tenant-logo/assets/lux-tenant-logo.png]]

Html

```html
<lux-app-header-ac
  ...
  [luxHideBrandLogo]="true"
  ...
>
  
  <lux-tenant-logo
    luxTenantKey="202"
    luxTenantVariant="lang"
  ></lux-tenant-logo>

  ...

</lux-app-header-ac>
```

### 2. Tenant Logo mit automatischen Varianten

Lang:

[[/lux-tenant-logo/lux-tenant-logo/assets/example1.png]]

Unten:

[[/lux-tenant-logo/lux-tenant-logo/assets/example2.png]]

Ohne:

[[/lux-tenant-logo/lux-tenant-logo/assets/example3.png]]

Html

```html
<lux-tenant-logo
  luxTenantKey="100"
></lux-tenant-logo>
```
