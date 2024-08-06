Die Module verfügen über ein einheitliches Design, und die Interaktion mit Komponenten wie virtuellen Reglern geschieht in jedem Modul auf die gleiche Art und Weise. Ein- und Ausgänge können sich zwar an unterschiedlichen Positionen befinden, geben durch ihre Farbe aber stets an, ob an diesem Anschluss ein Signal ausgeht, oder ein Eingangssignal erwartet wird.

**Rote Anschlüsse sind Eingänge, Blaue Anschlüsse sind Ausgänge.**



## Output
<img align="right" width="200" src="https://github.com/user-attachments/assets/6e34cad7-a09e-4de9-b115-0779bad429ae">

Das Output-Modul stellt den Hauptausgang des Synthesizers dar. Signale, welche an den Eingang dieses Moduls angeschlossen werden, werden durch die Anwendung als Klänge wiedergegeben. Sollte sich das Modul nicht mehr auf der Arbeitsfläche befinden, wird es durch einen Refresh der Anwendung wiederhergestellt.

<br clear="both">

## Oszillator
<img align="right" width="200" alt="Bildschirmfoto 2024-08-01 um 21 23 08" src="https://github.com/user-attachments/assets/7aa500bb-a875-464b-b8e5-3a5a68996d80">
Der Oszillator ist der zentrale Ausgangspunkt zum Erzeugen von Klängen in einem Patch. Es kann zwischen verschiedenen Wellenformen gewählt werden, sowie die Frequenz eingestellt werden. Diese kann auch über ein CV-Eingangssignal gesteuert werden, indem Module wie andere Oszillatoren, oder ein Sequencer an den "frequency" Eingang angeschlossen werden. Die Intensität der Frequenzsteuerung durch ein CV-Signal kann durch den Regler unterhalb des Eingangs eingestellt werden.
<br clear="both">

## Filter
<img align="right" width="200" alt="Bildschirmfoto 2024-08-01 um 21 30 52" src="https://github.com/user-attachments/assets/eb7c34bc-7880-4347-b339-fc88ad5dc844">
Das Filter-Modul verarbeitet ein Audio-Eingangssignal und filtert dabei bestimmte Frequenzbereiche aus, bevor das Signal ausgegeben wird. Sowohl die Art des Filters als auch die Frequenz, ab welcher "abgeschnitten" wird (cutoff) kann manuell gewählt werden. 
Die Cutoff-Frequenz kann dabei auch über ein CV-Eingangssignal gesteuert werden. Die Intensität der Steuerung durch das CV-Signal ist durch den Regler rechts des "cutoff in"-Eingangs steuerbar.
<br clear="both">

## Mixer
<img align="right" width="200" alt="Bildschirmfoto 2024-08-01 um 21 34 54" src="https://github.com/user-attachments/assets/f4978aa9-c7ae-47f9-b944-30ae818a6f05">
Der Mixer dient dazu, bis zu vier Audiosignale zu einem einzigen Signal zusammenzufügen. Über die Regler kann dabei die Lautstärke des jeweiligen Signals gesteuert werden.
<br clear="both">

## Envelope
<img align="right" width="200" alt="Bildschirmfoto 2024-08-01 um 21 37 22" src="https://github.com/user-attachments/assets/6b39ae4e-075f-47df-8bda-b80bb4a6b823">

