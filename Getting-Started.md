# Getting Started - Mensa App Addon

Questa guida ti accompagna nell'installazione e nell'avvio di **Mensa App Addon**, un progetto React + Vite + Material-UI per sviluppare addon per l'ecosistema mobile Mensa Italia.

## Informazioni Progetto

- **Nome Pacchetto**: mensa_app_addon
- **Versione**: 0.0.0
- **Framework**: React 18.3.1
- **Build Tool**: Vite 5.3.4
- **UI Library**: Material-UI 5.16.5
- **Router**: React Router DOM 6.25.1
- **Package Manager**: npm

## Prerequisiti

Prima di iniziare, assicurati di avere installato:

### Generale
- **Git**: Controllo versione
- **Node.js 16.x+** (il workflow CI usa 16)
  - Verifica con: `node --version`
- **npm**: Package manager per JavaScript
  - Verifica con: `npm --version`

## Clonare il Repository

```bash
git clone https://github.com/Mensa-Italia/mensa_app_addon.git
cd mensa_app_addon
```

## Installazione delle Dipendenze

Installa tutte le dipendenze npm:

```bash
npm install
```

### Dipendenze Principali

Il progetto utilizza le seguenti dipendenze:

- **React 18.3.1**: Framework UI
- **React DOM 18.3.1**: Rendering DOM
- **Vite 5.3.4**: Build tool e dev server
- **Material-UI 5.16.5**: Componenti UI professionali
  - `@mui/material`: Componenti MUI
  - `@mui/icons-material`: Icone MUI
- **React Router DOM 6.25.1**: Routing dell'applicazione
- **@emotion/react e @emotion/styled**: CSS-in-JS per MUI
- **@fontsource/roboto**: Font Roboto (usato da MUI)
- **node-forge 1.3.1**: Libreria per criptografia e verifica delle firme

### Dipendenze di Sviluppo

- **ESLint 8.57.0**: Linting del codice
  - Plugin per React, React Hooks e React Refresh
- **Vite plugin React 4.3.1**: Supporto JSX ottimizzato per Vite
- **TypeScript types**: Type definitions per React e React DOM

## Script Disponibili

### Esecuzione in Sviluppo

```bash
npm run dev
```

Avvia il server di sviluppo Vite sulla porta **5173** (default). L'applicazione si aprirà a `http://localhost:5173/mensa_app_addon/` (nota il percorso base).

**Hot Module Replacement (HMR)** è abilitato: le modifiche ai file vengono ricaricate istantaneamente nel browser.

### Build per Produzione

```bash
npm run build
```

Compila il progetto per la produzione. L'output si trova nella cartella `dist/`:
- Bundle minificato e ottimizzato
- File statici (CSS, JS, immagini)
- `mensadata.json` viene copiato automaticamente

La configurazione Vite usa `base: './'` per garantire che il build funzioni su qualsiasi percorso di deployment.

### Linting

```bash
npm run lint
```

Controlla il codice con ESLint. La policy è **zero warnings**: il comando fallisce se ci sono warning, non solo errori. Leggi la configurazione in `.eslintrc.cjs`.

### Preview Build Locale

```bash
npm run preview
```

Avvia un server locale per testare il bundle di produzione prima del deploy. Utile per verificare che il build sia corretto senza deployare.

## Gotcha: Basename Router

**IMPORTANTE**: L'applicazione è configurata con un basename di router `/mensa_app_addon`. Questo significa che:

- **Durante lo sviluppo**: accedi all'app a `http://localhost:5173/mensa_app_addon/`
- **Non** a `http://localhost:5173/`

Se navighi a `http://localhost:5173/` riceverai un errore 404 dal router React.

**Motivo**: l'addon viene hostato sotto un percorso specifico quando integrato nell'app Mensa. Il basename è definito in `src/main.jsx`:

```javascript
const router = createBrowserRouter([...], {
    basename: "/mensa_app_addon",
});
```

### Come testare correttamente

1. Avvia il server: `npm run dev`
2. Apri il browser a: **http://localhost:5173/mensa_app_addon/**
3. L'app caricherà normalmente

Se vuoi cambiare il basename (es. per testare con un percorso diverso), modifica `src/main.jsx` e il build.

## Verifica della Firma Digitale

L'app addon riceve i dati dell'utente tramite una firma digitale. Durante lo sviluppo puoi simulare il payload:

### Come Funziona

1. L'app mobile passa due parametri query all'addon:
   - `?payload=...` — Base64 URL-safe del JSON codificato con i dati utente
   - `?signature=...` — Firma digitale RSA del payload

