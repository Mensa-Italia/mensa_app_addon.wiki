# Deployment

## Panoramica

**mensa_app_addon** è una webapp React + Vite che può essere deployata in vari ambienti. Il repository include un workflow GitHub Actions automatico per il deploy su GitHub Pages, ma gli addon di terze parti sono liberi di hostare l'applicazione dove preferiscono, a condizione che siano soddisfatti i requisiti.

## Build

Il processo di build è gestito da **Vite** e genera una cartella `dist/` pronta per il deployment.

### Comando di build

```bash
npm run build
```

Questo comando:
- Compila il codice TypeScript/JSX
- Minimizza e ottimizza i bundle
- Genera la cartella `dist/` con tutti i file pronti per il deployment

### Configurazione Vite

Nel file `vite.config.js`:

```javascript
export default defineConfig({
  base:'./',
  plugins: [react()],
})
```

Il parametro `base: './'` consente il deploy in una sottocartella (es. `https://mensa-italia.github.io/mensa_app_addon/`), poiché i percorsi degli asset sono relativi.

### Allineamento del basename del router

Nel file `src/main.jsx`, il router React è configurato con:

```javascript
const router = createBrowserRouter([
    {
        path: "/",
        element: <App />,
    },
], {
        basename: "/mensa_app_addon",
    });
```

Il `basename` deve essere **allineato al percorso di deploy** dell'applicazione:
- Se deployate su `https://mensa-italia.github.io/mensa_app_addon/`, mantenere `basename: "/mensa_app_addon"`
- Se deployate sulla root di un dominio (es. `https://addon.example.com/`), cambiare `basename: "/"`
- Se deployate in un'altra sottocartella, adattare il basename di conseguenza

**Importante**: mancata corrispondenza tra `base` di Vite e `basename` del router causerà errori di navigazione e 404 su ricerca/refresh.

## GitHub Pages (Workflow incluso)

Il repository include un workflow GitHub Actions automatico che effettua il build e il deploy su GitHub Pages.

### Configurazione del workflow

Il file `.github/workflows/main.yaml` contiene:

```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v2

      - name: Set up Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'

      - name: Install dependencies
        run: npm install

      - name: Build project
        run: npm run build

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

### Flusso di deployment

1. **Trigger**: Un push al branch `main` attiva il workflow
2. **Checkout**: Il codice viene estratto dal repository
3. **Setup Node**: Viene installato Node.js v16
4. **Installazione dipendenze**: `npm install`
5. **Build**: `npm run build` genera la cartella `dist/`
6. **Deploy**: L'azione `peaceiris/actions-gh-pages` carica i contenuti di `dist/` nel branch `gh-pages`

### Branch gh-pages

Il branch `gh-pages` viene creato e aggiornato automaticamente dal workflow. Non è necessario crearlo manualmente.

### Abilitazione su GitHub Pages

Per abilitare GitHub Pages nel tuo fork:

1. Vai a **Settings** del repository
2. Seleziona **Pages** nel menu laterale
3. In **Source**, scegli il branch `gh-pages` e seleziona `/root`
4. Salva e attendi alcuni minuti

L'URL finale sarà: `https://<username>.github.io/mensa_app_addon/`

Oppure, se il repository è nell'organizzazione mensa-italia:
`https://mensa-italia.github.io/mensa_app_addon/`

## Hosting alternativo

Se preferisci non usare GitHub Pages, puoi hostare mensa_app_addon in molti ambienti alternativi.

### Piattaforme supportate

| Piattaforma | Note |
|---|---|
| **Vercel** | Automatico da GitHub, supporta ambiente Node.js |
| **Netlify** | Semplice drag-drop o integrazioni GitHub |
| **Cloudflare Pages** | Deploy gratuito, performance globale |
| **AWS S3 + CloudFront** | Per chi vuole controllo totale infrastruttura |
| **Server proprio (Nginx/Caddy)** | Massima flessibilità, richiede configurazione CORS |

### Requisiti comuni per tutti gli host

#### Content-Type per `mensadata.json`

Il file `mensadata.json` deve essere servito con `Content-Type: application/json`:

```nginx
# Nginx example
location ~* \.json$ {
    add_header Content-Type application/json;
}
```

```
# Vercel / Netlify: di solito gestito automaticamente
```

#### HTTPS obbligatorio

La webview in produzione blocca il caricamento di risorse HTTP non-HTTPS. Assicurati che:
- Il dominio usa HTTPS
- Tutti gli asset sono serviti su HTTPS
- Non ci sono warning di contenuto misto nella console

