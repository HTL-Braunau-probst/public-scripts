# Übungen Stdin, Stdout und Pipes

Testdaten für dieses Kapitel herunterladen: [`klassenkassa.csv`](https://raw.githubusercontent.com/HTL-Braunau-probst/testdata/refs/heads/main/klassenkassa.csv)

```bash
$ wget https://raw.githubusercontent.com/HTL-Braunau-probst/testdata/refs/heads/main/klassenkassa.csv
```

Jede Zeile enthält 4 durch Beistriche getrennte Felder: **Name, Datum, Betrag, Zweck**

```
Maximilian,21.09.2023,3,Bus
Sophia,22.09.2023,15,Werkstatt
```

---

## Pipes

#### Übung (Werkstatt)

Gib die ersten 9 Zeilen aus `klassenkassa.csv` aus, die "Werkstatt" enthalten. Schreibe dafür ein einzeiliges shell Kommando.

---

#### Übung (Sophia und Bus)

Gib von `klassenkassa.csv` nur jene Zeilen aus, die `Sophia` **und** `Bus` enthalten.

---

#### Übung (cut – Spalten)

1. Gib nur die Namen (Feld 1) aus `klassenkassa.csv` aus.
2. Gib nur Datum und Betrag (Feld 2 und 3) aller Kino-Einträge aus.


---

#### Übung (cut – Monat)

Gib alle Einträge aus dem **Oktober** aus, aber nur Name und Zweck, getrennt durch einen Tabulator.

---

#### Übung (LeNA)

`Lena` wurde einige Male in unterschiedlicher Groß-/Kleinschreibung geschrieben. Schreibe ein einzeiliges shell Kommando, das trotz dieser "Fehler" alle Zeilen mit Lena ausgibt. Es ist dabei ok, wenn statt `Lena` `lena` ausgegeben wird.

Hinweis: Verwende `tr`, um alle Großbuchstaben in Kleinbuchstaben zu wandeln, ehe mit `grep` gesucht wird. Siehe [tr command in Unix/Linux with examples](https://www.geeksforgeeks.org/tr-command-in-unix-linux-with-examples/).

---

#### Challenge Übung (grep)

Recherchiere, experimentiere und erkläre anhand eines Beispiels die folgenden Optionen des `grep` Kommandos:

- `-i`
- `-c`
- `-n`
- `-v`

Löse die Übung "LeNA" nochmals – diesmal ohne `tr`.
