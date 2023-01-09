[[/lux-form/lux-select/assets/lux-select.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Ohne Formular](#1-ohne-formular)
    - [String-Array](#string-array)
    - [Object-Array](#object-array)
    - [Mit ng-template](#mit-ng-template)
    - [Mit Multiselect](#mit-multiselect)
  - [2. Mit Formular](#2-mit-formular)
  - [3. Mit pickValue-Fn](#3-mit-pickvalue-fn)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.4.18  | lux-select       |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxPlaceholder | string | 1.5.16 | Text der als Platzhalter, solange kein anderer Wert eingetragen ist, dargestellt wird. | undefined |
| luxMultiple | boolean | 1.1.9 | Gibt an, ob eine Mehrfachselektion erlaubt ist. | false |
| luxSelected | any | 1.1.9 | Das selektierte Element (luxMultiple = false). Die selektierten Elemente (luxMultiple = true). | null |
| luxOptions | any[] | 1.1.9 | Array, welches die möglichen Optionen für den Select bereitstellt. | [ ] |
| luxOptionLabelProp | string | 1.1.9 | Gibt das Property an, aus dem das Label geholt wird (siehe Beispiel unten). | '' |
| luxPickValue | Function | 1.5.22, 1.7.1 | Callback-Funktion die ein einzelnes Objekt vom selben Typ wie die luxOptions entgegennimmt. Hier kann dann ausgesucht werden, welches Property von der Komponente als Rückgabewert genutzt werden soll. Das ist vor allem dann nützlich, wenn nicht das ganze Objekt für die weitere Verwendung genutzt werden soll.  | undefined | 
| luxCompareWith | Function | 1.1.15 | Hier kann eine Vergleichsfunktion angegeben werden, die die Component dann benutzt um Objekte zu vergleichen. Aufbau: (o1: any, o2: any) => boolean; | (o1, o2) => o1 === o2 | 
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
| luxLabelLongFormat | boolean | 11.12.0 | Bestimmt, ob das Label mehrzeilig sein kann. Nutzung nur in Spalten empfohlen, da die Höhe des Formcontrols variieren kann. Dadurch kann die Ausrichtung an der Baseline nicht mehr gewährleistet werden. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxSelectedChange | EventEmitter<any> | 1.5.6 | Output-Event welches ausgelöst wird wenn ein Element/mehrere Elemente selektiert wurde/n. Ermöglicht das Two-Way-Binding an luxSelected. |
| luxFocusIn | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter <boolean> | 1.7.21 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Beispiele

### 1. Ohne Formular
[[/lux-form/lux-select/assets/example1_1.png]]
#### String-Array

Ts
```
options: any[] = ['männlich', 'weiblich'];
selected: any = this.options[1];
```

Html
```
<lux-select [luxOptions]="options" [luxSelected]="selected"></lux-select>
```

#### Object-Array

Ts
```
options: any[] = [
    { label: 'männlich', value: 'm' },
    { label: 'weiblich', value: 'w' },
];
selected: any = this.options[1];
```

Html
```
<lux-select [luxOptions]="options" [luxSelected]="selected" luxOptionLabelProp="label"></lux-select>
```

#### Mit ng-template

Ts
```
options: any[] = [
    { label: 'männlich', value: 'm' },
    { label: 'weiblich', value: 'w' }
];
selected: any = this.options[1];
```

Html
```
<lux-select [luxOptions]="options" [luxSelected]="selected">
  <ng-template let-option>
    {{ option.label }}
  </ng-template>
</lux-select>
```

#### Mit Multiselect
[[/lux-form/lux-select/assets/example1_2.png]]

Ts
```
options: any[] = [
    { label: 'männlich', value: 'm' },
    { label: 'weiblich', value: 'w' }
];
selected: any = [this.options[0], this.options[1]] ;
```

Html
```
<lux-select [luxOptions]="options" [luxSelected]="selected" [luxMultiple]="true">
  <ng-template let-option>
    {{ option.label }}
  </ng-template>
</lux-select>
```

### 2. Mit Formular
[[/lux-form/lux-select/assets/example2.png]]

Ts
```
options = [
    { label: 'männlich', value: 'm' },
    { label: 'weiblich', value: 'w' }
];
 
myGroup: FormGroup;
   
constructor() {
    this.myGroup = new FormGroup({
      select: new FormControl(this.options[0])
    }); 
}
```

Html
```
<form [formGroup]="myGroup">
    <lux-select [luxOptions]="options" luxControlBinding="select">
        <ng-template let-option>
            {{ option.label }}
        </ng-template>
    </lux-select>
</form>
```

### 3. Mit pickValue-Fn
[[/lux-form/lux-select/assets/example3.png]]

Ts
```
options = [
    { label: 'männlich', value: 'm' }, 
    { label: 'weiblich', value: 'w' }
];
 
selected = 'w';
  
pickFn(o) {
   return o ? o.value : undefined;
}
```

Html
```
<lux-select [luxOptions]="options" [(luxSelected)]="selected" [luxPickValue]="pickFn">
  <ng-template let-option>
    {{ option.label }}
  </ng-template>
</lux-select>
```
