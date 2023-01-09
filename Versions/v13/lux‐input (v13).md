[[/lux-form/lux-input/assets/lux-input.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Beispiele](#beispiele)
  - [1. Ohne Formular](#1-ohne-formular)
  - [2. Mit Suffix und Präfix](#2-mit-suffix-und-präfix)
  - [3. Mit Formular](#3-mit-formular)
  - [4. Komplexe Validierung mit Pattern](#4-komplexe-validierung-mit-pattern)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.3.9   | lux-input        |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxName | string | 1.9.1 | Der Name des Elements | undefined |
| luxType | string | 1.3.9 | Gibt den Typ (z.B. text, number, password, email,...) an. | 'text' |
| luxMaxLength | number | 1.8.2 | Gibt an, wie viele Zeichen erlaubt sind.  Vorsicht! Das funktioniert nicht für den Type "number". <br><br> Ab Version 11.5.0 wird ein Label angezeigt, das angibt, wie viele Zeichen (z.B. 10/50) noch eingegeben werden können. Über die Eigenschaft `luxHideCounterLabel` kann das Verhalten gesteuert werden. Bedingungen: luxType = `text` und das Element hat den Fokus. | undefined |
| luxNumberAlignLeft | boolean | 1.5.11 | Gibt an, ob Zahlen linksbündig dargestellt werden. | false |
| luxPlaceholder | string | 1.5.16 | Text der als Platzhalter, solange kein anderer Wert eingetragen ist, dargestellt wird. | '' |
| luxAutocomplete | string | 1.4.22 | Steuert, ob der Browser den Inhalt cachen darf. | 'on' |
| luxValue | string |  | Der Text-Wert des Input-Felds. Two-Way-Binding ebenfalls möglich, wenn das Input-Feld nicht innerhalb eines Reactive-Forms ist. | '' |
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
[[/lux-form/lux-input/assets/example1.png]]

Ts
```
firstname: string = '';
```

Html
```
<lux-input luxLabel="Vorname" [(luxValue)]="firstname" luxHint="Bitte geben Sie Ihren Vornamen ein"></lux-input>
```

### 2. Mit Suffix und Präfix
[[/lux-form/lux-input/assets/example2.png]]

Html
```
<lux-input luxLabel="Vorname">
    <lux-input-prefix><lux-icon [luxIconName]="'fas fa-cogs'"></lux-icon></lux-input-prefix>
    <lux-input-suffix><lux-icon [luxIconName]="'fas fa-user'"></lux-icon></lux-input-suffix>
</lux-input>
```

### 3. Mit Formular
[[/lux-form/lux-input/assets/example3.png]]

Ts
```
myGroup: FormGroup;
 
  constructor(private fb: FormBuilder) {
    this.myGroup = new FormGroup({
      user: new FormGroup(
        {
          firstname: new FormControl('', Validators.pattern('[a-zA-Z0-9]*')),
          lastname: new FormControl('', Validators.compose([Validators.required, Validators.minLength(3)])),
          email: new FormControl('', Validators.compose([Validators.required, Validators.email])),
          password: new FormControl(''),
        }
      ),
      description: new FormControl(''),
      donation: new FormControl('', Validators.compose([Validators.min(0), Validators.max(1000)])),
    });
 
    this.myGroup.controls['description'].disable();
}  
```

Html
```
<form [formGroup]="myGroup" #myForm>
  <div formGroupName="user">
    <h3>Benutzer</h3>
    <lux-input luxLabel="Vorname" luxControlBinding="firstname"></lux-input>
    <lux-input luxLabel="Nachname" luxControlBinding="lastname"></lux-input>
    <lux-input luxLabel="E-Mail" luxControlBinding="email">
      <lux-input-suffix>
        <lux-icon luxIconName="fas fa-at"></lux-icon>
      </lux-input-suffix>
    </lux-input>
    <lux-input luxLabel="Passwort" luxControlBinding="password" luxType="password">
      <lux-input-suffix>
        <lux-icon luxIconName="fas fa-lock"></lux-icon>
      </lux-input-suffix>
    </lux-input>
  </div>
  <lux-input luxLabel="Spende" luxControlBinding="donation" luxType="number">
    <lux-input-prefix>
      <lux-icon luxIconName="fas fa-money-check-alt"></lux-icon>
    </lux-input-prefix>
    <lux-input-suffix>
      .00 EUR
    </lux-input-suffix>
  </lux-input>
  <lux-input luxLabel="Beschreibung" luxControlBinding="description" luxHint="Ich bin ein Hinweis!"></lux-input>
</form>
```

### 4. Komplexe Validierung mit Pattern

[[/lux-form/lux-input/assets/example4a.png]]

[[/lux-form/lux-input/assets/example4b.png]]

Dieses Beispiel zeigt, wie man Validatoren kombinieren kann,
um komplexere Prüfungen umzusetzen. Zusätzlich wird über
einen individuellen ErrorCallback die Fehlermeldung bei Pattern-Verstößen
überschrieben.

Ts - Mit Formular

```typescript
  myGroup: FormGroup;

  constructor(private fb: FormBuilder) {
    this.myGroup = fb.group({
      knr: ['', Validators.compose([Validators.pattern(/^[\d]{1,3}$/), Validators.minLength(3), Validators.maxLength(3), Validators.min(100), Validators.max(199)])]
    });
  }

  errorCallback = (value, errors) => {
    // Hier wird nur die Fehlermeldung für das Muster überschrieben.
    // Für alle anderen Fehler soll die Standardfehlermeldung
    // verwendet werden (return null). 
    if (errors.pattern) {
      return 'Bitte geben Sie eine 3-stellige Kammernummer (z.B. 189) ein';
    }

    return null;
  }
}  
```

Html - Mit Formular

```html
<form [formGroup]="myGroup" >
      <lux-input luxLabel="Knr" luxControlBinding="knr" [luxErrorCallback]="errorCallback" [luxMaxLength]="3"></lux-input>
</form>
```

Ts - Ohne Formular

```typescript
  
  knr = '';

  validatorFnArr = [Validators.pattern(/^[\d]{1,3}$/), Validators.minLength(3), Validators.maxLength(3), Validators.min(100), Validators.max(199)];

  constructor() {
  }

  errorCallback = (value, errors) => {
    // Hier wurde nur die Fehlermeldung für das Muster überschrieben.
    if (errors.pattern) {
      return 'Bitte geben Sie eine 3-stellige Kammernummer (z.B. 189) ein';
    }

    // null bedeutet, dass die Standardfehlermeldung verwendet werden soll.
    return null;
  }

}  
```

Html - Ohne Formular

```html
<lux-input luxLabel="Knr" luxName="knr" [(luxValue)]="knr" [luxControlValidators]="validatorFnArr" [luxMaxLength]="3" [luxErrorCallback]="errorCallback"></lux-input>
```
