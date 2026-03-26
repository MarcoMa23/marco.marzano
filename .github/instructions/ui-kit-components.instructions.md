---
description: "Catalogo completo dei componenti UI del progetto AED3, Beccaria e XLibrary con HTML equivalente per prototipi. Use when: generando prototipi, cercando componenti, mappando Blazor a HTML."
applyTo: "prototypes/**/*.html,templates/**/*.html"
---

# Catalogo Componenti UI — AED3 Prototyping

Questo file contiene il catalogo dei componenti Blazor usati nel progetto AED3, organizzati per categoria, con il markup HTML equivalente da usare nei prototipi.

> **Librerie sorgenti**: AED3.Client.Kit, Beccaria.Client.Core.Components, XLibrary2.EAF.Client.Core.Blazor.Components

---

## 1. Input Components (AED3.Client.Kit)

Componenti per l'inserimento dati. Ogni input ha una variante `FormItem` che aggiunge label e validazione.

### AEDTextBox
Casella di testo standard. Wrappa `BeccariaTextBox` → `TelerikTextBox`.

**Parametri chiave**: `Value`, `Placeholder`, `ReadOnly`, `Enabled`, `MaxLength`, `Width`, `ShowCleanButton`

```html
<!-- Prototipo HTML -->
<span class="k-textbox k-input k-input-outline k-input-md k-rounded-md">
  <input type="text" class="k-input-inner" placeholder="Inserisci testo..." value="" />
  <span class="k-input-suffix">
    <button class="k-button k-button-clear" title="Pulisci"><span class="k-icon k-i-x"></span></button>
  </span>
</span>
```

### AEDTextBoxFormItem
TextBox con label e validazione integrata.

```html
<div class="k-form-field">
  <label class="k-label r-text-secondary r-text-sm">Nome campo</label>
  <span class="k-textbox k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
    <input type="text" class="k-input-inner" placeholder="Inserisci..." />
  </span>
</div>
```

### AEDTextAreaBox
Area di testo multilinea.

```html
<span class="k-textarea k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
  <textarea class="k-input-inner" rows="4" placeholder="Inserisci testo..."></textarea>
</span>
```

### AEDNumericBox
Input numerico con controlli +/-.

```html
<span class="k-numerictextbox k-input k-input-outline k-input-md k-rounded-md">
  <input type="text" class="k-input-inner" value="0" />
  <span class="k-input-spinner k-spin-button">
    <button class="k-spinner-increase"><span class="k-icon k-i-arrow-n"></span></button>
    <button class="k-spinner-decrease"><span class="k-icon k-i-arrow-s"></span></button>
  </span>
</span>
```

### AEDDateBox
Selettore data con calendario popup. Formato default: `dd/MM/yyyy`.

```html
<span class="k-datepicker k-input k-input-outline k-input-md k-rounded-md">
  <input type="text" class="k-input-inner" placeholder="gg/mm/aaaa" value="" />
  <button class="k-input-button k-button" title="Apri calendario">
    <span class="k-icon k-i-calendar"></span>
  </button>
</span>
```

### AEDDateTimeBox
Selettore data e ora.

```html
<span class="k-datetimepicker k-input k-input-outline k-input-md k-rounded-md">
  <input type="text" class="k-input-inner" placeholder="gg/mm/aaaa hh:mm" />
  <button class="k-input-button k-button"><span class="k-icon k-i-calendar"></span></button>
</span>
```

### AEDTimeBox
Selettore ora.

```html
<span class="k-timepicker k-input k-input-outline k-input-md k-rounded-md">
  <input type="text" class="k-input-inner" placeholder="hh:mm" />
  <button class="k-input-button k-button"><span class="k-icon k-i-clock"></span></button>
</span>
```

### AEDYearBox
Selettore anno.

```html
<span class="k-numerictextbox k-input k-input-outline k-input-md k-rounded-md">
  <input type="text" class="k-input-inner" value="2026" />
</span>
```

### AEDComboBox
ComboBox con ricerca e selezione da lista.

**Parametri chiave**: `Data`, `Value`, `TextField`, `ValueField`, `Filterable`, `Placeholder`

```html
<span class="k-combobox k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
  <input type="text" class="k-input-inner" placeholder="Seleziona..." />
  <button class="k-input-button k-button"><span class="k-icon k-i-arrow-s"></span></button>
</span>
```

### AEDDropDownList
Lista a tendina senza ricerca.

```html
<span class="k-dropdownlist k-picker k-picker-outline k-rounded-md">
  <span class="k-input-inner"><span class="k-input-value-text">Seleziona...</span></span>
  <button class="k-input-button k-button"><span class="k-icon k-i-arrow-s"></span></button>
</span>
```

### AEDMultiSelect
Selezione multipla con chip per ogni elemento selezionato.

```html
<div class="k-multiselect k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
  <div class="k-input-values">
    <span class="k-chip k-chip-solid k-chip-md"><span class="k-chip-content">Elemento 1</span><span class="k-chip-action"><span class="k-icon k-i-x-circle"></span></span></span>
    <input type="text" class="k-input-inner" placeholder="" />
  </div>
  <button class="k-input-button k-button"><span class="k-icon k-i-arrow-s"></span></button>
</div>
```

