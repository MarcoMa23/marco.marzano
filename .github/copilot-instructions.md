# AED3 Prototyping System

## Scopo

Questo workspace serve per generare **prototipi HTML interattivi** fedeli al design system AED3 (piattaforma gestionale penale del Ministero della Giustizia italiano).

I prototipi vengono creati partendo dalle pagine live della piattaforma AED3, catturate tramite il **Browser tool integrato** di VS Code, e possono poi essere convertiti semi-automaticamente in componenti Blazor.

## Stack tecnologico di riferimento

- **Framework**: Blazor WebAssembly (.NET 8)
- **UI Libraries**: Telerik Blazor, MudBlazor, Bootstrap 5
- **Design System**: Restyle (classi `r-*`), palette AED3, Kendo theme
- **Icone**: Material Icons, Kendo Font Icons
- **Component Libraries**: AED3.Client.Kit, Beccaria.Client.Core.Components, XLibrary2.EAF

## Tool Principale: Browser Integrato

Il **Browser tool integrato** di VS Code è lo strumento centrale del flusso di prototipazione. Viene usato per:
- Navigare le pagine AED3 live (con autenticazione)
- Catturare screenshot e DOM renderizzato
- Verificare visivamente i prototipi generati
- Estrarre stili computati (computed CSS) dalla pagina live

Tools disponibili: `click_element`, `drag_element`, `navigate_page`, `read_page`, `screenshot_page`, `type_in_page`, `hover_element`, `open_browser_page`, `run_playwright_code`.

## Regole di generazione prototipi

1. **Usare SEMPRE le classi CSS del progetto** — classi `r-*` (restyle), `k-*` (Kendo/Telerik), `mud-*` (MudBlazor), Bootstrap utilities
2. **Mai inventare stili custom** — se serve uno stile non presente, segnalarlo come gap nel report
3. **Rispettare la palette colori** definita nelle CSS variables (`--primary-*`, `--neutral-*`, `--status-*`, `--graph-color-*`)
4. **Seguire i pattern di layout** AED3: `AEDPageLayout` (header → breadcrumb → titolo → contenuto)
5. **Dati mock realistici** per il dominio giudiziario (nomi italiani, numeri RGNR/RG, date, stati procedimentali)
6. **CSS ibrido**: combinare la knowledge base CSS (file `assets/css/aed3-prototype.css`) con gli stili catturati live dal browser durante lo scan

## Indice dei file di supporto

### Instructions (Knowledge Base)
| File | Contenuto |
|------|-----------|
| [instructions/ui-kit-components.instructions.md](.github/instructions/ui-kit-components.instructions.md) | Catalogo completo componenti AED3, Beccaria, XLibrary con HTML equivalente |
| [instructions/css-design-tokens.instructions.md](.github/instructions/css-design-tokens.instructions.md) | Variabili CSS, palette colori, tipografia, utility classes `r-*` |
| [instructions/layout-patterns.instructions.md](.github/instructions/layout-patterns.instructions.md) | Pattern di layout pagina con template HTML |
| [instructions/component-mapping.instructions.md](.github/instructions/component-mapping.instructions.md) | Mappatura bidirezionale Blazor Component ↔ HTML per prototipi |
| [instructions/prototyping-guidelines.instructions.md](.github/instructions/prototyping-guidelines.instructions.md) | Linee guida operative per la generazione prototipi |
| [instructions/login-portale.instructions.md](.github/instructions/login-portale.instructions.md) | URL portale, utenze e profili disponibili per l'accesso |
| [instructions/navigation-sitemap.instructions.md](.github/instructions/navigation-sitemap.instructions.md) | Regole sitemap flat URL ↔ componente ↔ titolo (source of truth: `sitemap.json`, priorita ai `PageDirective` nei page components) |
### Prompts (Flussi guidati)
| File | Quando usarlo |
|------|---------------|
| [prompts/scan-page.prompt.md](.github/prompts/scan-page.prompt.md) | Acquisire una pagina AED3 dal browser integrato come punto di partenza |
| [prompts/generate-prototype.prompt.md](.github/prompts/generate-prototype.prompt.md) | Generare un nuovo prototipo HTML da una descrizione |
| [prompts/convert-to-blazor.prompt.md](.github/prompts/convert-to-blazor.prompt.md) | Convertire un prototipo HTML in scaffolding Blazor |
| [prompts/refine-prototype.prompt.md](.github/prompts/refine-prototype.prompt.md) | Modificare un prototipo esistente |
| [prompts/update-sitemap.prompt.md](.github/prompts/update-sitemap.prompt.md) | Aggiornare periodicamente `sitemap.json` estraendo route/titoli dal codice AED3 |

### Agents
| File | Funzione |
|------|----------|
| [agents/prototype-builder.agent.md](.github/agents/prototype-builder.agent.md) | Agent conversazionale per il flusso completo di prototipazione guidata |

### Templates e Assets
| Cartella | Contenuto |
|----------|-----------|
| `templates/` | Template HTML base per prototipi (page layout, dialog, grid, workflow multi-pagina) |
| `assets/css/` | CSS consolidato del design system AED3 |
| `prototypes/` | Cartella output per i prototipi generati |
| `prototypes/_example/` | Prototipo di esempio funzionante |

## Flusso di lavoro tipico

1. **Apri il browser integrato** e naviga alla pagina AED3 di interesse
2. **Usa il prompt `/scan-page`** per catturare la pagina e generare un report
3. **Descrivi il flusso desiderato** in linguaggio naturale (nuova funzionalità, modifica, nuovo workflow)
4. **Usa `/generate-prototype`** per generare il prototipo HTML
5. **Visualizza nel browser** il prototipo generato e verifica la fedeltà al design system
6. **Usa `/refine-prototype`** per iterare fino al risultato desiderato
7. **Usa `/convert-to-blazor`** quando il prototipo è approvato per generare lo scaffolding Blazor

In alternativa, usa l'agent **@prototype-builder** per un flusso guidato completo con domande step-by-step.
