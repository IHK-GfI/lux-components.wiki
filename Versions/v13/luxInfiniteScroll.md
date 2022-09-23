- [Overview / API](#overview--api)
- [Beispiele](#beispiele)

## Overview / API
### Allgemein
| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| import        |         | LuxDirectivesModule |
| selector      | 1.1.8   | luxInfiniteScroll   |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxScrollPercent | number | 1.1.8 | Prozentzahl in der Scrollbar, ab der das luxScrolled-Event emitted wird. | 85 |
| luxImmediateCallback | boolean | 1.1.8 | Einstellung ob bei Initiierung ein luxScrolled-Event abgegeben wird. | true |
| luxIsLoading | boolean | 1.5.12 | Teilt der Komponente mit, ob gerade Daten geladen werden. | false |
| luxScrolled | EventEmitter<void> | 1.1.8 | Event, wenn das scrollende Element neue Daten bereitstellen sollte. |  |

## Beispiele

### 1. Mit LUX-List

Ts
```
  list: any[] = [];

  constructor() {
    for(let i = 0; i < 10; i++) {
      this.list.push(`Item #${i}`);
    }
  }

  onScroll() {
    const startIndex = this.list.length;
    for(let i = 0; i < 10; i++) {
      this.list.push(`Item #${ startIndex + i}`);
    }
  }
```

Html
```
<lux-list luxInfiniteScroll [luxScrollPercent]="80" [luxImmediateCallback]="true" (luxScrolled)="onScroll()">
  <lux-list-item [luxTitle]="item" *ngFor="let item of list">
    <lux-list-item-icon>
      <lux-icon luxIconName="fas fa-laptop-code"></lux-icon>
    </lux-list-item-icon>
    <lux-list-item-content>
      Ich bin das {{ item }}.
    </lux-list-item-content>
  </lux-list-item>
</lux-list>
```

### 2. Mit Div-Elementen

Ts
```
  list: any[] = [];

  constructor() {
    for(let i = 0; i < 10; i++) {
      this.list.push(`Item #${i}`);
    }
  }

  onScroll() {
    const startIndex = this.list.length;
    for(let i = 0; i < 10; i++) {
      this.list.push(`Item #${ startIndex + i}`);
    }
  }
```

Html
```
<div style="height: 100%; width: 100%; overflow-y: auto" luxInfiniteScroll [luxScrollPercent]="80"
         [luxImmediateCallback]="false" (luxScrolled)="onScroll()">
    <div style="min-height: 250px;" *ngFor="let item of list">{{ item }}</div>
</div>
```
