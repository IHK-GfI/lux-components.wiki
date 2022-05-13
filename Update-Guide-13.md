# Update Guide für die LUX-Components 13.x.x

In diesem Update Guide wird beschrieben, wie man die LUX-Components aktualisieren kann. Es handelt sich um inkrementelle Updates. D.h. alle Updates müssen in der korrekten Reihenfolge (Beispiel: 13.0.0 -> 13.0.1 -> 13.1.0 -> 13.1.1 ->...) ausgeführt werden und es darf kein Update übersprungen werden, da jedes Update neben der Versionsaktualisierung in der `package.json` auch potenziell weitere wichtige Änderungen enthalten kann, die sonst fehlen würden.

Die Major-Version einer LUX-Componentsversion (Beispiel: >13<.x.x) entspricht der verwendeten Angular-Version. D.h. die LUX-Components 11.x.x basieren auf Angular 11 und die LUX-Components 13.x.x basieren dementsprechend auf Angular 13. Aus Zeitgründen wurde Angular 12 übersprungen und deshalb gibt es auch keine LUX-Components 12.x.x.

## Versionen

- [Version 13.0.0](#version-1300)

### Version 13.0.0

#### Allgemein

Bitte zuerst die vollständige Anleitung lesen und erst danach mit dem Update beginnen.

Das Update sollte auf einem eigenen Branch durchgeführt werden und nicht direkt auf dem Develop-Branch.

#### Vor dem Update

1. LUX-Components auf die letzte Version `11.x.x` aktualisieren.
1. Node.js auf 16.x.x (bitte ausschließlich LTS-Versionen verwenden) aktualisieren und ab sofort verwenden.

#### Update

1. Die Datei `package-lock.json` löschen.
1. Angular auf 12 aktualisieren:

   `npx @angular/cli@12 update @angular/core@12 @angular/cli@12 @angular-eslint/schematics@12 @angular/material@12 ngx-build-plus@12 --allow-dirty --force`
1. Angular auf 13 aktualisieren:

   `npx @angular/cli@13 update @angular/core@13 @angular/cli@13 @angular-eslint/schematics@13 @angular/material@13 ngx-build-plus@13 --allow-dirty --force`
1. LUX-Components-Updater aktualisieren:

   `npm install @ihk-gfi/lux-components-update@13 --save-dev`
1. Updater ausführen:

   `ng g @ihk-gfi/lux-components-update:update`
1. Die deutschen Übersetzungen aktualisieren:

   `npm run xi18n`
1. Die englischen Übersetzungen aktualisieren:

   `ng g @ihk-gfi/lux-components-update:update-en-messages`
1. Fertig!

#### Nach dem Update

- Falls es eigene Abhängigkeiten im Projekt gibt, die nicht über den LUX-Components-Updater aktualisiert werden, sollten diese jetzt ebenfalls aktualisiert werden.
- Einen Smoketest (build, lint und test) ausführen:
  
  `npm run smoketest`
- Anwendung manuell vollständig testen.
- Fertig!

#### Troubleshooting

- Aktuell gibt es noch keine bekannten Probleme.

#### Ergänzung für JAST-Projekte

- Die neue Node-Version 16.x muss in die zentralen Jenkins-Builds eingetragen werden.

#### Weiterführende Verweise bei Interesse oder Problemen

- [Angular Update Guide](https://update.angular.io/?l=2&v=11.0-13.0)
