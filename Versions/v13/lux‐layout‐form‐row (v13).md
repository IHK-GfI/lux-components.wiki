[[/lux-layout/lux-layout/assets/lux-layout-form-row-3-spaltig-desktop.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [Grundgerüst](#grundgerüst)
  - [Überschrift](#überschrift)
  - [Größere Formularelemente (colSpan: x)](#größere-formularelemente-colspan-x)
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
| selector      | 1.9.3   | lux-layout-form-row     |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTitle | string | 1.9.3 | Jede Zeile kann einen Titel haben. | '' |
| luxWrapAt | 'none', 'xs', 'sm', 'md', 'lg', 'xl' | 1.9.3 | Gibt an, ab welcher Auflösung umgebrochen wird. | 'sm' |
| luxGap | LuxLayoutRowGapConfig | 1.9.3 | Abstand zwischen den Elementen.  | { row: '0px', rowItem: '24px', column: '0px' } |
| luxMargin | LuxLayoutRowMarginConfig | 1.9.3 | Abstand der Zeile nach links und rechts. | { xs: '0%', sm: '0%', md: '0%', lg: '0%', xl: '0%', marginLeft: false, marginRight: false } |

### Grundgerüst
Ein Layout wird immer wie folgt aufgebaut: 

HTML
```
<lux-layout>
  <lux-layout-form-row>
    <lux-input luxLabel="Element A" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element B" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element C" *luxLayoutRowItem></lux-input>
  </lux-layout-form-row>
</lux-layout>
```

Dabei ist es sehr wichtig, seine Formularelemente mit der Directive *luxLayoutRowItem zu versehen, 
da sie ansonsten nicht von dem umliegenden Layout gefunden werden können. Zusätzlich werden die Formularelemente 
über die Directive konfiguriert. Beispiele folgen in den nächsten Abschnitten.  

### Überschrift
Jede Zeile kann eine Überschrift (siehe luxTitle) haben. 

HTML
```
<lux-layout>
  <lux-layout-form-row luxTitle="Lorem ipsum">
    <lux-input luxLabel="Element A" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element B" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element C" *luxLayoutRowItem></lux-input>
  </lux-layout-form-row>
</lux-layout>
```

### Größere Formularelemente (colSpan: x)
Über das Property "colSpan" kann die Größe eines Elements festgelegt werden. 
Im folgenden Beispiel sieht man ein 4-spaltiges Layout, bei dem das erste Element über zwei Spalten geht.
Bei dem zweiten Formularelement ist keine Konfiguration angegeben und deshalb greift hier der Default. D.h. 
 *luxLayoutRowItem ist eine verkürzte Schreibweise für  *luxLayoutRowItem="{ colSpan: 1, empty: false}".
 
HTML
```
<lux-layout>
  <lux-layout-form-row luxTitle="Lorem ipsum">
    <lux-input luxLabel="Element A" *luxLayoutRowItem="{ colSpan: 2 }"></lux-input>
    <lux-input luxLabel="Element B" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element C" *luxLayoutRowItem></lux-input>
  </lux-layout-form-row>
</lux-layout>
```


### Leerraum (empty: true)
Ein Leerraum kann über ein entsprechendes Div-Element realisiert werden. Im folgenden Beispiel sieht man 
ein 4-spaltiges Layout, bei dem das erste Formularelement den halben Platz einnimmt und der Rest leer bleibt.

HTML
```
<lux-layout>
  <lux-layout-form-row>
    <lux-input luxLabel="Element A" *luxLayoutRowItem="{ colSpan: 2 }"></lux-input>
    <div *luxLayoutRowItem="{ empty: true, colSpan: 2 }"></div>
  </lux-layout-form-row>
</lux-layout>
```

### Gap
Der Gap kann über das Property "luxGap" angepasst werden. 

HTML
```
<lux-layout>
  <lux-layout-form-row [luxGap]="{ row: '50px', rowItem: '25px', column: '10px'}">
    <lux-input luxLabel="Element A" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element B" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element C" *luxLayoutRowItem></lux-input>
  </lux-layout-form-row>
</lux-layout>
```

### Margin
Der Margin kann über das Property "luxMargin" angepasst werden. 

HTML
```
<lux-layout>
  <lux-layout-form-row [luxMargin]="{ xs: '10%', lg: '20%', marginLeft: true, marginRight: true}">
    <lux-input luxLabel="Element A" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element B" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element C" *luxLayoutRowItem></lux-input>
  </lux-layout-form-row>
</lux-layout>
```

### Umbrechen
Über das Property "luxWrapAt" kann beeinflusst werden, wann aus der Zeile eine Spalte wird und 
die Formularelemente anstatt nebeneinander untereinander angezeigt werden.

HTML
```
<lux-layout>
  <lux-layout-form-row luxWrapAt="sm">
    <lux-input luxLabel="Element A" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element B" *luxLayoutRowItem></lux-input>
    <lux-input luxLabel="Element C" *luxLayoutRowItem></lux-input>
  </lux-layout-form-row>
</lux-layout>
```

### Layout über die zentrale Konfiguration global anpassen
Siehe [Config - Layout](config-(v13)#layout).

TS
```
const myConfiguration: LuxComponentsConfigParameters = {
  [...]
  layout: {
    formRow: {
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

[[/lux-layout/lux-layout/assets/lux-layout-form-row-2-spaltig-desktop.png]]

Mobile

[[/lux-layout/lux-layout/assets/lux-layout-form-row-2-spaltig-mobile.png]]

HTML
```
<lux-card>
    <lux-card-content>
      <lux-layout>
        <lux-layout-form-row luxTitle="2-Spaltenlayout">
          <lux-input luxLabel="Element A" *luxLayoutRowItem></lux-input>
          <lux-input luxLabel="Element B" *luxLayoutRowItem></lux-input>
        </lux-layout-form-row>
        <lux-layout-form-row>
          <lux-input luxLabel="Element C" *luxLayoutRowItem="{ colSpan: 2 }"></lux-input>
        </lux-layout-form-row>
        <lux-layout-form-row>
          <lux-input luxLabel="Element D" *luxLayoutRowItem></lux-input>
          <div *luxLayoutRowItem="{ empty: true }"></div>
        </lux-layout-form-row>
      </lux-layout>
    </lux-card-content>
  </lux-card>
```

### 3-Spaltenlayout
Desktop

[[/lux-layout/lux-layout/assets/lux-layout-form-row-3-spaltig-desktop.png]]

Mobile

[[/lux-layout/lux-layout/assets/lux-layout-form-row-3-spaltig-mobile.png]]

HTML
```
<lux-card>
  <lux-card-content>
    <lux-layout>
      <lux-layout-form-row luxTitle="3-Spaltenlayout">
        <lux-input luxLabel="Element A" *luxLayoutRowItem></lux-input>
        <lux-input luxLabel="Element B" *luxLayoutRowItem></lux-input>
        <lux-input luxLabel="Element C" *luxLayoutRowItem></lux-input>
      </lux-layout-form-row>
      <lux-layout-form-row>
        <lux-input luxLabel="Element D" *luxLayoutRowItem="{ colSpan: 2 }"></lux-input>
        <lux-input luxLabel="Element E" *luxLayoutRowItem></lux-input>
      </lux-layout-form-row>
      <lux-layout-form-row>
        <lux-input luxLabel="Element F" *luxLayoutRowItem="{ colSpan: 2 }"></lux-input>
        <div *luxLayoutRowItem="{ empty: true }"></div>
      </lux-layout-form-row>
      <lux-layout-form-row>
        <lux-input luxLabel="Element G" *luxLayoutRowItem="{ colSpan: 3 }"></lux-input>
      </lux-layout-form-row>
     </lux-layout>
  </lux-card-content>
</lux-card>
```
