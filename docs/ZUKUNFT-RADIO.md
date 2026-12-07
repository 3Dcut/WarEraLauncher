# WarEra Radio: Plan für mehr Mitmachen (Musikwünsche)

Stand: 2026-12-07. Erstellt im Koordinationsthread, der alle Community-Repos sieht. Wer das umsetzt, sieht nur dieses Repo; alles Nötige über WarEra Verify steht deshalb hier.

## Heute

- Der Launcher (warera.de) ist eine statische Seite auf GitHub Pages. Das Radio spielt drei Quellen (`src/radio/stations.ts`): die laut.fm-Sender `war-era-de` und `warera-nachtwache` (Automatik nach `radio_schedule.json`, Einspieler und Jingles nach `audio_schedule.json`) und einen eigenen AzuraCast-Server bei Railway (Station `warera_radio`, Live-Sendungen über dessen Icecast).
- Hörerinnen und Hörer können bisher nur zuhören.

## Ziel (Wunsch des Inhabers)

Das Radio wird interaktiver, zuerst mit **Musikwünschen direkt auf warera.de**. Wünschen dürfen nur verifizierte Hörer (Discord-Konto, das über WarEra Verify mit einem WarEra-Konto verknüpft ist), mit Grenzen gegen Missbrauch und eventuell gegen Gems.

## Was die Sender hergeben

- **AzuraCast** bietet Songwünsche aus der eigenen Musikbibliothek: Die Station muss Wünsche erlauben; dann listet die öffentliche API wünschbare Titel und nimmt Wünsche an (laut einer älteren Swagger-Fassung `GET /api/station/{station}/requests` und `POST /api/station/{station}/request/{request_id}`, ohne Schlüssel, mit Fehlern für „Wünsche abgeschaltet“ und „Titel lief zu kürzlich“). Quellen: docs.azuracast.com/en/developers/apis und die Dokumentation der Python-Bibliothek AzuraCastPy (azuracastpy.readthedocs.io). Jede AzuraCast-Installation dokumentiert ihre genaue API-Fassung unter `/api`; vor der Umsetzung dort prüfen, insbesondere ob sich Wünsche auf Aufrufe mit API-Schlüssel beschränken lassen. Sonst kann jeder den öffentlichen Endpunkt direkt aufrufen und die Prüfung auf verifizierte Hörer umgehen.
- **laut.fm**: Eine Wunschfunktion oder Wunsch-Schnittstelle war in der Recherche nicht zu finden. Die laut.fm-Sender bleiben deshalb Automatik.
- **Live-Sendungen** (Icecast-Quelle `/live` auf dem AzuraCast-Server) brauchen keine Technik des Senders: Wünsche und Grüße als kurze Textnachricht, die die Moderation in einer Liste sieht.

## Architektur (Vorschlag)

- Ein kleiner **Radio-Dienst bei Railway** im Stack von Verify und Betera (Node 22, TypeScript, Hono, Drizzle, Postgres), etwa unter radio.warera.de. warera.de und radio.warera.de gehören zur selben Website im Sinne der Browser (gleiche registrierbare Domain), daher funktioniert die Anmeldung per Cookie aus dem Launcher heraus mit `fetch(..., { credentials: 'include' })` und CORS für `https://warera.de`.
- Ablauf eines Wunsches: Anmeldung mit Discord im Radio-Dienst → `POST /internal/v1/users/ensure` bei Verify → ohne WarEra-Verknüpfung Verweis auf `https://verify.warera.de/verify?return=<Rücksprung>&app=WarEra%20Radio&expect=<discordId>` → Grenzen prüfen → Wunsch an AzuraCast weiterreichen (bei Automatik) oder in die Moderationsliste legen (bei Live-Sendungen).
- Im Launcher: Wunsch-Knopf im Radio-Widget und im Mini-Player, Suche in den wünschbaren Titeln, Hinweis auf eigene offene Wünsche; Texte in de, en und sv wie der Rest des Launchers.
- In Verify werden dafür `CLIENT_KEY_RADIO` und die Rücksprungadresse in `ALLOWED_RETURN_ORIGINS` eingetragen. Den Vertrag mit Verify legt der Koordinationsthread vor der Umsetzung als `docs/VERIFY-INTERNAL-API.md` in dieses Repo.

## Grenzen und Gems

- Grenzen je WarEra-Konto (Wünsche je Stunde und je Tag); die Werte legt der Inhaber fest.
- Optional kostet ein Wunsch Gems. Gems sind die gemeinsame Spielwährung, nur erspielbar, nicht kaufbar und nicht auszahlbar; ein Wunsch wäre eine Gems-Senke. Buchung über Verify (`POST /internal/v1/gems/transfer` vom Hörer an `system`, Schlüssel `wish:<id>`); wird der Wunsch abgelehnt oder nicht gespielt, Rückbuchung mit `wish:<id>:refund`.

## Phasen

1. **R1:** Radio-Dienst, Anmeldung, Verify, Wünsche an AzuraCast und Wunschliste für Live-Sendungen, Knopf im Launcher.
2. **R2:** Gems für Wünsche, Anzeige „gewünscht von“ im Now-Playing (nur mit Zustimmung).
3. **R3:** weitere Mitmach-Ideen (Umfragen während Sendungen, Grüße).

## Offene Fragen an den Inhaber

- Wer betreut den AzuraCast-Server, und dürfen Wünsche dort eingeschaltet werden?
- Sollen Wünsche Gems kosten, und wie viele?
- Welche Grenzen pro Hörer?
