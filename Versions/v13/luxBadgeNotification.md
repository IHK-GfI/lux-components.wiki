[[/lux-directives/luxBadgeNotification/assets/luxBadgeNotification.png]]

- [Overview / API](#overview--api)
- [Beispiel](#beispiel)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung         |
| ------------- | ------- | -------------------- |
| import        |         | LuxDirectivesModule  |
| selector      | 1.7.17  | luxBadgeNotification |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| lux-badge-notification, luxBadgeNotification |  | 1.7.17 | Selector |  |
| luxBadgeNotification | string | 1.7.17 | Enthält die Bezeichnung, die in der Notification angezeigt werden soll. Diese sollte nicht mehr als 3 Zeichen beinhalten. | undefined |
| luxBadgeColor | 'primary', 'warn', 'accent', string | 1.7.17 | Stellt die Farbe der Notification an. | 'default' |
| luxBadgeSize | 'small', 'medium', 'large' | 1.7.17 | Stellt die Größe der Badge und ihrer Font ein. | 'medium' |
| luxBadgePosition | 'above after', 'above before', 'below before', 'below after' | 1.7.17 | Bestimmt an welcher Stelle die Notification dargestellt werden soll. | 'above after' |
| luxBadgeDisabled | boolean | 1.7.17 | Dieser Flag deaktiviert die Notification. | false |
| luxBadgeHidden | boolean | 1.7.17 | Dieser Flag blendet die Notification aus. | false |
| luxBadgeOverlap | boolean | 1.7.17 | Dieser Flag legt fest ob die Notification neben oder über dem Host-Element liegen soll. | true |
| luxBadgeCap | number | 1.7.17 | Diese Property bestimmt ob der eingegebene Wert nach einem bestimmten Zahlenwert mithilfe eines "+"-Zeichens abgekürzt werden soll. Voraussetzung dafür ist, das luxBadgeNotification in eine number konvertiert werden kann. Bsp: luxBadgeCap = 10, luxBadgeNotification = "11", output = "10+" | undefined |
| luxBadgeNoBorder | boolean | 11.0.0 | Diese Property bestimmt ob die Border transparent dargestellt wird.  | false |

## Beispiel

[[/lux-directives/luxBadgeNotification/assets/example1.png]]

Html
```
<span [luxBadgeOverlap]="false" luxBadgeNotification="1" luxBadgeColor="warn" luxBadgeSize="large">
    Span
</span>
```



