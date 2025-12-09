# Prompt per Claude Code: Creazione Template n8n - AI Article Generator

## Obiettivo
Crea un template n8n in formato JSON che implementi un workflow completo per la generazione automatica di articoli usando AI e la pubblicazione su WordPress.

## Specifiche Tecniche n8n

### Struttura Base del JSON
Il template deve seguire questa struttura:
```json
{
  "name": "AI Article Generator",
  "nodes": [...],
  "connections": {...},
  "active": false,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "...",
  "meta": {
    "instanceId": "..."
  },
  "tags": []
}
```

### Formato Nodi n8n
Ogni nodo deve avere questa struttura:
```json
{
  "parameters": {...},
  "id": "uuid-univoco",
  "name": "Nome Nodo",
  "type": "n8n-nodes-base.tipoNodo",
  "typeVersion": 1,
  "position": [x, y],
  "credentials": {...}
}
```

## Workflow da Implementare

### Step 1: Trigger Manuale o Schedulato
- **Nodo**: `n8n-nodes-base.manualTrigger` o `n8n-nodes-base.scheduleTrigger`
- Permette di avviare il workflow manualmente o su schedule (es. ogni giorno alle 9:00)

### Step 2: Input Dati Articolo
- **Nodo**: `n8n-nodes-base.set` o `n8n-nodes-base.code`
- Definisce i parametri dell'articolo:
  - `topic`: Argomento dell'articolo
  - `keywords`: Parole chiave SEO (array)
  - `tone`: Tono di scrittura (professionale, informale, tecnico)
  - `wordCount`: Lunghezza target (es. 1500 parole)
  - `language`: Lingua (italiano di default)
  - `category`: Categoria WordPress
  - `status`: Stato pubblicazione (draft/publish)

### Step 3: Generazione Outline con AI
- **Nodo**: `@n8n/n8n-nodes-langchain.openAi` o `n8n-nodes-base.httpRequest` verso OpenAI API
- **Prompt per l'outline**:
```
Sei un esperto copywriter SEO. Crea un outline dettagliato per un articolo su: {{$json.topic}}

Keywords da includere: {{$json.keywords}}
Tono: {{$json.tone}}
Lunghezza target: {{$json.wordCount}} parole

Genera:
1. Titolo SEO ottimizzato (max 60 caratteri)
2. Meta description (max 155 caratteri)
3. H2 e H3 della struttura dell'articolo
4. Punti chiave per ogni sezione

Rispondi in formato JSON strutturato.
```

### Step 4: Generazione Contenuto Completo
- **Nodo**: `@n8n/n8n-nodes-langchain.openAi` o HTTP Request
- **Prompt per il contenuto**:
```
Basandoti su questo outline:
{{$json.outline}}

Scrivi l'articolo completo in {{$json.language}}.

Requisiti:
- Usa il tono {{$json.tone}}
- Integra naturalmente le keywords: {{$json.keywords}}
- Formatta con HTML (h2, h3, p, ul, li, strong, em)
- Includi una introduzione coinvolgente
- Aggiungi una conclusione con call-to-action
- Lunghezza: circa {{$json.wordCount}} parole

Output in HTML pronto per WordPress.
```

### Step 5: Generazione Immagine Featured (Opzionale)
- **Nodo**: HTTP Request verso DALL-E API o altro servizio
- Genera un'immagine basata sul titolo/topic dell'articolo

### Step 6: Upload Immagine su WordPress
- **Nodo**: `n8n-nodes-base.httpRequest`
- **Metodo**: POST
- **URL**: `{{$credentials.wordpressUrl}}/wp-json/wp/v2/media`
- **Headers**:
  - `Content-Disposition: attachment; filename="featured-image.png"`
  - `Content-Type: image/png`
- **Authentication**: Basic Auth con Application Password WordPress

### Step 7: Pubblicazione su WordPress
- **Nodo**: `n8n-nodes-base.wordpress` o `n8n-nodes-base.httpRequest`
- **Metodo**: POST
- **URL**: `{{$credentials.wordpressUrl}}/wp-json/wp/v2/posts`
- **Body**:
```json
{
  "title": "{{$json.title}}",
  "content": "{{$json.content}}",
  "excerpt": "{{$json.metaDescription}}",
  "status": "{{$json.status}}",
  "categories": [{{$json.categoryId}}],
  "featured_media": {{$json.mediaId}},
  "meta": {
    "_yoast_wpseo_metadesc": "{{$json.metaDescription}}",
    "_yoast_wpseo_focuskw": "{{$json.keywords[0]}}"
  }
}
```

