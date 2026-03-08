# Der digitale Text: Theorie, Ästhetik, Praxis

Materialien zu einem Seminar an der Schnittstelle von Literaturwissenschaft, Medientheorie und kreativem Programmieren. Die Praxis-Lektionen führen Schritt für Schritt in Python ein und verbinden jedes Programmierkonzept mit einem theoretischen Text aus den Digital Humanities, der Medienästhetik oder der Computerphilologie.

Viele Elemente der Praxis-Lektionen orientieren sich an:

> Nick Montfort: *Exploratory Programming for the Arts and Humanities*, 2. Aufl., MIT Press 2021.

Montforts Ansatz des *Exploratory Programming* versteht Programmieren nicht als ingenieursmäßige Softwareentwicklung, sondern als erkundendes, experimentelles Verfahren: Code wird geschrieben, um Texte, Bilder und Kulturdaten zu untersuchen, zu verändern und neu zu kombinieren. Dieses Prinzip — kurze Programme schreiben, Ergebnisse beobachten, variieren, reflektieren — bildet das didaktische Fundament der hier versammelten Notebooks.

## Übersicht

| Sitzung | Thema | Praxis-Notebook |
|---------|-------|-----------------|
| 1 | Stochastische Texte | [Lektion 1 – Ein Programm modifizieren](Lektion_1__Ein_Programm_modifizieren.ipynb) |
| 2 | Syntax, Semantik und die Grammatik des Codes | [Lektion 2 – Syntax und Funktionen](Lektion_2__Syntax_und_Funktionen.ipynb) |
| 3 | Abstraktion und Materialität | [Lektion 3 – Funktionen, Variablen, Iteration, Entscheidungsstrukturen](Lektion_3__Vertiefung_Funktionen__Variablen__Iteration__Entscheidungsstrukturen.ipynb) |
| 4 | Text und Interaktion | [Lektion 4 – Text und Interaktion](Lektion_4__Text_und_Interaktion.ipynb) |
| 5 | Text als Datenstruktur | [Lektion 5 – Strings I: Index und Slices](Lektion_5__Strings_I__Index_und_Slices_.ipynb) |
| 6 | Kombination und Reproduktion | [Lektion 6 – Strings II: Trennen, Verbinden, Anhängen](Lektion_6__Fortsetzung_Strings__Trennen__Verbinden__Anhaengen_.ipynb) |
| 7 | Lesende Maschinen I: Mustererkennung | [Lektion 7 – Reguläre Ausdrücke](Lektion_7__Regulaere_Ausdruecke.ipynb) |
| 8 | Lesende Maschinen II: Werkzeugkritik | [Lektion 8 – Tokenisierung und Tagging](Lektion_8__Fortgeschrittene_Textverarbeitung__Tokenisierung__Tagging_.ipynb) |
| 9 | Digitale Quellen: Finden und Vorbereiten | [Lektion 9 – Finden und Vorbereiten digitaler Texte](Lektion_9__Finden_und_Vorbereiten_digitaler_Texte.ipynb) |
| 10 | Digitale Literatur | [Lektion 10 – Automatische Cut-Ups](Lektion_10__Automatische_Cut-Ups_als_Modellprojekt.ipynb) |
| 11 | Noch einmal: Text vs. Code | [Bonus-Lektion: Webscraper](11___Bonus-_Lektion__Webscraper.ipynb) |
| 12 | Geschichte der Computerpoesie | *Re-Engineering historischer Programme (Projektarbeit)* |
| 13 | Aktuelle Werke digitaler Literatur | *Studierenden-Präsentationen und Re-Engineering* |
| 14 | Projektpitches | *Präsentation der Abschlussprojekte* |

---

## Seminarplan

### Sitzung 1 – Einführung: Stochastische Texte

**Theorie**

- Theo Lutz: „Stochastische Texte", in: *augenblick* 4/1, 1959, S. 3–9.
- Max Bense: „Die Gedichte der Maschine der Maschine der Gedichte: Über Computer-Texte", in: ders., *Die Realität der Literatur*, Kiepenheuer & Witsch 1971, S. 74–96.
- Alternativ: N. Katherine Hayles: „Print Is Flat, Code Is Deep: The Importance of Media-Specific Analysis", in: *Poetics Today* 25.1, 2004, S. 67–90.

