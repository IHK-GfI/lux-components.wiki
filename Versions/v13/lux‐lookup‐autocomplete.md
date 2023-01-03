[[/lux-lookup/lux-lookup-autocomplete/assets/lux-lookup-autocomplete.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Services](#services)
  - [LuxLookupService](#luxlookupservice)
  - [LuxLookupHandlerService](#luxlookuphandlerservice)
- [Classes / Interfaces](#classes--interfaces)
  - [LuxLookupTableEntry](#luxlookuptableentry)
  - [LuxLookupParameters](#luxlookupparameters)
  - [LuxFieldValues](#luxfieldvalues)
  - [LuxBehandlungsOptionenUngueltige](#luxbehandlungsoptionenungueltige)
- [Beispiele](#beispiele)
  - [1. Simple Lookup-Autocomplete](#1-simple-lookup-autocomplete)
  - [2. Custom Styling](#2-custom-styling)

## Overview / API

### Allgemein

| Name          | Version | Beschreibung            |
| ------------- | ------- | ----------------------- |
| import        |         | LuxLookupModule         |
| selector      | 1.5.14  | lux-lookup-autocomplete |

### @Input

| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| luxDebounceTime | number | 1.5.14 | Definiert, wie lange die Verzögerung dauert bis die Werte nach dem eingegebenen Wert gefiltert werden | 250 |
| luxMaximumDisplayed | number | 1.5.14 | Definiert, wie viele Elemente maximal in der Selection-Box dargestellt werden. Wenn mehr Elemente gefunden wurden als hier angegeben, wird eine Box eingeblendet die dem User mitteilt, das weitere Daten durch Anpassen des Suchbegriffs dargestellt werden können. | 50 |
| luxLookupId | string | 1.5.14 | Enthält die ID, die diese Lookup-Komponente kennzeichnet. Wichtig: Muss definiert sein, da der LuxLookupHandler das Laden der Daten hierüber anstößt. | undefined |
| luxTableNo | number | 1.5.14 | Bestimmt die Schlüsseltabelle, aus welcher die Daten geladen werden sollen. Kann einfach als Number-Wert übergeben werden (z.B: 1032) | undefined |
| luxRenderProp | string | Function | 1.5.14 | Enthält die Property, welche für die Darstellung einzelnen Schlüsseltabelleneinträge genutzt wird. Wahlweise kann hier auch eine Funktion mitgegeben werden, welche als Parameter ein Objekt vom Typ LuxLookupTableEntry enthält und einen String als Rückgabewert besitzt. |
| luxBehandlungUngueltige | LuxBehandlungsOptionenUngueltige | 1.5.14 | Bestimmt wie mit ungültigen Einträgen umgegangen wird. Kann dabei folgende Werte beinhalten: LuxBehandlungsOptionenUngueltige.ausgrauen = Deaktiviert die ungültigen Einträge LuxBehandlungsOptionenUngueltige.ausblenden = Blendet die ungültigen Einträge aus LuxBehandlungsOptionenUngueltige.anzeigen = Zeigt die ungültigen Einträge an | ausgrauen |
| luxParameters | LuxLookupParameters | 1.5.14 | Beinhaltet die Parameter, welche für den Request Richtung Lookup-Service verwendet werden. Hier können die anzuzeigenden Felder, zu filternde Keys sowie die Option ob Schlüsselwerte mit führenden Nullen (raw) geholt werden, eingestellt werden.  | undefined |
| luxCustomStyles | Object | 1.5.14 | Enthält optional ein Objekt, welches Styles für die Darstellung der einzelnen Schlüsseltabelleneinträgen enthält.
| luxCustomInvalidStyles | Object | 1.5.14 | Enthält optional ein Objekt, welches Styles für die Darstellung von invaliden Schlüsseltabelleneinträgen enthält. Voraussetzung dafür ist allerdings, das die Behandlung der ungültigen Einträge auf "anzeigen" gesetzt ist.  |
| luxValue | LuxLookupTableEntry, LuxLookupTableEntry[] | 1.5.14 | Beinhaltet den aktuellen Wert der Komponente, es ist ein Two-Way-Binding möglich. | undefined |
| luxRequired | boolean | 1.5.0 | Bestimmt ob die Component ein Pflichtfeld ist oder nicht. | false |
| luxControlBinding | string | 1.5.0 | Das Controlbinding (z.B. firstname) verbindet das Formularelement mit einem Wert aus dem Modell. (!) Diese Eigenschaft kann nur verwendet werden, wenn das Element innerhalb eines Formulars verwendet wird. | undefined |
| luxErrorMessage | string | 1.5.0 | Fehlertext, wenn das Formularelement nicht valide ist. Der Fehlertext ersetzt den Hinweistext, wenn es einen gibt. Ersetzt den luxErrorCallback, wenn gesetzt. | undefined |
| luxDisabled | boolean | 1.5.0 | Bestimmt ob die Component deaktiviert ist oder nicht. Durch den Event-Emitter "luxDisabledChange" ist ein Two-Way-Binding möglich. | false |
| luxReadonly | boolean | 1.5.16 | Bestimmt ob sich das Feld im reinen Lese-Zustand befindet (ähnlich wie disabled, aber ohne die Auswirkungen auf Forms und andere visuelle Darstellung). | false |
| luxErrorCallback | Function | 1.7.1 | Callback-Funktion die aufgerufen wird nachdem die Validierung der Component stattgefunden hat. Hier kann dann entsprechend aus dem übergebenen Errors-Objekt ein Fehler ausgelesen und die passende Fehlermeldung zurückgegeben werden.| undefined |
| luxControlValidators | ValidatorFn, ValidatorFn[] | 1.7.1 | Validator-Funktion oder ein Array von Validator-Funktionen, die für diese Component hereingereicht werden können. Diese werden nur für nicht-ReactiveForms-Components angewendet und sollen so eine Validierung für "normale" Komponenten ermöglichen. | undefined |
| luxLabel | string | 1.7.11 | Property welche ein Label oberhalb der FormComponent (Ausnahme: LuxToggle und LuxCheckbox, diese stellen das Label rechts von der Schaltfläche dar) darstellt. | undefined |
| luxHint | string | 1.7.11 | Property, welche einen Tipp/Text unterhalb der FormComponent darstellt. | undefined |
| luxHintShowOnlyOnFocus | boolean | 10.1.0 | Gibt an, ob der Hinweis (siehe luxHint) nur angezeigt wird, wenn das Element den Fokus hat. | false |
| luxLabelLongFormat | boolean | 11.12.0 | Bestimmt, ob das Label mehrzeilig sein kann. Nutzung nur in Spalten empfohlen, da die Höhe des Formcontrols variieren kann. Dadurch kann die Ausrichtung an der Baseline nicht mehr gewährleistet werden. | false |
| luxOptionMultiline | boolean | 11.13.0 | Mit dieser Property können im Dropdown-Panel mehrzeilige Optionstexte angezeigt werden. | false |

### @Output

| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| luxBlur | EventEmitter \<FocusEvent\> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. Unterschied zu luxFocusOut (LUX-FORM-COMPONENT-BASE) ist der, dass dieses Event nur ausgegeben wird wenn das Element selbst den Fokus verliert und Kindelemente nicht betrachtet werden. |  |
| luxFocus | EventEmitter \<FocusEvent\> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. Unterschied zu luxFocusIn (LUX-FORM-COMPONENT-BASE) ist der, dass dieses Event nur ausgegeben wird wenn das Element selbst den Fokus erhält und Kindelemente nicht betrachtet werden. |  |
| luxDataLoaded | EventEmitter \<boolean\> | 1.5.14 | Output-Emitter, welcher mitteilt wenn Daten geladen wurden (true) oder ein Fehler aufgetreten ist (false). |  |
| luxDataLoadedAsArray | EventEmitter \<LuxLookupTableEntry[]\> | 13.2.0 | Output-Emitter, welcher mitteilt wenn Daten geladen wurden. |  |
| luxValueChange | EventEmitter \<LuxLookupTableEntry, LuxLookupTableEntry[]\> | 1.5.14 | Output-Emitter, der bei neuen Werten der Komponente ein Event ausgibt. |  |
| luxFocusIn | EventEmitter \<FocusEvent\> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter \<FocusEvent\> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter \<boolean\> | 1.7.21 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Services

### LuxLookupService

Der LuxLookupService dient den LuxLookupComponents dazu, auf die Lookup-Service Instanz der Backend-Seite zuzugreifen.

| Funktion | Typ | Beschreibung |
| -------- | --- | ------------ |
| getLookupTable(tableNo: string, parameters: LuxLookupParameters) | Observable <LuxLookupTableEntry[]> | Ruft die gleichnamige Schnittstelle des Lookup-Services auf und gibt anschließend Elemente mit den den Parametern entsprechenden Feldern wieder. |
| getTableEntries(tableNo: string, parameters: LuxLookupParameters) | Observable <LuxLookupTableEntry[]> | Ruft die gleichnamige Schnittstelle des Lookup-Services auf, filtert dabei nach den in den Parametern mitgegebenen "keys" und gibt anschließend die Elemente wieder. Die Funktionalität ist prinzipiell dieselbe wie bei getLookupTable, nur das hier eine Filterung nach "keys" stattfindet. |

### LuxLookupHandlerService

Der LuxLookupHandlerService dient der aufrufenden Komponente dazu, das Laden von Schlüsseltabelleninformationen auszulösen.

| Funktion | Typ | Beschreibung |
| -------- | --- | ------------ |
| reloadData(lookupId: string) | void | Triggert das Laden von Schlüsseltabellendaten für eine LookupComponent, vorausgesetzt, die richtige lookupId wird mitgegeben. |

## Classes / Interfaces

### LuxLookupTableEntry

Klasse, die einen einzelnen Eintrag aus einer Schlüsseltabelle kennzeichnet.

| Name | Typ | Beschreibung | Optional |
| ---- | --- | ------------ | -------- |
| key | string | Der einzigartige Schlüssel dieses einzelnen Eintrags. | nein |
| gueltigkeitBis | string, number | Der Timestamp, bis zu dem dieser Eintrag gültig ist. | ja |
| gueltigkeitVon | string, number | Der Timestamp, ab dem dieser Eintrag gültig ist. | ja |
| kurzText | string | Der Kurztext dieses Eintrags. | ja |
| langText1 | string | Der erste lange Text dieses Eintrags. | ja |
| langText2 | string | Der zweite lange Text dieses Eintrags. | ja |

### LuxLookupParameters

Klasse, die benutzt wird, um die Abfrage an den Lookup-Service im Backend zu modifizieren.

| Name | Typ | Beschreibung | Optional |
| ---- | --- | ------------ | -------- |
| knr | number | Eine 3-stellige Kammernummer (z.B. 101). | nein |
| keys | any[] | Array mit den fachlichen Schlüssel der gewünschten Tabelleneinträge. | ja |
| fields | LuxFieldValues[] | Enthält die Felder, die in den Resultaten angezeigt werden sollen. Mögliche Werte sind in dem entsprechenden Enum zu finden. | ja |
| raw | boolean | Schaltet das Normalisieren der zurückgegebenen Keys ein und aus (0012345 -> 12345) | ja |

### LuxFieldValues

Definiert welche Werte als "fields" übertragen werden können.

| Name |
| ---- |
| kurz |
| lang1 |
| lang2 |
| gueltig_von |
| gueltig_bis |

### LuxBehandlungsOptionenUngueltige

Definiert welche Optionen es gibt, um ungültige Einträge zu behandeln.

| Name |
| ---- |
| anzeigen |
| ausgrauen |
| ausblenden |

## Beispiele

### 1. Simple Lookup-Autocomplete

[[/lux-lookup/lux-lookup-autocomplete/assets/example1.png]]

Ts

```typescript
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
  ],
  providers: [
    LuxLookupService,
    LuxLookupHandlerService
  ],
  bootstrap:
    [AppComponent]
})
```

Ts

```typescript
selected: LuxLookupTableEntry = undefined;
/** Einstellungen für die Component vornehmen **/
 
 
// Ungültige Einträge werden angezeigt (andere Optionen wären ausblenden oder disabled darzustellen)
behandlungUngueltige: LuxBehandlungsOptionenUngueltige = LuxBehandlungsOptionenUngueltige.anzeigen;
// Die zu übergebenden http-Parameter konfigurieren
parameters: LuxLookupParameters = new LuxLookupParameters({
    knr: 101,
    raw: false,
    fields: [ LuxFieldValues.kurz, LuxFieldValues.lang1, LuxFieldValues.lang2 ],
    keys: []
});
  
constructor(private lookupHandler: LuxLookupHandlerService) {
}
  
// Es ist möglich, einen Reload der Daten über den LookupHandler anzustoßen
reloadData() {
    // dafür muss die luxLookupId an den Service übergeben werden
    this.lookupHandler.reloadData('beispiel');
}
```

Html

```htmö
<lux-lookup-autocomplete luxLabel="Beispiel" luxRenderProp="kurzText" [luxParameters]="parameters" [luxBehandlungUngueltige]="behandlungUngueltige"
                         luxTableNo="1032" luxHint="Ich bin ein Hint" (luxValueChange)="selected = $event" luxLookupId="beispiel">
</lux-lookup-autocomplete>
```

### 2. Custom Styling

[[/lux-lookup/lux-lookup-autocomplete/assets/example2.png]]

Ts

```typescript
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
  ],
  providers: [
   LuxLookupService,
   LuxLookupHandlerService
  ],
  bootstrap:
    [AppComponent]
})
```

Ts

```typescript
selected: LuxLookupTableEntry = undefined;
/** Einstellungen für die Component vornehmen **/
 
// Ungültige Einträge werden angezeigt (andere Optionen wären ausblenden oder disabled darzustellen)
behandlungUngueltige: LuxBehandlungsOptionenUngueltige = LuxBehandlungsOptionenUngueltige.anzeigen;
// Die zu übergebenden http-Parameter konfigurieren
parameters: LuxLookupParameters = new LuxLookupParameters({
    knr: 101,
    raw: false,
    fields: [ LuxFieldValues.kurz, LuxFieldValues.lang1, LuxFieldValues.lang2 ],
    keys: []
});
  
customValidStyles = { 'text-decoration': 'underline', 'color': 'green' };
customInvalidStyles = { 'text-decoration': 'line-through', 'color': 'red' };
constructor(private lookupHandler: LuxLookupHandlerService) {
}
  
// Es ist möglich, einen Reload der Daten über den LookupHandler anzustoßen
reloadData() {
    // dafür muss die luxLookupId an den Service übergeben werden
    this.lookupHandler.reloadData('beispiel');
}
 
 
// Die Render-Funktion, die die Darstellung der einzelnen Einträge modifiziert
customRenderFn(entry: LuxLookupTableEntry) {
    return '[RenderFn] ' + entry.kurzText;
}
```

Html

```html
<lux-lookup-autocomplete luxLabel="Beispiel" luxPlaceholder="Placeholder" [luxParameters]="parameters" [luxBehandlungUngueltige]="behandlungUngueltige"
                         luxTableNo="1032" luxHint="Ich bin ein Hint" (luxValueChange)="selected = $event" luxLookupId="beispiel"
                         [luxRenderProp]="customRenderFn" [luxCustomStyles]="customValidStyles" [luxCustomInvalidStyles]="customInvalidStyles">
</lux-lookup-autocomplete>
```
