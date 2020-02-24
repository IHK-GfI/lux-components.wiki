- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
ARIA steht für Accessible Rich Internet Applications.

Über die LUX-ARIA-XXX-Direktiven können die LUX-Components mit ARIA-Tags versehen werden,
um möglichst barrierefreie Anwendungen zu erstellen.

| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| import        |         | LuxDirectivesModule |
| selector      | 1.7.15  | luxAriaRole         |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxAriaRole | string | 1.7.15 | Gibt die Rolle (z.B. region, button, list, listitem,...) des Elements an. | undefined |
| luxAriaRoleSelector | string | 1.7.15 | Über den CSS-Selector (z.B. button) kann das Element beeinflusst werden, an dem das Aria-Attribut gehängt wird.  | undefined |

## Beispiele

### 1. Simple

Html
```
<lux-card luxTitle="Wichtiges Beispiel" luxAriaRole="region" luxAriaLabel="Bitte das Beispiel beachten">
  <lux-card-content>
    ...
  </lux-card-content>
</lux-card>
```


