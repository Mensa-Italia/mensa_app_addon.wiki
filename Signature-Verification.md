# Verifica della Firma dei Payload - Addon Mensa Italia

## Panoramica

Quando l'app mobile Mensa Italia apre un addon, allega un payload firmato come parametro querystring:

```
?payload=<base64-urlsafe>&signature=<base64-urlsafe>
```

L'addon **DEVE** verificare la firma del payload prima di fidarsi dei dati in esso contenuti (identità utente, contesto, permessi). Questa pagina descrive come funziona il sistema e come implementare la verifica in sicurezza.

---

## Flusso di autenticazione

### Sequenza di apertura addon

```
Utente apre addon dall'app Mensa Italia
    |
    v
App mobile costruisce payload JSON
    { name, email, addons_id, ... }
    |
    v
Payload codificato in base64 urlsafe
    |
    v
Payload firmato con chiave privata addon (RSA)
    |
    v
App crea URL con querystring
    https://addon-url?payload=<payload_b64>&signature=<signature_b64>
    |
    v
Apre webview puntando a quell'URL
    |
    v
Webapp addon legge querystring
    |
    v
Estrae payload e signature
    |
    v
Verifica firma (locale O remota)
    |
    +-- Firma valida --> Decodifica payload
    |                    Mostra UI personalizzata
    |                    Setta stato utente in sessione
    |
    +-- Firma non valida --> Mostra errore
                             Rifiuta accesso
```

### Flusso dettagliato

1. **Utente apre addon**: Tappa su addon nella lista nell'app Mensa Italia
2. **Backend Mensa costruisce payload**: JSON contenente dati utente e contesto addon
3. **Firma RSA**: Backend firma il payload con la chiave privata dell'addon (custodita su `svc.mensa.it`)
4. **Codifica base64 urlsafe**: Sia payload che firma vengono codificati in base64 con alphabet urlsafe (caratteri `-_` invece di `+/`)
5. **Apertura webview**: App apre webview con URL dell'addon più querystring
6. **Verifica addon**: Webapp addon estrae parametri, verifica firma, accede ai dati solo se firma valida

---

## Payload

### Formato

Il payload è un **JSON serializzato e codificato in base64 urlsafe**. Contiene i dati utente e il contesto di esecuzione dell'addon.

### Campi tipici

```json
{
  "id": "user-uuid-here",
  "name": "Giovanni Rossi",
  "email": "giovanni.rossi@example.com",
  "addons_id": "oakk7cnnzpi5wlo",
  "timestamp": 1650000000,
  "nonce": "random-string-here"
}
```

**Campi comuni:**

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `id` | string | Identificativo univoco utente |
| `name` | string | Nome completo utente |
| `email` | string | Email utente |
| `addons_id` | string | ID addon che riceve il payload |
| `timestamp` | number | Unix timestamp creazione payload (secondi) |
| `nonce` | string | Valore casuale per prevenire replay attack |

Il formato esatto è stabilito dal backend di Mensa Italia. Contatta `svc.mensa.it` per documentazione completa e per ottenere payload di test.

### Decodifica payload

Dopo aver verificato la firma, decodifica il payload:

```javascript
// 1. Estrai parametro dal querystring
const payload = new URLSearchParams(window.location.search).get('payload')

// 2. Decodifica base64 urlsafe
// Nota: JavaScript atob() non supporta nativamente urlsafe, serve conversione
const standardBase64 = payload
  .replace(/-/g, '+')     // Converti '-' a '+'
  .replace(/_/g, '/')     // Converti '_' a '/'

// 3. Gestisci padding mancante
const padded = standardBase64 + '='.repeat((4 - standardBase64.length % 4) % 4)

// 4. Decodifica e parse JSON
const decoded = atob(padded)
const userdata = JSON.parse(decoded)

console.log(userdata.name)    // "Giovanni Rossi"
console.log(userdata.email)   // "giovanni.rossi@example.com"
```

---

## Firma (Signature)

