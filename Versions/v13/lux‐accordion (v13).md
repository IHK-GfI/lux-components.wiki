[[/lux-layout/lux-accordion/assets/lux-accordion.png]]

- [Overview / API](#overview--api)
- [Components](#components)
- [Beispiele](#beispiele)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLayoutModule  |
| selector      | 1.4.19  | lux-accordion    |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxMode | string | 1.4.19 | Legt fest wie die Panels dargestellt werden ('default' = mit leichtem Gap zwischen den Panels oder 'flat' = ohne Gap) | 'default' |
| luxMulti | boolean | 1.4.19 | Definiert, ob mehrere Panels aufgeklappt sein können. | false |
| luxHideToggle | boolean | 1.4.19 | Definiert, ob das Toggle-Icon ausgeblendet werden soll oder nicht. | false |
| luxDisabled | boolean | 1.4.19 | Definiert, ob dieses Accordion deaktiviert ist oder nicht. | false |
| luxCollapsedHeaderHeight | string | 1.4.19 | Legt fest wie groß die Header der Panels im eingeklappten Zustand sind. Nimmt string-Werte entgegen (z.B. '20px' oder '1em'). | undefined |
| luxExpandedHeaderHeight | string | 1.4.19 | Legt fest wie groß die Header der Panels im ausgeklappten Zustand sind. Nimmt string-Werte entgegen (z.B. '20px' oder '1em'). | undefined |

## Components
### LuxPanelComponent
Ein LuxPanelComponent stellt einen ein- und ausklappbaren Bereich dar, welcher aus einer Titel-, 
Content- und Actionzeile besteht.

#### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 1.4.19  | lux-panel        |

#### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxDisabled | boolean | 1.4.19 | Definiert, ob dieses Panel deaktiviert ist oder nicht. | false |
| luxExpanded | boolean | 1.4.19 | Definiert, ob dieses Panel gerade aufgeklappt ist oder nicht. | false |
| luxHideToggle | boolean | 1.4.19 | Definiert, ob das Toggle-Icon ausgeblendet werden soll oder nicht. | false |
| luxCollapsedHeaderHeight | string | 1.4.19 | Legt fest wie groß die Header der Panels im eingeklappten Zustand sind. Nimmt string-Werte entgegen (z.B. '20px' oder '1em'). | undefined |
| luxExpandedHeaderHeight | string | 1.4.19 | Legt fest wie groß die Header der Panels im ausgeklappten Zustand sind. Nimmt string-Werte entgegen (z.B. '20px' oder '1em'). | undefined |

#### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxOpened | EventEmitter <void> | 1.4.19 | Output-Event das nach dem Öffnen des Panels abgegeben wird. |  |
| luxClosed | EventEmitter <void> | 1.4.19 | Output-Event das nach dem Schließen des Panels abgegeben wird. |  |
| luxExpandedChange | EventEmitter <boolean> | 1.5.6 | Output-Event welches ausgelöst wird wenn sich der Expanded-Zustand geändert hat. Ermöglicht das Two-Way-Binding an luxExpanded. |  |

### LuxPanelHeaderTitleComponent
Diese Component enthält den linksbündig dargestellten Titel des aktuellen LuxPanels.

| Name          | Version | Beschreibung           |
| ------------- | ------- | ---------------------- |
| selector      | 1.4.19  | lux-panel-header-title |

### LuxPanelHeaderDescriptionComponent
Diese Component kann einen beschreibenden Inhalt rechts neben dem LuxPanelHeaderTitle darstellen.

| Name          | Version | Beschreibung                 |
| ------------- | ------- | ---------------------------- |
| selector      | 1.4.19  | lux-panel-header-description |

### LuxPanelContentComponent
Im LuxPanelContentComponent ist der eigentliche Inhalt des Panel enthalten.
Dieser wird nur dargestellt wenn das Panel aufgeklappt ist.

| Name          | Version | Beschreibung      |
| ------------- | ------- | ----------------- |
| selector      | 1.4.19  | lux-panel-content |

### LuxPanelActionComponent
Die LuxPanelActionComponent kann eine Reihe von Buttons (lux-button) oder Links (lux-link) beinhalten, 
welche unterhalb des LuxPanelContents angezeigt werden.

| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 1.4.19  | lux-panel-action |

## Beispiele

### 1. Accordion
[[/lux-layout/lux-accordion/assets/example1.png]]`

Html
```
<lux-accordion luxMode="flat" [luxMulti]="true">
    <lux-panel [luxHideToggle]="false">
        <lux-panel-header-title>
            Titel
        </lux-panel-header-title>
        <lux-panel-header-description>
            Beschreibung
        </lux-panel-header-description>
        <lux-panel-content>
            Ich bin der Content
        </lux-panel-content>
        <lux-panel-action>
            <lux-button luxLabel="OK" luxColor="primary" [luxRaised]="true"></lux-button>
        </lux-panel-action>
    </lux-panel>
    <lux-panel [luxHideToggle]="true">
        <lux-panel-header-title>
            Titel
        </lux-panel-header-title>
        <lux-panel-header-description>
            Beschreibung
        </lux-panel-header-description>
        <lux-panel-content>
            Ich bin der Content
        </lux-panel-content>
    </lux-panel>
</lux-accordion>
```

### 2. Panel
[[/lux-layout/lux-accordion/assets/example2.png]]

Html
```
<lux-panel>
    <lux-panel-header-title>
        Titel
    </lux-panel-header-title>
    <lux-panel-header-description>
        Beschreibung
    </lux-panel-header-description>
    <lux-panel-content>
        Ich bin der Content
    </lux-panel-content>
    <lux-panel-action>
        <lux-button luxLabel="OK" luxColor="primary" [luxRaised]="true"></lux-button>
    </lux-panel-action>
</lux-panel>
```

## Zusatzinformationen
Das LuxAccordionComponent bietet die Möglichkeit, eine Reihe von LuxPanelComponents zusammenzufassen und zu steuern.
Die LuxPanelComponents benötigen kein darüber liegendes LuxAccordion um zu funktionieren, sie sind auch alleinstehend funktionsfähig.


