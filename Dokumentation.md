# PageTemplate
Template-Loader für Einzelseiten in moziloCMS

## Funktionalität
Das PageTemplate Plugin kann ein in moziloCMS vorhandenes Template für eine einzige Inhaltsseite laden. Diese Funktionalität bietet sich an, wenn man inhaltlich getrennte Teile einer Website mit dem gleichen Backend bearbeiten, vom Layout her aber absetzen möchte.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das PageTemplate Plugin notwendig:
- moziloCMS ab Version 2.0

## Download
[PageTemplate-master.zip](https://github.com/devmount-mozilo/PageTemplate/archive/master.zip) [~26 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte PageTemplate Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner PageTemplate in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte PageTemplate Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {PageTemplate|<template>}

Zeigt die Inhaltsseite in dem angegebenen Template an.

1. Parameter `<template>`:
Der Template-Name des Templates, in dem die Inhaltsseite ausgegeben werden soll.

## Administratoreinstellungen
Für dieses Plugin sind keine Administratoreinstellungen verfügbar.

## Beispiel

    {PageTemplate|applicationDesign}

Ausgabe:

Die mit dem Template `applicationDesign` gerenderte Inhaltsseite.

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
Das PrintView-Plugin von hausl18 diente als Vorlage für das Laden des Templates.  
mozilo.de/forum/index.php?action=media;sa=item;in=222

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Template gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>