Lutz' „Stochastische Texte" ist der historische Gründungstext der deutschsprachigen Computerpoesie — entstanden 1959 auf einer Zuse Z22 in Stuttgart. Benses theoretischer Rahmen der „Informationsästhetik" erklärt, warum zufallsbasierte Textgenerierung ästhetisch relevant ist. Beide Texte etablieren das Grundprinzip: Wortlisten + Zufallsauswahl + Satzschablonen = generierte Literatur.

**Praxis: [Lektion 1 – Ein Programm modifizieren](Lektion_1__Ein_Programm_modifizieren.ipynb)**

Einstieg in die Entwicklungsumgebung und erste Übung: ein bestehendes Programm (*Stochastische Texte* in HTML/JavaScript) verändern, ohne es vollständig verstehen zu müssen — genau wie Lutz' Texte auf Benses Konzept und vorgegebenen Wortlisten basierten. Die Unterscheidung von Code und Daten wird eingeführt.

---

### Sitzung 2 – Syntax, Semantik und die Grammatik des Codes

**Theorie**

- Mark C. Marino: *Critical Code Studies*, MIT Press 2020, Kap. 1: „Introduction" (S. 1–35).

Marino zeigt, dass Code nicht nur funktional, sondern kulturell lesbar ist. Die Unterscheidung von Syntax (formal korrekt) und Semantik (inhaltlich richtig), die in der Praxis eingeführt wird, ist auch für Critical Code Studies zentral: Code „bedeutet" mehr als seine Ausführung.

**Praxis: [Lektion 2 – Syntax und Funktionen](Lektion_2__Syntax_und_Funktionen.ipynb)**

Python als „Taschenrechner": arithmetische Ausdrücke, Syntaxfehler erkennen und beheben, die Unterscheidung von Syntax und Semantik (gültiger Code ≠ richtiger Code) und erste Funktionen (def, return).

---

### Sitzung 3 – Abstraktion und Materialität

**Theorie**

- Matthew Kirschenbaum: *Mechanisms: New Media and the Forensic Imagination*, MIT Press 2008, Introduction (S. 1–23).
- Ergänzend: ebd., Kap. 1: „Every Contact Leaves a Trace: Storage, Inscription, and Computer Forensics".

Kirschenbaum zeigt in der Unterscheidung von formaler und forensischer Materialität, dass ein digitaler Text niemals „einfach da" ist, sondern durch Schichten von Software-Abstraktionen — den „Mechanismen" — erst generiert wird. Funktionen und Variablen schaffen genau solche Abstraktionsschichten.

**Praxis: [Lektion 3 – Funktionen, Variablen, Iteration, Entscheidungsstrukturen](Lektion_3__Vertiefung_Funktionen__Variablen__Iteration__Entscheidungsstrukturen.ipynb)**

Die Kernkonzepte des Programmierens: Abstraktion (Funktionen), Speicherung (Variablen und Scope), Wiederholung und Selbstbezug (Iteration vs. Rekursion) und Entscheidung (if/elif/else).

---

### Sitzung 4 – Text und Interaktion

**Theorie**

- Nick Montfort: *Twisty Little Passages: An Approach to Interactive Fiction*, MIT Press 2003, Kap. 1–2 (ca. 40 S.).
- Ergänzend: Espen Aarseth: *Cybertext: Perspectives on Ergodic Literature*, Johns Hopkins UP 1997, Kap. 1: „Introduction" (ca. 20 S.).

Das Standardwerk zu Interactive Fiction beginnt mit dem Rätsel als literarischem Vorfahren. Aarseth dient zum Nachdenken über Texte als Interaktionsagenten und ihre Veränderung durch Digitalität.

**Praxis: [Lektion 4 – Text und Interaktion](Lektion_4__Text_und_Interaktion.ipynb)**

