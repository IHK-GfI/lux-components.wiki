[[/lux-action/lux-button/assets/lux-button.png]]

- [Overview / API](#overview--api)
- [Styleguide](#styleguide)
- [Beispiele](#beispiele)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxActionModule  |
| selector      | 1.4.19  | lux-button       |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxType | string | 1.5.12 | Bestimmt den Typ des Buttons, das bestimmt ob in einem ReactiveForm der jeweilige "submit" oder "reset" bzw. kein Form-Event ausgestoßen wird ("button"). Mögliche Werte: "submit", "reset", "button" (Standard-Wert) | 'button' |
| luxLabel | string | 1.7.11 | Bestimmt das Label, welches in dieser Component angezeigt werden soll. | undefined |
| luxColor | 'primary', 'accent', 'warn', '' | 1.7.11 | Diese Property definiert die Farben der Component.  | '' |
| luxRaised | boolean | 1.7.11 | Gibt an, ob der Button hervorgehoben wird. | undefined |
| luxStroked | boolean | 11.14.0 | Gibt an, ob der Button eine Outline erhält. | undefined |
| luxIconName | string | 1.7.11 | Name des Font-Awesome oder Material Icons. | undefined |
| luxIconShowRight | boolean | 11.8.0 | Gibt an, ob das Icon rechts angezeigt wird. | false |
| luxTagId | string | 1.7.11 | [LUX-Tag-Id](luxTagId#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxDisabled | boolean | 1.7.11 | Gibt an, ob das Element deaktiviert ist. | undefined |
| luxRounded | boolean | 1.7.11 | Gibt an, ob ein runder Button verwendet werden soll. | undefined |
| luxIconAlignWithLabel | boolean | 1.7.11 | Entfernt die vertikale Zentrierung des Icons, so dass es mit dem Label ausgerichtet ist. | undefined |
| luxThrottleTime | number | 11.0.0 | Verhindert, dass ein Button mehrfach hinter einander ausgelöst wird. Über diese Property kann mann den Standardwert aus der [Config - buttonConfiguration](config#buttonConfiguration) überschreiben. | 600 |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxClicked | EventEmitter <any> | 1.5.16 | Event welches beim Klick auf den primären Button ausgelöst wird und einen Clicked-Event als Parameter enthält. |  |
| luxAuxClicked | EventEmitter <any> | 11.3.0 | Event welches beim Klick auf einen anderen Mausbutton als dem primären Mausbutton ausgelöst wird und einen Clicked-Event als Parameter enthält. |  |

# Styleguide
Grundlegende Regeln zum Umgang mit buttons sind:
* Der erste Buchstabe der Buttonbeschriftung wird immer groß geschrieben. Danach folgen Kleinbuchstaben.
* Lange Buttonbezeichnungen sind unschön und verursachen in der mobilen Darstellung Probleme. Daher soll die Buttonbezeichnung 25 Zeichen nicht überschreiten.
* Da es schwierig ist für alle Anwendungsfälle passende Richtlinien zur Button-Benennung festzulegen, soll darauf geachtet werden, dass Buttonbezeichnungen möglichst kurz und verständlich gehalten werden. Z.B. "Übersicht" anstatt "Zur Übersicht Abfragen".
* Die Beschriftung für sonstige Buttons soll maximal aus zwei Wörtern bestehen und der Struktur 'Nomen' + 'Verb' folgen. Z.B. "Artikel löschen". Wobei das 'Nomen' als optional zu betrachten ist und nur Verwendung findet, wenn es dem Sachzusammenhang dienlich ist. Ist dies nicht der Fall, wird als Buttonbeschriftung nur "Löschen" verwendet.
* Die Reihenfolge (und Beschriftung) für Standard-Buttons soll wie folgt eingehalten werden. "Speichern" -> rechts und "Abbrechen" -> links.
* Buttons sollen nicht im "freien Raum" hängen, sondern immer z.B. in einer Card bzw. dem Action-Bereich angesiedelt sein.
* Aufgrund der Reduzierung der Mauswege im Rahmen der UX und der Barrierefreiheit sollen Buttons unten links angeordnet sein.
* _Die Art der Buttons muss noch definiert werden..._

## Beispiele
### 1. Normale Buttons
[[/lux-action/lux-button/assets/example1.png]]

Ts
```
onClick($event) {
    console.log($event);
}
```

Html
```
<lux-button [luxRaised]="false" luxLabel="Lorem ohne" (luxClicked)="onClick('Lorem ohne')"></lux-button>
<lux-button [luxRaised]="false" luxLabel="Lorem primary" (luxClicked)="onClick('Lorem primary')" luxColor="primary"></lux-button>
<lux-button [luxRaised]="false" luxLabel="Lorem warn" (luxClicked)="onClick('Lorem warn')" luxColor="warn"></lux-button>
<lux-button [luxRaised]="false" luxLabel="Lorem accent" (luxClicked)="onClick('Lorem accent')" luxColor="accent"></lux-button>
```

### 2. Raised Buttons
[[/lux-action/lux-button/assets/example2.png]]

Ts
```
onClick($event) {
    console.log($event);
}
```

Html
```
<lux-button [luxRaised]="true" luxLabel="Lorem ohne" (luxClicked)="onClick('Lorem ohne')"></lux-button>
<lux-button [luxRaised]="true" luxLabel="Lorem primary" (luxClicked)="onClick('Lorem primary')" luxColor="primary"></lux-button>
<lux-button [luxRaised]="true" luxLabel="Lorem warn" (luxClicked)="onClick('Lorem warn')" luxColor="warn"></lux-button>
<lux-button [luxRaised]="true" luxLabel="Lorem accent" (luxClicked)="onClick('Lorem accent')" luxColor="accent"></lux-button>
```

### 3. Buttons mit Icons
[[/lux-action/lux-button/assets/example3.png]]

Ts
```
onClick($event) {
    console.log($event);
}
```

Html
```
<lux-button luxIconName="fas fa-save" [luxRaised]="true" luxLabel="Lorem ohne" (luxClicked)="onClick('Lorem ohne')"></lux-button>
<lux-button luxIconName="fas fa-save" [luxRaised]="true" luxLabel="Lorem primary" luxColor="primary" (luxClicked)="onClick('Lorem primary')"></lux-button>
<lux-button luxIconName="fas fa-save" [luxRaised]="true" luxLabel="Lorem warn" luxColor="warn" (luxClicked)="onClick('Lorem warn')"></lux-button>
<lux-button luxIconName="fas fa-save" [luxRaised]="true" luxLabel="Lorem accent" luxColor="accent"> (luxClicked)="onClick('Lorem accent')"</lux-button>
```

### 4. Runde Buttons
[[/lux-action/lux-button/assets/example4.png]]

Ts
```
onClick($event) {
    console.log($event);
}
```

Html
```
<div fxLayout="row" fxLayoutGap="10px">
  <lux-button luxIconName="fas fa-user" [luxRounded]="true" (luxClicked)="onClick('1')"></lux-button>
  <lux-button luxIconName="fas fa-user" luxColor="primary" [luxRounded]="true" (luxClicked)="onClick('2')"></lux-button>
  <lux-button luxIconName="fas fa-user" luxColor="warn" [luxRounded]="true" (luxClicked)="onClick('3')"></lux-button>
  <lux-button luxIconName="fas fa-user" luxColor="accent" [luxRounded]="true" (luxClicked)="onClick('3')"></lux-button>
</div>
```

### 5. Stroked Buttons
[[/lux-action/lux-button/assets/StrokeButtonExample.png]]

Ts
```
onClick($event) {
    console.log($event);
}
```

Html
```
<lux-button [luxStroked]="true" luxLabel="Speichern" luxIconName="fas fa-save" (luxClicked)="onClick('Lorem ohne')"></lux-button>
<lux-button [luxStroked]="true" luxLabel="Speichern" luxIconName="fas fa-save" (luxClicked)="onClick('Lorem primary')" luxColor="primary"></lux-button>
<lux-button [luxStroked]="true" luxLabel="Speichern" luxIconName="fas fa-save" (luxClicked)="onClick('Lorem warn')" luxColor="warn"></lux-button>
<lux-button [luxStroked]="true" luxLabel="Speichern" luxIconName="fas fa-save"(luxClicked)="onClick('Lorem accent')" luxColor="accent"></lux-button>
```

## Zusatzinformationen

### Konfigurationsoptionen
Durch Nutzung der [LUX-Components-Config](config) kann für diese Component bestimmt werden, dass der Text immer in Großbuchstaben ausgegeben wird. 
Will man die LuxButtons als Ausnahmen für die Ausgabe in Großbuchstaben hinzufügen, muss der Selektor "lux-button" dem Config-Module übergeben werden.

Standardmäßig werden die Texte der Buttons immer in Großbuchstaben angezeigt.
