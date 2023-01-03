
# Update Guide 14

In diesem Update Guide wird beschrieben, wie man die LUX-Components aktualisieren kann. Es handelt sich um inkrementelle Updates. D.h. alle Updates müssen in der korrekten Reihenfolge (Beispiel: 14.0.0 -> 14.0.1 -> 14.1.0 -> 14.1.1 ->...) ausgeführt werden und es darf kein Update übersprungen werden, da jedes Update neben der Versionsaktualisierung in der `package.json` auch potenziell weitere wichtige Änderungen enthalten kann, die sonst fehlen würden.

## Versionen

- [Version 14.0.0](#version-1400)

### Version 14.0.0

#### Allgemein

Bitte zuerst die vollständige Anleitung lesen und danach mit dem Update beginnen. Das Update sollte auf einem separaten Branch durchgeführt werden und nicht direkt auf dem Develop-Branch.

#### Schnittstellenbrechende Änderungen

- **lux-master-header**: Das Event `luxClicked` wurde in `luxOpened` umbenannt.
- **allgemein**: Der Typ `LuxActionColorType` wurde durch den Typ `LuxThemePalette` ersetzt.
- **lux-file-list**: Die `onClick`-Methode der `luxDeleteActionConfig` wird jetzt pro Datei aufgerufen, wenn der Lösch-Button aus dem Header verwendet wird. Vorher wurde die Methode nur einmal ohne Parameter aufgerufen.
- **lux-file-xxx**: Alle File-Komponenten arbeiten jetzt mit den neuen beiden Konfigurationsinterfaces `ILuxFileActionConfig` (für Aktionen die nur auf einer Datei operieren, wie z.B. der Download) und `ILuxFilesActionConfig` (für Aktionen die auf mehren Dateien operieren, wie z.B. der Upload). Die LUX-File-List erweitert diese Interfaces, um die benötigten Header-Properties. Die Interfaces der LUX-File-List heißen: `ILuxFileListActionConfig` und `ILuxFilesListActionConfig`.
- **lux-file-xxx**: Die Property `luxSelectedFiles` wurde in `luxSelected` umbenannt.
- **LuxActionComponentBaseClass**:  LUX-Button, LUX-Menu und LUX-Link
  | Property      | Alter Wert  | Neuer Wert |
  | ------------- | ----------- | ---------- |
  | `luxLabel`    | `undefined` | `''`       |
  | `luxColor`    | `undefined` | `''`       |
  | `luxRaised`   | `undefined` | `false`    |
  | `luxIconName` | `undefined` | `''`       |
  | `luxTagId`    | `undefined` | `null`     |
  | `luxDisabled` | `undefined` | `false`    |
  | `luxRounded`  | `undefined` | `false`    |

## Vor dem Update

1. LUX-Components auf die letzte Version `13.x.x` (siehe [Version 13.x.x](update-guide-13)) aktualisieren.
1. Node.js auf 16.x.x (bitte ausschließlich LTS-Versionen verwenden) aktualisieren und ab sofort verwenden.

## Update

1. Die Datei `package-lock.json` löschen.

2. Angular auf 13 aktualisieren:
   `npx @angular/cli@13 update @angular/core@13 @angular/cli@13 @angular/cdk@13 @angular/material@13 @angular-eslint/schematics@13 ngx-build-plus@13 --allow-dirty --force`

3. Angular auf 14 aktualisieren:
   `npx @angular/cli@14 update @angular/core@14 @angular/cli@14 @angular/cdk@14 @angular/material@14 @angular-eslint/schematics@14 ngx-build-plus@14 --allow-dirty --force`

4. LUX-Components-Updater aktualisieren:
   `npm install @ihk-gfi/lux-components-update@14 --save-dev --force`

5. Updater ausführen:
   `ng g @ihk-gfi/lux-components-update:update`

6. Die Datei `package-lock.json` und den Ordner `node_modules` löschen.

7. Abhängigkeiten aktualisieren:
   `npm install`

8. (Optional): Die deutschen Übersetzungen der LUX-Components im Projekt aktualisieren:
   `npm run xi18n`

9. (Optional): Die englischen Übersetzungen der LUX-Components im Projekt aktualisieren:
   `ng g @ihk-gfi/lux-components-update:update-en-messages`

10. Fertig!

## Nach dem Update

- Falls es eigene Abhängigkeiten im Projekt gibt, die nicht über den LUX-Components-Updater aktualisiert wurden, sollten diese jetzt ebenfalls aktualisiert werden.
- Einen Smoketest (build, lint und test) ausführen:
  `npm run smoketest`
- Anwendung vollständig testen.
- Fertig!

## Troubleshooting

- Die Meldung `Could not find Angular Material core theme. Most Material...` in der Browser-Console kann ignoriert werden. Das Theme ist ausgelagert, funktioniert aber tadellos. Nur der Checker erkennt das leider nicht und schreibt diese Warnung in die Browser-Console raus.
- Sollte die Fehlermeldung `Error: PostCSS received undefined instead of CSS string` auftreten, dann gibt es einen leeren Styles-Eintrag (styles: [''] bzw. styles: [""]) in einer Komponente (im @Component-Block einer TypeScript-Datei). Einfach danach suchen und löschen.
- Die Meldung `Type '""' is not assignable to type 'LuxThemePalette'.` kann behoben werden, in dem man `''` durch `undefined` ersetzt. Der Leerstring ist kein gültiger Wert von `LuxThemePalette`.
- Die Meldung `Error: Could not find HttpClient provider for use with Angular Material icons. Please include the HttpClientModule from @angular/common/http in your app imports.` kann behoben werden, in dem man entweder `HttpClientModule` oder `HttpClientTestingModule` (für Tests) importiert.
- Authentic-Theme: Der Updater ersetzt ausschließlich die statischen Icons in den HTML-Templates. Sollten im Projekt dynamisch gebundene Icons verwendet werden, müssen diese manuell ersetzt werden. Der Updater loggt Warnungen in die Console, wenn Icons nicht ersetzt werden konnten. Tipp: In der LUX-Componentsdemo gibt es eine neue Iconsuche, die bei der Suche nach einem passenden Icon nützlich seien kann.

## Ergänzung für JAST-Projekte

- Die neue Node-Version 16.x muss in die zentralen Jenkins-Builds eingetragen werden.

## Weiterführende Verweise bei Interesse oder Problemen

- [Angular Update Guide](https://update.angular.io/?l=2&v=13.0-14.0)