### AEDLookupBox
Campo di ricerca con popup di selezione avanzata (griglia di ricerca).

```html
<div class="d-flex align-items-center r-gap-8" style="width:100%">
  <span class="k-textbox k-input k-input-outline k-input-md k-rounded-md flex-grow-1">
    <input type="text" class="k-input-inner" readonly value="ROSSI Mario" />
  </span>
  <button class="k-button k-button-md k-button-outline" title="Cerca"><span class="material-icons">search</span></button>
  <button class="k-button k-button-md k-button-outline" title="Pulisci"><span class="k-icon k-i-x"></span></button>
</div>
```

### AEDCheckBox
Checkbox standard.

```html
<label class="k-checkbox-label">
  <input type="checkbox" class="k-checkbox k-checkbox-md k-rounded-md" />
  <span>Etichetta checkbox</span>
</label>
```

### AEDSwitch
Toggle on/off.

```html
<span class="k-switch k-switch-md k-rounded-full k-switch-on">
  <span class="k-switch-track"><span class="k-switch-thumb"></span></span>
  <input type="checkbox" class="k-switch-input" checked />
</span>
```

### AEDMaskedTextBox
Input con maschera (es. codice fiscale, IBAN).

```html
<span class="k-maskedtextbox k-input k-input-outline k-input-md k-rounded-md">
  <input type="text" class="k-input-inner" placeholder="___-___-____" />
</span>
```

---

## 2. Layout Components

### AEDPageLayout (AED3.Client.Kit)
Layout principale pagina AED3. Varianti: `FullPage`, `Operative`, `Dialog`.

Struttura: Header (breadcrumb + azioni) → Titolo + Sottotitolo → Comandi → Contenuto

```html
<div class="page-layout-main page-layout-main-operative">
  <!-- Breadcrumb + timestamp -->
  <div class="d-flex align-items-center justify-content-between r-gap-16">
    <nav class="mud-breadcrumbs">
      <ul class="d-flex align-items-center r-gap-8">
        <li><a href="#" class="r-text-secondary">Home</a></li>
        <li class="mud-breadcrumb-separator"><span class="material-icons" style="font-size:16px">chevron_right</span></li>
        <li><span class="r-text-primary">Pagina corrente</span></li>
      </ul>
    </nav>
    <div class="d-flex align-items-center">
      <span class="r-text-secondary" style="font-size:0.75rem">Dati aggiornati al 26/03/2026 alle 09:30</span>
      <span class="r-ml-16 r-p-8 r-border-stroke-light" style="border-left:1px solid var(--stroke-light)">
        <button class="k-button k-button-md k-button-flat"><span class="material-icons">refresh</span> Aggiorna contenuti</button>
      </span>
    </div>
  </div>
  <!-- Titolo -->
  <div class="r-flex r-items-start r-justify-between r-py-8">
    <div>
      <h1 class="r-typo-h4" style="font-weight:600">Titolo Pagina</h1>
      <p class="r-mt-8 r-text-secondary">Sottotitolo descrittivo</p>
    </div>
    <div class="d-flex align-items-center r-gap-8">
      <!-- Azioni header -->
    </div>
  </div>
  <!-- Contenuto -->
  <div class="page-container" style="background-color:transparent">
    <!-- Qui va il contenuto della pagina -->
  </div>
</div>
```

### AEDSectionContainer
Sezione con titolo e bordo. Usata per raggruppare contenuti.

```html
<div class="r-bg-neutral-00 r-rounded r-p-16" style="border:1px solid var(--stroke-light)">
  <div class="d-flex align-items-center justify-content-between r-mb-16">
    <h3 class="r-text-base-semibold r-text-primary">Titolo Sezione</h3>
    <div class="d-flex r-gap-8"><!-- Azioni sezione --></div>
  </div>
  <div>
    <!-- Contenuto sezione -->
  </div>
</div>
```

### AEDAccordion / AEDExpandedPanel
Pannello espandibile/comprimibile.

```html
<div class="mud-expand-panel page-layout-expandable-panel">
  <div class="mud-expand-panel-header" style="padding:0.5rem 1rem; cursor:pointer">
    <div class="d-flex align-items-center justify-content-between" style="width:100%">
      <span class="r-text-base-semibold">Titolo Pannello</span>
      <span class="material-icons">expand_more</span>
    </div>
  </div>
  <div class="mud-collapse-container">
    <div class="mud-expand-panel-content" style="padding:0 1rem 0.5rem">
      <!-- Contenuto espandibile -->
    </div>
  </div>
</div>
```

### AEDOverlayPanel
Pannello laterale (slide da destra) per dettagli.

```html
<div class="mud-overlay mud-rightoverlay" style="position:fixed; top:0; right:0; bottom:0; z-index:1002; background:rgba(0,0,0,0.5)">
  <div class="mud-rightoverlay-panel r-bg-neutral-00" style="min-width:500px; height:100%; overflow-y:auto; padding:0">
    <div class="d-flex align-items-center justify-content-between r-p-16" style="border-bottom:1px solid var(--stroke-light)">
      <h3 class="r-text-base-semibold">Titolo Pannello</h3>
      <button class="k-button k-button-flat"><span class="material-icons">close</span></button>
    </div>
    <div class="r-p-16">
      <!-- Contenuto pannello -->
    </div>
  </div>
</div>
```

