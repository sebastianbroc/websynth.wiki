### Modulares Prinzip
Grundsätzlich hat diese Software zum Ziel, die Interaktion an einem realen Modular-Synthesizer so nah wie möglich im Web nachzustellen. Daher erhält der Nutzer stets die vollständige Kontrolle über die verwendeten Komponenten und ihre Verbindungen. Dies bietet maximale Freiräume in der Konfiguration von Signalketten, hebt aber auch die Einstiegsschwelle. In diesem Tutorial soll die Interaktion mit dem System sowie die Grundprinzipien von Modular-Synthesizern erklärt werden.

### Bereiche
Die Anwendung besteht aus drei Bereichen:

* In der **Navigationsleiste** an der Oberseite des Interface können Einstellungen zur Tonwiedergabe oder Anzeige der Anwendung gesteuert werden, sowie Patches gespeichert oder aufgerufen werden.
* In der **Modulleiste** zur rechten Seite des Interface sind alle verfügbaren Module aufgeführt. Sie können per Drag-and-Drop an beliebigen Orten zur Arbeitsfläche hinzugefügt werden. Eine Übersicht der Module inklusive Funktionserklärungen befinden sich auf der [zugehörigen Wiki-Seite](https://github.com/sebastianbroc/websynth/wiki/Module).
* Die **Arbeitsfläche** bietet die hauptsächliche Interaktionsschnittstelle zum Synthesizer-Patch. Hier können Module konfiguriert und angeordnet werden, sowie Verbindungen zwischen den Ein- und Ausgängen gezogen werden.

### Erster Patch
<img align="right" width="500" src="https://github.com/user-attachments/assets/1cad33b0-1b93-4374-84b2-83dc0da0c8e9">

Ein Oszillator bietet eine gute Ausgangsbasis, um einen ersten Klang zu erzeugen. Dafür sind folgende Schritte benötigt:
1. "Oscillator" via Drag-and-Drop aus der Modulleiste zur Arbeitsfläche hinzufügen
2. Durch Klicken und Ziehen Verbindung von "output" des Oscillator-Moduls zu "signal in" des Output-Moduls ziehen.
3. Ggfs. Gesamtplayback des Systems über "Play/Pause" Button in der Navigationsleiste starten.

Nun können die Einstellungen des Oszillators angepasst werden, sodass Änderungen unmittelbar zu hören sind.



