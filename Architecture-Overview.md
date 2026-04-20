# Architecture Overview - Mensa App Addon

## Panoramica

Mensa App Addon è un'applicazione React + Vite + Material-UI caricata all'interno di una WebView nell'app mobile Mensa Italia (Flutter). L'addon dimostra il ciclo di vita completo di un componente firmato integrato nell'app mobile: il dispositivo mobile carica l'addon da GitHub Pages, verifica la firma dei dati utilizzando PocketBase come backend di fiducia, e gestisce il rilascio pulito attraverso un redirect a uno URL sorvegliato.

**Stack tecnologico principale:**
- Frontend: React 18.3 + Vite 5.3
- UI Framework: Material-UI (MUI) 5.16
- Routing: React Router 6.25
- Firma cryptografica: node-forge 1.3
- CI/CD: GitHub Pages + Actions
- Backend di fiducia: PocketBase (https://svc.mensa.it)
- Hosting: GitHub Pages (https://mensa-italia.github.io/mensa_app_addon/)

---

## Diagramma dell'Architettura

### 1. Diagramma di Deployment e Flusso Dati

```mermaid
graph TB
    subgraph "Mobile (Flutter)"
        MobileApp["Mensa Italia App<br/>(Flutter)"]
    end
    
    subgraph "WebView (React)"
        WebView["WebView Container"]
        Addon["React Addon<br/>(Signature Verification)"]
    end
    
    subgraph "Backend (PocketBase)"
        PB["PocketBase<br/>(https://svc.mensa.it)"]
        Verify["POST /api/cs/verify-signature"]
        Keys["GET /api/cs/keys/:addon_id"]
    end
    
    subgraph "Static Hosting"
        GHPages["GitHub Pages<br/>(https://mensa-italia.github.io/mensa_app_addon/)"]
    end
    
    subgraph "Exit Point"
        GoBack["https://svc.mensa.it/goback"]
    end
    
    MobileApp -->|1. Open Addon| WebView
    WebView -->|2. Load| GHPages
    GHPages -->|3. React App<br/>(?payload=...&signature=...)| Addon
    Addon -->|4a. Verify Signature| Verify
    Verify -->|4b. Returns 'OK'| Addon
    Addon -->|4c. Decode Base64 Payload| Addon
    Addon -->|5. User Interacts| Addon
    Addon -->|6. Back Button| GoBack
    GoBack -->|7. Intercept URL<br/>Close WebView| MobileApp
    Addon -->|Optional: Get Public Key<br/>for Local Verification| Keys
```

### 2. Ciclo di Vita dell'Addon

```
┌─────────────────────────────────────────────────────────────────┐
│ ADDON LIFECYCLE                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ 1. USER OPENS ADDON FROM MOBILE APP                            │
│    └─> Mobile app prepares signed payload (JSON base64)        │
│    └─> Mobile app appends query parameters:                    │
│        ?payload={base64_json}&signature={base64_sig}           │
│    └─> Opens WebView with URL:                                 │
│        https://mensa-italia.github.io/mensa_app_addon/         │
│        ?payload=eyJuYW1l...&signature=MIIB...                  │
│                                                                 │
│ 2. REACT APP BOOTSTRAPS                                        │
│    └─> React monta il router con basename="/mensa_app_addon"   │
│    └─> <App /> component inizia ciclo di vita                  │
│    └─> useSearchParams legge parametri URL                     │
│                                                                 │
│ 3. SIGNATURE VERIFICATION (CRITICAL)                           │
│    └─> Payload = atob(searchParams.get('payload'))             │
│    └─> Signature = atob(searchParams.get('signature'))         │
│    └─> POST FormData to:                                       │
│        https://svc.mensa.it/api/cs/verify-signature/oakk7cnn   │
│    └─> Backend verifica firma RSA                              │
│    └─> Response: 'OK' o error                                  │
│    └─> Se OK: decode payload (JSON.parse) → setUser(userData)  │
│                                                                 │
│ 4. ADDON UI IS SHOWN (TRUSTED STATE)                           │
│    └─> Payload verificato ✓                                    │
│    └─> User data disponibile per UI                            │
│    └─> MUI Theme applicato (white primary, orange secondary)   │
│    └─> AppBar con back button                                  │
│    └─> User interacts con addon                                │
│                                                                 │
│ 5. USER TAPS BACK BUTTON (OR ADDON NAVIGATION)                 │
│    └─> handleBackButtonClick()                                 │
│    └─> window.open('https://svc.mensa.it/goback')              │
│                                                                 │
│ 6. MOBILE APP INTERCEPTS URL                                   │
│    └─> URL interceptor riconosce /goback                       │
│    └─> Close WebView                                           │
│    └─> Return to previous screen in mobile app                 │
│    └─> ADDON SESSION TERMINATED                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Struttura del Progetto

```
mensa_app_addon/
├── .github/
│   └── workflows/
│       └── main.yaml                 # GitHub Actions CI/CD
│           ├─ Trigger: push to main
│           ├─ npm install
│           ├─ npm run build (Vite)
│           └─ Deploy dist/ to gh-pages via peaceiris/actions-gh-pages@v3
│
├── public/
│   ├── mensadata.json                # Metadata addon (ID, nome, descrizione, versione)
│   ├── app_icon.png                  # Icona addon (visualizzata in mobile app)
│   └── vite.svg                      # Vite logo (template)
│
├── src/
│   ├── main.jsx                      # Entry point
│   │   ├─ React.StrictMode wrapper
│   │   ├─ createBrowserRouter con basename="/mensa_app_addon"
│   │   ├─ Single route: path="/" → <App />
│   │   └─ ReactDOM.createRoot → #root
│   │
│   ├── App.jsx                       # Root component (Firma verification + UI)
│   │   ├─ useSearchParams() → payload, signature
│   │   ├─ useState(user, setUser)
│   │   ├─ useEffect → checkUser()
│   │   ├─ checkUser() POST verify-signature
│   │   ├─ ThemeProvider (MUI theme)
│   │   ├─ AppBar con back button (handleBackButtonClick)
│   │   ├─ MUI Toolbar, Typography, Button, IconButton
│   │   └─ render user.name se firma OK
│   │
│   ├── index.css                     # Global reset + font
│   │   ├─ html, body margin/padding: 0
│   │   ├─ font-family: 'Roboto', sans-serif (@fontsource/roboto)
│   │   └─ CSS reset minimalista
│   │
│   └── App.css                       # Vuoto di default (extend in App.jsx)
│
├── index.html                        # HTML template
│   ├─ <!doctype html>
│   ├─ <meta charset="UTF-8" />
│   ├─ <meta name="viewport" content="width=device-width, initial-scale=1.0" />
│   ├─ <title>Mensa App Addon - Hello World</title>
│   ├─ <div id="root"></div>
│   └─ <script type="module" src="/src/main.jsx"></script>
│
├── vite.config.js                    # Vite configuration
│   ├─ base: './' (relative paths per GitHub Pages)
│   ├─ plugins: [react()] (JSX support)
│   └─ defineConfig standard
│
├── package.json                      # Dependencies + scripts
│   ├─ name: "mensa_app_addon"
│   ├─ version: "0.0.0"
│   ├─ type: "module" (ES modules)
│   ├─ scripts:
│   │   ├─ dev: vite
│   │   ├─ build: vite build
│   │   ├─ lint: eslint . --ext js,jsx
│   │   └─ preview: vite preview
│   ├─ dependencies:
│   │   ├─ @emotion/react, @emotion/styled
│   │   ├─ @mui/material, @mui/icons-material
│   │   ├─ @fontsource/roboto
│   │   ├─ react, react-dom, react-router-dom
│   │   ├─ node-forge (firma cryptografica)
│   │   └─ (vedi package.json per versioni esatte)
│   └─ devDependencies: @vitejs/plugin-react, eslint, vite
│
└── .eslintrc.cjs                     # ESLint config
    └─ react-plugin per JSX rules
```

---

## Bootstrap React e Routing

### main.jsx - Entry Point

```javascript
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import {
    createBrowserRouter,
    RouterProvider,
} from "react-router-dom";
import './index.css'

// Unica route: "/" → <App />
const router = createBrowserRouter([
    {
        path: "/",
        element: <App />,
    },
], {
    basename: "/mensa_app_addon",  // CRITICAL: GitHub Pages subpath
});

// React 18 createRoot con StrictMode
ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
      <RouterProvider router={router} />
  </React.StrictMode>,
)
```

**Punti chiave:**
- `basename: "/mensa_app_addon"` → Gli asset sono ospitati in https://mensa-italia.github.io/mensa_app_addon/
- `<StrictMode>` → Double-render in dev per rilevare side effects
- `<RouterProvider>` → Provvede routing context
- Single route "/" → Tutta l'app è una pagina (SPA)

### index.html - HTML Template

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mensa App Addon - Hello World</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

**Note:**
- Viewport mobile-friendly per WebView
- Entry point JavaScript: `/src/main.jsx`
- No pre-load di CSS (Vite injetta in bundle)

---

## Verifica della Firma (App.jsx)

### Architettura di Sicurezza

**Modello di fiducia:**
1. **Payload non attendibile finché non verificato** → Arriva da URL, potrebbe essere manomesso
2. **Backend PocketBase come autorità di fiducia** → Possiede la chiave privata per la firma
3. **Verifica firma server-side** → POST a `/api/cs/verify-signature/oakk7cnnzpi5wlo`
4. **Solo dopo 'OK'** → Decode payload e mostri UI

### Flusso di Verifica

```javascript
const checkUser = () => {
    const payload = searchParams.get('payload')     // urlsafe base64 JSON
    const signature = searchParams.get('signature')  // urlsafe base64 signature
    const formData = new FormData()
    formData.append('payload', payload)
    formData.append('signature', signature)

    // POST al backend di fiducia
    fetch("https://svc.mensa.it/api/cs/verify-signature/oakk7cnnzpi5wlo", {
        method: 'POST',
        body: formData
    })
    .then(response => response.text())
    .then(data => {
        if (data === 'OK') {
            // ✓ Firma verificata → Decode payload
            setUser(JSON.parse(atob(payload)))
        }
        // else: ignora (user rimane null, UI mostra messaggio di errore)
    })
}
```

### Verifica Locale (Opzionale, Avanzato)

Per addon con alto throughput, è consigliato implementare la verifica RSA client-side per ridurre dipendenza dal backend condiviso:

```javascript
// 1. Fetch chiave pubblica una volta
const response = await fetch('https://svc.mensa.it/api/cs/keys/oakk7cnnzpi5wlo');
const { publicKey } = await response.json();

// 2. Usa node-forge per verificare firma localmente
import forge from 'node-forge';

const verifyLocalSignature = (payload, signature, publicKey) => {
    const md = forge.md.sha256.create();
    md.update(atob(payload));
    const verified = publicKey.verify(md.digest().bytes(), atob(signature));
    return verified;
}

// 3. Solo se verificata localmente → decode payload
if (verifyLocalSignature(payload, signature, publicKeyObj)) {
    setUser(JSON.parse(atob(payload)));
}
```

**Dipendenza:** `node-forge` nel package.json per RSA crypto client-side.

---

## Material-UI Theme e Styling

### Tema MUI

```javascript
const theme = createTheme({
    palette: {
        primary: {
            main: '#ffffff',      // White (AppBar background)
        },
        secondary: {
            main: orange[500],     // Orange (Accent buttons, highlights)
        },
    },
})
```

**Motivazione:**
- **Bianco primario** → AppBar su fondo chiaro (Material Design standard)
- **Arancione secondario** → Accent color coerente con brand Mensa
- **Consistenza con app mobile** → Design unificato Flutter ↔ Web addon

### Componenti MUI Utilizzati

| Componente | Utilizzo | Props Tipici |
|-----------|----------|--------------|
| `<AppBar>` | Header top con back button | `position="static"` |
| `<Toolbar>` | Container per AppBar items | Default layout |
| `<IconButton>` | Back button | `edge="start"`, `color="inherit"` |
| `<Typography>` | Text heading + body | `variant="h6"`, `component="div"` |
| `<Button>` | Action button | `variant="contained"`, `color="secondary"` |
| `<Box>` | Layout container | `sx={{ p: 2 }}` (padding shorthand) |
| `<ThemeProvider>` | Theme context wrapper | `theme={theme}` |

### Styling Approach

```javascript
<Button
    variant="contained"
    color="secondary"
    onClick={handleButtonClick}
    sx={{ mt: 2 }}  // MUI sx prop per inline styles
>
    Click me!
</Button>
```

**MUI sx prop:**
- `sx={{ mt: 2 }}` = `margin-top: 2 * 8px` (MUI spacing unit = 8px)
- `sx={{ p: 2 }}` = `padding: 16px`
- Integrazione diretta con tema (nessun CSS separato)

---

## Stato e Gestione Dati

### useSearchParams Hook

```javascript
const [searchParams] = useSearchParams();
const payload = searchParams.get('payload');      // URL query param
const signature = searchParams.get('signature');  // URL query param
```

**Fonte dati:** URL della WebView passato da mobile app:
```
https://mensa-italia.github.io/mensa_app_addon/?payload=BASE64_JSON&signature=BASE64_SIG
```

### State con useState

```javascript
const [user, setUser] = useState(null)  // User data dopo verifica firma
```

**Tipo user (esempio):**
```javascript
{
  id: "user123",
  name: "Marco Rossi",
  email: "marco@mensa.it",
  power: "admin"  // Custom claim dal payload
}
```

### useEffect per Verifica

```javascript
useState(() => {
    checkUser()  // Esegui verifica firma al mount
}, [])  // Dependency array vuoto = esegui solo al mount
```

**Attenzione:** Il codice usa `useState` per effect, che è un bug. Dovrebbe essere `useEffect`:
```javascript
useEffect(() => {
    checkUser()
}, [searchParams])
```

---

## Ciclo di Vita Completo

### 1. Mobile App Apre Addon

```
Mobile app (Flutter)
  ↓ getUserAccessData(addonId)
  ↓ POST https://svc.mensa.it/api/cs/auth → Ottiene payload + signature
  ↓ Crea URL firmato
  ↓ WebViewController.loadUrl(url)
```

### 2. WebView Carica React App

```
WebView
  ↓ index.html caricato
  ↓ main.jsx parse + esecuzione
  ↓ React monta <App />
```

### 3. App Verifica Firma

```
<App />
  ↓ useSearchParams() legge ?payload & ?signature
  ↓ useEffect() → checkUser()
  ↓ POST verify-signature → "OK" ricevuto
  ↓ setUser(JSON.parse(atob(payload)))
```

### 4. UI Renderizza

```
<ThemeProvider theme={theme}>
  <AppBar>
    <Toolbar>
      <IconButton onClick={handleBackButtonClick}>
        <ArrowBackIcon />
      </IconButton>
      <Typography>Hello World!</Typography>
    </Toolbar>
  </AppBar>
  <Box sx={{ p: 2 }}>
    {user && `Hello ${user.name}!`}
  </Box>
</ThemeProvider>
```

### 5. User Taps Back

```
handleBackButtonClick()
  ↓ window.open('https://svc.mensa.it/goback')
  ↓ Mobile app URLInterceptor recognizes /goback
  ↓ Close WebView
  ↓ Back to mobile app (smooth UX)
```

---

## CI/CD: GitHub Actions e GitHub Pages

### GitHub Actions Workflow (.github/workflows/main.yaml)

```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main          # Trigger su push a main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v2

      - name: Set up Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'    # Node 16+ per ES modules

      - name: Install dependencies
        run: npm install         # Installa package.json deps

      - name: Build project
        run: npm run build       # Vite build → dist/

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist    # Pubblica dist/ a gh-pages branch
```

### Processo di Deploy

```
1. Push a main branch
   ↓
2. GitHub Actions triggered
   ↓
3. Checkout code
   ↓
4. npm install (lock dependencies)
   ↓
5. npm run build
   ├─ Vite build (src/ → dist/)
   ├─ Bundle JavaScript (React, MUI, etc.)
   ├─ CSS minified, image optimization
   └─ Output: dist/{index.html, assets/*, ...}
   ↓
6. peaceiris/actions-gh-pages@v3
   ├─ Push dist/ contents to gh-pages branch
   └─ GitHub Pages auto-serve
   ↓
7. Site available at:
   https://mensa-italia.github.io/mensa_app_addon/
   ↓
8. Mobile app loads in WebView
```

### Vite Configuration (vite.config.js)

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  base: './',        // CRITICAL: GitHub Pages subdir
  plugins: [react()],
})
```

**Perché `base: './'`?**
- Senza: asset URL assoluti → /assets/main.js (rooti al dominio)
- Con: asset URL relativi → ./assets/main.js (relativi alla pagina)
- GitHub Pages serve da subdir → Richiede URL relativi

---

## Dipendenze Critiche

### package.json Dependencies

```json
{
  "dependencies": {
    "@emotion/react": "^11.13.0",
    "@emotion/styled": "^11.13.0",
    "@fontsource/roboto": "^5.0.13",
    "@mui/icons-material": "^5.16.5",
    "@mui/material": "^5.16.5",
    "node-forge": "^1.3.1",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.25.1"
  }
}
```

| Pacchetto | Versione | Ruolo | Perché |
|-----------|----------|-------|--------|
| `react` | 18.3.1 | React library | Framework UI |
| `react-dom` | 18.3.1 | React DOM renderer | Mounting in #root |
| `react-router-dom` | 6.25.1 | Routing (useSearchParams) | URL query params |
| `@mui/material` | 5.16.5 | Material Design components | AppBar, Button, etc. |
| `@mui/icons-material` | 5.16.5 | Material icons | ArrowBackIcon |
| `@fontsource/roboto` | 5.0.13 | Roboto font | Typography |
| `@emotion/react` | 11.13.0 | CSS-in-JS | MUI style engine |
| `@emotion/styled` | 11.13.0 | Styled components | MUI theming |
| `node-forge` | 1.3.1 | RSA crypto | Firma verification (opzionale) |

### Perché node-forge?

Se implementi verifica firma **client-side** (non server-side), necessiti libreria crypto per:
- Parsare chiave pubblica RSA
- Verificare firma digitale (RSA-SHA256)

```javascript
import forge from 'node-forge';

const publicKeyObj = forge.pki.publicKeyFromPem(publicKeyPem);
const verified = publicKeyObj.verify(digest.bytes(), signatureBytes);
```

Se usi solo verifica server-side (POST a `/api/cs/verify-signature`), node-forge è facoltativo.

---

## Metadati Addon (mensadata.json)

### public/mensadata.json

```json
{
  "id": "oakk7cnnzpi5wlo",
  "name": "Hello World",
  "description": "This is a test addon, is intended only for demonstration purpose",
  "icon": "https://mensa-italia.github.io/mensa_app_addon/app_icon.png",
  "version": "1.0.0",
  "permissions": []
}
```

**Campi:**
- **id** → Addon unique ID (anche addon_id per chiama API)
- **name** → Display name in mobile app
- **description** → Addon description
- **icon** → URL icona (visualizzata in gallery addon)
- **version** → Semantic versioning (per aggiornamenti)
- **permissions** → Array di permission strings (non implementate nel template)

**Utilizzo:**
1. Mobile app legge mensadata.json da remote URL
2. Mostra icona + nome in addon picker UI
3. Backend usa `id` per verificare firma addon

---

## Flusso di Sicurezza Approfondito

### Scenario di Attacco Potenziale

```
Attaccante intercetta HTTPS (MITM)
  ↓ Modifica ?payload o ?signature nei parametri URL
  ↓ Passa URL modificato a WebView
  ↓ App riceve payload falso
  ↓ POST verify-signature con dati falsi
  ↓ Backend firma RSA non corrisponde
  ↓ Response: error/NOT_OK (non "OK")
  ↓ setUser() non chiamato (user rimane null)
  ↓ UI mostra generico "Unable to verify"
  ✓ ATTACCO MITIGATO
```

### Difese Implementate

1. **HTTPS obbligatorio** → Non possibile intercettare su HTTPS valido
2. **Firma RSA 2048+** → Impossibile falsificare senza chiave privata
3. **Backend verification** → Autorità di fiducia (PocketBase)
4. **No state senza verifica** → user rimane null finché `data === 'OK'`
5. **Payload decode con atob** → JSON.parse con error handling

### Estensione: Pinning della Chiave Pubblica

Per massima sicurezza, addon potrebbe cacheare chiave pubblica:

```javascript
// In manifest o hardcodato (per test addon)
const HARDCODED_PUBLIC_KEY = `-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...
-----END PUBLIC KEY-----`;

// Verifica locale
const verifyLocalSignature = (payload, signature) => {
    const publicKey = forge.pki.publicKeyFromPem(HARDCODED_PUBLIC_KEY);
    const md = forge.md.sha256.create();
    md.update(atob(payload));
    return publicKey.verify(md.digest().bytes(), atob(signature));
}
```

**Vantaggi:**
- Zero dipendenza da `/api/cs/keys` durante addon execution
- Velocità (no extra API call)
- Offline capability

**Svantaggi:**
- Hardcoding della chiave richiede update manuale ad ogni rotazione
- Rompibilità per test/dev (chiave cambia)

---

## Considerazioni Architetturali

### 1. Monoliticità vs Modularità

L'addon è **intencionalmente monolitico** (single App.jsx) perché:
- Scope ristretto (demo reference)
- Load time critico in WebView mobile
- Verifica firma centralizzata e trasparente

Per addon produttivi più complessi, refactor suggerito:
```
src/
├── components/
│   ├── Header.jsx
│   ├── Footer.jsx
│   └── Content.jsx
├── hooks/
│   └── useVerifySignature.js
├── services/
│   └── signatureService.js
└── App.jsx (orchestration)
```

### 2. State Management

Attualmente **useState** locale per user. Opzioni scalabili:
- **Context API** → Shared state across components (no deps)
- **Redux** → Complex state con time-travel (overkill per addon)
- **Zustand** → Lightweight state manager (minimale)

### 3. Error Handling

Attuale: Payload fallisce silenziosamente (user rimane null). Miglioramenti:
```javascript
const [error, setError] = useState(null);

.then(data => {
    if (data === 'OK') {
        setUser(JSON.parse(atob(payload)));
        setError(null);
    } else {
        setError('Firma non valida. Contatta supporto.');
    }
})
.catch(err => {
    setError(`Errore verifica: ${err.message}`);
});

// Render
{error && <Alert severity="error">{error}</Alert>}
```

### 4. Loading State

Durante verifica firma POST, mostrare spinner:
```javascript
const [isVerifying, setIsVerifying] = useState(true);

const checkUser = () => {
    setIsVerifying(true);
    fetch(...)
    .finally(() => setIsVerifying(false));
};

{isVerifying ? <CircularProgress /> : <AppBar>...</AppBar>}
```

---

## Estensibilità e Roadmap

### Features Potenziali

| Feature | Complessità | Priorità | Note |
|---------|-------------|----------|------|
| Multiple routes | Bassa | Media | Aggiungere route a app.router + views |
| Form submission | Media | Alta | Validazione + API POST al backend |
| Local caching (IndexedDB) | Media | Media | Offline capability addon |
| WebSocket realtime | Alta | Bassa | PocketBase subscriptions |
| Payment processing | Alta | Bassa | Integrare Stripe/PayPal |
| Dark mode toggle | Bassa | Bassa | MUI createTheme switch |
| Multi-language (i18n) | Media | Media | easy_localization o i18next |

### Aggiornamento Vite/React

Dipendenze lockate in package-lock.json. Per aggiornamenti:
```bash
npm outdated                    # Mostra outdated packages
npm update @mui/material@latest # Aggiorna specifico
npm audit fix                   # Auto-fix vulnerabilità
```

---

## Testing e Debugging

### Development Workflow

```bash
npm run dev              # Vite dev server (hot reload)
                         # Accedi: http://localhost:5173

npm run build            # Production build (dist/)

npm run preview          # Anteprima dist/ localmente
                         # Accedi: http://localhost:4173
```

### Debug in WebView

```javascript
// Aggiungi a console
console.log('Payload:', payload);
console.log('Signature:', signature);
console.log('User:', user);

// Oppure inspeciona DOM
// React DevTools extension: https://github.com/facebook/react/tree/main/packages/react-devtools-extension
```

### Simulare Parametri URL in Dev

```bash
# Dev server con parametri
http://localhost:5173/?payload=eyJuYW1lIjoiVGVzdCJ9&signature=ABC...
```

Per test offline della verifica:
```javascript
const testPayload = btoa(JSON.stringify({name: 'Test User'}));
const testSignature = 'dummy_signature_for_testing';
// Modifica searchParams manualmente in dev
```

---

## Deployment Checklist

Prima di mergere a `main`:

- [ ] Testato locally con `npm run dev`
- [ ] Build successful (`npm run build`)
- [ ] No ESLint warnings (`npm run lint`)
- [ ] Firma verification tested con vero payload da PocketBase
- [ ] Back button reindirizza correttamente a `/goback`
- [ ] mensadata.json aggiornato (versione incremented)
- [ ] GitHub Actions workflow visible in Actions tab
- [ ] Verificare deploy completato (check gh-pages branch)
- [ ] Testare URL finale: `https://mensa-italia.github.io/mensa_app_addon/`

---

## Glossario Termini

| Termine | Significato |
|---------|------------|
| **Addon** | Web app React caricata in WebView dall'app mobile Mensa |
| **Firma digitale** | Cryptographic signature (RSA) sul payload per provarne integrità |
| **Payload** | JSON base64 contenente dati utente (id, name, email, etc.) |
| **PocketBase** | Backend open-source con API REST + realtime subscriptions |
| **WebView** | Browser engine embedito in app mobile per caricare web content |
| **GitHub Pages** | Static hosting gratuito tramite GitHub (https://github.com/pages) |
| **Vite** | Frontend build tool (bundler) estremamente veloce |
| **MUI** | Material-UI, libreria React per componenti Material Design |
| **basename** | Subdir path per React Router (es. /mensa_app_addon per GitHub Pages) |

---

## Conclusioni

Mensa App Addon è un reference implementation minimalista ma completo di un componente web firmato integrato in app mobile. Enfatizza:

1. **Sicurezza** → Firma RSA verificata lato server (PocketBase autorità di fiducia)
2. **Semplicità** → Single App.jsx, minimal routing, focus su verifica dati
3. **Mobile-first** → WebView optimized, vite base path, back button flow
4. **DevOps automatico** → GitHub Actions CI/CD, zero-downtime deploy
5. **Scalabilità** → React Router + MUI infrastructure pronta per estensione

Il ciclo di vita addon (open → verify → show UI → back → close) è idempotente e sicuro, proteggendo l'integrità dei dati con firma digitale end-to-end da mobile app a WebView.

**Punti di forza:**
- Verifica firma centralizzata nel component root
- Tema MUI unificato mobile ↔ web
- CI/CD fully automated
- Modello di trust esplicito (payload untrusted → backend verification → trusted state)

**Aree di miglioramento:**
- Aggiungere error boundary per crash recovery
- Implementare loading state durante verifica
- Logging strutturato per monitoraggio
- Unit test per checkUser() logic
- Performance profiling in WebView (bundle size, time-to-interactive)