### AEDStickyWrapper
Container che resta fisso durante lo scroll.

```html
<div style="position:sticky; top:0; z-index:10; background:white">
  <!-- Contenuto sticky (es. toolbar) -->
</div>
```

---

## 3. Grid Components

### TelerikGrid (via AED3 wrappers)
Griglia dati con paginazione, ordinamento, filtri.

```html
<div class="k-grid" style="width:100%">
  <!-- Toolbar -->
  <div class="k-grid-toolbar d-flex align-items-center justify-content-between r-p-8">
    <div class="d-flex r-gap-8">
      <!-- Filtri e ricerca -->
      <span class="k-textbox k-input k-input-outline k-input-sm k-rounded-md">
        <span class="k-input-prefix"><span class="material-icons" style="font-size:18px">search</span></span>
        <input type="text" class="k-input-inner" placeholder="Cerca..." />
      </span>
    </div>
    <div class="d-flex r-gap-8">
      <!-- Azioni toolbar -->
    </div>
  </div>
  <!-- Header -->
  <div class="k-grid-header">
    <table class="k-table">
      <colgroup><col style="width:40px"/><col/><col/><col/><col style="width:100px"/></colgroup>
      <thead class="k-table-thead">
        <tr class="k-table-row">
          <th class="k-table-th k-header"><input type="checkbox" class="k-checkbox" /></th>
          <th class="k-table-th k-header"><span class="k-link"><span class="k-column-title">Colonna 1</span></span></th>
          <th class="k-table-th k-header"><span class="k-link"><span class="k-column-title">Colonna 2</span></span></th>
          <th class="k-table-th k-header"><span class="k-link"><span class="k-column-title">Stato</span></span></th>
          <th class="k-table-th k-header">Azioni</th>
        </tr>
      </thead>
    </table>
  </div>
  <!-- Body -->
  <div class="k-grid-content">
    <table class="k-table">
      <colgroup><col style="width:40px"/><col/><col/><col/><col style="width:100px"/></colgroup>
      <tbody class="k-table-tbody">
        <tr class="k-table-row">
          <td class="k-table-td"><input type="checkbox" class="k-checkbox" /></td>
          <td class="k-table-td">Dato 1</td>
          <td class="k-table-td">Dato 2</td>
          <td class="k-table-td"><span class="mud-chip r-bg-status-inbozza" style="border-radius:1rem; padding:0.25rem 1rem; font-size:0.875rem; font-weight:600">In Bozza</span></td>
          <td class="k-table-td">
            <button class="k-button k-button-flat k-button-sm"><span class="material-icons" style="font-size:18px">more_vert</span></button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
  <!-- Pager -->
  <div class="k-pager k-grid-pager d-flex align-items-center justify-content-between r-px-16 r-py-8">
    <span class="r-text-sm r-text-secondary">1-10 di 156 elementi</span>
    <div class="d-flex r-gap-4">
      <button class="k-button k-button-flat" disabled>&laquo;</button>
      <button class="k-button k-button-flat" disabled>&lsaquo;</button>
      <button class="k-button k-button-flat k-selected">1</button>
      <button class="k-button k-button-flat">2</button>
      <button class="k-button k-button-flat">3</button>
      <button class="k-button k-button-flat">&rsaquo;</button>
      <button class="k-button k-button-flat">&raquo;</button>
    </div>
  </div>
</div>
```

### AEDTreeGrid
Griglia ad albero gerarchica con linee di connessione.

```html
<div class="tree-grid">
  <div class="k-panelbar" style="display:flex; flex-direction:column; gap:2.5rem">
    <div class="k-panelbar-item k-panelbar-header" style="margin-left:4rem; box-shadow:var(--tw-shadow)">
      <div class="k-link" style="position:relative; padding:0">
        <div class="r-bg-neutral-00 r-rounded r-p-16" style="border:1px solid var(--stroke-light)">
          <!-- Contenuto nodo albero -->
          <div class="d-flex align-items-center r-gap-16">
            <span class="r-text-base-semibold">Nodo Principale</span>
            <span class="mud-chip r-bg-status-inbozza" style="border-radius:1rem; padding:0.25rem 0.5rem; font-size:0.75rem">In Bozza</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```

### AEDGridSearchBox
Barra di ricerca nella toolbar della griglia.

```html
<div class="d-flex align-items-center r-gap-8">
  <span class="k-textbox k-input k-input-outline k-input-sm k-rounded-md" style="width:250px">
    <span class="k-input-prefix"><span class="material-icons" style="font-size:18px">search</span></span>
    <input type="text" class="k-input-inner" placeholder="Cerca nella griglia..." />
    <span class="k-input-suffix"><button class="k-button k-button-clear" title="Pulisci"><span class="k-icon k-i-x"></span></button></span>
  </span>
</div>
```

---

## 4. Button & Menu Components

### AEDActionButton / BeccariaButton
Pulsante azione con varianti: Filled, Outlined, Text, Icon-only.

