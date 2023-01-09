[[/lux-pipes/luxRelativeTimestamp/assets/luxRelativeTimestamp.png]]

- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
Eine Pipe die es möglich macht, einen Timestamp in eine relative Zeitangabe umzuwandeln.

| Name          | Version | Beschreibung         |
| ------------- | ------- | -------------------- |
| import        |         | LuxPipesModule       |
| selector      | 1.4.2   | luxRelativeTimestamp |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| timestamp | number | 1.4.2 | Input-Wert der Pipe (muss nicht explizit bei Aufruf gefüllt werden) | - |
| defaultText | string | 1.4.2 | Parameter der den Default-Text anzeigt, wenn der timestamp-Wert null/undefined ist. | '' |
| prefix | string | 1.4.2 | Parameter der einen alternativen Präfix (anstelle von "in/vor") forciert. | undefined |

## Beispiele

### 1. Simple
Mögliche Ausgaben: Gestern, Heute, Morgen, [in/vor] x Tagen/Wochen/Monaten/Jahren.

Html
```
<p>
    {{1506525151786 | luxRelativeTimestamp }} <br />
    {{1506525151786 | luxRelativeTimestamp: 'Keine Fälligkeit'}} <br />
</p>
```

### 2. Custom Prefix
Mögliche Ausgaben: Gestern, Heute, Morgen, seit x Tagen/Wochen/Monaten/Jahren.

Html
```
<p>
  {{1506525151786 | luxRelativeTimestamp: 'Keine Fälligkeit': 'seit'}} <br />
</p>
```
