[[/lux-layout/lux-app-footer/assets/lux-app-footer.png]]

- [Overview / API](#overview--api)
- [Services](#services)
- [Classes / Interfaces](#classes--interfaces)
- [Beispiele](#beispiele)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLayoutModule  |
| selector      | 1.2.1   | lux-app-footer   |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxVersion | string | 1.4.7 | Ein App-Version (z.B. 1.0.0). Die Version wird allerdings nur in Bildschirmbreiten >= 1920px dargestellt. | undefined |

### @ViewChild
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| buttonMenu | LuxMenuComponent | 1.8.7 | Das Buttonmenü im Footer. | LuxMenuComponent |

## Services

### LuxAppFooterButtonService
Dieser Service bietet die Möglichkeit in dem LuxAppFooterComponent rechtsbündig eine Reihe von LuxButtonComponents darzustellen.
Der Service nimmt einzelne Objekte bzw. Arrays von LuxAppFooterButtonInfo entgegen.

!!! In der Methode ngOnDestroy muss zwingend die Subscription gelöst und ggf. die Buttons zurückgesetzt werden.
```
ngOnDestroy() {
  this.buttonService.buttonInfos = [];
  this.buttonSubscription.unsubscribe();
}
```

| Funktion | Beschreibung | 
| -------- | ------------ |
| pushButtonInfos(...value: LuxAppFooterButtonInfo[]) | Ermöglicht es, dem aktuellen Array von Buttons für den Footer neue Einträge hinzuzufügen. Hier kann ein Array, aber auch ein einzelnes Objekt übergeben werden. |
| removeButtonInfoAtIndex(i: number) | Entfernt einen Button an der Position i aus dem aktuellen Array von Buttons. |
| removeButtonInfoByCmd(cmd: string) | Entfernt einen Button anhand des ihm zugewiesenen cmd-Strings aus dem Array von Buttons. |
| clearButtonInfos() | Entfernt alle Buttons aus dem Footer. |
| sendButtonCommand(cmd: string) | Triggert die Information, dass ein bestimmter Button mit dem übergebenen cmd-String angeklickt wurde. |
| getButtonInfoByCmd(cmd: string) | Gibt ein LuxAppFooterButtonInfo-Objekt aus dem Array buttonInfos anhand eines übergebenen CMD-Strings zurück. Wenn kein Objekt gefunden werden konnte, wird undefined wiedergegeben. |

### LuxAppFooterLinkService
Dieser Service bietet die Möglichkeit in dem LuxAppFooterComponent linksbündig eine Reihe von LuxLinkComponents 
darzustellen. Der Service nimmt einzelne Objekte bzw. Arrays von LuxAppFooterLinkInfo entgegen.

| Funktion | Beschreibung | 
| -------- | ------------ |
| pushLinkInfos(...value: LuxAppFooterLinkInfo[]) | Ermöglicht es, dem aktuellen Array von Links für den Footer neue Einträge hinzuzufügen. Hier kann ein Array, aber auch ein einzelnes Objekt übergeben werden. |
| removeLinkInfoAtIndex(i: number) | Entfernt einen Link an der Position i aus dem aktuellen Array von Links. |
| clearLinkInfos() | Entfernt alle Links aus dem Footer. |

## Classes / Interfaces

### LuxAppFooterButtonInfo
Die Buttons können über den LuxAppFooterButtonService hinzugefügt und behandelt werden. Ein Beispiel ist in dem Blueprint zu sehen. Der Button-Service nimmt Objekte der Klasse LuxAppFooterButtonInfo (implementiert das Interface ILuxAppFooterButtonInfo) entgegen und generiert daraus das unten angezeigt Menü.

Die Klasse bietet über die statische Methode generateInfo(data: ILuxAppFooterButtonInfo) eine Factory-Methode für die Erstellung von Info-Objekten an.

| Name | Typ | Beschreibung | Standard-Wert | Optional | 
| ---- | --- | ------------ | ------------- | -------- |
| label | string | Label das für den Eintrag angezeigt wird. | undefined | Nein |
| color | string | Farbe ('primary', 'accent', 'warn', 'default'). | undefined | Ja (ab v.1.7.10) |
| disabled | boolean | Aktiver/Inaktiver Eintrag. | undefined | Ja (ab v.1.7.10) |
| hidden v1.8.2 | boolean | Blendet einen Button ein/aus. | undefined | ja |
| cmd | string | Eindeutige Kennung für diesen Eintrag. | undefined | Nein |
| raised | boolean | Eintrag hervorheben. | true | Ja |
| iconName | string | Icon des Eintrags. | undefined | Ja |
| alwaysVisible | boolean | Unabhängig von allen Faktoren diesen Eintrag anzeigen. | false | Ja |
| onClick | Function(that: ILuxAppFooterButtonInfo) | Ab Version 1.7.10. Callback-Funktion, die beim Klick auf den Button aufgerufen wird. Beim Eintragen sollte ein Binding gegen die aufrufende Component stattfinden, um im Callback die this-Referenz zu behalten.  | (that: ILuxAppFooterButtonInfo) => {} | Ja |

### LuxAppFooterLinkInfo
Links können über den LuxAppFooterLinkService hinzugefügt und behandelt. Ein Beispiel ist in dem Blueprint zu sehen. Der Link-Service nimmt Objekte der Klasse LuxAppFooterLinkInfo (implementiert das Interface ILuxAppFooterLinkInfo) entgegen und generiert aus jedem einzelnen Objekt einen Link, der zu einer Seite der Webanwendung führt. Ist das Browserfenster klein, so werden ab einer gewissen Breite nur noch die Links gezeigt, die das alwaysVisible Flag gesetzt haben.

Die Klasse bietet über die statische Methode generateInfo(data: ILuxAppFooterLinkInfo) eine Factory-Methode für die Erstellung von Info-Objekten an.

| Name | Typ | Beschreibung | Standard-Wert | Optional | 
| ---- | --- | ------------ | ------------- | -------- |
| label | string | Label das für den Eintrag angezeigt wird. | undefined | Nein |
| path | string | Pfad, der über den Routing Service zu einer Seite der Webanwendung führt | undefined | Nein |
| alwaysVisible | boolean | Unabhängig von allen Faktoren diesen Eintrag anzeigen. | undefined | Ja |
| blank | boolean | Ermöglicht es, einen externen Link in einem neuen Tab zu öffnen | undefined | Ja |

## Beispiele

### 1. App-Footer
[[/lux-layout/lux-app-footer/assets/example1.png]]

Ts
```
private subscription: Subscription;
 
constructor(private buttonService: LuxAppFooterButtonService, private linkService: LuxAppFooterLinkService) {
}
 
ngOnInit(): void {
    this.linkService.linkInfos = [
      new LuxAppFooterLinkInfo('Datenschutz', 'datenschutz', true),
      new LuxAppFooterLinkInfo('Impressum', 'impressum'),
    ];
 
    this.buttonService.buttonInfos = [
      // Entweder direkt über die Klasse erstellen...
      new LuxAppFooterButtonInfo('Delegieren', 'delegateTask', 'default', false),
 
      // ... oder über die Factory-Methode
      LuxAppFooterButtonInfo.generateInfo({
        label: 'Abschließen',
        color: 'primary',
        disabled: false,
        cmd: 'finishTask',
        alwaysVisible: true
      })
    ];
 
    this.buttonService.pushButtonInfos(new LuxAppFooterButtonInfo('Abbrechen', 'cancelTask', 'cancel', false));
 
    this.subscription = this.buttonService.getButtonObservable().subscribe(buttonCommand => {
      switch (buttonCommand) {
        case 'delegateTask':
          console.log('Delegieren');
          break;
        case 'finishTask':
          console.log('Abschließen');
          break;
        case 'cancelTask':
          console.log('Abbrechen');
          break;
      }
    });
}
 
ngOnDestroy() {
    this.subscription.unsubscribe();
    this.buttonService.buttonInfos = [];
}
```

Html
```
<lux-app-footer luxVersion="1.0"></lux-app-footer>
```

## Zusatzinformationen
Der LuxAppFooter ist der graue Bereich am unteren Ende einer Webanwendung, die mit dem LUX Framework realisiert wurde.
Dieser Footer dient zur Anzeige der Versionsnummer, zum Anzeigen von Links und von kontext-abhängigen Buttons.
