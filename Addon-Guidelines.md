# Linee Guida per gli Addon - Mensa Italia

Questa pagina documenta le regole e i requisiti che ogni addon di terze parti deve seguire per essere integrato nell'ecosistema Mensa Italia. Le linee guida coprono aspetti funzionali, tecnici, di sicurezza e di design.

---

## Regole Generali

Ogni addon deve rispettare i seguenti criteri obbligatori:

### 1. Funzionalità
L'addon **deve funzionare correttamente** senza bug bloccanti che ne impediscano l'utilizzo. Piccoli difetti possono essere tollerati in fase di sviluppo, ma il core functionality deve essere stabile e affidabile.

### 2. Webapp (Esecuzione in WebView)
L'addon deve essere una **web application** (HTML, CSS, JavaScript). Verrà eseguito all'interno di una WebView dell'app mobile Mensa, quindi:
- Sviluppa con tecnologie web standard (React, Vue, Angular, vanilla JS, ecc.)
- Non è possibile accedere a API native del device direttamente
- Il viewport sarà responsivo a diverse dimensioni di schermo
- La navigazione tra pagine deve rimanere all'interno della WebView

### 3. Server (Opzionale)
Se il tuo addon richiede un backend:

- **Opzione A (Consigliata)**: Utilizzo del **Mensa Server** (attualmente non disponibile — contattaci per dettagli)
- **Opzione B**: Server proprio, ospitato su infrastruttura personale o di terzi

Se scegli il Mensa Server in futuro, dovrai seguire le regole Docker specificate nella sezione "Mensa Server".

### 4. Open Source (Obbligatorio)
L'addon **deve essere open source**. Puoi scegliere qualsiasi licenza (MIT, Apache, GPL, ecc.), ma il codice deve essere pubblico su GitHub o su un repository pubblico equivalente.

### 5. Originalità
L'addon **non deve essere una copia** di un altro addon già esistente. Deve offrire funzionalità originali e utili all'ecosistema Mensa.

### 6. No Monetizzazione
**Vietato integrare**:
- Annunci pubblicitari (Google Ads, banner ads, interstitial, ecc.)
- In-App Purchase (IAP)
- Paywall o funzionalità bloccate dietro pagamento
- Forme dirette di monetizzazione

L'addon è una **estensione gratuita** per i soci Mensa.

### 7. No Tracking
**Vietato integrare**:
- Analytics (Google Analytics, Mixpanel, ecc.)
- Pixel di tracciamento di terze parti
- Invio di dati comportamentali a servizi esterni non dichiarati
- Tracciamento dell'identità senza consenso esplicito

Il rispetto della privacy è prioritario.

### 8. Contenuti Appropriati
L'addon **non deve contenere**:
- Contenuto offensivo, discriminatorio o violento
- Linguaggio o immagini inappropriate
- Contenuto illegale in Italia
- Hate speech o bullismo

Eventuali addon con contenuti controversi verranno rifiutati.

### 9. File Metadata Obbligatorio
Ogni addon **deve includere un file `mensadata.json`** alla radice dell'URL di hosting. Questo file contiene i metadati che l'app utilizza per riconoscere e descrivere il tuo addon.

---

## File `mensadata.json`

Il file `mensadata.json` è **obbligatorio** e deve essere raggiungibile al seguente URL:
```
https://<tuo-dominio>/<path-addon>/mensadata.json
```

Se il tuo addon è ospitato su `https://example.com/myaddon`, il file deve essere accessibile da `https://example.com/myaddon/mensadata.json`.

### Struttura e Campi

```json
{
  "id": "oakk7cnnzpi5wlo",
  "name": "Hello World",
  "description": "Questo è un addon di prova, inteso solo a scopo dimostrativo",
  "icon": "https://mensa-italia.github.io/mensa_app_addon/app_icon.png",
  "version": "1.0.0",
  "permissions": []
}
```

### Descrizione dei Campi

