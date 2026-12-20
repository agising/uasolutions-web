# uasolutions.se

Statisk hemsida för UASolutions AB. Innehållet ligger i `index.html`, utseendet i `style.css`.

## Engångsinställning

### 1. Skapa git-repot och lägg upp det på GitHub
I Terminal:
```
cd ~/Git/uasolutions-web
git init -b main
git add -A
git commit -m "Ny hemsida"
```
Skapa sedan ett **publikt** repo på github.com som heter `uasolutions-web` (utan README) och kör:
```
git remote add origin https://github.com/<ditt-användarnamn>/uasolutions-web.git
git push -u origin main
```
Har du GitHub CLI installerat räcker det med: `gh repo create uasolutions-web --public --source . --push`

### 2. Slå på GitHub Pages
På GitHub: repot → **Settings → Pages** → under *Build and deployment* väljer du
*Source: Deploy from a branch*, *Branch: main*, mapp */ (root)* → **Save**.

Efter någon minut finns sidan på `https://<ditt-användarnamn>.github.io/uasolutions-web/`.
**Testa den där först.** Gamla sidan på uasolutions.se påverkas inte än.

### 3. Koppla domänen (när du är nöjd)
**a) Hos GitHub:** Settings → Pages → *Custom domain*: skriv `uasolutions.se` → Save.
(GitHub lägger då till en fil `CNAME` i repot; kör `git pull` lokalt efteråt.)

**b) Hos Simply:** gå till DNS-inställningarna för uasolutions.se och
- ta bort befintliga **A**- och **AAAA**-poster för `@` (själva domänen) och posten för `www`
- lägg till fyra **A**-poster för `@`:
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- lägg till en **CNAME**-post: `www` → `<ditt-användarnamn>.github.io`

⚠️ **Rör inte MX-posterna** (eller andra poster som har med e-post att göra, t.ex. TXT/SPF, `mail`, `autodiscover`). Då fortsätter mejlen fungera precis som idag.

**c)** Vänta tills DNS slagit igenom (oftast under en timme, ibland upp till ett dygn). Kryssa sedan i **Enforce HTTPS** under Settings → Pages.

### 4. Städa hos Simply
När allt fungerar behöver du inte WordPress/webbhotellet längre – bara domän och e-post. Kolla med Simply om du kan byta till ett billigare paket. **Säg inte upp domänen eller e-posten.**

## Uppdatera sidan
Öppna mappen i Claude Code (`cd ~/Git/uasolutions-web && claude`) och beskriv ändringen, t.ex.
"lägg till ett nytt uppdrag för X 2027". Publicera sedan:
```
git add -A && git commit -m "Nytt uppdrag" && git push
```
