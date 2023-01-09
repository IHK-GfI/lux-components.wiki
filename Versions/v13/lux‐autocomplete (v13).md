[[/lux-form/lux-autocomplete/assets/lux-autocomplete.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Ohne Formular](#1-ohne-formular)
  - [2. Mit Formular](#2-mit-formular)
  - [3. Mit Suffix und Präfix](#3-mit-suffix-und-präfix)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.5.0   | lux-autocomplete |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxOptions | any[] | 1.5.0 | Enthält das Array mit den einzelnen Vorschlägen für das Autocomplete-Feld. | [ ] |
| luxOptionLabelProp | string | 1.5.15 | Enthält den Namen des Feldes der für die Darstellung einer einzelnen Option genutzt werden soll. (Wenn Objekte als Optionen genutzt werden und kein einfaches String-Array). | 'label' |
| luxLookupDelay | number | 1.5.0 | Entspricht der Verzögerung in ms bis die Filterung nach Eingabe im Input-Feld einsetzt. | 500 |
| luxPlaceholder | string | 1.5.16 | Beinhaltet einen Platzhalter, der angezeigt wird solange kein Wert eingegeben wurde. | '' |
| luxSelectAllOnClick | boolean | 1.5.0 | Bestimmt ob das Anklicken des Input-Felds den kompletten Text darin selektiert. | true |
| luxStrict | boolean | 1.5.12 | Bestimmt ob nur Elemente aus der Auswahlliste gültig sind oder ob eigene Eingaben ebenfalls als gültiger Wert genommen werden dürfen. | true |
| luxTagId | string | 1.5.0 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxErrorMessageNotAnOption | string | 1.5.0 | Fehlermeldung, wenn der eingegebene Text keiner möglichen Option entspricht. | 'Der eingegebene Wert ist nicht Teil der Auswahl.' |
| luxValue | string | 1.5.6 | Two-Way-Binding ebenfalls möglich, wenn das Input-Feld nicht innerhalb eines Reactive-Forms ist. | undefined |
| luxRequired | boolean | 1.5.0 | Bestimmt ob die Component ein Pflichtfeld ist oder nicht. | false |
| luxControlBinding | string | 1.5.0 | Das Controlbinding (z.B. firstname) verbindet das Formularelement mit einem Wert aus dem Modell. (!) Diese Eigenschaft kann nur verwendet werden, wenn das Element innerhalb eines Formulars verwendet wird. | undefined |
| luxErrorMessage | string | 1.5.0 | Fehlertext, wenn das Formularelement nicht valide ist. Der Fehlertext ersetzt den Hinweistext, wenn es einen gibt. Ersetzt den luxErrorCallback, wenn gesetzt. | undefined |
| luxDisabled | boolean | 1.5.0 | Bestimmt ob die Component deaktiviert ist oder nicht. Durch den Event-Emitter "luxDisabledChange" ist ein Two-Way-Binding möglich. | false |
| luxReadonly | boolean | 1.5.16 | Bestimmt ob sich das Feld im reinen Lese-Zustand befindet (ähnlich wie disabled, aber ohne die Auswirkungen auf Forms und andere visuelle Darstellung). | false |
| luxErrorCallback | Function | 1.7.1 | Callback-Funktion die aufgerufen wird nachdem die Validierung der Component stattgefunden hat. Hier kann dann entsprechend aus dem übergebenen Errors-Objekt ein Fehler ausgelesen und die passende Fehlermeldung zurückgegeben werden.| undefined |
| luxControlValidators | ValidatorFn, ValidatorFn[] | 1.7.1 | Validator-Funktion oder ein Array von Validator-Funktionen, die für diese Component hereingereicht werden können. Diese werden nur für nicht-ReactiveForms-Components angewendet und sollen so eine Validierung für "normale" Komponenten ermöglichen. | undefined |
| luxLabel | string | 1.7.11 | Property welche ein Label oberhalb der FormComponent (Ausnahme: LuxToggle und LuxCheckbox, diese stellen das Label rechts von der Schaltfläche dar) darstellt. | undefined |
| luxHint | string | 1.7.11 | Property, welche einen Tipp/Text unterhalb der FormComponent darstellt. | undefined |
| luxHintShowOnlyOnFocus | boolean | 10.1.0 | Gibt an, ob der Hinweis (siehe luxHint) nur angezeigt wird, wenn das Element den Fokus hat. | false |
| luxPickValue | Function | 1.9.5 | Callback-Funktion die ein einzelnes Objekt vom selben Typ wie die luxOptions entgegennimmt. Hier kann dann ausgesucht werden, welches Property von der Komponente als Rückgabewert genutzt werden soll. Das ist vor allem dann nützlich, wenn nicht das ganze Objekt für die weitere Verwendung genutzt werden soll. Erfordert *luxStrict = true*  | undefined |
| luxFilterFn | Function (filterText: string, label: string, option: any) => boolean | 10.2.0 | Callback-Funktion zum Filtern der Optionen. Wenn keine individuelle Funktion angegeben wird, wird eine Teilstringsuche durchgeführt. | undefined |
| luxPanelWidth | string,number,null | 10.7.0 | Breite des Optionpanels | null (Optionpanel ist so breit wie das Autocomplete-Feld) |
| luxLabelLongFormat | boolean | 11.12.0 | Bestimmt, ob das Label mehrzeilig sein kann. Nutzung nur in Spalten empfohlen, da die Höhe des Formcontrols variieren kann. Dadurch kann die Ausrichtung an der Baseline nicht mehr gewährleistet werden. | false |
| luxOptionMultiline | boolean | 11.13.0 | Mit dieser Property können im Dropdown-Panel mehrzeilige Optionstexte angezeigt werden. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxOptionSelected | EventEmitter<any> | 1.5.0 | Output-Event welches ausgelöst wird sobald ein Wert aus der Auswahlliste selektiert wurde. Gibt das selektierte Element mit. |  |
| luxValueChange | EventEmitter<any> | 1.5.6 | Output-Event welches ausgelöst wird sobald sich der luxValue-Wert ändert. Ermöglicht das Two-Way-Binding an luxValue |  |
| luxFocusIn | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter <boolean> | 1.7.21 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Beispiele

### 1. Ohne Formular
[[/lux-form/lux-autocomplete/assets/example1.png]]

Ts
```
options = [
  {label: 'Meine Aufgaben', value: 'A'},
  {label: 'Gruppenaufgaben', value: 'B'},
  {label: 'Zurückgestellte Aufgaben', value: 'C'},
  {label: 'Vertretungsaufgaben', value: 'D'}
];
selected: any;
```

Html
```
<lux-autocomplete luxLabel="Mein Autocomplete" luxPlaceholder="Mein Placeholder" luxOptionLabelProp="label"
                  [luxOptions]="options" [(luxValue)]="selected">
</lux-autocomplete>
```

### 2. Mit Formular
[[/lux-form/lux-autocomplete/assets/example2.png]]

Ts
```
options = [
    {label: 'Meine Aufgaben', value: 'A'},
    {label: 'Gruppenaufgaben', value: 'B'},
    {label: 'Zurückgestellte Aufgaben', value: 'C'},
    {label: 'Vertretungsaufgaben', value: 'D'}
];
    
myGroup = new FormGroup({
    autocomplete: new FormControl('', Validators.required)
});
```

Html
```
<lux-autocomplete luxLabel="Mein Autocomplete" luxPlaceholder="Mein Placeholder" luxOptionLabelProp="label"
                  [luxOptions]="options" luxControlBinding="autocomplete">
</lux-autocomplete>
```

### 3. Mit Suffix und Präfix
[[/lux-form/lux-autocomplete/assets/example3.png]]

Ts
```
options = [
    {label: 'Meine Aufgaben', value: 'A'},
    {label: 'Gruppenaufgaben', value: 'B'},
    {label: 'Zurückgestellte Aufgaben', value: 'C'},
    {label: 'Vertretungsaufgaben', value: 'D'}
];
    
myGroup = new FormGroup({
    autocomplete: new FormControl('')
});
```

Html
```
<lux-autocomplete luxLabel="Mein Autocomplete" luxPlaceholder="Mein Placeholder" luxOptionLabelProp="label"
                  [luxOptions]="options" luxControlBinding="autocomplete">
    <lux-input-prefix>ABC</lux-input-prefix>
    <lux-input-suffix><lux-icon [luxIconName]="'fas fa-tasks'"></lux-icon></lux-input-suffix>
</lux-autocomplete>
```
