- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung          |
| ------------- | ------- | --------------------- |
| import        |         | LuxPipesModule        |
| selector      | 1.5.16  | luxPropertyFromObject |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxPropertyFromObject | any | 1.5.16 | Input-Wert der Pipe (muss nicht explizit ausgefüllt werden) | undefined |
| propertyNamePath | string | 1.5.16 | Enthält den "Pfad" zur gesuchten Property. Das kann direkt der Name der Property, aber auch über mehrere Unterobjekte verzweigt sein (siehe Beispiel). | undefined |

## Beispiele

### 1. Simple

Ts
```
exampleObject = {
    subObject: {
        propertyXY: 'Property Content-String'
    }
}
```

Html
```
<div>
    {{ exampleObject | luxPropertyFromObject:'subObject.propertyXY' }}
</div>
```


