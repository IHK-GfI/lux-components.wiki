- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| import        |         | LuxDirectivesModule |
| selector      | 1.7.17  | luxRipple           |
 
Mithilfe der [LUX-Components-Config](config) lassen sich globale Einstellungen für die LUX-Ripples der aktuellen Applikation festlegen. 

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxRippleColor | string | 1.7.17 | Enthält die Farbe des Ripples, wenn undefined wird ein leicht transparenter Grau-Wert genommen. Kann einen beliebigen (CSS-gültigen) Farbwert beinhalten (z.B. "blue", "#f00", "rgba(100, 100, 255, 0.4)"). | undefined |
| luxRippleUnbounded | boolean | 1.7.17 | Dieser Flag stellt ein ob die Animation der Ripple über die Zielcomponent hinauslaufen kann. | false |
| luxRippleCentered | boolean | 1.7.17 | Dieser Flag stellt ein ob die Animation aus dem Zentrum der Zielcomponent läuft oder vom jeweiligen Klick. | false |
| luxRippleRadius | number | 1.7.17 | Diese Property ermöglicht es, den Radius der Animation festzulegen. Wenn 0 werden die Begrenzungen der Zielcomponent genommen. | 0 |
| luxRippleDisabled | boolean | 1.7.17 | Dieser Flag deaktiviert das Auslösen der Ripple-Animationen über Maus-Klicks. | false |
| luxRippleEnterDuration | number | 1.7.17 | Diese Property ermöglicht es, die Dauer der Eingangsanimation zu bestimmen. | 500 |
| luxRippleExitDuration | number | 1.7.17 | Diese Property ermöglicht es, die Dauer der Ausgangsanimation zu bestimmen. | 500 |

## Beispiele

### 1. Simple

Html
```
<div style="width: 250px; height: 100px;" class="mat-elevation-z4" fxLayoutAlign="center center" luxRipple [luxRippleDisabled]="false" [luxRippleColor]="'rgba(100, 100, 255, 0.4)'">
    Ripple-Target
</div>
```



