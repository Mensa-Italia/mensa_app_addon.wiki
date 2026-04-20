# File di Metadati: mensadata.json

## Cos'è `mensadata.json`

Il file `mensadata.json` è un file di metadati obbligatorio che ogni addon Mensa Italia deve pubblicare alla radice del proprio URL ospitato. Questo file contiene informazioni essenziali sull'addon che vengono utilizzate dal backend (svc.mensa.it) e dall'app mobile Mensa Italia per identificare, descrivere e gestire l'addon.

### Ruolo del file

Il file `mensadata.json` svolge funzioni critiche nel flusso di gestione degli addon:

1. **Identificazione dell'addon**: contiene l'ID univoco assegnato dal team Mensa Italia al momento dell'approvazione
2. **Validazione della firma**: l'ID è utilizzato nei call agli endpoint di verifica della firma (`/api/cs/verify-signature/:id`, `/api/cs/keys/:id`)
3. **Caricamento in app**: viene letto al momento del caricamento dell'addon all'interno della webview
4. **Review backend**: viene analizzato durante il processo di approvazione del backend
5. **Aggiornamenti versione**: consente al team Mensa di tracciare gli aggiornamenti dell'addon

### Dove deve essere raggiungibile

Il file deve essere accessibile alla radice dell'URL dove l'addon è ospitato. Se il tuo addon è ospitato su `https://example.com/myaddon`, il file deve essere disponibile su:

```
https://example.com/myaddon/mensadata.json
```

Per addon ospitati su GitHub Pages, il file nella cartella `public/` viene automaticamente servito con il Content-Type corretto (`application/json`).

### Configurazione server e CORS

Il file deve essere esposto con le seguenti caratteristiche:

- **Content-Type**: `application/json`
- **Protocollo**: HTTPS (obbligatorio)
- **CORS**: aperto per consentire richieste da `svc.mensa.it`
- **Accessibilità**: raggiungibile pubblicamente senza autenticazione

## Esempio completo

Ecco l'esempio di riferimento dal repository ufficiale:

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

Questo file è servito pubblicamente a: https://mensa-italia.github.io/mensa_app_addon/mensadata.json

## Schema dei campi

La seguente tabella descrive tutti i campi obbligatori del file `mensadata.json`:

| Campo | Tipo | Obbligatorio | Descrizione |
|-------|------|-------------|------------|
| `id` | string | Sì | Identificatore univoco assegnato dal team Mensa Italia al momento dell'approvazione. Questo ID viene utilizzato in tutti gli endpoint di firma e verifica della firma. Nel reference: `oakk7cnnzpi5wlo`. Deve essere una stringa alfanumerica. |
| `name` | string | Sì | Nome visualizzato nell'app mobile Mensa Italia. Deve essere breve e descrittivo (massimo 50 caratteri consigliato). |
| `description` | string | Sì | Breve descrizione dell'addon per l'utente finale. Deve essere una o due frasi che spiegano chiaramente lo scopo dell'addon (massimo 200 caratteri consigliato). |
| `icon` | string URL | Sì | URL assoluto dell'icona PNG o JPG dell'addon. Nel reference punta a `https://mensa-italia.github.io/mensa_app_addon/app_icon.png` ospitato sulla stessa GitHub Pages. Deve essere HTTPS e con CORS configurato correttamente. |
| `version` | string | Sì | Versione dell'addon in formato semver (es. `1.0.0`, `2.1.5`) o versioning arbitrario (es. `1.0`, `alpha1`). Utilizzato dal team Mensa per tracciare gli aggiornamenti dell'addon. **Nota**: deve essere una stringa, non un numero. |
| `permissions` | array | Sì | Array di stringhe che rappresenta i permessi richiesti dall'addon. Attualmente vuoto per la maggior parte degli addon (`[]`), ma in futuro conterrà permessi tipici di una webview come `camera`, `geolocation`, `microphone`, ecc. Anche se vuoto, il campo deve essere sempre presente. |

## Hosting del file

### GitHub Pages (consigliato)

Se ospiti l'addon su GitHub Pages, il file nella cartella `public/` viene automaticamente servito con:

- Content-Type corretto (`application/json`)
- Protocollo HTTPS
- CORS aperti
- Raggiungibilità pubblica

Esempio di struttura:
```
mensa_app_addon/
├── public/
│   ├── index.html
│   ├── mensadata.json    ← file di metadati
│   └── app_icon.png
└── src/
```

### Hosting personalizzato

Se ospiti l'addon su un server personalizzato, assicurati che:

1. Il file sia accessibile via HTTPS
2. Il Content-Type sia `application/json`
3. CORS sia configurato per consentire richieste da `svc.mensa.it`
4. Il file sia posizionato alla radice dell'URL dell'addon

Esempio di configurazione CORS con nginx:

```nginx
location /mensadata.json {
    add_header Content-Type "application/json";
    add_header Access-Control-Allow-Origin "https://svc.mensa.it";
    add_header Access-Control-Allow-Methods "GET, HEAD, OPTIONS";
}
```

## Validazione del file

### Verifica manuale

Puoi verificare che il tuo file sia correttamente raggiungibile e valido usando curl:

```bash
curl -i https://example.com/myaddon/mensadata.json
```

La risposta deve essere:
- HTTP 200 OK
- Content-Type: application/json
- Un JSON valido

Oppure apri direttamente il file nel browser:

```
https://example.com/myaddon/mensadata.json
```

### Validazione JSON

Assicurati che il JSON sia valido:

- Tutti i campi obbligatori sono presenti
- Le stringhe sono correttamente quotate con doppi apici
- Non ci sono virgole finali
- Tutti gli array e gli oggetti sono correttamente chiusi

