# catch. Legal

Statische Rechtstexte für die App **catch.** (`com.turfgames.app`, Android und iPhone), gehostet über GitHub Pages. Der Code der App liegt im privaten Repo `Jerdna3/CatchMe`.

## Inhalt

- [`privacy-policy/index.html`](privacy-policy/index.html) — Datenschutzerklärung (Deutsch)
- [`privacy-policy/en.html`](privacy-policy/en.html) — Privacy Policy (English)
- [`privacy-policy/es.html`](privacy-policy/es.html) — Política de privacidad (Spanisch, Lateinamerika)
- [`privacy-policy/pt.html`](privacy-policy/pt.html) — Política de Privacidade (Portugiesisch, Brasilien)
- [`privacy-policy/style.css`](privacy-policy/style.css) — Gestaltung in den Farben der App (für alle Seiten)
- [`support/index.html`](support/index.html) — Support mit Kontakt und häufigen Fragen (Deutsch)
- [`support/en.html`](support/en.html) — Support (English)
- [`support/es.html`](support/es.html), [`support/pt.html`](support/pt.html) — Support (Spanisch, Portugiesisch)

Spanisch und Portugiesisch gibt es seit Version 0.6.0 der App (Dezember 2026). Die Übersetzungen folgen der englischen Fassung; Knöpfe der App heissen darin so wie in der App in dieser Sprache.

## Veröffentlichen mit GitHub Pages

1. Dieses Repository nach GitHub pushen (`Jerdna3/catchme-legal`, öffentlich).
2. Im GitHub-Repo: **Settings → Pages**.
3. Unter **Build and deployment**:
   - **Source**: „Deploy from a branch“
   - **Branch**: `main`, Ordner **`/ (root)`**
4. Nach dem Deploy sind die Seiten erreichbar unter:
   - Datenschutz DE: `https://jerdna3.github.io/catchme-legal/privacy-policy/`
   - Datenschutz EN: `https://jerdna3.github.io/catchme-legal/privacy-policy/en.html`
   - Support DE: `https://jerdna3.github.io/catchme-legal/support/`
   - Support EN: `https://jerdna3.github.io/catchme-legal/support/en.html`
   - Spanisch und Portugiesisch: dieselben Pfade mit `es.html` und `pt.html`
   - Konto löschen (Google Play verlangt einen Link): `https://jerdna3.github.io/catchme-legal/support/en.html#delete-data`

## Wo die URLs eingetragen sind

- **Google Play Console → App-Inhalte → Datenschutzerklärung:** die englische Seite, weil die Hauptsprache des Store-Eintrags Englisch ist. Sie verlinkt auf die deutsche.
  ```
  https://jerdna3.github.io/catchme-legal/privacy-policy/en.html
  ```
- **App Store Connect → App-Datenschutz:** pro Sprache, Englisch `en.html`, Deutsch die Hauptseite, Spanisch `es.html`, Portugiesisch `pt.html`.
- **App Store Connect → Support-URL** (Pflicht): pro Sprache die Support-Seite, Englisch `support/en.html`, Deutsch `support/`, Spanisch `support/es.html`, Portugiesisch `support/pt.html`.
- **Google Play Console → Datensicherheit → Konto löschen:** `support/en.html#delete-data`.
- **In der App:** Link auf der Startseite, je nach Sprache der App (`apps/mobile` im Repo CatchMe).

## Bei Änderungen

- Inhalt in allen vier Sprachen anpassen: `index.html`, `en.html`, `es.html` und `pt.html` (gleich halten).
- Das Datum „Zuletzt aktualisiert“ / „Last updated“ / „Última actualización“ / „Última atualização“ in allen vier Dateien aktualisieren.
- Committen und pushen. GitHub Pages veröffentlicht automatisch neu.

## Wann die Erklärung angepasst werden muss

