# AED3 — Sistema di Prototipazione

Questo progetto permette di creare **prototipi HTML interattivi** fedeli al design system della piattaforma AED3 (Applicativo Processo Penale), usando GitHub Copilot in VS Code.

I prototipi servono per visualizzare e validare nuove funzionalità o modifiche **prima** di scriverle in Blazor.

---

## Prerequisiti

- **VS Code** con l'estensione **GitHub Copilot** (Chat) attiva
- Accesso alla piattaforma AED3 di sviluppo (credenziali SSO) — necessario solo se si parte da una pagina live

---

## Come avviare il workflow

Ci sono **due modi** per creare un prototipo. Scegli quello più adatto a te.

### Modo 1 — Flusso guidato con l'Agent (consigliato per chi inizia)

L'agent **prototype-builder** ti guida passo-passo con domande chiare.

1. Apri la **Chat di Copilot** in VS Code (icona nella barra laterale, oppure `Ctrl+Shift+I`)
2. Nella casella di testo della chat, seleziona l'agent **@prototype-builder** dal menu a tendina degli agent (oppure digita `@prototype-builder` seguito dalla tua richiesta)
3. Scrivi in linguaggio naturale cosa vuoi prototipare, ad esempio:

   > @prototype-builder Vorrei creare una nuova pagina per gestire le udienze con una griglia filtrabile e un pulsante per creare nuove udienze

4. L'agent ti guiderà attraverso 5 fasi:
   - **📸 Acquisisci** — cattura una pagina AED3 esistente come riferimento (opzionale)
   - **📝 Descrivi** — ti fa domande per capire cosa serve
   - **🔨 Genera** — crea il prototipo HTML
   - **✅ Verifica** — lo apre nel browser per farti vedere il risultato
   - **🔄 Converti** — se approvato, genera lo scaffolding Blazor

### Modo 2 — Comandi singoli (per chi sa cosa vuole)

I prompt sono comandi rapidi che puoi invocare nella chat di Copilot. Per usarli:

1. Apri la **Chat di Copilot** (`Ctrl+Shift+I`)
2. Digita `/` nella casella di testo — appare la lista dei prompt disponibili
3. Seleziona il prompt desiderato e segui le istruzioni

| Comando | Quando usarlo | Esempio |
|---------|--------------|---------|
| `/scan-page` | Catturare una pagina AED3 live dal browser come punto di partenza | `/scan-page` → ti chiederà la URL |
| `/generate-prototype` | Creare un nuovo prototipo da una descrizione | `/generate-prototype Una lista fascicoli con filtri` |
| `/refine-prototype` | Modificare un prototipo esistente | `/refine-prototype Aggiungi una colonna "Stato" alla griglia` |
| `/convert-to-blazor` | Convertire un prototipo approvato in componenti Blazor | `/convert-to-blazor prototypes/udienze/` |

**Flusso tipico con i comandi:**
1. `/scan-page` → cattura la pagina di partenza
2. `/generate-prototype` → genera il prototipo
3. Apri il file HTML nel browser per verificarlo
4. `/refine-prototype` → itera fino al risultato desiderato
5. `/convert-to-blazor` → genera lo scaffolding Blazor

---

## Come visualizzare un prototipo

I prototipi sono file HTML statici. Per visualizzarli:

1. Nel pannello **Explorer** di VS Code, naviga dentro `prototypes/[nome-prototipo]/`
2. Fai **click destro** su `index.html`
3. Seleziona **"Open with Live Server"** (se hai l'estensione Live Server) oppure **"Reveal in File Explorer"** e apri il file nel browser

Per vedere l'esempio incluso: apri `prototypes/_example/index.html`.

---

## Struttura del progetto

```
Prototipi AED3/
├── assets/css/              → CSS del design system AED3 (non modificare)
├── templates/               → Template HTML di riferimento per i vari tipi di pagina
│   ├── base-prototype.html  → Pagina base (header + sidebar + breadcrumb + contenuto)
│   ├── page-layout.html     → Pagina con form
│   ├── grid-page-layout.html→ Pagina con griglia dati e paginazione
│   └── dialog-layout.html   → Dialog modale (snippet da inserire in una pagina)
├── prototypes/              → Prototipi generati (ogni prototipo in una sottocartella)
│   └── _example/            → Prototipo di esempio funzionante (home page)
└── .github/                 → Configurazione Copilot (instructions, prompts, agent)
```

### Cosa contiene ogni cartella

- **`assets/css/`**: Il CSS consolidato che replica fedelmente gli stili della piattaforma AED3. Ogni prototipo lo referenzia automaticamente. **Non va modificato manualmente** — viene aggiornato quando si catturano nuovi stili dalla piattaforma live.

- **`templates/`**: Modelli HTML che mostrano la struttura corretta per ogni tipo di pagina. L'agent e i prompt li usano come riferimento. Puoi anche copiarli manualmente come punto di partenza.

- **`prototypes/`**: Qui vengono salvati i prototipi generati, ognuno nella propria sottocartella con un `index.html` e un `README.md`.

---

## Note tecniche

- Il CSS usa le stesse variabili e classi della piattaforma AED3 (`r-*`, `k-*`, `mud-*`, Bootstrap)
- Le interazioni base (tab, dialog, dropdown, switch) funzionano con JavaScript vanilla
- I dati sono mock realistici per il dominio penale (RGNR, RG, nomi italiani, articoli c.p.)
- Il layout desktop mostra il menu di navigazione come colonna fissa a sinistra (su mobile diventa hamburger)
