# Tooling

Diese Seite bietet einen umfassenden Überblick über die Code-Qualitäts-Tools im BankLy X Projekt, mit Fokus auf Prettier für die Code-Formatierung und ESLint für die statische Codeanalyse.

## Code-Formatierung mit Prettier

[Prettier](https://prettier.io/) ist ein opinionierter Code-Formatierer, der automatisch eine konsistente Formatierung im gesamten Projekt gewährleistet. Die Verwendung von Prettier reduziert Diskussionen über Codestil und eliminiert die Notwendigkeit manueller Formatierung.

### Konfiguration

Die Prettier-Konfiguration ist in der Datei `.prettierrc` im Projektstamm definiert:

```json
{
  "semi": true,          // Semikolon am Ende von Anweisungen
  "tabWidth": 2,         // 2 Leerzeichen für Einrückungen
  "printWidth": 100,     // Maximale Zeilenlänge
  "singleQuote": true,   // Einfache Anführungszeichen für Strings
  "trailingComma": "es5", // Komma am Ende von Objekten/Arrays (ES5-kompatibel)
  "bracketSpacing": true, // Leerzeichen in Objektliteralen
  "jsxBracketSameLine": false, // JSX-Klammern in neuer Zeile
  "arrowParens": "avoid", // Keine Klammern um einzelne Arrow-Function-Parameter
  "endOfLine": "lf"      // Linux-Style Zeilenenden (LF)
}
```

### Integration in den Workflow

Prettier ist in den Entwicklungs-Workflow integriert und kann über npm-Skripte aufgerufen werden:

```bash
# Alle Dateien formatieren
npm run format

# Überprüfen, ob alle Dateien korrekt formatiert sind (ohne Änderungen)
npm run format:check
```

### Ignorieren von Dateien

Bestimmte Dateien oder Verzeichnisse können von der Formatierung ausgeschlossen werden, indem sie in der `.prettierignore` Datei aufgeführt werden:

```
# Beispiel für .prettierignore
build/
dist/
coverage/
node_modules/
*.min.js
```

### IDE-Integration für Prettier

Für eine optimale Entwicklungserfahrung sollte Prettier in Ihre IDE integriert werden:

#### VS Code
1. Installieren Sie die Extension [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
2. Konfigurieren Sie VS Code für die automatische Formatierung beim Speichern:

```json
// .vscode/settings.json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "prettier.requireConfig": true
}
```

#### WebStorm/IntelliJ
1. Gehen Sie zu Settings > Languages & Frameworks > JavaScript > Prettier
2. Wählen Sie den Pfad zur Prettier-Installation (z.B. `node_modules/.bin/prettier`)
3. Aktivieren Sie "On save" bei "Run prettier"

### Häufige Anpassungen

Häufig angepasste Prettier-Einstellungen:

- `printWidth`: Setzen Sie einen höheren Wert für mehr Code pro Zeile
- `singleQuote` vs. `doubleQuote`: Je nach Team-Präferenz
- `tabWidth`: Bei Bedarf auf 4 Spaces erhöhen
- `trailingComma`: "none" für keine Kommas am Ende

## Linting mit ESLint

[ESLint](https://eslint.org/) wird verwendet, um potenzielle Fehler und Stilprobleme im JavaScript/TypeScript-Code zu identifizieren. Es hilft, Best Practices durchzusetzen und Fehler früh im Entwicklungsprozess zu erkennen.

### Konfiguration

Die ESLint-Konfiguration ist in der Datei `.eslintrc.js` definiert:

```javascript
module.exports = {
  root: true,
  env: {
    browser: true,
    es2022: true,
    node: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier', // Muss an letzter Stelle stehen, um Konflikte mit Prettier zu vermeiden
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 2022,
    sourceType: 'module',
  },
  plugins: ['react', 'react-hooks', '@typescript-eslint'],
  rules: {
    // Projekt-spezifische Regeln
    'react/react-in-jsx-scope': 'off', // Nicht mehr nötig in React 17+
    'react/prop-types': 'off', // Wir verwenden TypeScript für Typ-Prüfung
    'no-console': ['warn', { allow: ['warn', 'error'] }],
    // Weitere projektspezifische Regeln...
  },
  settings: {
    react: {
      version: 'detect',
    },
  },
};
```

### Wichtige ESLint-Regeln im Projekt

Bei BankLy X haben wir einige spezifische ESLint-Regeln definiert:

| Regel | Einstellung | Beschreibung |
|-------|-------------|-------------|
| `no-console` | warn | Warnt vor Verwendung von `console.log()`, erlaubt aber `console.warn()` und `console.error()` |
| `react/react-in-jsx-scope` | off | Deaktiviert die Regel, die `import React from 'react'` erfordert (nicht mehr nötig in React 17+) |
| `react-hooks/rules-of-hooks` | error | Stellt sicher, dass Hooks nach den Regeln verwendet werden |
| `react-hooks/exhaustive-deps` | warn | Warnt, wenn Abhängigkeiten in Hooks fehlen |

### Verwendung von ESLint

ESLint kann über npm-Skripte ausgeführt werden:

```bash
# Alle Dateien prüfen
npm run lint

# Linting-Fehler automatisch beheben (wo möglich)
npm run lint:fix
```

### VSCode Integration für ESLint

Für eine optimale Entwicklungserfahrung sollte die ESLint-Extension in VSCode installiert werden:

1. Installieren Sie die [ESLint-Extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
2. Konfigurieren Sie VS Code für automatische Fehlerbehebung beim Speichern:

```json
// .vscode/settings.json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ]
}
```

### WebStorm/IntelliJ Integration für ESLint

1. Gehen Sie zu Settings > Languages & Frameworks > JavaScript > Code Quality Tools > ESLint
2. Aktivieren Sie "Automatic ESLint configuration"
3. Stellen Sie "Run eslint --fix on save" ein

### Ignorieren von Dateien für ESLint

Dateien und Verzeichnisse können von ESLint mit einer `.eslintignore`-Datei ausgeschlossen werden:

```
# Beispiel für .eslintignore
build/
dist/
node_modules/
coverage/
*.config.js
```

## Integration von Prettier mit ESLint

Um Konflikte zwischen Prettier und ESLint zu vermeiden, verwenden wir `eslint-config-prettier` und `eslint-plugin-prettier`.

### Installation

```bash
npm install --save-dev eslint-config-prettier eslint-plugin-prettier
```

### Konfiguration

In `.eslintrc.js`:

```javascript
module.exports = {
  extends: [
    // ... andere Erweiterungen
    'prettier', // Muss als letztes stehen, um alle Konflikte zu deaktivieren
  ],
  plugins: [
    // ... andere Plugins
    'prettier',
  ],
  rules: {
    // ... andere Regeln
    'prettier/prettier': 'error', // ESLint zeigt Prettier-Fehler als ESLint-Fehler an
  },
};
```

## Häufige Probleme und Lösungen

### Problem: ESLint und Prettier haben Konflikte

**Symptom:** ESLint und Prettier formatieren den Code unterschiedlich, was zu ständigen Änderungen führt.

**Lösung:** Stellen Sie sicher, dass `eslint-config-prettier` korrekt konfiguriert ist und `prettier` als letzter Eintrag im `extends`-Array steht:

```javascript
extends: [
  // andere extends...
  'prettier', // Muss am Ende stehen
],
```

### Problem: "No ESLint configuration found"

**Symptom:** ESLint-Fehler "No ESLint configuration found" in der IDE oder beim Ausführen von npm-Skripten.

**Lösung:** Überprüfen Sie, ob die `.eslintrc.js`-Datei im Root-Verzeichnis des Projekts vorhanden ist. Falls ja, stellen Sie sicher, dass `root: true` in der Konfiguration gesetzt ist.

### Problem: Prettier formatiert bestimmte Dateien nicht

**Symptom:** Einige Dateien werden nicht automatisch formatiert.

**Lösung:** Überprüfen Sie die `.prettierignore`-Datei auf Ausschlüsse und prüfen Sie die unterstützten Dateitypen in Ihrer IDE-Konfiguration.

---

Bei Fragen oder Problemen mit ESLint oder Prettier wenden Sie sich bitte an das DevOps-Team oder erstellen Sie ein Issue im Repository.