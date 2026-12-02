# Arbeitsbericht

**Fach: ITSE**

**Thema: *[0302_stdInOut_pipes_ue](https://github.com/HTL-Braunau-probst/public-scripts/blob/main/docs/0302_stdInOut_pipes_ue.md)***

**Name: Christian Probst**

**Klasse:	2AHITS**

**Datum: 6.12.2026**

---


### Übung (Werkstatt)

*Gib die ersten 9 Zeilen aus `klassenkassa.csv` aus, die "Werkstatt" enthalten. Schreibe dafür ein einzeiliges shell Kommando.*

Kommando:
```bash
$ cat klassenkassa.csv | grep Werkstatt | head -n 9
Sophia,22.09.2023,15,Werkstatt
Lena,18.09.2023,13,Werkstatt
Emma,22.09.2023,42,Werkstatt
Nico,18.09.2023,23,Werkstatt
Sarah,15.09.2023,33,Werkstatt
Janina,30.10.2023,5,Werkstatt
Leonie,04.10.2023,25,Werkstatt
Laura,28.10.2024,3,Werkstatt
Benjamin,25.11.2024,15,Werkstatt
```

Es wurde `cat` für die Ausgabe der Datei verwendet, mit `grep` nach dem Wort "Werkstatt" gefiltert. Die Option `-n 9` begrenzt die Ausgabe auf die ersten 9 Zeilen.

---

### Übung (Sophia und Bus)

*Gib von `klassenkassa.csv` nur jene Zeilen aus, die `Sophia` **und** `Bus` enthalten.*

```bash
$ grep Sophia klassenkassa.csv | grep Bus
Sophia,17.09.2024,9,Bus
Sophia,17.09.2024,9,Bus
```

Bei diesem Kommando wurde beim Ersten `grep` Befehl direkt die Datei geöffnet und nach "Sophia" gefiltert. Das 2. `grep` filtert diese noch einmal nach "Bus". Somit wirkt es wie eine UND Verknüpfung. 

---

### Übung (cut – Spalten)

*1. Gib nur die Namen (Feld 1) aus `klassenkassa.csv` aus.*
*2. Gib nur Datum und Betrag (Feld 2 und 3) aller Kino-Einträge aus.*



### Teil 1: Namen

```bash
$ cut -d, -f1 klassenkassa.csv
Maximilian
Sophia
Jonas
Lena
Lukas
Emma
Nico
Jana
Timo
Laura
...
```

Die Ausgabe ist abgeschnitten und hätte mehr Einträge.

`cut` schneidet Felder aus jeder Zeile heraus:

- `-d,` legt den Beistrich als Trennzeichen (delimiter) fest. Standard wäre der Tabulator.
- `-f1` wählt Feld 1 aus
---

### Übung (cut – Monat)

*Gib alle Einträge aus dem **Oktober** aus, aber nur Name und Zweck, getrennt durch einen Tabulator.*

nicht gemacht

---

### Übung (LeNA)

*`Lena` wurde einige Male in unterschiedlicher Groß-/Kleinschreibung geschrieben. Schreibe ein einzeiliges shell Kommando, das trotz dieser "Fehler" alle Zeilen mit Lena ausgibt. Es ist dabei ok, wenn statt `Lena` `lena` ausgegeben wird.*

*Hinweis: Verwende `tr`, um alle Großbuchstaben in Kleinbuchstaben zu wandeln, ehe mit `grep` gesucht wird. Siehe [tr command in Unix/Linux with examples](https://www.geeksforgeeks.org/tr-command-in-unix-linux-with-examples/).*


```bash
$ tr '[:upper:]' '[:lower:]' < klassenkassa.csv | grep ^lena
lena,18.09.2023,13,werkstatt
lena,24.11.2023,1,bus
lena,18.09.2023,9,kopierkosten
lena,24.10.2023,3,kino
lena,26.09.2024,6,kino
lena,26.09.2024,6,kino
elena,26.10.2024,6,kino
lena,16.09.2024,11,bücher
lena,08.11.2024,18,werkstatt
lena,15.11.2024,16,bus
elena,07.11.2024,3,walter
```

Die Groß-/Kleinschreibung spielt keine Rolle mehr, aber es werden auch 2 Zeilen von **Elena** gefunden, weil `lena` in `elena` enthalten ist. 

Darum wurde im `grep` Befehle ein `^` vor lena gestellt. Es bezeichnet, dass vorher kein anderes Zeichen kommen darf.

Das `^` wurde mit KI herausgefunden.


---

### Challenge Übung (grep)

*Recherchiere, experimentiere und erkläre anhand eines Beispiels die folgenden Optionen des `grep` Kommandos:*

*- `-i`*
*- `-c`*
*- `-n`*
*- `-v`*

*Löse die Übung "LeNA" nochmals – diesmal ohne `tr`.*


nicht gemacht.