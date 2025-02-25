# Workflow & Prozesse

Diese Seite dokumentiert die Entwicklungsprozesse und Git-Workflows für das BankLy X Projekt. Die Einhaltung dieser Prozesse gewährleistet eine effiziente Zusammenarbeit und eine hohe Codequalität.

## Branch-Strategie

BankLy X verwendet ein vereinfachtes GitFlow-Modell mit zwei Hauptbranches.

### Hauptbranches

- **`main`**: Produktions-Branch, der stabile Releases enthält
  - Nur Luke darf Änderungen von `dev` nach `main` übertragen
  - Jeder Merge in `main` stellt einen neuen Release dar

- **`dev`**: Entwicklungs-Branch, in dem alle Feature-Branches zusammengeführt werden
  - Enthält die neuesten entwickelten Features
  - Dient als Basis für neue Feature-Branches

## Entwicklungs-Workflow

### 1. Feature-Branch erstellen

Jede neue Funktion oder Bugfix wird in einem eigenen Branch entwickelt:

```bash
# Sicherstellen, dass der dev-Branch aktuell ist
git checkout dev
git pull origin dev

# Feature-Branch erstellen
git checkout -b feature/JIRA-123
```

**Namenskonventionen für Branches:**
- Features: `feature/JIRA-XXX`
- Bugfixes: `bugfix/JIRA-XXX`
- Hotfixes: `hotfix/JIRA-XXX`
- Releases: `release/v1.2.3`

> **Wichtig:** Ersetzen Sie "JIRA-XXX" durch die tatsächliche JIRA-Ticket-Nummer.

### 2. Änderungen vornehmen

Während der Entwicklung sollten folgende Praktiken eingehalten werden:

- Regelmäßig Commits durchführen mit aussagekräftigen Commit-Nachrichten
- Häufig den aktuellen Stand vom Remote-Repository abrufen
- Bei längerer Entwicklungsdauer regelmäßig Änderungen aus `dev` in den Feature-Branch integrieren

### 3. Commit-Konventionen

Commit-Nachrichten sollten folgendem Format entsprechen:

```
[JIRA-XXX] Kurze Beschreibung des Commits (max. 50 Zeichen)

- Detailliertere Erklärung, was geändert wurde (optional)
- Weitere Details bei Bedarf
```

Beispiel:
```
[JIRA-123] Implement transaction history filtering

- Add date range picker component
- Implement filter logic for transactions
- Update UI to display filtered results
```

### 4. Lokales Testen

Vor dem Erstellen eines Pull Requests:

- Stellen Sie sicher, dass der Code den Linting-Regeln entspricht:
  ```bash
  npm run lint
  ```

- Führen Sie alle Tests aus:
  ```bash
  npm run test
  ```

- Beheben Sie alle Fehler und Warnungen

### 5. Feature-Branch aktualisieren

Bevor Sie einen Pull Request erstellen, integrieren Sie die neuesten Änderungen aus dem `dev`-Branch:

```bash
# Zu dev wechseln und aktualisieren
git checkout dev
git pull origin dev

# Zurück zum Feature-Branch wechseln
git checkout feature/JIRA-123

# dev in den Feature-Branch integrieren (Merge oder Rebase)
git merge dev
# ODER
git rebase dev  # Bevorzugte Methode für saubere Commit-Historie
```

### 6. Pull Request erstellen

1. Pushen Sie Ihren Branch zum Remote-Repository (in GitHub)

2. Erstellen Sie einen Pull Request im GitHub-Interface:
   - Basis: `dev`
   - Vergleich: `feature/JIRA-123`
   - Titel: `[JIRA-123] Kurze Beschreibung der Funktionalität`

3. Füllen Sie die PR-Vorlage aus:
   - Beschreibung der Änderungen
   - Link zum JIRA-Ticket
   - Informationen zu Tests
   - Hinweise zu besonderen Überlegungen

### 7. Code Review-Prozess

- Mindestens ein anderes Teammitglied muss den Code überprüfen
- Reviewer prüfen den Code anhand der [Code-Review Checkliste](./Code-Reviews)
- Feedback sollte konstruktiv und spezifisch sein
- Bei erforderlichen Änderungen:
  1. Implementieren Sie die Änderungen lokal
  2. Committen und pushen Sie die Änderungen
  3. Der PR wird automatisch aktualisiert

### 8. Zusammenführen

Nach der Genehmigung des Pull Requests:

- Der PR-Ersteller führt die Änderungen in den `dev`-Branch zusammen (Squash & Merge wird empfohlen)
- Der Feature-Branch kann danach gelöscht werden

## Release-Prozess

Der Release-Prozess wird ausschließlich von Luke durchgeführt:

1. Erstellung eines Release-Branches:
   ```bash
   git checkout dev
   git pull origin dev
   git checkout -b release/v1.2.3
   ```

2. Release-spezifische Anpassungen (Versionsnummern, Changelogs, etc.)

3. Nach finalem Testing Zusammenführung in `main`:
   ```bash
   git checkout main
   git pull origin main
   git merge release/v1.2.3
   git push origin main
   ```

4. Erstellen eines Tags für den Release:
   ```bash
   git tag -a v1.2.3 -m "Release v1.2.3"
   git push origin v1.2.3
   ```

5. Zurückführen des Release in `dev`:
   ```bash
   git checkout dev
   git merge main
   git push origin dev
   ```

## Versionierung

BankLy X folgt der [Semantic Versioning](https://semver.org/) Konvention:

- **Major Version (X.0.0)**: Inkompatible API-Änderungen
- **Minor Version (1.X.0)**: Neue Funktionen (abwärtskompatibel)
- **Patch Version (1.0.X)**: Bugfixes und kleinere Verbesserungen

## Umgang mit Konflikten

Bei Merge-Konflikten:

1. Identifizieren Sie die Konfliktdateien:
   ```bash
   git status
   ```

2. Öffnen Sie die Konfliktdateien und beheben Sie die Konflikte

3. Markieren Sie die Dateien als aufgelöst:
   ```bash
   git add <gelöste-datei>
   ```

4. Fahren Sie mit dem Merge- oder Rebase-Prozess fort:
   ```bash
   git merge --continue
   # ODER
   git rebase --continue
   ```

## Best Practices

- **Regelmäßige kleine Commits**: Lieber viele kleine Commits als wenige große
- **Aktuelle Branches**: Halten Sie Ihre Branches aktuell mit regelmäßigen Updates aus `dev`
- **Saubere Commits**: Verwenden Sie `git add -p` um selektiv zu committen
- **Beschreibende Branch-Namen**: Der Branch-Name sollte den Zweck klar beschreiben
- **PR früh erstellen**: Erstellen Sie für umfangreiche Features früh einen PR mit dem Label "WIP" (Work in Progress)
- **Commit-History pflegen**: Verwenden Sie `git rebase -i` zum Aufräumen von Commits vor dem finalen Push

---

Bei Fragen zum Workflow wenden Sie sich bitte an Luke oder eröffnen Sie ein Diskussions-Thema im GitHub-Repository.