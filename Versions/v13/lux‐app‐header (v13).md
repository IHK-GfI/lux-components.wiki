[[/lux-layout/lux-app-header/assets/lux-app-header.png]]

- [Overview / API](#overview--api)
  - [Allgemein](#allgemein)
  - [@Input](#input)
  - [@Output](#output)
- [Components](#components)
  - [LuxLangSelectComponent](#luxlangselectcomponent)
    - [Allgemein](#allgemein-1)
    - [@Input](#input-1)
  - [LuxSideNavComponent](#luxsidenavcomponent)
    - [Allgemein](#allgemein-2)
    - [@Input](#input-2)
    - [@Output](#output-1)
  - [LuxSideNavItemComponent](#luxsidenavitemcomponent)
    - [Allgemein](#allgemein-3)
    - [@Input](#input-3)
    - [@Output](#output-2)
    - [ng-content](#ng-content)
  - [LuxSideNavHeaderComponent](#luxsidenavheadercomponent)
  - [LuxSideNavFooterComponent](#luxsidenavfootercomponent)
  - [LuxAppHeaderRightNavComponent](#luxappheaderrightnavcomponent)
  - [LuxAppHeaderActionNavComponent](#luxappheaderactionnavcomponent)
    - [@Input](#input-4)
- [Beispiele](#beispiele)
  - [1. Menü links und rechts](#1-menü-links-und-rechts)
  - [2. Actionmenü mit individueller Komponente (IHK-Selektor)](#2-actionmenü-mit-individueller-komponente-ihk-selektor)
  - [3. Erweiterbares Menü](#3-erweiterbares-menü)

## Overview / API

### Allgemein

Komponente zur Darstellung des Applikationsheaders. Hier können ein seitliches Menü sowie ein aufklappbares Menü auf der rechten Seite definiert werden.

!!! Bitte darauf achten, dass kein Parent-Element des Headers einen niedrigen z-index-Wert setzt, da ansonsten das seitliche Menü nicht mehr korrekt über den anderen Elementen liegt und der Overlay ebenfalls fehlerhaft ist.

| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| import        |         | LuxLayoutModule  |
| selector      | 1.1.1   | lux-app-header   |

### @Input

| Name | Typ | Version | Beschreibung | Standard-Wert | ng-content |
| ---- | --- | ------- | ------------ | ------------- | ---------- |
| luxAppTitle | string | 1.1.1 | Applikationstitel (z.B. LUX Components) | undefined |
| luxAppTitleShort | string | 1.5.6 | Applikationstitel in kurz (wird für Mobilansichten verwendet) | undefined |
| luxUserName | string | 1.1.1 | Benutzername (z.B. Max Mustermann) | undefined |
| luxIconName | string | 1.7.17 | Name des Font-Awesome oder Material Icons.   Das Icon wird ausschließlich angezeigt, wenn keine LUX-SIDE-NAV (das Appmenü) verwendet wird.  | undefined |
| luxImageSrc | string | 1.9.2 | Quelle des Bildes (z.B. assets/images/example.svg). Das Icon wird ausschließlich angezeigt, wenn keine LUX-SIDE-NAV (das Appmenü) verwendet wird.  | undefined |
| luxImageHeight | string | 1.9.2 | Über diese Property kann die Höhe des Bildes (siehe luxImageSrc) beeinflusst werden.  | '55px' |
| luxAriaRoleHeaderLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für das Attribute "role" mit dem Wert "banner". Wenn man den Wert auf '' setzt, wird kein Attribute "role" gesetzt. | 'Kopfbereich / Menübereich' |
| luxAriaAppMenuButtonLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für den Appmenübutton. | 'Anwendungsmenü / Navigation' |
| luxAriaUserMenuButtonLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für den Benutzermenübutton. | 'BenutzBenutzermenü / Navigationermenü' |
| luxAriaTitleIconLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für das Titelicon (nur wenn ein Link hinterlegt ist). Wenn der Link zur Hauptseite führt, könnte man den Wert auch auf 'Titelicon / Zur Hauptseite wechseln' ändern. | 'Titelicon' |
| luxAriaTitleImageLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für das Titelimage (nur wenn ein Link hinterlegt ist). Wenn der Link zur Hauptseite führt, könnte man den Wert auch auf 'Titelimage / Zur Hauptseite wechseln' ändern. | 'Titelbild' |
| luxAriaTitleLinkLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für Apptitel (nur wenn ein Link hinterlegt ist). Wenn der Link zur Hauptseite führt, könnte man den Wert auch auf 'LUX Components / Zur Hauptseite wechseln' ändern. | Wert aus luxAppTitle |
| luxLocaleSupported | string[] | 11.0.0 | Array mit den unterstützten Sprachen. Die Sprachauswahl wird erst im App-Header angezeigt, wenn mindestens 2 Sprachen angegeben wurden. | ['de'] |
| luxLocaleBaseHref | string | 11.0.0 | Der BaseHref, wie z.B. '/subdomain/' | '' |

### @Output

| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| luxClicked | EventEmitter<any> | 1.9.3 | Event, welches beim Klick auf den App-Titel, das App-Icon (falls vorhanden) oder das App-Image (falls vorhanden) ausgelöst wird.  |  |

## Components

### LuxLangSelectComponent

Die Sprachauswahl aus dem LUX-App-Header kann auch als eigenständige Komponente eingesetzt werden.

#### Allgemein

| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 11.0.0   | lux-lang-select |

#### @Input

| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| luxLocaleSupported | string[] | 11.0.0 | Array mit den unterstützten Sprachen. | ['de'] |
| luxLocaleBaseHref | string | 11.0.0 | Der BaseHref, wie z.B. '/subdomain/' | '' |

### LuxSideNavComponent

#### Allgemein

| Name          | Version | Beschreibung     |
| ------------- | ------- | ---------------- |
| selector      | 1.7.3   | lux-side-nav     |

#### @Input

| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| luxDashboardLink | string | 1.7.3 | Link zum Dashboard. Kann auf externe Seiten, aber auch auf andere Routen innerhalb der Applikation verweisen. Für Routen in der Applikation den Link mit einem Slash ( / ) beginnen. | undefined |
| luxDashboardLinkTitle | string | 1.7.3 | Titel für den Menüeintrag des Dashboardlinks. | LUX Dashboard |
| luxOpenLinkBlank | boolean | 1.7.3 | Öffnet den Link (vorausgesetzt es handelt sich um einen Link der nicht innerhalb der Applikation navigiert) in einem neuen Browser-Tab. | true |
| luxAriaRoleNavigationLabel | string | 10.4.0 | Aria-Label (z.B. für Screenreader) für das Attribute "role" mit dem Wert "navigation". Wenn man den Wert auf '' setzt, wird kein Attribute "role" gesetzt. | 'Anwendungsmenü / Navigation' |

#### @Output

| Name | Typ | Version | Beschreibung |
| ---- | --- | ------- | ------------ |
| luxSideNavExpandedChange | EventEmitter <boolean> | 11.13.0 | Das Event wird ausgelöst, wenn das App-Menü (SideNav links) geöffnet oder geschlossen wird. |

### LuxSideNavItemComponent

#### Allgemein

Komponente, welche einen einzelnen Eintrag in der seitlichen Navigation darstellt. Diese kann ineinander verschachtelt werden und Lux-Divider als visuelle Trennung annehmen.
| Name          | Version | Beschreibung      |
| ------------- | ------- | ----------------- |
| selector      | 1.7.3   | lux-side-nav-item |

#### @Input

| Name | Typ | Version | Beschreibung | Standard-Wert | ng-content |
| ---- | --- | ------- | ------------ | ------------- | ---------- |
| luxLabel | string | 1.7.3 | Bestimmt das Label dieses Navigationsmenüeintrags. | undefined |
| luxDisabled | boolean | 1.7.3 | Bestimmt ob dieser Menüeintrag deaktiviert ist oder nicht. | false |
| luxTagId | string | 1.7.3 | Enthält die TagId, die für die automatischen Tests wichtig ist. | undefined |
| luxSelected | boolean | 1.7.3 | Bestimmt ob dieser Eintrag als selektiert dargestellt wird. Es findet keine Prüfung auf Selektion mit den anderen Einträgen dieser SideNav statt. | false |
| luxCloseOnClick | boolean | 1.7.3 | Bestimmt ob ein Klick auf diesen Eintrag das SideNav schließt oder nicht. | true |
| luxIconName | string | 1.7.3 | Enthält den Namen des Icons für diesen Eintrag (optional, kann ein Material- oder auch Font-Awesome-Icon sein). | undefined |
| luxExpandable | boolean | 1.7.12 | Bestimmt, ob dieses Item ausklappbar ist. | false |
| luxExpanded | boolean | 1.7.12 | Dieser Flag legt fest ob der Eintrag aktuell ausgeklappt ist. | true |

#### @Output

| Name | Typ | Version | Beschreibung | Standard-Wert | ng-content |
| ---- | --- | ------- | ------------ | ------------- | ---------- |
| luxClicked | EventEmitter<any> | 1.7.3 | Event welches ausgeführt wird, sobald das Item geklickt wurde. Als Übergabewert wird das Objekt für Klick-Events aus dem weitergegeben. |  

#### ng-content

| Name | Typ | Version | Beschreibung | Standard-Wert | ng-content |
| ---- | --- | ------- | ------------ | ------------- | ---------- |
| lux-side-nav-item |  | 1.7.3 | Wird zur Content-Projection von weiteren Einträgen als Unterauflistung zu diesem Eintrag genutzt. |
| lux-divider |  | 1.7.3 | Ermöglicht das Einbinden eines Lux-Dividers für einen Eintrag, um so eine Trennung zum Element darunter herzustellen. |  |

### LuxSideNavHeaderComponent

Diese Component kann dazu genutzt werden, einen fixen Header oberhalb der Menüeinträge darzustellen.

| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| selector      | 1.7.3   | lux-side-nav-header |

### LuxSideNavFooterComponent

Diese Component kann dazu genutzt werden, einen fixen Footer unterhalb der Menüeinträge darzustellen.

| Name          | Version | Beschreibung        |
| ------------- | ------- | ------------------- |
| selector      | 1.7.3   | lux-side-nav-footer |

### LuxAppHeaderRightNavComponent

Die LuxAppHeaderRightNavComponent ermöglicht es ein sogenanntes "Burger-Menu" auf der rechten Seite des Headers einzurichten.
Dafür einfach die Component in den LuxAppHeaderComponent einbauen und die gewünschte Anzahl an Menüeinträgen über LuxMenuItemComponents (siehe [lux-menu](lux‐menu-(v13))) einsetzen.

| Name          | Version | Beschreibung             |
| ------------- | ------- | ------------------------ |
| selector      | 1.7.3   | lux-app-header-right-nav |

### LuxAppHeaderActionNavComponent

DieLuxAppHeaderActionNavComponent ermöglicht es zusätzliche Menu-Einträge in dem App-Header einzutragen.

Dafür einfach die Component in den LuxAppHeaderComponent einbauen und die gewünschte Anzahl an Menüeinträgen über LuxMenuItemComponents (siehe [lux-menu](lux‐menu-(v13))) einsetzen.

| Name          | Version | Beschreibung              |
| ------------- | ------- | ------------------------- |
| selector      | 1.7.3   | lux-app-header-action-nav |

#### @Input

| Name | Typ | Version | Beschreibung | Standard-Wert |
| ---- | --- | ------- | ------------ | ------------- |
| luxActionMenuIconName | string | 1.7.11 | Bestimmt das Icon für den Trigger-Button des Action-Menus. | 'fas fa-ellipsis-v' |
| luxActionMenuMaximumExtended | number | 1.7.11 | Bestimmt wie viele Menu-Items in dem Action-Menu gleichzeitig ausgeklappt dargestellt werden, bevor sie im Burger-Menu verschwinden. | 3 |

## Beispiele

### 1. Menü links und rechts

[[/lux-layout/lux-app-header/assets/example1.png]]

Html

```
<lux-app-header luxAppTitle="LUX Components" luxAppTitleShort="Components" luxUserName="Max Mustermann">
  <lux-side-nav luxDashboardLink="http://dashboardrt.cloudapps.gfi.ihk.de/DashboardRT/dashboard"
                [luxOpenLinkBlank]="true">
    <lux-side-nav-header>
      <h3>Willkommen, Herr Mustermann</h3>
      <lux-divider></lux-divider>
    </lux-side-nav-header>
    <lux-side-nav-item luxLabel="Projektarbeiten" luxTagId="project-side-nav-item" luxIconName="fa-file">
      <lux-side-nav-item luxLabel="Projekt 0" luxTagId="project-0"></lux-side-nav-item>
      <lux-side-nav-item luxLabel="Projekt 1" luxTagId="project-1"></lux-side-nav-item>
    </lux-side-nav-item>
    <lux-side-nav-item luxLabel="Berichtshefte" [luxDisabled]="true" luxTagId="report-side-nav-item"
                       luxIconName="fa-file-pdf-o">
        <lux-divider></lux-divider>
    </lux-side-nav-item>
    <lux-side-nav-item luxLabel="Bescheinigungen" luxTagId="certificate-side-nav-item"
                       luxIconName="fa-file-code-o"></lux-side-nav-item>
    <lux-side-nav-footer>
      <lux-divider></lux-divider>
      <div fxLayout="row" fxLayoutAlign="end center">
        <lux-button luxLabel="Datenschutz" [luxRaised]="true"></lux-button>
        <lux-button luxLabel="Impressum" [luxRaised]="true"></lux-button>
      </div>
    </lux-side-nav-footer>
  </lux-side-nav>
  <lux-app-header-right-nav>
    <lux-menu-item luxLabel="Abmelden" luxIconName="fa-power-off" luxTagId="abmelden-menu-item"></lux-menu-item>
  </lux-app-header-right-nav>
</lux-app-header>
```

### 2. Actionmenü mit individueller Komponente (IHK-Selektor)

[[/lux-layout/lux-app-header/assets/example2.png]]

Html

```html
<lux-app-header luxAppTitle="LUX Components" luxAppTitleShort="Components" luxUserName="Max Mustermann">
  <lux-side-nav luxDashboardLink="http://dashboardrt.cloudapps.gfi.ihk.de/DashboardRT/dashboard"
                [luxOpenLinkBlank]="true">
    <lux-side-nav-header>
      <h3>Willkommen, Herr Mustermann</h3>
      <lux-divider></lux-divider>
    </lux-side-nav-header>
    <lux-side-nav-item luxLabel="Projektarbeiten" luxTagId="project-side-nav-item" luxIconName="fa-file">
      <lux-side-nav-item luxLabel="Projekt 0" luxTagId="project-0"></lux-side-nav-item>
      <lux-side-nav-item luxLabel="Projekt 1" luxTagId="project-1"></lux-side-nav-item>
    </lux-side-nav-item>
  </lux-side-nav>
  <lux-app-header-action-nav>
    <lux-app-header-action-nav-item>
      <lux-app-header-action-nav-item-custom>
        <lux-menu luxMenuLabel="IHK" luxMenuIconName="fas fa-caret-down" [luxMenuTriggerIconShowRight]="true" [luxDisplayExtended]="false">
          <lux-menu-item luxLabel="IHK 101" luxIconName="far fa-building" (luxClicked)="actionClicked('IHK 101-Action clicked!')"></lux-menu-item>
          <lux-menu-item luxLabel="IHK 106" luxIconName="far fa-building" (luxClicked)="actionClicked('IHK 106-Action clicked!')"></lux-menu-item>
          <lux-menu-item luxLabel="IHK 189" luxIconName="far fa-building" (luxClicked)="actionClicked('IHK 189-Action clicked!')"></lux-menu-item>
        </lux-menu>
      </lux-app-header-action-nav-item-custom>
    </lux-app-header-action-nav-item>
    <lux-app-header-action-nav-item luxIconName="fas fa-bell" luxColor="accent" luxTagId="action0"></lux-app-header-action-nav-item>
  </lux-app-header-action-nav>
  <lux-app-header-right-nav>
    <lux-menu-item luxLabel="Abmelden" luxIconName="fa-power-off" luxTagId="abmelden-menu-item"></lux-menu-item>
  </lux-app-header-right-nav>
</lux-app-header>
```

### 3. Erweiterbares Menü

[[/lux-layout/lux-app-header/assets/example3.gif]]

Html

```
<lux-app-header luxAppTitle="LUX Components" luxAppTitleShort="Components" luxUserName="Max Mustermann">
  <lux-side-nav luxDashboardLink="http://dashboardrt.cloudapps.gfi.ihk.de/DashboardRT/dashboard"
                [luxOpenLinkBlank]="true">
    <lux-side-nav-header>
      <h3>Willkommen, Herr Mustermann</h3>
      <lux-divider></lux-divider>
    </lux-side-nav-header>
      <lux-side-nav-item luxLabel="Projektarbeiten" luxTagId="project-side-nav-item" luxIconName="fa-file"
                         [luxExpandable]="true" [luxExpanded]="false" [luxCloseOnClick]="false">
        <lux-side-nav-item luxLabel="Projekt 0" luxTagId="project-0"></lux-side-nav-item>
        <lux-side-nav-item luxLabel="Projekt 1" luxTagId="project-1"></lux-side-nav-item>
      </lux-side-nav-item>
  </lux-side-nav>
  <lux-app-header-right-nav>
    <lux-menu-item luxLabel="Abmelden" luxIconName="fa-power-off" luxTagId="abmelden-menu-item"></lux-menu-item>
  </lux-app-header-right-nav>
</lux-app-header>
```
