In diesem Update Guide wird beschrieben, wie man die LUX-Components auf eine neue Version aktualisieren kann.

# Versionen
- [Version 10.3.0](#version-1030)
- [Version 10.2.0](#version-1020)
- [Version 10.1.0](#version-1010)
- [Version 10.0.0](#version-1000)

## Version 10.3.0
- LUX-Components aktualisieren.
  - `npm install @ihk-gfi/lux-components@10.3.0 --save`

## Version 10.2.0
- LUX-Components aktualisieren.
  - `npm install @ihk-gfi/lux-components@10.2.0 --save`

## Version 10.1.0
- LUX-Components aktualisieren.
  - `npm install @ihk-gfi/lux-components@10.1.0 --save`

## Version 10.0.0

#### Allgemein
- [Changelog 10.0.0](https://github.com/IHK-GfI/lux-components/releases/tag/10.0.0)
- Bitten zuerst die vollständige Anleitung lesen und erst danach mit dem Update beginnen.

#### Vor dem Update
- Node.js auf 12.x.x oder höher aktualisieren. Bitte ausschließlich LTS-Version verwenden.
- LUX-Components auf die letzte Version 1.9.x aktualisieren.
- Angular auf die letzte Version 9.x.x aktualisieren.
  - `ng update @angular/core@9 @angular/cli@9`
- Angular auf die Version 10.x.x aktualisieren.
  - `ng update @angular/core@10 @angular/cli@10`
- LUX-Components-Updater aktualisieren.
  - `npm install @ihk-gfi/lux-components-update@10 --save-dev`

#### Update
- LUX-Components aktualisieren.
  - `ng generate @ihk-gfi/lux-components-update:update`
    - Der Updater...
        - ...richtet die LUX-Components 10.x.x im Projekt ein.
        - ...passt die Polyfills im Projekt an, wenn nötig. 
        - ...aktualisiert die Locale-Einstellung im Projekt, wenn nötig.
        - ...aktualisiert alle Abhängigkeiten.
        - ...aktualisiert das LUX-Theme.

#### Nach dem Update
- Falls es weitere Abhängigkeiten im Projekt gibt, sollten diese ebenfalls aktualisiert werden.
- Einen Smoketest (build-aot, lint und test) ausführen.
  - `npm run smoketest`
- Fertig!

#### Ergänzung für JAST-Projekte
- In den Jenkins-Dateien die neue Node.js-Version eintragen. 

#### Weiterführende Verweise bei Interesse oder Problemen
- [Angular Update Guide](https://update.angular.io/?l=3&v=9.1-10.0)
- [Updating to Angular version 10](https://angular.io/guide/updating-to-version-10)
- [Ivy compatibility guide](https://angular.io/guide/ivy-compatibility) 
