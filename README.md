# Generals 2 · Global Warfare 7.0

Inoffizieller Vulkan-Umbau für private LAN-Partien mit **2 bis 10 Spielern**. Du brauchst eine eigene deutsche Steam-Installation von **Command & Conquer Generals – Zero Hour**. Die Mod enthält einen eigenen Launcher. Er lädt die benötigten Pakete direkt von GitHub, auch ohne GitHub-Konto, GenLauncher oder separate Reborn-Installation.

**[Generals-2-Launcher.exe für Windows herunterladen](https://github.com/sonnyblack1337/Generals2LAN/releases/latest/download/Generals-2-Launcher.exe)** · [Änderungen und alle Pakete](https://github.com/sonnyblack1337/Generals2LAN/releases/latest)

## Wenn du bereits mitspielst

Schließe das Spiel. Öffne den **Generals 2 Launcher** über den Desktop und wähle **Updates → GitHub → Updates prüfen → Patch installieren**. Starte den Launcher danach über die Desktop-Verknüpfung neu. Falls dein alter Launcher noch eine private GitHub-Anmeldung verlangt oder die Komplettdatei eine ältere Ausgabe öffnet, lade einmal die EXE oben herunter.

Von 6.0 auf 7.0 lädt der Launcher bei unveränderten Dateien 20 Pakete mit zusammen rund 475 MB. Er prüft die signierte Versionsliste und die SHA-256-Prüfsummen. Eine einmal installierte Ausgabe kannst du auch offline spielen.

## Neu einrichten

1. Installiere Zero Hour auf Deutsch über Steam. Schließe das Spiel und halte auf dem Systemlaufwerk etwa 15 GB frei.
2. Lade die **Generals-2-Launcher.exe** herunter. Beim ersten Start holt der Launcher die Versionsliste von GitHub. Wähle **Installieren** und bei Bedarf die Datei `Generals.exe` aus dem Steam-Ordner von Zero Hour.
3. Der Launcher lädt rund **2,55 GB** in 34 Paketen. Du musst die ZIP-Dateien unter „Assets“ nicht einzeln entpacken. Starte das Spiel künftig über **Generals 2 Launcher** auf deinem Desktop.

Die zusätzlichen Daten liegen unter `%LOCALAPPDATA%\Generals2LAN`. Der Steam-Ordner bleibt unverändert. Für eine Einzelpartie stehen **Gefecht** und **Hauptmenü** zur Verfügung.

## Zusammen spielen

Vergleicht vor dem Beitritt eure vollständige **GW70-Kennung**. Ein Klick in der Übersicht kopiert sie. Verbindet alle PCs mit demselben LAN oder privaten VPN. Wer Hamachi nutzt, stellt die Verbindung zuerst in Hamachi her.

| Schritt | Gastgeber | Mitspieler |
| --- | --- | --- |
| 1 | Unter **LAN-Lobby** den Netzwerkadapter wählen | Den Adapter des gemeinsamen Netzes am eigenen PC wählen |
| 2 | Einen Namen, 2 bis 10 Plätze und die Karte wählen und die Lobby erstellen | Einen eigenen Spielernamen eintragen |
| 3 | Die Einladung kopieren und privat teilen | **Einladung einfügen**, beitreten und Bereitschaft bestätigen |
| 4 | Die Gruppe freigeben, die Spiellobby öffnen und die Partie anlegen | Nach der Freigabe die Spiellobby öffnen und der Partie beitreten |

Die Platzanzahl schließt den Gastgeber ein. Spielernamen dürfen 2 bis 12 Zeichen aus A–Z, a–z, Ziffern, Bindestrich und Unterstrich haben. Die Karte muss für die Anzahl der Plätze ausgelegt sein. Für zehn Spieler eignen sich beispielsweise **Iron Curtain** und **White Divide** unter den Standardkarten. Die Teams und Fraktionen wählt ihr in der Partie.

Der Treffpunkt im Launcher nutzt TCP-Port 42840 am gewählten Adapter. Teilt IP und Einladungscode nur mit eurer Gruppe. Mit **Direkt zur Spiellobby** könnt ihr den Treffpunkt überspringen. Der optionale Chat braucht einen gemeinsamen beschreibbaren Ordner. Nachrichten sind für alle mit Zugriff darauf lesbar.

## Neu in 7.0 · Total War

- **Fünf Großkarten** für je zehn Spieler ergänzen die bisherigen elf. Sperrwerk bietet schmale Kanäle für Brückenleger. Neonhafen und Kap Meridian verbinden See- und Landkämpfe. Stahlkessel und Polarkreis legen den Schwerpunkt auf Industriegebiete und verschneite Passstraßen.
- **Feldlogistik** mit Nachschubwagen, Schwertransportern, Minenräumern, Brückenlegern sowie ausfahrbaren Artilleriestellungen. Mauerabschnitte verbinden sich bei passendem Abstand und gemeinsamer Ausrichtung. In der Küstenwerft gibt es Kreuzer, Korvetten und Landungsboote.
- **Sieben Sterne** ab 12.000 EP und je eine eigene Doktrin mit aktivem Spezialbefehl für alle 13 Armeen. Wähle dein Felddepot und drücke **Strg + Umschalt + T**, danach dasselbe am Hauptquartier. Ab Rang 7 aktiviert **Strg + Umschalt + L** den Befehl an der aufgeklärten Bildschirmmitte.
- **Spielregeln** für alle Teilnehmer. Der erste menschliche Platz kann in den ersten 30 Sekunden mit **Strg + Umschalt + G** den Modus wechseln, mit **S** oder **F** und denselben Zusatztasten Superwaffen sperren oder Treibstoff aktivieren. Für Überleben stellt alle Menschen in ein Team und alle Computer in ein zweites.
- **Gefechtsdarstellung und KI** mit Gebäudedetails, animierten Toren, Spuren, Mündungslicht, Rauch und Trümmern. Zusatzeffekte passen sich der Last an. Die KI greift in Gruppen an und nimmt Energie und Wirtschaft ins Visier.
- **Launcher 2.0** mit lokaler Dienstakte, Erfolgen, Kartenvorschau in der Lobby, Chatfilter und Favoriten im gemeinsamen Chatordner. Die Versionsprüfung kennt auch ältere Einladungen und lehnt gemischte Spielstände ab.

Das Einsatzhandbuch unter **Esc** erklärt das Update in den Kapiteln 56 bis 60. Beginnt eine neue Partie mit neuer Einladung. Alle brauchen dieselbe GW70-Kennung und dieselbe Karte.

## Herkunft und Quellcode

Geänderte, inoffizielle Fassung auf Basis von Generals Modernized 1.2.0 Classic mit Zero Hour Reborn V7 Alpha v0.3 von No-Life Studios, RB8.1.1-Erweiterungen und angepassten Inhalten aus Enhanced und Generals Revolution Project 3.00. Keine Verbindung zu Electronic Arts oder den ursprünglichen Modteams.

Der zur jeweiligen Ausgabe gehörende Programmquellcode ist als [Quellenpaket der Ausgabe 11](https://github.com/sonnyblack1337/Generals2LAN/releases/download/g2-000011/ad21f6e6b4b9f21ea085a1623e724cbe8dccf9557fd8052ab02d7a602bdc4f69.zip) und nach der Installation unter `Quellen` verfügbar. Die Engine enthält die GPLv3 und die Zusatzbedingungen von Electronic Arts unter `Engine/licenses/LICENSE.md`. Die Lizenzhinweise der jeweiligen Komponenten gelten fort. Die Programmlizenzen erstrecken sich nicht pauschal auf fremde Marken, Karten, Modelle und Grafiken.