| Campo | Tipo | Obbligatorio | Descrizione |
|-------|------|--------------|-------------|
| **id** | string | Sì | Identificatore univoco dell'addon (alfanumerico, snake_case). Deve rimanere invariato nel tempo. |
| **name** | string | Sì | Nome dell'addon visualizzato nell'app (es: "Hello World"). Mantieni il nome breve e descrittivo. |
| **description** | string | Sì | Descrizione breve (max 150 caratteri) che spiega cosa fa l'addon. |
| **icon** | string (URL) | Sì | URL dell'icona dell'addon (formato consigliato: PNG 512x512px, URL HTTPS). |
| **version** | string | Sì | Versione semantica dell'addon (es: "1.0.0", "1.2.3-beta"). |
| **permissions** | array | No | Array di permessi che l'addon richiede. Valori supportati: `[]` (nessuno per ora). |

### Esempio Live
- **URL**: https://mensa-italia.github.io/mensa_app_addon/mensadata.json
- **Hosting**: Il reference addon è ospitato su GitHub Pages

---

## Regole UI e Design

### 1. Libertà di Design
Hai **piena libertà nel design** dell'interfaccia utente. Puoi usare:
- Componenti UI custom
- Framework CSS (Tailwind, Bootstrap, Material-UI, ecc.)
- Design system personalizzato
- Qualsiasi tipografia e color scheme

**Unica richiesta**: l'interfaccia deve essere intuitiva e user-friendly.

### 2. Responsività
L'addon deve funzionare su **qualsiasi dimensione di schermo**, poiché la WebView può avere diverse dimensioni a seconda del dispositivo:
- Telefoni (320px - 480px di larghezza)
- Tablet (768px - 1024px+)
- Orientamento portrait e landscape

Utilizza tecniche responsive (media queries, flexbox, grid) per garantire usabilità su tutti i dispositivi.

### 3. Pulsante Back Obbligatorio
**La prima pagina (entry point) dell'addon DEVE includere un pulsante "Back"** che reindirizza a:
```
https://svc.mensa.it/goback
```

Quando l'utente clicca questo link:
1. La WebView del Mensa app intercetta il redirect a `svc.mensa.it/goback`
2. L'app chiude la WebView e ritorna alla sezione Addons
3. L'esperienza utente rimane fluida senza ricaricamenti visibili

#### Implementazione Consigliata (React)
```jsx
import { ArrowBackIcon } from '@mui/icons-material';
import { IconButton } from '@mui/material';

function Header() {
  const handleBackClick = () => {
    // Questo è mandatorio: il link deve portare a svc.mensa.it/goback
    window.open('https://svc.mensa.it/goback');
  };

  return (
    <header>
      <IconButton
        edge="start"
        color="inherit"
        aria-label="back"
        onClick={handleBackClick}
      >
        <ArrowBackIcon />
      </IconButton>
      <h1>Titolo Addon</h1>
    </header>
  );
}
```

#### Implementazione Consigliata (Vanilla JS)
```html
<header>
  <button id="backBtn" aria-label="Indietro">
    &larr;
  </button>
  <h1>Titolo Addon</h1>
</header>

<script>
  document.getElementById('backBtn').addEventListener('click', () => {
    window.open('https://svc.mensa.it/goback');
  });
</script>
```

---

## Come l'App Riconosce il Tuo Addon

Quando un utente accede al tuo addon, il Mensa app segue questo flusso:

### 1. Ricerca Addon nel Backend
L'app cerca l'addon nel backend utilizzando l'**ID univoco** (es: `oakk7cnnzpi5wlo`).

### 2. Recupero del `mensadata.json`
L'app fa una richiesta HTTP GET all'URL dell'addon che contiene `mensadata.json` e lo scarica per verificare i metadati.

### 3. Firma del Payload
L'app genera un **payload firmato** contenente i dati dell'utente:
- **ID utente**
- **Email**
- **Timestamp**
- **Firma HMAC-SHA256** (calcolata con una chiave segreta server-side)