Die Erklärung beschreibt den Stand vom 29. Dezember 2026 (catch. 0.6.0 mit dem Dauerspiel Revier als Beta, mit Chat und Benachrichtigungen, seit dem 9. Dezember mit Fangen und Gadgets, seit dem 15. Dezember mit gemerkten Gebäuden und einer Basis, die man verschieben kann, seit dem 17. Dezember mit der Sabotage-Tour, seit dem 18. Dezember mit Kisten der Welt, seit dem 20. Dezember mit Wächtern, deren Wege seit dem 21. Dezember von anderen Servern kommen, ausserhalb der Schweiz als fertige Kartenkacheln, seit dem 22. Dezember mit Wächtern, die zu einer Eintrittsstelle gehen und verfolgen, wen sie oder ihre Seite sehen, und seit dem 27. Dezember mit EMP-Granaten gegen Wächter, die man seither nicht mehr fangen kann, und mit Abwehrtürmen, die je nach Stufe weiter sehen, seit dem 28. Dezember mit öffentlichen Welten, dem Beitritt mit dem Code, Pipelines, sichtbarem Einkommen und Einschlagstellen von Raketen, seit dem 29. Dezember mit Ressourcen, die man im direkten Chat schickt, und dem Angebot, einen Clan zu führen):

- **Runden:** kein Konto, Spielername frei wählbar, Standort nur während einer Runde an den Game-Server (Render, Frankfurt), der dafür nichts dauerhaft speichert.
- **Revier (Abschnitt 4 g):** ein Konto aus einer zufälligen Kennung, ohne E-Mail und Passwort. Der Server speichert dauerhaft Name, Welt, Basis, Revier und Spielstand in einer Datenbank auf einem Speicher bei Render (tägliche Sicherungskopie, 7 Tage). Die Spieler einer Welt sehen Name, Basis, Revier und das Einkommen pro Tag (nicht den Vorrat; ohne Beute und ohne Abzug für Angezapftes), dazu 24 Stunden lang, wo Raketen eingeschlagen sind, ohne Namen. Eine Welt ist nur mit Einladungslink oder Code zugänglich, bis ihr Gründer sie öffentlich macht (24 Stunden Vorlauf, wenn schon andere mitspielen); dann steht sie mit Name, Gründer und Spielerzahl in einer Liste für alle, und jeder kann beitreten. Den Standort schickt das Handy bei offener Revier-Karte und auf einer Tour (Eroberung oder Sabotage-Tour) auch im Hintergrund; nach 5 Minuten ohne Standort endet sie. Er bleibt verborgen, ausser auf einer Tour in einem fremden Revier: aus 50 m für den Rest der Tour; live für die ganze Seite beim Bombenlegen, auf einer Eroberung im Umkreis eines Abwehrturms (300, 350 oder 400 m je nach Stufe), 5 Minuten nach einer Lichtschranke oder der Falle einer Attrappe und auf 300 m um ein laufendes Radar; mit Verkleidung nur auf 50 m und ohne Namen. Das Radar eines Angreifers zeigt auch Verteidiger ohne Tour, wenn sie sich bewegen. Wer auf einer Tour ein fremdes Revier betritt, wird dessen Seite ohne Namen gemeldet, mit der Stelle (Kreis auf der Karte für 10 Minuten; in der Meldung, bis neuere sie verdrängen). Gadgets, Lichtschranken (Ort der Pfosten) und Attrappen gehören zum gespeicherten Spielstand, ebenso, welche fremden Gebäude eine Seite entdeckt hat (Art, Ort, Besitzer, wann zuletzt gesehen; ohne Ablaufdatum) und wann jemand seine Basis zuletzt verschoben hat. Wer auf einer Sabotage-Tour einen Förderturm anzapft, legt auf dem Heimweg eine Pipeline: Der Server speichert dafür eine grobe Linie (Förderturm, höchstens alle 5 Minuten ein Punkt, Ankunft auf eigenem Land), solange die Pipeline steht; der eigene Clan sieht sie ganz und mit Namen, die angezapfte Seite nur Stücke, an denen jemand von ihr auf 20 m vorbeikam, ohne Namen und ohne Meldung. Kisten liegen in der Welt; dafür merkt sich der Server, wann jemand Revier zuletzt geöffnet hat (auf die Stunde). Wächter gehören zum Spielstand (Gebiet und Weg); ihre Wege lädt der Server bei öffentlichen Diensten, nur mit dem Kartenausschnitt, ohne Spielerdaten: als fertige Kartenkacheln bei OpenFreeMap (Hyperknot Software Kft., Ungarn, ausgeliefert über Cloudflare, USA) und ersatzweise bei VersaTiles (Open-Source-Projekt, Deutschland), für Orte in der Schweiz und nahe ihrer Grenze zuerst beim Overpass-Server der Swiss OpenStreetMap Association (SOSM, Schweiz), als letzte Reserve beim Overpass-Server von Private.coffee (gemeinnütziger Verein, Österreich); bis zum 20. Dezember bei FOSSGIS e.V. (Deutschland), am Morgen des 21. Dezember nur bei Private.coffee und SOSM. Wer eine EMP-Granate gegen Wächter zündet, wird deren Seite ohne Namen gemeldet, mit der Stelle (in der Meldung, bis neuere sie verdrängen). Verfolgt ein Wächter jemanden (bis 600 m, wen seine Seite sieht oder er selbst aus 50 m), sieht seine Seite an seinem Weg ungefähr, wo diese Person ist. Welche Gebäude man auf der Karte ausblendet, welche Hinweise man weggewischt hat und welche Neuigkeiten nach einem Update schon gezeigt wurden, speichert nur das Handy (Abschnitt 4 d). Das Konto löscht man in der App selbst („Welt und Clan“), sonst auf Anfrage per E-Mail.
- **Chat und Benachrichtigungen (Revier, ab 0.6.0):** Nachrichten 30 Tage gespeichert, auch die Zeilen über geschickte Ressourcen (nur Betrag, nur für die zwei im direkten Chat, von Hand nicht löschbar), Meldungen bis 30 Tage nach der Bearbeitung, Stummschaltungen, Sperren und Blockierungen. Für Benachrichtigungen kennt der Server eine Adresse des Handys (Push-Token) mit Sprache und Zeitzone; zugestellt wird über Expo, Google (Firebase Cloud Messaging) und Apple (APNs). Mindestalter 13 Jahre.
- **Sonst:** Kamera und Sensoren nur auf dem Handy, Google Maps, Updates über Expo, keine Werbung und keine Analyse-Dienste.

