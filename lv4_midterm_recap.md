# LV4 Midterm Recap

Diese Zusammenfassung ist als kurze Vorbereitung gedacht.
Sie enthält Beispiele zum Durcharbeiten, aber keine direkten Quizlösungen.

## Offizielle Referenzen

- uv Getting Started: https://docs.astral.sh/uv/getting-started/
- uv Installation: https://docs.astral.sh/uv/getting-started/installation/
- Git Getting Started: https://git-scm.com/book/en/v2/Getting-Started-Summary
- GitHub Get Started: https://docs.github.com/en/get-started
- GitHub Getting started with Git: https://docs.github.com/en/get-started/learning-to-code/getting-started-with-git
- pandas 10 Minutes to pandas: https://pandas.pydata.org/pandas-docs/version/0.23/10min.html

## 1. uv

`uv` hilft dir beim Arbeiten mit Python-Projekten und Abhängigkeiten.

Typische Befehle:

```bash
uv init
uv add pandas
uv sync
uv run python main.py
```

Kurzideen:
- `uv init` legt ein neues Projekt an.
- `uv add ...` fügt ein Paket zum Projekt hinzu.
- `uv sync` bringt die Umgebung in den Zustand der Projektdefinition.
- `uv run ...` führt einen Befehl im Projektkontext aus.

Zum Ausprobieren:

```bash
uv init
uv add pandas
uv run python -c "import pandas as pd; print(pd.__version__)"
```

Fragen zum Selbstcheck:
- Wofür sind `uv add`, `uv sync` und `uv run` jeweils gedacht?
- Welcher Befehl eignet sich, um ein neues Paket ins Projekt aufzunehmen?

Offizielle Referenzen:
- https://docs.astral.sh/uv/getting-started/
- https://docs.astral.sh/uv/getting-started/installation/

## 2. Git und GitHub.com

Git verwaltet Änderungen an Dateien.
GitHub.com ist eine Plattform, auf der Git-Repositories gehostet werden können.

Typische Befehle:

```bash
git clone <repo-url>
git status
git add .
git commit -m "Mein erster Commit"
git push
```

Kurzideen:
- `git clone` holt ein vorhandenes Repository auf deinen Rechner.
- `git status` zeigt den aktuellen Zustand.
- `git add` bereitet Änderungen für den Commit vor.
- `git commit` speichert einen Stand lokal.
- `git push` überträgt lokale Commits typischerweise zu einem Remote.

Zum Ausprobieren:

```bash
git status
git add main.py
git commit -m "Aktualisiere main.py"
```

Fragen zum Selbstcheck:
- Was ist Git?
- Was ist der Unterschied zwischen Git und GitHub.com?
- Was ist ein Remote?
- Was zeigt `git remote -v`?
- Was passiert bei `git remote add origin <url>`?

Offizielle Referenzen:
- https://git-scm.com/book/en/v2/Getting-Started-Summary
- https://docs.github.com/en/get-started
- https://docs.github.com/en/get-started/learning-to-code/getting-started-with-git

## 3. Einfache Terminal-Befehle

Wichtige Befehle am Anfang:

```bash
ls
cd projektordner
mkdir testordner
cd .\unterordner
cd ..\..\
```

Kurzideen:
- `ls` zeigt Dateien und Ordner an.
- `cd` wechselt das Verzeichnis.
- `mkdir` erstellt einen Ordner.
- `.\` meint den aktuellen Ordner oder einen Pfad relativ zum aktuellen Ort.
- `..\` geht eine Ebene nach oben.
- `..\..\` geht zwei Ebenen nach oben.

Zum Ausprobieren:

```bash
mkdir demo
cd demo
ls
cd .\
cd ..\
```

## 4. Python Basics

### print

```python
print("Hallo Welt")
```

### Zugriff auf Listenelemente

```python
zahlen = [10, 20, 30]
print(zahlen[0])
print(zahlen[-1])
```

### Zugriff auf Dictionary-Werte

```python
person = {"name": "Ada", "alter": 27}
print(person["name"])
```

### f-Strings

```python
name = "Ada"
text = f"Hallo {name}"
print(text)
```

### Durch eine Liste iterieren

```python
liste = list(range(5))

