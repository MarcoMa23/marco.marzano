---
description: "Linee guida operative per la generazione di prototipi HTML fedeli al design system AED3. Use when: creando un nuovo prototipo, valutando la qualità di un prototipo, risolvendo dubbi sullo stile."
applyTo: "prototypes/**/*.html"
---

# Prototyping Guidelines — AED3

Regole operative per generare prototipi HTML interattivi fedeli al design system AED3.

---

## 1. Principi Generali

### 1.1 Fedeltà al Design System
- Usare **SOLO** classi CSS del progetto: `r-*` (restyle), `k-*` (Kendo/Telerik), `mud-*` (MudBlazor), Bootstrap utilities
- **Mai inventare classi CSS custom** — se serve uno stile non presente nel design system, segnalarlo nel report come "gap"
- Consultare `css-design-tokens.instructions.md` per i colori e gli stili corretti

### 1.2 CSS Ibrido (Knowledge Base + Browser Scan)
I prototipi usano un approccio **CSS ibrido**:
1. **Base**: il file `assets/css/aed3-prototype.css` contiene le variabili, utility e classi fondamentali dalla knowledge base
2. **Live**: durante lo scan di una pagina con il browser tool, vengono estratti gli stili computati (computed CSS) dalla pagina live
3. **Merge**: il prototipo combina entrambe le fonti — usa la knowledge base come fondamenta e integra gli stili catturati dal browser per massima fedeltà

### 1.3 Struttura Output
Ogni prototipo viene salvato in una cartella dedicata dentro `prototypes/`:
```
prototypes/
  nome-prototipo/
    index.html          ← Pagina principale (o punto di ingresso del flusso)
    page-2.html         ← Eventuali pagine aggiuntive del flusso
    styles.css          ← CSS aggiuntivo specifico (stili catturati dal browser)
    README.md           ← Descrizione del prototipo e istruzioni
```

---

## 2. Regole HTML

### 2.1 Template Base
Ogni file HTML deve:
- Includere il CSS base: `<link rel="stylesheet" href="../../assets/css/aed3-prototype.css">`
- Includere Material Icons: `<link href="https://fonts.googleapis.com/icon?family=Material+Icons|Material+Icons+Outlined" rel="stylesheet">`
- Avere `<html lang="it">` e charset UTF-8
- Usare il font di sistema: `font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif`

### 2.2 Struttura Pagina
Seguire la struttura AED3 standard:
1. **Header globale** con gradiente, logo, navigazione, user menu
2. **Breadcrumb** con timestamp "Dati aggiornati al..."
3. **Titolo pagina** + sottotitolo + azioni header
4. **Contenuto** (form, griglia, dettaglio, wizard)

Vedi `layout-patterns.instructions.md` per i template completi.

### 2.3 Componenti
- Usare il markup HTML dei componenti come documentato in `ui-kit-components.instructions.md`
- Mantenere la struttura DOM quanto più vicina possibile al rendering reale di Blazor/Telerik/MudBlazor
- Includere gli attributi ARIA dove appropriato per accessibilità base

---

## 3. Regole CSS

### 3.1 Variabili CSS
- Usare le CSS custom properties per tutti i colori: `var(--primary-base)`, `var(--text-secondary)`, ecc.
- NON usare valori hex direttamente — sempre variabili CSS
- Eccezione: inline style per valori una tantum durante la fase di scan

### 3.2 Classi di Prefisso
| Prefisso | Libreria | Quando usare |
|----------|----------|-------------|
| `r-` | Restyle AED3 | Spacing, typography, colors, utilities |
| `k-` | Kendo/Telerik | Input, grid, pager, button, tab |
| `mud-` | MudBlazor | Dialog, overlay, chip, breadcrumb, progress |
| `d-`, `align-*`, `justify-*`, `flex-*` | Bootstrap 5 | Layout flexbox, visibility |

