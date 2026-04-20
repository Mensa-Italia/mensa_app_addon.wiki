# Processo di Submission e Approvazione degli Addon

Questa pagina documenta il flusso completo per sottoporre un addon di terze parti alla Mensa Italia mobile app.

---

## Prerequisiti per la Submission

Prima di inviare il tuo addon, assicurati che siano soddisfatti i seguenti requisiti:

| Prerequisito | Descrizione |
|---|---|
| **Repository GitHub pubblico** | L'addon deve essere pubblicato in un repository pubblico su GitHub |
| **Conformità alle Addon-Guidelines** | Segui tutte le regole documentate in [Addon-Guidelines](Addon-Guidelines.md) |
| **`mensadata.json` pubblicato** | Il file deve essere raggiungibile alla radice dell'URL di hosting (es. `https://example.com/addon/mensadata.json`) |
| **Back button funzionante** | La homepage deve contenere un pulsante che reindirizza a `https://svc.mensa.it/goback` |
| **Nessun ads/tracking/paywall** | L'addon non deve contenere annunci pubblicitari, tracciamento analitico o contenuti a pagamento |
| **Licenza OSI** | Il repository deve avere una licenza open source riconosciuta |
| **Funzionamento mobile** | L'addon deve essere testato e funzionante su iOS (webview) e Android |

---

## Contatto Preliminare (Raccomandato)

Prima di investire tempo nello sviluppo, è **fortemente consigliato** contattare il team Mensa per:

- Verificare se l'idea dell'addon ha potenziale di approvazione
- Ricevere feedback sulla fattibilità tecnica
- Evitare di sviluppare un addon che potrebbe essere rifiutato
- Chiarire eventuali dubbi sulle linee guida

**Contattare:** Apri una discussion o invia un messaggio sul repository principale di Mensa Italia.

---

## Processo di Submission

### Passo 1: Pubblica il codice su GitHub

Assicurati che il repository sia:
- **Pubblico** e visibile a chiunque
- **Completo** di tutte le sorgenti necessarie
- **Documentato** con un README che spieghi cosa fa l'addon e come eseguirlo localmente

### Passo 2: Prepara i dettagli di hosting

Scegli uno dei seguenti approcci:

#### Opzione A: Hosting autonomo
- Hai un server già disponibile
- Fornisci l'URL pubblico dell'addon (es. `https://example.com/addon`)
- Il file `mensadata.json` deve essere raggiungibile a `https://example.com/addon/mensadata.json`

#### Opzione B: GitHub Container Registry (consigliato per chi non ha server)
- Crea un Dockerfile nel repository
- Configura GitHub Actions per buildare e pubblicare l'immagine Docker nel GitHub Container Registry
- Fornisci il link all'immagine (es. `ghcr.io/tuoutente/tuoaddon`)
- Vedi [Mensa-Server-Hosting](Mensa-Server-Hosting.md) per i dettagli sulla distribuzione

### Passo 3: Apri una issue di submission

