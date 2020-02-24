[[/lux-lookup/lux-lookup-label/assets/lux-lookup-label.png]]

- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLookupModule  |
| selector      | 1.7.2   | lux-lookup-label |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| lux-lookup-label |  | 1.7.2 | Selector |  |
| luxLookupKnr | number | 1.8.3 | Eine 3-stellige Kammernummer (z.B. 101) | undefined |
| luxLookupUrl | string | 1.8.3 | Eine Url für den Lookup-Service. | '/lookup/' |
| luxLookupId | string | 1.7.2 | EnthÃ¤lt die ID, die diese Lookup-Komponente kennzeichnet. Wichtig: Muss definiert sein, da der LuxLookupHandler das Laden der Daten hierüber anstößtt. | undefined |
| luxTableNo | string | 1.7.2 | Bestimmt die Schlüsseltabelle, aus welcher die Daten geladen werden sollen. Kann einfach als Number-Wert übergeben werden (z.B: 500211) | undefined |
| luxTableKey | string | 1.7.2 | Bestimmt den Key des Schlüsseltabelleneintrags, dessen Bezeichnung im Label gezeigt werden soll. | undefined |
| luxBezeichnung | string | 1.7.2 | Bestimmt, ob die Lang- oder Kurzbezeichnung des Schlüsseltabelleneintrags gezeigt werden solll. 'kurz': Kurzbezeichung 'lang': Langbezeichnung (beiden Zeilen der Langbezeichnung) | 'kurz' |

## Beispiele

### 1. Simple Lookup-Label
[[/lux-lookup/lux-lookup-label/assets/example1.png]]

Ts
```
// Einrichten der API-Route für den Lookup-Service in der Konfiguration
const myConfiguration: LuxComponentsConfigParameters = {
  lookupServiceUrl: '/lookup/'
};
 
 
@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    ...
    LuxComponentsConfigModule.forRoot(myConfiguration)
  ]
  bootstrap:
    [AppComponent]
})
```

Html
```
<lux-lookup-label luxLookupId="beispiel" luxTableNo="500211" luxTableKey="23" luxBezeichnung="lang">
</lux-lookup-label>
```