```html
<!-- Filled (primario) -->
<button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">
  <span class="k-button-icon"><span class="material-icons">add</span></span>
  <span class="k-button-text">Nuova Azione</span>
</button>

<!-- Outlined -->
<button class="k-button k-button-md k-button-outline k-button-outline-primary k-rounded-md">
  <span class="k-button-icon"><span class="material-icons">edit</span></span>
  <span class="k-button-text">Modifica</span>
</button>

<!-- Text/Flat -->
<button class="k-button k-button-md k-button-flat k-rounded-md">
  <span class="k-button-icon"><span class="material-icons">refresh</span></span>
  <span class="k-button-text">Aggiorna</span>
</button>

<!-- Icon-only -->
<button class="k-button k-button-md k-button-flat" title="Elimina">
  <span class="material-icons">delete</span>
</button>

<!-- Disabled -->
<button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md" disabled style="background-color:var(--status-disabled-background); color:var(--status-disabled)">
  <span class="k-button-text">Azione Disabilitata</span>
</button>
```

### AEDMenuButton
Pulsante con menu a tendina.

```html
<div class="dropdown" style="position:relative">
  <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md" onclick="this.nextElementSibling.classList.toggle('show')">
    <span class="k-button-text">Azioni</span>
    <span class="k-button-icon"><span class="material-icons">arrow_drop_down</span></span>
  </button>
  <div class="k-animation-container" style="position:absolute; top:100%; right:0; z-index:1000; display:none; min-width:200px">
    <div class="k-popup r-bg-neutral-00 r-rounded" style="box-shadow:var(--tw-shadow); border:1px solid var(--stroke-light)">
      <ul class="k-menu-group" style="list-style:none; padding:0.5rem 0; margin:0">
        <li class="k-menu-item"><a class="k-link r-px-16 r-py-8 d-flex align-items-center r-gap-8" href="#"><span class="material-icons" style="font-size:18px">edit</span>Modifica</a></li>
        <li class="k-menu-item"><a class="k-link r-px-16 r-py-8 d-flex align-items-center r-gap-8" href="#"><span class="material-icons" style="font-size:18px">content_copy</span>Duplica</a></li>
        <li class="k-separator" style="border-top:1px solid var(--stroke-light); margin:0.25rem 0"></li>
        <li class="k-menu-item"><a class="k-link r-px-16 r-py-8 d-flex align-items-center r-gap-8" href="#" style="color:var(--status-alert-primary)"><span class="material-icons" style="font-size:18px">delete</span>Elimina</a></li>
      </ul>
    </div>
  </div>
</div>
```

### AEDMenuMore
Pulsante "tre puntini" con menu contestuale.

```html
<div class="dropdown" style="position:relative; display:inline-block">
  <button class="k-button k-button-flat k-button-sm" title="Altre azioni" onclick="this.nextElementSibling.classList.toggle('show')">
    <span class="material-icons">more_vert</span>
  </button>
  <div class="k-animation-container" style="position:absolute; top:100%; right:0; z-index:1000; display:none">
    <div class="k-popup r-bg-neutral-00 r-rounded" style="box-shadow:var(--tw-shadow); border:1px solid var(--stroke-light); min-width:180px">
      <ul style="list-style:none; padding:0.5rem 0; margin:0">
        <li><a class="k-link r-px-16 r-py-8 d-flex align-items-center r-gap-8" href="#">Azione 1</a></li>
        <li><a class="k-link r-px-16 r-py-8 d-flex align-items-center r-gap-8" href="#">Azione 2</a></li>
      </ul>
    </div>
  </div>
</div>
```

### AEDRelayButton
Pulsante collegato a un Command (MVVM). Nel prototipo è un bottone standard.

```html
<button class="k-button k-button-md k-button-flat k-rounded-md r-m-0">
  <span class="k-button-icon"><span class="material-icons">refresh</span></span>
  <span class="k-button-text">Aggiorna contenuti</span>
</button>
```

---

## 5. Common Components

### AEDAlert
Notifica inline con varianti di tipo e dimensione.

**Tipi**: `Info`, `Warning`, `Error`
**Dimensioni**: `Slim`, `Medium`, `Large`

```html
<!-- Info Slim -->
<div class="aed-alert r-h-max r-px-16 r-rounded aed-alert-slim aed-alert-info">
  <div class="r-flex r-items-start r-pl-8 r-items-center slim" style="border-left:4px solid var(--primary-base); padding:0.5rem 0">
    <div class="r-ml-16 flex-grow-1">
      <span class="r-text-text-primary r-text-sm">Questo è un messaggio informativo</span>
    </div>
  </div>
</div>

<!-- Warning Medium -->
<div class="aed-alert r-h-max r-px-16 r-rounded aed-alert-medium aed-alert-warning">
  <div class="r-flex r-items-start r-pl-8 r-items-center wide" style="border-left:4px solid var(--status-warning-primary); padding:0.75rem 0">
    <span class="material-icons" style="color:var(--status-warning-primary); margin:0 0.5rem">warning</span>
    <div class="r-ml-8 flex-grow-1">
      <span class="r-text-text-primary r-text-base">Attenzione: verifica i dati inseriti</span>
    </div>
  </div>
</div>

<!-- Error Large -->
<div class="aed-alert r-h-max r-px-16 r-rounded aed-alert-large aed-alert-error">
  <div class="r-flex r-items-start r-pl-8 r-items-center wide" style="border-left:4px solid var(--status-alert-primary); padding:1rem 0">
    <span class="material-icons" style="color:var(--status-alert-primary); margin:0 0.5rem; font-size:28px">error</span>
    <div class="r-ml-8 flex-grow-1">
      <strong class="r-mb-16 r-text-text-primary r-text-2xl-semibold">Errore</strong>
      <p class="r-text-text-primary r-text-base">Si è verificato un errore durante l'operazione.</p>
    </div>
  </div>
</div>
```

