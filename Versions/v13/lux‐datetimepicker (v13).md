[[/lux-form/lux-datetimepicker/assets/lux-datetimepicker.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Ohne Formular](#1-ohne-formular)
  - [2. Mit Formular](#2-mit-formular)
  - [3. Min- und Max-Datum](#3-min--und-max-datum)
  - [4. Eigener Filter](#4-eigener-filter)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung         |
| ------------- | ------- | -------------------- |
| import        |         | LuxFormModule        |
| selector      | 11.3.0  | lux-datetimepicker   |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxLabel | string | 11.3.0 | Property welche ein Label oberhalb der FormComponent (Ausnahme: LuxToggle und LuxCheckbox, diese stellen das Label rechts von der Schaltfläche dar) darstellt. | undefined |
| luxValue | string<br/>(ISO 8601 z.B. '2021-09-21T12:15:00.000Z') | 11.3.0 | Beinhaltet den aktuellen Wert des Datepickers als String (ISO 8601 z.B. '2021-09-21T00:00:00.000Z'). Initial kann auch ein Date-Objekt (UTC z.B. new Date(Date.UTC(2021, 8, 21, 12, 15))) hereingereicht werden, dieses wird dann von der Component konvertiert. | undefined |
| luxStartView | 'month', 'year', 'multi-year' | 11.3.0 | Bestimmt die Startansicht des Datepickers.| 'month' |
| luxStartDate | string<br/>(z.B. 01.01.2000, 00:00) | 11.3.0 | Legt die Standarddatum im Popup fest, wenn kein Wert gesetzt ist. | null |
| luxStartTime | number[]<br/>(z.B. \[12, 15\]) | 11.3.0 | Legt die Standardzeit im Popup fest, wenn kein Wert gesetzt ist. | null |
| luxMinDate | string<br/>(z.B. 01.01.2000, 00:00) | 11.3.0 | Das minimal zulässige Datum für den Datepicker.  | undefined |
| luxMaxDate | string<br/>(z.B. 31.12.2000, 23:59) | 11.3.0 | Das maximale zulässige Datum für den Datepicker. | undefined |
| luxOpened | boolean | 11.3.0 | Bestimmt, ob das Auswahlfenster ausgeklappt oder eingeklappt ist. | false |
| luxShowToggle | boolean | 11.3.0 | Gibt an, ob der Toggle-Button sichtbar ist oder nicht. | true |
| luxCustomFilter | LuxDateFilterFn | 11.3.0 | Der optionale eigene Filter für den Datepicker.  | undefined |
| luxPlaceholder | string | 11.3.0 | Text der als Platzhalter, solange kein anderer Wert eingetragen ist, dargestellt wird. | '' |
| luxRequired | boolean | 11.3.0 | Bestimmt, ob es sich um ein Pflichtfeld handelt. | false |
| luxControlBinding | string | 11.3.0 | Das Controlbinding (z.B. startDate) verbindet das Formularelement mit einem Wert aus dem Modell. (!) Diese Eigenschaft kann nur verwendet werden, wenn das Element innerhalb eines Formulars verwendet wird. | undefined |
| luxErrorMessage | string | 11.3.0 | Fehlertext, wenn das Formularelement nicht valide ist. Der Fehlertext ersetzt den Hinweistext, wenn es einen gibt. Ersetzt den luxErrorCallback, wenn gesetzt. | undefined |
| luxDisabled | boolean | 11.3.0 | Bestimmt, ob die Component deaktiviert ist oder nicht. Durch den Event-Emitter "luxDisabledChange" ist ein Two-Way-Binding möglich. | false |
| luxReadonly | boolean | 11.3.0 | Bestimmt, ob sich das Feld im reinen Lese-Zustand befindet (ähnlich wie disabled, aber ohne die Auswirkungen auf Forms und andere visuelle Darstellung). | false |
| luxErrorCallback | Function | 11.3.0 | Callback-Funktion die aufgerufen wird nachdem die Validierung der Component stattgefunden hat. Hier kann dann entsprechend aus dem übergebenen Errors-Objekt ein Fehler ausgelesen und die passende Fehlermeldung zurückgegeben werden.| undefined |
| luxControlValidators | ValidatorFn, ValidatorFn[] | 11.3.0 | Validator-Funktion oder ein Array von Validator-Funktionen, die für diese Component hereingereicht werden können. Diese werden nur für nicht-ReactiveForms-Components angewendet und sollen so eine Validierung für "normale" Komponenten ermöglichen. | undefined |
| luxHint | string | 11.3.0 | Property, welche einen Tipp/Text unterhalb der FormComponent darstellt. | undefined |
| luxHintShowOnlyOnFocus | boolean | 11.3.0 | Gibt an, ob der Hinweis (siehe luxHint) nur angezeigt wird, wenn das Element den Fokus hat. | false |
| luxTagId | string | 11.3.0 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxLabelLongFormat | boolean | 11.12.0 | Bestimmt, ob das Label mehrzeilig sein kann. Nutzung nur in Spalten empfohlen, da die Höhe des Formcontrols variieren kann. Dadurch kann die Ausrichtung an der Baseline nicht mehr gewährleistet werden. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxValueChange | EventEmitter <string> | 11.3.0 | Output-Event das bei Änderungen am Value-Feld ausgestoßen wird. Ermöglicht das Two-Way-Binding an luxValue. |  |
| luxBlur | EventEmitter<FocusEvent> | 11.3.0 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. Unterschied zu luxFocusOut (LUX-FORM-COMPONENT-BASE) ist der, dass dieses Event nur ausgegeben wird, wenn das Element selbst den Fokus verliert und Kindelemente nicht betrachtet werden. |  |
| luxFocus | EventEmitter<FocusEvent> | 11.3.0 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. Unterschied zu luxFocusIn (LUX-FORM-COMPONENT-BASE) ist der, dass dieses Event nur ausgegeben wird, wenn das Element selbst den Fokus erhält und Kindelemente nicht betrachtet werden. |  |
| luxFocusIn | EventEmitter <FocusEvent> | 11.3.0 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter <FocusEvent> | 11.3.0 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter <boolean> | 11.3.0 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Beispiele

### 1. Ohne Formular
[[/lux-form/lux-datetimepicker/assets/example1.png]]

Ts
```
valueAsDate = new Date(Date.UTC(2021, 8, 21, 14, 15));
valueAsIsoString =  '2021-09-21T14:15:00.000Z';
```

Html
```
<lux-datetimepicker luxLabel="Datetimepicker" [(luxValue)]="valueAsDate"></lux-datetimepicker>
<lux-datetimepicker luxLabel="Datetimepicker" [(luxValue)]="valueAsIsoString" [luxDisabled]="true"></lux-datetimepicker>
```

### 2. Mit Formular
[[/lux-form/lux-datetimepicker/assets/example2.png]]

Ts
```
form: FormGroup;

constructor(private fb: FormBuilder) {}

ngOnInit() {
this.form = this.fb.group({
  valueAsDate: [new Date(Date.UTC(2021, 8, 21, 14, 15))],
  valueAsIsoString: ['2021-09-21T14:15:00.000Z']
});

this.form.get('valueAsIsoString').disable();
}
```

Html
```
<div [formGroup]="form">
  <lux-datetimepicker luxLabel="Datetimepicker" luxControlBinding="valueAsDate"></lux-datetimepicker>
  <lux-datetimepicker luxLabel="Datetimepicker" luxControlBinding="valueAsIsoString"></lux-datetimepicker>
</div>
```

### 3. Min- und Max-Datum
[[/lux-form/lux-datetimepicker/assets/example3.png]]

Ts
```
value: string = new Date().toLocaleDateString() + ', 12:45';
```

Html
```
<lux-datetimepicker luxLabel="Datetimepicker" luxMinDate="02.02.2000, 00:00" luxMaxDate="02.02.2050, 23:59" [(luxValue)]="value"></lux-datetimepicker>
```

### 4. Eigener Filter
[[/lux-form/lux-datetimepicker/assets/example4.png]]

Ts
```
myFilter = (d: Date): boolean => {
    const day = d.getDay();
    // Samstag und Sonntag in der Date-Auswahl deaktivieren
    return day !== 0 && day !== 6;
}
```

Html
```
<lux-datetimepicker luxLabel="Datetimepicker" [luxCustomFilter]="myFilter"></lux-datetimepicker>
```
