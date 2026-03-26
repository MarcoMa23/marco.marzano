---
description: "Acquisire una pagina AED3 dal browser integrato come punto di partenza per la prototipazione. Cattura DOM, screenshot e stili computati."
agent: "agent"
tools: [read, edit, search, web, execute,browser,agent,todo]
---

# Scansione Pagina AED3

Acquisisci una pagina dalla piattaforma AED3 tramite il browser integrato per usarla come base per un prototipo.

## Istruzioni per l'agente

### Step 1 — Verifica browser
Controlla che il browser integrato sia aperto. Se non lo è, usa `#tool:open_browser_page` per aprirlo.

### Step 2 — Chiedi la URL
Chiedi all'utente:
> **Qual è la URL della pagina AED3 da acquisire?**
> Se non sei ancora loggato nel browser, naviga prima alla pagina di login e autenticati.

### Step 3 — Naviga alla pagina
Usa `#tool:navigate_page` per navigare alla URL fornita dall'utente.

### Step 4 — Cattura screenshot
Usa `#tool:screenshot_page` per catturare l'aspetto visivo della pagina.

### Step 5 — Estrai il DOM
Usa `#tool:read_page` per leggere il contenuto renderizzato della pagina. Analizza il DOM identificando:
- Struttura del layout (header, breadcrumb, titolo, sezioni, contenuto)
- Componenti UI utilizzati (griglia, form, pulsanti, tab, dialog)
- Classi CSS presenti (r-*, k-*, mud-*, Bootstrap)
- Testi e labels visibili
- Dati mostrati (nomi, date, stati, riferimenti)

### Step 6 — Estrai stili computati
Usa `#tool:run_playwright_code` per eseguire questo script sulla pagina:

```javascript
// Estrai stili computati degli elementi principali
const selectors = [
  '.page-layout-main', '.page-container', '.k-grid', '.k-form-field',
  '.mud-chip', '.aed-alert', '.k-button', '.k-textbox', '.k-tabstrip',
  '[class*="r-bg-"]', '[class*="r-text-"]', '.mud-dialog', '.k-toolbar'
];
const results = [];
selectors.forEach(sel => {
  const els = document.querySelectorAll(sel);
  els.forEach((el, i) => {
    if (i > 2) return; // Max 3 per selettore
    const cs = window.getComputedStyle(el);
    results.push({
      selector: sel,
      classes: el.className,
      styles: {
        color: cs.color, backgroundColor: cs.backgroundColor,
        fontSize: cs.fontSize, fontWeight: cs.fontWeight, fontFamily: cs.fontFamily,
        padding: cs.padding, margin: cs.margin, gap: cs.gap,
        borderRadius: cs.borderRadius, border: cs.border,
        boxShadow: cs.boxShadow, display: cs.display,
        gridTemplateColumns: cs.gridTemplateColumns
      }
    });
  });
});
JSON.stringify(results, null, 2);
```

### Step 7 — Genera il report

Produci un report strutturato con:

```markdown
## Report Scansione Pagina

**URL**: [url della pagina]
**Data scansione**: [data]

### Layout Identificato
- Tipo: [FullPage / Grid / Form / Dialog / Wizard]
- Struttura: [descrizione delle sezioni]

### Componenti Trovati
| Componente | Quantità | Note |
|-----------|----------|------|
| [nome] | [n] | [dettagli] |

### Classi CSS Utilizzate
- Restyle (r-*): [lista]
- Kendo (k-*): [lista]
- MudBlazor (mud-*): [lista]
- Bootstrap: [lista]

### Stili Computati Estratti
[CSS catturato dal browser — da usare nel prototipo come complemento alla knowledge base]

### Dati di Esempio
[Dati visibili nella pagina da usare come mock]

### Suggerimenti per il Prototipo
- [cosa replicare fedelmente]
- [cosa adattare o semplificare]
- [eventuali gap nel design system]
```

Salva il report come `prototypes/[nome-pagina]/scan-report.md`.
