[[/lux-form/lux-textarea/assets/lux-textarea.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Ohne Formular](#1-ohne-formular)
  - [2. Mit Formular](#2-mit-formular)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.5.11  | lux-textarea     |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxName | string | 1.9.1 | Der Name des Elements | undefined |
| luxMaxRows | number | 1.5.11 | Bestimmt die maximale Anzahl an Zeilen, die dieses Textarea-Feld haben kann. -1 bedeutet, das kein Wert festgelegt ist. | -1 |
| luxMinRows | number | 1.5.11 | Bestimmt die minimale Anzahl an Zeilen, welche von dieser Textarea angezeigt werden. | 0 |
| luxMaxLength | number | 1.8.2 | Gibt an, wie viele Zeichen erlaubt sind.  Vorsicht! Das funktioniert nicht für den Type "number". <br><br> Ab Version 11.5.0 wird ein Label angezeigt, das angibt, wie viele Zeichen (z.B. 10/50) noch eingegeben werden können. Über die Eigenschaft `luxHideCounterLabel` kann das Verhalten gesteuert werden. Bedingungen: luxType = `text` und das Element hat den Fokus. | undefined |
| luxPlaceholder | string | 1.5.16 | Text der als Platzhalter, solange kein anderer Wert eingetragen ist, dargestellt wird. | '' |
| luxAutocomplete | string | 1.4.22 | Steuert, ob der Browser den Inhalt cachen darf. | 'on' |
| luxValue | string | 1.5.11 | Der Text-Wert des Input-Felds. Two-Way-Binding ebenfalls möglich, wenn das Input-Feld nicht innerhalb eines Reactive-Forms ist. | '' |
| luxTagId | string | 1.4.5 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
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
| luxHideCounterLabel | boolean | 11.5.0 | Siehe Eigenschaft `luxMaxLength`. | false |
| luxLabelLongFormat | boolean | 11.12.0 | Bestimmt, ob das Label mehrzeilig sein kann. Nutzung nur in Spalten empfohlen, da die Höhe des Formcontrols variieren kann. Dadurch kann die Ausrichtung an der Baseline nicht mehr gewährleistet werden. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxBlur | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. Unterschied zu luxFocusOut ( ) ist der, dass dieses Event nur ausgegeben wird wenn das Element selbst den Fokus verliert und Kindelemente nicht betrachtet werden. |  |
| luxFocus | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. Unterschied zu luxFocusIn ( ) ist der, dass dieses Event nur ausgegeben wird wenn das Element selbst den Fokus erhält und Kindelemente nicht betrachtet werden. |  |
| luxValueChange | EventEmitter <string> | 1.5.1 | Output-Event das bei Änderungen am Value-Feld ausgestoßen wird. Ermöglicht das Two-Way-Binding an luxValue. |  |
| luxFocusIn | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter <boolean> | 1.7.21 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Beispiele

### 1. Ohne Formular
[[/lux-form/lux-textarea/assets/example1.png]]

Ts
```
value: string = '';
```

Html
```
<lux-textarea luxLabel="Addressinformationen" luxPlaceholder="Maria Musterfrau"
              luxHint="Bitte tragen Sie hier Ihre Daten ein" [luxMaxRows]="5" [(luxValue)]="value" [luxMinRows]="1">
</lux-textarea>
```

### 2. Mit Formular
[[/lux-form/lux-textarea/assets/example2.png]]

Ts
```
myGroup: FormGroup;
 
constructor(private fb: FormBuilder) {
    this.myGroup = this.fb.group({
        textarea: ['']
    });
}
```

Html
```
<form [formGroup]="myGroup">
    <lux-textarea luxLabel="Addressinformationen" luxPlaceholder="Maria Musterfrau"
              luxHint="Bitte tragen Sie hier Ihre Daten ein" [luxMaxRows]="5"
              [luxMinRows]="1" luxControlBinding="textarea">
    </lux-textarea>
</form>
{{ myGroup?.value | json }}
```
