[[/lux-layout/lux-divider/assets/lux-divider.png]]

- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLayoutModule  |
| selector      | 1.5.6   | lux-divider      |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxInset | boolean | 1.5.6 | Bestimmt ob der Divider über die komplette Breite der aktuellen Komponente geht oder nur mit einem leichten Versatz. | false |
| luxVertical | boolean | 1.5.6 | Bestimmt ob der Divider vertikal oder horizontal dargestellt wird. | false |

## Beispiele

### 1. Horizontal Divider
[[/lux-layout/lux-divider/assets/example1.png]]

Html
```
<div fxLayout="column">
    <p>
      Lorem ipsum
    </p>
    <lux-divider></lux-divider>
    <p>
      Dolor sit amet
    </p>
</div>
```

### 2. Vertical Divider
[[/lux-layout/lux-divider/assets/example2.png]]

Html
```
<div fxLayout="row">
    <p>
      Lorem ipsum
    </p>
    <lux-divider [luxVertical]="true"></lux-divider>
    <p>
      Dolor sit amet
    </p>
</div>
```
