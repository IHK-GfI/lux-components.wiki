[[/lux-markdown/lux-markdown/assets/lux-markdown.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@ViewChild](#viewchild)
- [Beispiel](#beispiel)

## Overview / API
Wichtig! Bevor die Komponente verwendet werden kann, muss die Dependency "marked" in der package.json hinzugefügt 
werden.

### Allgemein
| Name          | Version | Beschreibung      |
| ------------- | ------- | ----------------- |
| import        |         | LuxMarkdownModule |
| selector      | 1.9.1   | lux-markdown      |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxData | string | 1.9.1 | Daten im Markdown-Format | '' |
| luxSanitizeConfig | [LuxSanitizeConfig](lux‐html-(v13)#LuxSanitizeConfig) | 1.9.1 | Über dieses Property kann das Sanitizing beeinflusst werden. | undefined |
| luxFlex | string | 1.9.1 | Über dieses Property kann das FlexLayout-Verhalten beeinflusst werden.  | 'flex' |
| luxStyle | string | 1.9.1 | Über dieses Property können CSS-Styles gesetzt werden. | '' |
| luxClass | string | 1.9.1 | Über dieses Property können CSS-Klassen gesetzt werden. | '' |

### @ViewChild
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| contentComponent | [LuxHtmlComponent](lux‐html-(v13)) | 1.9.1 | Die Markdown-Daten werden in HTML transformiert und über die LuxHtmlComponent dargestellt. | LuxHtmlComponent |
| contentRef | ElementRef | 1.9.1 | Die Markdown-Daten werden in HTML transformiert und über die LuxHtmlComponent dargestellt. | ElementRef |

## Beispiel

[[/lux-markdown/lux-markdown/assets/example1.png]]

Ts
```
  markdownData = `# Title
## Subtitle
Show doch mal bei der [IHK-GfI](https://www.ihk-gfi.de) vorbei!

### Tabelle
| Name          | Version | Beschreibung      |
| ------------- | ------- | ----------------- |
| import        |         | LuxMarkdownModule |
| selector      | 1.9.1   | lux-markdown      |

### Aufzählung
1. A
1. B
 1. B1
 1. B2
1. C`;
```

Html
```
<lux-card luxTitle="Markdown">
  <lux-icon luxIconName="fab fa-markdown"></lux-icon>
  <lux-card-content>
    <lux-markdown [luxData]="markdownData"></lux-markdown>
  </lux-card-content>
</lux-card>
```