Questo payload viene aggiunto ai query parameters dell'URL quando carica la WebView:
```
https://example.com/myaddon?payload=<url-safe-base64>&signature=<url-safe-base64>
```

### 4. Verifica della Firma
**Il tuo addon DEVE verificare la firma** del payload prima di fidarsi dei dati. Non assumere che il payload sia autentico solo perché proviene dalla WebView.

---

## Verificazione della Firma (Criticamente Importante)

### Come Verificare la Firma

L'app fornisce due metodi per verificare la firma:

#### Metodo 1: Verifica via API Mensa (Più Semplice, Leggermente Più Lenta)

Invia il payload e la firma all'API di verifica:

```javascript
async function verifySignature(payload, signature, addonId) {
  const formData = new FormData();
  formData.append('payload', payload);
  formData.append('signature', signature);

  const response = await fetch(
    `https://svc.mensa.it/api/cs/verify-signature/${addonId}`,
    { method: 'POST', body: formData }
  );

  const result = await response.text();
  return result === 'OK'; // true se firma valida
}
```

**Vantaggi**: Implementazione semplice, delega la verifica al server Mensa.
**Svantaggi**: Richiede una llamata di rete per ogni sessione (potenziale latenza).

#### Metodo 2: Verifica Locale (Più Veloce, Più Complesso)

Implementa tu stesso l'algoritmo HMAC-SHA256:

1. Ottieni la **chiave pubblica** dell'addon una volta:
```
GET https://svc.mensa.it/api/cs/keys/:addon_id
```

2. Verifica localmente il payload:
```javascript
import crypto from 'crypto';

function verifySignatureLocally(payload, signature, publicKey) {
  // Decodi il payload da URL-safe base64
  const decodedPayload = Buffer.from(
    payload.replace(/-/g, '+').replace(/_/g, '/'),
    'base64'
  ).toString();

  // Calcola HMAC-SHA256
  const hmac = crypto
    .createHmac('sha256', publicKey)
    .update(decodedPayload)
    .digest('base64')
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=/g, '');

  // Confronta con la firma ricevuta
  return hmac === signature;
}
```

**Vantaggi**: Zero latenza, nessuna dipendenza dall'API Mensa.
**Svantaggi**: Devi gestire le chiavi crittografiche, più complesso.

### Best Practice: Caching
**Indipendentemente dal metodo scelto, cachea il risultato della verifica** per la durata della sessione utente (es: 1 ora). Questo riduce il numero di verifiche e migliora le performance.

```javascript
const verificationCache = new Map();
const CACHE_TTL_MS = 3600000; // 1 ora

