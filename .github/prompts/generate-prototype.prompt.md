---
description: "Generare un nuovo prototipo HTML interattivo fedele al design system AED3 partendo da una descrizione o da un report di scansione."
agent: "agent"
tools: [read, edit, search, web, execute,browser,agent,todo]
argument-hint: "Descrivi il flusso o la pagina da prototipare..."
---

# Genera Prototipo HTML — AED3

Genera un prototipo HTML interattivo fedele al design system AED3.

## Istruzioni per l'agente

### Step 1 — Raccogli i requisiti
Se non è già presente un report di scansione (`scan-report.md`), chiedi all'utente:

> **Descrivi la pagina o il flusso che vuoi prototipare.**
> Ad esempio:
> - "Una pagina con la lista dei fascicoli con filtri per data e stato"
> - "Un wizard a 3 step per la creazione di un nuovo atto"
> - "Una modifica alla pagina delle udienze con un nuovo pannello laterale"
>
> Se parti da una pagina esistente, indica il nome del report di scansione.

### Step 2 — Carica la Knowledge Base
Leggi i file di istruzioni per avere il contesto completo:
- [ui-kit-components.instructions.md](../instructions/ui-kit-components.instructions.md) — componenti HTML disponibili
- [css-design-tokens.instructions.md](../instructions/css-design-tokens.instructions.md) — variabili CSS e classi utility
- [layout-patterns.instructions.md](../instructions/layout-patterns.instructions.md) — template di layout
- [prototyping-guidelines.instructions.md](../instructions/prototyping-guidelines.instructions.md) — regole operative

Se c'è un report di scansione, integra gli **stili computati estratti** dal browser con la knowledge base CSS.

### Step 3 — Definisci la struttura
Identifica:
1. **Layout**: quale pattern usare (Full Page, Grid, Form, Dialog, Wizard, Master-Detail)
2. **Componenti**: quali componenti servono (input, grid, button, alert, tab...)
3. **Flusso**: quante pagine servono, come si naviga tra di esse
4. **Dati mock**: quali dati realistici usare per il dominio giudiziario

Presenta il piano all'utente prima di generare:
> **Piano prototipo:**
> - Layout: [tipo]
> - Pagine: [lista]
> - Componenti: [lista]
> - Flusso: [descrizione navigazione]

### Step 4 — Genera i file
Crea la cartella `prototypes/[nome-prototipo]/` con:

1. **index.html** — Pagina principale con:
   - `<!DOCTYPE html>` + `<html lang="it">`
   - Link al CSS base: `../../assets/css/aed3-prototype.css`
   - Link a Material Icons
   - Header globale AED3
   - Contenuto della pagina con il layout scelto
   - JavaScript minimale per le interazioni (toggle, navigazione, dialog)

2. **Eventuali pagine aggiuntive** (page-2.html, etc.) per flussi multi-pagina

3. **styles.css** — CSS aggiuntivo se ci sono stili catturati dal browser o necessità specifiche

4. **README.md** — Con:
   - Descrizione del prototipo
   - Come navigare il flusso (quale pagina aprire, dove cliccare)
   - Elenco componenti Blazor equivalenti (per futura conversione)
   - Note e limitazioni

### Step 5 — Verifica nel browser
Usa il browser tool per verificare il prototipo:
1. `#tool:navigate_page` → apri `index.html` nel browser integrato
2. `#tool:screenshot_page` → cattura il rendering
3. Confronta con la pagina originale (se disponibile)
4. Segnala eventuali discrepanze all'utente

### Step 6 — Itera
Se l'utente chiede modifiche, applica le correzioni e ripeti la verifica.

## Regole Fondamentali
- **Solo classi CSS del progetto** (r-*, k-*, mud-*, Bootstrap) — mai inventare classi custom
- **Colori via CSS variables** — mai hex diretti
- **Dati mock realistici** — nomi italiani, numeri RGNR/RG, date, stati procedimentali
- **CSS ibrido** — knowledge base + stili catturati dal browser
- **JavaScript vanilla** — nessun framework, solo interazioni base
