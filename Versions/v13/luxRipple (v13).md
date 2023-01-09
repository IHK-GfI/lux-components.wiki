- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
- [Beispiel](#beispiel)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| import        |         | LuxDirectivesModule |
| selector      | 1.7.17  | luxRipple           |
 
Mithilfe der [LUX-Components-Config](config-(v13)) lassen sich globale Einstellungen für die LUX-Ripples der aktuellen Applikation festlegen. 

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxRippleColor | string | 1.7.17 | Enthält die Farbe des Ripples, wenn undefined wird ein leicht transparenter Grau-Wert genommen. Kann einen beliebigen (CSS-gültigen) Farbwert beinhalten (z.B. "blue", "#f00", "rgba(100, 100, 255, 0.4)"). | undefined |
| luxRippleUnbounded | boolean | 1.7.17 | Dieser Flag stellt ein ob die Animation der Ripple über die Komponente hinauslaufen kann. | false |
| luxRippleCentered | boolean | 1.7.17 | Dieser Flag stellt ein ob die Animation aus dem Zentrum der Komponente läuft oder vom jeweiligen Klick. | false |
| luxRippleRadius | number | 1.7.17 | Diese Property ermöglicht es, den Radius der Animation festzulegen. Wenn 0 werden die Begrenzungen der Komponente genommen. | 0 |
| luxRippleDisabled | boolean | 1.7.17 | Dieser Flag deaktiviert das Auslösen der Ripple-Animationen über Maus-Klicks. | false |
| luxRippleEnterDuration | number | 1.7.17 | Diese Property ermöglicht es, die Dauer der Eingangsanimation zu bestimmen. | 500 |
| luxRippleExitDuration | number | 1.7.17 | Diese Property ermöglicht es, die Dauer der Ausgangsanimation zu bestimmen. | 500 |

## Beispiel

Html
```
<div style="padding: 100px; text-align: center" luxRipple [luxRippleDisabled]="false" [luxRippleColor]="'rgba(100, 100, 255, 0.4)'">
  Ripple-Target
</div>
```



