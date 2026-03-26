---
description: "Pattern di layout HTML per pagine AED3: page layout, form, grid, dialog, wizard. Use when: creando struttura pagina prototipo, scegliendo un layout, componendo sezioni."
---

# Layout Patterns — AED3 Prototyping

Pattern di layout delle pagine AED3 con template HTML pronti all'uso.

---

## 1. Full Page Layout (Pagina completa)

Il layout standard di una pagina AED3 operativa. Header globale → breadcrumb → titolo → contenuto.

```html
<!-- Struttura completa pagina AED3 -->
<body style="background-color:var(--neutral-150); margin:0; font-family:'Segoe UI',sans-serif; font-size:medium">
  <!-- === HEADER GLOBALE === -->
  <header style="background:linear-gradient(90deg, var(--tw-gradient-from), var(--tw-gradient-to)); color:white; height:56px; display:flex; align-items:center; padding:0 1.5rem; position:sticky; top:0; z-index:1100">
    <div class="d-flex align-items-center r-gap-16" style="width:100%">
      <!-- Logo -->
      <div class="d-flex align-items-center r-gap-8">
        <span class="material-icons" style="font-size:28px">gavel</span>
        <span style="font-weight:600; font-size:1rem">AED3</span>
      </div>
      <!-- Nav principale -->
      <nav class="d-flex align-items-center r-gap-16 flex-grow-1" style="margin-left:2rem">
        <a href="#" style="color:white; text-decoration:none; font-size:0.875rem; opacity:0.8">Home</a>
        <a href="#" style="color:white; text-decoration:none; font-size:0.875rem; opacity:1; border-bottom:2px solid white; padding-bottom:2px">Fascicoli</a>
        <a href="#" style="color:white; text-decoration:none; font-size:0.875rem; opacity:0.8">Udienze</a>
      </nav>
      <!-- User menu -->
      <div class="d-flex align-items-center r-gap-8">
        <span class="material-icons">notifications</span>
        <div class="d-flex align-items-center r-gap-8" style="cursor:pointer">
          <div style="width:32px; height:32px; border-radius:50%; background:var(--primary-400); display:flex; align-items:center; justify-content:center; font-size:0.75rem; font-weight:600">MR</div>
          <span style="font-size:0.875rem">Mario Rossi</span>
          <span class="material-icons" style="font-size:18px">expand_more</span>
        </div>
      </div>
    </div>
  </header>

  <!-- === CONTENUTO PAGINA === -->
  <main style="padding:1.5rem 2.5rem; max-width:1440px; margin:0 auto">
    <div class="page-layout-main page-layout-main-operative">
      <!-- Breadcrumb + timestamp -->
      <div class="d-flex align-items-center justify-content-between r-gap-16">
        <nav>
          <ul class="d-flex align-items-center r-gap-4" style="list-style:none; padding:0; margin:0">
            <li><a href="#" style="color:var(--text-secondary); text-decoration:none; font-size:0.875rem">Home</a></li>
            <li><span class="material-icons" style="font-size:16px; color:var(--text-secondary); vertical-align:middle">chevron_right</span></li>
            <li><span style="color:var(--text-primary); font-size:0.875rem; font-weight:600">Nome Pagina</span></li>
          </ul>
        </nav>
        <div class="d-flex align-items-center">
          <span style="color:var(--text-secondary); font-size:0.75rem">Dati aggiornati al 26/03/2026 alle 09:30</span>
        </div>
      </div>

      <!-- Titolo + azioni -->
      <div class="d-flex align-items-center justify-content-between" style="margin:1rem 0">
        <div>
          <h1 style="font-size:1.5rem; font-weight:600; color:var(--text-primary); margin:0">Titolo Pagina</h1>
          <p style="font-size:0.875rem; color:var(--text-secondary); margin:0.5rem 0 0">Sottotitolo descrittivo</p>
        </div>
        <div class="d-flex r-gap-8">
          <!-- Pulsanti azione pagina -->
          <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">
            <span class="material-icons" style="font-size:18px; margin-right:4px">add</span>Nuova Azione
          </button>
        </div>
      </div>

      <!-- Contenuto pagina -->
      <div class="page-container" style="background-color:transparent">
        <!-- QUI VA IL CONTENUTO SPECIFICO DELLA PAGINA -->
      </div>
    </div>
  </main>
</body>
```

---

## 2. Grid Page Layout (Lista con griglia)

Pagina con filtri collassabili, toolbar, griglia dati e paginazione.

