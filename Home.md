# Mensa App Addon — Wiki

Benvenuto nella documentazione tecnica di **mensa_app_addon**. Questo repository è sia un'implementazione di riferimento per un addon "Hello World" sia la guida ufficiale per sviluppatori terze parti che intendono costruire addon per l'ecosistema della Mensa Italia app.

Un **addon per Mensa Italia** è un'applicazione web autonoma eseguita all'interno di una webview dell'app mobile. Essa riceve un payload firmato crittograficamente contenente i dati dell'utente e può interagire con servizi backend tramite l'infrastruttura Mensa.

Questa wiki è il punto di ingresso per sviluppatori, integratori e maintainer che lavorano su addon Mensa.

---

## Indice

### Per iniziare

- **[Getting-Started](Getting-Started)** — Prerequisiti, clone, installazione dipendenze, primo avvio locale con `npm run dev`, build per produzione.
- **[Architecture-Overview](Architecture-Overview)** — Architettura webview, firma crittografica, payload e verifiche di autenticazione, integrazione con il ciclo vita dell'addon.

### Linee guida e implementazione

- **[Addon-Guidelines](Addon-Guidelines)** — Regole di implementazione (funzionalità, responsività, chiusura, no-tracking, no-ads), UI best practices, gestione permessi.
- **[Metadata-File](Metadata-File)** — Struttura `mensadata.json`, campi obbligatori (id, name, description, icon, version, permissions), validazione.
- **[Signature-Verification](Signature-Verification)** — Verifica della firma della payload, algoritmo RSA, endpoint pubblico API, best practice per il caching delle chiavi pubbliche.

### Distribuzione e approvazione

- **[Deployment](Deployment)** — Hosting statico (GitHub Pages, CDN), GitHub Actions CI/CD, CORS, configurazione ambiente produzione.
- **[Submission-and-Approval](Submission-and-Approval)** — Processo di submission via GitHub issue, review criteria, flusso di approvazione, resubmission dopo feedback.

### Infrastruttura backend

- **[Mensa-Server-Hosting](Mensa-Server-Hosting)** — Hosting backend opzionale su infrastruttura Mensa (Docker, SQLite), deployment con GitHub Container Registry, limitazioni risorse.

### Troubleshooting

- **[Troubleshooting](Troubleshooting)** — Errori comuni di firma, CORS, deployment, problemi runtime, debugging in webview, contatti supporto.

---

## Stack tecnologico

| Componente | Versione |
|---|---|
| Framework | React 18.3.1 |
| Build tool | Vite 5.3.4 |
| UI library | Material-UI 5.16.5 |
| Routing | React Router 6.25.1 |
| Crittografia | node-forge 1.3.1 |
| Font | @fontsource/roboto 5.0.13 |
| Styling | @emotion/react 11.13.0 · @emotion/styled 11.13.0 |
| Node | >=16 |

---

## Identificativi del sample addon

| Attributo | Valore |
|---|---|
| Addon ID | `oakk7cnnzpi5wlo` |
| Nome | Hello World |
| Tipo | Demo / Reference |
| URL live | `https://mensa-italia.github.io/mensa_app_addon/` |
| Metadata | `https://mensa-italia.github.io/mensa_app_addon/mensadata.json` |

---

## Cos'è un addon Mensa?

### Definizione

Un addon per Mensa Italia è:

1. **Un'applicazione web autonoma** — HTML5 + CSS + JavaScript (React in questo caso, ma non obbligatorio), responsiva e mobile-first.
2. **Firmata crittograficamente** — La Mensa Italia app invia un payload JSON in base64 contenente l'identità dell'utente, accompagnato da una firma RSA che il tuo addon verifica.
3. **Eseguita in una webview** — Embedding nativo nella app mobile, senza accesso diretto a file system o sensori del dispositivo.
4. **Conforme alle linee guida** — Funzionale, open source, senza monitoraggio, senza annunci, con un bottone di chiusura sulla home page.

### Ciclo vita

```
Utente apre addon
    ↓
App invia payload + signature (URL parameters)
    ↓
Addon verifica la firma con /api/cs/verify-signature/{addon_id}
    ↓
Addon riceve i dati dell'utente (name, email, etc.)
    ↓
Utente interagisce con l'addon
    ↓
Utente clicca "Chiudi" o il back button
    ↓
Navigazione a https://svc.mensa.it/goback
    ↓
App chiude la webview
```

### Chiusura dell'addon

La Mensa Italia app riconosce la chiusura tramite il reindirizzamento a `https://svc.mensa.it/goback`. Questo URL **deve** essere raggiungibile dalla pagina iniziale (home page) dell'addon tramite un pulsante o un link back.

