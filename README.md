# ATCDCS

Lotsenarbeitsplatz für DCS World auf Basis von DCS Olympus: Radar, Turm, Träger, PAR, Flugstreifen und SRS-Funk.
*An air traffic controller workstation for DCS World, built on DCS Olympus: radar, tower, carrier, PAR, flight strips and SRS radio.*

Hier gibt es nur die fertigen Versionen, keinen Quellcode.
*This repository only hosts the finished builds, not the source code.*

## Download

Unter **[Releases](../../releases)** die neueste `ATCDCS-….zip` herunterladen, entpacken und `ATCDCS.exe` starten. Eine Installation ist nicht nötig, Java ist schon dabei.
*Grab the latest `ATCDCS-….zip` under **[Releases](../../releases)**, unzip it and run `ATCDCS.exe`. No installation is needed; Java is included.*

## Voraussetzungen / Requirements

- Windows 10 oder 11 / *Windows 10 or 11*
- Ein DCS-Server mit **DCS Olympus 2.0.5** und dessen Zugangsdaten (Rolle und Passwort) / *a DCS server running **DCS Olympus 2.0.5**, plus its login (role and password)*
- Für den Funk: SRS auf dem Server (optional) / *for radio: SRS on the server (optional)*

## Erster Start / First start

1. **Datei → Verbindung…**: Serveradresse, Olympus-Rolle und Passwort eintragen. / ***Datei (File) → Verbindung… (Connection…)**: enter the server address, Olympus role and password. The UI starts in German.*
2. Englische Oberfläche: **Darstellung → Sprache / Language**, danach ATCDCS neu starten. / *English UI: **Darstellung (Appearance) → Sprache / Language**, then restart ATCDCS.*
3. **F1** zeigt Verfahren und Funksprüche. Unter **Hilfe** stehen alle Tastenkürzel. / ***F1** shows procedures and phraseology. All shortcuts are listed under **Hilfe (Help) → Tastenkürzel**.*

Die Zugangsdaten bleiben in `config/` neben der EXE, auf deinem Rechner.
*Your login is stored in `config/` next to the EXE, on your own machine.*

## Update

Neues ZIP entpacken und deinen alten `config`-Ordner hineinkopieren. Dann bleiben Server, Funk und Darstellung erhalten.
*Unzip the new build and copy your old `config` folder into it to keep your server, radio and display settings.*
