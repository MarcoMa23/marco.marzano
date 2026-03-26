---
description: "Sitemap flat URL → componente → titolo per il prototyping AED3, con priorita alle route PageDirective nei componenti in AED3.Client.Components/Pages. Use when: costruendo navigazione prototipi, mappando URL pagine, aggiornando sitemap.json."
applyTo: "prototypes/**/*.html"
---

# Navigation Sitemap — AED3

Questa istruzione definisce come mantenere e usare una sitemap **flat** (senza gerarchia) per supportare la prototipazione.

## Source of Truth

- File: `sitemap.json` nella root di `AED3-Prototipi`
- Struttura: array flat di pagine (`pages`), senza albero padre/figlio
- Obiettivo: velocizzare mapping URL ↔ componente ↔ titolo durante scan e generazione prototipi

## Regola Chiave sulle Route

In `AED3.Client.Components/Pages` molte pagine definiscono la route direttamente nel componente tramite `PageDirective`.

Quando costruisci/aggiorni la sitemap, usa questa priorita:

1. **Primaria**: `PageDirective` nel file page component (`*.razor.cs`), tipicamente:
   - `public const string BaseRoute = "...";`
   - `public const string PageRoute = BaseRoute + "...";`
   - eventuali varianti: `PageRouteComplex`, `PageRouteImpugnazione`, ecc.
2. **Secondaria**: attributi route nel file `*.razor`:
   - `@page "..."`
   - `@attribute [Route(...)]`
3. **Terziaria**: classi wrapper in `AEDPageRoutes` (utile per cross-check, ma non sempre la fonte piu vicina alla pagina)

### Esempio reale

`DettaglioFascicoloPage.razor.cs`:
- `BaseRoute = "/dettagliofascicolo"`
- `PageRoute = BaseRoute + "/{SessionId}/data/{IdProced}/{CodSedeCompetenza}/{ReadOnly:bool}/{CurrentTab:int}"`
- `PageRouteImpugnazione = BaseRoute + "/{SessionId}/data/{IdProced}/{CodSedeCompetenza}/{ReadOnly:bool}/{IdImpugnazione}"`

La sitemap deve includere tutte le varianti utili in `urlPatterns`.

## Schema consigliato per ogni pagina

```json
{
  "id": "fascicolo-dettaglio",
  "title": "Dettaglio fascicolo",
  "section": "Fascicolo",
  "type": "detail",
  "component": "DettaglioFascicoloPage",
  "componentPath": "Pages/Fascicolo/DettaglioFascicoloPage.razor",
  "routeSource": "Pages/Fascicolo/DettaglioFascicoloPage.razor.cs::PageDirective",
  "urlPatterns": [
    "/dettagliofascicolo/{SessionId}/data/{IdProced}/{CodSedeCompetenza}/{ReadOnly:bool}/{CurrentTab:int}",
    "/dettagliofascicolo/{SessionId}/data/{IdProced}/{CodSedeCompetenza}/{ReadOnly:bool}/{IdImpugnazione}"
  ],
  "urlSimplified": "/dettagliofascicolo",
  "screenshot": null,
  "tags": ["fascicolo", "dettaglio"]
}
```

## Regole pratiche

- Nessuna gerarchia per ora: non introdurre nodi parent/children.
- Dedupe per combinazione `component + urlPattern`.
- Se il titolo non e esplicito:
  1. cerca `Title=` o `PageTitle` o `Header=` nel `.razor`
  2. fallback a titolo human-friendly dal nome componente
- Mantieni `screenshot` opzionale (`null` se non disponibile)
- Non rimuovere manualmente route storiche senza verificarne l'assenza nel codice sorgente

## Uso nel prototyping

- Per nuove pagine prototipo, seleziona prima una voce da `sitemap.json` per allineare naming, URL e titolo
- Per workflow multi-pagina, usa la sitemap per collegare le schermate con link coerenti
- In conversione a Blazor, usa `componentPath` e `routeSource` per risalire rapidamente al componente reale