2. L'addon verifica la firma tramite:
   ```
   POST https://svc.mensa.it/api/cs/verify-signature/oakk7cnnzpi5wlo
   ```
   Con il payload e la firma come multipart form data.

3. Se la firma è valida, la risposta è `OK` e l'addon estrae i dati dell'utente dal payload:
   ```javascript
   const user = JSON.parse(atob(payload))
   ```

### Simulare il Payload Localmente

Per testare con dati fake durante lo sviluppo:

1. Crea un JSON con i dati utente:
   ```json
   {
     "id": "user123",
     "name": "Mario Rossi",
     "email": "mario@example.com"
   }
   ```

2. Codifica in Base64 (URL-safe):
   ```javascript
   const payload = btoa(JSON.stringify({...}))
     .replace(/\+/g, '-')
     .replace(/\//g, '_')
     .replace(/=/g, '');
   ```

3. Accedi all'addon con il payload (senza signature valida, la verifica fallirà):
   ```
   http://localhost:5173/mensa_app_addon/?payload=eyJpZCI6InVzZXIxMjMifQ
   ```

### Recuperare la Chiave Pubblica

Se implementi la verifica della firma localmente (consigliato per prestazioni):

```bash
GET https://svc.mensa.it/api/cs/keys/oakk7cnnzpi5wlo
```

Questo endpoint restituisce la chiave pubblica RSA. Puoi usarla con `node-forge` (già nel progetto) per verificare la firma localmente senza contattare il server ogni volta.

Esempio base in `src/App.jsx`:
```javascript
// Commentato: verifica sul server
fetch("https://svc.mensa.it/api/cs/verify-signature/oakk7cnnzpi5wlo", {
    method: 'POST',
    body: formData
})

// Alternativa: verifica locale con node-forge
// const publicKeyPem = await fetch(url).then(r => r.text());
// const publicKey = forge.pki.publicKeyFromPem(publicKeyPem);
// const verified = publicKey.verify(signature, payload);
```

## Pulsante Indietro Obbligatorio

Ogni addon deve avere un pulsante di chiusura sulla prima schermata che reindirizza a:

```
https://svc.mensa.it/goback
```

L'app mobile intercetta questo URL e chiude l'addon preservando l'esperienza utente.

In `src/App.jsx`:
```javascript
const handleBackButtonClick = () => {
    window.open('https://svc.mensa.it/goback')
}
```

Il pulsante è visualizzato nell'AppBar:
```jsx
<IconButton
    edge="start"
    color="inherit"
    aria-label="back"
    onClick={handleBackButtonClick}
>
    <ArrowBackIcon />
</IconButton>
```

## Cambiare l'Addon ID

Se vuoi creare un nuovo addon partendo da questo template, devi aggiornare l'ID in:

### 1. File Metadata (`public/mensadata.json`)

```json
{
  "id": "YOUR_NEW_ADDON_ID",  // Cambia questo
  "name": "Il Tuo Addon",
  "description": "Descrizione del tuo addon",
  "icon": "https://...",
  "version": "1.0.0",
  "permissions": []
}
```

### 2. Endpoint di Verifica (`src/App.jsx`)

Aggiorna l'URL di verifica della firma:

```javascript
// Cambia oakk7cnnzpi5wlo con il tuo addon ID
fetch("https://svc.mensa.it/api/cs/verify-signature/YOUR_NEW_ADDON_ID", {
    method: 'POST',
    body: formData
})
```

### 3. Endpoint della Chiave Pubblica (opzionale)

Se implementi la verifica locale:

```javascript
// GET https://svc.mensa.it/api/cs/keys/YOUR_NEW_ADDON_ID
```

**Nota**: L'addon ID deve essere univoco e dovrai registrarlo nel registry Mensa Italia.

## Build per Produzione

### Configurazione Vite

La configurazione in `vite.config.js` usa `base: './'`:

```javascript
export default defineConfig({
  base: './',
  plugins: [react()],
})
```

Questo rende i percorsi relativi, permettendo al build di funzionare su qualsiasi percorso di hosting (es. `/mensa_app_addon/` o un sottodominio).

### Processo di Build

1. **Compila il progetto**:
   ```bash
   npm run build
   ```

2. **Verifica il build**:
   ```bash
   npm run preview
   ```
   Apri http://localhost:4173/mensa_app_addon/

3. **Deploy**:
   - Il contenuto della cartella `dist/` va hostato su un web server
   - `mensadata.json` deve essere accessibile al root dell'addon
   - Tutti i file statici sono minificati e ottimizzati

### GitHub Pages (Configurazione Attuale)

Il progetto è configurato per il deploy automatico su GitHub Pages via GitHub Actions (`.github/workflows/main.yaml`):

