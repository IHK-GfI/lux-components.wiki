[[/lux-form/lux-slider/assets/lux-slider.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Ohne Formular](#1-ohne-formular)
  - [2. Mit Formular](#2-mit-formular)
  - [3. Mit DisplayWith-Function](#3-mit-displaywith-function)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.5.6   | lux-slider       |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxColor | string | 1.5.6 | Bestimmt das Farbschema (abhängig vom Theme) des Sliders, diese können auch im Typ SLIDER_COLORS der Slider-Komponente eingesehen werden. Mögliche Werte: 'primary' 'accent' 'warn' | ' primary' |
| luxVertical | boolean | 1.5.6 | Bestimmt ob der Slider vertikal dargestellt wird oder horizontal. | false |
| luxInvert | boolean | 1.5.6 | Bestimmt ob der Slider in der umgekehrten Richtung dargestellt wird (z.B. von links-nach-rechts statt von rechts-nach-links). | false |
| luxShowThumbLabel | boolean | 1.5.6 | Bestimmt ob beim Ziehen des Sliders ein Label mit dem aktuellen Wert im Slider. | true |
| luxShowThumbLabelAlways | boolean | 1.7.10 | Definiert, ob der Thumb-Label (wenn er angezeigt wird) immer sichtbar ist, oder nur wenn die Component den Fokus hat. | true |
| luxTickInterval | number | 1.5.6 | Bestimmt in welchen Abständen Markierungen entlang des Slider angezeigt werden, die Werte können im Typ SLIDER_TICK_INTERVAL der Slider-Komponente eingesehen werden. Mögliche Werte: 'auto' (Der Slider setzt die Ticks selbstständig) number (0 = keine Ticks, sonst relativ zur Anzahl der Steps => Interval von 4 und Step von 3 macht alle 12 Werte einen Tick) | 'auto' |
| luxValue | number | 1.5.6 | Beinhaltet den aktuellen Wert des Sliders als Zahlenwert. Erlaubt auch Two-Way-Binding. | 0 |
| luxMax | number | 1.5.6 | Bestimmt den Maximal-Wert des Sliders und kann nicht kleiner/gleich 0 und kleiner/gleich luxMin sein. | 100 |
| luxMin | number | 1.5.6 | Bestimmt den Minimal-Wert des Slider und kann nicht kleiner 0 und größer/gleich luxMax sein. | 0 |
| luxStep | number | 1.5.6 | Bestimmt die Größe der Schritte die in diesem Slider gemacht werden können. Diese können nur kleiner/gleich luxMax - luxMin sein. | 1 |
| luxTagId | string | 1.5.6 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxDisplayWith | (number, null) => string, number | 1.7.10 | Funktion, die die Darstellung des ThumbLabels beeinflusst. Erhält als Parameter den Wert den aktuellen Wert der Component und kann einen beliebigen String- oder auch Number-Wert zurückgeben. Dieser wird dann dargestellt. | undefined |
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
| luxChange | EventEmitter<MatSliderChange> | 1.5.6 | Output-Event welches beim Ändern des Slider-Wertes ausgelöst wird. |  |
| luxInput | EventEmitter<MatSliderChange> | 1.5.6 | Output-Event welches bereits beim Bewegen des Sliders ausgelöst wird. |  |
| luxValueChange | EventEmitter<number> | 1.5.6 | Output-Event welches ausgelöst wird, wenn sich luxValue ändert. Ermöglicht das Two-Way-Binding von luxValue. |  |
| luxValuePercent | EventEmitter<number> | 1.5.6 | Output-Event welches ausgelöst wird, wenn sich luxValue ändert. Es beinhaltet als Event den aktuellen Prozentwert des Sliders als Zahl (z.B. 55.5). |  |
| luxFocusIn | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter <boolean> | 1.7.21 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Beispiele

### 1. Ohne Formular
[[/lux-form/lux-slider/assets/example1.png]]

Ts
```
color: SLIDER_COLORS    = 'warn';
disabled: boolean       = false;
vertical: boolean       = false;
invert: boolean         = false;
showThumbLabel: boolean = true;
tickInterval: any       = 25;
value: number           = 30;
max: number             = 100;
min: number             = 10;
step: number            = 10;
percent: number         = 0;
```

Html
```
<lux-slider
  [luxColor]="color"
  [luxDisabled]="disabled"
  [luxVertical]="vertical"
  [luxInvert]="invert"
  [luxShowThumbLabel]="showThumbLabel"
  [luxTickInterval]="tickInterval"
  [(luxValue)]="value"
  [luxMax]="max"
  [luxMin]="min"
  [luxStep]="step"
  (luxValuePercent)="percent = $event"
  luxTagId="slidernoform">
</lux-slider>
```

### 2. Mit Formular 
[[/lux-form/lux-slider/assets/example2.png]]

Ts
```
color: SLIDER_COLORS    = 'primary';
vertical: boolean       = false;
invert: boolean         = false;
showThumbLabel: boolean = true;
tickInterval: any       = 'auto';
max: number             = 100;
min: number             = 10;
step: number            = 10;
percent: number         = 0;
 
formGroup: FormGroup;
 
constructor(private _fb: FormBuilder) {
    this.formGroup = this._fb.group({
      slider: [10, Validators.min(20)]
    });
}
```

Html
```
<div [formGroup]="formGroup" *ngIf="formGroup">
  <lux-slider
    [luxColor]="color"
    [luxVertical]="vertical"
    [luxInvert]="invert"
    [luxShowThumbLabel]="showThumbLabel"
    [luxTickInterval]="tickInterval"
    [luxMax]="max"
    [luxMin]="min"
    [luxStep]="step"
    (luxValuePercent)="percent = $event"
    luxControlBinding="slider"
    luxTagId="sliderform">
  </lux-slider>
  Formular-Value: {{formGroup.value | json}}
</div>
```

### 3. Mit DisplayWith-Function
[[/lux-form/lux-slider/assets/example3.png]]

Ts
```
displayFn(value: number | null): string | number {
  if (value && value >= 1000) {
    return Math.round(value / 1000) + 'k';
  }
  return value;
}
```

Html
```
<lux-slider
  [luxMax]="10000"
  [luxMin]="0"
  [luxDisplayWith]="displayFn">
</lux-slider>
```