### Cos'è

La firma è un **hash RSA PKCS#1 v1.5 SHA-256** del payload, codificata in base64 urlsafe.

- **Algoritmo**: RSA-SHA256
- **Padding**: PKCS#1 v1.5
- **Encoding**: Base64 urlsafe
- **Chiave**: Privata (backend Mensa), Pubblica (pubblica, scaricabile via API)

### Coppia di chiavi per addon

Ogni addon ha una **coppia RSA pubblica/privata** legata al suo `id`. Nel reference di esempio:

```
addon_id: oakk7cnnzpi5wlo
chiave pubblica: scaricabile da https://svc.mensa.it/api/cs/keys/oakk7cnnzpi5wlo
chiave privata: custodita su svc.mensa.it (non accessibile al pubblico)
```

---

## Strategie di verifica

Sono disponibili due strategie complementari per verificare la firma:

### Opzione A: Verifica remota (facile, più lenta)

Invia payload e firma al backend Mensa Italia. L'endpoint verifica usando la chiave privata custodita.

**Vantaggi:**
- Implementazione semplice
- Non serve scaricare chiavi pubbliche
- Backend verifica autorevolmente

**Svantaggi:**
- Richiesta HTTP aggiuntiva (latenza)
- Dipendenza da disponibilità svc.mensa.it
- Possibile throttling sotto carico elevato
- Ogni verify è una richiesta I/O

**Implementazione (JavaScript):**

```javascript
function verifySignatureRemote(payload, signature) {
  const formData = new FormData()
  formData.append('payload', payload)
  formData.append('signature', signature)

  return fetch('https://svc.mensa.it/api/cs/verify-signature/oakk7cnnzpi5wlo', {
    method: 'POST',
    body: formData
  })
    .then(response => response.text())
    .then(data => {
      if (data === 'OK') {
        return true
      }
      return false
    })
    .catch(error => {
      console.error('Errore verifica remota:', error)
      return false
    })
}

// Utilizzo
const payload = new URLSearchParams(window.location.search).get('payload')
const signature = new URLSearchParams(window.location.search).get('signature')

verifySignatureRemote(payload, signature).then(isValid => {
  if (isValid) {
    const userdata = JSON.parse(atob(payload))
    setUser(userdata)
  } else {
    showError('Firma non valida. Accesso rifiutato.')
  }
})
```

### Opzione B: Verifica locale con chiave pubblica (consigliata per produzione)

Scarica la chiave pubblica RSA dell'addon (una sola volta), cachela, e verifica la firma localmente usando `node-forge`.

**Vantaggi:**
- Verifica istantanea (nessuna I/O di rete dopo primo caricamento)
- Non dipende dalla disponibilità di svc.mensa.it
- Scalabile (nessun limite di throttling remoto)
- Migliore performance

**Svantaggi:**
- Implementazione più complessa
- Serve cachare chiave pubblica
- Serve libreria crittografica (node-forge è già in `package.json`)

**Implementazione (JavaScript con node-forge):**

```javascript
import forge from 'node-forge'

// Stato globale: cache della chiave pubblica
let cachedPublicKey = null
const ADDON_ID = 'oakk7cnnzpi5wlo'

// 1. Scarica e cachea chiave pubblica
async function getPublicKey() {
  if (cachedPublicKey) {
    return cachedPublicKey
  }

  try {
    const response = await fetch(
      `https://svc.mensa.it/api/cs/keys/${ADDON_ID}`
    )
    if (!response.ok) {
      throw new Error(`HTTP ${response.status} scaricando chiave pubblica`)
    }

    const keyData = await response.text()
    // keyData è una PEM pubblica RSA:
    // -----BEGIN PUBLIC KEY-----
    // MIIBIjANBg...
    // -----END PUBLIC KEY-----

    cachedPublicKey = keyData
    return keyData
  } catch (error) {
    console.error('Errore scarico chiave pubblica:', error)
    throw error
  }
}