```html
<div class="page-container" style="background-color:transparent">
  <!-- Filtri (toggle) -->
  <div id="filters-panel" style="display:none; margin-bottom:1rem">
    <div style="background:white; border:1px solid var(--stroke-light); border-radius:0.25rem; padding:1rem">
      <div class="d-flex align-items-center justify-content-between" style="margin-bottom:1rem">
        <h4 style="font-weight:600; font-size:0.875rem; margin:0">Filtri</h4>
        <button class="k-button k-button-flat k-button-sm" onclick="document.getElementById('filters-panel').style.display='none'">
          <span class="material-icons" style="font-size:18px">close</span>
        </button>
      </div>
      <div class="d-flex flex-wrap" style="gap:1rem">
        <div style="flex:1; min-width:200px">
          <label style="font-size:0.75rem; color:var(--text-secondary); display:block; margin-bottom:4px">Campo filtro 1</label>
          <span class="k-textbox k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
            <input type="text" class="k-input-inner" placeholder="Filtra..." />
          </span>
        </div>
        <div style="flex:1; min-width:200px">
          <label style="font-size:0.75rem; color:var(--text-secondary); display:block; margin-bottom:4px">Campo filtro 2</label>
          <span class="k-combobox k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
            <input type="text" class="k-input-inner" placeholder="Seleziona..." />
            <button class="k-input-button k-button"><span class="k-icon k-i-arrow-s"></span></button>
          </span>
        </div>
      </div>
      <div class="d-flex justify-content-end" style="gap:0.5rem; margin-top:1rem">
        <button class="k-button k-button-md k-button-outline k-rounded-md">Pulisci</button>
        <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">Applica</button>
      </div>
    </div>
  </div>

  <!-- Toolbar -->
  <div class="d-flex align-items-center justify-content-between" style="margin-bottom:0.5rem">
    <div class="d-flex align-items-center" style="gap:0.5rem">
      <button class="k-button k-button-md k-button-outline k-rounded-md" onclick="document.getElementById('filters-panel').style.display = document.getElementById('filters-panel').style.display === 'none' ? 'block' : 'none'">
        <span class="material-icons" style="font-size:18px">filter_list</span> Filtri
      </button>
      <span class="k-textbox k-input k-input-outline k-input-sm k-rounded-md" style="width:250px">
        <span style="padding:0 8px; display:flex; align-items:center"><span class="material-icons" style="font-size:18px; color:var(--text-secondary)">search</span></span>
        <input type="text" class="k-input-inner" placeholder="Cerca..." />
      </span>
    </div>
    <div class="d-flex" style="gap:0.5rem">
      <button class="k-button k-button-md k-button-flat" title="Esporta"><span class="material-icons">download</span></button>
    </div>
  </div>

  <!-- Griglia -->
  <div style="background:white; border:1px solid var(--stroke-light); border-radius:0.25rem; overflow:hidden">
    <!-- INSERIRE TABELLA k-grid QUI (vedi ui-kit-components.instructions.md sezione Grid) -->
  </div>
</div>
```

---

## 3. Form Page Layout (Pagina con form)

Pagina per inserimento/modifica dati con form organizzato in sezioni.