#### CORS per autenticazione

Se il server effettua chiamate autenticate a `svc.mensa.it`, configura CORS in modo aperto:

```nginx
# Nginx example
add_header 'Access-Control-Allow-Origin' '*';
add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
add_header 'Access-Control-Allow-Headers' 'Content-Type, Authorization';
```

### Esempio: Deploy su Vercel

```bash
# Installa Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

Vercel rileva automaticamente Vite e configura il build.

### Esempio: Deploy su Netlify

```bash
# Installa Netlify CLI
npm install -g netlify-cli

# Login e deploy
netlify deploy --prod --dir=dist
```

## Mensa Server (futuro)

Per informazioni su come hostare il backend Mensa Server, consulta la pagina dedicata:

**→ [Mensa-Server-Hosting](/wiki/Mensa-Server-Hosting)**

## Checklist pre-produzione

Prima di deployare in produzione, verifica quanto segue:

- [ ] **`mensadata.json` raggiungibile e valido**
  - Accedi a `https://your-domain/mensadata.json`
  - Valida il JSON con uno strumento online o parser

- [ ] **Build locale testata**
  ```bash
  npm run build
  npm run preview
  ```
  - Visita `http://localhost:4173` (o l'URL mostrato da Vite)
  - Verifica navigazione, caricamento risorse, responsive design

- [ ] **Back button funzionante**
  - Implementa redirect verso `https://svc.mensa.it/goback` quando l'utente preme il pulsante indietro
  - Testa su dispositivo reale per verificare il comportamento

- [ ] **Verifica firma funzionante**
  - Usa l'addon id reale (non id temporaneo di sviluppo)
  - Testa il flusso di firma con dati reali

- [ ] **Icona raggiungibile da HTTPS**
  - L'icona dichiarata in `mensadata.json` deve essere caricabile via HTTPS
  - Testa l'URL direttamente in browser

- [ ] **Nessun tracking o analytics**
  - Verifica che non ci siano script di tracking (Google Analytics, Mixpanel, ecc.)
  - Controlla la console del browser per librerie sospette

- [ ] **Nessuna dipendenza a servizi a pagamento**
  - Tutte le dipendenze devono essere gratuite o autogestite
  - No ads, no paid APIs necessari per il funzionamento base

## Aggiornamenti

Quando modifichi il codice e vuoi rilasciare un aggiornamento:

### Aggiornamento della versione

Ogni volta che fai deploy, aggiorna il numero di versione in `mensadata.json`:

```json
{
  "version": "1.0.1",
  "name": "Addon Name",
  ...
}
```

Incrementa il numero seguendo [Semantic Versioning](https://semver.org/):
- `PATCH` (1.0.1): bug fix, piccoli miglioramenti
- `MINOR` (1.1.0): nuove feature backwards-compatible
- `MAJOR` (2.0.0): breaking changes

### Processo di deploy

1. Effettua le modifiche al codice
2. Aggiorna `mensadata.json` con la nuova versione
3. Fai commit e push a `main`:
   ```bash
   git add .
   git commit -m "Bump version to 1.0.1"
   git push origin main
   ```
4. Il workflow GitHub Actions (o la tua pipeline) triggera automaticamente

### Review mensa-italia

- **Cambiamenti minori di codice**: non richiedono review prima del deploy
- **Cambiamenti di permessi**: potrebbero richiedere revisione/approvazione da parte di mensa-italia prima del merge

Consulta la documentazione di mensa-italia per i dettagli su quando una review è richiesta.

## Rollback

Se devi tornare a una versione precedente, hai due opzioni:

### Opzione 1: Ripristino del commit

1. Identifica il commit precedente stabile:
   ```bash
   git log --oneline
   ```

2. Crea un nuovo commit che ripristina i cambiamenti:
   ```bash
   git revert <commit-hash>
   git push origin main
   ```

   Il workflow GitHub Actions si triggerebbe automaticamente con il nuovo push.

### Opzione 2: Ripristino manuale del branch gh-pages

Se usi GitHub Pages e vuoi un rollback più rapido:

1. Vai a **Settings > Pages**
2. Cambia temporaneamente il Source a un branch diverso (es. main)
3. Esegui il push del codice vecchio su main
4. Triggera un rebuild manualmente
5. Cambia Source back a `gh-pages`

Nota: Preferisci l'**Opzione 1** (revert commit) per mantenere uno storico pulito.