// 2. Converti payload da base64 urlsafe a standard base64
function urlsafeBase64ToStandard(urlsafe) {
  return urlsafe
    .replace(/-/g, '+')
    .replace(/_/g, '/')
    + '='.repeat((4 - urlsafe.length % 4) % 4)
}

// 3. Verifica firma localmente
function verifySignatureLocal(payload, signature, publicKeyPem) {
  try {
    // Converti PEM a oggetto chiave forge
    const publicKey = forge.pki.publicKeyFromPem(publicKeyPem)

    // Converti signature da base64 urlsafe a binario
    const signatureStandard = urlsafeBase64ToStandard(signature)
    const signatureBinary = forge.util.decode64(signatureStandard)

    // Converti payload da base64 urlsafe a binario (è il messaggio da verificare)
    const payloadStandard = urlsafeBase64ToStandard(payload)
    const payloadBinary = forge.util.decode64(payloadStandard)

    // Verifica con RSA PKCS#1 v1.5 SHA-256
    const isValid = publicKey.verify(
      forge.md.sha256.create().update(payloadBinary).digest().bytes(),
      signatureBinary
    )

    return isValid
  } catch (error) {
    console.error('Errore verifica firma locale:', error)
    return false
  }
}

// 4. Funzione completa di verifica (main entry point)
async function verifyPayloadLocal(payload, signature) {
  try {
    const publicKey = await getPublicKey()
    return verifySignatureLocal(payload, signature, publicKey)
  } catch (error) {
    console.error('Errore verifica payload:', error)
    return false
  }
}

// Utilizzo nell'app
async function checkUser() {
  const payload = new URLSearchParams(window.location.search).get('payload')
  const signature = new URLSearchParams(window.location.search).get('signature')

  const isValid = await verifyPayloadLocal(payload, signature)

  if (isValid) {
    // Decodifica payload e setta utente
    const standardBase64 = urlsafeBase64ToStandard(payload)
    const decoded = atob(standardBase64)
    const userdata = JSON.parse(decoded)
    setUser(userdata)
  } else {
    showError('Firma non valida. Accesso rifiutato.')
  }
}

// Nel mount component (React)
useState(() => {
  checkUser()
}, [])
```

**Dettagli implementazione node-forge:**

- `forge.pki.publicKeyFromPem(pem)`: Converte PEM RSA a oggetto chiave
- `forge.md.sha256.create().update(data).digest().bytes()`: SHA-256 hash
- `publicKey.verify(hash, signature)`: Verifica firma PKCS#1 v1.5
- `forge.util.decode64()`: Decodifica base64 standard (serve conversione da urlsafe prima)

---

## Comparazione delle strategie

| Aspetto | Opzione A (Remota) | Opzione B (Locale) |
|---------|-------------------|-------------------|
| **Latenza** | ~200-500ms | <1ms |
| **Complessità** | Bassa | Media-Alta |
| **Dipendenze** | Nessuna (fetch) | node-forge |
| **Cache required** | No | Sì (chiave pubblica) |
| **Produzione** | Non consigliata | Consigliata |
| **Test/Dev** | OK | OK |
| **Resilienza** | Bassa (backend down) | Alta |

**Raccomandazione:** Per addons in produzione, implementare **Opzione B (locale)**.

---

## Decodifica e gestione del payload

### Decodifica completa

Una volta verificata la firma, decodifica e accedi ai dati:

```javascript
// Helper: conversione base64 urlsafe → standard
function decodeUrlsafeBase64(str) {
  const standard = str.replace(/-/g, '+').replace(/_/g, '/')
  const padded = standard + '='.repeat((4 - standard.length % 4) % 4)
  return atob(padded)
}

// Decodifica payload
const payload = new URLSearchParams(window.location.search).get('payload')
const decoded = decodeUrlsafeBase64(payload)
const userdata = JSON.parse(decoded)

