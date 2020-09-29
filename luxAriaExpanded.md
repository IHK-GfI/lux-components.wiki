- [Overview / API](#overview--api)
- [Beispiel](#beispiel)

## Overview / API
### Allgemein
ARIA steht für Accessible Rich Internet Applications.

Über die LUX-ARIA-XXX-Direktiven können die LUX-Components mit ARIA-Tags versehen werden,
um möglichst barrierefreie Anwendungen zu erstellen.

| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| import        |         | LuxDirectivesModule |
| selector      | 1.7.15  | luxAriaExpanded     |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxAriaExpanded | boolean | 1.7.15 | Gibt an, ob das Element (z.B. Button mit Menü) aufgeklappt ist. | undefined |
| luxAriaExpandedSelector | string | 1.7.15 | Über den CSS-Selector (z.B. button) kann das Element beeinflusst werden, an dem das Aria-Attribut gehängt wird.  | undefined |

## Beispiel
Ts
```
myExpandedState = false; 
```

Html
```
<lux-button luxIconName="fas fa-bars" [luxAriaExpanded]="myExpandedState" luxAriaLabel="Appmenü"></lux-button>
```