for i in range(len(liste)):
    print(f"Der {i}. Eintrag ist {liste[i]}")
```

### Durch ein Dictionary iterieren

```python
person = {"name": "Ada", "stadt": "Wien", "alter": 27}

for schluessel in person:
    print(f"{schluessel}: {person[schluessel]}")
```

Zum Ausprobieren:

```python
zahlen = [3, 6, 9]
person = {"stadt": "Wien"}

print(zahlen[0])
print(zahlen[-1])
print(person["stadt"])

liste = list(range(5))
for i in range(len(liste)):
    print(f"Der {i}. Eintrag ist {liste[i]}")

for schluessel in person:
    print(f"{schluessel}: {person[schluessel]}")
```

Fragen zum Selbstcheck:
- Wie greifst du auf das erste Element einer Liste zu?
- Wie greifst du auf das letzte Element einer Liste zu?
- Wie holst du einen Wert aus einem Dictionary?
- Wie sieht ein einfacher `print(...)`-Aufruf aus?
- Woran erkennt man einen f-String?

## 5. 10 Minutes to pandas

Sehr typische Startzeilen aus dem Einstieg:

```python
import numpy as np
import pandas as pd

dates = pd.date_range("20130101", periods=6)
df = pd.DataFrame(np.random.randn(6, 4), index=dates, columns=list("ABCD"))
```

Erste nützliche Operationen:

```python
df.head()
df["A"]
df.loc[dates[0]]
df.iloc[0, 1]
df.sort_values(by="B")
df.plot()
df.to_csv("daten.csv")
df.to_html("daten.html")
```

Kurzideen:
- `pd.date_range(...)` erzeugt einen Datumsindex.
- `pd.DataFrame(...)` erstellt einen DataFrame.
- `df.head()` zeigt die ersten Zeilen.
- `df["A"]` wählt eine Spalte.
- `df.loc[...]` arbeitet mit Labels.
- `df.iloc[...]` arbeitet mit Positionen.
- `sort_values(...)` sortiert nach einer Spalte.
- `df.plot()` erstellt schnell eine einfache Visualisierung.
- `df.to_csv(...)` speichert Daten als CSV.
- `df.to_html(...)` speichert Daten als HTML-Tabelle.

Zum Ausprobieren:

```python
import numpy as np
import pandas as pd

dates = pd.date_range("20130101", periods=6)
df = pd.DataFrame(np.random.randn(6, 4), index=dates, columns=list("ABCD"))

print(df.head())
print(df["A"])
print(df.loc[dates[0]])
print(df.iloc[0, 1])
print(df.sort_values(by="B").head())
df.plot()
df.to_csv("daten.csv")
df.to_html("daten.html")
```

Fragen zum Selbstcheck:
- Wofür stehen `Series` und `DataFrame`?
- Wie zeigst du die ersten Zeilen an?
- Wie greifst du auf eine Spalte zu?
- Was ist der Unterschied zwischen `loc` und `iloc`?
- Wie sortierst du nach einer Spalte?
- Wie kannst du einen DataFrame als CSV oder HTML speichern?

Offizielle Referenz:
- https://pandas.pydata.org/pandas-docs/version/0.23/10min.html

## 6. Mini-Übungsblock

Arbeite diese Schritte einmal selbst durch:

1. Lege ein kleines Python-Projekt mit `uv` an.
2. Füge `pandas` hinzu.
3. Erzeuge eine Liste und ein Dictionary in Python.
4. Gib einzelne Werte mit `print(...)` aus.
5. Erstelle einen kleinen pandas-DataFrame.
6. Zeige `head()` an.
7. Sortiere nach einer Spalte.

Wenn du das sicher kannst, bist du für den Midterm sehr gut vorbereitet.
