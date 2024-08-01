# Grundsätzliches
Die Module verfügen über ein einheitliches Design, und die Interaktion mit Komponenten wie virtuellen Reglern geschieht in jedem Modul auf die gleiche Art und Weise. Ein- und Ausgänge können sich an unterschiedlichen Positionen befinden und geben durch ihre Farbe stets an, ob an diesem Anschluss ein Signal ausgeht, oder ein Eingangssignal erwartet wird.

**Rote Anschlüsse sind Eingänge, Blaue Anschlüsse sind Ausgänge.**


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