console.log(userdata)
// {
//   id: 'uuid-123',
//   name: 'Giovanni Rossi',
//   email: 'giovanni.rossi@example.com',
//   addons_id: 'oakk7cnnzpi5wlo',
//   timestamp: 1650000000,
//   nonce: 'abc123def456'
// }
```

### Accesso ai dati

```javascript
// Accesso sicuro dopo verifica
const userId = userdata.id
const userName = userdata.name
const userEmail = userdata.email

// Per l'addon context
const addonId = userdata.addons_id

// Per validazioni di scadenza
const createdAt = new Date(userdata.timestamp * 1000)
const age = (Date.now() / 1000) - userdata.timestamp
if (age > 300) {
  // Payload più vecchio di 5 minuti
  console.warn('Payload scaduto, rifiuta')
}
```

---

## Persistenza della sessione

Dopo aver verificato il payload e decodificato i dati, scegli un metodo di persistenza:

### Opzione 1: sessionStorage (consigliata)

Svanisce quando la webview si chiude. Ideale perché payload diversi non si mischiano.

```javascript
// Dopo verifica
const userdata = JSON.parse(decodeUrlsafeBase64(payload))
sessionStorage.setItem('user', JSON.stringify(userdata))
sessionStorage.setItem('verifiedAt', Date.now().toString())

// Lettura in altre pagine
const user = JSON.parse(sessionStorage.getItem('user'))
console.log(user.name)
```

### Opzione 2: In-memory (React state)

Persiste solo durante vita componente. Perfetto per SPA.

```javascript
import { useState, useEffect } from 'react'

function App() {
  const [user, setUser] = useState(null)
  const [error, setError] = useState(null)

  useEffect(() => {
    const checkUser = async () => {
      const payload = new URLSearchParams(window.location.search).get('payload')
      const signature = new URLSearchParams(window.location.search).get('signature')

      const isValid = await verifyPayloadLocal(payload, signature)
      if (isValid) {
        const userdata = JSON.parse(decodeUrlsafeBase64(payload))
        setUser(userdata)
      } else {
        setError('Firma non valida')
      }
    }

    checkUser()
  }, [])

  if (error) {
    return <div>Errore: {error}</div>
  }

  if (!user) {
    return <div>Caricamento...</div>
  }

  return (
    <div>
      <p>Benvenuto, {user.name}!</p>
      <p>Email: {user.email}</p>
    </div>
  )
}
```

### Opzione 3: localStorage (NON consigliata)

Persiste oltre la chiusura della webview. **Evita** perché payload diversi potrebbero restare cachati da accessi precedenti.

```javascript
// NON FARE QUESTO
localStorage.setItem('user', JSON.stringify(userdata))
// Se app viene riaperta con payload diverso, userdata vecchio potrebbe persistere
```

**Raccomandazione:** Usa **sessionStorage** o **in-memory state**.

---

## Errori e sicurezza

### Checklist sicurezza

- [ ] **Mai saltare la verifica**: Se firma non valida o assente, rifiuta completamente accesso. Non fidarsi di payload non verificati.
- [ ] **Non fidarsi dei dati prima della verifica**: Anche se payload decodificato sembra ragionevole, potrebbe essere falsificato da attaccante. Verifica sempre.
- [ ] **Timestamp e replay**: Il payload contiene timestamp e nonce. Valida:
  - Payload non più vecchio di N secondi (es. 5 minuti)
  - Nonce non sia stato visto prima (mantieni set di nonce usati)
  - Timestamp sia nel presente (±5 secondi tolleranza per clock skew)

```javascript
// Validazione timestamp
function isPayloadExpired(userdata, maxAgeSeconds = 300) {
  const now = Math.floor(Date.now() / 1000)
  const age = now - userdata.timestamp
  return age > maxAgeSeconds || age < -5  // -5 per tolleranza clock skew
}

// Prevenzione replay
const usedNonces = new Set()

function isNonceValid(nonce) {
  if (usedNonces.has(nonce)) {
    console.warn('Replay attack rilevato: nonce duplicato')
    return false
  }
  usedNonces.add(nonce)
  return true
}

