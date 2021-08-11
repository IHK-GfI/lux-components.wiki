[[/lux-layout/lux-tile/assets/lux-tile.png]]

- [Overview / API](#overview--api)
- [Styleguide](#styleguide)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLayoutModule  |
| selector      | 1.5.11  | lux-tile         |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxLabel | string | 1.5.11 | Enthält das Label, welches unten links in dem Tile angezeigt wird. | undefined |
| luxTagId | string | 1.5.11 | Id für die automatischen Tests. Die Id muss auf der gesamten Seite eindeutig sein. | undefined |
| luxCounter | number | 1.7.5 | Zeigt eine Zahl auf der rechten, oberen Seite des Tiles an. | undefined |
| luxCounterCap | number | 1.7.5 | Die Obergrenze für den luxCounter. Wenn der luxCounter größer als der luxCounterCap ist, wird der luxCounterCap mit einem zusätzlichen '+'-Symbol dargestellt. | 10 |
| luxShowNotification | boolean | 1.7.5 | Bestimmt ob das Symbol für Notifikationen an der rechten, oberen Seite des Tiles dargestellt wird. | undefined |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxClicked | EventEmitter <void> | 1.5.11 | Event das ausgestoßen wird, wenn das Tile angeklickt wird. |  |

# Styleguide
Grundlegende Regeln zum Umgang mit Tile's sind:
* Die Überschriften bei den Tile's sind analog zur lux-card grundsätzlich links auszurichten.

## Beispiele

### 1. Kachel mit Icon
[[/lux-layout/lux-tile/assets/example1.png]]

Html
```
<lux-tile luxLabel="Kalender">
  <lux-icon luxIconName="fas fa-calendar" luxIconSize="3x"></lux-icon>
</lux-tile>
```

### 2. Kachel mit Bild
[[/lux-layout/lux-tile/assets/example2.png]]

Html
```
<lux-tile luxLabel="Bild">
  <lux-image luxImageSrc="assets/svg/Example.svg" luxImageWidth="100%" luxImageHeight="100%"></lux-image>
</lux-tile>
```

### 3. Kachel mit Zahl und Marker
[[/lux-layout/lux-tile/assets/example3.png]]

Html
```
<lux-tile luxLabel="Counter & Notification" [luxCounter]="20" [luxCounterCap]="15" [luxShowNotification]="true">
  <lux-icon luxIconName="fas fa-cog" luxColor="green" [luxRounded]="true"></lux-icon>
</lux-tile>
```