### AEDTabs
Navigazione a schede (TabStrip Telerik).

```html
<div class="k-tabstrip">
  <div class="k-tabstrip-items-wrapper">
    <ul class="k-tabstrip-items k-reset" role="tablist">
      <li class="k-item k-active" role="tab"><span class="k-link">Scheda 1</span></li>
      <li class="k-item" role="tab"><span class="k-link">Scheda 2</span></li>
      <li class="k-item" role="tab"><span class="k-link">Scheda 3</span></li>
    </ul>
  </div>
  <div class="k-tabstrip-content k-active" role="tabpanel">
    <!-- Contenuto scheda selezionata -->
  </div>
</div>
```

### AEDLabel
Etichetta di testo con varianti tipografiche.

```html
<!-- h1 semibold -->
<span class="r-typo-h4" style="font-weight:600">Titolo</span>

<!-- body2 secondary -->
<span class="r-text-secondary" style="font-size:0.875rem">Testo secondario</span>

<!-- caption -->
<span class="r-text-sm r-text-secondary">Etichetta piccola</span>
```

### AEDChip / Status Chip
Chip per mostrare stati documento.

```html
<!-- Stato: In Bozza -->
<span class="mud-chip r-bg-status-inbozza" style="border-radius:1rem; padding:0.25rem 1rem; font-size:0.875rem; font-weight:600; line-height:1rem">In Bozza</span>

<!-- Stato: Da Firmare -->
<span class="mud-chip r-bg-status-dafirmare" style="border-radius:1rem; padding:0.25rem 1rem; font-size:0.875rem; font-weight:600; line-height:1rem">Da Firmare</span>

<!-- Stato: Depositato -->
<span class="mud-chip r-bg-status-depositato" style="border-radius:1rem; padding:0.25rem 1rem; font-size:0.875rem; font-weight:600; line-height:1rem">Depositato</span>
```

**Classi stato disponibili**: `r-bg-status-none`, `r-bg-status-inbozza`, `r-bg-status-daapprovare`, `r-bg-status-datimbrare`, `r-bg-status-dafirmare`, `r-bg-status-davistare`, `r-bg-status-dadepositare`, `r-bg-status-dafinalizzare`, `r-bg-status-dafirmarecomunicare`, `r-bg-status-dacomunicare`, `r-bg-status-daannotare`, `r-bg-status-trasmesso`, `r-bg-status-dacomunicarevistabile`, `r-bg-status-depositato`

---

## 6. Navigation Components

### StructuralNavigator (Breadcrumb)
Navigazione breadcrumb.

```html
<nav class="mud-breadcrumbs">
  <ul class="d-flex align-items-center r-gap-4" style="list-style:none; padding:0; margin:0">
    <li><a href="#" class="r-text-secondary" style="text-decoration:none; font-size:0.875rem">Home</a></li>
    <li><span class="material-icons r-text-secondary" style="font-size:16px; vertical-align:middle">chevron_right</span></li>
    <li><a href="#" class="r-text-secondary" style="text-decoration:none; font-size:0.875rem">Fascicoli</a></li>
    <li><span class="material-icons r-text-secondary" style="font-size:16px; vertical-align:middle">chevron_right</span></li>
    <li><span class="r-text-primary" style="font-size:0.875rem; font-weight:600">Dettaglio Fascicolo</span></li>
  </ul>
</nav>
```

---

## 7. Dialog Components (MudBlazor)

### AEDPageDialogLayout
Dialog modale per form o dettagli. Usa il container MudBlazor.

```html
<div class="mud-overlay" style="position:fixed; inset:0; z-index:1300; display:flex; align-items:center; justify-content:center; background:rgba(0,0,0,0.5)">
  <div class="mud-dialog mud-dialog-md r-bg-neutral-00 r-rounded" style="width:800px; max-height:80vh; display:flex; flex-direction:column; box-shadow:var(--tw-shadow)">
    <!-- Header -->
    <div class="mud-dialog-title d-flex align-items-center justify-content-between r-px-16 r-py-8" style="border-bottom:1px solid var(--stroke-light)">
      <h3 class="r-text-base-semibold">Titolo Dialog</h3>
      <button class="k-button k-button-flat"><span class="material-icons">close</span></button>
    </div>
    <!-- Content -->
    <div class="mud-dialog-content r-p-16" style="overflow-y:auto; flex:1">
      <!-- Form o contenuto -->
    </div>
    <!-- Actions -->
    <div class="mud-dialog-actions d-flex justify-content-end r-gap-8 r-px-16 r-py-8" style="border-top:1px solid var(--stroke-light)">
      <button class="k-button k-button-md k-button-outline k-rounded-md">Annulla</button>
      <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">Conferma</button>
    </div>
  </div>
</div>
```

