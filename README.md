# Diktafon 🎙️

**Adresse:** https://enurpriv.github.io/diktafon/  
**Versjon:** 2.1

## Hva programmet gjør
En diktafon som skriver det du sier på norsk bokmål, svensk eller dansk rett inn i et dokument, som du bearbeider selv etterpå.

- **Språk (🇳🇴 NO / 🇸🇪 SV / 🇩🇰 DA):** knappen ved tittelen. Hvert diktat husker sitt språk, og nye diktater får det du valgte sist. Kommandoene finnes på hvert språk (svensk «sätt komma», «sätt punkt», «sätt nytt stycke», «Direktiv radera sista meningen»; dansk «sæt komma», «sæt punktum», «sæt nyt afsnit», «Direktiv slet sidste sætning»). «Direktiv» er likt på alle språk, og de norske kommandoene virker alltid. Dansk gjenkjennes litt svakere. Den store kommandolisten har knapper for norsk, svensk og dansk, så du kan se kommandoene på et annet språk uten å bytte. Flaggene er tegnet i appen, så de vises også på Windows.
- **Språk på skjermen:** norsk eller svensk, velges med samme knapp eller i innstillingene, og huskes. Skjermen og talen kan ha hvert sitt språk. Adressen med `#sv` eller `#no` bakerst åpner rett på språket. Har du ikke valgt talespråk, følger det skjermen.
- **Hjelp (gul «?» øverst til høyre):** faner med Slik bruker du, Kommandoer, Lister, Språk, Lagre og dele, Tips og feil, Personvern, Hvem står bak?. Kommandoer-fanen viser eksempler på språket du har valgt. Nederst står «Et Enur-program · versjon 1.8».

- **💬 Gi tilbakemelding** nederst i «?»-vinduet: feil, forslag, ros eller annet, med frivillig e-post. Sendes til en egen mottaker og blir en sak i et privat repo. Ingen diktater følger med.
- **Tåler tenkepauser:** du velger selv hvor lang stillhet som er lov (15 sekunder til 10 minutter, eller aldri) før den avslutter og lagrer. En ring rundt mikrofonen viser hvor lenge det har vært stille.
- **Tegn og avsnitt** med **«Sett»** foran: sett punktum, sett komma, sett spørsmålstegn, sett utropstegn, sett kolon, sett nytt avsnitt, sett ny linje, sett anførselstegn (« første gang, » neste gang), sett parentes. «Sett inn …» og «sette …» virker også.
- **Styring og sletting** med **«Direktiv»** foran: start, pause, fortsett, avslutt, forkast, slett siste setning, slett siste avsnitt, slett siste ord (kan gjentas bakover), angre, hjelp. «Direktiv» virker også foran tegn.
- **Tittel og overskrift:** «Direktiv tittel …» (eller «sett tittel …») gir dokumentet eller listen ny tittel. «Sett overskrift …» lager en mellomoverskrift i teksten (ekte overskrift i Word-fila), eller en gruppe i en liste. Det du sier fram til pausen blir med. Over 80 tegn gir valgene Forkort, Flytt resten til teksten eller Behold.
- Begge ordene kan byttes i innstillingene. Står det noe annet etter ordet, skrives det som vanlig tekst.
- **Stor forbokstav** etter punktum ordnes automatisk, og den setter punktum selv når du tar en pause (standard 3 sekunder, kan endres eller slås av).
- **Liste-modus (☑ Liste):** hver pause, «sett komma» eller «sett punktum» blir et nytt punkt med avkrysningsboks, fint til handlelister. Punkter kan skrives, rettes og fjernes for hånd. «Send til Google Keep» sender punktene som ikke er krysset av; i Keep trykker du ⊞ nederst til venstre og velger «Avmerkingsbokser».
- **Les og rett underveis:** teksten vises mens du snakker, og du kan skrive i den med tastaturet.
- **Lagres fortløpende på telefonen.** Flere diktater i en liste, og du kan fortsette et diktat senere.
- **Avslutt** lagrer i listen og gir blank skjerm for nytt diktat, med en stripe for «Del» eller «Åpne igjen». **Forkast** stopper uten å lagre, og kan angres i 10 sekunder. Tomme diktater havner ikke i listen.
- **Lagre / del:** som Word-fil eller tekstfil til OneDrive, Google Disk eller annet via telefonens delemeny. Eller kopier teksten.
- **Holder skjermen på** mens den lytter.
- **Lytter etter «Direktiv start»** når appen åpnes (når mikrofonen er tillatt).
- **Test av nøkkelordet** i innstillingene, så du ser hvordan appen hører det.
- **Lydopptak (prøveordning):** kan slås på, men virker bare hvis telefonen lar to bruke mikrofonen samtidig.