Das „Hello World"-Programm und der print()-Befehl, Nutzereingabe mit input() und f-Strings, ein rudimentäres Textadventure (print + input + if/else). Der klassische Einstieg wird kritisch hinterfragt: Rhetorik des „sprechenden Computers". Das Textadventure verbindet alle bisherigen Konzepte und zeigt Literatur als prozedural verzweigte Struktur.

---

### Sitzung 5 – Text als Datenstruktur: Strings I

**Theorie**

- Dennis Tenen: *Plain Text: The Poetics of Computation*, Stanford UP 2017, Kap. 1: „Computational Poetics" (ca. 25 S.).

Tenen verbindet Medientheorie mit technischer Präzision. Er zeigt, wie Text auf verschiedenen Ebenen existiert (Unicode, Datei, Bildschirm) und warum das für Literaturwissenschaft relevant ist.

**Praxis: [Lektion 5 – Strings I: Index und Slices](Lektion_5__Strings_I__Index_und_Slices_.ipynb)**

Strings als Zeichenketten, Länge mit len(), Indexierung (nullbasiert), Slicing (text[start:end]) und Iteration über Strings mit for-Schleifen. Die Übung zum Zählen doppelter Buchstaben verbindet Iteration, Indexierung und Bedingungen: Algorithmische Textanalyse beginnt auf Zeichenebene.

---

### Sitzung 6 – Kombination und Reproduktion

**Theorie**

- Florian Cramer: *Words Made Flesh: Code, Culture, Imagination*, Piet Zwart Institute 2005, S. 11–20; 41–53.

Cramer zeigt, dass kombinatorische Textverfahren (Lullus, Kabbala, Quirinus Kuhlmann) lange vor dem Computer existierten. Die Operationen split() und join() sind keine Erfindungen der Informatik — sie haben eine kulturelle Vorgeschichte in der permutatorischen Poesie.

**Praxis: [Lektion 6 – Strings II: Trennen, Verbinden, Anhängen](Lektion_6__Fortsetzung_Strings__Trennen__Verbinden__Anhaengen_.ipynb)**