---

## 8. Beccaria Layout Components

### BeccariaFormPageLayout
Layout pagina form con header, body e gestione errori/busy.

```html
<div class="form-page-container" id="content-root">
  <div class="form-page-container-header">
    <!-- Header con pulsanti azione -->
  </div>
  <div class="form-page-container-body-area">
    <!-- Contenuto form -->
  </div>
</div>
```

### BeccariaGridPageLayout
Layout pagina con griglia, filtri e paginazione.

```html
<div class="grid-page-container">
  <div class="grid-page-container-header">
    <!-- Header con filtri toggle, ricerca -->
  </div>
  <div class="grid-page-container-filter" style="display:none">
    <!-- Pannello filtri (visibile/nascosto) -->
  </div>
  <div class="grid-page-container-body">
    <!-- Griglia dati -->
  </div>
  <div class="grid-page-container-footer">
    <!-- Paginazione -->
  </div>
</div>
```

### BeccariaFilter
Pannello filtri collassabile.

```html
<div class="r-bg-neutral-00 r-rounded r-p-16" style="border:1px solid var(--stroke-light)">
  <div class="d-flex align-items-center justify-content-between r-mb-16">
    <h4 class="r-text-sm-semibold">Filtri</h4>
    <button class="k-button k-button-flat k-button-sm" title="Chiudi filtri"><span class="material-icons">close</span></button>
  </div>
  <div class="d-flex flex-wrap r-gap-16">
    <!-- Campi filtro -->
  </div>
  <div class="d-flex justify-content-end r-gap-8 r-mt-16">
    <button class="k-button k-button-md k-button-outline k-rounded-md">Pulisci</button>
    <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">Applica</button>
  </div>
</div>
```

---

## 9. XLibrary2 Components (Base)

### MetaWizard (AEDMetaWizard)
Wizard multi-step con stepper orizzontale Telerik. Lo stepper mostra step con label breve, indicatore corrente e contatore "N di M".

**Parametri chiave**: `Helper` (MetaWizardHelper), `ShowFascicoloData`, `@bind-CurrentStepIndex`

```html
<!-- Stepper orizzontale con contatore -->
<div class="metawizard-stepper" style="border-bottom: 1px solid var(--stroke-light)">
  <!-- Step completato -->
  <div class="k-step k-step-done">
    <span class="k-step-indicator"><span class="material-icons" style="font-size:16px">check</span></span>
    <span class="k-step-label">Ricerca</span>
  </div>
  <div class="k-step-connector"></div>
  <!-- Step corrente -->
  <div class="k-step k-step-current">
    <span class="k-step-indicator">2</span>
    <span class="k-step-label">Selezione Atti</span>
  </div>
  <div class="k-step-connector"></div>
  <!-- Step futuro -->
  <div class="k-step">
    <span class="k-step-indicator">3</span>
    <span class="k-step-label">Conferma</span>
  </div>
  <!-- Contatore -->
  <span class="metawizard-stepper-counter"><strong>2</strong> di 3</span>
</div>

<!-- Contenuto step corrente -->
<div class="k-wizard-content r-p-16">
  <!-- Contenuto dello step attivo -->
</div>

<!-- Barra azioni wizard (sticky in basso) -->
<div class="k-wizard-buttons d-flex justify-content-between r-px-16 r-py-8" style="border-top:1px solid var(--stroke-light)">
  <button class="k-button k-button-md k-button-outline k-rounded-md">
    <span class="k-button-icon"><span class="material-icons">arrow_back</span></span>
    <span class="k-button-text">Indietro</span>
  </button>
  <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">
    <span class="k-button-text">Avanti</span>
    <span class="k-button-icon"><span class="material-icons">arrow_forward</span></span>
  </button>
</div>
```

### BeccariaFilterDrawer
Pannello filtri laterale a comparsa da destra (50vw). Contiene un form TelerikForm con campi filtro, bottoni "Pulisci" e "Filtra".

**Parametri chiave**: `SearchBox`, `SearchButtons`, `SearchAspects`, `InnerExpanded` (apertura drawer)

