# LUX-Label

- [LUX-Label](#lux-label)
  - [Overview / API](#overview--api)
    - [Allgemein](#allgemein)
    - [@Input](#input)
  - [Beispiel](#beispiel)

## Overview / API

### Allgemein

| Name     | Beschreibung    |
| -------- | --------------- |
| import   | LuxCommonModule |
| selector | lux-label       |

### @Input

| Name  | Typ    | Beschreibung                                               |
| ----- | ------ | ---------------------------------------------------------- |
| luxId | string | Setzt die (HTML-)ID des spans, welches den Inhalt anzeigt. |

## Beispiel

[[/lux-common/lux-label/assets/example1.png]]

Html

```html
<lux-label luxId="gesamtsummePKW">21.000,00 EUR</lux-label>
```
