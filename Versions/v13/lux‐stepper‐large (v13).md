Desktop:

[[/lux-layout/lux-stepper-large/assets/lux-stepper-large.png]]

Mobile:

[[/lux-layout/lux-stepper-large/assets/lux-stepper-large-mobile1.png]]
[[/lux-layout/lux-stepper-large/assets/lux-stepper-large-mobile2.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Components](#components)
  - [LuxStepperLargeStepComponent](#luxstepperlargestepcomponent)
    - [Allgemein](#allgemein-1)
    - [@Input](#input-1)
  - [@ViewChild](#viewchild)
- [Classes / Interfaces](#classes--interfaces)
  - [LuxVetoState (enum)](#luxvetostate-enum)
  - [ILuxStepperLargeStep](#iluxstepperlargestep)
  - [LuxStepperLargeButtonInfo](#luxstepperlargebuttoninfo)
  - [LuxStepperLargeClickEvent](#luxstepperlargeclickevent)
  - [LuxStepperLargeSelectionEvent](#luxstepperlargeselectionevent)
- [Beispiele](#beispiele)
  - [1. Stepper mit einem Step als ausgelagerte Komponente](#1-stepper-mit-einem-step-als-ausgelagerte-komponente)

## Overview / API

Dieser Stepper ist auch für viele Schritte geeignet.

### Allgemein

| Name          | Version | Beschreibung      |
| ------------- | ------- | ----------------- |
| import        |         | LuxLayoutModule   |
| selector      | 11.8.0  | lux-stepper-large |

### @Input

| Name                    | Typ                       | Version  | Beschreibung | Standard-Wert |
| ----------------------- | ------------------------- | -------- | ------------ | ------------- |
| luxPrevButtonConfig     | LuxStepperLargeButtonInfo | 11.8.0   | Konfigurationsobjekt des Zurück-Buttons.                                                                                                                                                                                                     | LUX_STEPPER_LARGE_DEFAULT_PREV_BTN_CONF |
| luxNextButtonConfig     | LuxStepperLargeButtonInfo | 11.8.0   | Konfigurationsobjekt des Weiter-Buttons.                                                                                                                                                                                                     | LUX_STEPPER_LARGE_DEFAULT_NEXT_BTN_CONF |
| luxFinButtonConfig      | LuxStepperLargeButtonInfo | 11.8.0   | Konfigurationsobjekt des Abschließen-Buttons.                                                                                                                                                                                                | LUX_STEPPER_LARGE_DEFAULT_FIN_BTN_CONF  |
| luxCurrentStepNumber    | number                    | 11.8.0   | Der Index des aktuellen Schritts (0..n). (Two-Way-Binding möglich)                                                                                                                                                                           | 0                                       |
| luxStepValidationActive | boolean                   | 11.12.0  | Über diese Property kann die Validierung der Schritte (de-)aktiviert werden. Wenn die Validierung deaktiviert wird, dann ist er Weiter-Button immer aktiv und nur die Veto-Funktionen können das Navigieren zum nächsten Schritt verhindern. | true                                    |

### @Output

| Name                       | Typ                                           | Version | Beschreibung                                                                                  |
| -------------------------- | --------------------------------------------- | ------- | --------------------------------------------------------------------------------------------- |
| luxStepperFinished         | EventEmitter \<void>                           | 11.8.0  | Das Event wird gefeuert, wenn der Stepper erfolgreich abgeschlossen wurde.                    |
| luxStepChanged             | EventEmitter \<LuxStepperLargeSelectionEvent\> | 11.8.0  | Das Event wird gefeuert, wenn der Schritt gewechselt wird.                                    |
| luxCurrentStepNumberChange | EventEmitter \<number\>                        | 11.8.0  | Das Event wird gefeuert, wenn der Schritt gewechselt wird und ermöglicht das Two-Way-Binding. |

## Components

### LuxStepperLargeStepComponent

Diese Component entspricht einem einzelnen Step im Stepper.

#### Allgemein

| Name          | Version | Beschreibung           |
| ------------- | ------- | ---------------------- |
| selector      | 11.8.0  | lux-stepper-large-step |

#### @Input

| Name         | Typ                                                                | Version | Beschreibung                                                             | Standard-Wert |
| ------------ | ------------------------------------------------------------------ | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| luxTitle     | string                                                             | 11.8.0  | Der Titel des Schritts, wird z.B. in der Navigationsleiste angezeigt.                                                                                                                                                                                                               | ''                                                     |
| luxTouched   | boolean                                                            | 11.8.0  | Gibt an, ob der Schritt bereits besucht wurde.                                                                                                                                                                                                                                      | false                                                  |
| luxCompleted | boolean                                                            | 11.8.0  | Gibt an, ob der Schritt erfolgreich abgeschlossen wurde.                                                                                                                                                                                                                            | false                                                  |
| luxVetoFn    | (clickEvent: LuxStepperLargeClickEvent) => Promise\<LuxVetoState\> | 11.8.0  | Diese Funktion wird aufgerufen, wenn versucht wird, den Schritt zu wechseln. D.h. hier kann zusätzliche Logik (Validierung im Backend,...) ausgeführt werden. Als Rückgabewert liefert das Promise `LuxVetoState.navigationAccepted` oder `LuxVetoState.navigationRejected` zurück. | () => Promise.resolve(LuxVetoState.navigationAccepted) |

### @ViewChild

| Name            | ng-Template-Id | Version  | Typ                | Beschreibung               |
| --------------- | -------------- | -------  | ------------------ | ---------------------------|
| contentTemplate | #content       | 11.8.0   | TemplateRef\<any\> | Enthält den Schrittinhalt. |

## Classes / Interfaces

### LuxVetoState (enum)

| Name               | Wert | Version | Typ         | Beschreibung                                                                                                 |
| ------------------ | ---- |-------  | ----------- | ------------------------------------------------------------------------------------------------------------ |
| navigationAccepted | 0    | 11.8.0  | enum-Wert   | Dieser Wert wird verwendet, wenn zum nächsten Schritt navigiert werden darf. (siehe `luxVetoFn`)             |
| navigationRejected | 1    | 11.8.0  | enum-Wert   | Dieser Wert wird verwendet, wenn _**nicht**_ zum nächsten Schritt navigiert werden darf. (siehe `luxVetoFn`) |

### ILuxStepperLargeStep

| Name            | Typ                                                                     | Version  | Beschreibung                                                             |
| --------------- | ----------------------------------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| luxTitle        | string                                                                  | 11.8.0   | Der Titel des Schritts, wird z.B. in der Navigationsleiste angezeigt.                                                                                                                                                                                                               |
| luxTouched      | boolean                                                                 | 11.8.0   | Gibt an, ob der Schritt bereits besucht wurde.                                                                                                                                                                                                                                      |
| luxCompleted    | boolean                                                                 | 11.8.0   | Gibt an, ob der Schritt erfolgreich abgeschlossen wurde.                                                                                                                                                                                                                            |
| luxDisabled     | boolean                                                                 | 11.10.0  | Gibt an, ob der Schritt erfolgreich abgeschlossen wurde.                                                                                                                                                                                                                            |
| luxVetoFn       | (clickEvent:&nbsp;LuxStepperLargeClickEvent) => Promise\<LuxVetoState\> | 11.8.0   | Diese Funktion wird aufgerufen, wenn versucht wird, den Schritt zu wechseln. D.h. hier kann zusätzliche Logik (Validierung im Backend,...) ausgeführt werden. Als Rückgabewert liefert das Promise `LuxVetoState.navigationAccepted` oder `LuxVetoState.navigationRejected` zurück. |
| contentTemplate | TemplateRef\<any\>                                                      | 11.8.0   | Enthält eine `TemplateRef` auf den Inhalt.                                                                                                                                                                                                                                          |

### LuxStepperLargeButtonInfo

| Name               | Version | Typ                             | Optional | Beschreibung                                                    |
| ------------------ | ------- | ------------------------------- | -------- | --------------------------------------------------------------- |
| label              | 11.8.0  | string                          | ja       | Die Bezeichnung des Buttons.                                    |
| color              | 11.8.0  | Siehe [lux-button](lux‐button-(v13)). | ja       | Siehe [lux-button](lux‐button).                                 |
| iconName           | 11.8.0  | string                          | ja       | Der Iconname.                                                   |
| iconShowRight      | 11.8.0  | boolean                         | ja       | Gibt an, ob das Icon rechts von der Bezeichnung angezeigt wird. |
| alignIconWithLabel | 11.8.0  | boolean                         | ja       | Gibt an, ob das Icon anhand der Bezeichnung ausgerichtet wird.  |

Es gibt die folgenden Konstanten für die Standardkonfigurationen:

- LUX_STEPPER_LARGE_DEFAULT_PREV_BTN_CONF
- LUX_STEPPER_LARGE_DEFAULT_NEXT_BTN_CONF
- LUX_STEPPER_LARGE_DEFAULT_FIN_BTN_CONF

### LuxStepperLargeClickEvent

| Name               | Version  | Typ                                 | Optional | Beschreibung                                                                                |
| ------------------ | -------- | ----------------------------------- | -------- | ------------------------------------------------------------------------------------------- |
| stepper            | 11.8.0   | LuxStepperLargeComponent            | nein     | Die Stepperkomponente.                                                                      |
| newIndex           | 11.8.0   | number                              | nein     | Der neue Index zu dem navigiert wird, wenn kein Veto eingelegt wird. (Siehe `luxVetoFn`).   |
| newStep            | 11.8.0   | ILuxStepperLargeStep                | nein     | Der neue Schritt zu dem navigiert wird, wenn kein Veto eingelegt wird. (Siehe `luxVetoFn`). |
| newStep            | 11.12.0  | LuxStepperLargeClickEventSourceType | nein     | Gibt die Quelle des Events an.                                                              |

### LuxStepperLargeSelectionEvent

| Name               | Version | Typ                             | Optional | Beschreibung                       |
| ------------------ | ------- | ------------------------------- | -------- | -----------------------------------|
| stepper            | 11.8.0  | LuxStepperLargeComponent        | nein     | Die Stepperkomponente.             |
| currentIndex       | 11.8.0  | number                          | nein     | Der Index des aktuellen Schritts.  |
| currentStep        | 11.8.0  | ILuxStepperLargeStep            | nein     | Der aktuelle Schritt.              |
| prevIndex          | 11.8.0  | number                          | nein     | Der Index des vorherigen Schritts. |
| prevStep           | 11.8.0  | ILuxStepperLargeStep            | nein     | Der vorherige Schritt.             |

## Beispiele

### 1. Stepper mit einem Step als ausgelagerte Komponente

[[/lux-layout/lux-stepper-large/assets/example1.png]]

Ts: ExampleComponent

```Typescript
export class ExampleComponent implements OnInit, OnDestroy {
  infoCompleted = false;

  personForm: FormGroup;
  personCompleted = false;

  consentForm: FormGroup;
  consentCompleted = false;

  subscriptions: Subscription[] = [];

  constructor(
    private snackbar: LuxSnackbarService,
    private fb: FormBuilder,
    public dataService: ExampleDataService,
    private router: Router
  ) {}

  onFinish() {
    // In dieser Demo gibt es kein Backend und deshalb wird eine
    // Snackbar angezeigt und die Seite neu geladen, damit sich der
    // Stepper zurücksetzt.
    const snackbarDuration = 5000;

    this.snackbar.open(snackbarDuration, {
      iconName: 'fas fa-info',
      iconSize: '2x',
      iconColor: 'green',
      text: 'Stepper erfolgreich abgeschlossen!'
    });

    setTimeout(() => {
      let currentUrl = this.router.url;
      this.router.routeReuseStrategy.shouldReuseRoute = () => false;
      this.router.onSameUrlNavigation = 'reload';
      this.router.navigate([currentUrl]);
    }, snackbarDuration);
  }

  ngOnInit() {
    this.personForm = this.fb.group({
      givenName: ['', Validators.required],
      familyName: ['', Validators.required]
    });

    this.subscriptions.push(
      this.personForm.statusChanges.subscribe(() => {
        this.personCompleted = this.personForm.valid;

        if (this.personCompleted) {
          this.dataService.data.person = this.personForm.value;
        }
      })
    );

    this.consentForm = this.fb.group({
      consent: ['', Validators.required]
    });

    this.subscriptions.push(
      this.consentForm.statusChanges.subscribe(() => {
        this.consentCompleted = this.consentForm.valid;

        if (this.consentCompleted) {
          this.dataService.consent = this.consentForm.value;
        }
      })
    );

    // Damit der Schritt nicht direkt seinen Fertig-Haken anzeigt,
    // wurde hier eine kleine Verzögerung eingebaut.
    setTimeout(() => {
      this.infoCompleted = true;
    }, 3000);
  }

  ngOnDestroy() {
    this.subscriptions.forEach((subscription) => subscription.unsubscribe());
  }
}
```

Html: ExampleComponent

```Html
<div class="app-stepper-large-container">
  <lux-stepper-large (luxStepperFinished)="onFinish()">
    <lux-stepper-large-step luxTitle="Allgemeine Information" [luxCompleted]="infoCompleted">
      <h2 class="example-lux-stepper-large-h2">Allgemeine Information</h2>
      <p>
        Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam
        erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus
        est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut
        labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd
        gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
      </p>
      <p>
        Duis autem vel eum iriure dolor in hendrerit in vulputate velit esse molestie consequat, vel illum dolore eu feugiat nulla facilisis
        at vero eros et accumsan et iusto odio dignissim qui blandit praesent luptatum zzril delenit augue duis dolore te feugait nulla
        facilisi. Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna
        aliquam erat volutpat.
      </p>
      <p>Nach 3 Sekunden wird der Weiter-Button aktiviert.</p>
    </lux-stepper-large-step>

    <lux-stepper-large-step luxTitle="Angaben zur Person" [formGroup]="personForm" [luxCompleted]="personCompleted">
      <h2 class="example-lux-stepper-large-h2">Angaben zur Person</h2>
      <p>
        Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam
        erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus
        est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut
        labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd
        gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
      </p>
      <p>
        Duis autem vel eum iriure dolor in hendrerit in vulputate velit esse molestie consequat, vel illum dolore eu feugiat nulla facilisis
        at vero eros et accumsan et iusto odio dignissim qui blandit praesent luptatum zzril delenit augue duis dolore te feugait nulla
        facilisi. Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna
        aliquam erat volutpat.
      </p>
      <lux-layout-form-row>
        <lux-input luxLabel="Vorname" luxName="given-name" luxControlBinding="givenName" *luxLayoutRowItem="{}"></lux-input>
        <lux-input luxLabel="Nachname" luxName="family-name" luxControlBinding="familyName" *luxLayoutRowItem="{}"></lux-input>
      </lux-layout-form-row>
    </lux-stepper-large-step>

    <app-example-step></app-example-step>

    <lux-stepper-large-step luxTitle="Einwilligung" [formGroup]="consentForm" [luxCompleted]="consentCompleted">
      <h2>Einwilligung</h2>
      <p>
        Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam
        erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus
        est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut
        labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd
        gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
      </p>
      <p>
        Duis autem vel eum iriure dolor in hendrerit in vulputate velit esse molestie consequat, vel illum dolore eu feugiat nulla facilisis
        at vero eros et accumsan et iusto odio dignissim qui blandit praesent luptatum zzril delenit augue duis dolore te feugait nulla
        facilisi. Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna
        aliquam erat volutpat.
      </p>
      <lux-toggle luxLabel="Hier mit stimme ich den Bedingungen zu" luxControlBinding="consent"></lux-toggle>
    </lux-stepper-large-step>
    <lux-stepper-large-step luxTitle="Zusammenfassung" [luxCompleted]="true">
      <h2>Zusammenfassung</h2>
      <p>
        Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam
        erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus
        est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut
        labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd
        gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
      </p>
      <p>In dieser Demo werden die Daten einfach ausgegeben:</p>
      <pre>{{ dataService.data | json }}</pre>
    </lux-stepper-large-step>
  </lux-stepper-large>
</div>
```

Scss: ExampleComponent

```Scss
.app-stepper-large-container {
  margin: 10px;
  overflow: hidden;
  height: calc(100% - 20px);
  box-shadow: 0px 2px 1px -1px rgba(0, 0, 0, 0.2), 0px 1px 1px 0px rgba(0, 0, 0, 0.14), 0px 1px 3px 0px rgba(0, 0, 0, 0.60);
}

lux-stepper-large {
  background-color: var(--lux-theme-app-data-bg);
}
```

TS: ExampleDataService

```Typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class ExampleDataService {
  data = { person: { givenName: '', familyName: '' }, address: { street: '', number: '', city: '' } };
  consent = false;

  constructor() {}
}
```

TS: ExampleStepComponent

```Typescript
@Component({
  selector: 'app-example-step',
  templateUrl: './example-step.component.html',
  providers: [{ provide: LuxStepperLargeStepComponent, useExisting: ExampleStepComponent }]
})
export class ExampleStepComponent extends LuxStepperLargeStepComponent implements OnInit, OnDestroy {
  initVetoMessage = true;
  showVetoMessage = false;
  messages: ILuxMessage[] = [
    {
      text: 'Beim ersten Klick auf den Weiter-Button wird in dieser Demo ein Veto simuliert.',
      iconName: 'fas fa-exclamation-circle',
      color: LuxBackgroundColorsEnum.red
    }
  ];

  form: FormGroup;

  subscriptions: Subscription[] = [];

  constructor(private fb: FormBuilder, public dataService: ExampleDataService) {
    super();
  }

  ngOnInit(): void {
    this.luxTitle = 'Angaben zur Adresse';
    this.luxVetoFn = this.createVetoPromise;

    this.form = this.fb.group({
      street: ['', Validators.required],
      number: ['', Validators.required],
      city: ['', Validators.required]
    });

    this.luxCompleted = this.form.valid;

    this.subscriptions.push(
      this.form.statusChanges.subscribe(() => {
        this.luxCompleted = this.form.valid;
      })
    );
  }

  createVetoPromise(event: LuxStepperLargeClickEvent): Promise<LuxVetoState> {
    const component = this;

    return new Promise(function (resolve, reject) {
      // Hier kann man prüfen, ob der Step valide ist. Auch das Backend
      // kann aufgerufen werden. Für die Demo gibt es aber kein Backend,
      // deshalb wird hier die setTimeout-Methode verwendet.
      // Hier kann man:
      // - Die Daten des Steps validieren.
      // - Die Daten aus dem Step in seine Datenstruktur übertragen.
      // - Über die resolve-Methode zurückmelden, ob zum nächsten Schritt navigiert werden darf.
      setTimeout(() => {
        // Prüfen, ob das Formular valide ist.
        if (component.form.valid) {
          // Hier werden die Daten aus dem Formular in den Datenservice übertragen.
          component.dataService.data.address = component.form.value;

          // Als letztes wird der Step als valide gekennzeichnet.
          component.luxCompleted = true;
        } else {
          // Das Formular ist noch nicht valide und deswegen wird der Step
          // als noch nicht fertig gekennzeichnet.
          component.luxCompleted = false;
        }

        if (component.initVetoMessage) {
          component.showVetoMessage = true;
          component.initVetoMessage = false;

          resolve(LuxVetoState.navigationRejected);
        } else {
          resolve(component.luxCompleted ? LuxVetoState.navigationAccepted : LuxVetoState.navigationRejected);
        }
      }, 250);
    });
  }

  hideVetoMessage() {
    this.showVetoMessage = false;
  }

  ngOnDestroy() {
    this.subscriptions.forEach((subscription) => subscription.unsubscribe());
  }
}
```

Html: ExampleStepComponent

```Html
<ng-template #content>
  <ng-container [formGroup]="form">
    <h2>Angaben zur Adresse</h2>
    <p>
      Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam
      erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus
      est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut
      labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd
      gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
    </p>
    <lux-layout-form-row>
      <lux-input luxLabel="Straße" luxName="street" luxControlBinding="street" *luxLayoutRowItem="{}"></lux-input>
      <lux-input luxLabel="Nummer" luxName="streetnumber" luxControlBinding="number" *luxLayoutRowItem="{}"></lux-input>
      <div *luxLayoutRowItem="{ empty: true }"></div>
    </lux-layout-form-row>
    <lux-layout-form-row>
      <lux-input luxLabel="Stadt" luxName="city" luxControlBinding="city" *luxLayoutRowItem="{}"></lux-input>
      <div *luxLayoutRowItem="{ empty: true }"></div>
      <div *luxLayoutRowItem="{ empty: true }"></div>
    </lux-layout-form-row>

    <lux-message-box [luxMessages]="messages" *ngIf="showVetoMessage" (luxMessageBoxClosed)="hideVetoMessage()"></lux-message-box>
  </ng-container>
</ng-template>

```
