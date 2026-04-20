# Troubleshooting & FAQ

Raccolta dei problemi più frequenti incontrati durante lo sviluppo, la firma, il deploy e l'esecuzione di un addon Mensa Italia in webview. Le risposte sono specifiche per la reference implementation di `mensa_app_addon` (React + Vite + MUI) ma i principi si applicano a qualsiasi stack.

---

## Sviluppo locale

### `npm run dev` parte ma `http://localhost:5173/` mostra 404

Causa: in `src/main.jsx` il router è configurato con `basename: "/mensa_app_addon"`. Durante lo sviluppo la root path deve quindi includere quel prefisso.

Soluzione:

- Apri `http://localhost:5173/mensa_app_addon/`
- Oppure, solo in dev, rimuovi temporaneamente il `basename`:
  ```js
  const router = createBrowserRouter([{ path: "/", element: <App /> }]);
  ```
  Ricorda di ripristinarlo prima del deploy.

### Il workflow richiede Node 16 ma in locale ho Node 20+

Il workflow `.github/workflows/main.yaml` usa `actions/setup-node@v2` con `node-version: '16'`. In locale qualsiasi Node >= 16 (16, 18, 20, 22) funziona con React 18 e Vite 5. Se vuoi allineamento totale con la CI, installa Node 16 tramite `nvm`:

```bash
nvm install 16
nvm use 16
npm install
```

### ESLint fallisce con `--max-warnings 0`

Lo script `npm run lint` ha la policy `max-warnings 0`: ogni warning blocca la pipeline.

```bash
npm run lint
```

Risolvi i warning uno per uno. I più comuni: hook dependencies (`react-hooks/exhaustive-deps`), variabili non usate, prop non validate. In ultima istanza disabilita la regola con commento, **ma giustifica sempre** la scelta.

### Hot reload non aggiorna la UI

React 18 con `StrictMode` monta due volte i componenti in dev per evidenziare side effect. Se vedi effect che girano due volte o stato che si resetta inatteso, è **intenzionale** in dev.

- Verifica le dipendenze dei `useEffect`
- Verifica che non ci siano side-effect dentro il render
- Non disattivare `StrictMode` per aggirare il problema: in produzione cambia comportamento

### `useState(() => { checkUser() }, [])` si comporta come `useEffect`?

No. Nel reference (`src/App.jsx` riga 67) c'è:

```js
useState(() => {
    checkUser()
}, [])
```

Questo è un bug didattico: `useState` accetta una funzione come valore iniziale (lazy init) ma **non è un hook di mount**. La funzione viene chiamata una sola volta al primo render, ma il secondo argomento `[]` viene ignorato. Il risultato nel reference è comunque corretto perché `checkUser()` parte una volta sola, ma il codice corretto è:

```js
useEffect(() => {
    checkUser()
}, [])
```

Se riusi il reference come base, correggi questo punto.

---

## Payload e firma

### La firma torna sempre `KO` o la response non è `OK`

Verifica in ordine:

1. Il campo `id` in `public/mensadata.json` corrisponde esattamente a quello registrato dal team Mensa (nel reference: `oakk7cnnzpi5wlo`)
2. Gli URL di firma in `src/App.jsx` contengono lo stesso id:
   - `https://svc.mensa.it/api/cs/verify-signature/<id>`
   - `https://svc.mensa.it/api/cs/keys/<id>`
3. `payload` e `signature` non sono modificati prima dell'invio (nessun `trim()`, `decodeURIComponent`, ecc.)
4. Il content-type della POST è `multipart/form-data` (gestito automaticamente da `FormData`)

### Payload decodificato mostra caratteri strani o `JSON.parse` fallisce

Il payload è codificato in **base64 urlsafe** (caratteri `-` e `_` invece di `+` e `/`, senza padding `=`). `atob()` accetta solo base64 standard.

Helper:

```js
function fromBase64Url(input) {
  let s = input.replace(/-/g, '+').replace(/_/g, '/');
  while (s.length % 4) s += '=';
  return atob(s);
}

const user = JSON.parse(fromBase64Url(payload));
```

### CORS bloccato su `https://svc.mensa.it/api/cs/...`

Il backend Mensa è configurato per accettare richieste da qualsiasi origin. Se vedi errori CORS:

