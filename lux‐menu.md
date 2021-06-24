[[/lux-action/lux-menu/assets/lux-menu.png]]

- [Overview / API](#overview--api)
- [Components](#components)
- [Beispiele](#beispiele)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxActionModule  |
| lux-menu      |  1.3.2  | Selector         |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxMenuIconName | string | string[] | 1.3.2 | Ein Iconname (z.B. "fa-user" - http://fontawesome.io/icons/ oder "android - https://material.io/icons/) | undefined |
| luxTagId | string | 1.5.7 | Id für die automatischen Tests. Die Id muss auf der gesamten Seite eindeutig sein. | undefined |
| luxDisplayMenuLeft | boolean | 1.5.7 | Bestimmt ob das ausgeklappte Menu links bzw. rechts von der (optionalen) horizontalen Navigation dargestellt wird. | true |
| luxDisplayExtended | boolean | 1.5.7 | Bestimmt ob nicht nur das normale Menu (ausklappbar über einen Button), sondern auch eine horizontale Navigation angeboten wird. | false |
| luxMaximumExtended | number | 1.5.7 | Bestimmt wie viele Elemente maximal in der horizontalen Navigation dargestellt werden können. | 5 |
| luxMenuItems | LuxMenuItemComponents[] | 1.5.7 | Ein Array mit LuxMenuItemComponents, welche dann dargestellt werden. Entspricht einer alternativen Darstellungsweise, wenn über 2 Unterkomponenten hinweg Content-Projection stattfindet. | undefined |
| luxClassName | string | 1.7.5 | Ermöglicht es, dem Menu eigene CSS-Klassen mitzugeben (nützlich, wenn man das Styling nachträglich anpassen möchte). | undefined |
| luxHidden | boolean | 1.7.17 | Gibt an, ob ein Menüitem ausgeblendet werden soll. | false |
| luxAriaMenuTriggerLabel | string | 11.0.0 | Arialabel für den Menütriggerbutton. | 'Menü' |
| luxMenuLabel | string | 11.0.0 | Label für den Menütriggerbutton. Tipp, man kann das Icon mit 'luxMenuIconName=""' ausblenden, damit nur das Label sichtbar ist. | '' |

## Components

### LuxMenuItemComponent
#### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| lux-menu-item |  | 1.3.2 | Selector |  |
| luxWeight | number | 1.5.7 | Bestimmt den Start-Wert der Gewichtung für das einzelne Menu-Element. Menu-Elemente welche ein höheres Gewicht haben werden bevorzugt im horizontalen Menu belassen, wenn die Breite der Komponente nicht mehr ausreicht um alles darzustellen. Menu-Elemente die den luxIgnoreStorageWeight-Flag gesetzt haben, werden erst in das Mobile-Menu gezogen, wenn alle anderen verschoben wurden. | 1 |
| luxIgnoreStorageWeight | boolean | 1.5.7 | Bestimmt ob das Element die Gewichtung ignoriert, also erst im Mobil-Menu angezeigt wird, sobald die anderen Elemente ausgeblendet wurden. | true |
| luxAlwaysVisible | boolean | 1.5.9 | Bestimmt dass das Element unabhängig von Weight-Wert, maximal-erlaubten Elementen und Screen-Size in der horizontalen Navigation dargestellt werden soll. | false |
| luxHideLabelIfExtended | boolean | 1.7.17 | Über dieses Flag ist es möglich das Label des MenuItems im "ausgeklappten" Zustand zu verstecken. | false |
| luxLabel | string | 1.7.11 | Bestimmt das Label, welches in dieser Component angezeigt werden soll. | undefined |
| luxColor | 'primary', 'accent', 'warn', '' | 1.7.11 | Diese Property definiert die Farben der Component.  | '' |
| luxRaised | boolean | 1.7.11 | Gibt an, ob der Button hervorgehoben wird. | undefined |
| luxIconName | string | 1.7.11 | Name des Font-Awesome oder Material Icons. | undefined |
| luxTagId | string | 1.7.11 | Id für die automatischen Tests. Die Id muss auf der gesamten Seite eindeutig sein. | undefined |
| luxDisabled | boolean | 1.7.11 | Gibt an, ob das Element deaktiviert ist. | undefined |
| luxRounded | boolean | 1.7.11 | Gibt an, ob ein runder Button verwendet werden soll. | undefined |
| luxIconAlignWithLabel | boolean | 1.7.11 | Entfernt die vertikale Zentrierung des Icons, so dass es mit dem Label ausgerichtet ist. | undefined |
| luxButtonTooltip | string | 10.3.0 | Tooltip für das Element. Der Tooltip wird aber nur angezeigt, wenn das Element als Button außerhalb des Menüs dargestellt wird.  | '' |

#### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxClicked | EventEmitter <any> | 1.5.16 | Event welches beim Klick auf den Button ausgelöst wird und einen Clicked-Event als Parameter enthält. |  |

## Beispiele

### 1. Einfaches Menü
[[/lux-action/lux-menu/assets/example1.png]]

Ts
```
log(msg: string) {
    console.log(msg);
}
```

Html
```
<lux-menu luxIconName="menu" [luxDisplayExtended]="false">
  <lux-menu-item luxLabel="Menu-Item 0" luxIconName="fas fa-address-book" (luxClicked)="log('Item 0 click')"></lux-menu-item>
  <lux-menu-item luxLabel="Menu-Item 1" luxIconName="fas fa-address-card" (luxClicked)="log('Item 1 click')"></lux-menu-item>
  <lux-menu-item luxLabel="Menu-Item 2" luxIconName="fas fa-id-card" (luxClicked)="log('Item 2 click')"></lux-menu-item>
</lux-menu>
```

### 2. Extendedmenü (linksbündig)
[[/lux-action/lux-menu/assets/example2.png]]

Ts
```
log(msg: string) {
    console.log(msg);
}
```

Html
```
<lux-menu luxIconName="menu" [luxDisplayExtended]="true" [luxDisplayMenuLeft]="true" [luxMaximumExtended]="2">
  <lux-menu-item luxLabel="Menu-Item 0" luxIconName="fas fa-address-book" (luxClicked)="log('Item 0 click')"></lux-menu-item>
  <lux-menu-item luxLabel="Menu-Item 1" luxIconName="fas fa-address-card" (luxClicked)="log('Item 1 click')"></lux-menu-item>
  <lux-menu-item luxLabel="Menu-Item 2" luxIconName="fas fa-id-card" (luxClicked)="log('Item 2 click')"></lux-menu-item>
</lux-menu>
```

### 3. Extendedmenü (rechtsbündig)
[[/lux-action/lux-menu/assets/example3.png]]

Ts
```
log(msg: string) {
    console.log(msg);
}
```

Html
```
<lux-menu luxIconName="menu" [luxDisplayExtended]="true" [luxDisplayMenuLeft]="false" [luxMaximumExtended]="2">
  <lux-menu-item luxLabel="Menu-Item 0" luxIconName="fas fa-address-book" (luxClicked)="log('Item 0 click')"></lux-menu-item>
  <lux-menu-item luxLabel="Menu-Item 1" luxIconName="fas fa-address-card" (luxClicked)="log('Item 1 click')"></lux-menu-item>
  <lux-menu-item luxLabel="Menu-Item 2" luxIconName="fas fa-id-card" (luxClicked)="log('Item 2 click')"></lux-menu-item>
</lux-menu>
```

## Zusatzinformationen

### Konfigurationsoptionen
Durch Nutzung der [LUX-Components-Config](config) kann für diese Component bestimmt werden, dass der Text immer in Großbuchstaben ausgegeben wird. 
Will man die LuxButtons als Ausnahmen für die Ausgabe in Großbuchstaben hinzufügen, muss der Selektor "lux-button" dem Config-Module übergeben werden.

Standardmäßig werden die Texte der Buttons immer in Großbuchstaben angezeigt.
