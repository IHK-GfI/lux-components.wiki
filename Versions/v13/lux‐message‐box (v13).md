[[/lux-common/lux-message-box/assets/lux-message-box.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Components](#components)
  - [LuxMessageComponent](#luxmessagecomponent)
    - [Allgemein](#allgemein-1)
    - [@Input](#input-1)
    - [@Output](#output-1)
- [Classes / Interfaces](#classes--interfaces)
  - [LuxMessage](#luxmessage)
  - [LuxMessageChangeEvent](#luxmessagechangeevent)
  - [LuxMessageCloseEvent](#luxmessagecloseevent)
- [Beispiel](#beispiel)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxCommonModule  |
| selector      | 1.7.4   | lux-message-box  |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxMessages | LuxMessage[] | 1.7.4 | Enthält ein Array mit den einzelnen LuxMessage-Objekten. Diese werden dann genutzt, um die Nachrichten anzuzeigen. | [ ] |
| luxIndex | number | 1.7.4 | Bestimmt die Paginator-Page, die aktuell angezeigt werden soll. Ungültige Eingaben werden abgefangen und korrigiert. | 0 |
| luxMaximumDisplayed | number | 1.7.4 | Bestimmt, wie viele Nachrichten untereinander angezeigt werden. Über die Pagination sind die übrigen Nachrichten erreichbar. | 1 |
| luxGrabFocus | boolean | 10.4.0 | Gibt an, ob die Meldungsliste den Fokus erhält, wenn Meldungen eingeblendet werden. | false |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxMessageChanged | EventEmitter <LuxMessageChangeEvent> | 1.7.4 | Event-Emitter, welcher beim Klick auf die Zurück- und Weiter-Buttons in der LuxMessageBoxComponent ausgelöst wird. Die Event-Payload ist ein Objekt mit der Struktur, die im Interface LuxMessageChangeEvent. |  |
| luxMessageClosed | EventEmitter <LuxMessageCloseEvent> | 1.7.4 | Event-Emitter, welcher beim Schließen einer Nachricht ausgelöst wird. Als Event-Payload wird ein Objekt des Interfaces LuxMessageCloseEvent übermittelt. |  |
| luxMessageBoxClosed | EventEmitter <void> | 1.7.4 | Event-Emitter, welcher beim Schließen einer der Nachrichten dieser Komponente ausgelöst wird. Das Event hat keine eigene Payload (void). |  |

## Components
### LuxMessageComponent
Diese Component wird von der LuxMessageBoxComponent dazu genutzt, die einzelnen Nachrichten darzustellen.

Der Aufrufer hat keinen direkten Bezug zu dieser Component, das Erstellen der Nachrichten 
erfolgt über die luxMessages-Property der LuxMessageBoxComponent.

#### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 1.7.4   | lux-message      |

#### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxMessage | LuxMessage | 1.7.4 | Entspricht einer Nachricht aus der darüber liegenden LuxMessageBoxComponent. | undefined |

#### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxMessageClosed | EventEmitter <LuxMessageCloseEvent> | 1.7.4 | Event-Emitter, welcher beim Schließen einer Nachricht ausgelöst wird. Als Event-Payload wird ein Objekt des Interfaces LuxMessageCloseEvent übermittelt. |  |

## Classes / Interfaces
### LuxMessage
Wird von der LuxMessageBoxComponent genutzt um einzelne Nachrichten darzustellen.

| Property | Beschreibung | 
| -------- | ------------ |
| text: string | Bestimmt den Text, den diese spezifische Nachricht haben wird. |
| iconName?: string | Bestimmt das Icon, welches links in der Nachrichtenbox angezeigt wird. |
| color?: LuxBackgroundColorsEnum | Bestimmt die Farbe der Nachrichtenbox, sobald diese Nachricht angezeigt wird. Der Standard-Wert ist LuxBackgroundColorsEnum.blue |

### LuxMessageChangeEvent
Objekte dieses Interfaces werden beim Wechsel der angezeigten Nachrichten über die Pagination 
als Event an die Aufrufer weitergegeben.

| Property | Beschreibung | Property | Beschreibung | 
| -------- | ------------ | -------- | ------------ |
| currentMessage: Object | Enthält das Objekt mit den Informationen zum aktuellen Nachrichten-Objekt. Properties: index: number und messages: LuxMessage[] | 
| previousMessage: Object | Enthält das Objekt mit den Informationen zum vorherigen Nachrichten-Objekt. Properties: index: number und messages: LuxMessage[] |

### LuxMessageCloseEvent
Objekte dieses Interfaces werden beim Schließen einer angezeigten Nachricht als Event an die Aufrufer weitergegeben.

| Property | Beschreibung | 
| -------- | ------------ |
| index: number | Der Index-Wert, den dieses Objekt innerhalb des luxMessages-Arrays besitzt. |
| message: LuxMessage | Das LuxMessage-Objekt dieser Nachricht. |

## Beispiel

[[/lux-common/lux-message-box/assets/example1.png]]

Ts
```
messages: ILuxMessage[] = [
    {text: 'Message #1', iconName: 'fas fa-lightbulb', color: LuxBackgroundColorsEnum.green},
    {text: 'Message #2', iconName: 'fas fa-bell', color: LuxBackgroundColorsEnum.blue},
    {text: 'Message #3', iconName: 'fas fa-folder-open', color: LuxBackgroundColorsEnum.yellow},
];
 
 
logChanged($event: ILuxMessageChangeEvent) {
    console.log('[Output-Event] Message wurde geändert: ', $event);
}
 
logClosed($event: ILuxMessageCloseEvent) {
    console.log('[Output-Event] Message wurde geschlossen: ', $event);
}
 
 
logBoxClosed() {
    console.log('[Output-Event] MessageBox wurde geschlossen');
}
```

Html
```
<lux-message-box [luxMessages]="messages" [luxMaximumDisplayed]="2"
    (luxMessageChanged)="logChanged($event)" (luxMessageClosed)="logClosed($event)" (luxMessageBoxClosed)="logBoxClosed()">
</lux-message-box>
```

## Zusatzinformationen
Allgemein
Diese Komponente zeigt eine navigierbare Reihe von Nachrichten an. Jede einzelne Nachricht besitzt einen Text und wahlweise ein Icon sowie eine Farbe (siehe LuxBackgroundColorsEnum).
Es ist außerdem möglich mehrere Reihen von Nachrichten untereinander anzuzeigen.

[lux-http-error](lux‐http‐error-(v13)) nutzt diese Komponente zur Darstellung von Fehlermeldungen.
