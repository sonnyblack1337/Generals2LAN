# Generals 2 · Vulkan LAN

Inoffizieller Community-Umbau für private LAN-Partien mit bis zu acht Spielern. Du benötigst eine eigene deutsche Steam-Installation von **Command & Conquer Generals – Zero Hour**.

**[Generals-2-Launcher.exe herunterladen](https://github.com/sonnyblack1337/Generals2LAN/releases/latest/download/Generals-2-Launcher.exe)** · [Alle Dateien der aktuellen Ausgabe](https://github.com/sonnyblack1337/Generals2LAN/releases/latest)

Ab Launcher-Ausgabe 4 sind die Downloads frei zugänglich. Du brauchst weder ein GitHub-Konto noch GenLauncher oder eine separate Installation von Reborn.

## Start in drei Schritten

1. Installiere Zero Hour auf Deutsch über Steam. Schließe das Spiel. Halte auf dem Systemlaufwerk etwa 15 GB frei.
2. Lade die **Generals-2-Launcher.exe** über den Link oben. Die ZIP-Dateien unter Assets sind die Einzelpakete für den Launcher.
3. Starte die EXE und wähle **Installieren**. Falls die Steam-Bibliothek nicht automatisch gefunden wird, wähle die Datei `Generals.exe` aus dem Zero-Hour-Ordner.

Der Download umfasst bei der Erstinstallation etwa 2,44 GB. Die Steam-Installation bleibt erhalten. Der Launcher prüft die Signatur der Versionsliste und die SHA-256-Prüfsummen der Pakete. Deine zusätzlichen Daten liegen unter `%LOCALAPPDATA%\Generals2LAN`.

**Wechsel von Ausgabe 3** – Schließe das Spiel und den alten Launcher. Lade einmal die neue EXE herunter und starte sie. Falls du bisher aus einem lokalen Ordner aktualisiert hast, wähle **GitHub**. Klicke **Patch installieren** und öffne danach die Desktop-Verknüpfung erneut. Unveränderte Pakete werden lokal übernommen. Die alte EXE erwartet noch ein privates Repository.

## LAN-Lobby

Alle müssen sich im selben LAN oder im selben privaten VPN befinden. Für Hamachi zuerst die Verbindung in Hamachi herstellen.

| Schritt | Gastgeber | Mitspieler |
| --- | --- | --- |
| 1 | Unter **LAN-Lobby** den eigenen Adapter wählen | Den passenden Adapter auf dem eigenen PC wählen |
| 2 | Spielername und Lobbyname eintragen, 2–8 Plätze wählen und die Lobby erstellen | Eigenen Spielernamen eintragen |
| 3 | Host-IP und Code privat weitergeben | Host-IP und Code eintragen, beitreten und **Ich bin bereit** anklicken |
| 4 | Gruppe freigeben, die Spiellobby öffnen und im Spiel eine Partie erstellen | Nach Freigabe die Spiellobby öffnen und die Partie des Gastgebers auswählen |

Der Name darf 2 bis 12 Zeichen aus A–Z, a–z, Ziffern, Bindestrich und Unterstrich enthalten. Die Teilnehmerzahl der Gruppe schließt den Gastgeber ein. Spielplätze, Teams, Fraktionen und Karte legt ihr in der eigentlichen Partie fest. Für acht Spieler eignet sich die Standardkarte **Eisgrat Flanken.map (8)**.

Der Treffpunkt im Launcher nutzt TCP 42819 am ausgewählten Adapter und ist für vertrauenswürdige private Netze gedacht. Gib weder Host-IP noch Einladungscode öffentlich weiter. Über **Direkt zur Spiellobby** kannst du den Treffpunkt überspringen.

## Updates und Hilfe

- Beim Start und regelmäßig im Hintergrund sucht der Launcher nach Updates. Schließe vor einem Update das Spiel, wähle **Patch installieren** und starte den Launcher danach erneut.
- Bei einer Störung bleibt die installierte Version nutzbar. Über **Ordner** kannst du auch eine vollständige lokale Quelle mit signierter `release.json` auswählen.
- Der optionale **User-Chat** benötigt einen gemeinsamen beschreibbaren Ordner. Nachrichten sind dort für alle mit Zugriff lesbar. Chatdateien, Spielstände und persönliche Einstellungen gehören nicht in dieses Repository.
- Solo und Einsätze findest du unten unter **Spielmenü**.

## Herkunft und Quellcode

Geänderte, inoffizielle Fassung auf Basis von Generals Modernized 1.2.0 Classic mit Zero Hour Reborn V7 Alpha v0.3 von No-Life Studios, RB8.1.1-Erweiterungen und angepassten Inhalten aus Enhanced und Generals Revolution Project 3.00. Keine Verbindung zu Electronic Arts oder den ursprünglichen Modteams.

Der zur jeweiligen Ausgabe gehörende Programmquellcode ist als [Quellenpaket der Ausgabe 4](https://github.com/sonnyblack1337/Generals2LAN/releases/download/g2-000004/cd01f2af3b66ca081670a11d74e9d338ce37d132d22f5ba4e746966c9e4d1d86.zip) und nach der Installation unter `Quellen` verfügbar. Die Engine enthält die GPLv3 und die Zusatzbedingungen von Electronic Arts unter `Engine/licenses/LICENSE.md`. Die Lizenzhinweise der jeweiligen Komponenten gelten fort. Die Programmlizenzen erstrecken sich nicht pauschal auf fremde Marken, Karten, Modelle und Grafiken.

