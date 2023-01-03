Filter (aufgeklappt):

[[/lux-filter-form/lux-filter-form/assets/lux-filter-form1.png]]

Filter (zugeklappt):

[[/lux-filter-form/lux-filter-form/assets/lux-filter-form2.png]]


- [Overview / API](#overview--api)
- [Components](#components)
- [Classes / Services](#classes--services)
- [Beispiel](#beispiel)

## Overview / API  
### Allgemein
| Name          | Version | Beschreibung         |
| ------------- | ------- | -------------------- |
| import        |         | LuxFilterModule      |
| selector      | 10.3.0   | lux-filter-form      |

### @Input
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxTitle | string | 10.3.0 | Titel des Filters | 'Filter' |
| luxButtonRaised | boolean | 10.3.0 | Gibt an, ob die Filter-Buttons hervorgehoben dargestellt werden. | false |
| luxButtonFilterLabel | string | 10.3.0 | Bezeichnung des Filter-Buttons. | 'Filtern' |
| luxButtonResetLabel | string | 10.3.0 | Bezeichnung des Reset-Buttons. | 'Zurücksetzen' |
| luxButtonSaveLabel | string | 10.3.0 | Bezeichnung des Speichern-Buttons. | 'Speichen...' |
| luxButtonLoadLabel | string | 10.3.0 | Bezeichnung des Laden-Buttons. | 'Laden...' |
| luxDefaultFilterMessage | string | 10.3.0 | Die Standardfilternachricht wird angezeigt, wenn der Filter unverändert ist.  | 'Es wird nach den Standardeinstellungen gefiltert.' |
| luxShowChips | boolean | 10.3.0 | Gibt an, ob die Filterwerte im eingeklappten Zustand als Chips dargestellt werden. | true |
| luxStoredFilters | LuxFilter[] | 10.3.0 | Ein Array mit den vorhandenen Filtern | [] |
| luxFilterExpanded | boolean | 10.3.0 | Gibt an, ob der Filter auf-/zugeklappt dargestellt wird. | false |
| luxFilterValues | Object | 10.3.0 | Die aktuellen Filterwerte als JSON-Objekt.  | {} |
| luxButtonFilterColor | String | 11.2.0 | Farbe ('primary', 'accent', 'warn', 'default') | 'primary' |
| luxButtonDialogSave | String | 11.2.0 | Farbe ('primary', 'accent', 'warn', 'default') | 'primary' |
| luxButtonDialogCancel | String | 11.2.0 | Farbe ('primary', 'accent', 'warn', 'default') | 'default' |
| luxButtonDialogLoad | String | 11.2.0 | Farbe ('primary', 'accent', 'warn', 'default') | 'primary' |
| luxButtonDialogDelete | String | 11.2.0 | Farbe ('primary', 'accent', 'warn', 'default') | 'warn' |
| luxButtonDialogClose | String | 11.2.0 | Farbe ('primary', 'accent', 'warn', 'default') | 'default' |
| luxDisableShortcut | boolean | 11.14.0 | Property, die das Tastaturkürzel für das Auslösen des Filters unterdrückt. | 'false' |

### @Output
| Name | Typ | Version | Beschreibung | Standard-Wert | 
| ---- | --- | ------- | ------------ | ------------- |
| luxOnFilter | EventEmitter <string> | 10.3.0 | Output-Event welches ausgelöst wird, wenn der Filter-Button gedrückt wird. Als Daten werden die Filterwerte übergeben. |  |
| luxOnSave | EventEmitter <LuxFilter> | 10.3.0 | Output-Event welches ausgelöst wird, wenn ein neuer Filter gespeichert wird. |  |
| luxOnLoad | EventEmitter <string> | 10.3.0 | Output-Event welches ausgelöst wird, wenn ein Filter geladen werden soll. |  |
| luxOnDelete | EventEmitter <LuxFilter> | 10.3.0 | Output-Event welches ausgelöst wird, wenn ein Filter gelöscht werden soll. |  |
| luxOnReset | EventEmitter <void> | 10.3.0 | Output-Event welches ausgelöst wird, wenn der aktuelle Filter zurückgesetzt werden soll. |  |
| luxFilterExpandedChange | EventEmitter <boolean> | 10.3.0 | Output-Event welches ausgelöst wird, wenn der Filter ein-/ausgeklappt wird. |  |

## Components
### LuxFilterSaveDialogComponent
Ein LuxFilterSaveDialogComponent bietet ein Eingabefeld für den Filternamen, einen Speichern-Button und einen Abbrechen-Button.

#### Allgemein
| Name          | Version | Beschreibung           |
| ------------- | ------- | ---------------------- |
| selector      | 10.3.0   | lux-filter-save-dialog |

### LuxFilterLoadDialogComponent
Ein LuxFilterLoadDialogComponent zeigt die vorhandenen Filter an und bietet eine Möglichkeit, einen Filter auszuwählen.

#### Allgemein
| Name          | Version | Beschreibung           |
| ------------- | ------- | ---------------------- |
| selector      | 10.3.0   | lux-filter-load-dialog |

### LuxFilterItemDirective
Über die LuxFilterItemDirective werden die Filteritems bestimmt.

#### Allgemein
| Name          | Version | Beschreibung   |
| ------------- | ------- | ---------------|
| selector      | 10.3.0   | luxFilterItem  |

## Classes / Services
### LuxFilter
| Name | Typ | Version | Beschreibung | 
| ---- | --- | ------- | ------------ |
| id? | string | 10.3.0   | Eine Id. |
| name | string | 10.3.0   | Ein eindeutiger Filtername. |
| data | string | 10.3.0   | Die Filterwerte im JSON-Format. |

### LuxFilterItem
| Name | Typ | Version | Beschreibung | 
| ---- | --- | ------- | ------------ |
| label | string | 10.3.0 | Eine Bezeichnung (z.B. Land). |
| binding | string | 10.3.0 | Ein Binding (z.B. country). |
| component | LuxFormComponentBase | 10.3.0 | Die Formularkomponete (z.B. lux-input). |
| value | any | 10.3.0 | Der Wert. |
| defaultValues | any[] | 10.3.0 | Die Defaultwerte. |
| color | 'primary', 'accent', 'warn', undefined | 10.3.0 | Eine Farbe. |
| disabled | boolean | 10.3.0 | Gibt an, ob das Filteritem deaktiviert ist. |
| hidden | boolean | 10.3.0 | Gibt an, ob das Filteritem ausgeblendet ist. |
| renderFn | (filter: LuxFilterItem, value: any) => string | 10.3.0 | Die Render-Funktion liefert die Bezeichnung für den Filterwert als Chip. |

## Beispiel

[[/lux-filter-form/lux-filter-form/assets/example1_1.png]]

[[/lux-filter-form/lux-filter-form/assets/example1_2.png]]

[[/lux-filter-form/lux-filter-form/assets/example1_3.png]]

Ts
```
@ViewChild(LuxFilterFormComponent) filterComponent: LuxFilterFormComponent;

  autoCompleteOptions: any[] = [
    { label: 'Auto A', value: 'a' },
    { label: 'Auto B', value: 'b' },
    { label: 'Auto C', value: 'c' }
  ];

  singleSelectOptions: any[] = [
    { label: 'Single 4711', value: '4711' },
    { label: 'Single 4712', value: '4712' },
    { label: 'Single 4713', value: '4713' }
  ];

  multiSelectOptions: any[] = [
    { label: 'Multi 1', value: 1 },
    { label: 'Multi 2', value: 2 },
    { label: 'Multi 3', value: 3 }
  ];

  initFilter: any = { input: 'aaa' };
  currentFilter: any = this.initFilter;

  expanded = false;
  showFilterChips = true;

  storedFilters = [];

  mediaQuerySubscription: Subscription;

  inputDisabled = false;
  inputHidden = false;
  autoCompleteDisabled = false;
  autoCompleteHidden = false;
  datepickerDisabled = false;
  datepickerHidden = false;
  singleSelectDisabled = false;
  singleSelectHidden = false;
  multiSelectDisabled = false;
  multiSelectHidden = false;
  toggleSelectDisabled = false;
  toggleSelectHidden = false;

  constructor(private mediaQuery: LuxMediaQueryObserverService) {}

  ngOnInit(): void {
    this.mediaQuerySubscription = this.mediaQuery.getMediaQueryChangedAsObservable().subscribe(() => {
      if (this.mediaQuery.isSmallerOrEqual('xs')) {
        this.showFilterChips = false;
      } else {
        this.showFilterChips = true;
      }
    });
  }

  ngOnDestroy(): void {
    this.mediaQuerySubscription.unsubscribe();
  }

  compareValueFn = (o1: any, o2: any) => {
    return o1.value === o2.value;
  };

  renderToggleFn(filterItem: LuxFilterItem, value: any) {
    return value ? 'aktiviert' : 'deaktiviert';
  }

  onFilter(filter: any) {
    this.currentFilter = filter;
    console.log('Please filter...', filter);
  }

  onSave(filter: LuxFilter) {
    this.saveFilter(filter);
  }

  onDelete(filter: LuxFilter) {
    console.log('Filter deleted.', filter);
  }

  onReset() {
    console.log('Filter reset.');
  }

  onLoad(filterName: string) {
    this.initFilter = this.loadFilter(filterName);
  }

  private saveFilter(filter: LuxFilter) {
    // Hier müssten die Filtereinstellungen (z.B. in die Datenbank) geschrieben werden.
    this.storedFilters.push(filter);
    console.log('Filter saved.', filter);
  }

  private loadFilter(filterName: string) {
    // Hier müssten die Filtereinstellungen (z.B. aus der Datenbank) gelesen und zurückgeliefert werden.
    return JSON.parse(JSON.stringify(this.storedFilters.find(filter => filter.name === filterName).data));
  }
```

Html (mit lux-layout-form-row)
```
 <lux-filter-form
      fxFlex="1 1 auto"
      (luxOnFilter)="onFilter($event)"
      [(luxFilterExpanded)]="expanded"
      [luxFilterValues]="initFilter"
      (luxOnSave)="onSave($event)"
      (luxOnLoad)="onLoad($event)"
      (luxOnReset)="onReset()"
      (luxOnDelete)="onDelete($event)"
      [luxShowChips]="showFilterChips"
      [luxStoredFilters]="storedFilters"
      class="lux-ml-1 lux-mr-1 lux-mb-3"
    >
      <lux-layout-form-row luxWrapAt="md">
        <lux-input
          luxLabel="Input"
          luxName="filter_input"
          luxAutocomplete="off"
          luxControlBinding="input"
          [luxFilterDisabled]="inputDisabled"
          [luxFilterHidden]="inputHidden"
          luxFilterItem
          *luxLayoutRowItem="{}"
        ></lux-input>
        <lux-autocomplete
          luxLabel="Autocomplete"
          luxName="filter_autocomplete"
          [luxOptions]="autoCompleteOptions"
          luxControlBinding="autocomplete"
          [luxFilterDisabled]="autoCompleteDisabled"
          [luxFilterHidden]="autoCompleteHidden"
          luxFilterItem
          *luxLayoutRowItem="{}"
        ></lux-autocomplete>
      </lux-layout-form-row>
      <lux-layout-form-row>
        <lux-datepicker
          luxLabel="Datepicker"
          luxName="filter_datepicker"
          luxControlBinding="datepicker"
          [luxFilterDisabled]="datepickerDisabled"
          [luxFilterHidden]="datepickerHidden"
          luxFilterItem
          *luxLayoutRowItem="{}"
        ></lux-datepicker>
        <lux-select
          luxLabel="Single-Select"
          luxControlBinding="singleSelect"
          luxOptionLabelProp="label"
          [luxMultiple]="false"
          [luxOptions]="singleSelectOptions"
          [luxCompareWith]="compareValueFn"
          [luxFilterDisabled]="singleSelectDisabled"
          [luxFilterHidden]="singleSelectHidden"
          luxFilterColor="accent"
          luxFilterItem
          *luxLayoutRowItem="{}"
        ></lux-select>
      </lux-layout-form-row>
      <lux-layout-form-row>
        <lux-select
          luxLabel="Multi-Select"
          luxControlBinding="multiSelect"
          luxOptionLabelProp="label"
          [luxMultiple]="true"
          [luxOptions]="multiSelectOptions"
          [luxCompareWith]="compareValueFn"
          [luxFilterDisabled]="multiSelectDisabled"
          [luxFilterHidden]="multiSelectHidden"
          luxFilterColor="accent"
          luxFilterItem
          *luxLayoutRowItem="{}"
        ></lux-select>
        <lux-toggle
          luxLabel="Toggle"
          luxName="filter_toggle"
          luxControlBinding="toggle"
          [luxFilterRenderFn]="renderToggleFn"
          [luxFilterDisabled]="toggleSelectDisabled"
          [luxFilterHidden]="toggleSelectHidden"
          luxFilterColor="warn"
          luxFilterItem
          *luxLayoutRowItem="{}"
        ></lux-toggle>
      </lux-layout-form-row>
    </lux-filter-form>
```

Html (ohne lux-layout-form-row)
```
<lux-filter-form
        fxFlex="1 1 auto"
        (luxOnFilter)="onFilter($event)"
        [(luxFilterExpanded)]="expanded"
        [luxFilterValues]="initFilter"
        (luxOnSave)="onSave($event)"
        (luxOnLoad)="onLoad($event)"
        (luxOnReset)="onReset()"
        (luxOnDelete)="onDelete($event)"
        [luxShowChips]="showFilterChips"
        [luxStoredFilters]="storedFilters"
        class="lux-ml-1 lux-mr-1 lux-mb-3"
      >
        <div
          fxLayout="row wrap"
          fxLayoutGap="12px grid"
          fxLayout.xs="column"
          fxLayoutGap.xs="0px"
          fxLayout.md="column"
          fxLayoutGap.md="0px"
        >
          <lux-input
            fxFlex="1 1 calc(33% - 12px)"
            fxFlex.xs="1 1 auto"
            fxFlex.md="1 1 auto"
            luxLabel="Input"
            luxName="filter_input"
            luxAutocomplete="off"
            luxControlBinding="input"
            [luxFilterDisabled]="inputDisabled"
            [luxFilterHidden]="inputHidden"
            luxFilterItem
          ></lux-input>
          <lux-autocomplete
            fxFlex="1 1 calc(33% - 12px)"
            fxFlex.xs="1 1 auto"
            fxFlex.md="1 1 auto"
            luxLabel="Autocomplete"
            luxName="filter_autocomplete"
            [luxOptions]="autoCompleteOptions"
            luxControlBinding="autocomplete"
            [luxFilterDisabled]="autoCompleteDisabled"
            [luxFilterHidden]="autoCompleteHidden"
            luxFilterItem
          ></lux-autocomplete>
          <lux-datepicker
            fxFlex="1 1 calc(33% - 12px)"
            fxFlex.xs="1 1 auto"
            fxFlex.md="1 1 auto"
            luxLabel="Datepicker"
            luxName="filter_datepicker"
            luxControlBinding="datepicker"
            [luxFilterDisabled]="datepickerDisabled"
            [luxFilterHidden]="datepickerHidden"
            luxFilterItem
          ></lux-datepicker>
          <lux-select
            fxFlex="1 1 calc(33% - 12px)"
            fxFlex.xs="1 1 auto"
            fxFlex.md="1 1 auto"
            luxLabel="Single-Select"
            luxControlBinding="singleSelect"
            luxOptionLabelProp="label"
            [luxMultiple]="false"
            [luxOptions]="singleSelectOptions"
            [luxCompareWith]="compareValueFn"
            [luxFilterDisabled]="singleSelectDisabled"
            [luxFilterHidden]="singleSelectHidden"
            luxFilterColor="accent"
            luxFilterItem
          ></lux-select>
          <lux-select
            fxFlex="1 1 calc(33% - 12px)"
            fxFlex.xs="1 1 auto"
            fxFlex.md="1 1 auto"
            luxLabel="Multi-Select"
            luxControlBinding="multiSelect"
            luxOptionLabelProp="label"
            [luxMultiple]="true"
            [luxOptions]="multiSelectOptions"
            [luxCompareWith]="compareValueFn"
            [luxFilterDisabled]="multiSelectDisabled"
            [luxFilterHidden]="multiSelectHidden"
            luxFilterColor="accent"
            luxFilterItem
          ></lux-select>
          <lux-toggle
            fxFlex="1 1 calc(33% - 12px)"
            fxFlex.xs="1 1 auto"
            fxFlex.md="1 1 auto"
            luxLabel="Toggle"
            luxName="filter_toggle"
            luxControlBinding="toggle"
            [luxFilterRenderFn]="renderToggleFn"
            [luxFilterDisabled]="toggleSelectDisabled"
            [luxFilterHidden]="toggleSelectHidden"
            luxFilterColor="warn"
            luxFilterItem
          ></lux-toggle>
        </div>
      </lux-filter-form>
```

JSON
```
{
  "input": "Lorem ipsum",
  "autocomplete": {
    "label": "Auto A",
    "value": "a"
  },
  "datepicker": "2020-09-09T00:00:00.000Z",
  "singleSelect": {
    "label": "Single 4711",
    "value": "4711"
  },
  "multiSelect": [
    {
      "label": "Multi 1",
      "value": 1
    },
    {
      "label": "Multi 2",
      "value": 2
    }
  ],
  "toggle": true
}

```
