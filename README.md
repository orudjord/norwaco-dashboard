# Norwaco – fordeling og kostnader

Interaktivt dashboard for Norwacos samlede fordeling og kostnader, vederlagsår 2014–2024.
Bygget som en statisk nettside (og installerbar app/PWA) som kan publiseres direkte på Vercel.

## Hva dashbordet viser

- **Nøkkeltall:** brutto vederlag, totale fradrag, netto til rettighetshavere, andel netto og administrasjon + Gramokost.
- **Diagrammer:** fordeling per organisasjon (GramArt, Creo, NTKS, NA), utvikling per vederlagsår, brutto vs. netto per sektor, topp vederlagstyper, vannfall fra brutto til netto, og kostnadssammensetning per sektor.
- **Drill-down-tabell:** alle linjer på detaljnivå, sorterbar, med sumrad.
- **Filtre:** vederlagsår og sektor – alt oppdateres samtidig.

Alle tallene er bygget inn i `index.html`, så dashbordet fungerer uten database eller server.

## Installere som app (PWA)

Åpne den publiserte siden og:

- **iPhone/iPad (Safari):** Del → «Legg til på Hjem-skjerm».
- **Android (Chrome):** «Installer app» dukker opp automatisk, eller meny → «Installer app».
- **Mac/Windows (Chrome/Edge):** installer-ikon i adressefeltet.

Etter første åpning bufres appen og fungerer også offline.

## Filer

| Fil | Beskrivelse |
|-----|-------------|
| `index.html` | Hele dashbordet med innebygde data og Chart.js |
| `manifest.json` | App-manifest (navn, ikon, farger) |
| `sw.js` | Service worker for offline-støtte |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | App-ikoner |
| `apple-touch-icon.png`, `favicon-32.png` | Ikoner for iOS og nettleserfane |

## Publisere på Vercel

1. Last opp filene til dette GitHub-repoet.
2. På [vercel.com](https://vercel.com): Add New → Project → importer repoet → Deploy.
3. Vercel oppdaterer siden automatisk ved hver ny commit.

## Oppdatere data

Tallene ligger i `index.html` (i `const DATA = [...]`). Ved nye data byttes denne filen ut.
Husk å øke versjonsnummeret i `sw.js` (`norwaco-dashboard-v1` → `-v2`) slik at appen henter ny versjon i stedet for den bufrede.

## Kilde

Data aggregert fra arket «Samlet fordeling» i `Norwaco_Samlet_Master_juni_2026.xlsx`.
Alle beløp i NOK.
