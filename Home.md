Welcome to the Quiz wiki!

## Fragen

|  |  |
| ------------- | ------------- |
| **question**| Frage als Text|

> `question1 = "Wofür steht IPA?"`

...

> `question5 = "In welchem Jahr wurde Abraham Lincoln geboren?"`


## Kein Multiple Choice

|  |  |
| ------------- | ------------- |
| **qst()**| Funktion, die den Ablauf für Fragen ohne multiple choice bestimmt|

**Standardablauf:**
Intro, Frage wird angezeigt (z.B. _print(question1)_), Antwort durch Input abgefragt, if else um die Richtigkeit der Antwort zu prüfen, Ausgabe ob die Frage richtig beantwortet wurde.

> Bei der Input Abfrage wird Answer als Antwort definiert (Text) um bei der Wertung groß und kleinschreibung vernachlässigen zu können wird .lower() verwendet


## Multiple choice


|  |  |
| ------------- | ------------- |
| **frage()**| Funktion, die den Ablauf für Fragen mit multiple choice bestimmt|


**Standardablauf:**
Intro, Frage wird angezeigt, Antwortmöglichkeiten werden aufgelistet (_print("")_), answer wird mit Input von einer Zahl von 1 bis 4 definiert (4 Antwortmöglichkeiten), f else um die Richtigkeit der Antwort zu prüfen, Ausgabe ob die Frage richtig beantwortet wurde.

## Ausführung

Am Ende des Codes (ab z.165) wird abgefragt ob die Fragen mit oder ohne multiple choice benötigt werden (if else)
Im Intro wird dieser Wert mit y oder n für yes oder no als Input abgefragt. Im Intro wird der Spieler ebenfalls begrüßt und der Name wird abgefragt um das Spiel zu personalisieren.