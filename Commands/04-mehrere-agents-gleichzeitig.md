# Mehrere Agents gleichzeitig

## Parallele Subagents in einer Aufgabe
Das Tool `runSubagent` muss aktiv sein (Chat → Werkzeug-Symbol).

Beispiel-Prompts:

```text
Führe diese Aufgaben parallel aus:
1. ...
2. ...
3. ...
Fasse die Ergebnisse zusammen.
```

```text
Lass den requirements-reviewer und den story-coach parallel arbeiten.
```

- Mehrere Subagents im selben Schritt laufen gleichzeitig, der Haupt-Agent sammelt die Ergebnisse.
- Subagents verbrauchen zusätzliches Kontingent. Nur für voneinander unabhängige Aufgaben sinnvoll.
- Subagents können standardmäßig keine weiteren Subagents starten.

## Getrennte Sessions parallel (Agents-Fenster)
- Pro Aufgabe eine eigene Session starten. Jede hat eigenen Kontext und Verlauf.
- Im selben Repo **New Worktree** statt *Branch* wählen, damit sich die Agents nicht gegenseitig Dateien ändern.
- Ignorierte Dateien wie `.env` fehlen im Worktree. Einstellung `git.worktreeIncludeFiles` kopiert sie mit.

## Ausführungsort
| Ort | Eigenschaft |
|---|---|
| Lokal | interaktiv im Editor, stoppt beim Schließen von VS Code |
| Copilot CLI | Hintergrund auf dem Rechner, läuft weiter |
| Cloud | asynchron bei GitHub, Ergebnis ist ein Pull Request |
