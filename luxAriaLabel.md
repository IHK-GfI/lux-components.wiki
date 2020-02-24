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
| selector      | 1.7.15  | luxAriaLabel        |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxAriaLabel | string | 1.7.15 | Die Bezeichnung für Screenreader. | undefined |
| luxAriaLabelSelector | string | 1.7.15 | Über den CSS-Selector (z.B. button) kann das Element beeinflusst werden, an dem das Aria-Attribut gehängt wird.  | undefined |

## Beispiele

### 1. Simple

Html
```
<lux-button luxIconName="fas fa-times" (luxClicked)="close()" luxAriaLabel="Nachricht schließen">
```


