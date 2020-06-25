[[/lux-layout/lux-layout/assets/lux-layout-card-row-3-spaltig-desktop.png]]

- [Overview / API](#overview--api)
  - [Grundgerüst](#grundgerüst)
  - [Überschrift](#überschrift)
  - [Größere Karten (colSpan: x)](#größere-karten-colspan-x)
  - [Leerraum (empty: true)](#leerraum-empty-true)
  - [Gap](#gap)
  - [Margin](#margin)
  - [Umbrechen](#umbrechen)
- [Directiven](#Directiven)
- [Classes / Interfaces](#classes--interfaces)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung            |
| ------------- | ------- | ----------------------- |
| import        |         | LuxLayoutModule         |
| selector      | 1.9.3   | lux-layout-card-row     |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTitle | string | 1.9.3 | Jede Zeile kann einen Titel haben. | '' |
| luxGap | string, LuxLayoutRowConfig | 1.9.3 | Abstand zwischen den Elementen. Setzt man den Gap als string-Objekt gilt dieser für alle Auflösungen. | { xs: '2px', sm: '6px', md: '8px', lg: '10px', xl: '12px' } |
| luxMargin | string, LuxLayoutRowConfig | 1.9.3 | Abstand der Zeile nach links und rechts. Setzt man den Abstand als string-Objekt gilt dieser für alle Auflösungen. | { xs: '0%', sm: '2.5%', md: '5%', lg: '10%', xl: '15%' } |
| luxMarginLeft | boolean | 1.9.3 | Gibt an, ob es links einen Abstand gibt. | true |
| luxMarginRight | boolean | 1.9.3 | Gibt an, ob es rechts einen Abstand gibt. | true |
| luxWarpAt | 'none', 'xs', 'sm', 'md', 'lg', 'xl' | 1.9.3 | Gibt an, ab welcher Auflösung umgebrochen wird. | Hängt von der Anzahl der Elemente ab. |

### Grundgerüst
Ein Layout wird immer wie folgt aufgebaut: 

HTML
```
<lux-layout>
  <lux-layout-card-row>
    <lux-card ... *luxLayoutRowItem></lux-card>
    <lux-card ... *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```

Dabei ist es sehr wichtig, seine Karten mit der Directive *luxLayoutRowItem zu versehen, 
da sie ansonsten nicht von dem umliegenden Layout gefunden werden können. Zusätzlich werden die Karten über die Directive konfiguriert. 
Beispiele folgen in den nächsten Abschnitten.  

### Überschrift
Jede Zeile kann eine Überschrift (siehe luxTitle) haben. 

HTML
```
<lux-layout>
  <lux-layout-card-row luxTitle="Überschrift">
    <lux-card ... *luxLayoutRowItem></lux-card>   
    ...
  </lux-layout-card-row>
</lux-layout>
```

### Größere Karten (colSpan: x)
Über das Property "colSpan" kann die Größe eines Elements festgelegt werden. 
Im folgenden Beispiel sieht man ein 3-spaltiges Layout, bei dem das erste Element über zwei Spalten geht.
Bei der zweiten Karte ist keine Konfiguration angegeben und deshalb greift hier der Default. D.h. 
 *luxLayoutRowItem ist eine verkürzte Schreibweise für  *luxLayoutRowItem="{ colSpan: 1, empty: false}".
 
HTML
```
<lux-layout>
  <lux-layout-card-row>
    <lux-card ... *luxLayoutRowItem="{ colSpan: 2 }"></lux-card>
    <lux-card ... *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```


### Leerraum (empty: true)
Ein Leerraum kann über ein entsprechendes Div-Element realisiert werden. Im folgenden Beispiel sieht man 
ein 4-spaltiges Layout, bei dem die erste Karte den halben Platz einnimmt und der Rest leer bleibt.

HTML
```
<lux-layout>
  <lux-layout-card-row>
    <lux-card luxTitle="Karte A" *luxLayoutRowItem="{ colSpan: 2 }"></lux-card>
    <div *luxLayoutRowItem="{ empty: true, colSpan: 2 }"></div>
  </lux-layout-card-row>
</lux-layout>
```

### Gap
Man kann den Gap als string-Objekt angeben. Dieser Wert gilt dann für alle Auflösungen.

HTML
```
<lux-layout>
  <lux-layout-card-row luxGap="50px">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```

Man kann den Gap auch als LuxLayoutRowConfig-Objekt angeben.   

HTML
```
<lux-layout>
  <lux-layout-card-row [luxGap]="{ xs: '50px', lg: '150px'}">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```

### Margin
Man kann den Margin als string-Objekt angeben. Dieser Wert gilt dann für alle Auflösungen.

HTML
```
<lux-layout>
  <lux-layout-card-row luxMargin="10%">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```

Man kann den Margin auch als LuxLayoutRowConfig-Objekt angeben.   

HTML
```
<lux-layout>
  <lux-layout-card-row [luxMargin]="{ xs: '10%', lg: '20%'}">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```

Zusätzlich kann die Sichtbarkeit der Margins über die Properties "luxMarginLeft" und "luxMarginRight" gesteuert werden. 

HTML
```
<lux-layout>
  <lux-layout-card-row [luxMarginLeft]="false" [luxMarginRight]="false">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```

### Umbrechen
Über das Property "luxWrapAt" kann beeinflusst werden, wann aus der Zeile eine Spalte wird und 
die Karten anstatt nebeneinander untereinander angezeigt werden.

HTML
```
<lux-layout>
  <lux-layout-card-row luxWrapAt="sm">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```

## Classes / Interfaces
### LuxLayoutRowConfig
| Name | Typ | Version | Beschreibung | Optional | 
| ---- | --- | ------- |------------ | -------- |
| xs | string | 1.9.3 | Ein String (z.B. '5%' oder '2px') | ja |
| sm | string | 1.9.3 | Ein String (z.B. '5%' oder '2px') | ja |
| md | string | 1.9.3 | Ein String (z.B. '5%' oder '2px') | ja |
| lg | string | 1.9.3 | Ein String (z.B. '5%' oder '2px') | ja |
| xl | string | 1.9.3 | Ein String (z.B. '5%' oder '2px') | ja |

### LuxLayoutRowItemConfig
| Name | Typ | Version | Beschreibung | Optional | 
| ---- | --- | ------- |------------ | -------- |
| colSpan | number | 1.9.3 | Gibt an, wie viel Platz ein Element einnimmt. | ja |
| empty | boolean | 1.9.3 | Gibt an, ob es sich um ein leeres Element handelt. | ja |
| flex | string | 1.9.3 | Inhalt des fxFlex-Attributes (z.B. 'none'). | ja |

## Directiven
### LuxLayoutRowItemDirective
| Name          | Version | Beschreibung            |
| ------------- | ------- | ----------------------- |
| import        |         | LuxLayoutModule         |
| selector      | 1.9.3   | luxLayoutRowItem        |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxLayoutRowItem | LuxLayoutRowItemConfig | 1.9.3 | Ein LuxLayoutRowItemConfig-Objekt (z.B. { colSpan: 2 }).  | { colSpan: 1, empty: false } |

## Beispiele

### 2-Spaltenlayout
Desktop

[[/lux-layout/lux-layout/assets/lux-layout-card-row-2-spaltig-desktop.png]]

Mobile

[[/lux-layout/lux-layout/assets/lux-layout-card-row-2-spaltig-mobile.png]]

HTML
```
<lux-layout>
  <lux-layout-card-row luxTitle="2-Spaltenlayout">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
  <lux-layout-card-row>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem="{ colSpan: 2 }"></lux-card>
  </lux-layout-card-row>
  <lux-layout-card-row>
    <lux-card luxTitle="Karte D" *luxLayoutRowItem></lux-card>
    <div *luxLayoutRowItem="{ empty: true }"></div>
  </lux-layout-card-row>
</lux-layout>
```

### 3-Spaltenlayout
Desktop

[[/lux-layout/lux-layout/assets/lux-layout-card-row-3-spaltig-desktop.png]]

Mobile

[[/lux-layout/lux-layout/assets/lux-layout-card-row-3-spaltig-mobile.png]]

HTML
```
<lux-layout>
  <lux-layout-card-row luxTitle="3-Spaltenlayout">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
  <lux-layout-card-row>
    <lux-card luxTitle="Karte D" *luxLayoutRowItem="{ colSpan: 2 }"></lux-card>
    <lux-card luxTitle="Karte E" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
  <lux-layout-card-row>
    <lux-card luxTitle="Karte F" *luxLayoutRowItem="{ colSpan: 2 }"></lux-card>
    <div *luxLayoutRowItem="{ empty: true }"></div>
  </lux-layout-card-row>
  <lux-layout-card-row>
    <lux-card luxTitle="Karte G" *luxLayoutRowItem="{ colSpan: 3 }"></lux-card>
  </lux-layout-card-row>
</lux-layout>
```
