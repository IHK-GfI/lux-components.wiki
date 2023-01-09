- [Overview / API](#overview--api)
- [Beispiel](#beispiel)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLayoutModule  |
| selector      | 1.7.5   | lux-app-content  |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxAriaRoleMainLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für das Attribute "role" mit dem Wert "main". Wenn man den Wert auf '' setzt, wird kein Attribute "role" gesetzt. | 'Inhaltsbereich' |

## Beispiel

Html
```
<div class="lux-app-container">
    <lux-app-header>
        <!-- Hier Header-Elemente, wie z.B. SideNav oder RightNav -->
    </lux-app-header>
    <lux-app-content>
        <!-- Hier kann Inhalt via Content-Projection eingebunden werden (siehe p-Tag) -->
        <!-- Durch das router-outlet-Tag in der Component wird der geroutete Inhalt ebenfalls hier gerendert -->
        <p>Test</p>
    </lux-app-content>
    <lux-app-footer>
        <!-- Hier Footer-Buttons und -Links über den entsprechenden Service erzeugen -->
    </lux-app-footer>
</div>
```

## Zusatzinformationen
Diese Component beinhaltet das Tag router-outlet und spannt sich mithilfe von eigenen CSS-Styles zwischen 
LuxAppHeader und LuxAppFooter. Dadurch müssen die Entwickler kein eigenes Styling mehr für das 
Grundgerüst der Applikation vornehmen.

Optional ist es möglich direkt Inhalte via Content-Projection in die LuxAppContentComponent hereinzureichen.

