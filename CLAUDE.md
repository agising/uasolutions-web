# uasolutions.se – företagets hemsida

Statisk hemsida för **UASolutions AB** (Andreas Gising), konsult inom obemannade flygsystem.
Publiceras med GitHub Pages och nås på https://uasolutions.se. Allt som `git push`as till `main` publiceras automatiskt.

## Filer
- `index.html` – hela sidan och allt innehåll (en enda sida med sektioner)
- `style.css` – utseende; färger och typsnitt ligger i `:root` överst
- `bilder/` – webboptimerade bilder (max ~1400 px, JPEG kvalitet ~80). `bilder/original/` innehåller originalfiler, används inte av sidan och är undantagen i `.gitignore` (publiceras inte).

## Ny bild
1. Originalet (t.ex. .heic från iPhone) läggs i `bilder/original/`.
2. Gör en webbversion i `bilder/` med beskrivande filnamn (gemener, bindestreck): JPEG, max 1400 px på längsta sidan, kvalitet ~80, rätt rotation.
3. **Ta alltid bort all metadata (EXIF, särskilt GPS-position)** från webbversionen och kontrollera efteråt att ingen GPS-data finns kvar. `sips` räcker inte – använd t.ex. Python/Pillow (spara utan exif) eller `exiftool -all= fil.jpg`.
4. Lägg in bilden i `index.html` med beskrivande `alt`-text på svenska samt `width`/`height`.
- `CNAME` – (läggs till när domänen kopplas) innehåller `uasolutions.se`
- `bilder/signature-icon.png` – ikonen (vit på gult) som e-postsignaturen länkar till: `https://uasolutions.se/bilder/signature-icon.png`. Byt inte namn eller flytta den.
- `wp-content/uploads/2023/09/white_icon_color2_background.png` – **ta inte bort.** Samma ikon på den gamla WordPress-adressen, så att logotypen fortfarande visas i e-post som skickats med den gamla signaturen.

## Sektioner i index.html (i ordning)
Topp (`.hero`) → Tjänster (`#tjanster`) → Erfarenhet (`#erfarenhet`: Roller + Uppdrag i urval) → Om mig (`#om`) → The Last Mile → Bilder → Kontakt (`#kontakt`) → sidfot

## Regler för innehåll
- Språk: svenska, jag-form, saklig och konkret ton. Inga överdrifter eller säljfloskler.
- Lova aldrig mer än Andreas kan visa. Exempel: SORA – han var ansvarig för GI-lifts ansökan och delaktig i Evolved Systems, inga andra kundansökningar.
- Nytt uppdrag: kopiera ett `<article class="item">` i "Uppdrag i urval" och lägg det **överst** (senaste först). Format: rubrik "Vad – Kund", år i `.year`, 1–3 meningar om utmaning, roll och resultat.
- Försvarskunder anonymiseras alltid som "svenskt försvarsföretag" och listas som separata uppdrag. Inga tekniska detaljer eller siffror som kan peka ut kunden.
- Namngivna kunder kräver att kunden godkänt att nämnas.
- E-postadressen får **aldrig** stå i klartext i HTML-koden. Den byggs ihop med JavaScript från `data-u` och `data-d` (se `.js-email`) för att undvika spam.
- Alla bilder ska ha en beskrivande `alt`-text på svenska samt `width`/`height`.
- The Last Mile® skrivs alltid med ®.

## Kontaktuppgifter
- E-post: andreas@uasolutions.se (kodad, se ovan)
- Telefon: 073-324 95 30 (`tel:+46733249530`)

## Testa lokalt
```
python3 -m http.server 8000
```
Öppna sedan http://localhost:8000

## Publicera
```
git add -A && git commit -m "Beskrivning" && git push
```
Se README.md för engångsinställningen av GitHub Pages och domänen hos Simply.
