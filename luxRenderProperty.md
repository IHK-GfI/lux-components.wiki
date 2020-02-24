- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| import        |         | LuxPipesModule      |
| selector      | 1.5.16  | luxRenderProperty   |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxRenderProperty | any | 1.5.16 | Input-Wert der Pipe (muss nicht explizit ausgefüllt werden) | undefined |
| renderPropertyName | string | 1.5.16 | Name der Property, die aus dem Objekt herausgelesen werden soll. | undefined |

## Beispiele

### 1. Simple

Ts
```
exampleObject = { propertyXY: 'Property Content-String' }
```

Html
```
<div>
    {{ exampleObject | luxRenderProperty:'propertyXY' }}
</div>
```