1. Un push al branch `main` innesca il workflow
2. Installa dipendenze (`npm install`)
3. Compila il progetto (`npm run build`)
4. Pubblica la cartella `dist/` su GitHub Pages

L'addon sarà accessibile a: `https://<username>.github.io/mensa_app_addon/`

## Struttura del Progetto

```
mensa_app_addon/
├── src/
│   ├── main.jsx           # Entrypoint, setup router
│   ├── App.jsx            # Componente principale
│   ├── App.css            # Stili CSS
│   ├── index.css          # Stili globali
│── public/
│   ├── mensadata.json     # Metadata addon
│   └── vite.svg
├── vite.config.js         # Configurazione Vite
├── .eslintrc.cjs          # Configurazione ESLint
├── index.html             # HTML entry point
├── package.json           # Dipendenze npm
└── .github/
    └── workflows/
        └── main.yaml      # GitHub Actions CI/CD
```

## Flusso di Sviluppo Tipico

### 1. Clona e Installa

```bash
git clone https://github.com/Mensa-Italia/mensa_app_addon.git
cd mensa_app_addon
npm install
```

### 2. Avvia lo Sviluppo

```bash
npm run dev
```

Accedi a http://localhost:5173/mensa_app_addon/

### 3. Modifica il Codice

- Modifica `src/App.jsx` per cambiare la UI
- Modifica `public/mensadata.json` per aggiornare i metadata
- Hot reload applicherà le modifiche automaticamente

### 4. Verifica la Qualità

```bash
npm run lint
```

Risolvi eventuali warning/errori.

### 5. Compila per la Produzione

```bash
npm run build
```

### 6. Testa il Build

```bash
npm run preview
```

Accedi a http://localhost:4173/mensa_app_addon/ per verificare.

### 7. Commit e Push

```bash
git add .
git commit -m "feat: descrizione del cambiamento"
git push origin main
```

GitHub Actions compilato e deploierà automaticamente il build.

## Configurazioni Importanti

### Material-UI Tema

In `src/App.jsx` è definito un tema personalizzato:

```javascript
const theme = createTheme({
    palette: {
        primary: {
            main: '#ffffff',
        },
        secondary: {
            main: orange[500],
        },
    },
})
```

Modifica colori e proprietà come necessario.

### Font

Il progetto usa **Roboto** (font standard di Material-UI) importato da `@fontsource/roboto`.

Se vuoi un font diverso:
1. Installa da @fontsource: `npm install @fontsource/noto-sans`
2. Importa in `src/main.jsx`: `import '@fontsource/noto-sans'`
3. Usa nel tema o CSS

### ESLint Policy

Zero warnings: il progetto fallisce se ci sono warning. Configura ESLint in `.eslintrc.cjs`:

```javascript
rules: {
    'react/jsx-no-target-blank': 'off',
    'react-refresh/only-export-components': [
      'warn',
      { allowConstantExport: true },
    ],
}
```

## Troubleshooting

### Errore: "Cannot GET /"

**Problema**: Accedi a `http://localhost:5173/` invece di `http://localhost:5173/mensa_app_addon/`

**Soluzione**: Usa l'URL completo con il basename: `http://localhost:5173/mensa_app_addon/`

### Errore: "Module not found"

```bash
npm install
```

Se il problema persiste, pulisci e reinstalla:

```bash
rm -rf node_modules package-lock.json
npm install
```

### ESLint warnings

```bash
npm run lint
```

Leggi gli errori e correggili. La policy zero-warnings non permette warning.

### Hot reload non funziona

1. Assicurati che il server Vite sia in esecuzione: `npm run dev`
2. Controlla che modifichi il file corretto (`src/App.jsx`, non `dist/App.jsx`)
3. Ricarica manualmente il browser

### Signature verification fallisce

1. Verifica che l'addon ID sia corretto in `src/App.jsx`
2. Controlla che il payload e la signature siano validi (Base64 URL-safe)
3. Usa l'endpoint di verifica: `https://svc.mensa.it/api/cs/verify-signature/<addon_id>`

## Risorse

- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vitejs.dev/)
- [Material-UI Documentation](https://mui.com/)
- [React Router Documentation](https://reactrouter.com/)
- [Mensa App Addon Guidelines](https://github.com/Mensa-Italia/mensa_app_addon#readme)

## Prossimi Passi

1. Esamina `src/App.jsx` per capire la struttura base
2. Personalizza `public/mensadata.json` con i dati del tuo addon
3. Sviluppa la UI usando componenti Material-UI
4. Implementa la verifica della firma digitale
5. Testa localmente con `npm run dev`
6. Compila e deploya con `npm run build`
