# Generals 2 · Vulkan LAN

Private LAN-Runde für bis zu acht Spieler mit der deutschen Steam-Version von Command & Conquer Generals – Zero Hour.

**[Bei GitHub anmelden und Launcher herunterladen](https://github.com/login?return_to=https%3A%2F%2Fgithub.com%2Fsonnyblack1337%2FGenerals2LAN%2Freleases%2Flatest%2Fdownload%2FGenerals-2-Launcher.exe)**

[Direktdownload für angemeldete Mitglieder](https://github.com/sonnyblack1337/Generals2LAN/releases/latest/download/Generals-2-Launcher.exe) · [Aktuelle Ausgabe](https://github.com/sonnyblack1337/Generals2LAN/releases/latest)

**Fehler 404 beim Download?** Öffne den Link in dem Browser, in dem du mit deinem eingeladenen GitHub-Konto angemeldet bist. Nimm zuerst die Einladung an. Bei einem privaten Repository kann GitHub sonst den Fehler 404 anzeigen. Falls der Download nach der Anmeldung nicht startet, öffne die aktuelle Ausgabe und klicke unter **Assets** auf **Generals-2-Launcher.exe**.

**Ohne GitHub-Konto** kannst du das vollständige Offline-Paket vom Gastgeber verwenden. Entpacke die ganze ZIP und starte **Generals 2 Launcher.exe** im entpackten Ordner. Wähle **Installieren**. Falls nötig, öffne über **Ordner** die mitgelieferte **release.json**. Für diese Installation ist keine GitHub-Anmeldung nötig.

## Einmal einrichten

1. Nimm die Einladung zum privaten Repository an und melde dich mit diesem GitHub-Konto an.
2. Installiere Zero Hour auf Deutsch über Steam und schließe das Spiel. Halte auf dem Systemlaufwerk 15 GB frei. Du brauchst weder GenLauncher noch eine separate Reborn-Installation.
3. Lade aus der aktuellen Ausgabe nur **Generals-2-Launcher.exe** herunter. Öffne sie und wähle **GitHub verbinden**. Der voreingestellte Gastgeber ist **sonnyblack1337**.
4. Der Launcher lädt bei Bedarf die offizielle GitHub CLI und prüft sie vor dem Start. Bestätige die GitHub-Anmeldung deines Kontos. Den Einmalcode ausschließlich auf [github.com/login/device](https://github.com/login/device) eingeben. Gib niemals Codes oder Zugangsdaten weiter.
5. Klicke **Installieren**. Falls die Steam-Bibliothek nicht automatisch gefunden wird, wähle die Datei `Generals.exe` aus dem Zero-Hour-Ordner.

Der Launcher prüft Signatur und Paketdateien und richtet die Verknüpfung **Generals 2 Launcher** auf dem Desktop ein. Die Steam-Installation bleibt erhalten. Die zusätzlichen Daten liegen unter `%LOCALAPPDATA%\Generals2LAN`.

## Eine gemeinsame Runde

Alle müssen sich im selben LAN oder im selben privaten VPN befinden. Für Hamachi zuerst die Verbindung in Hamachi herstellen. GitHub stellt die Downloads bereit. Es vermittelt keine Spiele über das öffentliche Internet.

| Schritt | Gastgeber | Mitspieler |
| --- | --- | --- |
| 1 | Unter **LAN-Lobby** den eigenen Adapter wählen | Den passenden Adapter auf dem eigenen PC wählen |
| 2 | Spielername und Lobbyname eintragen, 2–8 Plätze wählen und die Lobby erstellen | Eigenen Spielernamen eintragen |
| 3 | Host-IP und Code privat weitergeben | Host-IP und Code eintragen, beitreten und **Ich bin bereit** anklicken |
| 4 | Sobald alle bereit sind, die Gruppe freigeben und im Spiel eine Partie erstellen | Nach Freigabe die Spiellobby öffnen und die Partie des Gastgebers auswählen |

Der Spielername darf 2 bis 12 Zeichen aus A–Z, a–z, Ziffern, Bindestrich und Unterstrich enthalten. Die Teilnehmerzahl der Gruppe schließt den Gastgeber ein. Die Spielplätze, Teams, Fraktionen und Karte legt ihr in der eigentlichen Partie fest. Für acht Spieler eignet sich die Standardkarte **Eisgrat Flanken.map (8)**.

Der Treffpunkt im Launcher nutzt TCP 42819 am ausgewählten Adapter. Die Gruppe ist für vertraute private Netze gedacht. Der Code schützt keinen öffentlichen Server. Falls die Verbindung scheitert, kontrolliert eure Adapterwahl und die Verbindung zum Gastgeber. Über **Direkt zur Spiellobby** könnt ihr den Treffpunkt überspringen.

## Updates und Hilfe

- Der Launcher prüft beim Start und regelmäßig auf neue Ausgaben. Schließe vor einem Update das Spiel, wähle **Patch installieren** und öffne den Launcher danach erneut. Unveränderte Pakete werden lokal übernommen.
- Bei einer Störung bleibt die installierte Version nutzbar. Über **Ordner** kannst du auch eine vollständige lokale Quelle mit signierter `release.json` auswählen.
- Der optionale **User-Chat** benötigt einen gemeinsamen beschreibbaren Ordner. Nachrichten sind dort für alle mit Zugriff lesbar. Chatdateien, Spielstände und persönliche Einstellungen gehören nicht in dieses Repository.
- Solo und Einsätze findest du unten unter **Spielmenü**.

