---
description: "Modificare e raffinare un prototipo HTML esistente mantenendo la fedeltà al design system AED3."
agent: "agent"
tools: [read, edit, search, web, execute,browser,agent,todo]
argument-hint: "Descrivi le modifiche da apportare al prototipo..."
---

# Raffina Prototipo — AED3

Modifica un prototipo HTML esistente in base al feedback dell'utente.

## Istruzioni per l'agente

### Step 1 — Identifica il prototipo
Se non specificato, chiedi:
> **Quale prototipo vuoi modificare?**
> Indica il percorso (es. `prototypes/elenco-fascicoli/`) o il nome.

Leggi i file HTML del prototipo.

### Step 2 — Raccogli il feedback
Chiedi all'utente di descrivere le modifiche:
> **Cosa vuoi cambiare?**
> Puoi descrivere liberamente, ad esempio:
> - "Aggiungi una colonna 'Data Creazione' alla griglia"
> - "Sposta il pulsante 'Nuovo' a destra"
> - "Aggiungi un pannello laterale per i dettagli"
> - "Cambia il colore dello stato 'In Bozza' in verde"
>
> Se vuoi, apri il prototipo nel browser e indica visivamente cosa cambiare.

### Step 3 — Visualizza lo stato attuale (opzionale)
Se utile, usa il browser tool per:
1. `#tool:navigate_page` → apri il prototipo nel browser
2. `#tool:screenshot_page` → cattura lo stato attuale
3. Mostra all'utente per confermare le aree da modificare

### Step 4 — Applica le modifiche
Modifica i file HTML rispettando le regole:
- Usare solo classi CSS del design system (r-*, k-*, mud-*, Bootstrap)
- Mantenere la struttura DOM coerente con i componenti AED3
- Aggiornare il JavaScript se necessario per nuove interazioni
- Aggiornare il README.md se il flusso è cambiato

### Step 5 — Verifica
Usa il browser tool per verificare le modifiche:
1. `#tool:navigate_page` → ricarica il prototipo
2. `#tool:screenshot_page` → cattura il nuovo rendering
3. Presenta il risultato all'utente

### Step 6 — Itera
Ripeti il ciclo feedback → modifica → verifica fino a quando l'utente è soddisfatto.

## Regole
- Non rompere funzionalità esistenti quando si aggiungono modifiche
- Non cambiare il CSS base del progetto — solo il CSS del prototipo specifico
- Segnalare se una modifica richiesta non è possibile con il design system attuale (gap)
