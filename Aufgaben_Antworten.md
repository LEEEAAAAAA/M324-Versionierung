# Aufgaben Versioning (M324)

Quelle: https://infmod.gitlab.io/m324/versioning/task/index.html

---

## 1 Commits, Branches, Merges

### 1.1 Was ist der Unterschied zwischen einem lokalen Repository und einem remote Repository?

**Antwort:**


### 1.2 Mit welchem Befehl kann ein Repository, welches auf GitHub abgespeichert ist, auf einen lokalen Speicherpfad kopiert werden?

**Antwort:**


### 1.3 Du hast ein lokales Repository. Zwischenzeitig wurde auf dem remote Repository eine Änderung vorgenommen. Mit welchem Befehl kann die Änderung im lokalen Repository übernommen werden?

**Antwort:**


### 1.4 Mit welcher Befehlsabfolge können Änderungen an einem lokalen Repository auf ein remote Repository übertragen werden?

**Antwort:**


### 1.5 Wozu werden Branches genutzt?

**Antwort:**


### 1.6 Clone ein beliebiges Repository und befolge diese Schritte:

1. Stelle sicher, dass eine Datei mit dem Namen `README.md` vorhanden ist.
2. Erzeuge zwei neue Branches mit dem Namen `develop` und `doc/readme-instructions`.
3. Erstelle auf dem Branch `develop` die Datei `main.cpp`.
4. Ändere auf dem Branch `doc/readme-instructions` den Inhalt der Datei `README.md`.

Prüfe die vorgenommenen Änderungen auf den unterschiedlichen Branches.

**Was stellst du auf dem Branch `main` fest?**


**Was stellst du auf dem Branch `develop` fest?**


**Was stellst du auf dem Branch `doc/readme-instructions` fest?**


### 1.7 Welche Vorbereitungen müssen beim Mergen getroffen werden und weshalb?

**Antwort:**


### 1.8 Beschreibe die Befehle für diesen Vorgang:

```mermaid
gitGraph
   commit
   commit
   branch develop/gui
   checkout develop/gui
   commit
   commit
   checkout main
   merge develop/gui
   commit
```

**Antwort:**

```bash

```

### 1.9 Beschreibe die Befehle für diesen Vorgang:

```mermaid
gitGraph
   commit
   commit
   branch develop/gui
   checkout develop/gui
   commit
   checkout main
   commit
   checkout develop/gui
   commit
   branch develop/messages
   checkout develop/messages
   commit
   checkout develop/gui
   merge develop/messages
   checkout main
   merge develop/gui
   commit
```

**Antwort:**

```bash

```

### 1.10 Merge Konflikt

In einem Repository enthält der Branch `main` die Python Datei `greet.py` mit diesem Inhalt:

`greet.py`
```python
print("Hi")
```

Vom Branch `main` soll der Branch `ux/friendly-text` erstellt werden.
Vom Branch `ux/friendly-text` soll der Branch `ux/session-end` erstellt werden.

Ändere im Branch `ux/friendly-text` den Code wie folgt ab und erstelle anschliessend einen Commit:

`greet.py`
```python
print("Welcome")
```

Ändere im Branch `ux/session-end` den Code wie folgt ab und erstelle anschliessend einen Commit:

`greet.py`
```python
print("Hi")
print("See you")
```

Der Branch `ux/session-end` soll in den Branch `ux/friendly-text` gemergt werden.

**1. Mit welchem Befehl werden die Branches gemergt?**

```bash

```

**2. Dokumentiere, wie der Merge Konflikt behoben wird, sodass der Merge letztendlich erfolgreich durchgeführt wurde.**


---

## 2 Releases

### 2.1 Beschreibe welche zusätzlichen Funktionen ein Release gegenüber einem Commit hat.

**Antwort:**


### 2.2 Wie werden Release Tags sinnvollerweise dargestellt? Schreibe drei beispielhafte Release Tags.

**Antwort:**

1. 
2. 
3. 

### 2.3 Erstelle ein Release von einem beliebigen Projekt.

**1. Schreibe einen sinnvollen Release Note mit zwei neuen Features und zwei Bugfixes.**


**2. Dokumentiere den Ablauf per Print-Screen.**

<!-- ![Screenshot](images/2-3-release.png) -->

### 2.4 Erstelle einen Entwurf (Draft) für einen Release des nächsten Monats.

**1. Schreibe einen sinnvollen Release Note mit zwei neuen Features.**


**2. Dokumentiere den Ablauf per Print-Screen.**

<!-- ![Screenshot](images/2-4-draft.png) -->

### 2.5 Ergänze den Entwurf mit einem zusätzlichen Feature.

**1. Finde heraus, wie ein Release geändert werden kann.**


**2. Dokumentiere den Ablauf per Print-Screen.**

<!-- ![Screenshot](images/2-5-edit.png) -->

### 2.6 Lösche den Entwurf.

**1. Finde heraus, wie ein Release gelöscht werden kann.**


**2. Dokumentiere den Ablauf per Print-Screen.**

<!-- ![Screenshot](images/2-6-delete.png) -->
