- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| import        |         | LuxDirectivesModule |
| selector      | 1.7.1   | luxTabIndex         |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTabIndex | string | 1.5.21, 1.7.1 | Bestimmt den TabIndex für das Ziel dieser Direktive. | '0' |
| luxApplyToParent | boolean | 1.5.21, 1.7.1 | Bestimmt, ob der Tab-Index auch für das Parent-Element des Ziels gelten soll. | false |
| luxApplyToChildren | boolean | 1.5.21, 1.7.1 | Bestimmt, ob die Direktive die Kind-Elemente des Ziels nach den luxPotentialChildren durchsucht und für sie den Tab-Index setzt. | true |
| luxPotentialChildren | string[] | 1.5.21, 1.7.1 | Enthält ein Array mit den möglichen Kind-Elementen des Ziels, welche für einen Tab-Index in Frage kommen. | ['input', 'textarea', 'a', 'button'] |

## Beispiele

### 1. Simple

Html
```
<lux-datepicker luxLabel="Tabindex 1 (LuxDatepicker)" luxTabIndex="1">
</lux-datepicker>
<lux-checkbox luxLabel="Tabindex 3 (LuxCheckbox)" luxTabIndex="3">
</lux-checkbox>
<lux-select luxLabel="Tabindex 2 (LuxSelect)" luxTabIndex="2">
</lux-select>
<lux-toggle luxLabel="Tabindex 4 (LuxToggle)" luxTabIndex="4">
</lux-toggle>
<lux-button luxLabel="Tabindex 5 (LuxButton)" luxTabIndex="5">
</lux-button>
```

### 2. Nur Parent mit Tabindex versehen

Html
```
<input placeholder="Tabindex 1" luxTabIndex="1" [luxApplyToParent]="true" [luxApplyToChildren]="false">
<input placeholder="Tabindex 3" luxTabIndex="3" [luxApplyToParent]="true" [luxApplyToChildren]="false">
<input placeholder="Tabindex 2" luxTabIndex="2" [luxApplyToParent]="true" [luxApplyToChildren]="false">
<input placeholder="Tabindex 4" luxTabIndex="4" [luxApplyToParent]="true" [luxApplyToChildren]="false">
```

### 3. Nur spezielle Children mit Tabindex versehen

Ts
```
children = ['input', 'button', 'a', 'textarea', 'div', 'span']
```

Html
```
<lux-datepicker luxLabel="Tabindex 1 (LuxDatepicker)" luxTabIndex="1" [luxPotentialChildren]="children">
</lux-datepicker>
<lux-checkbox luxLabel="Tabindex 3 (LuxCheckbox)" luxTabIndex="3" [luxPotentialChildren]="children">
</lux-checkbox>
<lux-select luxLabel="Tabindex 2 (LuxSelect)" luxTabIndex="2" [luxPotentialChildren]="children">
</lux-select>
<lux-toggle luxLabel="Tabindex 4 (LuxToggle)" luxTabIndex="4" [luxPotentialChildren]="children">
</lux-toggle>
<lux-button luxLabel="Tabindex 5 (LuxButton)" luxTabIndex="5" [luxPotentialChildren]="children">
</lux-button>
```
