# Entwicklungsrichtlinien

Diese Seite enthält umfassende Richtlinien zur Code-Qualität und Entwicklungspraktiken für BankLy X. Die Einhaltung dieser Standards gewährleistet eine konsistente Codebase, verbessert die Wartbarkeit und erleichtert die Zusammenarbeit.

## Inhaltsverzeichnis
- [Allgemeine Richtlinien](#allgemeine-richtlinien)
- [Namenskonventionen](#namenskonventionen)
- [React-spezifische Richtlinien](#react-spezifische-richtlinien)
- [State Management](#state-management)
- [Fehlerbehandlung](#fehlerbehandlung)
- [Performance-Optimierung](#performance-optimierung)
- [Dokumentation](#dokumentation)
- [Barrierefreiheit](#barrierefreiheit)

## Allgemeine Richtlinien

### Sprache
- Alle Variablen-, Funktions- und Komponentennamen **müssen auf Englisch** sein
- Kommentare und Dokumentation sollten ebenfalls auf Englisch verfasst werden
- Benutzeroberfläche und sichtbare Texte können auf Deutsch sein (abhängig von der Zielgruppe)

### Formatierung
- Verwenden Sie die im Projekt konfigurierten ESLint- und Prettier-Regeln
- Führen Sie `npm run format` vor jedem Commit aus
- Aktivieren Sie "Format on Save" in Ihrer IDE für eine nahtlose Integration

### Code-Stil
- Halten Sie Funktionen und Komponenten klein und fokussiert (Single Responsibility Principle)
- Maximieren Sie die Lesbarkeit des Codes - schreiben Sie Code für Menschen, nicht für Computer
- Vermeiden Sie doppelten Code (DRY - Don't Repeat Yourself)
- Verwenden Sie aussagekräftige Namen für Variablen, Funktionen und Komponenten

### Kommentierung
- Kommentieren Sie komplexe Logik oder nicht-intuitive Entscheidungen
- Vermeiden Sie unnötige Kommentare für selbsterklärenden Code
- Verwenden Sie JSDoc-Kommentare für Funktionen mit komplexen Parametern oder Rückgabewerten:

```javascript
/**
 * Berechnet den Zinsbetrag basierend auf Kapital, Zinssatz und Zeitraum
 * 
 * @param {number} principal - Der Hauptbetrag in Euro
 * @param {number} rate - Der jährliche Zinssatz (z.B. 0.05 für 5%)
 * @param {number} period - Der Zeitraum in Jahren
 * @returns {number} Der berechnete Zinsbetrag
 */
function calculateInterest(principal, rate, period) {
  return principal * rate * period;
}
```

## Namenskonventionen

Konsistente Namenskonventionen verbessern die Lesbarkeit und Wartbarkeit des Codes erheblich.

### Komponenten
- Verwenden Sie **PascalCase** für Komponentennamen
- Dateien sollten denselben Namen wie die exportierte Komponente haben
- Beispiel: `TransactionList.jsx`, `UserProfile.jsx`

### Funktionen
- Verwenden Sie **camelCase** für Funktionsnamen
- Verben sollten am Anfang des Namens stehen, um die Aktion zu beschreiben
- Beispiel: `calculateInterest()`, `fetchUserData()`

### Variablen
- Verwenden Sie **camelCase** für Variablennamen
- Wählen Sie beschreibende Namen, die den Zweck der Variable klar vermitteln
- Beispiel: `userAccount`, `transactionHistory`

### Konstanten
- Verwenden Sie **UPPER_SNAKE_CASE** für konstante Werte
- Beispiel: `MAX_RETRY_COUNT`, `API_ENDPOINT`

### CSS-Klassen
- Verwenden Sie **kebab-case** für CSS-Klassennamen
- Folgen Sie einer BEM-ähnlichen Methodik (Block, Element, Modifier)
- Beispiel: `transaction-item`, `user-profile__avatar`, `button--primary`

### Hooks
- Beginnen Sie Custom Hooks mit `use`
- Verwenden Sie **camelCase** nach dem `use`-Präfix
- Beispiel: `useTransactionHistory`, `useAuthentication`

## React-spezifische Richtlinien

### Komponenten
- Bevorzugen Sie funktionale Komponenten mit Hooks gegenüber Klassenkomponenten
- Halten Sie Komponenten klein und fokussiert auf einen bestimmten Zweck
- Extrahieren Sie wiederverwendbare Logik in Custom Hooks
- Vermeiden Sie übermäßiges Nesting von Komponenten

```javascript
// Gut - Funktionale Komponente mit Hooks
function TransactionItem({ transaction }) {
  const { formatCurrency } = useFormatting();
  
  return (
    <div className="transaction-item">
      <span>{transaction.date}</span>
      <span>{transaction.description}</span>
      <span>{formatCurrency(transaction.amount)}</span>
    </div>
  );
}
```

### Props
- Verwenden Sie Destructuring für Props
- Dokumentieren Sie Props mit PropTypes oder TypeScript-Typen
- Setzen Sie sinnvolle Standardwerte mit `defaultProps` oder Destructuring-Defaults

```typescript
type ButtonProps = {
  variant?: 'primary' | 'secondary' | 'text';
  size?: 'small' | 'medium' | 'large';
  onClick: () => void;
  disabled?: boolean;
  children: React.ReactNode;
};

function Button({ 
  variant = 'primary', 
  size = 'medium', 
  onClick, 
  disabled = false, 
  children 
}: ButtonProps) {
  // Komponenten-Implementierung
}
```

### Performance-Optimierungen
- Verwenden Sie `React.memo()` für rechenintensive Komponenten
- Nutzen Sie `useCallback()` für Funktionen, die als Props übergeben werden
- Setzen Sie `useMemo()` für teure Berechnungen ein

```javascript
// Funktion mit useCallback memoizieren
const handleSubmit = useCallback((data) => {
  // Logik für Submit-Handling
}, [/* Abhängigkeiten */]);

// Werte mit useMemo memoizieren
const sortedTransactions = useMemo(() => {
  return [...transactions].sort((a, b) => new Date(b.date) - new Date(a.date));
}, [transactions]);
```

## State Management

### Lokaler State
- Verwenden Sie `useState` für komponentenlokalen State
- Halten Sie den State so nah wie möglich an den Komponenten, die ihn benötigen

```javascript
function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### Context API
- Nutzen Sie React Context für globalen State
- Unterteilen Sie den Context in logische Bereiche (Auth, UI-Settings, etc.)
- Implementieren Sie eine effiziente Context-Struktur, um unnötige Re-Renders zu vermeiden

```javascript
// Context erstellen
const AuthContext = createContext();

// Provider-Komponente
function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  // Authentifizierungslogik
  
  return (
    <AuthContext.Provider value={{ user, loading, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// Custom Hook für einfachen Zugriff
function useAuth() {
  return useContext(AuthContext);
}
```

### Komplexer State
- Verwenden Sie `useReducer` für komplexen State mit verschiedenen Update-Typen
- Definieren Sie klare Actions und Reducer-Funktionen

```javascript
function transactionReducer(state, action) {
  switch (action.type) {
    case 'ADD_TRANSACTION':
      return [...state, action.payload];
    case 'REMOVE_TRANSACTION':
      return state.filter(transaction => transaction.id !== action.payload);
    case 'CLEAR_TRANSACTIONS':
      return [];
    default:
      return state;
  }
}

function TransactionManager() {
  const [transactions, dispatch] = useReducer(transactionReducer, []);
  
  // Komponenten-Logik
}
```

## Fehlerbehandlung

### Asynchrone Operationen
- Implementieren Sie angemessene Fehlerbehandlung für alle asynchronen Operationen
- Verwenden Sie try/catch-Blöcke für potentiell fehleranfällige Operationen

```javascript
async function fetchUserData() {
  try {
    setLoading(true);
    const response = await api.get('/user');
    setUser(response.data);
  } catch (error) {
    setError('Failed to fetch user data');
    console.error('Error fetching user data:', error);
  } finally {
    setLoading(false);
  }
}
```

### Benutzerfreundliche Fehlermeldungen
- Zeigen Sie benutzerfreundliche Fehlermeldungen an
- Unterscheiden Sie zwischen technischen Fehlern und Benutzerfehlern
- Bieten Sie Lösungsvorschläge an, wenn möglich

### Fehler-Boundaries
- Verwenden Sie React Error Boundaries, um UI-Fehler einzugrenzen
- Implementieren Sie Fallback-UIs für Fehlerszenarien

```javascript
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    // Log error to monitoring service
    logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong. Please try again later.</h1>;
    }

    return this.props.children;
  }
}
```

## Performance-Optimierung

### Rendering-Optimierung
- Vermeiden Sie unnötige Re-Renders durch korrekte Verwendung von Memoization
- Optimieren Sie Rendering-Zyklen mit `useMemo`, `useCallback` und `React.memo`
- Verwenden Sie die React DevTools zur Identifizierung von Performance-Problemen

### Lazy Loading
- Implementieren Sie Lazy Loading für große Komponenten mit `React.lazy()`
- Verwenden Sie Code-Splitting, um die initiale Bundle-Größe zu reduzieren

```javascript
const ReportDashboard = React.lazy(() => import('./ReportDashboard'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <ReportDashboard />
    </Suspense>
  );
}
```

### Listen-Rendering
- Verwenden Sie immer eine eindeutige `key` für Listen-Items
- Vermeiden Sie die Verwendung des Index als Key, wenn Elemente hinzugefügt, entfernt oder neu angeordnet werden können
- Implementieren Sie virtualisierte Listen für sehr lange Listen (z.B. mit `react-window`)

```javascript
function TransactionList({ transactions }) {
  return (
    <ul>
      {transactions.map(transaction => (
        <li key={transaction.id}>
          {transaction.description}: {transaction.amount}
        </li>
      ))}
    </ul>
  );
}
```

## Dokumentation

### Code-Dokumentation
- Dokumentieren Sie komplexe Funktionen mit JSDoc
- Erklären Sie wichtige Algorithmen oder Geschäftslogik
- Halten Sie Dokumentation aktuell bei Codeänderungen

### Komponentendokumentation
- Dokumentieren Sie Props und deren Zweck
- Beschreiben Sie Komponenten-Verhalten und Einschränkungen
- Fügen Sie Beispiele für die Verwendung hinzu

## Barrierefreiheit

- Implementieren Sie semantisches HTML
- Stellen Sie ausreichenden Farbkontrast sicher
- Verwenden Sie ARIA-Attribute, wo erforderlich
- Testen Sie mit Screenreadern und Tastaturnavigation
- Orientieren Sie sich an den WCAG 2.1 AA-Richtlinien

```jsx
// Schlecht
<div onClick={handleClick}>Submit</div>

// Gut
<button 
  onClick={handleClick}
  aria-label="Submit form"
  disabled={isSubmitting}
>
  {isSubmitting ? 'Submitting...' : 'Submit'}
</button>
```

---

Diese Richtlinien dienen als Grundlage für die Entwicklung von BankLy X. Sie sollten regelmäßig überprüft und aktualisiert werden, um bewährte Praktiken und neue Erkenntnisse zu berücksichtigen.

Bei Fragen oder Vorschlägen zu diesen Richtlinien wenden Sie sich bitte an das Kernentwicklungsteam.