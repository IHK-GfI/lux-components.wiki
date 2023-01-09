[[/lux-form/lux-file-list/assets/lux-file-list.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Classes / Interfaces](#classes--interfaces)
  - [ILuxFileObject](#iluxfileobject)
  - [ILuxFileError](#iluxfileerror)
  - [LuxFileErrorCause](#luxfileerrorcause)
  - [ILuxFileActionConfig](#iluxfileactionconfig)
- [Beispiele](#beispiele)
  - [1. Simple](#1-simple)
  - [2. Mit Formular](#2-mit-formular)
  - [3. Mit Upload-URL](#3-mit-upload-url)
  - [4. Mit Base64-Callback](#4-mit-base64-callback)
  - [5. Mit Download](#5-mit-download)
  - [6. Mit Dateieinschränkungen](#6-mit-dateieinschränkungen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxFormModule    |
| selector      | 1.7.14  | lux-file-list    |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxShowPreview | boolean | 1.7.14 | Dieses Flag steuert, ob für Image-Dateien ein kleines Preview-Bild anstelle eines normalen Icons angezeigt werden soll (Voraussetzung: base64-Inhalt der Datei ist geladen). | true |
| luxMultiple | boolean | 1.7.14 | Bestimmt, ob mehrere Dateien für diese Component geladen werden können. | true |
| ~~luxBackgroundIconName~~ | ~~string~~ | ~~1.7.14~~ | ~~Definiert das Icon in der Mitte der Component. Es wird nur angezeigt, wenn keine Dateien geladen wurden.~~ <br/><br/>Es wird das Icon aus der Uploadkonfiguration (siehe luxUploadActionConfig) verwendet. | ~~'fas fa-cloud-upload-alt'~~ |
| luxTagId | string | 1.7.14 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxMaxSizeMB | number | 1.7.14 | Definiert die maximale Dateigröße, die jede Datei haben darf. | 10 (MB) |
| luxCapture | string | 1.7.14 | Bestimmt für Mobilgeräte, ob die Front bzw. Rückkamera verwendet werden. Mögliche Werte: ''/undefined; user (Frontkamera), environment (Rückkamera) | '' |
| luxUploadUrl | string | 1.7.14 | Enthält die URL mit der Schnittstelle, die angesprochen werden soll um die Dateien hochzuladen. Wenn diese Property leer ist, wird kein automatischer Upload durchgeführt. | '' |
| luxUploadActionConfig | ILuxFileActionConfig | 1.7.14 | Enthält die Konfiguration für alle Upload-Buttons der Component. Ab 1.7.17 gibt es für die die erweiterte Konfiguration ILuxFileListActionConfig. | js ILuxFileActionConfig {   disabled: false,   hidden: false,   iconName: 'fas fa-cloud-upload-alt', label: 'Hochladen' } ILuxFileListActionConfig {   disabled: false, disabledHeader: false, hidden: false, hiddenHeader: false, iconName: 'fas fa-cloud-upload-alt', iconNameHeader: 'fas fa-cloud-upload-alt', label: 'Hochladen', labelHeader: 'Neue Dateien hochladen', prio: 40 } |
| luxDeleteActionConfig | ILuxFileActionConfig | 1.7.14 | Enthält die Konfiguration für alle Delete-Buttons der Component. Ab 1.7.17 gibt es für die die erweiterte Konfiguration ILuxFileListActionConfig. | js {   disabled: false,   hidden: false,   iconName: 'fas fa-trash', label: 'Löschen' } ILuxFileListActionConfig {   disabled: false, disabledHeader: false, hidden: false, hiddenHeader: false, iconName: 'fas fa-trash', iconNameHeader: 'fas fa-trash', label: 'Löschen', labelHeader: 'Alle Dateien entfernen', prio: 30 } |
| luxViewActionConfig | ILuxFileActionConfig | 1.7.14 | Enthält die Konfiguration für alle View-Buttons der Component. Die View-Buttons rufen die "base64Callback"-Methode des jeweiligen luxFileObjects auf, um den base64-Wert nachzuladen (wenn er nicht bereits vorhanden ist). Dadurch ist es möglich, Dateien dynamisch nachzuladen, wenn erforderlich.  Ab 1.8.3  gibt es auch eine Dateivorschau [lux-file-preview](lux‐file‐preview-(v13)). | js {   disabled: false,   hidden: true,   iconName: 'fas fa-eye', label: 'Ansehen', prio: 10 } |
| luxDownloadActionConfig | ILuxFileActionConfig | 1.7.14 | Enthält die Konfiguration für alle Download-Buttons der Component. | js {   disabled: false,   hidden: true,   iconName: 'fas fa-download', label: 'Download', prio: 20 } |
| luxCustomActionConfigs | ILuxFileActionConfig[] | 11.1.0 | Enthält die Konfiguration für alle Custom-Buttons der Component. | [] |
| luxSelectedFiles | LuxFileObject, LuxFileObject[] | 1.7.14 | Property, die die aktuell bekannten LuxFileObjects beinhaltet. Wenn nur ein einziges LuxFileObject gesetzt ist, ist dieses alleinstehend. Andernfalls ist es ein Array von LuxFileObjects. Durch den Event-Emitter "luxSelectedFilesChange" ist ein Two-Way-Binding möglich. | undefined |
| luxAccept | string | 1.7.14 | Über diese Property ist es möglich nur bestimmte Dateitypen zu erlauben (z.B. '.pdf' oder 'image/*'). | '' |
| luxContentsAsBlob | boolean | 1.7.14 | Schaltet die Dateibehandlung so um, dass sie anstelle von Base64-Strings mit Blobs für die Dateien umgeht.  Anmerkung: Bei Base64 den Präfix nicht vergessen:  data:[<MIME-Typ>][;charset=<Zeichensatz>][;base64],<Daten> Z.B. data:image/png;base64,iVBORw0KGgoAAAA... | false |
| luxUploadReportProgress | boolean | 1.7.14 | Schaltet die Progressbar um, so dass beim Upload von Dateien vom Backend Feedback zurückgegeben werden kann, um so dem User den Fortschritt mitteilen zu können. Die Component liest dafür die Werte "loaded" und "total" aus dem HttpEvent der Post-Abfrage aus, um den Progress zu bestimmen. Wenn false, wird stattdessen eine Progressbar im "indetermined"-Zustand angezeigt. | false |
| luxDnDActive | boolean | 1.7.14 | Bestimmt ob Dateien via Drag-and-Drop (DnD) auf diese Component übertragen werden können. | true |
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
| luxHeading | number (1..6) | 10.6.0 | Bestimmt, welches Überschriften-Tag (h1...h6) für den luxTitle verwendet wird. <br><br> Die Darstellung einer LUX-Card ist fest definiert und sollte überall gleich aussehen. Das man die Überschriften (h1,...h6) ändern kann, zielt nicht auf die Darstellung ab, sondern auf die Struktur der App (Stichwort: Barrierefreiheit). Eine HTML-Seite muss in ihren Überschriften vollständig korrekt strukturiert sein und dafür kann es nötig werden, dass die LUX-Cards ein anderes Überschriftenlevel benötigen, da sonst z.B. Screenreader ein Problem bekommen. | 2 |
| luxSelectedFilesAlwaysUseArray | boolean | 11.2.0 | Bestimmt, ob immer ein Array für die selektieren Dateien (auch wenn nur eine Datei ausgewählt ist) verwendet wird. Im Default wird bei einer ausgewählten Datei ausschließlich die Datei und kein Array verwendet. <br><br> Ab Version 12.0.0 gibt es diese Property nicht mehr und die LUX-File-List liefert immer ein Array zurück. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxSelectedFilesChange | EventEmitter <any> | 1.7.14 | Output-Event das bei Änderungen am luxSelectedFiles-Feld ausgestoßen wird. Ermöglicht das Two-Way-Binding an luxSelectedFiles. Siehe auch luxSelectedFilesAlwaysUseArray. |  |
| luxFocusIn | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokussieren des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxFocusOut | EventEmitter <FocusEvent> | 1.5.16 | Event welches beim Fokusverlust des Elements ausgelöst wird und ein Objekt vom Typ FocusEvent weitergibt. |  |
| luxDisabledChange | EventEmitter <boolean> | 1.7.21 | Event welches beim Disablen des Elements ausgelöst wird. |  |

## Classes / Interfaces
### ILuxFileObject
Dieses Interface stellt eine Datei dar und wird von den LuxFileComponents entgegen genommen und weiter gereicht. 
Sie enthält den Namen der Datei sowie den Base64-Stringwert bzw. den Blob-Content sowie eine Callback-Funktion, welche diesen wiedergibt.

| Name | Typ | Beschreibung | Optional | 
| ---- | --- | ------------ | -------- |
| name | string | Enthält den Namen der Datei. | Nein |
| type | string | Enthält den Dateityp. | Nein |
| content | string | Blob | Enthält den Base64-Inhalt bzw. den Blob-Wert der Datei. | Ja |
| contentCallback | () => any |  () => Observable<any> |  () => Promise<any> | Enthält eine Funktion, welche den Base64-Inhalt/Blob-Wert der Datei wiedergibt. Diese Funktion wird von der View-Action (Standardmäßig der Button mit dem "eye"-Icon aufgerufen, um den Base64 Inhalt nachzuladen. Bei großen Dateien nützlich, um nicht direkt alle Inhalte auf einmal zu laden. | Ja |

### ILuxFileError
Dieses Interface wird von den Objekten genutzt, welche bei Fehlern während der Ausführung der Component (z.B. dem Upload oder der Dateiauswahl) entstehen.

| Name | Typ | Beschreibung | Optional | 
| ---- | --- | ------------ | -------- |
| cause | LuxFileErrorCause | Enum-Wert mit der Ursache des Fehlers. | Nein |
| exception | string | any | Enthält den eigentlichen Fehler, dies kann ein Fehlerobjekt oder aber auch Fehler-Nachrichten. | Nein |
| file | File | Enthält die Datei, bei der der Fehler aufgetreten ist. | Ja |

### LuxFileErrorCause
Enum mit möglichen Fehlerquellen.

| Name | Beschreibung | 
| ---- | ------------ |
| MaxSizeError | Fehler, der bei überschrittener Dateigröße auftritt. |
| ReadingFileError | Fehler, der beim Auslesen des Base64-Inhalts einer Datei auftritt. |
| UploadFileError | Fehler, der beim Hochladen einer/mehrerer Dateien auftritt. |
| FileNotAccepted | Fehler, wenn die Datei nicht den korrekten Dateityp hat (eingeschränkt durch luxAccept). |
| MultipleForbidden | Fehler, der beim übergeben von mehreren Dateien auftritt, obwohl nur eine erlaubt ist. |

### ILuxFileActionConfig
Dieses Interface enthält die möglichen Einstellungen für die Action-Buttons der LuxFileComponents.

| Name | Typ | Beschreibung | Optional | 
| ---- | --- | ------------ | -------- |
| hidden | boolean | Bestimmt, ob diese Aktion für die aktuelle LuxFileComponent angezeigt werden soll oder nicht. | Nein |
| disabled | boolean | Bestimmt, ob diese Aktion für die aktuelle LuxFileComponent deaktiviert ist oder nicht. | Nein |
| iconName | string | Definiert das Icon für diese Aktion. | Nein |
| onClick | ($event) => any oder void | Optionaler Callback, welcher bei der Durchführung der Aktion aufgerufen wird. | Ja |
| prio | number | Über die Priorität kann die Anzeigereihenfolge beeinflusst werden. | 0 |

## Beispiele

### 1. Simple
[[/lux-form/lux-file-list/assets/example1_1.png]]
[[/lux-form/lux-file-list/assets/example1_2.png]]

Ts
```
selected: ILuxFileObject;
 
constructor(private http: HttpClient) {
  this.loadFileFromAssets();
}
 
/**
 * Für das Beispiel laden wir eine Datei aus dem Assets-Ordner.
 * Voraussetzung: assets-Ordner enthält den Unterordner "png" und die Datei "example.png".
 */
loadFileFromAssets() {
  this.http.get('assets/png/example.png', {responseType: 'blob'})
    .subscribe((response: Blob) => {
      const file = <any>response;
      file.name = 'example.png';
      file.lastModifiedDate = new Date();
      const reader = new FileReader();
      reader.onload = (fileData: any) => {
        this.selected = {name: 'example.png', type: 'image/png', content: fileData.target.result};
      };
      reader.readAsDataURL(file);
    });
}
 
onSelectedFilesChange($event: ILuxFileObject) {
  console.log($event);
  this.selected = $event;
}
```

Html
```
<lux-file-list luxLabel="Ihre Dateien"
                luxHint="Klicken Sie auf den 'Upload'-Button oder ziehen Sie die Datei mit Drag-and-Drop auf die Fläche."
                [luxSelectedFiles]="selected"
                (luxSelectedFilesChange)="onSelectedFilesChange($event)">
</lux-file-list>
```

### 2. Mit Formular
[[/lux-form/lux-file-list/assets/example2.png]]

Ts
```
form;
   
constructor(private fb: FormBuilder,
            private http: HttpClient) {
    this.form = this.fb.group({
        file: []
    });
 
    this.loadFileFromAssets();
}
 
/**
* Für das Beispiel laden wir eine Datei aus dem Assets-Ordner.
* Voraussetzung: assets-Ordner enthält den Unterordner "png" und die Datei "example.png".
*/
loadFileFromAssets() {
  this.http.get('assets/png/example.png', {responseType: 'blob'})
    .subscribe((response: Blob) => {
      const file = <any>response;
      file.name = 'example.png';
      file.lastModifiedDate = new Date();
      const reader = new FileReader();
      reader.onload = (fileData: any) => {
        this.form.get('file').setValue({name: 'example.png', type: 'image/png', content: fileData.target.result});
      };
      reader.readAsDataURL(file);
    });
}
```

Html
```
<div [formGroup]="form">
    <lux-file-list luxLabel="Ihre Dateien"
                luxHint="Klicken Sie auf den 'Upload'-Button oder ziehen Sie die Datei mit Drag-and-Drop auf die Fläche."
                luxControlBinding="file">
    </lux-file-list>
</div>
```

### 3. Mit Upload-URL
[[/lux-form/lux-file-list/assets/example3.gif]]

Html
```
<lux-file-list luxLabel="Ihre Dateien"
                luxHint="Klicken Sie auf den 'Upload'-Button oder ziehen Sie die Datei mit Drag-and-Drop auf die Fläche."
                luxUploadUrl="https://fachbackend/fb/upload-data/">
</lux-file-list>
```

### 4. Mit Base64-Callback
[[/lux-form/lux-file-list/assets/example4.gif]]

Ts
```
selected;
 
 // Die Konfiguration für die Action, die den base64Callback aufruft
 viewActionConfig: ILuxFileActionConfig = {
   disabled: false,
   hidden: false,
   iconName: 'fas fa-eye',
   label: 'Anzeigen'
 };
 
 constructor(private http: HttpClient) {
 
   // Wir erzeugen ein LuxFileObject ohne Inhalt, dieser wird erst beim Aufruf der View-Action über den Callback gesetzt
   this.selected = {name: 'example.png', type: 'image/png', content: '', contentCallback: () => {
     // Dieser Block wird erst bei der View-Action aufgerufen und läd nachträglich den echten Inhalt der Datei
     return new Observable((observer: Observer<string>) => {
       this.http.get('assets/png/example.png', {responseType: 'blob'}).pipe(
         map((response: Blob) => {
           const file = <any>response;
           file.name = 'example.png';
           file.lastModifiedDate = new Date();
 
           return this.readFile(file)
             .then((base64: string) => {
               observer.next(base64);
               observer.complete;
             })
             .catch((error) => observer.error(error));
         })).subscribe();
     });
   }};
 }
 
 /**
  * Helper-Function zum Auslesen des Base64-Inhalts der Beispiel-Datei.
  */
 readFile(file: File) {
   return new Promise((resolve, reject) => {
     const reader = new window['FileReader']();
 
     reader.onload = (fileData) => resolve(fileData.target.result);
     reader.onerror = (error) => reject(error);
     reader.readAsDataURL(file);
   });
 }
```

Html
```
<lux-file-list luxLabel="Ihre Dateien"
                luxHint="Klicken Sie auf den 'Upload'-Button oder ziehen Sie die Datei mit Drag-and-Drop auf die Fläche."
                [luxViewActionConfig]="viewActionConfig"
                [luxSelectedFiles]="selected" #exampleFileList>
</lux-file-list>
<!-- Nachweis, dass der Inhalt vorhanden ist -->
{{ exampleFileList.luxSelectedFiles?.content ? 'Not Empty' : 'Empty' }}
```

### 5. Mit Download
[[/lux-form/lux-file-list/assets/example5.gif]]

Ts
```
selected;
 
downloadActionConfig: ILuxFileActionConfig = {
  disabled: false,
  hidden: false,
  iconName: 'fas fa-download',
  label: 'Download'
};
 
constructor(private http: HttpClient) {
  this.loadFileFromAssets();
}
 
/**
 * Für das Beispiel laden wir eine Datei aus dem Assets-Ordner.
 * Voraussetzung: assets-Ordner enthält den Unterordner "png" und die Datei "example.png".
 */
loadFileFromAssets() {
  this.http.get('assets/png/example.png', {responseType: 'blob'})
    .subscribe((response: Blob) => {
      const file = <any>response;
      file.name = 'example.png';
      file.lastModifiedDate = new Date();
      const reader = new FileReader();
      reader.onload = (fileData: any) => {
        this.selected = {name: 'example.png', type: 'image/png', content: fileData.target.result};
      };
      reader.readAsDataURL(file);
    });
}
```

Html
```
<lux-file-list luxLabel="Bitte Laden Sie eine Datei hoch"
                luxHint="Klicken Sie auf den 'Upload'-Button oder ziehen Sie die Datei mit Drag-and-Drop auf die Fläche."
                [luxDownloadActionConfig]="downloadActionConfig"
                [luxSelectedFiles]="selected">
</lux-file-list>
```

### 6. Mit Dateieinschränkungen 
[[/lux-form/lux-file-list/assets/example6_1.gif]]
[[/lux-form/lux-file-list/assets/example6_2.gif]]

Html
```
<lux-file-list luxLabel="Bitte Laden Sie eine Datei hoch"
                luxHint="Klicken Sie auf den 'Upload'-Button oder ziehen Sie die Datei mit Drag-and-Drop auf die Fläche."
                luxAccept=".pdf, .xlsx" [luxMaxSizeMB]="5" luxCapture="user">
</lux-file-list>
```