Puoi utilizzare un validatore JSON online per verificare la sintassi, come [jsonlint.com](https://www.jsonlint.com/)

### Verifica della firma

Una volta approvato, puoi testare la verifica della firma utilizzando il tuo ID di addon:

```bash
GET https://svc.mensa.it/api/cs/keys/:id
```

Sostituisci `:id` con il tuo ID addon. Questo endpoint restituisce la chiave pubblica necessaria per verificare le firme degli utenti.

## Errori comuni

Di seguito sono elencati gli errori più comuni riscontrati durante l'implementazione di `mensadata.json`:

### 1. ID non concordato con il team Mensa

**Problema**: utilizzi un ID casuale nel file, ma il team Mensa Italia assegna un ID diverso.

**Conseguenza**: la verifica della firma fallisce sempre perché l'ID non corrisponde a quello registrato nel backend.

**Soluzione**: contatta il team Mensa Italia per ricevere l'ID ufficiale dopo l'approvazione iniziale del tuo addon.

### 2. URL dell'icona non HTTPS o bloccato da CORS

**Problema**: 
- L'URL dell'icona utilizza `http://` invece di `https://`
- Il server che ospita l'icona non consente CORS

**Conseguenza**: l'icona non viene visualizzata nell'app e compare un errore nella console.

**Soluzione**: 
- Usa sempre HTTPS per l'URL dell'icona
- Assicurati che il server ospitante abbia CORS configurato correttamente
- Se possibile, ospita l'icona sullo stesso dominio dell'addon

### 3. File non raggiungibile alla radice

**Problema**: il file `mensadata.json` è posizionato in una sottocartella, ad esempio:
- `https://example.com/myaddon/api/mensadata.json` (errato)
- `https://example.com/myaddon/public/mensadata.json` (errato)

**Conseguenza**: il file non viene trovato durante il caricamento dell'addon e l'app non riesce a recuperare i metadati.

**Soluzione**: posiziona il file direttamente alla radice del tuo addon:
- `https://example.com/myaddon/mensadata.json` (corretto)

### 4. Version come numero invece di stringa

**Problema**: 
```json
{
  "version": 1.0
}
```

**Conseguenza**: il campo version potrebbe non essere correttamente serializzato o confrontato come stringa dal backend.

**Soluzione**: usa sempre una stringa:
```json
{
  "version": "1.0.0"
}
```

### 5. Permissions come null o omesso

**Problema**: il campo permissions è omesso o è `null`:
```json
{
  "permissions": null
}
```

**Conseguenza**: il file potrebbe non essere considerato valido da parte del backend.

**Soluzione**: usa sempre un array, anche se vuoto:
```json
{
  "permissions": []
}
```

### 6. Caratteri speciali non escapati

**Problema**: la description contiene caratteri speciali senza escape:
```json
{
  "description": "L'addon fa cose "strane" e bellissime"
}
```

**Conseguenza**: il JSON non è valido e il parsing fallisce.

**Soluzione**: escapa correttamente i caratteri speciali:
```json
{
  "description": "L'addon fa cose \"strane\" e bellissime"
}
```

## Flusso di approvazione e utilizzo del file

### Durante la submission

1. Il team Mensa Italia legge il file `mensadata.json` dal tuo repository GitHub durante la review
2. Verifica che tutti i campi obbligatori siano presenti
3. Valida il JSON e la struttura
4. Assegna un ID univoco se tutto è conforme

### Dopo l'approvazione

1. Ricevi l'ID ufficiale dal team Mensa Italia
2. Aggiorna il campo `id` nel tuo file con l'ID assegnato
3. Assicurati che il file sia disponibile all'URL pubblico
4. L'app mobile può ora leggere il file per caricare correttamente l'addon

### Durante il caricamento dell'addon

1. L'app mobile legge il file `mensadata.json` dalla radice del tuo addon
2. Estrae i metadati (nome, descrizione, icona, versione)
3. Visualizza il nome e l'icona all'utente
4. Utilizza l'ID per le verifiche di firma quando l'utente accede all'addon

### Durante le verifiche di firma

1. L'app passa `payload` e `signature` al tuo addon
2. Il tuo addon effettua una richiesta POST a `https://svc.mensa.it/api/cs/verify-signature/{id}`
3. Il backend utilizza l'ID per trovare la chiave pubblica corretta
4. Verifica se la firma è valida

## Esempio di configurazione completa

Ecco un esempio completo e corretto di un file `mensadata.json` per un addon personalizzato:

```json
{
  "id": "abc123def456",
  "name": "Mio Addon Personalizzato",
  "description": "Un addon che fornisce funzionalità aggiuntive all'app Mensa Italia",
  "icon": "https://my-addon-domain.com/assets/icon-192x192.png",
  "version": "1.2.3",
  "permissions": []
}
```

O con permessi futuri:

```json
{
  "id": "abc123def456",
  "name": "Addon Camera",
  "description": "Addon che utilizza la fotocamera del dispositivo",
  "icon": "https://my-addon-domain.com/assets/camera-icon.png",
  "version": "2.0.0",
  "permissions": ["camera", "microphone"]
}
```

## Live examples

- **Hello World addon** (reference ufficiale): https://mensa-italia.github.io/mensa_app_addon/mensadata.json
- **Struttura repository**: https://github.com/mensa-italia/mensa_app_addon

## Documenti correlati

- [Linee guida per gli addon](https://github.com/mensa-italia/mensa_app_addon/blob/main/README_IT.md)
- [Verifica della firma digitale](https://svc.mensa.it/api/cs/keys/) (API endpoint)
- [Endpoint di verifica](https://svc.mensa.it/api/cs/verify-signature/) (API endpoint)
