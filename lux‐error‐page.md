[[/lux-error/lux-error-page/assets/lux-error-page.png]]

- [Overview / API](#overview--api)
- [Components](#components)
- [Services](#services)
- [Classes / Interfaces](#classes--interfaces)
- [Beispiele](#beispiele)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxErrorModule   |
| selector      | 1.5.0   | lux-error-page   |

## Services
### LuxErrorService
Der LuxErrorService steuert den Aufruf und die Konfiguration der LuxErrorPage. Diese wird nicht im klassischen Sinne in einem Template eingebaut.

Vorgehen um die Lux-Error-Page aufzurufen:
- LuxErrorService in Providers eintragen
- (Optional) über den LuxErrorService die Konfiguration (siehe ILuxErrorPageConfig) anpassen
- Die Fehlerseite über die Funktion navigateToErrorPage des LuxErrorService aufrufen

### LuxErrorStoreService
Dieser Service speichert die aktuellen und letzten übergebenen Fehlermeldungen des LuxErrorService sowie die aktuelle und die Standard-Konfiguration für die LuxErrorPageComponent.

Der LuxErrorService und die LuxErrorPageComponent nutzen diesen Service um Informationen auszutauschen.

## Classes / Interfaces
### ILuxError
Objekte, die das Interface ILuxError implementieren werden von der LuxErrorPageComponent benutzt, um die Fehlermeldungen darzustellen.

| Name | Typ | Beschreibung | Optional | 
| ---- | --- | ------------ | -------- |
| errorId | string | Die ID dieser Fehlermeldung (wird über dem Panel mit der errorMessage dargestellt). | Nein |
| errorMessage | string | Die Fehlermeldung, die in der Component dargestellt werden soll. | Nein |

### ILuxErrorPageConfig
| Name | Typ | Beschreibung | Optional | 
| ---- | --- | ------------ | -------- |
| iconName | string | Bestimmt das Icon, welches über der Fehlermeldung dargestellt werden soll. | Ja |
| iconSize | '1x', '2x', '3x', '4x', '5x' | Bestimmt wie groß das Icon dargestellt werden soll. | Ja |
| errorText | string | Bestimmt den Text, der oberhalb der eigentlichen Fehlermeldungen angezeigt wird und kennzeichnen soll, dass ein Fehler aufgetreten ist. | Ja |
| homeRedirectText | string | Enthält den Text, der für den Redirect-Link zurück zur Home-Page benutzt wird. | Ja |
| homeRedirectUrl | string | Definiert die URL, die vom Redirect-Link benutzt werden soll. | Ja |
| errorPageUrl | string | Bestimmt die URL für die LuxErrorPageComponent. | Ja |
| skipLocationChange (ab LUX-Components v1.7.14) | boolean | Bestimmt, ob beim Aufruf der Fehlerseite eine Änderung in der aktuellen URL der Webapplikation durchgeführt werden soll. Wenn false, bleibt die aktuelle URL bestehen obwohl die Fehlerseite angezeigt wird. | Ja |

## Beispiele

### 1. Errorpage aufrufen
[[/lux-error/lux-error-page/assets/example1.png]]

Ts
```
@NgModule({
    declarations: [
        ...
    ],
    imports: [
        ...
    ],
    providers: [
        LuxErrorService,
        ...
    ]
})
export class BeispielModule {
}
```

Ts
```
constructor(private errorService: LuxErrorService) {
    // Das ist optional, es wird ansonst eine Standard-Konfiguration gewählt. Die einzelnen Felder sind ebenfalls alle optional.
    this.errorService.setConfig({
        iconName: 'fas fa-times',
        iconSize: '3x',
        errorText: 'Uups... da ist etwas schief gelaufen. Wir kennen die Fehlerdetails bereits und kümmern uns darum.',
        homeRedirectText: 'Zurück zur Startseite',
        homeRedirectUrl: '/home'
    });
}
 
 
// Eine Fehlerquelle kann nun die Funktion aufrufen und so die LuxErrorPageComponent aufrufen
onError() {
    this.errorService.navigateToErrorPage({errorId: '12345', errorMessage: 'Fehler XY'});
}
```
