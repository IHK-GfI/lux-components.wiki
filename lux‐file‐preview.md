[[/lux-file-preview/lux-file-preview/assets/lux-file-preview.png]]
[[/lux-file-preview/lux-file-preview/assets/lux-file-preview2.png]]

- [Overview / API](#overview--api)
- [Classes / Services](#classes--services)
- [Beispiele](#beispiele)

## Overview / API
Wichtig! Bevor die LuxFilePreview verwendet werden kann, muss das JAST-Projekt einmalig angepasst werden.  

| Datei | Änderungen | 
| ----- | ---------- |
| Alle application*.yml-Dateien wie z.B.  application.yml, application-dev.yml und application-frei.yml | Anpassung der Content Security Policy (siehe csp:) die "default-src" muss um die Url "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.2.228/pdf.worker.min.js" ergänzt werden. die "font-src" muss um "'self' data:" ergänzt werden. Bitte die einfachen Anführungszeichen beachten. die "worker-src" muss um "'self' blob:" ergänzt werden.  die "img-src" muss um "blob:" ergänzt werden. die  connect-src" muss um "blob:" ergänzt werden.  |
| angular.json | In dem Abschnitt "assets" muss die folgende Zeile ergänzt werden.  { "glob": "**/*", "input": "./node_modules/pdfjs-dist/cmaps/", "output": "./assets/cmaps" } |
| package.json | In dem Abschnitt "dependencies" muss der "ng2-pdf-viewer": "6.0.2" ergänzt werden.  "npm install" nicht vergessen! |
| app.module.ts | In dem Abschnitt "imports" muss das LuxFilePreviewModule ergänzt werden.  In dem Abschnitt "entryComponents" muss die LuxFilePreviewComponent ergänzt werden.  |

### Allgemein
| Name          | Version | Beschreibung         |
| ------------- | ------- | -------------------- |
| import        |         | LuxFilePreviewModule |
| selector      | 1.8.3   | lux-file-preview     |

## Classes / Services
### LuxFilePreviewService
| Name | Typ | Version | Beschreibung | 
| ---- | --- | ------- | ------------ |
| open(config: LuxFilePreviewConfig) | LuxFilePreviewRef | 1.8.3   | Öffnet die Dateivorschau. |

### LuxFilePreviewRef
| Name | Typ | Version | Beschreibung | 
| ---- | --- | ------- | ------------ |
| close() | void | 1.8.3 | Schließt die Dateivorschau. |

### LuxFilePreviewConfig
| Name | Typ | Version | 
| ---- | ------- | --- |
| previewData | LuxFilePreviewData | 1.8.3 |

### LuxFilePreviewData
| Name | Typ | Version |
| ---- | --- | ------- |
| fileComponent | LuxFormFileBase | 1.8.3 |
| fileObject | ILuxFileObject | 1.8.3 |

## Beispiele
Wichtig! Bitte alle Hinweise auf dem Tab "Overview / API" beachten!!!
### 1. Mit Formular
[[/lux-file-preview/lux-file-preview/assets/example1_1.png]]
[[/lux-file-preview/lux-file-preview/assets/example1_2.png]]

Ts
```
@ViewChild('fileListComponent', { static: false }) fileCompoennt: LuxFileListComponent;
 
viewActionConfig: ILuxFileActionConfig = {
  disabled: false,
  hidden  : false,
  iconName: 'fas fa-eye',
  label   : 'Ansehen',
  onClick : (fileObject: ILuxFileObject) => {
    this.filePreviewService.open({
      previewData: {
        fileComponent: this.fileCompoennt,
        fileObject   : fileObject
      }
    });
  }
};
 
form: FormGroup;
 
constructor(private filePreviewService: LuxFilePreviewService, private fb: FormBuilder) {
}
 
ngOnInit() {
  this.form = this.fb.group({
    file: []
  });
}
```

Html
```
<form [formGroup]="form">
  <lux-file-list luxLabel="Bescheinigung" luxControlBinding="file" [luxViewActionConfig]="viewActionConfig" #fileListComponent></lux-file-list>
</form>
```
