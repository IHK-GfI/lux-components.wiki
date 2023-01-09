[[/lux-form/lux-file-upload/assets/lux-file-upload.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Classes / Interfaces](#classes--interfaces)
  - [ILuxFileObject](#iluxfileobject)
  - [ILuxFileError](#iluxfileerror)
  - [LuxFileErrorCause](#luxfileerrorcause)
- [Beispiele](#beispiele)
  - [1. Simple](#1-simple)
  - [2. Mit Formular](#2-mit-formular)
  - [3. Mit Dateieinschränkungen](#3-mit-dateieinschränkungen)

## Overview / API

### Allgemein

| Name          | Version  | Beschreibung     |
| ------------- | -------- | ---------------- |
| import        |          | LuxFormModule    |
| selector      | 11.11.0  | lux-file-upload  |

### @Input

| Name                 | Typ                        | Version | Beschreibung                                                                                                                                                                                                                                                                 | Standard-Wert                                                        |
| -------------------- | -------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| luxLabel             | string                     | 11.11.0 | Enthält das Label vor dem Link (siehe luxLabelLink).                                                                                                                                                                                                                         | I18N: luxc.file.upload.label:_Zum Hochladen Datei hier ablegen oder_ |
| luxLabelLink         | string                     | 11.11.0 | Enthält das Label für den Link.                                                                                                                                                                                                                                              | I18N: luxc.file.upload.la1bel.link:_Datei durchsuchen_               |
| luxLabelLinkShort    | string                     | 11.11.0 | Enthält das Label für den Link in der mobilen Ansicht.                                                                                                                                                                                                                       | I18N: luxc.file.upload.label.link.short:Datei hochladen              |
| luxHint              | string                     | 11.11.0 | Enthält den Hinweistext unterhalb der FormComponent.                                                                                                                                                                                                                         | undefined                                                            |
| luxUploadIcon        | string                     | 11.11.0 | Enthält den Namen für das Upload-Icon.                                                                                                                                                                                                                                       | 'fas fa-cloud-upload-alt'                                            |
| luxDeleteIcon        | string                     | 11.11.0 | Enthält den Namen für das Delete-Icon.                                                                                                                                                                                                                                       | 'fas fa-trash'                                                       |
| luxMultiple          | boolean                    | 11.11.0 | Bestimmt, ob mehrere Dateien für diese Component geladen werden können.                                                                                                                                                                                                      | true                                                                 |
| luxMaxSizeMB         | number                     | 11.11.0 | Definiert die maximale Dateigröße, die jede Datei haben darf.                                                                                                                                                                                                                | 10 (MB)                                                              |
| luxCapture           | string                     | 11.11.0 | Bestimmt für Mobilgeräte, ob die Front bzw. Rückkamera verwendet werden. Mögliche Werte: ''/undefined; user (Frontkamera), environment (Rückkamera)                                                                                                                          | 'environment'                                                        |
| luxSelectedFiles     | LuxFileObject[]            | 11.11.0 | Property, die die aktuell bekannten LuxFileObjects beinhaltet. Durch den Event-Emitter "luxSelectedFilesChange" ist ein Two-Way-Binding möglich.                                                                                                                             | undefined                                                            |
| luxAccept            | string                     | 11.11.0 | Über diese Property ist es möglich nur bestimmte Dateitypen zu erlauben (z.B. '.pdf' oder 'image/*').                                                                                                                                                                        | ''                                                                   |
| luxContentsAsBlob    | boolean                    | 11.11.0 | Schaltet die Dateibehandlung so um, dass sie anstelle von Base64-Strings mit Blobs für die Dateien umgeht.  Anmerkung: Bei Base64 den Präfix nicht vergessen: data:[\<MIME-Typ\>][;charset=\<Zeichensatz\>][;base64],\<Daten\> Z.B. data:image/png;base64,iVBORw0KGgoAAAA... | false                                                                |
| luxRequired          | boolean                    | 11.11.0 | Bestimmt ob die Component ein Pflichtfeld ist oder nicht.                                                                                                                                                                                                                    | false                                                                |
| luxControlBinding    | string                     | 11.11.0 | Das Controlbinding (z.B. Vorname) verbindet das Formularelement mit einem Wert aus dem Modell. (!) Diese Eigenschaft kann nur verwendet werden, wenn das Element innerhalb eines Formulars verwendet wird.                                                                   | undefined                                                            |
| luxErrorMessage      | string                     | 11.11.0 | Fehlertext, wenn das Formularelement nicht valide ist. Der Fehlertext ersetzt den Hinweistext, wenn es einen gibt. Ersetzt den luxErrorCallback, wenn gesetzt.                                                                                                               | undefined                                                            |
| luxDisabled          | boolean                    | 11.11.0 | Bestimmt ob die Component deaktiviert ist oder nicht. Durch den Event-Emitter "luxDisabledChange" ist ein Two-Way-Binding möglich.                                                                                                                                           | false                                                                |
| luxReadonly          | boolean                    | 11.11.0 | Bestimmt ob sich das Feld im reinen Lese-Zustand befindet (ähnlich wie disabled, aber ohne die Auswirkungen auf Forms und andere visuelle Darstellung).                                                                                                                      | false                                                                |
| luxErrorCallback     | Function                   | 11.11.0 | Callback-Funktion die aufgerufen wird nachdem die Validierung der Component stattgefunden hat. Hier kann dann entsprechend aus dem übergebenen Errors-Objekt ein Fehler ausgelesen und die passende Fehlermeldung zurückgegeben werden.                                      | undefined                                                            |
| luxControlValidators | ValidatorFn, ValidatorFn[] | 11.11.0 | Validator-Funktion oder ein Array von Validator-Funktionen, die für diese Component hereingereicht werden können. Diese werden nur für nicht-ReactiveForms-Components angewendet und sollen so eine Validierung für "normale" Komponenten ermöglichen.                       | undefined                                                            |
| luxTagId             | string                     | 11.11.0 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests.                                                                                                                                                                                                    | undefined                                                            |

### @Output

| Name                   | Typ                  | Version | Beschreibung                                                                                                                   |
| ---------------------- | -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| luxSelectedFilesChange | EventEmitter \<any\> | 11.11.0 | Output-Event das bei Änderungen am luxSelectedFiles-Feld ausgestoßen wird. Ermöglicht das Two-Way-Binding an luxSelectedFiles. |

## Classes / Interfaces

### ILuxFileObject

Dieses Interface stellt eine Datei dar und wird von den LuxFileComponents entgegen genommen und weiter gereicht.
Sie enthält den Namen der Datei sowie den Base64-Stringwert bzw. den Blob-Content sowie eine Callback-Funktion, welche diesen wiedergibt.

| Name             | Typ                                                          | Version  | Beschreibung                                                                                                                                                       | Optional |
| ---------------- | ------------------------------------------------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| name             | string                                                       | 11.11.0  | Enthält den Namen der Datei.                                                                                                                                       | Nein     |
| type             | string                                                       | 11.11.0  | Enthält den Dateityp.                                                                                                                                              | Nein     |
| size             | number                                                       | 11.11.0  | Enthält den Dateityp.                                                                                                                                              | ja       |
| content          | string oder Blob                                             | 11.11.0  | Enthält den Base64-Inhalt bzw. den Blob-Wert der Datei.                                                                                                            | Ja       |
| contentCallback  | () => any, () => Observable\<any\> oder () => Promise\<any\> | 11.11.0  | Enthält eine Funktion, welche den Base64-Inhalt/Blob-Wert der Datei zurück liefert. Bei großen Dateien nützlich, um nicht direkt alle Inhalte auf einmal zu laden. | Ja       |

### ILuxFileError

Dieses Interface wird von den Objekten genutzt, welche bei Fehlern während der Ausführung der Component (z.B. dem Upload oder der Dateiauswahl) entstehen.

| Name      | Typ               | Version | Beschreibung                                                                                   | Optional |
| --------- | ----------------- | ------- | ---------------------------------------------------------------------------------------------- | -------- |
| cause     | LuxFileErrorCause | 11.11.0 | Enum-Wert mit der Ursache des Fehlers.                                                         | Nein     |
| exception | string, any       | 11.11.0 | Enthält den eigentlichen Fehler, dies kann ein Fehlerobjekt oder aber auch Fehler-Nachrichten. | Nein     |
| file      | File              | 11.11.0 | Enthält die Datei, bei der der Fehler aufgetreten ist.                                         | Ja       |

### LuxFileErrorCause

Enum mit möglichen Fehlerquellen.

| Name              | Version | Beschreibung |
| ----------------- | ------- | ---------------------------------------------------------------------------------------- |
| MaxSizeError      | 11.11.0 | Fehler, der bei überschrittener Dateigröße auftritt.                                     |
| ReadingFileError  | 11.11.0 | Fehler, der beim Auslesen des Base64-Inhalts einer Datei auftritt.                       |
| UploadFileError   | 11.11.0 | Fehler, der beim Hochladen einer/mehrerer Dateien auftritt.                              |
| FileNotAccepted   | 11.11.0 | Fehler, wenn die Datei nicht den korrekten Dateityp hat (eingeschränkt durch luxAccept). |
| MultipleForbidden | 11.11.0 | Fehler, der beim übergeben von mehreren Dateien auftritt, obwohl nur eine erlaubt ist.   |

## Beispiele

### 1. Simple

[[/lux-form/lux-file-list/assets/example1.png]]

Ts

```typescript
export class FileUploadExampleComponent {

  selectedFiles = [];

  constructor() {}
}
```

Html

```html
<lux-file-upload [(luxSelectedFiles)]="selectedFiles"></lux-file-upload>
```

### 2. Mit Formular

[[/lux-form/lux-file-list/assets/example2.png]]

Ts

```typescript
export class FileUploadExampleComponent implements OnInit {
  form: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit() {
    this.form = this.fb.group({
      files: [[], Validators.required]
    });
  }
}
```

Html

```html
<div [formGroup]="form">
  <lux-file-upload luxControlBinding="files"></lux-file-upload>
</div>
```

### 3. Mit Dateieinschränkungen

[[/lux-form/lux-file-list/assets/example3.gif]]

Ts

```typescript
export class FileUploadExampleComponent implements OnInit {

  acceptedTypes = '.pdf,.png';
  hint = 'Es werden nur folgende Dateitypen unterstützt: ' + LuxUtil.getAcceptTypesAsMessagePart(this.acceptedTypes);

  form: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit() {
    this.form = this.fb.group({
      files: [[], Validators.required]
    });
  }
}
```

Html

```html
<div [formGroup]="form">
  <lux-file-upload luxControlBinding="files" [luxAccept]="acceptedTypes" [luxContentsAsBlob]="true" [luxHint]="hint"></lux-file-upload>
</div>

```
