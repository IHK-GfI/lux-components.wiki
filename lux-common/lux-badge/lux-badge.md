[[/lux-common/lux-badge/assets/lux-badge.png]]

- [Overview / API](#overview--api)
- [Beispiele](#beispiele)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxCommonModule  |
| selector      | 1.5.4   | lux-badge        |

| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxUppercase | boolean | 1.5.4 | Bestimmt ob der Text innerhalb der Badge nur mit Großbuchstaben dargestellt wird | true |
| luxIconName | string | 1.5.4 | Enthält den Namen des Icons, welches für die Badge angezeigt werden soll (z.B. 'fa-bars'). | '' |
| luxColor | LuxBackgroundColorsEnum (LUX-COLORS-ENUM) | 1.5.4 | Bestimmt die Hintergrundfarbe und davon abhängig die Schrift- farbe des Badges. | gray |

## Beispiele

### 1. Badges mit Icons
[[/lux-common/lux-badge/assets/example1.png]]

Html
```
<lux-badge luxIconName="fas fa-user" luxColor="red">
  <lux-label>
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="blue">
  <lux-label>
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="green">
  <lux-label>
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="yellow">
  <lux-label>
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="gray">
  <lux-label>
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="orange">
  <lux-label>
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user" luxColor="brown">
  <lux-label>
    Badge
  </lux-label>
</lux-badge>
<lux-badge luxIconName="fas fa-user">
  <lux-label>
    Badge ohne Farbe
  </lux-label>
</lux-badge>
<lux-badge luxColor="red" [luxUppercase]="false">
  <lux-label>
    Badge ohne Icon
  </lux-label>
</lux-badge>
```