```html
<div class="page-container" style="background-color:transparent">
  <div class="form-page-container">
    <!-- Sezione 1 -->
    <div style="background:white; border:1px solid var(--stroke-light); border-radius:0.25rem; padding:1.5rem; margin-bottom:1rem">
      <h3 style="font-size:1rem; font-weight:600; color:var(--text-primary); margin:0 0 1rem">Dati Generali</h3>
      <div style="display:grid; grid-template-columns:1fr 1fr; gap:1rem">
        <!-- Campo 1 -->
        <div class="k-form-field" style="display:flex; flex-direction:column">
          <label class="k-label" style="font-size:0.75rem; color:var(--text-secondary); margin-bottom:4px">Nome</label>
          <span class="k-textbox k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
            <input type="text" class="k-input-inner" value="Mario" />
          </span>
        </div>
        <!-- Campo 2 -->
        <div class="k-form-field" style="display:flex; flex-direction:column">
          <label class="k-label" style="font-size:0.75rem; color:var(--text-secondary); margin-bottom:4px">Cognome</label>
          <span class="k-textbox k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
            <input type="text" class="k-input-inner" value="Rossi" />
          </span>
        </div>
        <!-- Campo data -->
        <div class="k-form-field" style="display:flex; flex-direction:column">
          <label class="k-label" style="font-size:0.75rem; color:var(--text-secondary); margin-bottom:4px">Data Nascita</label>
          <span class="k-datepicker k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
            <input type="text" class="k-input-inner" value="15/06/1985" />
            <button class="k-input-button k-button"><span class="k-icon k-i-calendar"></span></button>
          </span>
        </div>
        <!-- Campo select -->
        <div class="k-form-field" style="display:flex; flex-direction:column">
          <label class="k-label" style="font-size:0.75rem; color:var(--text-secondary); margin-bottom:4px">Ruolo</label>
          <span class="k-combobox k-input k-input-outline k-input-md k-rounded-md" style="width:100%">
            <input type="text" class="k-input-inner" value="Magistrato" />
            <button class="k-input-button k-button"><span class="k-icon k-i-arrow-s"></span></button>
          </span>
        </div>
      </div>
    </div>

    <!-- Sezione 2 -->
    <div style="background:white; border:1px solid var(--stroke-light); border-radius:0.25rem; padding:1.5rem; margin-bottom:1rem">
      <h3 style="font-size:1rem; font-weight:600; color:var(--text-primary); margin:0 0 1rem">Dettagli Fascicolo</h3>
      <!-- Altri campi -->
    </div>

    <!-- Barra azioni form (sticky bottom) -->
    <div style="position:sticky; bottom:0; background:white; border-top:1px solid var(--stroke-light); padding:0.75rem 1.5rem; display:flex; justify-content:flex-end; gap:0.5rem; z-index:10">
      <button class="k-button k-button-md k-button-outline k-rounded-md">Annulla</button>
      <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">Salva</button>
    </div>
  </div>
</div>
```

---

## 4. Dialog Layout (Modale)

Dialog modale centrata con header, body scorrevole e footer con azioni.

```html
<!-- Overlay -->
<div class="mud-overlay" id="dialog-overlay" style="position:fixed; inset:0; z-index:1300; display:flex; align-items:center; justify-content:center; background:rgba(0,0,0,0.5)">
  <div class="mud-dialog" style="background:white; border-radius:0.5rem; width:700px; max-height:80vh; display:flex; flex-direction:column; box-shadow:var(--tw-shadow)">
    <!-- Header -->
    <div style="display:flex; align-items:center; justify-content:space-between; padding:1rem 1.5rem; border-bottom:1px solid var(--stroke-light)">
      <h3 style="font-size:1rem; font-weight:600; margin:0">Titolo Dialog</h3>
      <button class="k-button k-button-flat" onclick="document.getElementById('dialog-overlay').style.display='none'">
        <span class="material-icons">close</span>
      </button>
    </div>
    <!-- Body -->
    <div style="padding:1.5rem; overflow-y:auto; flex:1">
      <!-- Contenuto form/dettaglio -->
    </div>
    <!-- Footer -->
    <div style="display:flex; justify-content:flex-end; gap:0.5rem; padding:0.75rem 1.5rem; border-top:1px solid var(--stroke-light)">
      <button class="k-button k-button-md k-button-outline k-rounded-md" onclick="document.getElementById('dialog-overlay').style.display='none'">Annulla</button>
      <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">Conferma</button>
    </div>
  </div>
</div>
```

---

## 5. Wizard Layout (Multi-step)

Wizard a pagina intera per flussi multi-step.