## Begrensninger
- Bruker talegjenkjenningen i Chrome eller Edge (hos Google/Microsoft), så den trenger nett mens du dikterer.
- Virker best på Android og PC. På iPhone er talegjenkjenning i nettleseren ustabil.
- Skjermen må stå på, og appen må være åpen.
- Tømmer du nettleserdataene, forsvinner diktater som ikke er delt eller lastet ned.

## Filer
| Fil | Hva den er |
| --- | --- |
| `index.html` | Hele appen: talegjenkjenning, kommandoer, lagring, Word-fil og deling |
| `sprak.js` | Den svenske skjermteksten og språkvalget. Ny norsk tekst må også inn her |
| `verktoy/sprak-test.js` | Prøver begge språk i en nettleser, med liksomtale |
| `verktoy/enfil.py` | Samler programmet i én fil til den private prøvesiden |
| `manifest.json` | Navn, farge og ikon når appen installeres |
| `sw.js` | Gjør at appen kan installeres på mobilen |
| `icon-192.png`, `icon-512.png` | App-ikonet |
| `.github/workflows/del-cloudflare.yml` | Legger en ren kopi (uten README og GitHub-spor) ut på Cloudflare hver gang appen endres |

## Status
Versjon 2.1 (2.1.2027): lysegrønn knapp «Flere programmer i Enurs verksted» nederst under «?», synlig på alle faner.

Versjon 2.0 (2.1.2027): alt på skjermen på norsk og svensk.

Versjon 1.9 (2.1.2027): hjelpevinduet er bredere på PC, og fanene går over flere linjer, så alle er synlige på både PC og mobil.

Versjon 1.8 (30.12.2026): ny hjelpefane «Hvem står bak?», med lenke til Enurs verksted.

Versjon 1.7 (30.12.2026): «Hvem har laget dette?» nederst i hjelpefanen «Personvern».

Versjon 1.6 (29.12.2026): 👍 tommel opp ved siden av tilbakemeldingsknappen under «?». Bare programnavnet sendes, og nettleseren husker at den er gitt.

Laget 20.12.2026 og i bruk på Samsung Fold. Versjon 1.0 (25.12.2026): svensk og dansk, hjelpevindu, versjonsnummer. Versjon 1.1 (25.12.2026): kommandoer på valgt språk i hjelpen, språkknapper i kommandolisten, egne flagg. Versjon 1.2 (25.12.2026): delekopi på Cloudflare som oppdateres automatisk (`.github/workflows/del-cloudflare.yml`). Versjon 1.4 (27.12.2026): knapp for tilbakemelding og hjelpefane «Personvern». Versjon 1.5 (27.12.2026): «Personvern» sier at mikrofonen også lytter i pause. Versjonsnummeret økes ved hver endring.

Del av Runes programsamling – se startsiden https://enurpriv.github.io

## Besøkstelling (fra versjon 1.3)
Bare delekopien teller besøk, med Cloudflare Web Analytics (sidevisninger, land og type enhet, ikke hvem).
Jobben `.github/workflows/del-cloudflare.yml` setter inn kodelinjen og et avsnitt under «Personvern» i hjelpen der `index.html` har merkene `telling-hjelp` og `telling-kode`.
Adressen på GitHub teller ingenting. Tom `TELLEKODE` i jobben slår tellingen av.
