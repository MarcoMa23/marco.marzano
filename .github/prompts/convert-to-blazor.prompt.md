---
description: "Convertire un prototipo HTML approvato in scaffolding di componenti Blazor con i componenti AED3/Beccaria/XLibrary corretti."
agent: "agent"
tools: [read, edit, search, web, execute,browser,agent,todo]
argument-hint: "Percorso del prototipo da convertire (es. prototypes/nome-prototipo/)"
---

# Converti Prototipo in Blazor — AED3

Converte un prototipo HTML approvato in scaffolding di componenti Blazor utilizzando il UI Kit AED3.

## Istruzioni per l'agente

### Step 1 — Identifica il prototipo
Chiedi all'utente quale prototipo convertire:
> **Quale prototipo vuoi convertire in Blazor?**
> Indica il percorso della cartella (es. `prototypes/elenco-fascicoli/`)

Leggi tutti i file HTML del prototipo e il README.md.

### Step 2 — Carica la mappatura componenti
Leggi [component-mapping.instructions.md](../instructions/component-mapping.instructions.md) per la mappatura HTML → Blazor.

### Step 3 — Analizza il prototipo
Per ogni pagina HTML del prototipo, identifica:
1. **Layout usato** → quale componente layout Blazor (AEDPageLayout, BeccariaGridPageLayout, etc.)
2. **Input fields** → AEDTextBox, AEDDateBox, AEDComboBox, etc.
3. **Grid/tabelle** → TelerikGrid con GridColumn
4. **Pulsanti** → BeccariaButton, AEDRelayButton, AEDMenuButton
5. **Dialog** → MudDialog / AEDPageDialogLayout
6. **Alert** → AEDAlert con tipo e dimensione
7. **Status chip** → con le classi r-bg-status-*
8. **Navigazione** → Tab, Wizard, Breadcrumb

### Step 4 — Genera scaffolding Blazor
Per ogni pagina, genera:

**File .razor**:
```razor
@page "/route-pagina"
@inherits AEDProjectComponentBase
@* Componente generato da prototipo: [nome-prototipo] *@

<AEDPageLayout Target="@this" Header="@Header" SubHeader="@SubHeader"
               PageLayoutVariant="AEDPageLayoutBase.AEDPageLayoutVariant.FullPage">
    <AEDPageLayoutContent>
        @* Contenuto convertito dal prototipo *@
    </AEDPageLayoutContent>
    <AEDPageLayoutHeaderCommands>
        @* Pulsanti azione header *@
    </AEDPageLayoutHeaderCommands>
</AEDPageLayout>
```

**File .razor.cs** (code-behind):
```csharp
public partial class NomePagina : AEDProjectComponentBase
{
    // Parametri
    [Parameter] public string? Header { get; set; } = "Titolo Pagina";
    [Parameter] public string? SubHeader { get; set; } = "Sottotitolo";

    // Servizi
    // [Inject] public INomeServizio NomeServizio { get; set; }

    // Comandi
    // public RelayCommand SalvaCommand => ...

    // Dati
    // public ObservableCollection<TipoDto> Items { get; set; }

    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();
        // TODO: Caricare dati
    }
}
```

### Step 5 — Genera il report di conversione
Produci un report che elenca:
- File Blazor generati con il percorso suggerito nel progetto AED3
- Componenti utilizzati (con link alla documentazione)
- Servizi da iniettare (placeholder)
- TODO e note per lo sviluppatore
- Eventuali elementi del prototipo non mappabili automaticamente

### Regole di Conversione
1. Usare la variante `FormItem` per gli input dentro form (AEDTextBoxFormItem, etc.)
2. Mantenere le classi CSS `r-*` nella proprietà `Class` dei componenti
3. I dati mock diventano proprietà del ViewModel con [TODO] per la logica reale
4. I click handler diventano `RelayCommand` o `EventCallback`
5. Le griglie Telerik usano `TelerikGridDataBridge` per il data binding
6. I dialog usano il pattern `MudDialogService.ShowAsync<TipoDialog>()`
