# Hosting del Mensa Server

## Stato attuale

> **Avviso**: Il **Mensa Server non è ancora disponibile**. Questa documentazione descrive le regole e i requisiti per quando il servizio sarà lanciato.
>
> **Fino alla disponibilità**, è necessario hostare autonomamente il tuo addon su infrastrutture alternative come GitHub Pages, Vercel, Netlify o su un server proprio.

## Obiettivo del Mensa Server

Il Mensa Server è un'infrastruttura condivisa fornita da Mensa Italia che consente ai developer senza infrastruttura propria di pubblicare i propri addon gratuitamente. I principali vantaggi sono:

- **Nessun costo**: Hosting gratuito per addon qualificati
- **Dominio unificato**: Il tuo addon verrà ospitato con un URL coerente con la piattaforma Mensa
- **Semplicità di deployment**: Utilizzo di container Docker per semplificare il processo di pubblicazione

## Regole previste per il Mensa Server

Se intendi utilizzare il Mensa Server per hostare il tuo addon, dovrai rispettare le seguenti regole:

| Regola | Descrizione |
|--------|-------------|
| **Database** | Usa **SQLite** se il tuo addon richiede un database. Non sono consentiti Postgres, MySQL condiviso o altri sistemi di database complessi. |
| **Uso del server** | Il server è esclusivamente per hostare il tuo addon. Non sono consentiti altri usi. |
| **Efficienza delle risorse** | Utilizza soluzioni leggere che non consumano molte risorse. Evita servizi pesanti, processi long-running intensivi, cron job dispendiosi. |
| **Docker-ready** | L'addon deve essere pronto per il deployment tramite container Docker per garantire una distribuzione agevole e coerente. |
| **Singolo container** | L'addon deve consistere in una **singola immagine Docker**. Non supportiamo stack multi-container (es. docker-compose con database separato, cache layer, ecc.). |

## Come preparare l'addon per il Mensa Server

### Step 1: Creare un Dockerfile

Il Dockerfile deve essere minimale e conforme ai requisiti. Di seguito sono riportati due pattern comuni:

#### Pattern 1: Addon statico (React, Vue, Vite, ecc.)

Per addon che producono un bundle statico (HTML, CSS, JavaScript):

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### Pattern 2: Addon con backend Node.js + SQLite

Per addon che richiedono un server backend e persistenza dati:

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
VOLUME ["/data"]
ENV DB_PATH=/data/addon.db
EXPOSE 3000
CMD ["node", "server.js"]
```

### Step 2: Configurare la porta

- L'addon deve esporre la porta HTTP sulla porta **80** (pattern 1) oppure su una porta configurabile tramite variabile d'ambiente **`$PORT`** (pattern 2)
- La porta deve essere dichiarata nel Dockerfile con `EXPOSE`

### Step 3: Gestire i dati persistenti

Se il tuo addon utilizza SQLite:

- Scrivi i dati nel percorso `/data`
- Usa `VOLUME ["/data"]` nel Dockerfile per dichiarare il volume persistente
- Configura il percorso del database tramite variabile d'ambiente (es. `DB_PATH=/data/addon.db`)

### Step 4: Configurare GitHub Actions per il push su GitHub Container Registry

Crea un workflow GitHub Actions che compila l'immagine Docker e la pubblica su ghcr.io (GitHub Container Registry):

```yaml
name: Build and Push Docker Image

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Assicurati che:
- Il workflow sia inserito in `.github/workflows/docker.yml` (o con un nome simile)
- Il token `secrets.GITHUB_TOKEN` è disponibile (GitHub lo fornisce automaticamente)
- La visibilità dell'immagine su ghcr.io sia pubblica (modificabile nelle impostazioni del package)

## Risorse limitate

Il Mensa Server ha risorse limitate. I seguenti limiti guideranno il design dell'addon:

- **Memoria**: < 128 MB per container
- **CPU**: Quota frazionale (condivisa con altri addon)
- **Storage**: Solo per SQLite in `/data`; niente file temporanei di grandi dimensioni
- **Processi**: Niente worker long-running, niente infinite loop
- **Cron/Scheduler**: Niente cron job intensivi o frequenti

**Linee guida pratiche**:
- Mantieni il bundle statico < 5 MB
- Se usi Node.js, usa immagini alpine (es. `node:20-alpine`)
- Minimizza il numero di dipendenze npm
- Implementa timeout per le richieste HTTP
- Evita query database complesse; usa indici dove necessario

## Submission del Mensa Server

Quando l'addon è pronto e il Mensa Server sarà disponibile, segui questi step per la submission:

1. **Pubblica il Dockerfile** nel tuo repository GitHub
2. **Configura il workflow GitHub Actions** per compilare e pushare l'immagine su ghcr.io
3. **Verifica la build**: Assicurati che il workflow generi correttamente l'immagine
4. **Crea un issue di submission** in questo repository con il titolo `Addon submission: [Nome dell'Addon]`
5. **Fornisci i dettagli del deployment**:
   - Link al repository GitHub
   - URL dell'immagine Docker su ghcr.io (es. `ghcr.io/username/addon-name:latest`)
   - Eventuali **variabili d'ambiente** richieste (es. `DB_PATH`, `API_KEY`, ecc.)
   - **Endpoint di healthcheck** (opzionale, se esposto; es. `GET /health`)
   - Requisiti di porta (se diverso da 80)

Esempio di issue description:

```
## Addon Details
- **Repository**: https://github.com/username/my-addon
- **Docker Image**: ghcr.io/username/my-addon:latest
- **Environment Variables**: 
  - `DB_PATH=/data/addon.db` (default, per SQLite)
  - `LOG_LEVEL=info` (default)
- **Health Check**: GET /health (returns 200 if ready)
- **Port**: 3000 (variabile tramite $PORT)
```

## Alternative se il Mensa Server non è disponibile

Fino al lancio del Mensa Server, puoi hostare l'addon su servizi alternativi:

### GitHub Pages
Ideale per addon statici (React, Vue, Vite, Hugo, ecc.):
- Hosting gratuito e illimitato
- Deploy automatico da GitHub
- HTTPS incluso
- Limitazione: solo contenuto statico

### Vercel
Supporta sia addon statici che backend:
- Free tier generoso
- Deploy da GitHub automatico
- Supporta Node.js, Python, ecc.
- HTTPS incluso

### Netlify
Alternativa a Vercel con funzionalità simili:
- Free tier con 125k richieste/mese
- Deploy continuo da GitHub
- Serverless Functions incluse
- HTTPS incluso

Per ulteriori dettagli su questi servizi, consulta la wiki di Deployment.

## Checklist di preparazione

Prima di sottomettere il tuo addon per il Mensa Server:

- [ ] L'addon è una webapp funzionante
- [ ] Dispone di un file `mensadata.json` alla radice
- [ ] Ha un pulsante "Close" che reindirizza a `https://svc.mensa.it/goback`
- [ ] È responsive e funziona su qualsiasi dimensione dello schermo
- [ ] Non include tracking o analytics
- [ ] Non mostra annunci pubblicitari
- [ ] È open source con una licenza scelta
- [ ] È originale e non una copia
- [ ] Il Dockerfile è presente e minimale
- [ ] L'immagine Docker è < 500 MB
- [ ] Usa SQLite (se richiede un database)
- [ ] È configurato un workflow GitHub Actions che pubblica su ghcr.io
- [ ] La build GitHub Actions è successful
- [ ] L'immagine è accessibile e pubblica su ghcr.io
- [ ] Hai un piano di backup per l'hosting alternativo (GitHub Pages, Vercel, ecc.)