- Verifica di non chiamare via HTTP (forza HTTPS)
- Verifica che il metodo sia corretto (`POST` per verify-signature, `GET` per keys)
- In dev il browser può bloccare mixed-content se la tua app è servita in HTTP: usa `npm run dev` che già usa HTTPS su richiesta o esponi via `ngrok`

Se persiste, apri issue sul repo segnalando origin e endpoint.

### In locale non ricevo payload dal backend

In locale il backend Mensa non inietta il payload: devi simularlo manualmente passando i parametri in querystring:

```
http://localhost:5173/mensa_app_addon/?payload=<base64url>&signature=<base64url>
```

Per ottenere una coppia valida chiedi al team Mensa un payload di test, oppure genera il tuo per debug locale disabilitando `checkUser()` e passando dati fittizi.

---

## Back button

### Il back button non chiude la webview in produzione

Il redirect deve essere **esattamente** a `https://svc.mensa.it/goback` (HTTPS, host esatto, path `/goback` senza query, senza slash finale):

```jsx
const handleBackButtonClick = () => {
  window.open('https://svc.mensa.it/goback')
}
```

Errori comuni:

- `http://` invece di `https://`
- path diverso (`/back`, `/close`, `/goback/`)
- querystring aggiuntiva
- apertura in nuova tab con `target` (va evitato)

### `window.open` apre una nuova tab nel browser desktop

È il comportamento corretto: nel browser desktop si apre una nuova finestra, ma l'addon non gira mai in desktop in produzione. In webview mobile, l'app Mensa Italia intercetta la navigazione al URL `https://svc.mensa.it/goback` **prima** che venga caricato e chiude la webview.

Per sviluppo puoi usare `window.location.href = url` invece di `window.open(url)` per simulare il comportamento mobile.

### Il back di iOS Safari torna alla pagina precedente invece di chiudere

In browser standalone (Safari, Chrome desktop) non c'è modo di "chiudere" la pagina. Il back nativo torna alla history. In webview mobile il back navigation hijack è gestito dall'app host.

---

## `mensadata.json`

### Il file è raggiungibile ma il backend non lo legge

Verifica:

- Content-Type: deve essere `application/json` (o al limite `text/plain`; mai `text/html`)
- HTTPS obbligatorio in produzione
- Path: alla **radice** dell'URL dell'addon (`https://example.com/addon/mensadata.json`, NON in sottocartella)
- File pubblicamente accessibile (no autenticazione, no IP whitelist)

Test veloce:

```bash
curl -I https://mensa-italia.github.io/mensa_app_addon/mensadata.json
```

### L'icona non carica nell'app

Il campo `icon` deve essere un URL HTTPS assoluto, raggiungibile pubblicamente, con Content-Type immagine (`image/png`, `image/jpeg`). GitHub Pages serve correttamente i PNG posizionati in `public/`.

### `permissions` vuoto o malformato

`permissions` è un array obbligatorio. Se non servono permessi usa `[]`, non `null`, non ometterlo:

```json
{ "permissions": [] }
```

### Cambiare l'id in `mensadata.json` dopo submission