### 3.3 Stili Inline vs Classi
- **Preferire classi** esistenti rispetto a `style=""` inline
- Usare `style=""` solo per: dimensioni specifiche (width, height), gap custom, posizionamento
- Se un `style=""` è ricorrente, suggerire nel report che potrebbe servire una nuova classe utility

---

## 4. Regole Interattività (JavaScript)

### 4.1 Interazioni Necessarie
I prototipi devono simulare le interazioni chiave del flusso:
- **Toggle visibilità**: mostra/nascondi pannello filtri, accordion expand/collapse
- **Navigazione**: link tra pagine del flusso, tab switch
- **Dialog**: apertura/chiusura modali
- **Menu**: apertura/chiusura dropdown
- **Wizard**: navigazione tra step (avanti/indietro)
- **Selezione**: checkbox in griglia, selezione riga
- **PanelBar**: expand/collapse pannelli al click sull'header
- **Filter Drawer**: apertura/chiusura pannello filtri laterale
- **Toast/Snackbar**: feedback su azioni utente (salvataggio, errore, warning) usando la funzione `showToast(severity, title, message)`

### 4.2 JavaScript Minimale
- Usare JS vanilla (no framework)
- Preferire `onclick` inline per semplicità
- Pattern base per toggle: `element.style.display = element.style.display === 'none' ? 'block' : 'none'`
- Pattern base per tab switch: `classList.add('k-active')` / `classList.remove('k-active')`

### 4.3 Cosa NON simulare
- Chiamate API / fetch dati (usare dati mock statici)
- Validazione form complessa (solo indicazione visiva degli errori)
- Autenticazione/autorizzazione
- Logica di business

---

## 5. Dati Mock

### 5.1 Dominio Giudiziario
I dati mock devono essere realistici per il contesto della giustizia penale italiana:

**Nomi**: Mario Rossi, Luigi Bianchi, Anna Verdi, Giuseppe Neri, Francesca Romano, Marco Colombo

**Numeri Registro**:
- RGNR: `1234/2026`, `5678/2025`, `9012/2024`
- RG GIP: `567/2026`, `890/2025`
- RG DIB: `123/2026`

**Date**: formato `dd/MM/yyyy` (es. `15/03/2026`, `22/01/2025`)

**Stati Documento**: In Bozza, Da Approvare, Da Firmare, Da Timbrare, Da Depositare, Depositato, Da Comunicare, Trasmesso

**Reati (Capi di Imputazione)**: Furto aggravato (art. 624-625 c.p.), Truffa (art. 640 c.p.), Lesioni personali (art. 582 c.p.), Associazione a delinquere (art. 416 c.p.)

**Uffici**: Procura della Repubblica, Tribunale Ordinario, Corte d'Appello, GIP/GUP

**Ruoli**: PM (Pubblico Ministero), Giudice, Cancelliere, Avvocato

### 5.2 Quantità Dati
- Griglie: 5-10 righe (sufficienti per mostrare il layout)
- Dropdown/combo: 3-5 opzioni
- Wizard: 3-5 step
- Tabs: 2-4 schede

---

## 6. Browser Tool — Uso nel Flusso

Il Browser tool integrato è lo strumento principale. Ecco come usarlo nel flusso:

### 6.1 Scan Pagina
1. `open_browser_page` → apri il browser integrato
2. `navigate_page` → naviga alla URL AED3
3. `screenshot_page` → cattura lo stato visivo
4. `read_page` → estrai il DOM renderizzato
5. `run_playwright_code` → esegui script per estrarre computed CSS

### 6.2 Estrazione CSS dal Browser
```javascript
// Script per estrarre stili computati degli elementi chiave
const elements = document.querySelectorAll('[class*="r-"], [class*="k-"], [class*="mud-"]');
const styles = {};
elements.forEach(el => {
  const computed = window.getComputedStyle(el);
  const key = el.className.split(' ').filter(c => c.startsWith('r-') || c.startsWith('k-') || c.startsWith('mud-')).join(' ');
  if (key && !styles[key]) {
    styles[key] = {
      color: computed.color,
      backgroundColor: computed.backgroundColor,
      fontSize: computed.fontSize,
      fontWeight: computed.fontWeight,
      padding: computed.padding,
      margin: computed.margin,
      borderRadius: computed.borderRadius,
      border: computed.border
    };
  }
});
JSON.stringify(styles, null, 2);
```

