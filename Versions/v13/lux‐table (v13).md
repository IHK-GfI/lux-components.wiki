[[/lux-common/lux-table/assets/lux-table.png]]

- [Overview / API](#overview--api)
- [Components](#components)
- [Beispiele](#beispiele)
- [Zusatzinformationen](#zusatzinformationen)

## Overview / API

### Allgemein

| Name     | Version | Beschreibung    |
| -------- | ------- | --------------- |
| import   |         | LuxCommonModule |
| selector | 1.5.6   | lux-table       |

### @Input

| Name                            | Typ                                   | Version | Beschreibung                                                                                                                                                                                                                                                                                                                                                                                                  | Standard-Wert         |
| ------------------------------- | ------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| luxData                         | any[]                                 | 1.5.6   | Enthält das Array mit den Datensätzen, welche in dieser Tabelle dargestellt werden sollen. Wird von der Komponente zu einem Objekt vom Typ MatTableDataSource umgewandelt. Ab der Version 1.5.9 reagiert die Tabelle auch auf Veränderungen an luxData.                                                                                                                                                       | [ ]                   |
| luxHttpDAO                      | ILuxTableHttpDao                      | 1.5.11  | Alternative zu luxData, welche den asynchronen Abruf von Daten pro Page ermöglicht. Sollte die Funktion loadData(conf: { page: number, pageSize: number, filter?: string, sort?: string, order?: string}: Observable<{totalCount: number, items: any[]}> Das DAO kann das Interface ILuxTableHttpDao implementieren und die Funktion loadData den Rückgabetyp Observable<ILuxTableHttpDaoStructure> besitzen. | undefined             |
| luxColWidthsPercent             | number[]                              | 1.5.6   | Enthält ein Array mit Größenangaben in Prozent für die einzelnen Spalten in der Tabelle.                                                                                                                                                                                                                                                                                                                      | [ ]                   |
| luxShowFilter                   | boolean                               | 1.5.6   | Bestimmt ob das Input-Feld für Filtereingaben dargestellt werden soll oder nicht. Der Filter berücksichtigt alle in der Tabelle bekannten Inhalte und Kopfzeilen.                                                                                                                                                                                                                                             | false                 |
| luxFilterText                   | string                                | 1.5.6   | Bestimmt den Text der als Platzhalter im Filter-Input angezeigt wird.                                                                                                                                                                                                                                                                                                                                         | 'Filter'              |
| luxShowPagination               | boolean                               | 1.5.6   | Bestimmt ob eine Pagination unterhalb der Tabelle angezeigt werden soll oder nicht.                                                                                                                                                                                                                                                                                                                           | false                 |
| luxPageSize                     | number                                | 1.5.6   | Bestimmt die Anzahl an Einträgen, die pro Pagination-Page für die Tabelle angezeigt werden.                                                                                                                                                                                                                                                                                                                   | 10                    |
| luxPageSizeOptions              | number[]                              | 1.5.6   | Enthält das Array mit den vom Anwender auswählbaren Page-Sizes.                                                                                                                                                                                                                                                                                                                                               | [5, 10, 25, 50]       |
| luxClasses                      | ICustomCSSConfig / ICustomCSSConfig[] | 1.5.11  | Enthält ein (optionales) Array mit Objekten vom Typ ICustomCSSConfig, welche eine CSS-Klasse als String sowie eine Funktion mit einer Bedingung beinhalten. (Siehe Beispiel 6)                                                                                                                                                                                                                                | [ ]                   |
| luxMinWidthPx                   | number                                | 1.7.1   | Bestimmt die Minimalbreite der Tabelle in PX, Voraussetzung dafür ist, das luxCalculateProportions den Wert "true" besitzt.                                                                                                                                                                                                                                                                                   | -1                    |
| luxAutoPaginate                 | boolean                               | 1.7.1   | Bestimmt ob die Tabelle automatisch nach 100 Elementen die clientseitige Pagination aktiviert, um so die Ladezeiten zu verbessern und die Belastung durch das Rendern vieler Elemente zu verringern.                                                                                                                                                                                                          | true                  |
| luxMultiSelect                  | boolean                               | 1.7.1   | Bestimmt ob es sich bei dieser Tabelle um eine Multiselect-Tabelle handelt. Wenn ja, erhält jede Zeile eine Checkbox zum Auswählen des jeweiligen Eintrags sowie eine Checkbox zur Auswahl aller Elemente. Die Filterung wird bei luxMultiSelect-Tabellen automatisch aktiviert. Neue Selektionen werden vom EventEmitter luxSelectedChange publik gemacht.                                                   | false                 |
| luxMultiSelectOnlyCheckboxClick | boolean                               | 11.4.0  | Dieses Flag steuert, ob auch ein Klick auf die Zeile die Checkbox aktiviert oder ausschließlich ein Klick auf die Checkbox selbst. Dies kann nützlich sein, wenn die Tabelle auch Formularelemente (z.B. Textfelder) enthält, dann wird nicht bei einem Klick in das Textfeld auch die Checkbox aktiviert. <br><br> Erfordert `luxMultiSelect = true`.                                                        | false                 |
| luxMultiSelectDisabledProperty  | string                                | 11.12.0 | Ein Name für eine Boolean-Property. Der Wert dieser Property eines jeden Zeilenelements bestimmt, ob die zugehörige Checkbox deaktiviert ist. <br><br> Erfordert `luxMultiSelect = true`.                                                                                                                                                                                                                     | undefined             |
| luxHideBorders                  | boolean                               | 1.7.1   | Ermöglicht es, die Borders dieser Tabelle auszublenden. Ansonsten wird die Tabelle wie gehabt aufgebaut und dargestellt.                                                                                                                                                                                                                                                                                      | false                 |
| luxSelected                     | Set<any>                              | 1.7.8   | Ermöglicht es, programmatisch die selektierten Elemente in dieser Tabelle zu setzen. Voraussetzung dafür ist allerdings, dass das Feld luxMultiSelect den Wert true besitzt.                                                                                                                                                                                                                                  | leeres Set            |
| luxCompareWith                  | Function                              | 1.7.8   | Wird von der Tabelle benutzt, um über luxSelected hereingereichte Werte mit den Werten aus der Tabelle zu vergleichen. Kann dazu benutzt werden, Objekte mit identischem Aufbau aber unterschiedlicher Referenz (z.B. weil sie vom Backend gekommen sind) zu vergleichen. Standardmäßig werden nur die Objektreferenzen miteinander verglichen.                                                               | (o1, o2) => o1 === o2 |
| luxPickValue                    | Function                              | 1.7.8   | Kann dazu benutzt werden, spezielle Werte aus jedem Objekt der Tabelle zu lesen und für den Vergleich für die Selektion zu nutzen. Standardmäßig wird das Objekt selbst wieder zurückgegeben.                                                                                                                                                                                                                 | (o) => o              |
| luxPagerDisabled                | boolean                               | 11.4.0  | Gibt an, ob der Pager deaktiviert ist.                                                                                                                                                                                                                                                                                                                                                                        | false                 |
| luxPagerTooltip                 | string                                | 11.4.0  | Tooltipp                                                                                                                                                                                                                                                                                                                                                                                                      | ''                    |

### @Output

| Name                     | Typ                     | Version | Beschreibung                                                                                                                     |
| ------------------------ | ----------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------- |
| luxSelectedChange        | EventEmitter <Set<any>> | 1.7.1   | Wird von Multiselect-Tabellen emittet und enthält ein Set mit allen selektierten Einträgen, die diese Tabelle aktuell besitzt.   |
| luxSelectedAsArrayChange | EventEmitter <any[]>    | 13.1.0  | Wird von Multiselect-Tabellen emittet und enthält ein Array mit allen selektierten Einträgen, die diese Tabelle aktuell besitzt. |

### @ViewChild

| Name            | Typ               | Version | Beschreibung                       |
| --------------- | ----------------- | ------- | ---------------------------------- |
| filterComponent | LuxInputComponent | 1.9.1   | Die Component des Tabellenfilters. |

## Components

### LuxTableColumnComponent

#### Allgemein

| Name     | Version | Beschreibung     |
| -------- | ------- | ---------------- |
| selector | 1.7.1   | lux-table-column |

#### @Input

| Name                   | Typ     | Version  | Beschreibung                                                                                                                                                                                                                                                                                                                                          | Standard-Wert                                                                                                                                                                                         |
| ---------------------- | ------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| luxColumnDef           | string  | 1.7.1    | Enthält den Namen des Attributs welches für die Zellen in dieser Spalte verwendet werden soll. Muss innerhalb des Typs der einzelnen luxData-Objekte vorhanden sein. Beispiel: Bei luxData-Objekten vom Typ user { id, vorname, name } wären die möglichen luxColumnDefs "id", "vorname" und "name".                                                  | undefined                                                                                                                                                                                             |
| luxSortable            | boolean | 1.7.1    | Bestimmt ob diese Spalte auf- bzw. absteigend sortiert werden kann.                                                                                                                                                                                                                                                                                   | false                                                                                                                                                                                                 |
| luxSticky              | boolean | 1.7.1    | Bestimmt ob die Zellen dieser Spalte an der linken oder rechten Seite oder überhaupt nicht fixiert werden. Tritt im Zusammenspiel mit einer Tabelle mit festgelegten Breiten (siehe luxTableContainerWidth und luxTableWidth) in Kraft. Mögliche Werte: 'start', 'end', 'none'                                                                        | 'none'                                                                                                                                                                                                |
| luxResponsiveAt        | string  | string[] | 1.7.1                                                                                                                                                                                                                                                                                                                                                 | Bestimmt in welchen MediaQueries sich die Tabelle responsive verhalten soll. Hier kann ein einzelner Wert oder auch ein String-Array eingetragen werden. Mögliche Werte: 'xs', 'sm', 'md', 'lg', 'gt' | undefined |
| luxResponsiveBehaviour | string  | 1.7.1    | Bestimmt das responsive-Verhalten der Spalte. Hier kann der Name (luxColumnDef) einer anderen Spalte eingetragen werden, dann werden die Inhalte dieser Spalte in die hier angegebene verschoben sobald die MediaQueries aus luxResponsiveAt zutreffen. Alternativ kann auch der Wert 'hide' eingetragen werden, dann wird diese Spalte ausgeblendet. | undefined                                                                                                                                                                                             |

### LuxTableColumnHeaderComponent

#### Allgemein

| Name     | Version | Beschreibung            |
| -------- | ------- | ----------------------- |
| selector | 1.7.1   | lux-table-column-header |

#### ng-content

| Name        | Typ | Version | Beschreibung                                                                                                          | Standard-Wert |
| ----------- | --- | ------- | --------------------------------------------------------------------------------------------------------------------- | ------------- |
| ng-template |     |         | Template, welches für den Header eingesetzt werden muss. Hier kann dann z.B. der Titel für die Spalte gesetzt werden. |               |

### LuxTableColumnContentComponent

#### Allgemein

| Name     | Version | Beschreibung             |
| -------- | ------- | ------------------------ |
| selector | 1.7.1   | lux-table-column-content |

#### ng-content

| Name        | Typ | Version | Beschreibung                                                                                                                                                        | Standard-Wert |
| ----------- | --- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| ng-template |     |         | Template für den Inhalt der einzelnen Zellen dieser Spalte. Es kann direkt an dem template auf die Referenz des jeweiligen Objekts dieser Zelle zugegriffen werden. |               |

### LuxTableColumnContentComponent

#### Allgemein

| Name     | Version | Beschreibung            |
| -------- | ------- | ----------------------- |
| selector | 1.7.1   | lux-table-column-footer |

#### ng-content

| Name        | Typ | Version | Beschreibung                                                                                                                              | Standard-Wert |
| ----------- | --- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| ng-template |     |         | Template, welches für den Footer eingesetzt werden muss. Hier kann dann z.B. eine zusätzliche Beschreibung für die Spalte gesetzt werden. |               |

## Beispiele

### 1. Simple Table

[[/lux-common/lux-table/assets/example1.png]]

Ts

```
dataSource: any[] = [
  {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H'},
  {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He'},
  {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li'},
  {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be'},
  {position: 5, name: 'Boron', weight: 10.811, symbol: 'B'}
];
```

Html

```
<lux-table [luxData]="dataSource">
  <lux-table-column luxColumnDef="position">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="name">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight">
    <lux-table-column-header><ng-template>Gewicht</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
  </lux-table-column>
</lux-table>
```

### 2. Filter

[[/lux-common/lux-table/assets/example2.png]]

Ts

```
dataSource: any[] = [
  {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H'},
  {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He'},
  {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li'},
  {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be'},
  {position: 5, name: 'Boron', weight: 10.811, symbol: 'B'}
];
```

Html

```
<lux-table [luxData]="dataSource" [luxShowFilter]="true">
  <lux-table-column luxColumnDef="position">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="name">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight">
    <lux-table-column-header><ng-template>Gewicht</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
  </lux-table-column>
</lux-table>
```

### 3. Pagination

[[/lux-common/lux-table/assets/example3.png]]

Ts

```
dataSource: any[] = [
  {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H'},
  {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He'},
  {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li'},
  {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be'},
  {position: 5, name: 'Boron', weight: 10.811, symbol: 'B'}
];
```

Html

```
<lux-table [luxData]="dataSource" [luxShowPagination]="true" [luxPageSize]="20" [luxPageSizeOptions]="[5, 10, 20]">
  <lux-table-column luxColumnDef="position">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="name">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight">
    <lux-table-column-header><ng-template>Gewicht</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
  </lux-table-column>
</lux-table>
```

### 4. Sortable

[[/lux-common/lux-table/assets/example4.png]]

Ts

```
dataSource: any[] = [
  {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H'},
  {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He'},
  {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li'},
  {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be'},
  {position: 5, name: 'Boron', weight: 10.811, symbol: 'B'}
];
```

Html

```
<lux-table [luxData]="dataSource">
  <lux-table-column luxColumnDef="position" [luxSortable]="true">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="name" [luxSortable]="true">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight" [luxSortable]="true">
    <lux-table-column-header><ng-template>Gewicht</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol" [luxSortable]="true">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
  </lux-table-column>
</lux-table>
```

### 5. Filter, Pagination, Sortierung und angepassten Spaltenbreiten

[[/lux-common/lux-table/assets/example5.png]]

Ts

```
colWidths = ['10', '50', '20', '20'];

dataSource: any[] = [
  {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H'},
  {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He'},
  {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li'},
  {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be'},
  {position: 5, name: 'Boron', weight: 10.811, symbol: 'B'}
];
```

Html

```
<lux-table [luxData]="dataSource" [luxShowPagination]="true" [luxColWidthsPercent]="colWidths" [luxShowFilter]="true">
  <lux-table-column luxColumnDef="position" [luxSortable]="true">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="name" [luxSortable]="true">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight" [luxSortable]="true">
    <lux-table-column-header><ng-template>Gewicht</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol" [luxSortable]="true">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
  </lux-table-column>
</lux-table>
```

### 6. Custom CSS

[[/lux-common/lux-table/assets/example6.png]]

Ts

```
dataSource: any[] = [
  {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H'},
  {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He'},
  {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li'},
  {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be'},
  {position: 5, name: 'Boron', weight: 10.811, symbol: 'B'}
];

tableCSS: ICustomCSSConfig[] = [
  {
    class: 'demo-pos-until-3', check(element): boolean {
      return element.position < 3
    }
  },
  {
    class: 'demo-weight-above-5', check(element): boolean {
      return element.weight > 5
    }
  }
];
```

SCSS

```
::ng-deep .demo-pos-until-3 {
    background: rgba(46, 84, 125, 0.5);
}
::ng-deep .demo-weight-above-5 {
    background: rgba(209, 174, 194, 0.5);
}
```

Html

```
<lux-table [luxData]="dataSource" [luxClasses]="tableCSS">
  <lux-table-column luxColumnDef="position" [luxSortable]="true">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="name">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight">
    <lux-table-column-header><ng-template>Gewicht</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol" [luxSortable]="true">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
  </lux-table-column>
</lux-table>
```

### 7. Async Data

[[/lux-common/lux-table/assets/example7.png]]

TestHTTPDAO.ts

```
class TestHTTPDAO implements ILuxTableHttpDao {
 
  dataSource: any[] = [
    {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H'},
    {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He'},
    {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li'},
    {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be'},
    {position: 5, name: 'Boron', weight: 10.811, symbol: 'B'},
    {position: 6, name: 'Carbon', weight: 12.0107, symbol: 'C'},
    {position: 7, name: 'Nitrogen', weight: 14.0067, symbol: 'N'},
    {position: 8, name: 'Oxygen', weight: 15.9994, symbol: 'O'},
    {position: 9, name: 'Fluorine', weight: 18.9984, symbol: 'F'},
    {position: 10, name: 'Neon', weight: 20.1797, symbol: 'Ne'},
    {position: 11, name: 'Sodium', weight: 22.9897, symbol: 'Na'},
    {position: 12, name: 'Magnesium', weight: 24.305, symbol: 'Mg'},
    {position: 13, name: 'Aluminum', weight: 26.9815, symbol: 'Al'},
    {position: 14, name: 'Silicon', weight: 28.0855, symbol: 'Si'},
    {position: 15, name: 'Phosphorus', weight: 30.9738, symbol: 'P'},
    {position: 16, name: 'Sulfur', weight: 32.065, symbol: 'S'},
  ];
 
  constructor() {
  }
 
  loadData(conf: { page: number, pageSize: number, filter?: string, sort?: string, order?: string }): Observable<any> {
    // nur ein gemocktes Beispiel
    // bis zum return wuerde das alles hier serverseitig stattfinden
    let start = conf.page * (conf.pageSize * 1);
    let end   = start + (conf.pageSize * 1);
 
    let tempDataSourceFix = this.dataSource.slice(0, this.dataSource.length);
    if (tempDataSourceFix[ 0 ][ conf.sort ]) {
      tempDataSourceFix = tempDataSourceFix.sort((a, b) => {
        if (conf.order === 'asc') {
          return a[ conf.sort ] - b[ conf.sort ];
        } else if (conf.order === 'desc') {
          return b[ conf.sort ] - a[ conf.sort ];
        }
        return 0;
      });
    }
 
    if (conf.filter) {
      conf.filter = conf.filter.toLocaleLowerCase();
      tempDataSourceFix = tempDataSourceFix.filter((el: any) =>
        ('' + el.position).indexOf(conf.filter) > -1 || el.name.toLowerCase().indexOf(conf.filter) > -1 ||
        ('' + el.weight).indexOf(conf.filter) > -1 || el.symbol.toLowerCase().indexOf(conf.filter) > -1);
    }
 
    let result = tempDataSourceFix.slice(start, end);
    return of({items: result, totalCount: tempDataSourceFix.length}).pipe(delay(2000));
  }
}
```

Ts

```
colWidths = ['10', '50', '20', '20'];

httpDAO = new TestHTTPDAO();
```

Html

```
<lux-table [luxShowPagination]="true" [luxColWidthsPercent]="colWidths" [luxShowFilter]="true" luxPageSize="5" [luxHttpDAO]="httpDAO">
  <lux-table-column luxColumnDef="position" [luxSortable]="true">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="name">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight">
    <lux-table-column-header><ng-template>Gewicht</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
  </lux-table-column>
</lux-table>
```

### 8. Multiselect mit deaktivierten Checkboxen

[[/lux-common/lux-table/assets/example8.png]]

Ts

```
mySelected;

dataSource: any[] = [
    {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H', disabled: true},
    {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He', disabled: false},
    {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li', disabled: false},
    {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be', disabled: false},
    {position: 5, name: 'Boron', weight: 10.811, symbol: 'B', disabled: false}
  ];
```

Html

```
<lux-table [luxShowPagination]="true" [luxMultiSelect]="true" luxMultiSelectDisabledProperty="disabled" (luxSelectedChange)="mySelected = $event" [luxData]="dataSource">
  <lux-table-column luxColumnDef="position">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
    <lux-table-column-footer><ng-template>Position Footer</ng-template></lux-table-column-footer>
  </lux-table-column>
  <lux-table-column luxColumnDef="name">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
    <lux-table-column-footer><ng-template>Name Footer</ng-template></lux-table-column-footer>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight">
    <lux-table-column-header>Gewicht</lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
    <lux-table-column-footer><ng-template>Gewicht Footer</ng-template></lux-table-column-footer>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
    <lux-table-column-footer><ng-template>Symbol Footer</ng-template></lux-table-column-footer>
  </lux-table-column>
</lux-table>
```

### 9. Responsive

In der Media-Query "md":
[[/lux-common/lux-table/assets/example9_1.png]]

In der Media-Query "sm":
[[/lux-common/lux-table/assets/example9_2.png]]

Ts

```
dataSource: any[] = [
  {position: 1, name: 'Hydrogen', weight: 1.0079, symbol: 'H'},
  {position: 2, name: 'Helium', weight: 4.0026, symbol: 'He'},
  {position: 3, name: 'Lithium', weight: 6.941, symbol: 'Li'},
  {position: 4, name: 'Beryllium', weight: 9.0122, symbol: 'Be'},
  {position: 5, name: 'Boron', weight: 10.811, symbol: 'B'}
];
```

Html

```
<lux-table [luxData]="dataSource">
  <lux-table-column luxColumnDef="position">
    <lux-table-column-header><ng-template>ID</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.position}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="name" [luxResponsiveAt]="['xs', 'sm']" luxResponsiveBehaviour="weight">
    <lux-table-column-header><ng-template>Name</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.name}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="weight">
    <lux-table-column-header><ng-template>Gewicht</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.weight}}</ng-template></lux-table-column-content>
  </lux-table-column>
  <lux-table-column luxColumnDef="symbol" [luxResponsiveAt]="['xs', 'sm']" luxResponsiveBehaviour="hide">
    <lux-table-column-header><ng-template>Symbol</ng-template></lux-table-column-header>
    <lux-table-column-content><ng-template let-element>{{element.symbol | lowercase}}</ng-template></lux-table-column-content>
  </lux-table-column>
</lux-table>
```

## Zusatzinformationen

### Allgemein

Eine Tabellen-Komponente zur Darstellung von mehreren Datensätzen in einer einfachen und kompakten Darstellung.
Bietet Optionen zum Filtern, der Pagination sowie der Sortierung von Datensätzen an.

Die Zellen der Tabelle werden mithilfe der Komponenten LuxTableColumnComponent, LuxTableColumnHeaderComponent und LuxTableColumnContentComponent erstellt.

IE-11: Bitte beachten, das der IE-11 keine Sticky-Positionierungen erlaubt. Aufgrund der bereits bestehenden Komplexität der Komponente wurde darauf verzichtet speziell für den IE einen Workaround für Sticky Header- und Footer-Elemente zu erstellen.
