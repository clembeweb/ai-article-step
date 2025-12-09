# AI Article Generator - n8n Workflow Template

Template n8n per la generazione automatica di articoli con AI e pubblicazione su WordPress.

## Funzionalita

- Generazione outline articolo con GPT-4o
- Scrittura contenuto completo ottimizzato SEO
- Formattazione HTML automatica
- Pubblicazione diretta su WordPress via REST API
- Supporto per draft e pubblicazione immediata

## Workflow Steps

```
Manual Trigger -> Set Parameters -> Generate Outline -> Parse -> Generate Article -> Parse -> Publish to WP -> Report
```

## Requisiti

### Credenziali da Configurare

1. **OpenAI API Key**
   - Tipo: HTTP Header Auth
   - Header Name: `Authorization`
   - Header Value: `Bearer sk-your-api-key`

2. **WordPress Application Password**
   - Tipo: HTTP Basic Auth
   - Username: il tuo username WordPress
   - Password: Application Password generata da WP Admin > Users > Application Passwords

## Installazione

1. Apri n8n
2. Vai su "Workflows" > "Import from File"
3. Seleziona `n8n-ai-article-workflow.json`
4. Configura le credenziali:
   - Clicca su ogni nodo OpenAI e WordPress
   - Seleziona o crea le credenziali necessarie
5. Modifica i parametri nel nodo "Set Article Parameters":
   - `topic`: argomento dell'articolo
   - `keywords`: parole chiave SEO
   - `wordpressUrl`: URL del tuo sito WordPress
6. Esegui il workflow con "Execute Workflow"

## Parametri Configurabili

| Parametro | Descrizione | Default |
|-----------|-------------|---------|
| `topic` | Argomento dell'articolo | - |
| `keywords` | Array di keywords SEO | - |
| `tone` | Tono di scrittura | professionale |
| `wordCount` | Lunghezza target | 1500 |
| `language` | Lingua output | italiano |
| `wpCategoryId` | ID categoria WordPress | 1 |
| `publishStatus` | draft / publish | draft |
| `wordpressUrl` | URL sito WordPress | - |

## Personalizzazione

### Modificare i Prompt AI

I prompt sono nei nodi:
- `OpenAI - Generate Outline`: genera la struttura
- `OpenAI - Generate Full Article`: scrive il contenuto

### Aggiungere Immagine Featured

Per aggiungere generazione immagini con DALL-E:
1. Aggiungi un nodo HTTP Request dopo "Parse Article Content"
2. Configura per chiamare l'API DALL-E
3. Aggiungi upload immagine su WordPress Media
4. Collega il media ID al post

## Troubleshooting

### Errore 401 WordPress
- Verifica che l'Application Password sia corretta
- Assicurati che l'URL sia HTTPS
- Controlla che l'utente abbia permessi di pubblicazione

### Errore OpenAI
- Verifica il saldo crediti API
- Controlla che la API key sia valida
- Riduci `max_tokens` se superi i limiti

## Files

- `n8n-ai-article-workflow.json` - Template n8n importabile
- `PROMPT_N8N_TEMPLATE.md` - Documentazione prompt per Claude Code

## License

MIT