---

## Struttura del repository

```
mensa_app_addon/
├── README.md                          # Linee guida in inglese
├── README_IT.md                       # Linee guida in italiano
├── package.json                       # Dipendenze Node (React, Vite, MUI)
├── vite.config.js                     # Configurazione Vite
├── index.html                         # Entry point HTML
├── src/
│   ├── main.jsx                       # Entry point React + Router
│   ├── App.jsx                        # Componente principale
│   ├── App.css                        # Stili globali
│   └── index.css                      # Reset CSS
├── public/
│   └── mensadata.json                 # Metadata addon
├── .github/
│   └── workflows/
│       └── main.yaml                  # CI/CD deployment GitHub Pages
└── dist/                              # Build output (generato)
```

---

## Workflow di sviluppo tipico

### 1. Setup locale

```bash
git clone https://github.com/Mensa-Italia/mensa_app_addon.git
cd mensa_app_addon
npm install
npm run dev
```

Accedi a `http://localhost:5173` (Vite dev server).

### 2. Firma e payload

Quando sviluppi localmente, puoi:

- Disabilitare temporaneamente la verifica della firma
- Aggiungere una route di test `/test-payload` con un payload mockato
- Implementare la logica di verifica e testarla con payload reali tramite script Node

Guarda `src/App.jsx` per un esempio di verifica basato su `fetch` all'endpoint pubblico.

### 3. Build

```bash
npm run build
```

Output in `./dist` → pronto per GitHub Pages o un server statico.

### 4. Deployment

Il repository include un workflow GitHub Actions (`.github/workflows/main.yaml`) che:

1. Effettua il checkout del codice
2. Installa Node 16+
3. Esegue `npm run build`
4. Pubblica il contenuto di `dist/` su GitHub Pages

Ogni push a `main` triggerizza il deployment automatico.

### 5. Verifica live

Una volta deployato, accedi a:

- **Homepage**: `https://mensa-italia.github.io/mensa_app_addon/`
- **Metadata**: `https://mensa-italia.github.io/mensa_app_addon/mensadata.json`

---

## Link utili

### Repository e documentazione

- **Questo repository**: [github.com/Mensa-Italia/mensa_app_addon](https://github.com/Mensa-Italia/mensa_app_addon)
- **Mensa Italia App (mobile)**: [github.com/Mensa-Italia/mensa_italia_app](https://github.com/Mensa-Italia/mensa_italia_app)
- **Backend Mensa (PocketBase + API)**: [github.com/Mensa-Italia/mensa_online](https://github.com/Mensa-Italia/mensa_online)

### API e servizi

- **Firma verification API**: `https://svc.mensa.it/api/cs/verify-signature/{addon_id}`
- **Public key API**: `https://svc.mensa.it/api/cs/keys/{addon_id}`
- **Goback URL**: `https://svc.mensa.it/goback`

### Documentazione tecnica esterna

- [React 18 Docs](https://react.dev/)
- [Vite User Guide](https://vitejs.dev/guide/)
- [Material-UI Components](https://mui.com/material-ui/getting-started/)
- [React Router v6](https://reactrouter.com/en/main)
- [node-forge Docs](https://github.com/digitalbazaar/forge)

---

## Contatti e supporto

Per domande, suggerimenti o segnalazioni di bug:

1. **Crea un'issue** su [github.com/Mensa-Italia/mensa_app_addon/issues](https://github.com/Mensa-Italia/mensa_app_addon/issues)
2. **Contatta il team Mensa** prima di iniziare lo sviluppo se sei incerto sui requisiti
3. **Consulta la wiki** del [backend Mensa](https://github.com/Mensa-Italia/mensa_online/wiki) per dettagli sull'infrastruttura server

---

## Note importanti

- **Tutti gli addon devono essere open source** — Scegli una licenza pubblica (MIT, Apache 2.0, GPL, etc.)
- **No tracking, no ads** — Violando questa regola l'addon non verrà approvato
- **Responsività obbligatoria** — L'addon deve funzionare su schermi da 320px a 1920px
- **HTTPS obbligatorio** — L'hosting deve usare HTTPS; i contenuti misti non sono tollerati
- **Firma a base crittografica** — La verifica della firma è critica per la sicurezza; non saltarla o implementarla superficialmente

---

## Prossimi step

- Leggi **[Getting-Started](Getting-Started)** per configurare l'ambiente
- Esamina il codice di **App.jsx** per capire come funziona la verifica della firma
- Segui le **[Addon-Guidelines](Addon-Guidelines)** per scrivere addon conformi
- Consulta **[Deployment](Deployment)** quando sei pronto a publicare

Buon sviluppo!
