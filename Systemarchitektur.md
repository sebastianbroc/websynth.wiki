### Allgemeiner Aufbau und Kommunikation

<img align="right" width="500" src="https://github.com/user-attachments/assets/03303ac3-3d18-437b-aaf4-190bce01c654">

Das Frontend der Anwendung basiert auf einer Vue 3 Single Page Application mit [PWA](https://de.wikipedia.org/wiki/Progressive_Web_App)-Fähigkeit. Daher kann die Anwendung grundsätzlich auch ohne Internetverbindung genutzt werden.

Die einzelnen Segmente des Frontends (Arbeitsfläche, Modulauswahl und Navigationsleiste) werden als Vue-Komponenten eingebunden. Dabei wird der Vue-eigene Event-Bus sowie der State-Speicher genutzt, um Informationen zwischen den Modulen auszutauschen. Welche der beiden Kommunikationsmethoden genutzt wird, hängt davon ab, ob eine Information einmalig und zu einem bestimmten Zeitpunkt übermittelt werden muss, oder ob der Wert einer Variable dauerhaft relevant ist.

So werden Veränderungen an einem Modul auf der Arbeitsfläche zum Beispiel via Event-Bus übertragen, da sie lediglich im Audio-Kontext verarbeitet werden müssen und anschließend nicht mehr für andere Module relevant sind. Der Playback-Status der Anwendung hingegen ist als Variable im State-Speicher gepflegt, da dieser Status dauerhaft relevant für verschiedene Module ist.

<br clear="right">

### Trennung der Zuständigkeitsbereiche

<img align="right" width="500" src="https://github.com/user-attachments/assets/6e64084a-b9e7-431c-b0c3-213c93932f24">

Um Kommunikationswege so kurz wie möglich zu halten, und eine gute Übersichtlichkeit im Backend der Anwendung zu gewährleisten, sind der visuelle und der auditive Kanal der Anwendung strikt getrennt (siehe [ADR 0004](https://github.com/sebastianbroc/websynth/blob/main/docs/decisions/0004-moduleManagement.md)). Somit biete die Arbeitsfläche lediglich eine visuelle Darstellung von Synthesizer-Modulen und Signalwegen, die vorhandenen Vue-Komponenten interagieren aber nicht selbst mit AudioNodes der Web Audio API. Über den Event Bus werden Daten und Veränderungen weitergegeben, sodass sie durch die Logik der MainView.Vue-Datei im Audio-Kontext umgesetzt werden können.

<br clear="right">

### Arbeitsfläche
Für die Umsetzung der Arbeitsfläche wurde die [Vue Flow](https://vueflow.dev/)-Komponente eingebunden. Diese bietet eine Fläche, auf welcher frei programmierbare Vue-Komponenten angeordnet und verbunden werden können. Darüber hinaus bietet Vue Flow eine Vielzahl von für dieses Projekt nützlichen Funktionen, wie die Möglichkeit, bei Änderungen an den Daten eines Moduls lediglich die getätigte Änderung zu emittieren, oder Erweiterungen wie die [Minimap](https://vueflow.dev/guide/components/minimap.html) einzubinden. Über [IDB-KeyVal](https://www.npmjs.com/package/idb-keyval/v/3.0.0) wird der Indexed DB-Speicher des Browsers genutzt, um den aktuellen Patch bei Änderungen zu speichern. So geht dieser bei einem Refresh der Anwendung nicht verloren.

Die Arbeitsfläche ist in der Codebase in der Komponente "WorkSpace.vue" eingebunden.

### Audiokontext
Für die Generierung von Audio wird die [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) eingebunden.
Die Verwaltung des gesamten Audiokontextes geschieht in der Hauptansicht der Anwendung "MainView.vue". 
Dabei werden über den Event-Bus Moduldaten der Arbeitsfläche entgegen genommen und in einem zweischrittigen Prozess im Audio-Kontext umgesetzt - im ersten Schritt werden die den Modulen entsprechenden Audio-Nodes erzeugt, im zweiten Schritt werden die Verbindungen hergestellt. Der Prozess ist zweischrittig, da es andernfalls passieren könnte, dass versucht wird, Verbindungen zu AudioNodes zu schaffen, welche noch nicht im Audio Kontext existieren. 

Neben der reinen Erzeugung von Modulen wird an entsprechenden Eingängen von Modulen, welche die Kontrolle der Intensität eines CV-Eingangssignals ermöglichen, automatisch eine GainNode-Komponente der Web Audio API hinzugefügt, welche den Eingangspegel eines CV-Signals steuern kann. Daher werden nicht lediglich AudioNodes der Web Audio API erstellt, sondern je nach Modul spezifische Datenstrukturen und Einstellungen geschaffen (zum Beispiel besteht das Mixer-Modul aus einem Array von insgesamt 5 GainNodes).

