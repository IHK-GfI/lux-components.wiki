# LUX-Icon

[[/lux-icon/lux-icon/assets/lux-icon.png]]

- [LUX-Icon](#lux-icon)
  - [Overview / API](#overview--api)
    - [Allgemein](#allgemein)
    - [@Input](#input)
  - [Styleguide](#styleguide)
  - [Beispiele](#beispiele)
    - [1. Simple Icons](#1-simple-icons)
      - [Font-Awesome](#font-awesome)
      - [Material-Icon](#material-icon)
    - [2. Icons resized](#2-icons-resized)
      - [Font-Awesome](#font-awesome-1)
      - [Material-Icon](#material-icon-1)
    - [3. Icons colored](#3-icons-colored)
      - [Font-Awesome](#font-awesome-2)
      - [Material-Icon](#material-icon-2)
    - [4. Icons rounded](#4-icons-rounded)
      - [Font-Awesome](#font-awesome-3)
      - [Material-Icon](#material-icon-3)
    - [5. Icon Padding](#5-icon-padding)
      - [Font-Awesome](#font-awesome-4)
      - [Material-Icon](#material-icon-4)
    - [6. Icon Margin](#6-icon-margin)
      - [Font-Awesome](#font-awesome-5)
      - [Material-Icon](#material-icon-5)

## Overview / API

### Allgemein

| Name     | Beschreibung  |
| -------- | ------------- |
| import   | LuxIconModule |
| selector | lux-icon      |

### @Input

| Name        | Typ          | Beschreibung                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| luxIconName | string       | Ein Iconname (z.B. "fas fa-user" - [fontawesome](https://fontawesome.com/icons?d=gallery&m=free) oder "android - [material](https://material.io/icons/). Für die Font-Awesome Icons gilt, das zwischen 4 verschiedenen Arten von Icons unterschieden wird. Diese sind wie folgt aufgebaut: fas/fa = Solid-Icons, kostenlos fab = Brand-Icons, kostenlos far = Regular-Icons, kostenpflichtig (Ausnahme: etwa 150 Icons, die in kostenfrei in dem Free-Package enthalten sind) fal = Light-Icons, kostenpflichtig Die LuxComponents nutzen aktuell nur die kostenlose Variante. Wenn kein spezieller Präfix (fas, fab, far oder fal) für ein Icon, das mit der Bezeichnung 'fa-' beginnt, gesetzt ist, wird automatisch 'fas' vorangestellt. |
| luxIconSize | string       | Definiert die Größe des Icons und entspricht einem 'em'-Wert (z.B. '1x' = 'font-size: 1em'). Passt dann die Größe passend zu dem Icon (Font-Awesome oder Material) an. Default-Wert: '1x'. Mögliche Eingaben: '1x' bis '5x'.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| luxRounded  | boolean      | Definiert ob das Icon mit abgerundeten Ecken dargestellt werden soll. (Nur sichtbar wenn eine Farbe gesetzt ist).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| luxColor    | LuxIconColor | Bestimmt die Hintergrundfarbe und davon abhängig die Schriftfarbe des Icons (analog zu den LuxBadges).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| luxMargin   | string       | Ermöglicht das Einstellen von Margins nach Oben, Rechts, Unten und Links. Die Syntax entspricht genau der normalen CSS-Syntax. Beispiele: luxMargin='5px', luxMargin='5px 10px', luxMargin='5px 10px 15px 20px'                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| luxPadding  | string       | Ermöglicht das Einstellen von Paddings nach Oben, Rechts, Unten und Links. Die Syntax entspricht genau der normalen CSS-Syntax. Beispiele: luxPadding='5px', luxPadding='5px 10px', luxPadding='5px 10px 15px 20px'                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

## Styleguide

Grundlegende Regeln zum Umgang mit icons sind:

- Als einheitliche app-übergreifende Darstellungsart der Icons sind die gerahmten icons vorgesehen.
- Die Icons sollen innerhalb einer App einheitlich eingerückt sein.

## Beispiele

### 1. Simple Icons

#### Font-Awesome

[[/lux-icon/lux-icon/assets/example1_1.png]]

Html

```html
<lux-icon luxIconName="fas fa-user"></lux-icon>
```

#### Material-Icon

[[/lux-icon/lux-icon/assets/example1_2.png]]

Html

```html
<lux-icon luxIconName="android"></lux-icon>
```

### 2. Icons resized

#### Font-Awesome

[[/lux-icon/lux-icon/assets/example2_1.png]]

Html

```html
<lux-icon luxIconName="fab fa-android" luxIconSize="1x"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxIconSize="2x"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxIconSize="3x"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxIconSize="4x"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxIconSize="5x"></lux-icon>
```

#### Material-Icon

[[/lux-icon/lux-icon/assets/example2_2.png]]

Html

```html
<lux-icon luxIconName="android" luxIconSize="1x"></lux-icon>
<lux-icon luxIconName="android" luxIconSize="2x"></lux-icon>
<lux-icon luxIconName="android" luxIconSize="3x"></lux-icon>
<lux-icon luxIconName="android" luxIconSize="4x"></lux-icon>
<lux-icon luxIconName="android" luxIconSize="5x"></lux-icon>
```

### 3. Icons colored

#### Font-Awesome

[[/lux-icon/lux-icon/assets/example3_1.png]]

Html

```html
<lux-icon luxIconName="fab fa-android"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxColor="red"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxColor="green"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxColor="blue"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxColor="gray"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxColor="orange"></lux-icon>
<lux-icon luxIconName="fab fa-android" luxColor="brown"></lux-icon>
```

#### Material-Icon

[[/lux-icon/lux-icon/assets/example3_2.png]]

Html

```html
<lux-icon luxIconName="android"></lux-icon>
<lux-icon luxIconName="android" luxColor="red"></lux-icon>
<lux-icon luxIconName="android" luxColor="green"></lux-icon>
<lux-icon luxIconName="android" luxColor="blue"></lux-icon>
<lux-icon luxIconName="android" luxColor="gray"></lux-icon>
<lux-icon luxIconName="android" luxColor="orange"></lux-icon>
<lux-icon luxIconName="android" luxColor="brown"></lux-icon>
```

### 4. Icons rounded

#### Font-Awesome

[[/lux-icon/lux-icon/assets/example4_1.png]]

Html

```html
<lux-icon luxIconName="fas fa-user" luxColor="blue" [luxRounded]="true"></lux-icon>
```

#### Material-Icon

[[/lux-icon/lux-icon/assets/example4_2.png]]

Html

```html
<lux-icon luxIconName="android" luxColor="blue" [luxRounded]="true"></lux-icon>

```

### 5. Icon Padding

#### Font-Awesome

[[/lux-icon/lux-icon/assets/example5_1.png]]

Html

```html
<lux-icon luxIconName="fas fa-user" luxColor="green" luxPadding="0" luxIconSize="3x"></lux-icon>
```

#### Material-Icon

[[/lux-icon/lux-icon/assets/example5_2.png]]

Html

```html
<lux-icon luxIconName="fas fa-user" luxColor="green" luxPadding="15px 10px" luxIconSize="3x"></lux-icon>
```

### 6. Icon Margin

#### Font-Awesome

[[/lux-icon/lux-icon/assets/example6_1.png]]

Html

```html
<div style="background: red">
  <lux-icon luxIconName="fas fa-image" luxColor="green" luxMargin="0" luxIconSize="3x"></lux-icon>
</div>
```

#### Material-Icon

[[/lux-icon/lux-icon/assets/example6_2.png]]

Html

```html
<div style="background: red">
  <lux-icon luxIconName="fas fa-image" luxColor="green" luxMargin="5px" luxIconSize="3x"></lux-icon>
</div>
```
