# Generals 2 · Global Warfare 6.0

Inoffizieller Vulkan-Umbau für private LAN-Partien mit **2 bis 10 Spielern**. Du brauchst eine eigene deutsche Steam-Installation von **Command & Conquer Generals – Zero Hour**. Die Mod enthält einen eigenen Launcher. Er lädt die benötigten Pakete direkt von GitHub, auch ohne GitHub-Konto, GenLauncher oder separate Reborn-Installation.

**[Generals-2-Launcher.exe für Windows herunterladen](https://github.com/sonnyblack1337/Generals2LAN/releases/latest/download/Generals-2-Launcher.exe)** · [Änderungen und alle Pakete](https://github.com/sonnyblack1337/Generals2LAN/releases/latest)

## Wenn du bereits mitspielst

Schließe das Spiel. Öffne den **Generals 2 Launcher** über den Desktop und wähle **Updates → GitHub → Updates prüfen → Patch installieren**. Starte den Launcher danach über die Desktop-Verknüpfung neu. Falls dein alter Launcher noch eine private GitHub-Anmeldung verlangt oder die Komplettdatei eine ältere Ausgabe öffnet, lade einmal die EXE oben herunter.

Von der öffentlichen Version 4.2 auf 6.0 lädt der Launcher bei unveränderten Dateien 21 Pakete mit zusammen rund 482 MB. Er prüft die signierte Versionsliste und die SHA-256-Prüfsummen. Eine einmal installierte Ausgabe kannst du auch offline spielen.

## Neu einrichten

1. Installiere Zero Hour auf Deutsch über Steam. Schließe das Spiel und halte auf dem Systemlaufwerk etwa 15 GB frei.
2. Lade die **Generals-2-Launcher.exe** herunter. Beim ersten Start holt der Launcher die Versionsliste von GitHub. Wähle **Installieren** und bei Bedarf die Datei `Generals.exe` aus dem Steam-Ordner von Zero Hour.
3. Der Launcher lädt rund **2,53 GB** in 34 Paketen. Du musst die ZIP-Dateien unter „Assets“ nicht einzeln entpacken. Starte das Spiel künftig über **Generals 2 Launcher** auf deinem Desktop.

Die zusätzlichen Daten liegen unter `%LOCALAPPDATA%\Generals2LAN`. Der Steam-Ordner bleibt unverändert. Für eine Einzelpartie stehen **Gefecht** und **Hauptmenü** zur Verfügung.

## Zusammen spielen

Vergleicht vor dem Beitritt eure vollständige **GW60-Kennung**. Ein Klick in der Übersicht kopiert sie. Verbindet alle PCs mit demselben LAN oder privaten VPN. Wer Hamachi nutzt, stellt die Verbindung zuerst in Hamachi her.

| Schritt | Gastgeber | Mitspieler |
| --- | --- | --- |
| 1 | Unter **LAN-Lobby** den Netzwerkadapter wählen | Den Adapter des gemeinsamen Netzes am eigenen PC wählen |
| 2 | Einen Namen, 2 bis 10 Plätze und die Karte wählen und die Lobby erstellen | Einen eigenen Spielernamen eintragen |
| 3 | Die Einladung kopieren und privat teilen | **Einladung einfügen**, beitreten und Bereitschaft bestätigen |
| 4 | Die Gruppe freigeben, die Spiellobby öffnen und die Partie anlegen | Nach der Freigabe die Spiellobby öffnen und der Partie beitreten |

Die Platzanzahl schließt den Gastgeber ein. Spielernamen dürfen 2 bis 12 Zeichen aus A–Z, a–z, Ziffern, Bindestrich und Unterstrich haben. Die Karte muss für die Anzahl der Plätze ausgelegt sein. Für zehn Spieler eignen sich beispielsweise **Iron Curtain** und **White Divide** unter den Standardkarten. Die Teams und Fraktionen wählt ihr in der Partie.

Der Treffpunkt im Launcher nutzt TCP-Port 42840 am gewählten Adapter. Teilt IP und Einladungscode nur mit eurer Gruppe. Mit **Direkt zur Spiellobby** könnt ihr den Treffpunkt überspringen. Der optionale Chat braucht einen gemeinsamen beschreibbaren Ordner. Nachrichten sind für alle mit Zugriff darauf lesbar.

## Neu in 6.0

- **Frontausbau** – Der Pionier baut Bunker, Mauern, Tore und Militärflugplätze. Am Tor öffnet und schließt **Strg + Umschalt + I** den Durchgang.
- **Rettung** – Das mobile Feldlazarett heilt im Stand. Fahre mit dem Bergefahrzeug bis auf 175 an ein verwertbares Panzerwrack heran. **Strg + Umschalt + T** holt einen Panzer mit 45 % seiner Trefferpunkte zurück.
- **Nachschub** – Sichere neutrale Lager mit sichtbarer Infanterie acht Sekunden lang. Alle 20 ungestörten Sekunden bekommst du 150 $ und ein Ersatzteil. Ein Teil bezahlt die nächste Bergung oder den nächsten Drohneneinsatz.
- **Forschung** – Wähle dein Felddepot. **Strg + Umschalt + I** zeigt deine Spezialtechnik. **Strg + Umschalt + T** aktiviert sie für 1.600 $. Am Militärflugplatz startet das gleiche Kürzel zwei steuerbare Drohnen für 40 Sekunden.
- **KI** – Verbündete Computerarmeen leisten einander Hilfe und greifen über verschiedene Flanken an. Sie reagieren auf gesichtete Flugzeuge und nutzen ihre eigenen Ressourcen für Flugabwehr und Felddepots.
- **Darstellung** – Neue Baukarten, sichtbare Fahrspuren, bewegliche Gebäudeteile, Wetter und Beleuchtung. Dazu kommen die Forschungsübersicht, das Einsatzbriefing und Platzierungen mit Auszeichnungen in der Gefechtsbilanz.

Das Update enthält auch die bisherigen Zwischenstände 5.0 bis 5.2. Das Einsatzhandbuch unter **Esc** erklärt die neuen Systeme in Kapitel 46 bis 55. Beginnt eine neue Partie mit einer neuen Einladung. Alle brauchen dieselbe GW60-Kennung und dieselbe Karte.

## Herkunft und Quellcode

Geänderte, inoffizielle Fassung auf Basis von Generals Modernized 1.2.0 Classic mit Zero Hour Reborn V7 Alpha v0.3 von No-Life Studios, RB8.1.1-Erweiterungen und angepassten Inhalten aus Enhanced und Generals Revolution Project 3.00. Keine Verbindung zu Electronic Arts oder den ursprünglichen Modteams.

Der zur jeweiligen Ausgabe gehörende Programmquellcode ist als [Quellenpaket der Ausgabe 10](https://github.com/sonnyblack1337/Generals2LAN/releases/download/g2-000010/e5bc6c535ef97b02783dc15cdcda4f0cbc8657a3814f690dc9afc73466364dc5.zip) und nach der Installation unter `Quellen` verfügbar. Die Engine enthält die GPLv3 und die Zusatzbedingungen von Electronic Arts unter `Engine/licenses/LICENSE.md`. Die Lizenzhinweise der jeweiligen Komponenten gelten fort. Die Programmlizenzen erstrecken sich nicht pauschal auf fremde Marken, Karten, Modelle und Grafiken.
