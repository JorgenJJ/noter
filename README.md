# Noter

En minimalistisk oversikt over noter: to oktaver på notelinjer, et piano under, og en enkel stemmefunksjon.

Åpne den på **https://noter.jaernes.no**

- Velg nøkkel: G-nøkkel, F-nøkkel, altnøkkel eller tenornøkkel. Notelinjene viser to oktaver fra C til C i den valgte nøkkelen.
- Trykk på en tangent for å høre tonen. Noten markeres i begge oktaver og blir stående til neste trykk. Svarte tangenter vises både som kryss og b (Fiss og Gess).
- Trykk på en note i notelinjene for å høre akkurat den.
- Slå på **Stemming** for å bruke mikrofonen. Tonen som spilles vises med navn, i notene og på pianoet, sammen med hvor mange cent den er for lav eller for høy (A = 440 Hz). Innenfor ±5 cent blir alt grønt. Lyden blir værende på enheten.
- Tonenavnene er norske: H er den hvite tangenten under C, B er den svarte under H.
- Virker stående og liggende, og uten nett etter første besøk.
- Kan installeres som app. Første gang siden åpnes, tilbyr den installering; på iPhone gjøres det med «Legg til på Hjem-skjerm» fra Del-menyen.

## Drift

Siden er én statisk fil, `index.html`, uten byggesteg. Den hostes med GitHub Pages fra `main`-greinen, og `CNAME`-fila peker den til `noter.jaernes.no`.

`sw.js` lagrer siden, ikonene og skriften på enheten. Selve siden hentes alltid fersk når det er nett, så en ny versjon av `index.html` trenger ingen endring i `sw.js`. Legger du til nye filer som må virke uten nett, føres de opp i `FILES` der.

DNS hos domeneleverandøren:

| Type  | Navn    | Verdi                |
| ----- | ------- | -------------------- |
| CNAME | `noter` | `jorgenjj.github.io` |

Mikrofonen krever HTTPS, så slå på «Enforce HTTPS» under Pages-innstillingene når sertifikatet er klart.

Skriften i `fonts/` er Schibsted Grotesk. Nøklene, notehodet og fortegnene er omriss fra noteskriften [Bravura](https://github.com/steinbergmedia/bravura), lagt rett inn i `index.html`. Begge er under SIL Open Font License.