async function getCachedVerification(payload, signature, addonId) {
  const cacheKey = `${addonId}:${signature}`;
  
  if (verificationCache.has(cacheKey)) {
    const { isValid, timestamp } = verificationCache.get(cacheKey);
    if (Date.now() - timestamp < CACHE_TTL_MS) {
      return isValid;
    }
  }

  const isValid = await verifySignature(payload, signature, addonId);
  verificationCache.set(cacheKey, { isValid, timestamp: Date.now() });
  return isValid;
}
```

---

## Mensa Server (Non Ancora Disponibile)

Se in futuro Mensa mettesse a disposizione il Mensa Server per hostare addon, dovrai seguire queste regole:

### 1. Database
- Utilizza **SQLite** per la persistenza dati
- Nessun server database separato (PostgreSQL, MySQL, ecc.)
- Il database deve essere contenuto nell'immagine Docker

### 2. Utilizzo del Server
- Il server Mensa è solo per **hosting dell'addon**
- Non usarlo per scopi generici o non correlati all'addon

### 3. Efficienza delle Risorse
- Implementa soluzioni **leggere** che non richiedono molte risorse
- Evita operazioni CPU/memoria intensive
- Ottimizza le query database

### 4. Docker-Ready
- L'addon deve essere **containerizzato** con Docker
- Fornisci un `Dockerfile` che crei l'immagine

### 5. Singola Immagine Docker
- L'addon deve essere una **singola immagine Docker**
- Non saranno eseguiti più container per lo stesso addon
- Includi webserver, backend logic, e database in un'unica immagine

---

## Regole di Sicurezza

### 1. Non Esporre Segreti Lato Client
**Mai committare o esporre nel codice client**:
- API key private
- Chiavi di database
- Credenziali di servizi esterni
- Token di accesso

Tutti i segreti devono risiedere **solo sul server**.

### 2. Validazione del Payload
Sempre e comunque **verifica la firma** del payload ricevuto dalla WebView. Non fidarti dei dati utente anche se provengono dall'app ufficiale.

### 3. HTTPS Obbligatorio
Tutte le comunicazioni (WebView → Server) devono usare **HTTPS**. HTTP non criptato è proibito per addon in produzione.

### 4. No Local Storage di Dati Sensibili
Se devi salvare dati lato client (localStorage, sessionStorage):
- **Non salvare mai** password, token, o dati PII in chiaro
- Usa sessionStorage per dati temporanei (eliminati alla chiusura della WebView)
- Se salvi dati importanti, criptali

---

## Best Practice Consigliate

### 1. Accessibilità
Implementa standards di accessibilità web (WCAG):
- **Attributi ARIA**: `role`, `aria-label`, `aria-describedby`, ecc.
- **Contrasti di colore**: Ratio minimo 4.5:1 per testo su sfondo
- **Keyboard navigation**: L'addon deve essere navigabile da tastiera
- **Focus visible**: Indicatore visibile quando un elemento riceve focus

Esempio:
```html
<button aria-label="Chiudi addon" onClick={handleClose}>
  ✕
</button>
```

### 2. Gestione Offline e Errori di Rete
Prevedi scenario di **perdita di connettività**:
- Mostra messaggio user-friendly ("Connessione persa")
- Implementa retry logic con backoff esponenziale
- Cache i dati quando possibile
- Offri fallback se il server è irraggiungibile

```javascript
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await fetch(url, options);
      if (response.ok) return response;
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise(r => setTimeout(r, 1000 * Math.pow(2, i)));
    }
  }
}
```

### 3. Performance
- **Minimizza le richieste di rete**: Batch API calls quando possibile
- **Lazy load**: Carica contenuti su richiesta (paginazione, infinite scroll)
- **Bundle size**: Mantieni il payload ridotto (<1MB idealmente)
- **Cache assets**: Sfrutta HTTP caching headers

### 4. Testing
- Testa l'addon su **almeno 3 dispositivi/risoluzioni** diverse
- Verifica il funzionamento in **condizioni di rete lenta** (throttling)
- Testa la **verifica della firma** con dati reali
- Simula errori di rete e timeout

---

## Cose da Evitare (Anti-Pattern)

### 1. Window.open Verso Domini Esterni Senza Consenso
**Vietato**: Aprire automaticamente link a siti esterni senza azione esplicita dell'utente.

```javascript
// SBAGLIATO
setTimeout(() => {
  window.open('https://example.com');
}, 1000);
```

**Corretto**: Aprire solo in risposta a un'azione utente (click)
```javascript
// CORRETTO
button.addEventListener('click', () => {
  window.open('https://example.com');
});
```

**Nota di Esempio (Easter Egg dal Reference Addon)**:
Nel file `src/App.jsx` del reference addon, è presente un easter egg:
```javascript
const handleButtonClick = () => {
  // Sorry for this, I had to do it
  window.open('https://www.youtube.com/watch?v=dQw4w9WgXcQ', '_blank');
};
```

Questo è un "rickroll" — un esempio di **anti-pattern da NON seguire in produzione**. Anche se divertente in demo, violerebbe le regole in un addon reale poiché apre un link esterno senza consenso esplicito. È incluso qui solo a scopo didattico.

### 2. Local Storage di Dati Sensibili in Chiaro
```javascript
// SBAGLIATO
localStorage.setItem('userToken', token);
localStorage.setItem('apiKey', apiKey);
```

**Corretto**: Usa sessionStorage per dati temporanei o criptazione
```javascript
// CORRETTO - temporaneo
sessionStorage.setItem('tempSessionId', sessionId);