Texte zerlegen und neu zusammensetzen — die Grundoperationen kombinatorischer Poetik: split(), join(), append(), sort(). Was Cramer historisch beschreibt (Lullus' Kombinatorik), wird hier programmiert.

---

### Sitzung 7 – Lesende Maschinen I: Mustererkennung

**Theorie**

- Stephen Ramsay: *Reading Machines: Toward an Algorithmic Criticism*, U of Illinois Press 2011, Kap. 1–2 (S. 1–57).

Ramsay argumentiert, dass algorithmische Verfahren Texte „deformieren", um neue Lesarten zu ermöglichen. Reguläre Ausdrücke sind genau solche deformierenden Werkzeuge: Sie finden Muster, die dem menschlichen Auge entgehen, und transformieren damit unsere Lektüre.

**Praxis: [Lektion 7 – Reguläre Ausdrücke](Lektion_7__Regulaere_Ausdruecke.ipynb)**

Einführung in Regex als eigene Mini-Sprache zur Mustererkennung: die wichtigsten Symbole (., *, +, [], \w, \W), re.findall() und re.sub(). Die Übung „Austen-Whitman-Remix" extrahiert Wörter nach Suffix — distant reading auf Zeichenebene.

---

### Sitzung 8 – Lesende Maschinen II: Werkzeugkritik

**Theorie**

- J. Berenike Herrmann, Karina van Dalen-Oskam, Simone Rebora u.a.: „Tool criticism in practice: On methods, tools and aims of computational literary studies", in: *Digital Humanities Quarterly* 17.2, 2023.
- Simone Rebora: „Sentiment Analysis in Literary Studies: A Critical Survey", in: *Digital Humanities Quarterly* 17.2, 2023.

Zwei aktuelle Aufsätze zur kritischen Reflexion digitaler Werkzeuge: Herrmann et al. fragen, wie Tools unsere Forschungsfragen prägen; Rebora zeigt Grenzen der Sentiment-Analyse. Die Kombination bereitet auf den reflektierten Umgang mit NLP-Bibliotheken vor.

**Praxis: [Lektion 8 – Tokenisierung und Tagging](Lektion_8__Fortgeschrittene_Textverarbeitung__Tokenisierung__Tagging_.ipynb)**

NLP-Bibliotheken (TextBlob, spaCy), Tokenisierung, POS-Tagging, Adjektiv-Quote als Stilvergleich. Die Übung „Kreative Verschmelzung" (Adjektive zwischen Texten tauschen) zeigt sowohl die Möglichkeiten als auch die Grenzen automatischer Textanalyse.

---

### Sitzung 9 – Digitale Quellen: Finden und Vorbereiten

**Theorie**

- Lev Manovich: *Cultural Analytics*, MIT Press 2020, Kap. 2: „Cultural Data" (ca. 30 S.).

Manovich fragt: Wie transformiert man kulturelle Artefakte in analysierbare Daten? Seine Reflexion über „cultural data" passt zur Praxis: Bevor man Texte analysieren kann, muss man sie finden, laden und bereinigen. Datenaufbereitung ist keine neutrale Operation.

**Praxis: [Lektion 9 – Finden und Vorbereiten digitaler Texte](Lektion_9__Finden_und_Vorbereiten_digitaler_Texte.ipynb)**

Textquellen (Project Gutenberg, Wikisource, Archive.org), Dateien laden und öffnen, Textcodierung (UTF-8), Data Cleaning (Gutenberg-Header entfernen, Normalisierung) und eine Einführung ins Webscraping (requests, BeautifulSoup). Manovichs These wird erfahrbar: Jede Datenaufbereitung ist eine interpretative Entscheidung.

---

### Sitzung 10 – Digitale Literatur

**Theorie**

- N. Katherine Hayles: *Electronic Literature: New Horizons for the Literary*, U of Notre Dame Press 2008, Kap. 1: „Electronic Literature: What Is It?" (S. 1–42).

Hayles' kanonische Definition elektronischer Literatur: „born digital", nicht einfach digitalisiert. Sie unterscheidet verschiedene Formen (Hypertext, generativ, interaktiv) und verankert E-Lit in der Literaturgeschichte.

**Praxis: [Lektion 10 – Automatische Cut-Ups als Modellprojekt](Lektion_10__Automatische_Cut-Ups_als_Modellprojekt.ipynb)**

William S. Burroughs' Cut-Up-Technik als Algorithmus: Texte laden, zerlegen, mit random.shuffle() und random.choice() neu kombinieren und ausgeben. Die Cut-Up-Technik verbindet historische Avantgarde (Burroughs, Tzara) mit Programmierung und illustriert Hayles' Kategorien elektronischer Literatur.

---

### Sitzung 11 – Noch einmal: Text vs. Code

**Theorie**

- N. Katherine Hayles: „Print Is Flat, Code Is Deep: The Importance of Media-Specific Analysis", in: *Poetics Today* 25.1, 2004, S. 67–90.

**Praxis: [Bonus-Lektion: Webscraper](11___Bonus-_Lektion__Webscraper.ipynb)**

Bonuslektion zur Datenaufbereitung: HTML-Seiten analysieren, Daten im Netz finden und aufbereiten, kommerzielle vs. selbst entwickelte Webscraper.

---

### Sitzung 12 – Geschichte der Computerpoesie

**Theorie**

- Christopher Funkhouser: *Prehistoric Digital Poetry: An Archaeology of Forms, 1959–1995*, U of Alabama Press 2007, Kap. 1–2 (Auszug, ca. 30 S.).

Funkhouser schreibt die Literaturgeschichte der Computerpoesie: von Lutz und Bense über die französischen Oulipisten bis zu den ersten Hypertext-Autoren.

**Praxis: Re-Engineering historischer Programme**

Analyse und Rekonstruktion eines historischen Programms (z.B. Lutz' *Stochastische Texte*) in Python. Vergleich: Original vs. Rekonstruktion.

---

### Sitzung 13 – Aktuelle Werke digitaler Literatur

**Theorie**

- Lillian-Yvonne Bertram u. Nick Montfort (Hg.): *Output: An Anthology of Computer-Generated Text, 1953–2023*, Counterpath 2024.

Studierende wählen ein Werk aus der Anthologie, analysieren es und versuchen, den zugrunde liegenden Algorithmus zu rekonstruieren.

**Praxis: Re-Engineering der vorgestellten Texte**

Reverse Engineering: Wie wurde dieser Text erzeugt? Eigene Programme schreiben, die ähnliche Ergebnisse produzieren. Algorithmische Kritik im Sinne Ramsays: Verstehen durch Machen.

---

### Sitzung 14 – Projektpitches

Studierende präsentieren ihre Ideen für Abschlussprojekte: Was wollen sie programmieren? Welche Texte und Daten verwenden sie? Welche Fragen stellen sie? Feedback von der Gruppe und Ausblick auf die Projektphase.

---

## Literaturverzeichnis

### Monographien

- Aarseth, Espen: *Cybertext: Perspectives on Ergodic Literature*, Johns Hopkins UP 1997.
- Cramer, Florian: *Words Made Flesh: Code, Culture, Imagination*, Piet Zwart Institute 2005.
- Funkhouser, Christopher: *Prehistoric Digital Poetry: An Archaeology of Forms, 1959–1995*, U of Alabama Press 2007.
- Hayles, N. Katherine: *Electronic Literature: New Horizons for the Literary*, U of Notre Dame Press 2008.
- Kirschenbaum, Matthew: *Mechanisms: New Media and the Forensic Imagination*, MIT Press 2008.
- Manovich, Lev: *Cultural Analytics*, MIT Press 2020.
- Marino, Mark C.: *Critical Code Studies*, MIT Press 2020.
- Montfort, Nick: *Exploratory Programming for the Arts and Humanities*, 2. Aufl., MIT Press 2021.
- Montfort, Nick: *Twisty Little Passages: An Approach to Interactive Fiction*, MIT Press 2003.
- Montfort, Nick u.a.: *10 PRINT CHR$(205.5+RND(1)); : GOTO 10*, MIT Press 2012.
- Ramsay, Stephen: *Reading Machines: Toward an Algorithmic Criticism*, U of Illinois Press 2011.
- Tenen, Dennis: *Plain Text: The Poetics of Computation*, Stanford UP 2017.

### Aufsätze

- Bense, Max: „Die Gedichte der Maschine der Maschine der Gedichte: Über Computer-Texte", in: ders., *Die Realität der Literatur*, Kiepenheuer & Witsch 1971, S. 74–96.
- Hayles, N. Katherine: „Print Is Flat, Code Is Deep: The Importance of Media-Specific Analysis", in: *Poetics Today* 25.1, 2004, S. 67–90.
- Herrmann, J. Berenike u.a.: „Tool criticism in practice: On methods, tools and aims of computational literary studies", in: *Digital Humanities Quarterly* 17.2, 2023.
- Lutz, Theo: „Stochastische Texte", in: *augenblick* 4/1, 1959, S. 3–9.
- Rebora, Simone: „Sentiment Analysis in Literary Studies: A Critical Survey", in: *Digital Humanities Quarterly* 17.2, 2023.

### Anthologie

- Bertram, Lillian-Yvonne u. Nick Montfort (Hg.): *Output: An Anthology of Computer-Generated Text, 1953–2023*, Counterpath 2024.

---

## Technische Voraussetzungen

Die Notebooks sind für [Python 3](https://www.python.org/) geschrieben und können lokal mit [Jupyter](https://jupyter.org/) oder direkt in [Google Colab](https://colab.research.google.com/) ausgeführt werden.

Für die Lektionen 8 und 9 werden zusätzliche Bibliotheken benötigt:

```bash
pip install textblob spacy requests beautifulsoup4
python -m spacy download de_core_news_sm
```

---

## Lizenz

Die Texte und Lehrmaterialien stehen unter [Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

Der Code in den Notebooks steht unter der [MIT-Lizenz](https://opensource.org/licenses/MIT).