### 6.3 Verifica Prototipo
Dopo la generazione, usare il browser tool per:
1. Aprire il file HTML generato con `navigate_page`
2. `screenshot_page` per catturare il rendering
3. Confrontare visivamente con la pagina originale
4. Iterare correzioni fino a raggiungere la fedeltà desiderata

---

## 7. Prototipi Multi-Pagina (Workflow)

Quando il prototipo rappresenta un **flusso/workflow** con più pagine connesse, seguire queste regole aggiuntive.

### 7.1 Struttura File
Usare il template `templates/workflow-page.html` come base. Nominare i file con **prefisso numerico** per rendere evidente l'ordine del flusso:

```
prototypes/
  gestione-udienza/
    01-elenco-udienze.html      ← Punto di ingresso
    02-dettaglio-udienza.html
    03-verbale-udienza.html
    04-conferma-chiusura.html
    styles.css
    README.md
```

### 7.2 Barra di Navigazione Workflow
Ogni pagina del flusso deve includere la **workflow navigation bar** (presente nel template `workflow-page.html`), una barra orizzontale sotto l'header che mostra:
- Tutti gli step del flusso con numeri
- Lo **step corrente** evidenziato (classe `active`)
- Gli step **completati** con segno di spunta (classe `completed`)
- Gli step **futuri** disabilitati (classe `disabled`)
- Link cliccabili per navigare tra gli step

Questo permette al presentatore di muoversi liberamente tra le pagine senza perdere il contesto.

### 7.3 Navigazione tra Pagine
- Ogni pagina deve avere **link espliciti** alle pagine successive/precedenti del flusso (es. pulsanti "Avanti" / "Indietro", link su azioni)
- Le azioni che portano alla pagina successiva devono essere **visivamente evidenti** (pulsante primario)
- Non usare `#` come href — collegare sempre alla pagina reale del flusso
- Tabelle/griglie: se il click su una riga porta al dettaglio, usare `onclick="window.location.href='02-dettaglio.html'"` sulla riga

### 7.4 Dati Coerenti tra Pagine
Mantenere i **dati mock consistenti** tra le pagine del flusso:
- Se nella lista l'utente clicca sul fascicolo "RGNR 1234/2026 - Mario Rossi", nella pagina di dettaglio devono comparire gli stessi dati
- Definire i dati mock in un blocco commento `<!-- DATI MOCK DEL FLUSSO -->` nella prima pagina e riutilizzarli nelle successive
- Usare gli stessi nomi, numeri di registro, date in tutto il flusso

### 7.5 Annotazioni Visive (Callout)
Per evidenziare gli elementi **nuovi o modificati** rispetto alla piattaforma attuale, usare la classe `proto-callout`:

```html
<div class="proto-callout" data-callout="NUOVO">
  <!-- elemento nuovo -->
</div>
<div class="proto-callout" data-callout="MODIFICATO">
  <!-- elemento cambiato -->
</div>
```

Le annotazioni sono utili in fase di presentazione per far capire subito cosa cambia rispetto all'esistente.

---

## 8. Modalità Presentazione

Il template `workflow-page.html` include una **Presenter Bar** (barra di presentazione) per facilitare le demo al cliente.

### 8.1 Attivazione
- Premere **Alt+P** per mostrare/nascondere la barra presentazione
- La barra appare in basso allo schermo con sfondo scuro

### 8.2 Funzionalità
La Presenter Bar mostra:
- **Step del flusso**: indicatori numerati cliccabili con label breve per ogni step
- **Step corrente**: contatore "Step 2/3" per orientarsi nel flusso
- **Pulsanti navigazione**: "← Precedente" / "Successivo →" per spostarsi nel flusso
- **Navigazione da tastiera**: frecce ← → per navigare tra le pagine

