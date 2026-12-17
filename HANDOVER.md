# HANDOVER – pebblepond-curl-pages (2026-12-17)

## Läget nu
- Mappen är GitHub Pages-webben för Pebblepond Curl (repo `8bitcat/pebblepond-curl`, gren `main`, i takt med origin).
- Innehåll: startsida (`index.html`), integritet (`privacy.html`), support (`support.html`), ikon, och spelpaketen för självuppdatering i `app-paket/`.
- `version.json` pekar på spelpaket **1.0.3** – «Ljudet spelas nu på iPhone» (`app-paket/pebblepond-1.0.3.zip`, sha256 `3c5ef115…b454f4`).

## Klart
- Webbsidor för App Store (integritet, support, startsida) – commit `cb61902`.
- Spelpaket 1.0.2 (Dela med App Store-länken, Fler spel) – `4245a09`.
- Spelpaket 1.0.3 (ljud på iPhone) – `b4490b4`.
- `.gitignore` (`.vscode/`) lagd till i den här överlämningen.

## Väntar
- Inget pågående arbete i den här sessionen. Inga vakter, loopar eller köjobb körs härifrån.
- Själva appen (kod, bygge, App Store-läge) ligger i spelets egen mapp, inte här.

## Nästa steg (när du väcks)
- Nytt spelpaket: lägg zippen i `app-paket/`, uppdatera `version.json` (version, title, zip, sha256), committa och pusha.

## Öppna frågor
- Inga.

## Bevis
- `git log --oneline` i den här mappen; `version.json`; GitHub Pages för `8bitcat/pebblepond-curl`.
