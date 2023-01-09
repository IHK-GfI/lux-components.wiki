[[/lux-form/lux-datepicker/assets/lux-datepicker.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Ohne Formular](#1-ohne-formular)
  - [2. Mit Formular](#2-mit-formular)
  - [3. Min- und Max-Date](#3-min--und-max-date)
  - [4. Eigener Filter](#4-eigener-filter)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.4.21  | lux-datepicker   |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxValue | string | 1.4.21 1.5.25, 1.7.1 17.13 | Beinhaltet den aktuellen Wert des Datepickers als Date-Objekt. Beinhaltet den aktuellen Wert des Datepickers als String-Objekt. Initial kann auch ein Date-Objekt hereingereicht werden, dieses wird dann von der Component konvertiert. | undefined |
| luxStartView | string | 1.4.21 | Bestimmt die Startansicht des Datepickers (Jahres- oder Monatsansicht). Mögliche Werte: 'month', 'year' | 'month' |
| luxTouchUi | boolean | 1.4.21 | Aktiviert bzw. Deaktiviert die vergrößerte Touch-Ansicht für den Datepicker (leichtere Eingabe für Mobilgeräte). | false |
| luxOpened | boolean | 1.4.21 | Bestimmt ob das Auswahlfenster ausgeklappt oder eingeklappt ist. | false |
| luxStartDate | string | 1.4.21 1.5.25, 1.7.1 | Bestimmt das Startdatum für den Datepicker. Nimmt Date-Objects und Date-Strings (z.B. '01.01.2018') entgegen. Nimmt nur noch Strings als mögliche Werte entgegen. | null |
| luxShowToggle | boolean | 1.4.21 | Bestimmt ob der Toggle-Button sichtbar ist oder nicht. | true |
| luxLocale | string | 1.4.21 | Entspricht der Sprachformatierung die für diesen Datepicker genommen werden soll. | 'de-DE' |
| luxTagId | string | 1.4.21 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxCustomFilter | Function | 1.4.21 | Der optionale eigene Filter für den Datepicker.  | undefined |
| luxMaxDate | string | 1.4.21 1.5.25, 1.7.1 | Das maximale zulässige Datum für den Datepicker. Nimmt Date-Objects und Date-Strings (z.B. '01.01.2018') entgegen. Nimmt nur noch Strings als mögliche Werte entgegen. | undefined |
| luxMinDate | string | 1.4.21 1.5.25, 1.7.1 | Das minimal zulässige Datum für den Datepicker. Nimmt Date-Objects und Date-Strings (z.B. '01.01.2018') entgegen. Nimmt nur noch Strings als mögliche Werte entgegen. | undefined |
| luxPlaceholder | string | 1.5.16 | Text der als Platzhalter, solange kein anderer Wert eingetragen ist, dargestellt wird. | '' |
| luxAutocomplete | string | 1.4.22 | Steuert, ob der Browser den Inhalt cachen darf. | 'on' |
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
| luxLabelLongFormat | boolean | 11.12.0 | Bestimmt, ob das Label mehrzeilig sein kann. Nutzung nur in Spalten empfohlen, da die Höhe des Formcontrols variieren kann. Dadurch kann die Ausrichtung an der Baseline nicht mehr gewährleistet werden. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxValueChange | EventEmitter <string> | 1.5.1 | Output-Event das bei Änderungen am Value-Feld ausgestoßen wird. Ermöglicht das Two-Way-Binding an luxValue. |  |
| luxBlur | EventEmitter<FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. Unterschied zu luxFocusOut (LUX-FORM-COMPONENT-BASE) ist der, dass dieses Event nur ausgegeben wird wenn das Element selbst den Fokus verliert und Kindelemente nicht betrachtet werden. |  |
| luxFocus | EventEmitter<FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. Unterschied zu luxFocusIn (LUX-FORM-COMPONENT-BASE) ist der, dass dieses Event nur ausgegeben wird wenn das Element selbst den Fokus erhält und Kindelemente nicht betrachtet werden. |  |
| luxFocusIn | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter <boolean> | 1.7.21 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Beispiele

### 1. Ohne Formular
[[/lux-form/lux-datepicker/assets/example1.png]]

Ts
```
value: string = new Date().toLocaleDateString();
```

Html
```
<lux-datepicker luxLabel="Datepicker" [luxTouchUi]="true" luxPlaceholder="DE" [(luxValue)]="value"></lux-datepicker>
<lux-datepicker luxLabel="Datepicker" [luxTouchUi]="true" luxLocale="jp-JP" luxPlaceholder="JP" [(luxValue)]="value"></lux-datepicker>
<lux-datepicker luxLabel="Datepicker" [luxTouchUi]="false" luxLocale="en-US" luxPlaceholder="US" [(luxValue)]="value"></lux-datepicker>
<lux-datepicker luxLabel="Datepicker" [luxDisabled]="true" luxLocale="en-US" luxPlaceholder="Disabled" [(luxValue)]="value"></lux-datepicker>
```

### 2. Mit Formular
[[/lux-form/lux-datepicker/assets/example2.png]]

Ts
```
form: FormGroup;
constructor(private fb: FormBuilder) {
    this.form = this.fb.group({
        datepicker: [new Date().toLocaleDateString()]
    });
}
```

Html
```
<div [formGroup]="form">
  <lux-datepicker luxLabel="Datepicker" luxControlBinding="datepicker">
  </lux-datepicker>
</div>
```

### 3. Min- und Max-Date
[[/lux-form/lux-datepicker/assets/example3.png]]

Ts
```
value: string = new Date().toLocaleDateString();
```

Html
```
<lux-datepicker luxLabel="Datepicker" luxMaxDate="02/02/2002" luxMinDate="02.02.2000" [(luxValue)]="value"></lux-datepicker>
```

### 4. Eigener Filter
[[/lux-form/lux-datepicker/assets/example4.png]]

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
<lux-datepicker luxLabel="Datepicker" [luxCustomFilter]="myFilter"></lux-datepicker>
```
