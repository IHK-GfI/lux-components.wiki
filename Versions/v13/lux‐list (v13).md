[[/lux-layout/lux-list/assets/lux-list.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Components](#components)
  - [LuxListItemComponent](#luxlistitemcomponent)
    - [Allgemein](#allgemein-1)
    - [@Input](#input-1)
    - [@Output](#output-1)
  - [LuxListItemIconComponent](#luxlistitemiconcomponent)
    - [Allgemein](#allgemein-2)
    - [ng-content](#ng-content)
  - [LuxListItemContentComponent](#luxlistitemcontentcomponent)
    - [Allgemein](#allgemein-3)
    - [ng-content](#ng-content-1)
- [Beispiele](#beispiele)
  - [1. Liste (gefüllt)](#1-liste-gefüllt)
  - [2. Liste (leer)](#2-liste-leer)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLayoutModule  |
| selector      | 1.3.2   | lux-list         |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxEmptyIconName | string | 1.3.2 1.7.12 | Bestimmt das Icon, welches angezeigt werden soll wenn keine Einträge in der Liste vorhanden sind. | 'fa fa-hand-spock-o' 'fas fa-info-circle' |
| luxEmptyIconSize | string | 1.4.9 | Bestimmt die Größe des Icons (reicht von 1x bis 5x). | '5x' |
| luxEmptyLabel | string | 1.3.2 1.7.12 | Bestimmt das Label, welches angezeigt werden soll wenn keine Einträge in der Liste vorhanden sind. | 'Keine Daten!' 'Keine Einträge vorhanden' |
| luxSelectedPosition | number | 1.7.15 | Diese Property bestimmt das selektierte ListItem dieser Liste. | 0 |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxSelectedPositionChange | EventEmitter<number> | 1.7.15 | Dieser Output-Emitter gibt neue Positionen selektierter ListItems wieder. |  |
| luxFocusedPositionChange | EventEmitter<number> | 1.7.15 | Dieser Output-Emitter gibt neue Positionen fokussierter ListItems wieder. |  |
| luxFocusedItemChange | EventEmitter<LuxListItemComponent> | 1.7.15 | Dieser Output-Emitter gibt bei Fokus-Änderungen das entsprechende LuxListItem wieder. |  |

## Components
### LuxListItemComponent
Die LuxListItemComponent entspricht einem einzelnen Eintrag in der Liste.
#### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 1.3.2   | lux-list-item    |

#### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTitle | string | 1.3.2 | Bestimmt den Titel dieses Listeneintrags. Dieser wird prominent in der primary-Farbe angezeigt. | undefined |
| luxSubTitle | string | 1.3.2 | Bestimmt den Untertitel dieses Listeneintrags. Dieser wird unterhalb des Titels in leichtem Grau dargestellt. | undefined |
| luxSelected | boolean | 1.3.2 | Mit diesem Flag kann das Listenelement als selektiert gekennzeichnet und dargestellt werden. | undefined |
| luxTitleLineBreak | boolean | 1.3.2 | Definiert ob der Titel (wenn er zu lang ist) in eine zweite Zeile umbrechen kann oder über eine Ellipse (...) abgekürzt wird. | true |

#### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxClicked | EventEmitter <void> | 1.3.2 | Event, welches beim Klick auf das LuxListItem ausgegeben wird. |  |

### LuxListItemIconComponent
Das LuxListItemIconComponent nimmt [lux-icon](lux‐icon) und [lux-image](lux‐image) entgegen und stellt diese rechts vom Titel dar.
#### Allgemein
| Name          | Version | Beschreibung       |
| ------------- | ------- | ------------------ |
| selector      | 1.3.2   | lux-list-item-icon |

#### ng-content
| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| [lux-icon](lux‐icon-(v13)) | 1.3.2 | Selector des . |  Siehe [lux-icon](lux‐icon-(v13)). |  |
| [lux-image](lux‐image-(v13)) | 1.3.2 | Selector des . | Siehe [lux-image](lux‐image-(v13)). |   |

### LuxListItemContentComponent
Diese Component umfasst den eigentlichen Inhalt des Listeneintrags.

#### Allgemein
| Name          | Version | Beschreibung          |
| ------------- | ------- | --------------------- |
| selector      | 1.3.2   | lux-list-item-content |

#### ng-content
| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| any  |     | 1.3.2   | Hier kann beliebiger Inhalt via Content-Projection eingesetzt werden. |  | 

## Beispiele

### 1. Liste (gefüllt)
[[/lux-layout/lux-list/assets/example1.gif]]

Ts
```
listItems: any[] = [
    {title: 'Title Item 0', subtitle: 'Subtitle Item 0', value: 0, selected: false},
    {title: 'Title Item 1', subtitle: 'Subtitle Item 1', value: 1, selected: true},
    {title: 'Title Item 2', subtitle: 'Subtitle Item 2', value: 2, selected: false},
];
 
onClick(that: any) {
    this.listItems.forEach((listItem: any) => listItem.selected = false);
    that.selected = true;
}
```

Html
```
<lux-list>
    <ng-container *ngFor="let listItem of listItems">
        <lux-list-item [luxTitle]="listItem.title" [luxSubTitle]="listItem.subtitle" [luxSelected]="listItem.selected"
                       (luxClicked)="onClick(listItem)">
          <lux-list-item-icon>
            <lux-icon luxIconName="fas fa-cogs"></lux-icon>
          </lux-list-item-icon>
          <lux-list-item-content>
            Value: {{ listItem.value }}
          </lux-list-item-content>
        </lux-list-item>
    </ng-container>
</lux-list>
```

### 2. Liste (leer)
[[/lux-layout/lux-list/assets/example2.png]]

Ts
```
listItems: any[] = [];
```

Html
```
<lux-list luxEmptyIconName="fa-times" luxEmptyLabel="Keine Informationen gefunden." luxEmptyIconSize="2x">
  <ng-container *ngFor="let listItem of listItems">
    <lux-list-item [luxTitle]="listItem.title" [luxSubTitle]="listItem.subtitle">
      <lux-list-item-icon>
        <lux-icon luxIconName="fas fa-cogs"></lux-icon>
      </lux-list-item-icon>
      <lux-list-item-content>
        Value: {{ listItem.value }}
      </lux-list-item-content>
    </lux-list-item>
  </ng-container>
</lux-list>
```