```html
<!-- Bottone apertura filtri (nella toolbar della griglia) -->
<button class="k-button k-button-md k-button-outline k-rounded-md" onclick="toggleFilterDrawer()">
  <span class="k-button-icon"><span class="material-icons">filter_list</span></span>
  <span class="k-button-text">Filtri</span>
</button>

<!-- Overlay + Drawer -->
<div class="beccaria-filter-drawer-overlay" id="filterDrawerOverlay" onclick="toggleFilterDrawer()"></div>
<div class="beccaria-filter-drawer" id="filterDrawer">
  <div class="beccaria-filter-drawer-header">
    <h3>Filtri</h3>
    <button class="k-button k-button-flat" onclick="toggleFilterDrawer()">
      <span class="material-icons">close</span> Chiudi
    </button>
  </div>
  <div class="beccaria-filter-drawer-body">
    <!-- Campi filtro (usare k-form-field per ogni campo) -->
    <div class="d-flex flex-column r-gap-16">
      <div class="k-form-field">
        <label class="k-label r-text-secondary r-text-sm">Numero RGNR</label>
        <span class="k-textbox k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
          <input type="text" class="k-input-inner" placeholder="Es. 1234/2026" />
        </span>
      </div>
      <div class="k-form-field">
        <label class="k-label r-text-secondary r-text-sm">Data dal</label>
        <span class="k-datepicker k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
          <input type="text" class="k-input-inner" placeholder="gg/mm/aaaa" />
          <button class="k-input-button k-button"><span class="k-icon k-i-calendar"></span></button>
        </span>
      </div>
      <!-- ... altri campi filtro ... -->
    </div>
  </div>
  <div class="beccaria-filter-drawer-footer">
    <button class="k-button k-button-md k-button-outline k-rounded-md">
      <span class="k-button-icon"><span class="material-icons">cleaning_services</span></span>
      <span class="k-button-text">Pulisci</span>
    </button>
    <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">
      <span class="k-button-icon"><span class="material-icons">search</span></span>
      <span class="k-button-text">Filtra</span>
    </button>
  </div>
</div>

<script>
function toggleFilterDrawer() {
  document.getElementById('filterDrawer').classList.toggle('open');
  document.getElementById('filterDrawerOverlay').classList.toggle('open');
}
</script>
```

### PanelBar / PanelBarItem
Pannelli espandibili/comprimibili con header cliccabile e contenuto animato. Struttura Kendo con `k-panelbar` > `k-item` > `k-card-header` + `k-card-body`.

**Parametri chiave (PanelBarItem)**: `HeaderTemplate`, `Content`, `Expanded`, `Height`, `HideContent`

```html
<div class="k-panelbar">
  <!-- Pannello espanso -->
  <div class="k-flat k-card k-item">
    <div class="k-card-header k-state-selected" onclick="this.classList.toggle('k-state-selected'); this.nextElementSibling.classList.toggle('collapsed')">
      <h5 class="k-card-title">
        <span class="material-icons" style="font-size:20px">expand_less</span>
        <span>Dati Generali</span>
      </h5>
    </div>
    <div class="k-card-body">
      <!-- Contenuto del pannello -->
      <div style="display:grid; grid-template-columns:1fr 1fr; gap:16px">
        <div class="k-form-field">
          <label class="k-label r-text-secondary r-text-sm">Campo 1</label>
          <span class="r-text-primary">Valore 1</span>
        </div>
        <div class="k-form-field">
          <label class="k-label r-text-secondary r-text-sm">Campo 2</label>
          <span class="r-text-primary">Valore 2</span>
        </div>
      </div>
    </div>
  </div>
  <!-- Pannello compresso -->
  <div class="k-flat k-card k-item">
    <div class="k-card-header" onclick="this.classList.toggle('k-state-selected'); this.nextElementSibling.classList.toggle('collapsed')">
      <h5 class="k-card-title">
        <span class="material-icons" style="font-size:20px">expand_more</span>
        <span>Dettagli Aggiuntivi</span>
      </h5>
    </div>
    <div class="k-card-body collapsed">
      <!-- Contenuto nascosto -->
    </div>
  </div>
</div>
```

### BeccariaGridSplittedPageLayout
Layout pagina con splitter orizzontale: un pannello laterale opzionale (sinistra o destra) e un'area contenuto principale. Il pannello può essere nascosto.

**Parametri chiave**: `SidePanel`, `Position` (Left/Right), `IsPanelVisible`, `PercentagePanelSize`

```html
<div class="k-splitter">
  <!-- Pannello laterale sinistro (opzionale, nascondere con style="display:none" se non visibile) -->
  <div class="k-pane" style="width: 35%; min-width: 0">
    <div class="r-p-16 scrollable grid-page-container">
      <!-- Contenuto pannello laterale (es. albero, lista, dettaglio) -->
    </div>
  </div>
  <!-- Barra separatore -->
  <div class="k-splitbar">
    <!-- Indicatore drag -->
  </div>
  <!-- Contenuto principale -->
  <div class="k-pane" style="flex: 1">
    <div class="grid-page-container">
      <div class="grid-page-container-header"><!-- Header --></div>
      <div class="grid-page-container-body"><!-- Griglia --></div>
      <div class="grid-page-container-footer"><!-- Paginazione --></div>
    </div>
  </div>
</div>
```

### BeccariaSeparator
Separatore verticale sottile per dividere visivamente gruppi di elementi in una toolbar o header.

```html
<span class="beccaria-separator"></span>
```

Uso tipico in una toolbar:
```html
<div class="d-flex align-items-center r-gap-8">
  <button class="k-button k-button-md k-button-flat"><span class="material-icons">refresh</span> Aggiorna</button>
  <span class="beccaria-separator"></span>
  <button class="k-button k-button-md k-button-flat"><span class="material-icons">download</span> Esporta</button>
</div>
```

---

## 10. Toast / Snackbar (CustomSnackbarService)

