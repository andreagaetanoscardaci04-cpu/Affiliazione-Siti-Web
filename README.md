# Programma Affiliati — Andrea Scardaci

Landing page per il programma di affiliazione (€100 per cliente segnalato).
Sito gemello del portfolio principale: stessa identità visiva, layout indipendente.

## Struttura

Single file: `index.html` (HTML + CSS + JS inline, nessuna dipendenza da build).
Font caricati da Google Fonts: Fraunces (display) + Geist (body).

## Avvio locale

```bash
python3 -m http.server 8000
# apri http://localhost:8000
```

## Design tokens

Definiti in `:root` dentro `index.html`:

| Token | Valore | Uso |
|---|---|---|
| `--bg` | `#0a0e0c` | sfondo principale |
| `--surface` | `#12160f` | superfici elevate |
| `--accent` | `#22c55e` | verde accento |
| `--accent-soft` | `#dcfce7` | accento chiaro |
| `--paper` | `#faf9f6` | sezione chiara "Per chi" |
| `--glass` | `rgba(255,255,255,.04)` | card glassmorphism |

Heading: Fraunces 500. Body: Geist 300.

## Da completare

Il form è attualmente solo front-end: `onsubmit` viene bloccato e il bottone
cambia testo. Va collegato a un backend o a un servizio esterno
(Formspree, Vercel serverless function, ecc.).

Tre punti ancora aperti, segnalati nel blocco tratteggiato sotto le FAQ
(sezione "Da definire" in `index.html`):

1. Tracciamento segnalazioni — codice affiliato o solo form?
2. Timing pagamento €100 — al primo pagamento del cliente o a progetto consegnato?
3. Valore minimo di progetto per qualificare la segnalazione?

Una volta decisi, sposta le risposte nelle FAQ ed elimina il blocco `.open-q`.

## Deploy

Vercel: `vercel --prod` dalla root della cartella. Nessuna configurazione
necessaria, è un sito statico.