// Nel checkUser
async function checkUser() {
  const payload = new URLSearchParams(window.location.search).get('payload')
  const signature = new URLSearchParams(window.location.search).get('signature')

  if (!payload || !signature) {
    setError('Payload o firma mancante')
    return
  }

  const isValid = await verifyPayloadLocal(payload, signature)
  if (!isValid) {
    setError('Firma non valida')
    return
  }

  const userdata = JSON.parse(decodeUrlsafeBase64(payload))

  // Validazioni aggiuntive
  if (isPayloadExpired(userdata)) {
    setError('Payload scaduto')
    return
  }

  if (!isNonceValid(userdata.nonce)) {
    setError('Nonce duplicato: replay attack?')
    return
  }

  // Ora è sicuro
  setUser(userdata)
}
```

- [ ] **Log senza esporre segreti**: Se logghi errori, NON stampare mai payload completo o signature.

```javascript
// GIUSTO
console.error('Verifica firma fallita per addon:', ADDON_ID)

// SBAGLIATO
console.error('Firma non valida:', signature)  // Espone segreto
console.log('Payload:', payload)               // Espone dati utente
```

- [ ] **HTTPS obbligatorio**: Addon e tutti gli endpoint devono usare HTTPS. Se addirittura il querystring con payload viene sniffato in HTTP, è compromesso.

- [ ] **CSP (Content Security Policy)**: Configura CSP stretta per ridurre rischi XSS che potrebbero leakare userdata.

```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; script-src 'self' 'unsafe-inline'; connect-src 'self' svc.mensa.it">
```

---

## Debug e test

### Simulare un payload valido in dev

Durante sviluppo, hai bisogno di payload e signature validi per testare. Sono disponibili alcune strategie:

#### 1. Chiedere test payload al team Mensa

Contatta il team Mensa Italia e chiedi payload di test (sandbox/dev):

```
Richiesta: "Payload di test per addon oakk7cnnzpi5wlo"
Response (esempio):
  payload=eyJpZCI6InRlc3QtdXNlci0xMjMiLCJuYW1lIjoiVGVzdCBVc2VyIi...
  signature=jH3nK2mQ9pL8vS1xY4aB5cD6eF7gH8iJ9kL0mN1oP2qR3sT4uV5wX6yZ7...
```

Incolla in URL locale per testare:

```
http://localhost:5173?payload=...&signature=...
```

#### 2. Endpoint di generazione payload (se disponibile)

Alcuni deploy di svc.mensa.it espongono endpoint di test per generare payload:

```javascript
// Genera payload di test
async function generateTestPayload(addonId, userData) {
  const response = await fetch(
    `https://svc.mensa.it/api/cs/test-payload/${addonId}`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(userData)
    }
  )
  return response.json()
  // { payload: '...', signature: '...' }
}

// Utilizzo
const testData = {
  name: 'Test User',
  email: 'test@mensa.it'
}

generateTestPayload('oakk7cnnzpi5wlo', testData).then(({ payload, signature }) => {
  const url = `http://localhost:5173?payload=${payload}&signature=${signature}`
  window.location.href = url
})
```

Verifica con il team Mensa se disponibile.

#### 3. Mock in ambiente dev

Per test unitari o E2E, mockea verifica:

```javascript
// development.js
if (process.env.NODE_ENV === 'development') {
  window.__MOCK_USER__ = {
    id: 'test-user',
    name: 'Test User',
    email: 'test@mensa.it',
    addons_id: 'oakk7cnnzpi5wlo',
    timestamp: Math.floor(Date.now() / 1000),
    nonce: 'test-nonce'
  }
}

