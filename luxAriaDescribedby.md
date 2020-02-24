- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
ARIA steht für Accessible Rich Internet Applications.

Über die LUX-ARIA-XXX-Direktiven können die LUX-Components mit ARIA-Tags versehen werden,
um möglichst barrierefreie Anwendungen zu erstellen.

| Name          | Version | Beschreibung         |
| ------------- | ------- | -------------------- |
| import        |         | LuxDirectivesModule  |
| selector      | 1.7.15  | luxAriaDescribedby   |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxAriaDescribedby | string | 1.7.15 | Gibt die ID des beschreibenden Elements an. | undefined |
| luxAriaDescribedbySelector | string | 1.7.15 | Über den CSS-Selector (z.B. button) kann das Element beeinflusst werden, an dem das Aria-Attribut gehängt wird.  | undefined |

## Beispiele

### 1. Simple

Html
```
<lux-button luxLabel="Speichern" luxAriaDescribedby="save-hint"></lux-button>
<div id="save-hint">Bitte vergessen Sie nicht die AGBs zu akzeptieren!</div>
```
