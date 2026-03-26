# Prototipo: Trasmissione Atti al Seguito

## Descrizione

Prototipo HTML interattivo per la nuova funzionalità **"Trasmissione atti al seguito"** della piattaforma AED3. Il flusso consente al PM di trasmettere atti di un fascicolo penale verso un altro ufficio giudiziario (es. GIP, Tribunale, Corte d'Appello) attraverso un wizard guidato a 5 step.

### Nuova voce di menu

Nel menu laterale viene aggiunto un nuovo gruppo **"Gestione Trasmissioni"** con tre sotto-voci:
- **Trasmissioni atti al seguito** (questo prototipo)
- Trasmissioni atti o fascicolo
- Trasmissioni documenti per posta

## Mappa del flusso (8 pagine)

| # | File | Pagina | Descrizione |
|---|------|--------|-------------|
| 1 | `01-elenco-trasmissioni.html` | Elenco trasmissioni | Pagina principale con griglia di tutte le trasmissioni, filtri, pulsante "Nuova trasmissione" |
| 2 | `02-wizard-ricerca-fascicolo.html` | Wizard Step 1: Ricerca fascicolo | Ricerca per Tipo registro, Numero, Anno con tabella risultati e selezione radio |
| 3 | `03-wizard-alberatura.html` | Wizard Step 2: Selezione atti | Alberatura del fascicolo con checkbox per selezionare i documenti da trasmettere |
| 4 | `04-wizard-lettera.html` | Wizard Step 3: Lettera di accompagno | Editor Word-like con lettera auto-generata, lista atti selezionati, azioni Salva/Stampa |
| 5 | `05-wizard-associazione.html` | Wizard Step 4: Associazione richiesta | Step opzionale per associare la trasmissione a una richiesta esistente |
| 6 | `06-wizard-destinatario.html` | Wizard Step 5: Destinatario e riepilogo | Form selezione ufficio (Distretto/Tipologia/Sede) + riepilogo completo trasmissione |
| 7 | `07-elenco-post-invio.html` | Conferma invio | Elenco trasmissioni aggiornato con la nuova riga in stato "Inviata" + notifica di successo |
| **8** | **`08-dettaglio-fascicolo-documenti.html`** | **Dettaglio fascicolo — tab Documenti** | **Alberatura del fascicolo con Trasmissioni espanse: FALDONE PRINCIPALE della trasmissione contiene i 3 atti trasmessi, ciascuno con tooltip (data trasmissione + Lettera di accompagno)** |

### Flusso utente

```
 ┌─────────────────┐
 │  01. Elenco      │  ← Pagina di partenza
 │  trasmissioni    │
 └────────┬────────┘
          │ Click "Nuova trasmissione"
          ▼
 ┌─────────────────┐
 │  02. Ricerca     │  Wizard Step 1/5
 │  fascicolo       │  → Cerca e seleziona fascicolo
 └────────┬────────┘
          │ Click "Avanti"
          ▼
 ┌─────────────────┐
 │  03. Alberatura  │  Wizard Step 2/5
 │  con checkbox    │  → Seleziona documenti da trasmettere
 └────────┬────────┘
          │ Click "Avanti"
          ▼
 ┌─────────────────┐
 │  04. Lettera di  │  Wizard Step 3/5
 │  accompagno      │  → Revisiona/modifica lettera auto-generata
 └────────┬────────┘
          │ Click "Avanti"
          ▼
 ┌─────────────────┐
 │  05. Associazione│  Wizard Step 4/5 (opzionale)
 │  a richiesta     │  → Associa a richiesta o salta
 └────────┬────────┘
          │ Click "Avanti"
          ▼
 ┌─────────────────┐
 │  06. Destinatario│  Wizard Step 5/5
 │  e riepilogo     │  → Seleziona destinatario, verifica riepilogo
 └────────┬────────┘
          │ Click "Invia trasmissione"
          ▼
 ┌─────────────────┐
 │  07. Conferma    │  ← Elenco aggiornato
 │  invio           │  con riga nuova + toast successo
 └────────┬────────┘
          │ Click "DETTAGLIO" sul fascicolo
          ▼
 ┌─────────────────────────────────┐
 │  08. Dettaglio fascicolo        │  
 │  Tab Documenti → Trasmissioni   │  Alberatura: FALDONE PRINCIPALE
 │  con atti trasmessi + tooltip   │  con tooltip data + lettera accompagno
 └─────────────────────────────────┘
```

## Dati mock

| Dato | Valore |
|------|--------|
| Fascicolo | PM NOTI 2026/621234 BOLOGNA |
| Indagato | COLOMBO MARCO |
| Reato | CP art. 640 - Truffa |
| PM assegnatario | ALFONSO ROBERTO |
| Atti selezionati | 3 (Richiesta archiviazione, Decreto citazione, Verbale interrogatorio) |
| Destinatario | Tribunale Ordinario di Bologna, Distretto Bologna |

## Componenti Blazor equivalenti

| Componente HTML | Componente Blazor |
|-----------------|-------------------|
| Sidebar con menu | `AEDNavMenu` con `AEDNavGroup` + `AEDNavLink` |
| Chips filtro | `AEDChipFilter` |
| Griglia trasmissioni | `TelerikGrid` con `GridColumn`, `GridCommandColumn` |
| Wizard container | `AEDWizard` con `AEDWizardStep` |
| Progress bar | `AEDProgressBar` / `MudProgressLinear` |
| Form ricerca | `AEDFormSection` con `TelerikComboBox`, `TelerikTextBox` |
| Alberatura documenti | `AEDTreeView` con `AEDTreeNode` + custom checkbox |
| Editor lettera | `AEDDocumentEditor` (wrapper TXTextControl) |
| Radio card scelta | `AEDSelectionCard` / custom `MudRadioGroup` |
| Badge stato | `AEDBadge` con varianti colore |
| Dialog conferma | `AEDDialog` / `TelerikDialog` |
| Toast notifica | `MudSnackbar` / `AEDNotification` |

## File di supporto

| File | Contenuto |
|------|-----------|
| `styles.css` | CSS custom per wizard, alberatura, editor lettera, badge, form |

## Navigazione nel prototipo

- **Mouse**: click sui pulsanti "Avanti" / "Indietro" nelle pagine wizard
- **Tastiera**: frecce ← → per navigare tra le pagine
- **Presenter Bar**: barra in basso per navigare direttamente a qualsiasi step

## Script di presentazione

### Contesto iniziale
> "Vi mostro il nuovo flusso di Trasmissione Atti al Seguito. Questa funzionalità consente al PM di trasmettere atti selezionati di un fascicolo verso un altro ufficio giudiziario, con una lettera di accompagno auto-generata."

### Step 1 — Elenco trasmissioni (01)
- Mostrare il **nuovo menu "Gestione Trasmissioni"** nella sidebar (evidenziato con badge NUOVO)
- Mostrare la griglia con le trasmissioni esistenti e i vari stati (Inviata, Da trasmettere, Bozza, Rifiutata)
- Mostrare i filtri disponibili
- **Click** su "Nuova trasmissione" per iniziare il wizard

### Step 2 — Ricerca fascicolo (02)
- Mostrare la barra progresso "Step 1 di 5"
- Spiegare i campi di ricerca: Tipo registro, Numero fascicolo, Anno
- Mostrare che il fascicolo PM NOTI 2026/621234 è già selezionato nella tabella risultati
- **Click** su "Avanti"

### Step 3 — Selezione atti (03)
- Mostrare il **banner fascicolo** che accompagna tutto il wizard
- Spiegare l'alberatura con la struttura documenti del fascicolo
- Evidenziare i **checkbox** per la selezione multipla
- Mostrare il contatore "3 atti selezionati"
- **Click** su "Avanti"

### Step 4 — Lettera di accompagno (04)
- Presentare l'**editor Word-like** con la lettera auto-generata
- Mostrare che contiene automaticamente: intestazione Procura, numero procedimento, indagato, elenco atti selezionati, firma PM
- Spiegare che l'utente può modificare la lettera se necessario
- Mostrare le azioni nella sidebar (Stampa, Esporta)
- **Click** su "Avanti"

### Step 5 — Associazione richiesta (05)
- Spiegare che questo step è **opzionale**
- Mostrare le due scelte: "Non associare" (default) o "Associa a una richiesta"
- Se si sceglie "Sì", appare un albero con le richieste selezionabili
- **Click** su "Avanti" (senza associare)

### Step 6 — Destinatario e riepilogo (06)
- Mostrare il form di selezione ufficio (Distretto → Tipologia → Sede)
- Mostrare il **riepilogo completo** della trasmissione: fascicolo, indagato, 3 atti, lettera generata, nessuna associazione, destinatario
- **Click** su "Invia trasmissione"

### Step 7 — Conferma (07)
- Mostrare la **notifica verde** di conferma invio
- Mostrare la **nuova riga** evidenziata in alto con stato "Inviata" e badge "NUOVA"
- Sottolineare che il flusso è completato e l'utente può continuare a lavorare

### Punti di discussione
1. **Step opzionale**: Lo step 4 (Associazione richiesta) è interessante da discutere — quando serve e quando no?
2. **Lettera auto-generata**: Il template della lettera è da definire con gli utenti — quali dati devono essere inclusi?
3. **Stati trasmissione**: Come viene gestito il ciclo di vita (Bozza → Da trasmettere → Inviata / Rifiutata)?
4. **Notifiche**: L'ufficio destinatario riceve una notifica automatica?
5. **Validazioni**: Quali controlli servono prima dell'invio? (es. almeno un atto selezionato, destinatario compilato)