> **Nota**: le note descrittive per il presentatore (cosa mostrare/spiegare in ogni step) vanno inserite solo nel `README.md` come "Script di presentazione" (vedi sezione 8.4), NON nella Presenter Bar.

### 8.3 Configurazione
I link e le label sono configurati nell'attributo `data-steps` della Presenter Bar:

```html
<div class="presenter-bar" id="presenterBar"
     data-steps='[
       {"page": "01-elenco.html",   "label": "Elenco udienze"},
       {"page": "02-dettaglio.html", "label": "Dettaglio udienza"},
       {"page": "03-verbale.html",   "label": "Verbale"}
     ]'
     data-current="0">
```

### 8.4 README come Script di Presentazione
Il `README.md` del prototipo workflow deve includere una sezione **"Script di presentazione"** con:
1. Contesto da dare al cliente prima di iniziare
2. Per ogni step: cosa mostrare, cosa cliccare, cosa spiegare
3. Punti di discussione / domande da porre al cliente

Esempio:
```markdown
## Script di presentazione

### Contesto
"Oggi vi mostriamo il nuovo flusso per la gestione delle udienze..."

### Step 1 — Elenco udienze (01-elenco-udienze.html)
- Aprire la pagina e mostrare i **filtri per data e stato**
- Cliccare sulla riga dell'udienza "12/04/2026 - Rossi Mario" per passare al dettaglio
- **Punto discussione**: "Vi sembra utile il filtro per magistrato assegnato?"

### Step 2 — Dettaglio udienza (02-dettaglio-udienza.html)
- Mostrare la sezione **fascicolo collegato** (evidenziata con callout NUOVO)
- Cliccare "Compila verbale" per passare allo step successivo
```

---

## 9. Naming Convention

Per prototipi workflow, usare il **prefisso numerico** nei nomi file (vedi sezione 7.1).

| Elemento | Formato | Esempio |
|----------|---------|---------|
| Cartella prototipo | kebab-case | `elenco-fascicoli`, `nuovo-atto-wizard` |
| File HTML | kebab-case | `index.html`, `dettaglio-fascicolo.html` |
| File CSS aggiuntivo | `styles.css` o `[nome]-scan.css` | `styles.css`, `elenco-fascicoli-scan.css` |
| ID elementi | camelCase | `filtersPanel`, `dialogOverlay` |
| Classi custom (evitare!) | kebab-case con prefisso `proto-` | `proto-custom-section` |

---

## 10. Checklist Qualità Prototipo

Prima di considerare un prototipo completo, verificare:

- [ ] Usa SOLO classi CSS del design system (r-*, k-*, mud-*, Bootstrap)
- [ ] Colori tramite CSS variables (non hex diretti)
- [ ] Struttura pagina AED3 corretta (header → breadcrumb → titolo → contenuto)
- [ ] Dati mock realistici per il dominio giudiziario
- [ ] Interazioni chiave funzionanti (toggle, navigazione, dialog)
- [ ] Visualizzazione corretta nel browser (testata con screenshot_page)
- [ ] README.md nella cartella del prototipo con descrizione del flusso
- [ ] CSS specifico in file separato (non tutto inline)
- [ ] Nessuna dipendenza esterna (tranne Material Icons CDN)

### Checklist aggiuntiva per workflow multi-pagina

- [ ] File nominati con prefisso numerico (`01-`, `02-`, ...)
- [ ] Workflow navigation bar presente in ogni pagina
- [ ] Step corrente evidenziato nella barra
- [ ] Link di navigazione funzionanti tra tutte le pagine del flusso
- [ ] Dati mock coerenti tra le pagine (stessi nomi, numeri, date)
- [ ] Presenter Bar configurata con step e label per il flusso
- [ ] README.md contiene lo script di presentazione