// In App.jsx
function App() {
  const [user, setUser] = useState(null)

  useEffect(() => {
    if (process.env.NODE_ENV === 'development' && window.__MOCK_USER__) {
      setUser(window.__MOCK_USER__)
    } else {
      checkUser()  // Verifica reale in produzione
    }
  }, [])

  // ...
}
```

### Log debug utili

```javascript
function debugPayload(payload, signature) {
  console.group('Debug Payload')
  
  // Decodifica
  const decoded = decodeUrlsafeBase64(payload)
  const userdata = JSON.parse(decoded)
  
  console.log('Decoded payload:', userdata)
  console.log('Signature (prime 20 char):', signature.substring(0, 20) + '...')
  console.log('Payload length:', payload.length)
  console.log('Signature length:', signature.length)
  console.log('Timestamp:', new Date(userdata.timestamp * 1000).toISOString())
  
  console.groupEnd()
}

// Nell'app
const payload = new URLSearchParams(window.location.search).get('payload')
const signature = new URLSearchParams(window.location.search).get('signature')
debugPayload(payload, signature)
```

### Testing firma locale

```javascript
// test.js (usando Jest + node-forge)
import forge from 'node-forge'
import { verifySignatureLocal, decodeUrlsafeBase64 } from './verify'

describe('Signature verification', () => {
  it('dovrebbe validare firma valida', async () => {
    const publicKey = await getPublicKey('oakk7cnnzpi5wlo')
    const payload = 'eyJpZCI6InRlc3QifQ'  // {"id":"test"}
    const signature = 'valid_signature_here'

    const isValid = verifySignatureLocal(payload, signature, publicKey)
    expect(isValid).toBe(true)
  })

  it('dovrebbe rifiutare firma invalida', async () => {
    const publicKey = await getPublicKey('oakk7cnnzpi5wlo')
    const payload = 'eyJpZCI6InRlc3QifQ'
    const signature = 'invalid_signature'

    const isValid = verifySignatureLocal(payload, signature, publicKey)
    expect(isValid).toBe(false)
  })

  it('dovrebbe gestire base64 urlsafe', () => {
    const urlsafe = 'SGVsbG8tV29ybGRfMTIz'  // contiene - e _
    const decoded = decodeUrlsafeBase64(urlsafe)
    expect(decoded).toBe('Hello-World_123')
  })
})
```

---

## Riferimenti e file

### File importanti nel repo addon

- **src/App.jsx**: Funzione `checkUser()` con esempio di verifica (linea 31-54)
- **package.json**: Dipendenza `node-forge` v1.3.1+ per verifica locale

### API Mensa

- **Verifica remota**: `POST https://svc.mensa.it/api/cs/verify-signature/:addon_id`
  - Body: FormData con `payload`, `signature`
  - Response: Testo "OK" o errore

- **Scarica chiave pubblica**: `GET https://svc.mensa.it/api/cs/keys/:addon_id`
  - Response: PEM RSA pubblica
  - Esempio: `https://svc.mensa.it/api/cs/keys/oakk7cnnzpi5wlo`

### Contatti

Per domande sulla verifica della firma, payload di test, o dettagli su formato payload:

- **Email supporto**: team@svc.mensa.it (contatta il team Mensa)
- **Documentazione API**: Vedi README.md dell'addon
- **Wiki repo**: /mensa_italia_app.wiki per contesto app mobile

---

## Checklist implementazione

### Prima di produzione

- [ ] Implementata verifica firma (scegliere opzione A o B)
- [ ] Payload decodificato correttamente (gestione base64 urlsafe)
- [ ] Timestamp validato (scadenza payload)
- [ ] Nonce validato (prevenzione replay)
- [ ] sessionStorage o state per persistenza utente
- [ ] Log di errore configurato (senza esporre segreti)
- [ ] HTTPS abilitato
- [ ] CSP configurato
- [ ] Test con payload reale (da team Mensa)
- [ ] Manuale fallback per quandoADON è offline (degraded mode)

### Post-implementazione

- [ ] Monitorare errori di verifica in produzione
- [ ] Cache chiave pubblica se usi opzione B
- [ ] Periodic refresh chiave pubblica (es. ogni 24h)
- [ ] Logging non-critici di reject per debug

