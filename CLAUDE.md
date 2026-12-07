# WarEra Launcher - Hinweise für KI-Agenten

- Der Inhaber kommuniziert auf Deutsch. Code, Bezeichner und Commits auf Englisch; Oberfläche dreisprachig (de, en, sv) über `src/i18n`.
- Aufbau, Befehle und Arbeitsweise stehen in `README.md`; Tests und Typprüfung (`npm test`, `npm run check`) vor jedem Commit.
- Statische Seite auf GitHub Pages (warera.de); kein eigener Server. Alles, was Anmeldung oder gespeicherte Daten braucht, gehört in einen eigenen Dienst.
- **Pläne für ein interaktiveres Radio (Musikwünsche) stehen in `docs/ZUKUNFT-RADIO.md`.** Dafür ist WarEra Verify zuständig (eigener Dienst und eigenes Repo, verknüpft Discord- mit WarEra-Konten und führt die Gems). Der Vertrag mit Verify ist im Verify-Repo maßgeblich; keine Endpunkte erfinden.
- WarEra-API: rein lesend, `GET https://api2.warera.io/trpc/<procedure>?input=<URL-kodiertes JSON>`. Dokumentation: der API-Explorer von RealMarijn (https://warera.realmarijn.nl/api-explorer); die offizielle `/openapi.json` ist veraltet.
- Gems sind reine Spielwährung: nicht kaufbar, nicht auszahlbar. Keine Funktion, die das aufweicht.
