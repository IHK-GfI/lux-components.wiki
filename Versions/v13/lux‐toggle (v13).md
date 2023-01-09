[[/lux-form/lux-toggle/assets/lux-toggle.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Ohne Formular](#1-ohne-formular)
  - [2. Mit Two-Way-Binding](#2-mit-two-way-binding)
  - [3. Mit Formular](#3-mit-formular)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.1.3   | lux-toggle       |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTagId | string | 1.4.5 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxChecked | boolean | 1.4.0 | Beschreibt den Zustand der Component (true = checked, false = unchecked). Two-Way-Binding ebenfalls möglich, wenn die Component nicht innerhalb eines Formulars verwendet wird. | false |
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

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxCheckedChange | EventEmitter <any> | 1.5.6 | Output-Event welches ausgelöst wird, sobald sich der Checked-Zustand geändert hat. Ermöglicht das Two-Way-Binding an luxChecked. |  |
| luxFocusIn | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter <boolean> | 1.7.21 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Beispiele

### 1. Ohne Formular
[[/lux-form/lux-toggle/assets/example1.png]]

Ts
```
checked: boolean = true;
 
onCheckedChange($event: boolean) {
    console.log($event);
}
```

Html
```
<lux-toggle luxLabel="Hungrig" [luxChecked]="checked" (luxCheckedChange)="onCheckedChange($event)"></lux-toggle>
```

### 2. Mit Two-Way-Binding
[[/lux-form/lux-toggle/assets/example2.png]]

Ts
```
checked: boolean = true;
```

Html
```
<lux-toggle luxLabel="Hungrig" [(luxChecked)]="checked"></lux-toggle>

```

### 3. Mit Formular
[[/lux-form/lux-toggle/assets/example3.png]]

Ts
```
myGroup: FormGroup;
constructor() {
    this.myGroup = new FormGroup({
      hungry: new FormControl(false, Validators.requiredTrue)
    });
}
```

Html
```
<form [formGroup]="myGroup">
    <lux-toggle luxLabel="Hungrig" luxControlBinding="hungry"></lux-toggle>
</form>
```
