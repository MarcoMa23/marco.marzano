---
description: "Variabili CSS, palette colori, tipografia e utility classes del design system AED3. Use when: generando prototipi, definendo stili, scegliendo colori, applicando classi utility r-*."
applyTo: "**/*.css,prototypes/**/*.html,templates/**/*.html"
---

# CSS Design Tokens — AED3

Variabili CSS, palette colori, tipografia e utility classes estratte dal design system AED3.

> **Fonti**: `restyle.variables.css`, `palette.css`, `aedstyle.css`, `aed3.restyle.css`

---

## 1. CSS Custom Properties (variabili)

### Colori Primari
```css
--primary-20:  #216fa3;    /* Blu scuro chip */
--primary-50:  #e5f1ff;    /* Azzurro molto chiaro */
--primary-100: #bedbff;    /* Azzurro chiaro */
--primary-150: #68acff;    /* Azzurro */
--primary-250: #edf4f7;    /* Grigio-azzurro chiarissimo */
--primary-300: #0064df;    /* Blu link */
--primary-400: #004ba7;    /* Blu scuro */
--primary-500: #003270;    /* Blu molto scuro */
--primary-700: #1c4f80;    /* Blu grigio */
--primary-base: #004c97;   /* ★ Colore primario base */
--primary-active: #0f3e75; /* Stato attivo */
--primary-hover: #1b618f;  /* Stato hover */
--primary-pressed: #024470;/* Stato pressed */
--primary-focus: #024a7a;  /* Stato focus */
--primary-disabled: #d9dadb; /* Stato disabled */
--secondary-base: #002d64; /* Colore secondario */
```

### Colori Neutri
```css
--neutral-00:  #fff;       /* Bianco */
--neutral-20:  #e8f2fc;    /* Grigio azzurro chiaro */
--neutral-50:  #e9f0f8;    /* Grigio azzurro */
--neutral-100: #f2f7fc;    /* Sfondo chiaro */
--neutral-150: #f5f9fc;    /* ★ Sfondo pagina/body */
```

### Testo
```css
--text-primary: #1a1a1a;   /* ★ Testo principale (quasi nero) */
--text-secondary: #2f475e; /* ★ Testo secondario (grigio blu) */
```

### Bordi e Linee
```css
--stroke-light:  #e9f0f5;  /* ★ Bordi leggeri (separatori, card) */
--stroke-medium: #939596;  /* Bordi medi */
```

### Colori di Stato
```css
--status-success-primary: #068650;     /* ★ Verde successo */
--status-success-secondary: #06683f;   /* Verde scuro */
--status-alert-primary: #c0284d;       /* ★ Rosso errore/alert */
--status-alert-secondary: #a31739;     /* Rosso scuro */
--status-warning-primary: #b48136;     /* ★ Giallo/arancio warning */
--status-warning-secondary: #aa8e2c;   /* Giallo scuro */
--status-disabled: #415559;            /* Testo disabled */
--status-disabled-background: #d9dadb; /* Sfondo disabled */
--status-disabled-background-light: #ebedf0;
```

### Superfici Scure
```css
--dark-blue-03: #12213a;
--dark-blue-04: #0e192d;
--surface-dark-01: #6b3a63;
```

### Gradienti
```css
--tw-gradient-from: #0A4C9C;
--tw-gradient-to: #012959;
--tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to);
```

### Ombre
```css
--tw-shadow: 0px 123px 34px 0px rgba(130,168,192,0),
             0px 79px 31px 0px rgba(130,168,192,.01),
             0px 44px 27px 0px rgba(130,168,192,.03),
             0px 20px 20px 0px rgba(130,168,192,.05),
             0px 5px 11px 0px rgba(130,168,192,.06),
             0px 0px 0px 0px rgba(130,168,192,.06);
```

### Colori Grafici (Data Visualization)

#### Yellow
```css
--graph-color-yellow-20:  #f8f3e0;
--graph-color-yellow-50:  #f3eaca;
--graph-color-yellow-100: #ece07a;
--graph-color-yellow-200: #dbcf61;
--graph-color-yellow-300: #d7b950;
--graph-color-yellow-400: #d7a150;
--graph-color-yellow-500: #b48136;
--graph-color-yellow-600: #c27c00;
```

#### Green
```css
--graph-color-green-20:  #d6fcec;
--graph-color-green-50:  #a4f8d4;
--graph-color-green-100: #59dfa7;
--graph-color-green-200: #08ba6f;
--graph-color-green-300: #078851;
--graph-color-green-400: #056b40;
--graph-color-green-500: #03482b;
--graph-color-green-600: #006e37;
```