Über dieses Modul kann eine [Hüllkurve](https://de.wikipedia.org/wiki/ADSR) generiert werden. Der zeitliche Verlauf kann über vier Regler für die Phasen _Attack_, _Decay_, _Sustain_ und _Release_ der Kurve gesteuert werden. Der Ausgang dieses Moduls sendet ein CV-Signal, welches von anderen Modulen genutzt werden kann, beispielsweise von einem VCA zur Steuerung der Lautstärke eines Signals. Die Intensität des Signals kann über den "intensity" Regler gesteuert werden. Damit die Kurve generiert wird, muss ein Triggersignal, beispielsweise von einem Clock-Modul, an dem "trigger in" Eingang anliegen.

<br clear="both">

## VCA
<img align="right" width="200" alt="Bildschirmfoto 2024-08-01 um 21 43 21" src="https://github.com/user-attachments/assets/70c9f2b4-30db-49f2-a242-18a9ff1364b4">

Die Abkürzung VCA steht für _Voltage Controlled Amplifier_ und beschreibt die Funktion des Moduls - abhängig von einer Steuerspannung durch ein CV-Signal kann die Lautstärke eines eingehenden Audiosignals gesteuert werden. Dafür muss ein Audiosignal eines anderen Moduls am "signal in"-Eingang vorliegen. Das Signal, welches am "control in"-Eingang anliegt, kontrolliert, mit welcher Lautstärke das Audiosignal am Ausgang ausgegeben wird.

Dieses Modul wird häufig in Kombination mit einem Envelope-Modul zur Steuerung der Lautstärke genutzt, das Steuersignal könnte aber auch z.B. durch einen Oszillator anliegen.
<br clear="both">

## Sequencer
<img align="right" width="550" alt="Bildschirmfoto 2024-08-01 um 21 47 15" src="https://github.com/user-attachments/assets/afe123f7-51d3-473b-817c-dbe67fe56328">

Dieses Modul erlaubt die Programmierung einer Abfolge von Frequenzen über 16 Schritte, welche nach erreichen des letzten Schrittes wiederholt werden. Welcher Schritt aktuell aktiv ist, wird über eine virtuelle Lampe an jedem Schritt dargestellt. Die aktuell aktive Frequenz wird über den Ausgang ausgegeben und kann z.B. genutzt werden, um einen Oszillator eine vorgegebene Melodie spielen zu lassen.

Um den nächsten Schritt in der Reihenfolge aufzurufen, wird ein trigger-signal am "clock in"-Eingang benötigt.
<br clear="both">

## Clock
<img align="right" width="200" alt="Bildschirmfoto 2024-08-01 um 21 51 24" src="https://github.com/user-attachments/assets/a5eae483-5bbc-439d-b32e-c916e7c327f7">

Das Clock-Modul sendet ein Trigger-Signal in einem vorgegeben Intervall, welches am Ausgang anliegt. Die Intervall-Länge kann über den Regler in Millisekunden gesteuert werden. Das Trigger-Signal kann z.B. genutzt werden, um einen Sequencer anzusteuern.

Die Clock kann über einen Button pausiert werden, um die Ausgabe von Trigger-Signalen zu unterbrechen, ohne, dass dafür eine Kabelverbindung getrennt werden müsste.
<br clear="both">

## Midi
<img align="right" width="200" alt="Bildschirmfoto 2024-08-01 um 21 55 05" src="https://github.com/user-attachments/assets/7dc80ba4-6d6d-44ba-9740-984d9debabe0">

Das Midi-Modul ermöglicht es, physische, mit dem Endgerät verbundene MIDI-Geräte zu verwenden, um Frequenzen im Patch auszusenden. Dafür wird die empfangene MIDI-Notennummer in die entsprechende Frequenz dieser Note umgewandelt. Das Ausgangssignal liegt als CV-Signal vor und kann beispielsweise genutzt werden, um die Schwingungsfrequenz eines Oszillators zu steuern. In einer kollaborativen Session erhält kein Nutzer exklusiven Zugriff, sodass die Ausgangsfrequenz von jedem Nutzer gesteuert werden kann, welcher über ein MIDI-Gerät verfügt.

Die Ausgabe des Felds "Data" ist wie folgt aufgeteilt: MIDI-Statusbyte, MIDI-Notennummer, Anschlagsstärke

Die Ausgabe des Felds "Note" ist wie folgt aufgeteilt: Empfangene Note, Frequenz der Note

<br clear="both">

## Comment
<img align="right" width="200" alt="Bildschirmfoto 2024-08-01 um 22 01 00" src="https://github.com/user-attachments/assets/5c17a9d1-0fce-4931-834c-4d7439164b6c">

Dieses Modul ermöglicht es, Kommentare in Textform direkt auf der Arbeitsfläche zu verfassen. Dies kann nützlich sein, um in einer kollaborativen Session bestimmte Aspekte eines Patches zu beschreiben, oder Notizen zu hinterlassen, welche bei einem späteren Aufrufen des Patches nützlich sein könnten.

<br clear="both">

