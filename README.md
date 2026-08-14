# 📞 OBS Discord Telefon Effekt by BazZTee

Offizieller öffentlicher **Download- und Hilfebereich** für das OBS-Plugin **Discord Telefon bei BazZTee**.

Das Plugin überwacht mit einem eigenen Discord-Bot einen ausgewählten Voice-Channel. Sobald eine weitere Person beitritt, kann automatisch ein **Klingelton** abgespielt und auf einer ausgewählten OBS-Audioquelle ein **Telefonhörer-Effekt** aktiviert werden.

Die verfügbaren Discord-Server werden nach einer Bot-Einladung automatisch aktualisiert und können über **Aktualisieren** jederzeit manuell neu geladen werden.

> 🔒 **Hinweis:** Dieses Repository enthält ausschließlich fertige Downloads, Versionshinweise und die Bedienungsanleitung.  
> Der private Quellcode und persönliche Einstellungen werden hier nicht veröffentlicht.

---

<a id="inhalt"></a>

## 📑 Inhaltsverzeichnis

- [⬇️ Download & Installation](#download)
  - [🛡️ Windows SmartScreen-Warnung](#smartscreen)
  - [📁 Meldung „Ordner existiert bereits“](#ordner)
- [🚀 Empfohlene Ersteinrichtung](#ersteinrichtung)
- [🤖 1. Discord-Bot anlegen](#discord-bot)
- [🔊 2. Discord-Voice-Channel auswählen](#voice-channel)
- [🎚️ 3. OBS-Audio einrichten](#obs-audio)
  - [Audioquelle auswählen](#audioquelle)
  - [Klingelton](#klingelton)
  - [Telefonklang](#telefonklang)
  - [Effektstärke](#effektstaerke)
  - [Filter & Klingelquelle anlegen](#filter-anlegen)
- [⚙️ Automatische Funktionen](#automatik)
- [📡 Überwachung & Steuerung](#ueberwachung)
- [📋 Protokoll](#protokoll)
- [🔄 Updates](#updates)
- [☎️ Was passiert bei einem Beitritt?](#beitritt)
- [🛠️ Häufige Probleme](#probleme)
- [🔐 Datenschutz & Sicherheit](#sicherheit)
- [🗑️ Deinstallation](#deinstallation)

---

<a id="download"></a>

## ⬇️ Download & Installation

Die jeweils aktuelle Version findest du im Bereich **Releases** dieses GitHub-Repositories.

**Aktuelle Version: 1.3.3**

SHA-256 des Installers:

`66f110d1cece73e6e242dadd8171705dea427c122e0273f1f2f1240a0fc1ecd4`

### Installation Schritt für Schritt

1. Öffne rechts auf dieser Seite den Bereich **Releases**.
2. Öffne die **neueste Version**.
3. Lade unter **Assets** die Datei

   `OBS.Discord.Telefon.Effekt.by.BazZTee.-.Setup.…x64.exe`

   herunter.

   > ℹ️ Die Punkte im Dateinamen sind normal. GitHub ersetzt Leerzeichen bei Release-Dateien automatisch durch Punkte.

4. Beende **OBS Studio vollständig**.

   Falls Probleme auftreten, prüfe im Windows-Task-Manager, ob `obs64.exe` wirklich beendet wurde.

5. Starte die heruntergeladene EXE.
6. Der Installer muss als Ziel den **OBS-Hauptordner** verwenden.

   Normalerweise lautet dieser:

   `C:\Program Files\obs-studio`

7. Schließe die Installation ab.
8. Starte OBS anschließend neu.
9. Öffne in OBS:

   **Docks → Discord Telefon bei BazZTee**

> ✅ Eine vorhandene Version kann direkt **überinstalliert** werden.  
> Bot-Token, Szenen, Profile und Dock-Einstellungen bleiben dabei erhalten.

---

<a id="smartscreen"></a>

### 🛡️ Wenn Windows beim Start des Installers warnt

Der Installer ist derzeit **nicht digital signiert**, da dafür ein kostenpflichtiges Code-Signing-Zertifikat erforderlich wäre.

Deshalb kann Microsoft Defender SmartScreen beim ersten Start folgende Meldung anzeigen:

> **„Der Computer wurde durch Windows geschützt“**

Gehe nur weiter, wenn du die EXE direkt aus dem Bereich **Releases dieses offiziellen GitHub-Repositories** heruntergeladen hast.

#### So gehst du vor

1. Prüfe, dass die Datei ungefähr folgenden Namen trägt:

   `OBS.Discord.Telefon.Effekt.by.BazZTee.-.Setup.…x64.exe`

2. Stelle sicher, dass sie aus diesem offiziellen GitHub-Repository stammt.
3. Klicke im SmartScreen-Fenster auf **Weitere Informationen**.
4. Klicke anschließend auf **Trotzdem ausführen**.
5. Bestätige eine eventuell folgende Windows-Benutzerkontenabfrage mit **Ja**.

<img width="300" alt="Windows SmartScreen Warnung" src="https://github.com/user-attachments/assets/c085502a-122c-42ae-9350-4ae2c8f9e55e" />

> ⚠️ Wähle **Nicht ausführen**, wenn die Datei von einer anderen Webseite, aus einer unbekannten Nachricht oder aus einem fremden Repository stammt.

---

<a id="ordner"></a>

### 📁 Meldung „Ordner existiert bereits“

Bei einer Erstinstallation und besonders beim Überinstallieren ist es völlig normal, dass der OBS-Ordner bereits vorhanden ist.

Zeigt der Installer den üblichen Ordner

`C:\Program Files\obs-studio`

an, klicke auf **Ja**, um in diesen vorhandenen OBS-Ordner zu installieren.

<img width="300" alt="Installer Meldung Ordner existiert bereits" src="https://github.com/user-attachments/assets/1844e0a5-ec15-4093-b685-5f61b6090a8e" />

#### ❗ Wann solltest du „Nein“ wählen?

Klicke auf **Nein**, wenn ein anderer oder unbekannter Ordner angezeigt wird.

Wähle anschließend manuell den tatsächlichen OBS-Hauptordner aus.

Darin muss folgende Datei vorhanden sein:

`bin\64bit\obs64.exe`

> ✅ Die Installation in den vorhandenen OBS-Ordner löscht **keine Szenen, Profile oder persönlichen Einstellungen**.  
> Sie ergänzt beziehungsweise ersetzt ausschließlich die Dateien des Discord-Telefon-Plugins.

OBS muss während der Installation vollständig beendet sein.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="ersteinrichtung"></a>

## 🚀 Empfohlene Reihenfolge bei der ersten Einrichtung

Wenn du das Plugin zum ersten Mal verwendest, gehe am besten in dieser Reihenfolge vor:

1. 🤖 Discord-Bot im Discord Developer Portal anlegen.
2. 🔑 Bot-Token in das OBS-Dock eintragen und prüfen.
3. ➕ Bot über das Dock auf den eigenen Discord-Server einladen.
4. 🔄 Kurz warten, bis die Serverliste automatisch aktualisiert wurde. Falls nötig, **Aktualisieren** drücken.
5. 🖥️ Discord-Server auswählen.
6. 🔊 Voice-Channel auswählen.
7. 🎚️ Eine Discord-Audioquelle aus dem OBS-Audiomixer auswählen.
8. 🔔 Klingelton einstellen.
9. ☎️ Telefonklang und Effektstärke einstellen.
10. 🛠️ **Mehrband-Filter und Klingelquelle anlegen** drücken.
11. 🧪 Mit **Klingeln testen** den Klingelton ausprobieren.
12. 🧪 Mit **Filter einschalten** den Telefonklang testen.
13. ⚙️ Die gewünschten Automatik-Häkchen aktivieren.
14. ▶️ **Überwachung starten** drücken.

Danach kann das Plugin automatisch auf Discord-Beitritte reagieren.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="discord-bot"></a>

## 🤖 1. Discord-Bot anlegen

Für die Überwachung des Voice-Channels benötigt das Plugin einen eigenen Discord-Bot.

### Schritt für Schritt

1. Öffne das [Discord Developer Portal](https://discord.com/developers/applications).
2. Melde dich mit deinem Discord-Konto an.
3. Klicke oben rechts auf **New Application**.
4. Vergib einen Namen, zum Beispiel:

   `OBS Telefon`

5. Bestätige die Bedingungen und erstelle die Anwendung.
6. Öffne links den Bereich **Bot**.
7. Falls noch kein Bot vorhanden ist, lege dort einen Bot an.
8. Klicke im Bereich **Token** auf **Reset Token**.
9. Bestätige den Vorgang.
10. Kopiere den Token sofort.

> ⚠️ Discord zeigt den vollständigen Token später nicht erneut an.

11. Öffne das Plugin-Dock in OBS.
12. Füge den Token in das verdeckte Eingabefeld unter **1. Discord-Bot** ein.
13. Klicke auf **Token prüfen**.
14. Sobald die Prüfung erfolgreich war, erscheint **Bot einladen ↗**.
15. Klicke auf **Bot einladen ↗**.
16. Wähle deinen Discord-Server aus.
17. Bestätige die Einladung.
18. Kehre zu OBS zurück.
19. Warte kurz, bis das Dock die Serverliste automatisch aktualisiert und den neu erkannten Server auswählt.
20. Falls der Server nicht erscheint, klicke neben der Serverauswahl auf **Aktualisieren**.
21. Wähle anschließend den gewünschten Voice-Channel aus.

Danach sollten deine verfügbaren **Server und Voice-Channels** auswählbar sein.

---

### ℹ️ Discord Intents

Die privilegierten Discord-Schalter

- **Presence Intent**
- **Server Members Intent**
- **Message Content Intent**

werden für dieses Plugin **nicht benötigt**.

Der Bot muss den Voice-Channel außerdem **nicht selbst betreten**.

Er:

- zeichnet kein Discord-Audio auf,
- liest keine Chatnachrichten,
- und beobachtet ausschließlich, wer den ausgewählten Voice-Channel betritt oder verlässt.

---

### 🔐 Wichtig: Bot-Token schützen

Behandle den Bot-Token wie ein **Passwort**.

Sollte der Token versehentlich veröffentlicht werden:

1. Öffne das Discord Developer Portal.
2. Erzeuge sofort einen neuen Token.
3. Trage den neuen Token anschließend im OBS-Dock ein.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="voice-channel"></a>

## 🔊 2. Discord-Voice-Channel auswählen

Nach erfolgreicher Einrichtung des Bots kannst du festlegen, welchen Voice-Channel das Plugin überwachen soll.

### 🖥️ Server

Hier wählst du den Discord-Server aus, auf den du den Bot eingeladen hast.

Nach einer Bot-Einladung aktualisiert das Dock die Serverliste automatisch. Mit **Aktualisieren** kannst du die Liste zusätzlich jederzeit manuell neu laden.

### 🔊 Voice-Channel

Hier wählst du den Sprachkanal aus, den das Plugin überwachen soll.

> 💡 Wenn ein Server oder Voice-Channel fehlt, prüfe zuerst, ob der Bot wirklich auf dem Server vorhanden ist.  
> Klicke anschließend neben der Serverauswahl auf **Aktualisieren**.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="obs-audio"></a>

## 🎚️ 3. OBS-Audio einrichten

Für den Telefonhörer-Effekt muss das Plugin wissen, über welche OBS-Audioquelle dein Discord-Ton läuft.

> 💡 **Empfehlung:** Verwende in OBS möglichst eine eigene Audioquelle nur für Discord, beispielsweise **Anwendungsaudioaufnahme**.

Wenn du stattdessen `Desktop Audio` auswählst, wird der Telefonfilter auf den **gesamten Desktop-Sound** angewendet.

Die Auswahlliste des Plugins wird automatisch aktualisiert und zeigt nur aktive Quellen, die sich im OBS-Audiomixer befinden.

---

<a id="audioquelle"></a>

### 🎤 Audioquellen-Auswahl

Wähle hier die OBS-Quelle aus, über die Discord zu hören ist.

Auf genau diese Quelle wird anschließend der **Mehrband-Telefonfilter** gelegt.

#### 🔄 Aktualisieren

Der Button **Aktualisieren** liest die Audiomixer-Quellen sofort neu ein.

Normalerweise ist das nicht nötig, da die Liste automatisch aktualisiert wird.

Der Button ist besonders hilfreich, wenn du:

- gerade erst eine neue Audioquelle angelegt hast,
- eine Szene gewechselt hast,
- oder eine neue Quelle noch nicht in der Liste erscheint.

---

<a id="klingelton"></a>

### 🔔 Klingelton

#### Klingelton-Datei

Das Feld zeigt die aktuell ausgewählte Audiodatei an.

Bleibt das Feld leer, verwendet das Plugin automatisch den mitgelieferten **Standard-Klingelton**.

#### 📂 Auswählen …

Öffnet die Windows-Dateiauswahl, damit du einen eigenen Klingelton auswählen kannst.

Unterstützt werden unter anderem:

- WAV
- MP3
- OGG
- FLAC
- M4A
- AAC

#### ↩️ Standard

Entfernt die Auswahl einer eigenen Audiodatei und aktiviert wieder den mitgelieferten **Standard-Klingelton**.

---

<a id="telefonklang"></a>

### ☎️ Telefonklang

Das Plugin bietet verschiedene Klang-Presets:

#### 🟢 Mild

Leichter Telefoncharakter.  
Die Sprache bleibt vergleichsweise voll und natürlich.

#### 🟡 Klassischer Telefonhörer

Deutlich hörbarer und typischer Telefonklang.

#### 🔴 Stark / Funkgerät

Enger und aggressiver Klang.  
Er erinnert stärker an ein Funkgerät oder eine Gegensprechanlage.

#### 🔧 Benutzerdefiniert

Verwendet deine eigenen Einstellungen aus dem normalen OBS-Filterfenster.

---

<a id="effektstaerke"></a>

### 🎛️ Effektstärke

Mit der **Effektstärke** bestimmst du, wie stark der ausgewählte Telefonklang angewendet wird.

- `0 %` → nahezu unverändert
- `100 %` → volle Stärke des ausgewählten Presets

Bei **Benutzerdefiniert** kannst du den Filter direkt in OBS bearbeiten:

**Discord-Audioquelle → Filter → Discord Telefonhoerer**

Dort kannst du unter anderem:

- Frequenzbänder,
- Q-Werte,
- und Ausgangspegel

selbst einstellen.

---

<a id="filter-anlegen"></a>

### 🛠️ Mehrband-Filter und Klingelquelle anlegen

Der Button **Mehrband-Filter und Klingelquelle anlegen** erstellt beziehungsweise aktualisiert automatisch zwei Dinge:

1. den Filter

   `Discord Telefonhoerer`

   auf der ausgewählten Discord-Audioquelle.

2. die OBS-Medienquelle

   `Discord Telefon-Klingeln`

   für den Klingelton.

Die Klingelquelle bleibt normalerweise **unsichtbar und gestoppt**.

Sie wird nur während des Klingelns kurz aktiviert und anschließend automatisch wieder:

- ausgeblendet,
- und gestoppt.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="automatik"></a>

## ⚙️ Automatische Funktionen

Das Plugin kann verschiedene Aktionen automatisch übernehmen.

---

### 🔔 Bei neuem Teilnehmer klingeln

Ist dieses Häkchen aktiviert, wird der Klingelton abgespielt, sobald eine weitere Person zu dir in den überwachten Voice-Channel kommt.

> ℹ️ Beim ersten Ermitteln des bereits vorhandenen Channel-Zustands wird **nicht geklingelt**.

---

### ☎️ Telefonfilter ab zwei Teilnehmern automatisch aktivieren

Dieses Häkchen ist ab Version **1.3.3 standardmäßig aktiviert**.

Ist es aktiviert, schaltet das Plugin den Telefonfilter automatisch ein, sobald sich mindestens **zwei Personen** im überwachten Voice-Channel befinden.

Sinkt die Anzahl wieder auf höchstens **eine Person**, wird der Filter automatisch ausgeschaltet. Wenn du das Häkchen bewusst entfernst, bleibt diese Auswahl gespeichert.

---

### 🚀 Überwachung beim OBS-Start automatisch verbinden

Ist dieses Häkchen aktiviert und wurden alle Einstellungen gespeichert, versucht das Plugin beim nächsten OBS-Start automatisch:

1. den Bot-Token zu prüfen,
2. die gespeicherten Einstellungen zu laden,
3. und die Überwachung des ausgewählten Voice-Channels zu starten.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="ueberwachung"></a>

## 📡 Bereich „Überwachung“

Hier steuerst du die eigentliche Discord-Überwachung und kannst Filter und Klingelton manuell testen.

---

### ▶️ Überwachung starten

Der Button:

- speichert die aktuelle Auswahl,
- richtet Filter und Klingelquelle ein,
- und verbindet den Bot mit der Discord-Ereignisüberwachung.

Der Button ist **grün**, wenn die Überwachung gestartet werden kann.

Er ist ausgegraut, wenn:

- wichtige Angaben fehlen,
- oder die Überwachung bereits läuft.

---

### ⏹️ Stoppen

Beendet die Discord-Überwachung.

Ein eventuell aktiver Telefonfilter wird dabei ebenfalls ausgeschaltet.

Der Button wird **rot dargestellt**, wenn die Überwachung läuft.

---

### ☎️ Filter einschalten

Aktiviert den Telefonfilter manuell auf der ausgewählten OBS-Audioquelle.

Damit kannst du den Klang auch testen, ohne dass sich eine zweite Person im Voice-Channel befindet.

---

### 🔇 Filter ausschalten

Deaktiviert den Telefonfilter manuell.

Bei eingeschaltetem Filter wird der Button **rot dargestellt**.

---

### 🔔 Klingeln testen

Spielt den aktuell ausgewählten Klingelton einmal ab.

Die Klingelquelle wird dafür kurz sichtbar und nach dem Ende automatisch wieder:

- ausgeblendet,
- und gestoppt.

---

### 📊 Statusanzeigen

#### Discord

Zeigt den aktuellen Zustand der Discord-Überwachung an, beispielsweise:

- getrennt,
- Verbindungsaufbau,
- verbunden.

#### Teilnehmer im Channel

Zeigt die aktuell erkannte Anzahl an Personen im ausgewählten Voice-Channel.

#### Telefonfilter

Zeigt an, ob der Telefonfilter:

- ausgeschaltet,
- oder aktiv

ist.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="protokoll"></a>

## 📋 Bereich „Protokoll“

Das Protokoll zeigt wichtige Vorgänge und Fehler inklusive Uhrzeit an.

Dazu gehören beispielsweise:

- 🤖 Bot-Verbindung
- 👤 erkannte Beitritte
- 🔔 Klingelton-Wiedergabe
- ☎️ Filterzustand
- 🔄 Update-Prüfung
- ⚠️ Fehler und Hinweise

Das Protokoll ist daher besonders hilfreich, wenn eine Funktion nicht wie erwartet reagiert.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="updates"></a>

## 🔄 Updates

Das Plugin verfügt über eine integrierte Update-Prüfung.

Das Dock prüft:

- beim Start von OBS
- und anschließend höchstens **einmal täglich**

automatisch, ob in diesem öffentlichen GitHub-Repository eine neuere veröffentlichte Version vorhanden ist.

> 🔒 Es wird **nichts ohne deine Zustimmung installiert**.

---

### 🔎 Nach Updates suchen

Startet die Update-Prüfung sofort.

Der Button funktioniert unabhängig von der täglichen automatischen Prüfung.

Er zeigt außerdem auch eine zuvor **übersprungene Version** wieder an.

---

### ⬇️ Jetzt installieren

Wenn eine neue Version gefunden wurde, kann sie über **Jetzt installieren** heruntergeladen werden.

Das Plugin:

1. lädt den Installer der angezeigten Version aus diesem öffentlichen GitHub-Repository herunter,
2. liest die von GitHub veröffentlichte SHA-256-Prüfsumme,
3. berechnet die Prüfsumme der heruntergeladenen Datei,
4. vergleicht beide Werte,
5. und öffnet den Installer nur bei einer **exakten Übereinstimmung**.

> 🛡️ Dadurch wird geprüft, ob die heruntergeladene Datei der auf GitHub veröffentlichten Datei entspricht.

Der normale Installationsassistent bleibt anschließend sichtbar.

OBS muss geschlossen werden, damit die Plugin-Dateien ersetzt werden können.

---

### 🕒 Später

Blendet den aktuellen Update-Hinweis aus.

Die Version wird dadurch **nicht dauerhaft übersprungen**.

Bei einer späteren Update-Prüfung kann der Hinweis erneut erscheinen.

---

### ⏭️ Diese Version überspringen

Blendet genau diese Version bei automatischen Prüfungen dauerhaft aus.

Eine später veröffentlichte, noch neuere Version wird wieder angezeigt.

Über **Nach Updates suchen** kannst du auch die übersprungene Version jederzeit erneut aufrufen.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="beitritt"></a>

## ☎️ Was passiert bei einem Beitritt?

Wenn die Überwachung läuft und eine weitere Person den ausgewählten Voice-Channel betritt, läuft folgendes ab:

1. 👤 Das Ereignis wird erkannt.
2. 📋 Der Beitritt erscheint im Protokoll.
3. 🔔 Bei aktivierter Klingel-Option wird der Klingelton abgespielt.
4. ☎️ Bei aktivierter Filterautomatik wird ab zwei Personen der Telefonfilter eingeschaltet.
5. 🚪 Verlässt die andere Person den Channel wieder und es bleibt höchstens eine Person übrig, wird der Filter automatisch ausgeschaltet.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="probleme"></a>

## 🛠️ Häufige Probleme

Hier findest du Lösungen für typische Probleme.

---

### 🎚️ Die Audioquelle fehlt in der Liste

Prüfe folgende Punkte:

- Ist die Quelle in der aktuellen OBS-Szene vorhanden?
- Ist die Quelle aktiv?
- Ist sie im OBS-Audiomixer sichtbar?
- Spiele kurz Discord-Audio ab.
- Klicke anschließend auf **Aktualisieren**.
- Verwende möglichst eine eigene **Anwendungsaudioaufnahme** für Discord.

---

### 🔔 Der Klingelton ist nicht zu hören

1. Drücke zuerst **Mehrband-Filter und Klingelquelle anlegen**.
2. Drücke anschließend **Klingeln testen**.
3. Prüfe im OBS-Audiomixer, ob `Discord Telefon-Klingeln` stummgeschaltet ist.
4. Wähle testweise wieder **Standard** als Klingelton.

---

### ☎️ Der Filter klingt nicht passend

Probiere zunächst die verschiedenen Presets:

- **Mild**
- **Klassischer Telefonhörer**
- **Stark / Funkgerät**

Passe anschließend zusätzlich die **Effektstärke** an.

Für vollständige Kontrolle kannst du **Benutzerdefiniert** auswählen und anschließend in OBS den Filter

`Discord Telefonhoerer`

im normalen Filterfenster bearbeiten.

---

### 🤖 Der Bot verbindet sich nicht

Prüfe folgende Punkte:

- Erzeuge gegebenenfalls im Discord Developer Portal einen neuen Token.
- Trage den neuen Token erneut in OBS ein.
- Prüfe, ob der Bot auf dem ausgewählten Discord-Server vorhanden ist.
- Stelle sicher, dass der Bot den Voice-Channel sehen darf.
- Klicke nach Änderungen erneut auf **Token prüfen**.

---

### 🔄 Nach einer Installation erscheint weiterhin die alte Version

1. Beende OBS vollständig.
2. Öffne gegebenenfalls den Windows-Task-Manager.
3. Kontrolliere, ob `obs64.exe` wirklich beendet wurde.
4. Führe den neuesten Installer erneut aus.
5. Achte darauf, dass tatsächlich der OBS-Hauptordner ausgewählt ist.

Der Installer entfernt gezielt alte doppelte DLLs des Telefon-Plugins aus persönlichen OBS-Pluginpfaden.

> ✅ Andere OBS-Plugins, Szenen, Profile und Einstellungen bleiben unberührt.

---

### 🛡️ Windows warnt vor dem Installer

Der Installer ist derzeit nicht digital signiert, da dafür ein kostenpflichtiges Code-Signing-Zertifikat erforderlich wäre.

Lade ihn deshalb ausschließlich aus dem Bereich **Releases dieses offiziellen GitHub-Repositories** herunter.

Bei automatischen Downloads prüft das Plugin zusätzlich die von GitHub bereitgestellte **SHA-256-Prüfsumme**.

Weitere Informationen findest du oben unter:

[🛡️ Windows SmartScreen-Warnung](#smartscreen)

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="sicherheit"></a>

## 🔐 Datenschutz & Sicherheit

Das Plugin wurde so aufgebaut, dass möglichst wenige Daten verarbeitet werden.

### 🔑 Bot-Token

Der Discord-Bot-Token wird mit **Windows DPAPI verschlüsselt gespeichert**.

### 🎙️ Discord-Audio

Der Bot zeichnet **kein Discord-Audio** auf.

### 💬 Discord-Nachrichten

Der Bot liest und speichert **keine Chatnachrichten**.

### 🔄 Update-Prüfung

Die Update-Prüfung ruft ausschließlich die öffentliche **GitHub-Releases-API dieses Repositories** auf.

### 🔐 GitHub-Zugangsdaten

Im Plugin befinden sich:

- kein GitHub-Token,
- kein Passwort,
- und kein persönlicher Zugangsschlüssel.

### 🛡️ Installer-Prüfung

Automatisch heruntergeladene Installer werden vor dem Start anhand ihrer **SHA-256-Prüfsumme** geprüft.

Nur wenn die Prüfsumme exakt mit der von GitHub veröffentlichten Prüfsumme übereinstimmt, wird der Installer geöffnet.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)

---

<a id="deinstallation"></a>

## 🗑️ Deinstallation

Wenn du das Plugin nicht mehr verwenden möchtest:

1. Öffne die **Windows-Einstellungen**.
2. Gehe zu **Apps**.
3. Öffne **Installierte Apps**.
4. Suche nach:

   **OBS Discord Telefon Effekt by BazZTee**

5. Wähle **Deinstallieren**.

> ✅ Persönliche OBS-Szenen und Profile werden bei der Deinstallation nicht gelöscht.

---

## 📞 OBS Discord Telefon Effekt by BazZTee

Danke fürs Nutzen des Plugins! ❤️

Bei Problemen empfiehlt es sich zuerst, die Hinweise unter **Häufige Probleme** sowie das **Protokoll im OBS-Dock** zu prüfen.

[⬆️ Zurück zum Inhaltsverzeichnis](#inhalt)
