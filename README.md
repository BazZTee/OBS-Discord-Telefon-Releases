# OBS Discord Telefon Effekt by BazZTee

Offizieller öffentlicher Download- und Hilfebereich für das OBS-Plugin **Discord Telefon bei BazZTee**.

Das Plugin überwacht mit einem eigenen Discord-Bot einen ausgewählten Voice-Channel. Wenn eine weitere Person beitritt, kann es einen Klingelton abspielen und auf einer ausgewählten OBS-Audioquelle automatisch einen Telefonhörer-Effekt einschalten.

> Dieses Repository enthält ausschließlich fertige Downloads, Versionshinweise und die Bedienungsanleitung. Der private Quellcode und persönliche Einstellungen werden hier nicht veröffentlicht.

## Download und Installation

1. Öffne rechts auf dieser Seite den Bereich **Releases**.
2. Öffne die neueste Version.
3. Lade unter **Assets** die Datei `OBS.Discord.Telefon.Effekt.by.BazZTee.-.Setup.…x64.exe` herunter. Die Punkte im Dateinamen sind normal: GitHub ersetzt Leerzeichen bei Release-Dateien automatisch durch Punkte.
4. Beende OBS Studio vollständig. Prüfe bei Problemen im Windows-Task-Manager, ob `obs64.exe` wirklich beendet ist.
5. Starte die heruntergeladene EXE.
6. Der Installer muss als Ziel den OBS-Hauptordner verwenden. Normalerweise ist das `C:\Program Files\obs-studio`.
7. Starte OBS anschließend neu.
8. Öffne in OBS **Docks → Discord Telefon bei BazZTee**.

Eine vorhandene Version kann direkt überinstalliert werden. Bot-Token, Szenen, Profile und Dock-Einstellungen bleiben dabei erhalten.

## Wenn Windows beim Start des Installers warnt

Der Installer ist derzeit nicht kostenpflichtig code-signiert. Deshalb kann Microsoft Defender SmartScreen beim ersten Start **„Der Computer wurde durch Windows geschützt“** anzeigen. Gehe nur weiter, wenn du die EXE direkt aus dem Bereich **Releases** dieses Repositories geladen hast.

1. Prüfe, dass die Datei `OBS.Discord.Telefon.Effekt.by.BazZTee.-.Setup.…x64.exe` heißt und aus diesem offiziellen GitHub-Repository stammt.
2. Klicke im SmartScreen-Fenster auf **Weitere Informationen**.
3. Klicke anschließend auf **Trotzdem ausführen**.
4. Bestätige eine eventuell folgende Windows-Benutzerkontenabfrage mit **Ja**.

Wähle **Nicht ausführen**, wenn die Datei von einer anderen Webseite, aus einer unbekannten Nachricht oder aus einem fremden Repository stammt.

### Meldung „Ordner existiert bereits“

Bei einer Erstinstallation und besonders beim Überinstallieren ist es normal, dass der OBS-Ordner bereits vorhanden ist. Zeigt der Installer den üblichen Ordner `C:\Program Files\obs-studio` an, klicke auf **Ja**, um in diesen vorhandenen OBS-Ordner zu installieren.

Klicke auf **Nein**, wenn ein anderer oder unbekannter Ordner angezeigt wird. Wähle danach den tatsächlichen OBS-Hauptordner aus. Darin muss die Datei `bin\64bit\obs64.exe` vorhanden sein.

Die Installation in den vorhandenen OBS-Ordner löscht keine Szenen, Profile oder persönlichen Einstellungen. Sie ergänzt beziehungsweise ersetzt nur die Dateien des Discord-Telefon-Plugins. OBS muss während der Installation vollständig beendet sein.

## Empfohlene Reihenfolge bei der ersten Einrichtung

1. Discord-Bot im Discord Developer Portal anlegen.
2. Bot-Token in das OBS-Dock eintragen und prüfen.
3. Bot über das Dock auf den eigenen Discord-Server einladen.
4. Token erneut prüfen und Server sowie Voice-Channel auswählen.
5. Eine Discord-Audioquelle aus dem OBS-Audiomixer auswählen.
6. Klingelton und Telefonklang einstellen.
7. **Mehrband-Filter und Klingelquelle anlegen** drücken.
8. Mit **Klingeln testen** und **Filter einschalten** alles ausprobieren.
9. Die gewünschten Automatik-Häkchen setzen.
10. **Überwachung starten** drücken.

