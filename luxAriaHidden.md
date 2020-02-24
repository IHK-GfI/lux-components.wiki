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
| selector      | 1.7.15  | luxAriaHidden       |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxAriaHidden | boolean | 1.7.15 | Gibt an, ob das Element (z.B. Divider) von Screenreadern berücksichtigt werden soll. | undefined |
| luxAriaHiddenSelector | string | 1.7.15 | Über den CSS-Selector (z.B. hr) kann das Element beeinflusst werden, an dem das Aria-Attribut gehängt wird.  | undefined |

## Beispiele

### 1. Simple

Html
```
<lux-divider luxAriaHidden="true"></lux-divider>
```


