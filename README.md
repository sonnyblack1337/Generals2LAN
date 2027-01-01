# Generals 2 · Steel Front 18.1

Inoffizieller Vulkan-Umbau für private LAN-Partien mit **2 bis 10 Spielern**. Du brauchst eine eigene deutsche Steam-Installation von **Command & Conquer Generals – Zero Hour**. Die Mod enthält einen eigenen Launcher. Er lädt die benötigten Pakete direkt von GitHub, auch ohne GitHub-Konto, GenLauncher oder separate Reborn-Installation.

**[Generals-2-Launcher.exe für Windows herunterladen](https://github.com/sonnyblack1337/Generals2LAN/releases/latest/download/Generals-2-Launcher.exe)** · [Änderungen und alle Pakete](https://github.com/sonnyblack1337/Generals2LAN/releases/latest)

## Wenn du bereits mitspielst

Schließe das Spiel. Öffne den **Generals 2 Launcher** über den Desktop und wähle **Updates → GitHub → Updates prüfen → Patch installieren**. Starte den Launcher danach über die Desktop-Verknüpfung neu. Falls dein alter Launcher noch eine private GitHub-Anmeldung verlangt oder die Komplettdatei eine ältere Ausgabe öffnet, lade einmal die EXE oben herunter.

Von 8.0 auf 18.1 lädt der Launcher bei unveränderten Dateien 22 Pakete mit zusammen rund 883 MB. Von 18.0 aus sind es vier Pakete mit rund 125 MB. Er prüft die signierte Versionsliste und die SHA-256-Prüfsummen. Eine einmal installierte Ausgabe kannst du auch offline spielen.

## Neu einrichten

1. Installiere Zero Hour auf Deutsch über Steam. Schließe das Spiel und halte auf dem Systemlaufwerk etwa 15 GB frei.
2. Lade die **Generals-2-Launcher.exe** herunter. Beim ersten Start holt der Launcher die Versionsliste von GitHub. Wähle **Installieren** und bei Bedarf die Datei `Generals.exe` aus dem Steam-Ordner von Zero Hour.
3. Der Launcher lädt rund **2,91 GB** in 34 Paketen. Du musst die ZIP-Dateien unter „Assets“ nicht einzeln entpacken. Starte das Spiel künftig über **Generals 2 Launcher** auf deinem Desktop.

Die zusätzlichen Daten liegen unter `%LOCALAPPDATA%\Generals2LAN`. Der Steam-Ordner bleibt unverändert. Für eine Einzelpartie stehen **Gefecht** und **Hauptmenü** zur Verfügung.

## Zusammen spielen

Vergleicht vor dem Beitritt eure vollständige **GW181-Kennung**. Für 18.1 lautet sie `GW181-d7d9f8d8726236ec3b653457`. Erstellt nach dem Update eine neue Einladung. Ein Klick in der Übersicht kopiert sie. Verbindet alle PCs mit demselben LAN oder privaten VPN. Wer Hamachi nutzt, stellt die Verbindung zuerst in Hamachi her.

| Schritt | Gastgeber | Mitspieler |
| --- | --- | --- |
| 1 | Unter **LAN-Lobby** den Netzwerkadapter wählen | Den Adapter des gemeinsamen Netzes am eigenen PC wählen |
| 2 | Name, Plätze, Fraktion, Karte und Regeln auswählen, dann die Lobby erstellen | Namen und Fraktion auswählen |
| 3 | Die Einladung kopieren und privat teilen | **Einladung einfügen**, beitreten und Bereitschaft bestätigen |
| 4 | Die Gruppe freigeben, die Spiellobby öffnen und die Partie anlegen | Nach der Freigabe die Spiellobby öffnen und der Partie beitreten |

Die Platzanzahl schließt den Gastgeber ein. Spielernamen dürfen 2 bis 12 Zeichen aus A–Z, a–z, Ziffern, Bindestrich und Unterstrich haben. Die Karte muss für die Anzahl der Plätze ausgelegt sein. Für zehn Spieler eignen sich beispielsweise **Iron Curtain** und **White Divide** unter den Standardkarten. Ihr könnt die Fraktion im Launcher vorwählen. Bestätigt die Aufstellung und die Teams in der Spiellobby.

Der Treffpunkt im Launcher nutzt TCP-Port 42840 am gewählten Adapter. Teilt IP und Einladungscode nur mit eurer Gruppe. Mit **Direkt zur Spiellobby** könnt ihr den Treffpunkt überspringen. Der optionale Chat braucht einen gemeinsamen beschreibbaren Ordner. Nachrichten sind für alle mit Zugriff darauf lesbar.

## Neu in 18.1 · Combat Atmosphere

* **Filmmodus** Drücke im Gefecht **Strg + Umschalt + F11**, um das HUD aus- und wieder einzublenden. Die Partie läuft weiter. Strg + Mausrad dreht die Kamera in 5°-Schritten. Mit zusätzlicher Umschalttaste sind es 1°. Sicht und Kartengrenzen gelten weiterhin.
* **Gefechtslicht** An den Rohren der Panzer flackert Mündungsfeuer auf. Leuchtspuren sind bei Dunkelheit besonders gut zu sehen. Schwere Einschläge beleuchten kurz die Umgebung und können die Kamera erschüttern. Flugzeuge und Gebäude tragen Positionslichter. Kettenfahrzeuge wirbeln Staub auf.
* **Warnungen** Ein roter Impuls an der Funkmeldung warnt vor Angriffen auf deine Basis. Beförderungen und Trefferserien haben eigene Akzente. Mit **HUD / Ruhig** entfallen das Kamerabeben und ein Teil der bewegten Effekte.
* **Grafikprofil Ausgewogen** Das vierte Profil bietet 2× Kantenglättung und bis zu 4.000 Partikel. Die bisherigen Profile und die Lautstärken bleiben erhalten.

### Für Spieler, die von 8.0 kommen

Die Zwischenstände sind enthalten. Dazu gehören die überarbeiteten Armeen und Gebäude, der deutsche Kommandofunk für 13 Generäle, neue Kampagnenfunktionen und die überarbeiteten Landschaften mit animiertem Gras, Wasserreflexionen, Kettenspuren, Kratern und Wettereffekten. Gegenüber 18.0 bleiben Spielregeln und Einheitenwerte unverändert.

## Herkunft und Quellcode

Geänderte, inoffizielle Fassung auf Basis von Generals Modernized 1.2.0 Classic mit Zero Hour Reborn V7 Alpha v0.3 von No-Life Studios, RB8.1.1-Erweiterungen und angepassten Inhalten aus Enhanced und Generals Revolution Project 3.00. Keine Verbindung zu Electronic Arts oder den ursprünglichen Modteams.

Der zur jeweiligen Ausgabe gehörende Programmquellcode ist als [Quellenpaket der Ausgabe 28](https://github.com/sonnyblack1337/Generals2LAN/releases/download/g2-000028/5796c74556dda385843ced0f539807452c67616b293ac4396bde158e53698b7f.zip) und nach der Installation unter `Quellen` verfügbar. Die Engine enthält die GPLv3 und die Zusatzbedingungen von Electronic Arts unter `Engine/licenses/LICENSE.md`. Die Lizenzhinweise der jeweiligen Komponenten gelten fort. Die Programmlizenzen erstrecken sich nicht pauschal auf fremde Marken, Karten, Modelle und Grafiken.
