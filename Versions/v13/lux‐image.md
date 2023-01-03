[[/lux-icon/lux-image/assets/lux-image.png]]

- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxIconModule    |
| selector      | 1.5.11  | lux-image        |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxImageSrc | string | 1.5.11 | Pfad zur Bild-Datei, wenn es eine lokale Datei ist, muss das Bild unter dem Ordner /assets liegen. Beispiel: luxImageSrc="/assets/svgs/beispiel.svg" | undefined |
| luxImageWidth | string | 1.5.11 | Bestimmt die Breite des Bildes, hier können alle (CSS) bekannten Größen eingegeben werden. Beispiel: luxImageWidth="100%", luxImageWidth="10em", luxImageWidth="100px" | '50px' |
| luxImageHeight | boolean | 1.5.11 | Bestimmt die Höhe des Bildes, hier können alle (CSS) bekannten Größen eingegeben werden. Beispiel: luxImageHeight="100%", luxImageHeight="10em", luxImageHeight="100px" | '50px' |
| luxRawSrc | boolean | 1.7.12 | Deaktiviert wenn "true" jegliche Bearbeitung der luxImageSrc durch diese Component. Dadurch sind relativ liegende Image-Links erreichbar (z.B. /fb/test.png). | false |

## Beispiele

### 1. Pixel-Größen
[[/lux-icon/lux-image/assets/example1.png]]

Html
```
<div fxLayout="row" fxLayoutWrap>
  <lux-image luxImageSrc="assets/svg/android.svg" luxImageWidth="10px" luxImageHeight="20px"
             fxFlex="0 0 auto"></lux-image>
  <lux-image luxImageSrc="assets/svg/android.svg" luxImageWidth="40px" luxImageHeight="40px"
             fxFlex="0 0 auto"></lux-image>
  <lux-image luxImageSrc="assets/svg/android.svg" luxImageWidth="80px" luxImageHeight="80px"
             fxFlex="0 0 auto"></lux-image>
  <lux-image luxImageSrc="assets/svg/android.svg" luxImageWidth="100px" luxImageHeight="150px"
             fxFlex="0 0 auto"></lux-image>
  <lux-image luxImageSrc="assets/svg/android.svg" luxImageWidth="200px" luxImageHeight="200px"
             fxFlex="0 0 auto"></lux-image>
</div>
```

### 2. Prozent-Größen
[[/lux-icon/lux-image/assets/example2.png]]

Html
```
<lux-image luxImageSrc="assets/svg/svg2009.svg" luxImageWidth="100%" luxImageHeight="100%"></lux-image>
```

### 3. Raw Source

Html
```
<lux-image [luxRawSrc]="true" luxImageSrc="/fb/myImage.png"></lux-image>

```
