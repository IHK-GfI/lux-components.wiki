[[/lux-layout/lux-app-footer/assets/lux-app-footer.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@ViewChild](#viewchild)
- [Services](#services)
  - [LuxAppFooterButtonService](#luxappfooterbuttonservice)
  - [LuxAppFooterLinkService](#luxappfooterlinkservice)
- [Classes / Interfaces](#classes--interfaces)
  - [LuxAppFooterButtonInfo](#luxappfooterbuttoninfo)
  - [LuxAppFooterLinkInfo](#luxappfooterlinkinfo)
- [Beispiel](#beispiel)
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
| luxAriaRoleFooterLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für das Attribute "role" mit dem Wert "contentinfo". Wenn man den Wert auf '' setzt, wird kein Attribute "role" gesetzt. | 'Fußzeilenbereich / Buttonbereich' |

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
| tooltip | string | 10.3.0 | Tooltip für das Element. Der Tooltip wird aber nur angezeigt, wenn das Element als Button außerhalb des Menüs dargestellt wird.  | '' |
| prio | number | 13.1.0 | Über die Priorität kann die Anzeigereihenfolge beeinflusst werden. | 0 |

### LuxAppFooterLinkInfo
Links können über den LuxAppFooterLinkService hinzugefügt und behandelt. Ein Beispiel ist in dem Blueprint zu sehen. Der Link-Service nimmt Objekte der Klasse LuxAppFooterLinkInfo (implementiert das Interface ILuxAppFooterLinkInfo) entgegen und generiert aus jedem einzelnen Objekt einen Link, der zu einer Seite der Webanwendung führt. Ist das Browserfenster klein, so werden ab einer gewissen Breite nur noch die Links gezeigt, die das alwaysVisible Flag gesetzt haben.

Die Klasse bietet über die statische Methode generateInfo(data: ILuxAppFooterLinkInfo) eine Factory-Methode für die Erstellung von Info-Objekten an.

| Name | Typ | Beschreibung | Standard-Wert | Optional | 
| ---- | --- | ------------ | ------------- | -------- |
| label | string | Label das für den Eintrag angezeigt wird. | undefined | Nein |
| path | string | Pfad, der über den Routing Service zu einer Seite der Webanwendung führt | undefined | Nein |
| alwaysVisible | boolean | Unabhängig von allen Faktoren diesen Eintrag anzeigen. | undefined | Ja |
| blank | boolean | Ermöglicht es, einen externen Link in einem neuen Tab zu öffnen | undefined | Ja |

## Beispiel

[[/lux-layout/lux-app-footer/assets/example1.png]]

Ts
```
delegateTaskBtn = LuxAppFooterButtonInfo.generateInfo({
    label: 'Delegieren',
    cmd: 'delegateTask',
    alwaysVisible: false,
    onClick: this.onDelegateTask.bind(this)
  });

  finishTaskBtn = LuxAppFooterButtonInfo.generateInfo({
    label: 'Abschließen',
    cmd: 'finishTask',
    color: 'primary',
    disabled: false,
    alwaysVisible: true,
    onClick: this.onFinishTask.bind(this)
  });

  cancelTaskBtn = LuxAppFooterButtonInfo.generateInfo({
    label: 'Abbrechen',
    cmd: 'cancelTask',
    color: 'warn',
    onClick: this.onCancelTask.bind(this)
  });

  constructor(private buttonService: LuxAppFooterButtonService, private linkService: LuxAppFooterLinkService) {}

  ngOnInit(): void {
    this.linkService.linkInfos = [
      new LuxAppFooterLinkInfo('Datenschutz', 'datenschutz', true),
      new LuxAppFooterLinkInfo('Impressum', 'impressum')
    ];

    // Direkt hinzufügen
    this.buttonService.buttonInfos = [this.cancelTaskBtn, this.delegateTaskBtn];

    // Später hinzufügen
    this.buttonService.pushButtonInfos(this.finishTaskBtn);

    // Button manipulieren
    this.cancelTaskBtn.disabled = true;
  }

  ngOnDestroy() {
    this.buttonService.buttonInfos = [];
  }

  onCancelTask() {
    console.log('cancelTask clicked');
  }

  onDelegateTask() {
    console.log('delegateTask clicked');
  }

  onFinishTask() {
    console.log('finishTask clicked');
  }
```

Html
```
<div class="lux-app-container">
  <lux-app-header></lux-app-header>
  <lux-app-content></lux-app-content>
  <lux-app-footer></lux-app-footer>
</div>
```

## Zusatzinformationen
Der LuxAppFooter ist der graue Bereich am unteren Ende einer Webanwendung, die mit dem LUX Framework realisiert wurde.
Dieser Footer dient zur Anzeige der Versionsnummer, zum Anzeigen von Links und von kontext-abhängigen Buttons.