Crea una nuova issue nel repository [Mensa-Italia/mensa_app_addon](https://github.com/Mensa-Italia/mensa_app_addon/issues) con il seguente formato:

**Titolo:**
```
Addon submission: [Nome Addon]
```

**Corpo:**
Copia e incolla il template sottostante e riempi tutti i campi:

```markdown
## Addon Submission

**Nome Addon:** [Nome dell'addon]

**Descrizione:** [Breve descrizione delle funzionalità principali]

**Repository GitHub:** [Link al repository pubblico]

**URL di Hosting:** [Link all'addon deployato]
oppure
**Immagine Docker:** [Link al GitHub Container Registry o server Docker]

**Permessi Richiesti:** [Lista dei permessi necessari, es. "nessuno", "geolocalizzazione", ecc.]

**Dipendenze Server:** [Sì/No. Se sì, specificare tipo di database o servizi esterni richiesti]

**Licenza:** [Tipo di licenza OSI, es. MIT, Apache 2.0, GPL v3, ecc.]

**Screenshot/Screencast:** [Opzionale - allega screenshot o link a video dimostrativo]

**Note aggiuntive:** [Qualsiasi informazione rilevante per la review]
```

---

## Flusso di Review

Una volta inviata la submission, il team Mensa Italia esaminerà l'addon secondo i criteri di valutazione e comunicherà l'esito.

### Caso 1: Approvazione ✓

Se l'addon viene approvato:

1. Il team Mensa assegna un **ID univoco** all'addon
2. Aggiorna il `mensadata.json` con l'ID ricevuto:
   ```json
   {
     "id": "[ID_ASSEGNATO]",
     "name": "...",
     "description": "...",
     "icon": "...",
     "version": "1.0.0",
     "permissions": []
   }
   ```
3. L'ID deve essere utilizzato anche negli endpoint di verifica della firma:
   - `/api/cs/verify-signature/:id`
   - `/api/cs/keys/:id`
4. L'addon viene aggiunto alla Mensa Italia app
5. L'issue viene chiusa con la notifica di approvazione

### Caso 2: Rifiuto ✗

Se l'addon viene rifiutato:

1. L'issue viene chiusa con un commento che spiega le motivazioni
2. Sono forniti suggerimenti su come risolvere i problemi
3. Puoi correggere gli errori e aprire una nuova submission

---

## Checklist Pre-Submission

Utilizza questa lista di controllo prima di inviare l'addon:

- [ ] Addon testato completamente su mobile (webview iOS + Android)
- [ ] `mensadata.json` valido (JSON ben formato e raggiungibile)
- [ ] Back button presente nella homepage
- [ ] Nessun pagamento, abbonamento o paywall
- [ ] Nessun tracker, analytics o cookie di tracciamento
- [ ] Licenza OSI esplicita nel repository (file `LICENSE`)
- [ ] README.md completo con istruzioni di setup
- [ ] Screenshot pronti che mostrano l'interfaccia principale
- [ ] Repository pubblico e accessibile
- [ ] Nessun errore console visibile durante l'esecuzione
- [ ] Responsiveness testata su varie risoluzioni

---

## Criteri di Valutazione

Il team Mensa Italia valuta gli addon in base ai seguenti criteri:

| Criterio | Descrizione |
|---|---|
| **Utilità reale** | L'addon deve fornire un valore concreto ai soci Mensa Italia |
| **Qualità tecnica** | Il codice deve essere stabile, privo di bug critici e ben strutturato |
| **Originalità** | L'addon non deve duplicare funzionalità già presenti in altri addon approvati |
| **Rispetto delle regole** | Conformità a tutte le linee guida (no ads, no tracking, no paywall, ecc.) |
| **Sicurezza** | Implementazione corretta della verifica firma e nessuna vulnerabilità evidente |
| **User Experience** | L'interfaccia deve essere intuitiva e responsiva |
| **Manutenibilità** | Il codice deve essere leggibile e il repository attivo |

---

## Dopo l'Approvazione

### Aggiornamento del `mensadata.json`

Una volta ricevuto l'ID assegnato:

1. Aggiorna il file `mensadata.json` nel tuo repository:
   ```json
   {
     "id": "[ID_ASSEGNATO_DAL_TEAM]",
     "name": "Nome Addon",
     "description": "Descrizione",
     "icon": "https://...",
     "version": "1.0.0",
     "permissions": []
   }
   ```

2. Assicurati che il file sia sempre raggiungibile al suo URL pubblico

3. Implementa gli endpoint di verifica firma:
   - `GET /api/cs/verify-signature/:id` - verifica la firma dell'addon
   - `GET /api/cs/keys/:id` - restituisce la chiave pubblica per la verifica

### Aggiornamenti Successivi

Per apportare aggiornamenti all'addon già approvato:

1. **Aggiornamento minore** (bug fix, miglioramenti UI):
   - Aggiorna la versione in `mensadata.json`
   - Notifica il team Mensa Italia aprendo una nuova issue con titolo `Addon update: [Nome Addon] - v[Versione]`
   - L'update verrà automaticamente rilevato dalla app

2. **Cambio di funzionalità significative**:
   - Apri una nuova submission issue
   - Fornisci dettagli dei cambiamenti
   - Attendi l'approvazione prima di deploiare

3. **Se non riesci a contattare il team**:
   - Usa il canale issues sul repository principale di Mensa Italia
   - Rimani disponibile per chiarimenti durante la review

### Supporto Continuo

- **Segnalazione bug:** Apri una issue sul tuo repository personale e notifica il team Mensa Italia
- **Richieste di modifica app:** Usa il repository [Mensa-Italia/mensa_app_addon](https://github.com/Mensa-Italia/mensa_app_addon) per comunicare con il team
- **Domande tecniche:** Consulta la [documentazione tecnica dell'addon](Addon-Guidelines.md)

---

## Riferimenti Utili

- [Addon Guidelines](Addon-Guidelines.md) - Regole tecniche di implementazione
- [Mensa Server Hosting](Mensa-Server-Hosting.md) - Come deployare su server Mensa
- [Repository principale](https://github.com/Mensa-Italia/mensa_app_addon) - Dove aprire le submission
- [Esempio di addon](https://github.com/Mensa-Italia/mensa_app_addon) - Addon di riferimento con `mensadata.json` live