// O criptato (se persistenza è necessaria)
const encrypted = encrypt(token, masterKey);
localStorage.setItem('userTokenEncrypted', encrypted);
```

### 3. Chiamate API a Servizi Non Dichiarati
**Vietato**: Inviare dati a servizi di terze parti non esplicitamente dichiarati in `mensadata.json` o nella documentazione.

```javascript
// SBAGLIATO - tracking nascosto
fetch('https://analytics.com/track', {
  method: 'POST',
  body: JSON.stringify({ userId, action })
});
```

Se il tuo addon necessita integrazioni con servizi terzi, **dichiara esplicitamente** nel README e in `mensadata.json`.

### 4. Uso Eccessivo di Risorse
- **Non fare** loop infiniti o heavy computation in main thread
- **Non fare** polling costante senza backoff
- **Non fare** download automatici di file di grandi dimensioni
- Usa **Web Workers** per operazioni CPU-intensive

### 5. Dipendenze Non Manage
- Includi tutte le dipendenze nel `package.json` / `requirements.txt`
- Non assumere che librerie siano globalmente disponibili
- Specifica versioni esatte o range compatibili

---

## Come Sottomettere il Tuo Addon

Quando il tuo addon è pronto, segui questi step:

### 1. Pubblica su GitHub
1. Crea un repository GitHub pubblico
2. Includi il file `mensadata.json` alla radice
3. Includi un `README.md` con:
   - Descrizione funzionalità
   - Istruzioni per installare/testare in locale
   - Note sulla verifica della firma (se applicabile)
   - Licenza open source

### 2. Crea un Issue
1. Vai al repository `mensa_app_addon` (questo)
2. Crea un nuovo Issue con titolo:
   ```
   Addon submission: [Nome del Tuo Addon]
   ```

3. Nella descrizione, includi:
   - Link al tuo GitHub repository
   - Link all'URL dove `mensadata.json` è ospitato
   - Descrizione breve dell'addon e funzionalità
   - Se necessario, indicazioni su come testare in locale

### 3. Dettagli del Server (Se Applicabile)
Se il tuo addon ha un backend e **non usi** il Mensa Server:
- Fornisci il link pubblico al tuo server
- Specifica eventuali requisiti di installazione
- Includi dettagli di infrastruttura / hosting

Se pianifichi di usare il **Mensa Server in futuro**:
- Compila il Dockerfile seguendo le specifiche sopra
- Pubblica l'immagine Docker su GitHub Container Registry
- Includi il link GHCR nell'issue

---

## Flusso di Approvazione

Una volta sottomesso il tuo addon:

### Timeline Tipica
- **Fase 1**: Review codice, verifiche di sicurezza (3-7 giorni)
- **Fase 2**: Testing su dispositivo reale (2-3 giorni)
- **Fase 3**: Integrazione nel backend Mensa (1-2 giorni)

### Esiti Possibili

#### Approvazione ✓
- L'addon viene aggiunto alla app Mensa
- Diventa disponibile per gli utenti
- L'issue viene chiusa

#### Rifiuto ✗
- Ti comunichiamo il motivo specifico
- Puoi correggere i problemi e reinviare
- L'issue rimane aperto fino a risoluzione

#### Richieste di Modifica
- Se il codice è quasi ok ma ha piccoli problemi, ti contatteremo
- Avrai tempo di aggiustare (solitamente 1-2 settimane)
- Dopo le correzioni, verrà riapprovato

---

## Pre-Submission Checklist

Prima di inviare il tuo addon, verifica:

- [ ] **Metadata**: File `mensadata.json` presente e valido
- [ ] **Open Source**: Codice su GitHub con licenza pubblica
- [ ] **Funzionalità**: Nessun bug bloccante, core feature stabile
- [ ] **Design**: UI responsiva (testata su almeno 3 risoluzioni)
- [ ] **Back Button**: Prima pagina ha pulsante che apre `https://svc.mensa.it/goback`
- [ ] **No Ads**: Nessun annuncio pubblicitario
- [ ] **No Tracking**: Nessun analytics o pixel di terze parti
- [ ] **Sicurezza**: Firma verificata, segreti non esposti
- [ ] **Accessibilità**: ARIA labels, contrasti OK, keyboard navigation
- [ ] **Error Handling**: Gestione di rete offline e timeout
- [ ] **Performance**: Bundle size ragionevole, no memory leak
- [ ] **Content**: Niente offensivo o inappropriato
- [ ] **README**: Documentazione chiara su GitHub