#### Red
```css
--graph-color-red-20:  #f9e6eb;
--graph-color-red-50:  #f2c3ce;
--graph-color-red-100: #e6869d;
--graph-color-red-200: #dd5e7d;
--graph-color-red-300: #d5365c;
--graph-color-red-500: #a62342;
--graph-color-red-600: #6e172c;
```

#### Teal
```css
--graph-color-teal-20:  #ebf4f4;
--graph-color-teal-30:  #7cb6b8;
--graph-color-teal-50:  #d7e9e9;
--graph-color-teal-100: #c3ddde;
--graph-color-teal-200: #9bc7c8;
--graph-color-teal-300: #7cb6b8;
--graph-color-teal-400: #56a6aa;
--graph-color-teal-500: #347e81;
--graph-color-teal-600: #347e81;
--graph-color-teal-700: #213343;
--graph-color-teal-800: #005f73;
```

#### Grey
```css
--graph-color-grey-20:  #fcfcfc;
--graph-color-grey-50:  #f8f8f8;
--graph-color-grey-100: #f0f1f1;
--graph-color-grey-200: #ebeced;
--graph-color-grey-300: #dadbdc;
--graph-color-grey-400: #bec0c1;
--graph-color-grey-500: #979797;
--graph-color-grey-600: #4e5660;
```

### Palette Legacy (palette.css) — `:root`
```css
--dark-primary-color: #17324D;
--default-primary-color: #0d47a1;
--light-primary-color: #0066cc;
--text-primary-color: #FFFFFF;
--accent-color: #d6daee;
--primary-text-color: #212121;
--secondary-text-color: #757575;
--divider-color: #BDBDBD;
--neutral-background-color: #f5f9fc;
--alternate-grid-color: #FCFCFD;
```

---

## 2. Classi Utility `r-*` (Restyle)

### Testo
| Classe | Effetto |
|--------|---------|
| `r-text-primary` | color: var(--text-primary) `#1a1a1a` |
| `r-text-secondary` | color: var(--text-secondary) `#2f475e` |
| `r-text-text-primary` | color: var(--text-primary) |
| `r-text-nowrap` | white-space: nowrap |

### Dimensione Testo
| Classe | Dimensione |
|--------|-----------|
| `r-text-xs` | extra small |
| `r-text-sm` | ~0.875rem (14px) |
| `r-text-base` | ~1rem (16px) |
| `r-text-lg` | large |
| `r-text-2xl-semibold` | 2xl con font-weight 600 |

### Peso Testo
| Classe | Peso |
|--------|------|
| `r-text-xs-bold` | xs + bold (700) |
| `r-text-sm-semibold` | sm + semibold (600) |
| `r-text-base-semibold` | base + semibold (600) |
| `r-text-lg-semibold` | lg + semibold (600) |

### Tipografia Named (aedstyle.css)
| Classe | font-size | font-weight | line-height |
|--------|-----------|-------------|-------------|
| `Label_12-16` | 12px | 600 | 16px |
| `Body_14-bold` | 14px | 700 | 16px |
| `Body_16-bold` | 16px | 700 | 24px |
| `Tile_40-bold` | 40px | 700 | 48px |
| `r-typo-h4` | heading h4 | 600 | — |

### Background
| Classe | Colore |
|--------|--------|
| `r-bg-neutral-00` | bianco `#fff` |
| `r-bg-support` | immagine di sfondo support |
| `r-bg-transparent` | trasparente |

### Spacing (Tailwind-like)
| Pattern | Esempio | Effetto |
|---------|---------|---------|
| `r-p-{n}` | `r-p-8`, `r-p-16` | padding all sides |
| `r-px-{n}` | `r-px-16` | padding left+right |
| `r-py-{n}` | `r-py-8` | padding top+bottom |
| `r-pl-{n}` | `r-pl-8` | padding-left |
| `r-pr-{n}` | `r-pr-8` | padding-right |
| `r-pt-{n}` | `r-pt-8` | padding-top |
| `r-pb-{n}` | `r-pb-8` | padding-bottom |
| `r-m-{n}` | `r-m-0` | margin |
| `r-ml-{n}` | `r-ml-16` | margin-left |
| `r-mt-{n}` | `r-mt-8` | margin-top |
| `r-mb-{n}` | `r-mb-16` | margin-bottom |
| `r-gap-{n}` | `r-gap-8`, `r-gap-16` | gap (flex/grid) |

