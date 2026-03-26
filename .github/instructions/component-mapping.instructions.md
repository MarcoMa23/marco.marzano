---
description: "Mappatura bidirezionale Blazor Component ↔ HTML per prototipi e conversione. Use when: convertendo prototipo HTML in Blazor, generando HTML da componenti Blazor, identificando componenti da DOM."
---

# Component Mapping — Blazor ↔ HTML

Mappatura bidirezionale per la conversione tra componenti Blazor AED3 e HTML prototipo.

> Direzione **Blazor → HTML**: usata quando si genera un prototipo partendo dalla conoscenza dei componenti
> Direzione **HTML → Blazor**: usata quando si converte un prototipo approvato in codice Blazor

---

## Input Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<AEDTextBox Value="@v" Placeholder="..." />` | `<span class="k-textbox k-input k-input-outline k-input-md k-rounded-md"><input class="k-input-inner" .../></span>` | Wrappa BeccariaTextBox → TelerikTextBox |
| `<AEDTextBoxFormItem Label="Nome" .../>` | `<div class="k-form-field"><label class="k-label r-text-secondary r-text-sm">Nome</label><span class="k-textbox ..."><input .../></span></div>` | FormItem = label + input |
| `<AEDTextAreaBox Value="@v" />` | `<span class="k-textarea k-input k-input-outline"><textarea class="k-input-inner" rows="4"></textarea></span>` | |
| `<AEDNumericBox Value="@v" />` | `<span class="k-numerictextbox k-input k-input-outline"><input class="k-input-inner" type="text" /><span class="k-input-spinner">...</span></span>` | |
| `<AEDDateBox Value="@d" Format="dd/MM/yyyy" />` | `<span class="k-datepicker k-input k-input-outline"><input class="k-input-inner" /><button class="k-input-button"><span class="k-icon k-i-calendar"></span></button></span>` | |
| `<AEDDateTimeBox Value="@dt" />` | `<span class="k-datetimepicker k-input k-input-outline">...</span>` | Come DateBox con orario |
| `<AEDTimeBox Value="@t" />` | `<span class="k-timepicker k-input k-input-outline">...<span class="k-icon k-i-clock"></span></span>` | |
| `<AEDComboBox Data="@items" Value="@v" TextField="Name" />` | `<span class="k-combobox k-input k-input-outline"><input class="k-input-inner" /><button class="k-input-button"><span class="k-icon k-i-arrow-s"></span></button></span>` | |
| `<AEDDropDownList Data="@items" Value="@v" />` | `<span class="k-dropdownlist k-picker k-picker-outline">...</span>` | Senza ricerca |
| `<AEDMultiSelect Data="@items" Value="@v" />` | `<div class="k-multiselect k-input k-input-outline"><div class="k-input-values"><span class="k-chip">...</span></div></div>` | Con chip |
| `<AEDLookupBox Value="@v" />` | `<div class="d-flex r-gap-8"><span class="k-textbox"><input readonly /></span><button>🔍</button></div>` | Input + pulsante cerca |
| `<AEDCheckBox Value="@b" Label="..." />` | `<label class="k-checkbox-label"><input type="checkbox" class="k-checkbox" /><span>Label</span></label>` | |
| `<AEDSwitch Value="@b" />` | `<span class="k-switch k-switch-md k-switch-on"><span class="k-switch-track"><span class="k-switch-thumb"></span></span></span>` | |
| `<AEDMaskedTextBox Mask="..." />` | `<span class="k-maskedtextbox k-input k-input-outline"><input class="k-input-inner" /></span>` | |

---

## Layout Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<AEDPageLayout Header="Titolo" SubHeader="Sub">` | `<div class="page-layout-main page-layout-main-operative"><!-- breadcrumb + titolo + contenuto --></div>` | Vedi layout-patterns.instructions.md §1 |
| `<AEDPageLayoutContent>` | Contenuto dentro `<div class="page-container">` | Child di AEDPageLayout |
| `<AEDSectionContainer Title="...">` | `<div class="r-bg-neutral-00 r-rounded r-p-16" style="border:1px solid var(--stroke-light)"><h3>Titolo</h3>...</div>` | Sezione con bordo |
| `<AEDAccordion>` / `<AEDExpandedPanel>` | `<div class="mud-expand-panel page-layout-expandable-panel">...</div>` | Pannello espandibile |
| `<AEDOverlayPanel>` | `<div class="mud-overlay mud-rightoverlay">...</div>` | Pannello laterale |
| `<SimpleGridLayout Columns="1fr 1fr" Gap="16px">` | `<div style="display:grid; grid-template-columns:1fr 1fr; gap:16px">` | Layout griglia CSS |
| `<AEDStickyWrapper>` | `<div style="position:sticky; top:0; z-index:10">` | Wrapper sticky |