## 1. Discord-Bot anlegen

1. Öffne das [Discord Developer Portal](https://discord.com/developers/applications).
2. Melde dich bei Discord an und klicke oben rechts auf **New Application**.
3. Vergib einen Namen, zum Beispiel `OBS Telefon`, bestätige die Bedingungen und erstelle die Anwendung.
4. Öffne links den Bereich **Bot**.
5. Falls noch kein Bot vorhanden ist, lege ihn dort an.
6. Klicke im Bereich **Token** auf **Reset Token**.
7. Bestätige den Vorgang und kopiere den Token sofort. Discord zeigt ihn später nicht noch einmal vollständig an.
8. Füge den Token im OBS-Dock in das verdeckte Eingabefeld unter **1. Discord-Bot** ein.
9. Klicke **Token prüfen**.
10. Sobald die Prüfung erfolgreich war, erscheint **Bot einladen ↗**.
11. Klicke **Bot einladen ↗**, wähle deinen Discord-Server und bestätige die Einladung.
12. Kehre zu OBS zurück und klicke erneut **Token prüfen**. Danach sollten Server und Voice-Channels auswählbar sein.

Die privilegierten Schalter **Presence Intent**, **Server Members Intent** und **Message Content Intent** werden nicht benötigt. Der Bot muss den Voice-Channel nicht selbst betreten und zeichnet weder Discord-Audio noch Chatnachrichten auf. Er beobachtet nur, wer den ausgewählten Voice-Channel betritt oder verlässt.

Behandle den Bot-Token wie ein Passwort. Wird er versehentlich veröffentlicht, erzeuge im Discord Developer Portal sofort einen neuen Token.

## 2. Discord-Voice-Channel auswählen

- **Server:** Hier wählst du den Discord-Server aus, auf den du den Bot eingeladen hast.
- **Voice-Channel:** Hier wählst du den Sprachkanal aus, den das Plugin überwachen soll.

Wenn ein Server oder Channel fehlt, prüfe zuerst, ob der Bot wirklich auf dem Server ist, und drücke danach erneut **Token prüfen**.

## 3. OBS-Audio einrichten

Am besten verwendest du in OBS eine eigene Audioquelle nur für Discord, beispielsweise **Anwendungsaudioaufnahme**. Wenn du stattdessen `Desktop Audio` auswählst, wird der Telefonfilter auf den gesamten Desktop-Sound angewendet.

Die Auswahlliste wird automatisch aktualisiert und zeigt nur aktive Quellen, die sich im OBS-Audiomixer befinden.

### Audioquellen-Auswahl

Wähle hier die OBS-Quelle aus, über die Discord zu hören ist. Auf genau diese Quelle wird der Mehrband-Telefonfilter gelegt.

### Aktualisieren

Liest die Audiomixer-Quellen sofort neu ein. Normalerweise ist das nicht nötig, weil die Liste automatisch aktualisiert wird. Der Knopf hilft, wenn du gerade erst eine neue Audioquelle angelegt oder eine Szene gewechselt hast.

### Klingelton-Datei

Zeigt die aktuell ausgewählte Audiodatei an. Bleibt das Feld leer, verwendet das Plugin den mitgelieferten Standard-Klingelton.

### Auswählen …

Öffnet die Windows-Dateiauswahl für einen eigenen Klingelton. Unterstützt werden unter anderem WAV, MP3, OGG, FLAC, M4A und AAC.

### Standard

Entfernt die Auswahl einer eigenen Audiodatei und aktiviert wieder den mitgelieferten Standard-Klingelton.

### Telefonklang

- **Mild:** Leichter Telefoncharakter; Sprache bleibt vergleichsweise voll.
- **Klassischer Telefonhörer:** Deutlich hörbarer, typischer Telefonklang.
- **Stark / Funkgerät:** Enger und aggressiver; erinnert stärker an Funk oder Gegensprechanlage.
- **Benutzerdefiniert:** Verwendet deine eigenen Einstellungen im OBS-Filterfenster.

### Effektstärke

Bestimmt, wie stark der ausgewählte Telefonklang angewendet wird. `0 %` bedeutet nahezu unverändert, `100 %` entspricht der vollen Stärke des Presets.

Bei **Benutzerdefiniert** öffnest du in OBS bei deiner Discord-Audioquelle **Filter → Discord Telefonhoerer**. Dort kannst du Frequenzbänder, Q-Werte und Ausgangspegel selbst einstellen.

### Mehrband-Filter und Klingelquelle anlegen

Erstellt beziehungsweise aktualisiert zwei Dinge:

1. den Filter `Discord Telefonhoerer` auf der gewählten Discord-Audioquelle;
2. die OBS-Medienquelle `Discord Telefon-Klingeln` für den Klingelton.

Die Klingelquelle bleibt normalerweise unsichtbar und gestoppt. Sie wird nur während des Klingelns kurz aktiviert und danach automatisch wieder ausgeschaltet.

### Bei neuem Teilnehmer klingeln

Ist das Häkchen gesetzt, wird der Klingelton abgespielt, sobald zu dir eine weitere Person in den überwachten Voice-Channel kommt. Beim ersten Ermitteln des bereits vorhandenen Channel-Zustands wird nicht geklingelt.

### Telefonfilter ab zwei Teilnehmern automatisch aktivieren

Ist das Häkchen gesetzt, schaltet das Plugin den Telefonfilter ein, sobald sich mindestens zwei Personen im überwachten Voice-Channel befinden. Sinkt die Zahl wieder auf höchstens eine Person, wird der Filter ausgeschaltet.

### Überwachung beim OBS-Start automatisch verbinden

Ist das Häkchen gesetzt und wurden alle Einstellungen gespeichert, prüft das Plugin beim nächsten OBS-Start den Bot-Token und verbindet sich automatisch mit dem ausgewählten Voice-Channel.

## Bereich „Überwachung“

### Überwachung starten

Speichert die aktuelle Auswahl, richtet Filter und Klingelquelle ein und verbindet den Bot mit der Discord-Ereignisüberwachung. Der Knopf ist grün, wenn die Überwachung gestartet werden kann, und ausgegraut, solange wichtige Angaben fehlen oder die Überwachung bereits läuft.

### Stoppen

Beendet die Discord-Überwachung und schaltet einen aktiven Telefonfilter aus. Der Knopf ist rot, wenn die Überwachung läuft.

### Filter einschalten

Aktiviert den Telefonfilter manuell auf der ausgewählten OBS-Audioquelle. Damit kannst du den Klang auch testen, ohne dass eine zweite Person im Voice-Channel ist.

### Filter ausschalten

Deaktiviert den Telefonfilter manuell. Bei eingeschaltetem Filter wird der Knopf rot dargestellt.

### Klingeln testen

Spielt den ausgewählten Klingelton einmal ab. Die Klingelquelle wird dafür kurz sichtbar und nach dem Ende wieder ausgeblendet und gestoppt.

### Statusanzeigen

- **Discord:** Zeigt an, ob die Discord-Überwachung getrennt, im Verbindungsaufbau oder verbunden ist.
- **Teilnehmer im Channel:** Zeigt die aktuell erkannte Personenzahl im ausgewählten Voice-Channel.
- **Telefonfilter:** Zeigt an, ob der Filter aus oder aktiv ist.

## Bereich „Protokoll“

Das Protokoll zeigt wichtige Vorgänge und Fehler mit Uhrzeit an, beispielsweise Bot-Verbindung, erkannte Beitritte, Klingelton-Wiedergabe, Filterzustand und Update-Prüfung.

## Updates

Das Dock prüft beim OBS-Start und anschließend höchstens einmal täglich automatisch, ob hier eine neue veröffentlichte Version vorhanden ist. Es wird nichts ohne deine Zustimmung installiert.

### Nach Updates suchen

Startet die Prüfung sofort. Der Knopf funktioniert unabhängig von der täglichen Automatik und zeigt auch eine zuvor übersprungene Version wieder an.

### Jetzt installieren

Lädt den Installer der angezeigten Version von diesem öffentlichen GitHub-Repository herunter. Danach vergleicht das Plugin die SHA-256-Prüfsumme mit der von GitHub veröffentlichten Prüfsumme. Nur bei einer exakten Übereinstimmung wird der Installer geöffnet.

Der normale Installationsassistent bleibt sichtbar. OBS muss für das Ersetzen der Plugin-Dateien geschlossen werden.

### Später

Blendet den aktuellen Update-Hinweis aus, ohne die Version dauerhaft zu überspringen. Bei einer späteren Prüfung kann der Hinweis erneut erscheinen.

### Diese Version überspringen

Blendet genau diese Version bei automatischen Prüfungen dauerhaft aus. Eine noch neuere Version wird wieder angezeigt. Über **Nach Updates suchen** kannst du auch die übersprungene Version jederzeit erneut aufrufen.

## Was passiert bei einem Beitritt?

Wenn die Überwachung läuft und eine weitere Person den ausgewählten Voice-Channel betritt:

1. Das Ereignis erscheint im Protokoll.
2. Bei aktivierter Klingel-Option wird der Klingelton abgespielt.
3. Bei aktivierter Filterautomatik wird ab zwei Personen der Telefonfilter eingeschaltet.
4. Verlässt die andere Person den Channel und es bleibt höchstens eine Person übrig, wird der Filter wieder ausgeschaltet.

## Häufige Probleme

### Die Audioquelle fehlt in der Liste

- Prüfe, ob die Quelle in der aktuellen OBS-Szene vorhanden und aktiv ist.
- Prüfe, ob die Quelle im OBS-Audiomixer sichtbar ist.
- Spiele kurz Discord-Audio ab und klicke **Aktualisieren**.
- Verwende möglichst eine eigene Anwendungsaudioaufnahme für Discord.

### Der Klingelton ist nicht zu hören

- Drücke zuerst **Mehrband-Filter und Klingelquelle anlegen**.
- Drücke anschließend **Klingeln testen**.
- Prüfe im OBS-Audiomixer, ob `Discord Telefon-Klingeln` stummgeschaltet ist.
- Wähle testweise wieder **Standard**.

### Der Filter klingt nicht passend

- Probiere **Mild**, **Klassischer Telefonhörer** und **Stark / Funkgerät**.
- Passe zusätzlich die **Effektstärke** an.
- Wähle **Benutzerdefiniert** und bearbeite `Discord Telefonhoerer` im normalen OBS-Filterfenster.

### Der Bot verbindet sich nicht

- Erzeuge im Discord Developer Portal einen neuen Token und trage ihn erneut ein.
- Prüfe, ob der Bot auf dem ausgewählten Server vorhanden ist.
- Stelle sicher, dass der Bot den Voice-Channel sehen darf.
- Klicke nach Änderungen erneut **Token prüfen**.

### Nach einer Installation erscheint weiterhin die alte Version

- Beende OBS vollständig und kontrolliere im Task-Manager `obs64.exe`.
- Führe den neuesten Installer erneut aus.
- Achte darauf, dass wirklich der OBS-Hauptordner ausgewählt ist.
- Der Installer entfernt gezielt alte doppelte DLLs des Telefon-Plugins aus persönlichen OBS-Pluginpfaden. Andere OBS-Plugins und Einstellungen bleiben unberührt.

### Windows warnt vor dem Installer

Der Installer ist derzeit nicht kostenpflichtig code-signiert. Lade ihn ausschließlich aus dem Bereich **Releases** dieses Repositories. Das Plugin prüft bei automatischen Downloads zusätzlich die von GitHub bereitgestellte SHA-256-Prüfsumme.

## Datenschutz und Sicherheit

- Der Bot-Token wird mit Windows DPAPI verschlüsselt gespeichert.
- Der Bot zeichnet kein Discord-Audio und keine Chatnachrichten auf.
- Die Update-Prüfung ruft ausschließlich die öffentliche GitHub-Releases-API dieses Repositories auf.
- Im Plugin ist kein GitHub-Token, Passwort oder persönlicher Zugangsschlüssel enthalten.
- Installer werden vor dem Start anhand ihrer SHA-256-Prüfsumme geprüft.

## Deinstallation

Öffne in Windows **Einstellungen → Apps → Installierte Apps**, suche **OBS Discord Telefon Effekt by BazZTee** und wähle **Deinstallieren**. Persönliche OBS-Szenen und Profile werden dabei nicht gelöscht.
