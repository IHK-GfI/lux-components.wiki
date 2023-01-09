[[/lux-layout/lux-tabs/assets/lux-tabs.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Components](#components)
  - [LuxTabComponent](#luxtabcomponent)
    - [Allgemein](#allgemein-1)
    - [@Input](#input-1)
- [Classes / Interfaces](#classes--interfaces)
- [Beispiele](#beispiele)
  - [1. Simple Tabs](#1-simple-tabs)
  - [2. Tabs mit Zahl](#2-tabs-mit-zahl)
  - [3. Tabs mit großen deaktivierten Icons](#3-tabs-mit-großen-deaktivierten-icons)
  - [4. Tab in eigene Komponente auslagern](#4-tab-in-eigene-komponente-auslagern)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLayoutModule  |
| selector      | 1.3.7   | lux-tabs         |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTabAnimationActive | boolean | 1.3.7 | Bestimmt ob die Animation für das Ein- und Ausblenden der einzelnen Tab-Inhalte angezeigt wird. | false |
| luxActiveTab | number | 1.3.7 | Bestimmt den Starttab, der immer angezeigt werden soll. Wenn der Wert größer als die maximale Anzahl an Tabs ist wird der letzte Tab genommen. | 0 |
| luxIconSize | string | 1.3.7 | Bestimmt die Größe der Icons innerhalb der Tab-Header, mögliche Werte analog zu denen der LuxIcons (1x,2x,3x,4x,5x). | '2x' |
| luxTagId | string | 1.4.20 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxDisplayDivider | boolean | 1.5.11 | Bestimmt, ob der Trennstrich angezeigt wird. Mit Version 1.7.8 wird er Standardwert auf true geändert. | true |
| luxLazyLoading | boolean | 1.7.3 | Bestimmt, ob die Tabs ihre Inhaltskomponenten direkt laden oder erst wenn ein Tab ausgewählt wird. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxActiveTabChanged | EventEmitter <MatTabChangeEvent> | 1.3.7 | Event das ausgegeben wird, wenn sich der aktive Tab ändert. Gibt die Nummer des Tabs und das Tab-Objekt mit. |  |

## Components
### LuxTabComponent
Diese Component stellt einen einzelnen Tab in der aktuellen LuxTabsComponent dar.
Sie besitzt einen Header- und Content-Bereich und ist auch in der Lage, den Content asynchron (also erst beim Ansteuern des jeweiligen Tabs) zu laden.

#### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 1.3.7   | lux-tab          |

#### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTitle | string | 1.7.8 | Property für den Text, der im Tab selbst angezeigt wird. Wird bei Smartphone-Ansichten (.sm) ausgeblendet. | undefined |
| luxIconName | string | 1.5.0 | Property für das Icon, welches im Tab angezeigt wird. | undefined |
| luxImageSrc | string | 11.6.0 | Property für das Bild, welches im Tab angezeigt wird. Wenn `luxIconName` gesetzt ist, wird diese Property ignoriert. D.h. es kann entweder `luxIconName` oder `luxImageSrc` verwendet werden, aber nicht beides. | undefined |
| luxImageAlign | 'left', 'center', 'right' | 11.6.0 | Die Ausrichtung des Bildes (siehe luxImageSrc). | 'center' |
| luxImageWidth | string | 11.6.0 | Die Ausrichtung des Bildes (siehe luxImageSrc). | '36px' |
| luxImageHeight | string | 11.6.0 | Die Ausrichtung des Bildes (siehe luxImageSrc). | '36px' |
| luxCounter | number | 1.3.7 | Property für einen optionalen Counter, welcher rechts vom Text im Tab angezeigt wird. Wird bei Smartphone-Ansichten (.sm) ausgeblendet. (ab 1.7.14 wird der Counter auch in mobilen Ansichten angezeigt) | undefined |
| luxCounterCap | number | 1.3.7 | Property die bestimmt bis zu welcher Zahl der Counter angezeigt werden soll. Höhere Zahlen werden mithilfe eines "+"-Symbols dargestellt (z.B. counter = 100, counterCap = 99 ==> Ausgabe: 99+) | 10 |
| luxShowNotification | boolean | 1.3.7 | Property die bestimmt ob und wie das Notifizierungssymbol angezeigt wird. Wenn der Wert true ist, wird ein aktives Symbol angezeigt, bei false ein ausgegrautes und bei undefined wird gar kein Symbol angezeigt. Default-Wert: undefined | false |
| luxDisabled | boolean | 1.3.7 | Bestimmt ob der Tab deaktiviert ist oder nicht. Default-Wert: false | false |
| luxTagIdHeader | string | 1.4.20 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |
| luxTagIdContent | string | 1.4.20 | [LUX-Tag-Id](luxTagId-(v13)#direkte-konfiguration) für die automatischen Tests. | undefined |

## Classes / Interfaces

## Beispiele

### 1. Simple Tabs
[[/lux-layout/lux-tabs/assets/example1.png]]

Html
```
<lux-tabs>
  <lux-tab luxTitle="Informationen" luxIconName="fas fa-info">
    <ng-template>
      <h2>Hier finden Sie alle Informationen</h2>
    </ng-template>
  </lux-tab>
  <lux-tab luxTitle="Lesezeichen" luxIconName="fas fa-bookmark">
    <ng-template>
      <p>Lesezeichen hier</p>
    </ng-template>
  </lux-tab>
  <lux-tab luxTitle="Einstellungen" luxIconName="fas fa-toolbox">
    <ng-template>
      <p>Einstellungen hier</p>
    </ng-template>
  </lux-tab>
</lux-tabs>
```

### 2. Tabs mit Zahl
[[/lux-layout/lux-tabs/assets/example2.png]]

Html
```
<lux-tabs>
  <lux-tab luxTitle="Informationen" luxIconName="fas fa-info" [luxCounter]="10" [luxCounterCap]="20">
    <ng-template>
      <h2>Hier finden Sie alle Informationen</h2>
    </ng-template>
  </lux-tab>
  <lux-tab luxTitle="Lesezeichen" luxIconName="fas fa-bookmark" [luxCounter]="20" [luxCounterCap]="10">
    <ng-template>
      <p>Lesezeichen hier</p>
    </ng-template>
  </lux-tab>
  <lux-tab luxTitle="Einstellungen" luxIconName="fas fa-toolbox" [luxCounter]="5" [luxShowNotification]="true">
    <ng-template>
      <p>Einstellungen hier</p>
    </ng-template>
  </lux-tab>
</lux-tabs>
```

### 3. Tabs mit großen deaktivierten Icons
[[/lux-layout/lux-tabs/assets/example3.png]]

Html
```
<lux-tabs luxIconSize="4x">
  <lux-tab luxTitle="Informationen" luxIconName="fas fa-info" [luxDisabled]="true">
    <ng-template>
      <h2>Hier finden Sie alle Informationen</h2>
    </ng-template>
  </lux-tab>
  <lux-tab luxTitle="Lesezeichen" luxIconName="fas fa-bookmark" [luxDisabled]="true">
    <ng-template>
      <p>Lesezeichen hier</p>
    </ng-template>
  </lux-tab>
  <lux-tab luxTitle="Einstellungen" luxIconName="fas fa-toolbox" [luxDisabled]="true">
    <ng-template>
      <p>Einstellungen hier</p>
    </ng-template>
  </lux-tab>
</lux-tabs>
```

### 4. Tab in eigene Komponente auslagern
[[/lux-layout/lux-tabs/assets/example4.png]]

Html - Tabs
```
<lux-tabs>
  <custom-tab></custom-tab>
  
  <lux-tab luxTitle="Lesezeichen" luxIconName="fas fa-bookmark">
    <ng-template>
      <p>Lesezeichen</p>
    </ng-template>
  </lux-tab>
  
  <lux-tab luxTitle="Einstellungen" luxIconName="fas fa-toolbox">
    <ng-template>
      <p>Einstellungen</p>
    </ng-template>
  </lux-tab>
</lux-tabs>
```

Html - Custom Tab
```
<ng-template>
  <p>
    Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat,
    sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem
    ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et
    dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no
    sea takimata sanctus est Lorem ipsum dolor sit amet.
  </p>
</ng-template>
```

Ts - Custom Tab
```
import { AfterViewInit, ChangeDetectorRef, Component, ElementRef, OnInit, TemplateRef, ViewChild } from '@angular/core';
import { LuxTabComponent } from '../../../../modules/lux-layout/lux-tabs/lux-tabs-subcomponents/lux-tab.component';

@Component({
  selector: 'custom-tab',
  templateUrl: './custom-tab.component.html',
  styleUrls: ['./custom-tab.component.scss'],
  providers: [{ provide: LuxTabComponent, useExisting: CustomTabComponent }]
})
export class CustomTabComponent extends LuxTabComponent implements OnInit, AfterViewInit {
  @ViewChild(TemplateRef) myContentTemplate: TemplateRef<any>;

  constructor(private cdr: ChangeDetectorRef, public elementRef: ElementRef) {
    super();
  }

  ngOnInit() {
    this.luxTitle = 'Custom Tab';
    this.luxIconName = 'fas fa-user';
  }

  ngAfterViewInit() {
    setTimeout(() => {
      this.contentTemplate = this.myContentTemplate;
    });
  }
}
```