---

## Grid Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<TelerikGrid Data="@data">` | `<div class="k-grid"><div class="k-grid-header"><table>...</table></div><div class="k-grid-content"><table>...</table></div></div>` | Vedi componente Grid nel catalogo |
| `<GridColumn Field="@p" Title="Colonna">` | `<th class="k-table-th k-header"><span class="k-column-title">Colonna</span></th>` + `<td class="k-table-td">Valore</td>` | |
| `<AEDTreeGrid>` | `<div class="tree-grid"><div class="k-panelbar">...</div></div>` | Griglia ad albero |
| `<AEDGridSearchBox>` | `<span class="k-textbox k-input k-input-outline k-input-sm"><input placeholder="Cerca..." /></span>` | Con icona search |
| `<GridCommandColumn>` | `<td class="k-table-td"><button class="k-button k-button-flat"><span class="material-icons">more_vert</span></button></td>` | Colonna azioni |

---

## Button & Menu Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<BeccariaButton Command="@cmd" Caption="Testo" Icon="@Icons.Material.Filled.Add" Variant="Variant.Filled">` | `<button class="k-button k-button-md k-button-solid k-button-solid-primary k-rounded-md"><span class="material-icons">add</span> Testo</button>` | |
| `<AEDRelayButton Command="@cmd" Caption="Testo" Icon="..." Variant="Variant.Text">` | `<button class="k-button k-button-md k-button-flat"><span class="material-icons">icon</span> Testo</button>` | Variante flat |
| `<AEDMenuButton Items="@menuItems">` | `<div class="dropdown"><button>Azioni ▾</button><div class="k-popup"><ul class="k-menu-group">...</ul></div></div>` | Con dropdown |
| `<AEDMenuMore Items="@items">` | `<button class="k-button k-button-flat"><span class="material-icons">more_vert</span></button>` + popup | Tre puntini |
| `<AEDMenuGroup Caption="Gruppo">` | `<li class="k-menu-group-header r-text-sm r-text-secondary">Gruppo</li>` | Header nel menu |
| `<AEDMenuDivider />` | `<li class="k-separator" style="border-top:1px solid var(--stroke-light)"></li>` | Separatore menu |

---

## Common Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<AEDAlert Type="Info" Size="Slim" Message="...">` | `<div class="aed-alert aed-alert-slim aed-alert-info"><div style="border-left:4px solid var(--primary-base)">...</div></div>` | Slim=no icon |
| `<AEDAlert Type="Warning" Size="Medium">` | `<div class="aed-alert aed-alert-medium aed-alert-warning"><span class="material-icons">warning</span>...</div>` | Con icona |
| `<AEDAlert Type="Error" Size="Large" Title="..." Message="...">` | `<div class="aed-alert aed-alert-large aed-alert-error">...<strong>Title</strong><p>Message</p></div>` | Con titolo |
| `<AEDLabel Typo="h1" Text="Titolo" Class="r-typo-h4">` | `<span class="r-typo-h4" style="font-weight:600">Titolo</span>` | |
| `<AEDLabel Typo="body2" Text="Sub" Class="r-text-secondary">` | `<span style="font-size:0.875rem; color:var(--text-secondary)">Sub</span>` | |
| `<AEDChipMonitorComunicazioneAllaPG Stato="InBozza">` | `<span class="mud-chip r-bg-status-inbozza" style="border-radius:1rem; padding:0.25rem 1rem">In Bozza</span>` | Status chip |

---

## Dialog Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<MudDialog>` / `<AEDPageDialogLayout>` | `<div class="mud-overlay"><div class="mud-dialog">...</div></div>` | Vedi layout-patterns §4 |
| `<DialogTitle>` | `<div class="mud-dialog-title">...</div>` | |
| `<DialogContent>` | `<div class="mud-dialog-content">...</div>` | |
| `<DialogActions>` | `<div class="mud-dialog-actions">...</div>` | |

---