### Layout
| Classe | Effetto |
|--------|---------|
| `r-flex` | display: flex |
| `r-items-start` | align-items: flex-start |
| `r-items-center` | align-items: center |
| `r-justify-between` | justify-content: space-between |
| `r-h-max` | height: max-content |
| `r-rounded` | border-radius standard |

### Bordi
| Classe | Effetto |
|--------|---------|
| `r-border-stroke-light` | border-color: var(--stroke-light) |
| `r-border-l` | border-left: 1px solid |
| `r-border-graph-color-red-500` | border-color: var(--graph-color-red-500) |
| `r-border-graph-color-teal-30` | border-color: var(--graph-color-teal-30) |
| `r-border-graph-color-yellow-300` | border-color: var(--graph-color-yellow-300) |

### Ombre
| Classe | Effetto |
|--------|---------|
| `r-shadow-2xl` | ombra elevata multi-layer |

---

## 3. Classi Stato Documento (Chip)

Classi per i chip di stato dei documenti nella piattaforma giudiziaria:

| Classe | Colore Testo | Colore Sfondo | Stato |
|--------|-------------|---------------|-------|
| `r-bg-status-none` | nero | `--primary-100` (#bedbff) | Nessuno |
| `r-bg-status-inbozza` | nero | `--primary-100` (#bedbff) | In Bozza |
| `r-bg-status-daapprovare` | bianco | `--primary-700` (#1c4f80) | Da Approvare |
| `r-bg-status-datimbrare` | bianco | `--primary-400` (#004ba7) | Da Timbrare |
| `r-bg-status-dafirmare` | bianco | `--primary-300` (#0064df) | Da Firmare |
| `r-bg-status-davistare` | bianco | `--primary-500` (#003270) | Da Vistare |
| `r-bg-status-dadepositare` | nero | `--graph-color-yellow-100` (#ece07a) | Da Depositare |
| `r-bg-status-dafinalizzare` | bianco | `--graph-color-yellow-400` (#d7a150) | Da Finalizzare |
| `r-bg-status-dafirmarecomunicare` | bianco | `--graph-color-red-500` (#a62342) | Da Firmare/Comunicare |
| `r-bg-status-dacomunicare` | bianco | `--graph-color-teal-800` (#005f73) | Da Comunicare |
| `r-bg-status-daannotare` | bianco | `--graph-color-grey-400` (#bec0c1) | Da Annotare |
| `r-bg-status-trasmesso` | bianco | `--graph-color-red-600` (#6e172c) | Trasmesso |
| `r-bg-status-dacomunicarevistabile` | bianco | `--graph-color-green-200` (#08ba6f) | Da Comunicare/Vistabile |
| `r-bg-status-depositato` | bianco | `--status-success-primary` (#068650) | Depositato |

---

## 4. Classi Bootstrap/Layout usate nel progetto

Il progetto usa Bootstrap 5 utilities abbondantemente:

| Classe | Effetto |
|--------|---------|
| `d-flex` | display: flex |
| `d-none` | display: none |
| `d-grid` | display: grid |
| `align-items-center` | align-items: center |
| `align-items-start` | align-items: flex-start |
| `justify-content-between` | justify-content: space-between |
| `justify-content-end` | justify-content: flex-end |
| `justify-content-center` | justify-content: center |
| `flex-grow-1` | flex-grow: 1 |
| `flex-wrap` | flex-wrap: wrap |
| `gap-2` | gap: 0.5rem |
| `w-100` | width: 100% |
| `h-100` | height: 100% |
| `position-relative` | position: relative |
| `position-absolute` | position: absolute |
| `overflow-auto` | overflow: auto |
| `overflow-hidden` | overflow: hidden |

---

## 5. Icone

### Material Icons
```html
<span class="material-icons">nome_icona</span>
<span class="material-icons-outlined">nome_icona</span>
```
Icone comuni nel progetto: `add`, `edit`, `delete`, `search`, `refresh`, `close`, `more_vert`, `chevron_right`, `expand_more`, `expand_less`, `check`, `warning`, `error`, `info`, `calendar_today`, `folder`, `description`, `visibility`, `download`, `upload`, `print`, `arrow_back`, `arrow_forward`, `filter_list`, `sort`

### Kendo Font Icons
```html
<span class="k-icon k-i-nome-icona"></span>
```
Icone comuni: `k-i-arrow-s` (freccia giù), `k-i-arrow-n` (freccia su), `k-i-x` (chiudi), `k-i-x-circle`, `k-i-calendar`, `k-i-clock`, `k-i-search`, `k-i-filter`, `k-i-sort-asc-sm`, `k-i-sort-desc-sm`
