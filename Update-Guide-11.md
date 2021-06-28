In diesem Update Guide wird beschrieben, wie man die LUX-Components auf eine neue Version aktualisieren kann.

# Versionen
- [Version 11.0.0](#version-1100)

## Version 11.0.0

#### Allgemein
- [Changelog 11.0.0](https://github.com/IHK-GfI/lux-components/releases/tag/11.0.0)
- Bitten zuerst die vollständige Anleitung lesen und erst danach mit dem Update beginnen.

#### Vor dem Update
- Das Update sollte auf einem Update-Branch durchgeführt werden und nicht direkt auf dem Develop-Branch.
- LUX-Components auf die letzte Version 10.x.x aktualisieren.
- Angular auf die letzte Version 10.x.x aktualisieren.
  - `ng update @angular/core@10 @angular/cli@10`
  - Commit auf dem Update-Branch, sonst bekommt man beim nächsten Schritt den Fehler "Repository is not clean...".
- Angular auf die Version 11.x.x aktualisieren.
  - `ng update @angular/core@11 @angular/cli@11`
  - Commit auf dem Update-Branch, sonst bekommt man beim nächsten Schritt den Fehler "Repository is not clean...".
- LUX-Components-Updater aktualisieren.
  - `npm install @ihk-gfi/lux-components-update@11 --save-dev`

#### Update
- LUX-Components aktualisieren.
  - `ng generate @ihk-gfi/lux-components-update:update`
  - Hinweis: Der Ordner `/src/theming/` wurde durch den Updater gelöscht. Falls sich in dem Verzeichnis eigene Styles-Dateien befunden haben, müssen diese manuell wieder hergestellt werden. Besser wäre es, die eigenen Styles in die Datei `styles.scss` zu verschieben. 
  - `ng generate @ihk-gfi/lux-components-update:migrate-to-webcomponent`
  - Migration zu ES-Lint (optional, aber empfohlen)  
    - `ng generate @ihk-gfi/lux-components-update:migrate-to-eslint`
    - Wichtig!!! Der Updater schreibt die restlichen Befehle in die Console. Diese müssen manuell ausgeführt werden.
    - `npm run lint`
    - Durch die neuen Lint-Regeln können neue Lint-Fehler auftauchen. Sollte das der Fall sein, müssen diese behoben werden. 
  - `npm run xi18n` ausführen, um die Übersetzungsdateien zu füllen.  
- Fertig!

#### Nach dem Update
- Falls es weitere Abhängigkeiten im Projekt gibt, sollten diese ebenfalls aktualisiert werden.
- Einen Smoketest (build-aot, lint und test) ausführen.
  - `npm run smoketest`
- Fertig!

#### Ergänzung für JAST-Projekte
- Im UI-Service in der Datei "ApplicationConfiguration.configure(HttpSecurity).angularApi" muss der Wert `"/styles(-es5|-es2015)?\\.js(\\.map)?"` durch `"/styles(-es5|-es2015)?\\.(js|css)(\\.map)?"` ersetzt werden.
- Im UI-Service in den Dateien "application.yml, application-dev.yml und application-frei.yml" muss die CSP (`style-src` und `font-src`) angepasst werden:
  ```
  http:
  security:
    csp: "... 
          style-src 'self' 'unsafe-inline' https://use.fontawesome.com https://fonts.googleapis.com; 
          font-src 'self' https://use.fontawesome.com https://fonts.googleapis.com https://fonts.gstatic.com data:;
          ..."
  ```
  - Anleitung "How To: I18N-Funktionalität (Internationalisation) verwenden" abarbeiten, wenn man eine mehrsprachige App benötigt. Ansonsten ist man bereits fertig!

#### Weiterführende Verweise bei Interesse oder Problemen
- [Angular Update Guide](https://update.angular.io/?l=2&v=10.2-11.0)
- [Updating to Angular version 11](https://v11.angular.io/guide/updating-to-version-11)
- [Ivy compatibility guide](https://angular.io/guide/ivy-compatibility) 
