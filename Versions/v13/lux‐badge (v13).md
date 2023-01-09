[[/lux-common/lux-badge/assets/lux-badge.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
    - [ng-content](#ng-content)
- [Beispiel](#beispiel)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxCommonModule  |
| selector      | 1.5.4   | lux-badge        |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxUppercase | boolean | 1.5.4 | Bestimmt ob der Text innerhalb der Badge nur mit Großbuchstaben dargestellt wird | true |
| luxIconName | string | 1.5.4 | Enthält den Namen des Icons, welches für die Badge angezeigt werden soll (z.B. 'fa-bars'). | '' |
| luxColor | [LuxBackgroundColorsEnum](util-(v13)#luxcolorsenum)| 1.5.4 | Bestimmt die Hintergrundfarbe und davon abhängig die Schrift- farbe des Badges. | gray |

#### ng-content
| Name | Typ | Version | Beschreibung | Standard-Wert | ng-content | 
| ---- | --- | ------- | ------------ | ------------- | ---------- |
| [lux-label](lux‐label-(v13)) |  | 1.4.15 | Die Bezeichnung des Badges. |  |  |

## Beispiel

[[/lux-common/lux-badge/assets/example1.png]]

Html
```
<lux-badge luxIconName="fas fa-user" luxColor="red">
  <lux-label luxId="Badge_red">
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="blue">
  <lux-label luxId="Badge_blue">
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="green">
  <lux-label luxId="Badge_green">
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="yellow">
  <lux-label luxId="Badge_yellow">
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="gray">
  <lux-label luxId="Badge_gray">
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="orange">
  <lux-label luxId="Badge_orange">
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="brown">
  <lux-label luxId="Badge_brown">
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user">
  <lux-label luxId="Badge_no_color">
    Badge ohne Farbe
  </lux-label>
</lux-badge>
<lux-badge luxColor="red" [luxUppercase]="false">
  <lux-label luxId="Badge_no_icon">
    Badge ohne Icon
  </lux-label>
</lux-badge>
```
