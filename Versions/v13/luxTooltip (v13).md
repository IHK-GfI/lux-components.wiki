[[/lux-directives/luxTooltip/assets/luxTooltip.png]]

- [Overview / API](#overview--api)
- [Beispiel](#beispiel)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| import        |         | LuxDirectivesModule |
| selector      | 1.5.10  | luxTooltip          |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTooltipDisabled | boolean | 1.5.10 | Bestimmt ob der Tooltip deaktiviert ist oder nicht. | false |
| luxTooltipHideDelay | number | 1.5.10 | Bestimmt die zeitliche Verzögerung in ms bis der Tooltip ausgeblendet wird. | 0 |
| luxTooltipShowDelay | number | 1.5.10 | Bestimmt die zeitliche Verzögerung in ms bis der Tooltip eingeblendet wird. | 0 |
| luxTooltip | string | 1.5.10 | Beinhaltet den Text des Tooltips. | '???' |
| luxTooltipPosition | TooltipPosition | 1.5.10 | Bestimmt die Position des Tooltips im Verhältnis zum Host-Element. Mögliche Werte: 'below', 'after', 'left', 'right', 'before', 'after' | 'above' |
| luxTooltipDisabled | boolean | 1.5.10 | Bestimmt ob der Tooltip deaktiviert ist, oder nicht. | false |

## Beispiel

[[/lux-directives/luxTooltip/assets/example1.png]]

Html
```
<div fxLayout="column" fxLayoutAlign="center center" fxLayoutGap="50px" style="margin: 50px">
  <div luxTooltip="Tooltip" luxTooltipPosition="before">Tooltip before</div>
  <div luxTooltip="Tooltip" luxTooltipPosition="after">Tooltip after</div>
  <div luxTooltip="Tooltip" luxTooltipPosition="above">Tooltip oben</div>
  <div luxTooltip="Tooltip" luxTooltipPosition="below">Tooltip unten</div>
  <div luxTooltip="Tooltip" luxTooltipPosition="above" [luxTooltipHideDelay]="2000">Tooltip oben, Hide-Delay = 2s</div>
  <div luxTooltip="Tooltip" luxTooltipPosition="left" [luxTooltipShowDelay]="2000">Tooltip links, Show-Delay = 2s</div>
  <div luxTooltip="Tooltip" [luxTooltipDisabled]="true">Tooltip disabled</div>
</div>
```



