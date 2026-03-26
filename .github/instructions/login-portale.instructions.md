---
description: "URL del portale AED3, utenze e profili disponibili per l'accesso. Use when: effettuando login nel browser integrato, guidando l'utente nell'accesso al portale AED3."
applyTo: "*"
---

# Login e accesso al portale AED3

Informazioni per l'accesso al portale AED3 tramite il browser integrato di VS Code.

## URL del portale

| Ambiente | URL | Note |
|----------|-----|------|
| Dev | `https://beccaria-aed3-webclient-20200940f2-dev.aks2.sirfinpa.it` | Ambiente di sviluppo |
| Test | `https://beccaria-aed3-webclient-20200940f2-dev.aks2.sirfinpa.it` | Ambiente di test |

> **Nota**: Chiedi sempre all'utente quale ambiente usare. In caso di dubbio, proponi l'ambiente di **Test / Staging**.

## Utenze disponibili

### Utenze
| Utente | Ufficio | Ruolo | Email | Password |
|--|--|--|--|--|
| Cristiano | DIB, PM, GIP, RIE | C | cristiano@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Roberto Ceroni | DIB | M | roberto.ceroni@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Gabriella Castore | DIB | M | gabriella.castore@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Nadia Buttelli | DIB | M | nadia.buttelli@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Roberto Alfonso| PM, RIE | M | roberto.alfonso@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Giorgio Baralis | PM | M | giorgio.baralis@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Rita Chierici | GIP | M | rita.chierici@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Bruno Giangiacomo | GIP | M | bruno.giangiacomo@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Marco Cecchini | CAS | M | marco.cecchini@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Antonio Maffa | CAS | M | antonio.maffa@beccariadevtest.onmicrosoft.com | beccaria-test-2023 |
| Luisa Degrandi | CAS | M | luisa.degrandi@beccariadevtest.onmicrosoft.com | beccaria-test-2023 |
| Magistrato PGCAP | PGCAP | M | magistratopgcap@beccariadevtest.onmicrosoft.com | beccaria-test-2023 |
| Collaboratore 1 | DIB, PM, GIP | C | collaboratore1@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Collaboratore 2 | DIB, PM, GIP | CS | collaboratore2@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Collaboratore 3 | DIB, PM, GIP, RIE | CC | collaboratore3@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Alberto Albiani | RIE | M | roberto.alfonso@beccariadevtest.onmicrosoft.com | beccaria-test-2022 |
| Silvia Migliori | RIE | M | migliori.silvia@beccariadevtest.onmicrosoft.com | beccaria-test-2025 |
| Luisa Raimondi | RIE | M | raimondi.luisa@beccariadevtest.onmicrosoft.com | beccaria-test-2025 |

> **TODO**: Compilare questa tabella con le utenze di test disponibili.
> Formato: Nome descrittivo | username | password | eventuali limitazioni.

## Profili disponibili

Dopo il login, il portale chiede di selezionare un **profilo** (ruolo + ufficio). I profili disponibili dipendono dall'utenza.

> **TODO**: Compilare questa tabella con i profili di test disponibili.
> Formato: Nome profilo (es. "PM - Procura di Roma") | descrizione del ruolo | funzionalità accessibili.

## Procedura di login

1. Navigare alla URL dell'ambiente scelto
2. Nella pagina di login, inserire **username** e **password**
3. Cliccare il pulsante **Accedi** (o **Login**)
4. Se richiesto, selezionare il **profilo** dall'elenco
5. Attendere il caricamento della dashboard

## Note operative

- Se il login fallisce, verificare che l'ambiente sia raggiungibile
- Le sessioni possono scadere dopo un periodo di inattività; in tal caso ripetere il login
- Alcuni ambienti potrebbero richiedere VPN o accesso da rete interna
- **Popup selezione profilo**: dopo ogni ricaricamento pagina o navigazione, il portale potrebbe mostrare la popup di selezione profilo. L'utente deve selezionare manualmente il profilo corretto prima di proseguire con qualsiasi operazione
