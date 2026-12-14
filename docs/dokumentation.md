# Mini-CPU-Simulator

**Lernprogramm zur Funktionsweise eines 8-Bit-Prozessors**

Projektarbeit Modul 319 – Applikationen entwerfen und implementieren
GIBB Bern · Yurii Myronenko · Dezember 2026

---

## Inhalt

1. [Analyse](#1-analyse)
2. [Planung](#2-planung)
3. [Programmaufbau](#3-programmaufbau)
4. [Beschreibung der Methoden](#4-beschreibung-der-methoden)
5. [Tests](#5-tests)
6. [Bedienungsanleitung](#6-bedienungsanleitung)
7. [KI-Offenlegung](#7-ki-offenlegung)
8. [Reflexion](#8-reflexion)
9. [Peer-Reviews](#9-peer-reviews)

---

## 1. Analyse

### 1.1 Problem und Ziel

Die Anwendung richtet sich an Lernende, die den Aufbau eines Computers kennenlernen. Ein häufiges Problem ist, dass die meisten Lernmaterialien rein theoretisch sind und man nicht sieht, was im Inneren eines Computers passiert. Ohne ein anschauliches Beispiel sind diese Themen schwer und nur langsam zu verstehen. Ziel ist, dass die Lernenden selbst ausprobieren und beobachten können, wie ein Prozessor einfache Befehle Schritt für Schritt ausführt.

### 1.2 Anforderungen (User Stories)

1. Als Anfänger möchte ich nach jedem Befehl sehen, wie sich die Register verändern, um mir besser vorstellen zu können, was im Prozessor passiert.
2. Als Lernender möchte ich eigene Befehle eingeben und ausprobieren, um das Gelernte aus dem Unterricht praktisch anzuwenden.
3. Als Einsteiger in die Informatik möchte ich bei einer falschen Eingabe eine verständliche Fehlermeldung erhalten, um zu verstehen, was ich falsch gemacht habe, und daraus zu lernen.

---

## 2. Planung

### 2.1 Annahmen und Grenzfälle

| Offene Frage | Annahme | Begründung |
|---|---|---|
| Wie viele Register gibt es? | 4 Register: A, B, C, D | Genug für einfache Rechnungen und übersichtlich auf einer Zeile. Angelehnt an die x86-Register AX–DX. |
| Welcher Zahlenbereich ist erlaubt? | 0 bis 255 (8 Bit) | Zeigt die Grenzen eines echten Registers. Der Datentyp `byte` passt genau zu diesem Bereich. |
| Was passiert bei einem Überlauf? | Wrap-around: 255 + 1 = 0, 0 − 1 = 255 | So verhält sich echte Hardware. Lernende sollen genau diesen Effekt beobachten können. |
| Spielt Gross-/Kleinschreibung eine Rolle? | Nein, `add a b` und `ADD A B` funktionieren gleich | Benutzerfreundlicher für Einsteiger, die Schreibweise lenkt nicht vom Lernziel ab. |
| Wo wird das Resultat gespeichert? | Im ersten Register (wie bei x86) | Lernende erkennen das Muster später in echtem Assembler wieder. |

**Abgefangene Fehleingaben:** unbekannter Befehl, unbekanntes Register, falsche Anzahl Argumente, Text statt Zahl, Zahl ausserhalb von 0–255.

**Weitere Entscheidung:** Die eingegebene Zahl wird zuerst als `int` gelesen und erst danach auf den Bereich 0–255 geprüft. So kann das Programm zwischen «keine Zahl» (z. B. `abc`) und «Zahl zu gross» (z. B. `300`) unterscheiden und zwei verschiedene, verständliche Fehlermeldungen ausgeben.

### 2.2 Befehlssatz der ersten Version

| Befehl | Beispiel | Wirkung |
|---|---|---|
| MOV | `MOV A 5` | Schreibt die Zahl 5 in Register A |
| ADD | `ADD A B` | A = A + B (mit Wrap-around) |
| SUB | `SUB A B` | A = A − B (mit Wrap-around) |
| PRINT | `PRINT A` | Zeigt den Wert von A dezimal, hexadezimal und binär |
| RESET | `RESET` | Setzt alle Register auf 0 |
| HELP | `HELP` | Zeigt die Liste der Befehle |
| EXIT | `EXIT` | Beendet das Programm |

MOV, ADD und SUB entsprechen echten Prozessorbefehlen. PRINT, RESET, HELP und EXIT sind Hilfsbefehle des Programms.

### 2.3 EVA-Tabelle

| | Beschreibung | Variable | Datentyp |
|---|---|---|---|
| E | Befehlszeile des Benutzers | `eingabe` | `string` |
| V | Eingabe in Teile zerlegt | `teile` | `string[]` |
| V | Befehl (MOV, ADD, …) | `befehl` | `string` |
| V | Index des Zielregisters (A=0 … D=3) | `ziel` | `int` |
| V | Index des Quellregisters | `quelle` | `int` |
| V | eingegebene Zahl vor der Prüfung | `zahl` | `int` |
| V | Zustand der vier Register | `register` | `byte[]` |
| V | Eingabe gültig? | `gueltig` | `bool` |
| A | Registerstand oder Fehlermeldung | `meldung` | `string` |

### 2.4 Teilschritte

```
1. Alle Register (A–D) auf 0 setzen.
2. Begrüssung und Liste der Befehle anzeigen.               (→ Methode ZeigeHilfe)
3. Wiederholen, bis EXIT eingegeben wird:
   3.1  Befehlszeile vom Benutzer lesen.
   3.2  Eingabe in Grossbuchstaben umwandeln und an den
        Leerzeichen in Teile zerlegen (leere Teile entfernen). (→ Methode ZerlegeEingabe)
   3.3  Wenn die Eingabe leer ist: zurück zu 3.1.
   3.4  Wenn der Befehl EXIT ist: Schleife verlassen.
   3.5  Prüfen, ob der Befehl bekannt ist.
        Falls nein: Fehlermeldung, zurück zu 3.1.
   3.6  Prüfen, ob die Anzahl Teile zum Befehl passt.
        Falls nein: Fehlermeldung, zurück zu 3.1.
   3.7  Register-Namen prüfen und in Index umwandeln (A=0 … D=3).
        Falls ungültig: Fehlermeldung, zurück zu 3.1.        (→ Methode RegisterIndex)
   3.8  Bei MOV: prüfen, ob die Zahl gültig ist (Zahl? 0–255?).
        Falls nein: Fehlermeldung, zurück zu 3.1.            (→ Methode PruefeZahl)
   3.9  Befehl ausführen (MOV, ADD, SUB mit Wrap-around,
        PRINT, RESET, HELP).                                  (→ Methode FuehreBefehlAus)
   3.10 Aktuellen Registerstand anzeigen.                     (→ Methode ZeigeRegister)
4. Abschiedsmeldung anzeigen, Programm beenden.
```

### 2.5 Testfälle

| Nr | Vorbedingung | Eingabe | Erwartete Ausgabe | Art |
|---|---|---|---|---|
| 1 | alle Register 0 | `MOV A 100` | `A=100 B=0 C=0 D=0` | Normalfall |
| 2 | A=100 | `mov b 50` | `A=100 B=50 C=0 D=0` | Normalfall (Kleinschreibung) |
| 3 | alle Register 0 | `MOV A 255` | `A=255 B=0 C=0 D=0` | Grenzfall (Maximum) |
| 4 | A=250, B=10 | `ADD A B` | `A=4 B=10 C=0 D=0` | Grenzfall (Überlauf) |
| 5 | A=0, B=1 | `SUB A B` | `A=255 B=1 C=0 D=0` | Grenzfall (Unterlauf) |
| 6 | – | *(leere Eingabe)* | keine Ausgabe, neue Eingabe | Grenzfall |
| 7 | – | `MOV A 300` | `Fehler: Zahl muss zwischen 0 und 255 liegen` | Fehleingabe |
| 8 | – | `MOV A abc` | `Fehler: "ABC" ist keine Zahl` | Fehleingabe |
| 9 | – | `MOVE A 50` | `Fehler: Unbekannter Befehl "MOVE"` | Fehleingabe |
| 10 | – | `MOV ADD ADD` | `Fehler: Unbekanntes Register "ADD"` | Fehleingabe |
| 11 | – | `ADD A` | `Fehler: ADD braucht 2 Register` | Fehleingabe |

---

## 3. Programmaufbau

_Wird nach der Umsetzung ergänzt._

## 4. Beschreibung der Methoden

_Wird nach der Umsetzung ergänzt (Zweck, Parameter und Rückgabewert jeder Methode)._

| Methode | Zweck | Parameter | Rückgabewert |
|---|---|---|---|
| | | | |

## 5. Tests

_Testfälle aus 2.5 mit tatsächlichem Ergebnis._

| Nr | Eingabe | Erwartete Ausgabe | Tatsächliche Ausgabe | Ergebnis |
|---|---|---|---|---|
| | | | | bestanden / nicht bestanden |

## 6. Bedienungsanleitung

_Wird nach der Umsetzung ergänzt (Start, Bedienung, Screenshots inkl. Verhalten bei einer Fehleingabe)._

## 7. KI-Offenlegung

Bei der Analyse und Planung wurde KI (Claude) eingesetzt, unter anderem für Rückmeldungen zu Problem und Ziel sowie für die Formulierung auf Deutsch.

_Weitere Einsätze während der Umsetzung hier ergänzen._

## 8. Reflexion

_Wird nach der Umsetzung ergänzt._

- Was ist besonders gut gelungen?
- Was waren die grössten Herausforderungen?
- Wie konnten sie gelöst werden?
- Was würde ich beim nächsten Mal anders machen?

## 9. Peer-Reviews

| | Review 1 | Review 2 |
|---|---|---|
| Name der testenden Person | | |
| Festgestellte Probleme | | |
| Verbesserungsvorschläge / Kommentare | | |
| Umgesetzte Anpassungen | | |