```html
<div class="app-fullscreen-wizard" style="width:100vw; height:100vh; display:flex; flex-direction:column; background:var(--neutral-150)">
  <!-- Header wizard -->
  <div style="background:white; padding:1rem 2rem; border-bottom:1px solid var(--stroke-light); display:flex; align-items:center; justify-content:space-between">
    <h2 style="font-size:1.25rem; font-weight:600; margin:0">Nome Wizard</h2>
    <button class="k-button k-button-flat"><span class="material-icons">close</span> Chiudi</button>
  </div>
  <!-- Steps indicator -->
  <nav style="background:white; padding:1rem 2rem; border-bottom:1px solid var(--stroke-light)">
    <ul class="d-flex align-items-center justify-content-center" style="list-style:none; padding:0; margin:0; gap:2rem">
      <li class="d-flex flex-column align-items-center" style="gap:4px">
        <span style="width:32px; height:32px; border-radius:50%; background:var(--status-success-primary); color:white; display:flex; align-items:center; justify-content:center"><span class="material-icons" style="font-size:18px">check</span></span>
        <span style="font-size:0.75rem; color:var(--status-success-primary)">Step 1</span>
      </li>
      <li style="flex:1; max-width:80px; height:2px; background:var(--primary-base)"></li>
      <li class="d-flex flex-column align-items-center" style="gap:4px">
        <span style="width:32px; height:32px; border-radius:50%; background:var(--primary-base); color:white; display:flex; align-items:center; justify-content:center; font-weight:600">2</span>
        <span style="font-size:0.75rem; font-weight:600; color:var(--primary-base)">Step 2</span>
      </li>
      <li style="flex:1; max-width:80px; height:2px; background:var(--graph-color-grey-300)"></li>
      <li class="d-flex flex-column align-items-center" style="gap:4px">
        <span style="width:32px; height:32px; border-radius:50%; background:var(--neutral-50); color:var(--text-secondary); display:flex; align-items:center; justify-content:center">3</span>
        <span style="font-size:0.75rem; color:var(--text-secondary)">Step 3</span>
      </li>
    </ul>
  </nav>
  <!-- Contenuto step -->
  <div style="flex:1; overflow-y:auto; padding:2rem">
    <!-- Contenuto del passaggio corrente -->
  </div>
  <!-- Footer navigazione -->
  <div style="background:white; border-top:1px solid var(--stroke-light); padding:0.75rem 2rem; display:flex; justify-content:space-between">
    <button class="k-button k-button-md k-button-outline k-rounded-md"><span class="material-icons" style="font-size:18px">arrow_back</span> Indietro</button>
    <button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md">Avanti <span class="material-icons" style="font-size:18px">arrow_forward</span></button>
  </div>
</div>
```

---

## 6. Master-Detail Layout (Split)

Pagina divisa: lista a sinistra, dettaglio a destra.

```html
<div class="page-container" style="display:flex; gap:1rem; height:calc(100vh - 200px)">
  <!-- Master (lista) -->
  <div style="width:400px; min-width:350px; background:white; border:1px solid var(--stroke-light); border-radius:0.25rem; overflow-y:auto">
    <div style="padding:0.75rem; border-bottom:1px solid var(--stroke-light)">
      <span class="k-textbox k-input k-input-outline k-input-sm k-rounded-md" style="width:100%">
        <span style="padding:0 8px; display:flex; align-items:center"><span class="material-icons" style="font-size:18px; color:var(--text-secondary)">search</span></span>
        <input type="text" class="k-input-inner" placeholder="Cerca..." />
      </span>
    </div>
    <!-- Lista elementi -->
    <div>
      <div style="padding:0.75rem 1rem; border-bottom:1px solid var(--stroke-light); cursor:pointer; background:var(--primary-50)">
        <div style="font-weight:600; font-size:0.875rem">RGNR 1234/2026</div>
        <div style="font-size:0.75rem; color:var(--text-secondary)">Rossi Mario - Furto aggravato</div>
      </div>
      <div style="padding:0.75rem 1rem; border-bottom:1px solid var(--stroke-light); cursor:pointer">
        <div style="font-weight:600; font-size:0.875rem">RGNR 5678/2026</div>
        <div style="font-size:0.75rem; color:var(--text-secondary)">Bianchi Luigi - Truffa</div>
      </div>
    </div>
  </div>
  <!-- Detail -->
  <div style="flex:1; background:white; border:1px solid var(--stroke-light); border-radius:0.25rem; overflow-y:auto; padding:1.5rem">
    <h3 style="font-size:1.125rem; font-weight:600; margin:0 0 1rem">Dettaglio Fascicolo</h3>
    <!-- Contenuto dettaglio -->
  </div>
</div>
```

---

## 7. Right Overlay Panel

Pannello che scorre da destra sopra il contenuto (per dettagli contestuali).

```html
<!-- Aggiungere sul body/container della pagina -->
<div id="right-panel" style="display:none; position:fixed; inset:0; z-index:1002; background:rgba(0,0,0,0.5)">
  <div style="position:absolute; right:0; top:0; bottom:0; width:500px; background:white; overflow-y:auto; box-shadow:var(--tw-shadow)">
    <!-- Header pannello -->
    <div style="display:flex; align-items:center; justify-content:space-between; padding:1rem 1.5rem; border-bottom:1px solid var(--stroke-light); position:sticky; top:0; background:white; z-index:1">
      <h3 style="font-size:1rem; font-weight:600; margin:0">Titolo Pannello</h3>
      <button class="k-button k-button-flat" onclick="document.getElementById('right-panel').style.display='none'">
        <span class="material-icons">close</span>
      </button>
    </div>
    <!-- Contenuto -->
    <div style="padding:1.5rem">
      <!-- Dettagli, form, etc. -->
    </div>
  </div>
</div>
```
