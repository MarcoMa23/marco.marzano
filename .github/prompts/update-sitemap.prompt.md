---
description: "Aggiorna sitemap.json in modo incrementale leggendo le route dalle PageDirective dei componenti in AED3.Client.Components/Pages e dai Route attributes nelle pagine Razor."
agent: "agent"
tools: [read, edit, search, execute,todo]
---

# Update Sitemap JSON

Aggiorna `AED3-Prototipi/sitemap.json` mantenendo una struttura **flat** (senza gerarchia), con priorita alle route definite nei `PageDirective` dei componenti page.

## Obiettivo

Allineare la sitemap al codice reale dell'applicazione AED3:
- URL pattern
- componente
- titolo
- metadati utili per prototyping

## Input principali

- `AED3/Sources/AED3.Client.Components/Pages/**/*.razor.cs`
- `AED3/Sources/AED3.Client.Components/Pages/**/*.razor`
- `AED3/Sources/AED3.Client.Components/Base/AEDPageRoutes.cs` (solo cross-check)

## Regole di estrazione

1. Cerca nei `*.razor.cs`:
   - `public static class PageDirective`
   - `BaseRoute`, `PageRoute`, `PageRouteComplex`, altre varianti route
2. Associa il componente `.razor` corrispondente (stesso nome file)
3. Ricava titolo da `.razor` con priorita:
   - `Title="..."`
   - `<PageTitle>...</PageTitle>`
   - `Header="..."`
   - fallback da nome componente
4. Tipo pagina (`type`) da naming:
   - contiene `Wizard` -> `wizard`
   - contiene `Dettaglio` -> `detail`
   - contiene `Elenco` -> `list`
   - contiene `Dialog` -> `dialog`
   - contiene `Home` o `Dashboard` -> `dashboard`
   - altrimenti `form`
5. Sezione (`section`) dalla cartella sotto `Pages/` (es. `Fascicolo`, `Riesame`, `Pdp`)

## Regole di merge su sitemap.json

- Non cambiare la struttura flat.
- Aggiorna record esistenti matchando per `componentPath`.
- Se cambiano le route, aggiorna `urlPatterns`.
- Se una pagina nuova non esiste, aggiungila.
- Se una pagina scompare dal codice, non cancellare automaticamente: marca `status: "needs-review"`.
- Mantieni `screenshot` se gia valorizzato.

## Output richiesto

1. Aggiornare `sitemap.json`
2. Restituire un riepilogo in markdown:
   - pagine aggiunte
   - pagine aggiornate
   - pagine marcate `needs-review`
   - eventuali conflitti (route duplicate)

## Validazione finale

- JSON valido
- Nessun record senza `componentPath` o senza `urlPatterns`
- Nessun duplicato `componentPath + urlPattern`
