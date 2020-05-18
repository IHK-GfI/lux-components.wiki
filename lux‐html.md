[[/lux-html/lux-html/assets/lux-html.png]]

- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
Wichtig! Bevor die Komponente verwendet werden kann, muss die Dependency "dompurify" in der package.json hinzugefügt 
werden.

| Name          | Version | Beschreibung  |
| ------------- | ------- | ------------- |
| import        |         | LuxHtmlModule |
| selector      | 1.9.1   | lux-html      |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxData | string | 1.9.1 | Daten im Html-Format | '' |
| luxSanitizeConfig | LuxSanitizeConfig | 1.9.1 | Über dieses Property kann das Sanitizing beeinflusst werden. | undefined |
| luxFlex | string | 1.9.1 | Über dieses Property kann das FlexLayout-Verhalten beeinflusst werden.  | 'flex' |
| luxStyle | string | 1.9.1 | Über dieses Property können CSS-Styles gesetzt werden. | '' |
| luxClass | string | 1.9.1 | Über dieses Property können CSS-Klassen gesetzt werden. | '' |

### @ViewChild
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| contentRef | ElementRef | 1.9.1 | Referenz auf das Div mit dem Html-Inhalt. | ElementRef |

## Classes / Interfaces
### LuxSanitizeConfig
Diese Klasse ermöglicht die Konfiguration beim Sanitizing.

| Name | Typ | Version | Beschreibung | Standard-Wert | Optional | 
| ---- | --- | ------- | ------------ | ------------- | -------- |
| allowedTags | string[] | 1.9.1 |  | undefined | ja |
| allowedAttrs | string[] | 1.9.1 |  | undefined | ja |
| addAllowedTags | string[] | 1.9.1 |  | undefined | ja |
| addAllowedAttrs | string[] | 1.9.1 |  | undefined | ja |
| forbiddenTags | string[] | 1.9.1 |  | undefined | ja |
| forbiddenAttrs | string[] | 1.9.1 |  | undefined | ja |

## Beispiele
### 1. Html
[[/lux-html/lux-html/assets//example1.png]]

Ts
```
  htmlData = `<h1>Lorem ipsum</h1>
<p><b>Lorem ipsum</b> dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et
   dolore magna aliquyam erat, sed diam voluptua.
   <script>alert('Unsicher!!!!')</script>
   At vero eos et accusam et justo duo dolores et ea rebum.</p>

<p>Stet clita kasd gubergren, no sea takimata sanctus est <span style="color: red">Lorem ipsum</span> dolor sit amet.
   Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore
   magna aliquyam erat, sed diam voluptua.</p>

<p>Schau doch mal bei der <a href="https://www.ihk-gfi.de" target="_blank">IHK-Gfi</a> vorbei. </p>`;
```

Html
```
<lux-card luxTitle="HTML">
  <lux-icon luxIconName="fab fa-html5"></lux-icon>
  <lux-card-content>
    <lux-html [luxData]="htmlData"></lux-html>
  </lux-card-content>
</lux-card>
```
