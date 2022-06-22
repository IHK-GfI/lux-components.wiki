[[/lux-form/lux-chips/assets/lux-chips.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Components](#components)
  - [LuxChipGroupComponent](#luxchipgroupcomponent)
    - [Allgemein](#allgemein-1)
    - [@Input](#input-1)
    - [@Output](#output-1)
  - [LuxChipComponent](#luxchipcomponent)
    - [Allgemein](#allgemein-2)
    - [@Input](#input-2)
    - [@Output](#output-2)
- [Beispiele](#beispiele)
  - [1. Simple Chips](#1-simple-chips)
  - [2. Chipgroup mit Eingabefeld](#2-chipgroup-mit-eingabefeld)
  - [3. Chips mit Autocomplete](#3-chips-mit-autocomplete)
  - [4. Chips im Formular](#4-chips-im-formular)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.4.16  | lux-chips        |

Ober-Komponente der LuxChips. Kann einzelne LuxChip- oder auch die LuxChipGroup-Komponenten enthalten.

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxOrientation | string | 1.4.16 | Definiert die Ausrichtung der Chips. Mögliche Werte: 'horizontal' | 'vertical' | 'horizontal' |
| luxInputAllowed | boolean | 1.4.16 | Boolean-Flag der definiert ob das Input-Feld für das dynamische Hinzufügen von Chips verfügbar sein soll. | false |
| luxInputLabel | string | 1.4.16 | Der Text der über dem Input-Feld angezeigt wird. | 'Neu' |
| luxDisabled | boolean | 1.4.16 | Boolean-Flag der definiert ob diese LuxChips-Komponente und alle darunterliegenden LuxChipGroups und LuxChips deaktiviert sein sollen. Deaktiviert ebenfalls das Input-Feld, wenn auf true gesetzt. | false |
| luxNewChipGroup | LuxChipGroupComponent | 1.4.16 | Die LuxChipGroup der dynamisch neue LuxChips hinzugefügt werden, wenn eine Eingabe in dem Input-Feld gemacht wird. Wenn nicht gesetzt wird stattdessen das @Output-Event luxChipAdded ausgelöst, damit der Aufrufer selbst reagieren kann. | undefined |
| luxAutocompleteOptions | string[] | 1.7.10 | Optionales Array, welches dann - vorausgesetzt luxInputAllowed hat den Wert true - in einem Autocomplete-Feld unterhalb des Inputs dargestellt wird. | [] |
| luxMultiple | boolean | 1.7.15 | Flag welches definiert, ob mehrere Chips als "selected" markiert werden können oder nur ein einzelnes. | true |
| luxPlaceholder | string | 11.12.0 | Text der als Platzhalter, solange kein anderer Wert eingetragen ist, dargestellt wird. | '' |
| luxLabelLongFormat | boolean | 11.12.0 | Bestimmt, ob das Label mehrzeilig sein kann. Nutzung nur in Spalten empfohlen, da die Höhe des Formcontrols variieren kann. Dadurch kann die Ausrichtung an der Baseline nicht mehr gewährleistet werden. | false |
| luxOptionMultiline | boolean | 11.13.0 | Mit dieser Property können im Dropdown-Panel mehrzeilige Optionstexte angezeigt werden. | false |
| luxStrict | boolean | 13.1.0 | Gibt an, ob nur Chips ausgewählt werden dürfen, die Teil der Optionen sind (siehe `luxAutocompleteOptions`). Doppelte Einträge sind ebenfalls nicht erlaubt. | false |
| luxControlBinding | string | 13.1.0 | Das Controlbinding (z.B. countries) verbindet das Formularelement mit einem Wert aus dem Modell. (!) Diese Eigenschaft kann nur verwendet werden, wenn das Element innerhalb eines Formulars verwendet wird. | undefined |
| luxControlValidators | ValidatorFn, ValidatorFn[] | 13.1.0 | Validator-Funktion oder ein Array von Validator-Funktionen, die für diese Component hereingereicht werden können. Diese werden nur für nicht-ReactiveForms-Components angewendet und sollen so eine Validierung für "normale" Komponenten ermöglichen. | undefined |
| luxRequired | boolean | 13.1.0 | Bestimmt ob die Component ein Pflichtfeld ist oder nicht. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| luxChipAdded | EventEmitter<string> | 1.4.16 | Output-Event welches ausgelöst wird, wenn keine spezielle LuxChipGroup für neue Chip-Einträge festgelegt ist. |  |

## Components
### LuxChipGroupComponent
Kapselt ein Array von Labels um eine Liste von Chips anzuzeigen. Für die Darstellung von mehreren Chips mit dem selben Aufbau.

Um den Inhalt eines einzelnen Chips zu definieren, erwartet die LuxChipGroup ein ng-template, welches dann jeden gewünschten Content enthalten kann.

Über let-chipItem am ng-template erhält man Zugriff auf das aktuelle Chip.
#### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 1.4.16  | lux-chip-group   |

#### @Input
| Name | Version | Beschreibung | Standard-Wert | 
| ---- | ------- | ------------ | ------------- |
| lux-chip-group | 1.4.16 | Selector |  |
| luxLabels | 1.4.16 | Enthält das Array mit den Labels, die in den einzelnen LuxChips angezeigt werden. Erlaubt auch das Two-Way-Binding (praktisch für die Arbeit in Reactive-Forms). | [ ] |
| luxColor | 1.4.16 | Definiert die Farbe der LuxChips innerhalb dieser LuxGroup. Mögliche Werte: 'primary', 'accent' und 'warn' | 'primary' |
| luxDisabled | 1.4.16 | Boolean-Flag der definiert ob die LuxChips in dieser LuxGroup deaktiviert sind oder nicht. | false |
| luxRemovable | 1.4.16 | Boolean-Flag der definiert ob die LuxChips in dieser LuxGroup entfernt werden können oder nicht. | true |
| luxSelected | 1.7.15 | Flag der bestimmt ob die Chips in dieser Group hervorgehoben dargestellt werden sollen. | true |

#### @Output
| Name | Version | Beschreibung | Standard-Wert | 
| ---- | ------- | ------------ | ------------- |
| luxChipClicked | 1.4.16 | Output-Event welches ausgelöst wird, wenn ein LuxChip angeklickt wird. Gibt das entsprechende Chip als Übergabeparameter mit. |  |
| luxChipAdded | 1.5.0 | Output-Event welches ausgelöst wird, wenn ein LuxChip hinzugefügt wird. |  |
| luxChipRemoved | 1.5.0 | Output-Event welches ausgelöst wird, wenn ein LuxChip entfernt wird. |  |
| luxChipSelected | 1.4.16 | Output-Event welches ausgelöst wird, wenn ein LuxChip ausgewählt wird. Gibt das entsprechende Chip als Übergabeparameter mit. |  |

### LuxChipComponent
Stellt einen einzelnen Chip dar.
#### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 1.4.16  | lux-chip         |

#### @Input
| Name | Version | Beschreibung | Standard-Wert | 
| ---- | ------- | ------------ | ------------- |
| lux-chip | 1.4.16 | Selector |  |
| luxColor | 1.4.16 | Definiert die Farbe dieses LuxChip. Mögliche Werte: 'primary', 'accent' und 'warn' | 'primary' |
| luxDisabled | 1.4.16 | Boolean-Flag der definiert ob dieser LuxChip deaktiviert ist oder nicht. Wenn auf true gesetzt, wird das Icon für das Entfernen dieses Chips versteckt. | false |
| luxRemovable | 1.4.16 | Boolean-Flag der definiert ob dieser LuxChip entfernt werden kann oder nicht. Wenn auf true gesetzt, wird ein Icon mit einem "x"-Symbol dargestellt, welches beim Klick das Remove-Event anstößt. | true |
| luxSelected | 1.7.15 | Flag, welches bestimmt ob der Chip hervorgehoben dargestellt werden soll. | true |


#### @Output
| Name | Version | Beschreibung | Standard-Wert | 
| ---- | ------- | ------------ | ------------- |
| luxChipRemoved | 1.4.16 | Output-Event welches ausgelöst wird, wenn auf das "x"-Symbol geklickt wird. Gibt den entsprechenden Index als Übergabeparameter mit. |  |
| luxChipClicked | 1.4.16 | Output-Event welches ausgelöst wird, wenn ein LuxChip angeklickt wird. Gibt den entsprechenden Index als Übergabeparameter mit. |  |
| luxChipSelected | 1.4.16 | Output-Event welches ausgelöst wird, wenn ein LuxChip ausgewählt wird. Gibt das entsprechende Chip als Übergabeparameter mit. |  |

## Beispiele

### 1. Simple Chips
[[/lux-form/lux-chips/assets/example1.png]]

Ts
```
chipClicked($event) {
    console.log($event);
}
 
chipRemoved($event) {
    console.log($event);
}
```

Html
```
<lux-chips>
  <lux-chip luxColor="primary">Primary Farbe</lux-chip>
  <lux-chip luxColor="warn">Warn Farbe</lux-chip>
  <lux-chip luxColor="accent">Accent Farbe</lux-chip>
  <lux-chip [luxDisabled]="true" (luxChipClicked)="chipClicked($event)">Deaktivierter Chip</lux-chip>
  <lux-chip [luxRemovable]="true" (luxChipRemoved)="chipRemoved($event)">Entfernbarer Chip</lux-chip>
</lux-chips>
```

### 2. Chipgroup mit Eingabefeld
[[/lux-form/lux-chips/assets/example2.png]]

Ts
```
chipItems: string[] = [ 'Chip 0', 'Chip 1', 'Chip 2', 'Chip 3'];
 
 
chipRemoved($event: string) {
    console.log($event);
}
 
 
chipAdded($event: string) {
    console.log($event);
}
 
 
chipItemClicked($event: any) {
    console.log($event);
}
```

Html
```
<lux-chips [luxInputAllowed]="true" luxInputLabel="Chip-Text eingeben" [luxNewChipGroup]="group">
  <lux-chip-group [luxLabels]="chipItems" luxColor="warn" [luxRemovable]="true"
                  (luxChipAdded)="chipAdded($event)" (luxChipRemoved)="chipRemoved($event)"
                  (luxChipClicked)="chipItemClicked($event)" #group>
  </lux-chip-group>
</lux-chips>
```

### 3. Chips mit Autocomplete
[[/lux-form/lux-chips/assets/example3.png]]

Ts
```
chips: string[] = [ 'Chip 0', 'Chip 1', 'Chip 2', 'Chip 3'];
options: string[] = ['Hallo', 'Ciao', 'Privet'];
 
 
chipAdded($event: string) {
  this.chips.push($event);
}
```

Html
```
<lux-chips [luxAutocompleteOptions]="options" [luxInputAllowed]="true" (luxChipAdded)="chipAdded($event)">
    <lux-chip luxColor="primary" *ngFor="let chip of chips">
        {{ chip }}
    </lux-chip>
</lux-chips>
```

### 4. Chips im Formular

[[/lux-form/lux-chips/assets/example4.png]]

Ts

```typescript
form: FormGroup;
autocompleteOptions = ['Belgien', 'Deutschland', 'Frankreich', 'Ukraine', 'USA'];

ngOnInit() {
    this.form = new FormGroup({
      countries: new FormControl(null, Validators.required)
    });
  }
```

Html

```html
<ng-container [formGroup]="form">
  <lux-chips
    luxInputLabel="Länder"
    luxControlBinding="countries"
    [luxStrict]="true"
    [luxInputAllowed]="true"
    [luxAutocompleteOptions]="autocompleteOptions"
    [luxNewChipGroup]="chipGroupForm">
    <lux-chip-group
      [luxRemovable]="true"
      [luxDisabled]="false"
      #chipGroupForm>
    </lux-chip-group>
  </lux-chips>
</ng-container>
```
