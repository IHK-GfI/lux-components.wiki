- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxCommonModule  |
| selector      | 1.4.15  | lux-label        |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxId | string | 1.4.15 | Setzt die (HTML-)ID des spans, welches den Inhalt anzeigt. | undefined |

## Beispiele

### 1. Einfaches Label
[[/lux-common/lux-label/assets/example1.png]]

Html
```
<lux-label luxId="gesamtsummePKW">21.000,00 EUR</lux-label>
```
