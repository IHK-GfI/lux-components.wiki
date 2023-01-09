[[/lux-layout/lux-layout/assets/lux-layout-card-row-3-spaltig-desktop.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [Grundgerüst](#grundgerüst)
  - [Überschrift](#überschrift)
  - [Größere Karten (colSpan: x)](#größere-karten-colspan-x)
  - [Leerraum (empty: true)](#leerraum-empty-true)
  - [Gap](#gap)
  - [Margin](#margin)
  - [Umbrechen](#umbrechen)
  - [Layout über die zentrale Konfiguration global anpassen](#layout-über-die-zentrale-konfiguration-global-anpassen)
- [Classes / Interfaces](#classes--interfaces)
  - [LuxLayoutRowGapConfig](#luxlayoutrowgapconfig)
  - [LuxLayoutRowMarginConfig](#luxlayoutrowmarginconfig)
  - [LuxLayoutRowItemConfig](#luxlayoutrowitemconfig)
- [Directiven](#directiven)
  - [LuxLayoutRowItemDirective](#luxlayoutrowitemdirective)
  - [@Input](#input-1)
- [Beispiele](#beispiele)
  - [2-Spaltenlayout](#2-spaltenlayout)
  - [3-Spaltenlayout](#3-spaltenlayout)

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
| luxGap | LuxLayoutRowGapConfig | 1.9.3 | Abstand zwischen den Elementen.  | { row: '10px', rowItem: '10px', column: '10px' } |
| luxMargin | LuxLayoutRowMarginConfig | 1.9.3 | Abstand der Zeile nach links und rechts. | { xs: '0%', sm: '2.5%', md: '5%', lg: '10%', xl: '15%', marginLeft: true, marginRight: true } |
| luxWrapAt | 'none', 'xs', 'sm', 'md', 'lg', 'xl' | 1.9.3 | Gibt an, ab welcher Auflösung umgebrochen wird. | 'md' |

### Grundgerüst
Ein Layout wird immer wie folgt aufgebaut: 

HTML
```
<lux-layout>
  <lux-layout-card-row>
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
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
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>   
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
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
    <lux-card luxTitle="Karte A" *luxLayoutRowItem="{ colSpan: 2 }"></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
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
Der Gap kann über das Property "luxGap" angepasst werden. 

HTML
```
<lux-layout>
  <lux-layout-card-row [luxGap]="{ row: '50px', rowItem: '25px', column: '10px'}">
    <lux-card luxTitle="Karte A" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte B" *luxLayoutRowItem></lux-card>
    <lux-card luxTitle="Karte C" *luxLayoutRowItem></lux-card>
  </lux-layout-card-row>
</lux-layout>
```

### Margin
Der Margin kann über das Property "luxMargin" angepasst werden. 

HTML
```
<lux-layout>
  <lux-layout-card-row [luxMargin]="{ xs: '10%', lg: '20%', marginLeft: true, marginRight: true}">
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

### Layout über die zentrale Konfiguration global anpassen
Siehe [Config - Layout](config-(v13)#layout).

TS
```
const myConfiguration: LuxComponentsConfigParameters = {
  [...]
  layout: {
    cardRow: {
      wrapAt: 'sm',
      gapConfig: {
        row: '8px',
        rowItem: '8px',
        column: '4px'
      },
      marginConfig: {
        marginLeft: true,
        marginRight: true,
        xs: '0%',
        sm: '5%',
        md: '10%',
        lg: '15%',
        xl: '20%'
      }
    }
  }
};
```


## Classes / Interfaces
### LuxLayoutRowGapConfig
| Name | Typ | Version | Beschreibung | Optional | 
| ---- | --- | ------- |------------ | -------- |
| row | string | 1.9.3 | Der Abstand zur nächsten Zeile (z.B. '4px'), wenn die Auflösung größer als [luxWrapAt](#umbrechen) ist. Darstellung der Elemente nebeneinander in einer Zeile.  | ja |
| rowItem | string | 1.9.3 | Der Abstand zum nächsten Element (z.B. '4px'), wenn die Auflösung größer als [luxWrapAt](#umbrechen) ist. Darstellung der Elemente nebeneinander in einer Zeile.   | ja |
| column | string | 1.9.3 | Der Abstand zur nächsten Zeile und zum nächsten Element (z.B. '4px'), wenn die Auflösung kleiner gleich [luxWrapAt](#umbrechen) ist. Darstellung der Elemente untereinander in einer Spalte. | ja |

### LuxLayoutRowMarginConfig
| Name | Typ | Version | Beschreibung | Optional | 
| ---- | --- | ------- |------------ | -------- |
| xs | string | 1.9.3 | Ein String (z.B. '5%') | ja |
| sm | string | 1.9.3 | Ein String (z.B. '5%') | ja |
| md | string | 1.9.3 | Ein String (z.B. '5%') | ja |
| lg | string | 1.9.3 | Ein String (z.B. '5%') | ja |
| xl | string | 1.9.3 | Ein String (z.B. '5%') | ja |
| marginLeft | boolean | 1.9.3 | Gibt an, ob der Margin (links) angezeigt wird. | ja |
| marginRight | boolean | 1.9.3 | Gibt an, ob der Margin (rechts) angezeigt wird. | ja |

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