### Step 8: Notifica Completamento
- **Nodo**: `n8n-nodes-base.slack` o `n8n-nodes-base.emailSend` o `n8n-nodes-base.set`
- Invia notifica con:
  - Link all'articolo pubblicato
  - Titolo
  - Status
  - Eventuali errori

## Connessioni tra Nodi

Le connessioni devono seguire questo formato:
```json
{
  "connections": {
    "Manual Trigger": {
      "main": [[{"node": "Set Article Parameters", "type": "main", "index": 0}]]
    },
    "Set Article Parameters": {
      "main": [[{"node": "Generate Outline", "type": "main", "index": 0}]]
    },
    ...
  }
}
```

## Credenziali Richieste

Il template deve referenziare queste credenziali (da configurare in n8n):
1. **OpenAI API**: `openAiApi`
2. **WordPress**: `wordpressApi` (URL + Application Password)
3. **Slack/Email** (opzionale): per notifiche

## Gestione Errori

Aggiungi nodi di error handling:
- **Nodo**: `n8n-nodes-base.errorTrigger` collegato al workflow
- Cattura errori e invia notifica
- Usa `n8n-nodes-base.if` per verificare risposte API

## Posizionamento Nodi

Usa coordinate che rendano il workflow leggibile:
- Trigger: [250, 300]
- Ogni nodo successivo: +250 sull'asse X
- Nodi paralleli: stesso X, Y diverso (+/- 150)

## Output Richiesto

Genera il file JSON completo `n8n-ai-article-workflow.json` che includa:
1. Tutti i nodi descritti sopra
2. Connessioni corrette tra i nodi
3. Parametri preconfigurati con placeholder per le variabili
4. Commenti/note nei nodi per guidare l'utente
5. Settings ottimizzati per il workflow

## Esempio di Nodo OpenAI (HTTP Request)

```json
{
  "parameters": {
    "method": "POST",
    "url": "https://api.openai.com/v1/chat/completions",
    "authentication": "genericCredentialType",
    "genericAuthType": "httpHeaderAuth",
    "sendHeaders": true,
    "headerParameters": {
      "parameters": [
        {
          "name": "Content-Type",
          "value": "application/json"
        }
      ]
    },
    "sendBody": true,
    "specifyBody": "json",
    "jsonBody": "={{ JSON.stringify({ model: 'gpt-4', messages: [{ role: 'system', content: 'Sei un esperto copywriter SEO italiano.' }, { role: 'user', content: $json.prompt }], temperature: 0.7 }) }}"
  },
  "id": "uuid-here",
  "name": "OpenAI - Generate Content",
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4.1,
  "position": [750, 300],
  "credentials": {
    "httpHeaderAuth": {
      "id": "openai-cred-id",
      "name": "OpenAI API Key"
    }
  }
}
```

## Esempio di Nodo WordPress

```json
{
  "parameters": {
    "method": "POST",
    "url": "={{$credentials.wordpress.url}}/wp-json/wp/v2/posts",
    "authentication": "genericCredentialType",
    "genericAuthType": "httpBasicAuth",
    "sendBody": true,
    "specifyBody": "json",
    "jsonBody": "={{ JSON.stringify({ title: $json.title, content: $json.content, status: $json.status, excerpt: $json.metaDescription }) }}"
  },
  "id": "uuid-here",
  "name": "WordPress - Publish Article",
  "type": "n8n-nodes-base.httpRequest",
  "typeVersion": 4.1,
  "position": [1250, 300],
  "credentials": {
    "httpBasicAuth": {
      "id": "wp-cred-id",
      "name": "WordPress Credentials"
    }
  }
}
```

## Note Importanti

1. **UUID**: Genera UUID univoci per ogni nodo (formato: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx)
2. **Versioni**: Usa le versioni più recenti dei nodi (typeVersion)
3. **Expressions**: Le espressioni n8n usano `={{ }}` per il codice JavaScript
4. **JSON Escape**: Assicurati che le stringhe JSON siano correttamente escaped
5. **Credentials**: I riferimenti alle credenziali sono placeholder - l'utente dovrà configurarli

---

## Istruzioni per l'Uso del Template

Dopo aver generato il JSON:
1. Importare in n8n tramite "Import from File"
2. Configurare le credenziali:
   - OpenAI API Key
   - WordPress URL + Application Password
3. Testare con "Execute Workflow"
4. Attivare per esecuzione automatica (se schedulato)