Notifiche toast in basso a destra per feedback su operazioni (salvataggio, errore, warning). Simula il `CustomSnackbarService` + `SnackBarCustomAlert` del progetto.

**Severità**: `info`, `success`, `warning`, `error`

```html
<!-- Container toast (inserire una sola volta nella pagina, prima di </body>) -->
<div class="proto-toast-container" id="toastContainer"></div>

<!-- Esempio di toast già renderizzato (per mock statico) -->
<div class="proto-toast-container">
  <!-- Toast Success -->
  <div class="proto-toast proto-toast-success">
    <span class="material-icons proto-toast-icon">check_circle</span>
    <div class="proto-toast-body">
      <p class="proto-toast-title">Operazione completata</p>
      <p class="proto-toast-message">Il documento è stato salvato correttamente.</p>
    </div>
    <button class="proto-toast-close material-icons">close</button>
  </div>

  <!-- Toast Error -->
  <div class="proto-toast proto-toast-error">
    <span class="material-icons proto-toast-icon">error</span>
    <div class="proto-toast-body">
      <p class="proto-toast-title">Errore</p>
      <p class="proto-toast-message">Si è verificato un errore durante il salvataggio.</p>
    </div>
    <button class="proto-toast-close material-icons">close</button>
  </div>

  <!-- Toast Warning -->
  <div class="proto-toast proto-toast-warning">
    <span class="material-icons proto-toast-icon">warning</span>
    <div class="proto-toast-body">
      <p class="proto-toast-title">Attenzione</p>
      <p class="proto-toast-message">La sessione di modifica è già occupata da un altro utente.</p>
    </div>
    <button class="proto-toast-close material-icons">close</button>
  </div>

  <!-- Toast Info -->
  <div class="proto-toast proto-toast-info">
    <span class="material-icons proto-toast-icon">info</span>
    <div class="proto-toast-body">
      <p class="proto-toast-title">Informazione</p>
      <p class="proto-toast-message">I dati sono stati aggiornati.</p>
    </div>
    <button class="proto-toast-close material-icons">close</button>
  </div>
</div>
```

**Uso dinamico con JavaScript** — Aggiungere questo script nella pagina per creare toast interattivi:

```html
<script>
// Icone per severity
var toastIcons = { info: 'info', success: 'check_circle', warning: 'warning', error: 'error' };

/**
 * Mostra un toast notification.
 * @param {'info'|'success'|'warning'|'error'} severity
 * @param {string} title
 * @param {string} message
 * @param {number} duration - Auto-dismiss in ms (default: 5000, 0 per manuale)
 */
function showToast(severity, title, message, duration) {
  var container = document.getElementById('toastContainer');
  if (!container) return;
  var toast = document.createElement('div');
  toast.className = 'proto-toast proto-toast-' + severity;
  toast.innerHTML =
    '<span class="material-icons proto-toast-icon">' + toastIcons[severity] + '</span>' +
    '<div class="proto-toast-body">' +
      '<p class="proto-toast-title">' + title + '</p>' +
      (message ? '<p class="proto-toast-message">' + message + '</p>' : '') +
    '</div>' +
    '<button class="proto-toast-close material-icons" onclick="dismissToast(this.parentElement)">close</button>';
  container.appendChild(toast);
  if (duration !== 0) {
    setTimeout(function() { dismissToast(toast); }, duration || 5000);
  }
}

function dismissToast(el) {
  if (!el || el.classList.contains('removing')) return;
  el.classList.add('removing');
  setTimeout(function() { if (el.parentElement) el.parentElement.removeChild(el); }, 300);
}
</script>
```

**Esempio di utilizzo nei prototipi**:
```html
<!-- Bottone che mostra un toast di conferma -->
<button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md"
        onclick="showToast('success', 'Salvato', 'Il documento è stato salvato correttamente.')">
  Salva
</button>

<!-- Bottone che mostra un toast di errore -->
<button class="k-button k-button-md k-button-outline k-rounded-md"
        onclick="showToast('error', 'Errore', 'Operazione non completata. Riprovare.')">
  Simula Errore
</button>
```

### SimpleGridLayout
Layout a griglia CSS per organizzare contenuti.

```html
<div style="display:grid; grid-template-columns:1fr 1fr; gap:16px">
  <!-- Colonne -->
</div>
```

### BusyPanel / BusyCircularProgress
Indicatore di caricamento.

```html
<!-- Linear progress -->
<div class="k-progressbar k-progressbar-horizontal" style="width:100%; height:4px">
  <div class="k-progressbar-value" style="width:60%; background:var(--primary-base); height:100%; border-radius:2px"></div>
</div>

<!-- Circular progress (overlay) -->
<div style="position:absolute; inset:0; display:flex; align-items:center; justify-content:center; background:rgba(255,255,255,0.7); z-index:100">
  <div class="mud-progress-circular" style="width:40px; height:40px; color:var(--primary-base)">
    <svg viewBox="0 0 44 44"><circle cx="22" cy="22" r="20" fill="none" stroke="currentColor" stroke-width="4" stroke-dasharray="80 200" stroke-linecap="round"></circle></svg>
  </div>
</div>
```