L'id è assegnato dal team Mensa al momento dell'approvazione. Una volta assegnato non va cambiato: cambiarlo rompe la verifica firma (chiavi e url di firma sono legati all'id).

---

## Build e deploy

### GitHub Pages mostra 404 dopo il primo deploy

Controlla:

1. Settings → Pages del repo: **Source** = branch `gh-pages`, folder `/ (root)`
2. Il workflow è girato almeno una volta senza errori (tab Actions)
3. Attendi 1–2 minuti dopo il primo deploy per la propagazione DNS/CDN
4. URL corretto: `https://<owner>.github.io/<repo>/` — per il repo originale è `https://mensa-italia.github.io/mensa_app_addon/`

### Asset caricati con path assoluto sbagliato

In `vite.config.js` è configurato `base: './'` per path relativi. Se cambi deploy in una sottocartella diversa da `/mensa_app_addon/`, aggiorna **sia** `base` in `vite.config.js` **sia** `basename` in `src/main.jsx`.

### Il workflow fallisce su `npm install`

Cause comuni:

- `package-lock.json` obsoleto o non committato: rigenera con `npm install` in locale e committa
- Node 16 non supporta più alcune dipendenze moderne: se aggiorni pacchetti, verifica compatibilità o bumpa la versione Node nel workflow

### Come effettuare un rollback

Il branch `gh-pages` viene riscritto ad ogni deploy. Per tornare a una versione precedente:

```bash
# Opzione 1: revert del commit sorgente
git revert <commit_sha>
git push origin main   # il workflow si riesegue

# Opzione 2: force-push manuale su gh-pages (sconsigliato)
git checkout gh-pages
git reset --hard <previous_sha>
git push --force origin gh-pages
```

---

## Runtime in webview mobile

### `window.open('url', '_blank')` non funziona

In alcune webview iOS/Android il `target='_blank'` è silenziosamente ignorato. Se devi aprire link esterni dall'addon:

- Preferisci `window.location.href = url` per restare in webview
- Se serve browser esterno, l'app host può intercettare certi URL scheme (es. `tel:`, `mailto:`, `https://` esterni)

### Il font Roboto non viene caricato

`@fontsource/roboto` deve essere importato almeno una volta nell'entry bundle:

```js
import '@fontsource/roboto'
```

Nel reference è importato sia in `main.jsx` che in `App.jsx`. Una sola importazione è sufficiente.

### Touch scroll bloccato su iOS

Aggiungi al CSS dei contenitori scrollabili:

```css
.scrollable {
  overflow: auto;
  -webkit-overflow-scrolling: touch;
}
```

Con MUI, usa `sx={{ overflow: 'auto', WebkitOverflowScrolling: 'touch' }}`.

### Safe area (notch, home indicator) ignorata

Aggiungi in `index.html`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
```

E in CSS usa `env(safe-area-inset-*)` per padding.

---

## Submission

### Quanto tempo dura la review?

Non esiste SLA dichiarato. Per velocizzare: contatta il team Mensa **prima** di sviluppare, presentando l'idea (vedi [Submission and Approval](Submission-and-Approval)).

### Come aggiorno l'addon dopo l'approvazione?

- Bump di `version` in `public/mensadata.json`
- Push su `main`: il workflow esegue il redeploy automatico su `gh-pages`
- Se i **permessi** cambiano o c'è un cambio sostanziale: apri una nuova issue sul repo `mensa_app_addon` per segnalare l'update al team

### Posso usare un dominio custom?

Sì. GitHub Pages supporta `CNAME` in `public/`. Qualsiasi host (Vercel, Netlify, Cloudflare Pages, server proprio) va bene purché rispetti i requisiti (HTTPS, `mensadata.json` alla root, back button).

### Posso avere un backend per l'addon?

Sì, ma:

- Hosting a carico del developer fino a quando il **Mensa Server** non sarà disponibile (vedi [Mensa Server Hosting](Mensa-Server-Hosting))
- Nessun tracking, nessuna analytics
- HTTPS obbligatorio
- L'URL del backend va dichiarato in submission

---

## Errori runtime tipici

| Sintomo | Causa probabile | Azione |
|---|---|---|
| `TypeError: Cannot read property 'get' of null` in `useSearchParams` | Router non montato (basename mismatch) | Verifica che l'URL includa `/mensa_app_addon/` |
| `SyntaxError: Unexpected token in JSON at position 0` dopo `JSON.parse(atob(payload))` | Payload base64url non decodificato | Usa helper `fromBase64Url` |
| `FormData is not defined` | Ambiente non-browser (SSR) | Vite non fa SSR di default; verifica di non aver abilitato prerender |
| `CORS error` su POST a `/api/cs/verify-signature/` | URL errato o id sbagliato | Controlla id in `mensadata.json` e endpoint |
| UI bianca, nessun errore console | Router path non matchato | Verifica basename e path della route |

---

## Come chiedere aiuto

1. Controlla questa pagina e le altre sezioni della wiki
2. Apri una [issue](https://github.com/Mensa-Italia/mensa_app_addon/issues) con titolo descrittivo, passi per riprodurre, log della console, versione di Node/npm e piattaforma (iOS/Android/desktop)
3. Per problemi di firma: **non** incollare mai payload reali contenenti dati utente in una issue pubblica; usa payload redatti