## Navigation Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<AEDStructuralNavigator>` | `<nav class="mud-breadcrumbs"><ul>...</ul></nav>` | Breadcrumb |
| `<TelerikTabStrip>` + `<TabStripTab>` | `<div class="k-tabstrip"><ul class="k-tabstrip-items"><li class="k-item">...</li></ul><div class="k-tabstrip-content">...</div></div>` | Tab |
| `<MetaWizard>` + `<MetaWizardStep>` | `<div class="metawizard-stepper"><div class="k-step k-step-current"><span class="k-step-indicator">1</span><span class="k-step-label">Label</span></div>...</div>` | Stepper orizzontale Telerik con label e contatore |

---

## Beccaria Layout Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<BeccariaFormPageLayout Target="@this" Header="@h" Form="@f">` | `<div class="form-page-container"><div class="form-page-container-header">...</div><div class="form-page-container-body-area">...</div></div>` | |
| `<BeccariaGridPageLayout Target="@this" Header="@h" Filter="@f" Grid="@g">` | `<div class="grid-page-container">...</div>` | Con filtri toggle |
| `<BeccariaFilter>` | `<div class="beccaria-filter-drawer">...<div class="beccaria-filter-drawer-header"><h3>Filtri</h3></div>...<div class="beccaria-filter-drawer-footer">Pulisci/Filtra</div></div>` | Drawer laterale da destra, 50vw |
| `<BeccariaLayoutContent>` | Container principal con busy panel e error viewer | |
| `<BeccariaSplitterController>` / `<BeccariaGridSplittedPageLayout>` | `<div class="k-splitter"><div class="k-pane">pannello</div><div class="k-splitbar"></div><div class="k-pane">contenuto</div></div>` | Layout splitter con pannello laterale opzionale |
| `<BeccariaSeparator />` | `<span class="beccaria-separator"></span>` | Separatore verticale 1px |

---

## Toast / Snackbar Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `CustomSnackbarService.ShowSuccess(title, msg)` | `showToast('success', title, msg)` | Funzione JS per toast interattivi |
| `CustomSnackbarService.ShowError(title, msg)` | `showToast('error', title, msg)` | |
| `CustomSnackbarService.ShowWarning(title, msg)` | `showToast('warning', title, msg)` | |
| `CustomSnackbarService.ShowInfo(title, msg)` | `showToast('info', title, msg)` | |
| `<SnackBarCustomAlert Severity="Success" Title="...">` | `<div class="proto-toast proto-toast-success">...</div>` | Toast statico renderizzato |

---

## PanelBar Components

| Blazor Component | HTML Prototipo | Note |
|-----------------|----------------|------|
| `<PanelBar>` | `<div class="k-panelbar">...</div>` | Container pannelli espandibili |
| `<PanelBarItem HeaderTemplate="@h" Content="@c" Expanded="true">` | `<div class="k-flat k-card k-item"><div class="k-card-header k-state-selected">header</div><div class="k-card-body">content</div></div>` | Item espandibile/comprimibile |

---

## Regole di Conversione HTML → Blazor

Quando si converte un prototipo HTML in componenti Blazor:

1. **Identificare il layout**: cercare `page-layout-main` → `AEDPageLayout`, `form-page-container` → `BeccariaFormPageLayout`, `grid-page-container` → `BeccariaGridPageLayout`
2. **Mappare gli input**: ogni `k-textbox` → `AEDTextBox`, `k-datepicker` → `AEDDateBox`, ecc.
3. **Estrarre i FormItem**: se c'è una `<label class="k-label">` seguita da un input → usare la variante `FormItem` (es. `AEDTextBoxFormItem`)
4. **Mappare i bottoni**: `k-button-solid-primary` → `Variant.Filled`, `k-button-outline` → `Variant.Outlined`, `k-button-flat` → `Variant.Text`
5. **Mappare le griglie**: `k-grid` → `TelerikGrid`, ogni `k-table-th` → `GridColumn`
6. **Mappare i dialog**: `mud-dialog` → `MudDialog` o `AEDPageDialogLayout`
7. **Preservare le classi CSS**: le classi `r-*`, `k-*`, Bootstrap devono rimanere nella proprietà `Class` dei componenti Blazor
8. **Aggiungere binding**: sostituire i valori statici con `@bind-Value`, `@onclick`, `EventCallback`
9. **Creare il code-behind**: aggiungere `@code { }` o file `.razor.cs` per logica, comandi, servizi
10. **Iniettare i servizi**: `[Inject]` per i servizi necessari, `[Parameter]` per i parametri del componente
