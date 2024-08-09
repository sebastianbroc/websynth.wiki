### Modulares Prinzip
Grundsätzlich hat diese Software zum Ziel, die Interaktion an einem realen Modular-Synthesizer so nah wie möglich im Web nachzustellen. Daher erhält der Nutzer stets die vollständige Kontrolle über die verwendeten Komponenten und ihre Verbindungen. Dies bietet maximale Freiräume in der Konfiguration von Signalketten, hebt aber auch die Einstiegsschwelle für die Nutzung. In diesem Tutorial soll die Interaktion mit dem System sowie die Grundprinzipien von Modular-Synthesizern anhand von praktischen Beispielen erklärt werden.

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

Nun können die Einstellungen des Oszillators angepasst werden, sodass Änderungen unmittelbar zu hören sind. In diesem Patch wird das Ausgangssignal des Oszillators als Audiosignal genutzt, um es als Klang wiederzugeben

<br clear="both">

### Nutzung von CV
<img align="right" width="500" src="https://github.com/user-attachments/assets/fcd63361-b1c1-494a-9b0d-d50be5625080">

Im nächsten Beispiel soll das Ausgangssignals eines Oszillators nicht zur Audiowiedergabe, sondern zur Kontrolle von anderen Modulen genutzt werden. Das Signal wird somit als Steuerspannung/_Control Voltage_ (CV) eingesetzt.
Dafür sind folgende Schritte benötigt:
1. Zwei Oszillatoren via Drag-and-Drop hinzufügen.
2. Frequenz des ersten Oszillators auf einen niedrigen Wert wie 1 oder 2 Hertz einstellen (so wird der Effekt deutlich hörbar). Für eine einfachere Eingabe von niedrigen Werten kann der virtuelle Regler via dem Menüpunkt "view" der Navigationsleiste zu einer Texteingabe geändert werden. 
3. Den Ausgang des ersten Oszillators an den "frequency"-Eingang des zweiten Oszillators anschließen.
4. Den Ausgang des zweiten Oszillators mit dem Eingang des Output-Moduls verbinden.
5. Über den "Frequency"-Regler des zweiten Moduls kann nun kontrolliert werden, wie stark die Frequenz von dem Signal des ersten Oszillators beeinflusst wird.

In diesem Beispiel kontrolliert das Ausgangssignal des ersten Oszillators den Parameter "frequency" des zweiten Oszillators. Dieses Prinzip beschränkt sich nicht auf eine Situation wie diese - es können Parameter vieler anderer Module kontrolliert werden, sodass Module des Patches ihre Parameter gegenseitig modulieren. Dies beschreibt eines der Grundprinzipien von modularen Synthesizern.

<br clear="both">

### Amplitudenmodulation
<img align="right" width="500" src="https://github.com/user-attachments/assets/ac51ceec-275e-4efa-94fb-e570048114b9">


In diesem Beispiel soll die Lautstärke eines Audiosignals via CV gesteuert werden. Dafür wird das "VCA"-Modul (Voltage Controlled Amplifier) genutzt. Es verstärkt ein Signal abhängig von der Spannung eines Einganssignals. Mit folgenden Schritten kann ein einfaches Beispiel aufgebaut werden:
1. Zwei Oszillator-Module und ein VCA-Modul hinzufügen.
2. Einen Oszillator an den "signal in"-Eingang des VCA-Moduls anschließen. Dies ist das Signal, welches in der Lautstärke kontrolliert wird.
3. Den zweiten Oszillator an den "control in"-Eingang des VCA-Moduls anschließen. Dieses Signal steuert die Lautstärke des Ausgangs.
4. Den zweiten Oszillator für einen deutlicheren Effekt auf einen niedrigen Wert wie 1 oder 2 Hertz einstellen.
5. Den Ausgang des VCA-Moduls an den Eingang des Output-Moduls anschließen.

Das Ergebnis dieses Patches sollte ein "waberndes" Klangbild des Audiosignals des ersten Oszillators erzeugen, da dessen Lautstärke stetig steigt und fällt.

<br clear="right">

### Hüllkurvensteuerung
<img align="right" width="500" src="https://github.com/user-attachments/assets/30e7b359-7ef7-4fe1-9f97-cb030c920c35">

Das VCA-Modul kann nicht nur für ein stetiges Steigen und Fallen der Lautstärke sorgen, sondern ebenfalls durch eine [Hüllkurve/ADSR](https://de.wikipedia.org/wiki/ADSR) (Attack, Decay, Sustain und Release) gesteuert werden, um die Lautstärkencharakteristik eines Signals über Zeit zu steuern. Dafür sind folgende Schritte notwendig:

1. Ein Oszillator-, ein VCA-, ein Envelope- und ein Clock-Modul hinzufügen.
2. Den Ausgang des Oszillators wie im vorigen Beispiel an den Signaleingang des VCA-Moduls anschließen. Dieses Signal wird durch das Envelope-Modul in der Lautstärke kontrolliert.
3. Den Ausgang des Envelope-Moduls an den Control-Eingang des VCA-Moduls anschließen.
4. Um das Envelope-Modul eine Hüllkurve generieren zu lassen, ist ein Trigger-Signal notwendig. Dieses wird in diesem Beispiel durch ein Clock-Modul erzeugt, welches an den "trigger"-Eingang des Envelope-Moduls angeschlossen werden muss.

Über die Regler des Envelope-Moduls kann die Charakteristik der Lautstärke über Zeit, sowie Intensität des Steuerungssignals kontrolliert werden. Dieser Patch bietet eine gute Grundlage, um die Möglichkeiten des Envelope-Moduls praktisch kennenzulernen.

<br clear="both">