Anpassen, sobald sich daran etwas ändert, insbesondere bei:

- **Spenden** oder anderen Käufen (Google Play Billing, Apple In-App-Kauf)
- **Fehlerberichten** aus der App (z.B. Sentry), Analyse-Diensten oder Werbung
- **Spielständen, die gespeichert werden**, z.B. damit Runden einen Neustart des Servers überstehen (dann gibt es eine Speicherdauer)
- **Konten** mit E-Mail oder Anmeldung über Apple oder Google, Freundeslisten, Chat ausserhalb von Revier oder Bildern im Chat
- **Benachrichtigungen** zu neuen Dingen oder mit anderen Daten
- **Revier:** neuen Daten im Spielstand, einer anderen Sichtbarkeit (wer sieht was) oder anderen Löschfristen
- einem **Wechsel des Hostings** oder der Server-Region oder neuen Drittanbietern
- **neuen Berechtigungen** (z.B. Mikrofon, Kontakte, Fotos)
- einem **Umzug des Herausgebers** in ein anderes Land. Heute: Hamburg (DSGVO, Aufsicht HmbBfDI). Geplant ist der Umzug in die Schweiz um Herbst 2027; dann das Schweizer DSG neben der DSGVO nennen, den EDÖB als Behörde angeben und prüfen, ob ein EU-Vertreter nötig ist (Art. 27 DSGVO).