---

## Contatti e Supporto

### Pre-Development Consultation
**Prima di investire tempo**, puoi contattarci per chiedere se la tua idea ha potenziale di approvazione. In questo modo eviti sviluppare un addon che potrebbe essere rifiutato.

### Review Technici
Se hai domande durante lo sviluppo riguardo:
- Architettura addon
- Integrazione con Mensa API
- Verifica della firma
- Performance e sicurezza

Crea una **Discussion** nel repository per ricevere feedback.

### Segnalazione Bug
Se scopri un bug nel reference addon o nella documentazione:
1. Apri un GitHub Issue con dettagli
2. Includi passi per riprodurre
3. Fornisci screenshot se rilevante

---

## Esempi di Addon Approvati

- **Hello World** (reference): Repository ufficiale Mensa con implementazione base
  - GitHub: https://github.com/mensa-italia/mensa_app_addon
  - Features: Firma verificazione, back button, responsive UI

---

## FAQ

### D: Posso usare un framework come React?
**R**: Sì, qualsiasi framework web è supportato. React, Vue, Angular, Svelte, ecc. sono tutti validi. L'importante è che il build finale sia una webapp standard.

### D: Devo verificare la firma?
**R**: **Sì, è obbligatorio**. Non fidarti del payload anche se sembra venire dall'app ufficiale.

### D: Cosa succede se il mio server è offline?
**R**: L'addon non sarà accessibile. Assicurati di avere un uptime SLA decente (idealmente >99.5%). Se usi il Mensa Server, è coperto dall'infrastruttura Mensa.

### D: Posso aggiornare l'addon dopo l'approvazione?
**R**: Sì. Aggiorna il codice su GitHub e incrementa la versione in `mensadata.json`. Se sono solo bugfix, non serve riapprovazione. Per feature importanti, crea un nuovo issue.

### D: Quanto tempo per la review?
**R**: Mediamente 5-10 giorni lavorativi per il primo addon. Addon successivi potrebbero essere più veloci se lo sviluppatore è noto.

### D: Posso avere permessi speciali (canAddEvent, ecc.)?
**R**: Sì, ma solo se l'addon richiede funzionalità specifiche e il team Mensa approva. Sarà discusso durante la review.

### D: Che licenza devo usare?
**R**: Qualsiasi licenza open source (MIT, Apache 2.0, GPL, BSD, ecc.). Non esiste una licenza "preferita", ma MIT è la più popolare.

### D: Posso fare soldi con l'addon?
**R**: No ads, no IAP, no paywall. Però puoi offrire il tuo addon come servizio a pagamento esterno (es: consultancy, hosting, etc.) — l'addon stesso rimane gratuito in Mensa app.

---

## Changelog

| Versione | Data | Note |
|----------|------|------|
| 1.0 | Aprile 2026 | Prima versione, basata su README e src/App.jsx |

---

**Domande?** Apri una Discussion nel repository `mensa_app_addon` su GitHub.
