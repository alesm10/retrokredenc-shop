# Nástrahy — co už jednou stálo čas

> Přeneseno 20. 8. 2026 z `Cursor vibecoding/memory/gotchas.md`, odkud se to
> při práci na webu nikdy nenačetlo. Doplňuj sem, když něco stojí hodinu
> a příště by nemuselo.

## Kde web vlastně žije

- Doména je u **Wedosu**, web běží na **VPS u Hostingeru**:
  `ssh alesvps@152.239.117.152`, složka `~/retrokredenc-shop`, spravuje ho
  **pm2** jako proces `retrokredenc`. Na stejném serveru běží i n8n (Docker)
  a kopie AIOS (`aios-brain`).
- **Nasazuje se přímo na serveru**, ne přes GitHub. Kód na Macu byl do 18. 8.
  2026 o šest commitů pozadu a nikdo o tom nevěděl.
  **Před prací na webu vždycky nejdřív zjistit stav serveru.**
- Repozitář se jmenuje **`alesm10/retrokredenc-shop`** a je **veřejný** —
  `retrokredenc` neexistuje. Cokoli, co se sem commitne, uvidí kdokoli.

## Na Macu se web celý nesestaví — a nevadí to

`npm run build` na Macu **projde kompilací a kontrolou typů, pak spadne** na
`ECONNREFUSED 5432`: titulní stránka, katalog a mapa webu si při sestavení
berou zboží z databáze a ta je jen na VPS. Platí to i pro nezměněný kód.

**Co to znamená pro ověřování:** na Macu stačí `✓ Compiled successfully`
a `Finished TypeScript`. Celé sestavení a zkouška se dělají **na serveru**.

## Nasazení — jak se to dělá bez rizika (ověřeno 18. 9. 2026)

1. Na serveru sestavit a spustit zkušební kopii **vedle** živého webu:
   kód do `~/retrokredenc-zkouska` (rsync bez `node_modules`, `.next`, `.git`),
   zkopírovat `.env.local`, `npm ci && npm run build`,
   `ADMIN_PASSWORD=zkouska npx next start -p 3001`. Port 3001 je zvenku zavřený;
   z Macu na něj tunelem `ssh -L 3101:localhost:3001 …`.
   Zkušební heslo přebije to z `.env.local` — skutečné heslo se nikam nezadává.
2. ⚠ **Databáze je jedna, sdílená se živým webem.** Zkušební produkt zakládat
   **bez „Dostupné k prodeji"** (v katalogu se neukáže) a hned smazat.
3. Živý web: `git fetch && git merge --ff-only origin/main`, `npm ci`,
   `npm run build`, a **jen když build projde** `pm2 restart retrokredenc --update-env`.
4. Ověřit zvenku (`curl https://retrokredenc.cz/…`) a zkušební složku smazat.

## Restart po změně nastavení

```bash
pm2 restart retrokredenc --update-env
```

⚠ **Bez `--update-env` se nové proměnné z `.env.local` nenačtou** a bude to
vypadat, že oprava nezabrala.

## nginx — dva řádky, na kterých web stojí

V `/etc/nginx/sites-available/retrokredenc` (doplněno 18. 9. 2026, záloha
původního vedle s příponou `.zaloha-2026-09-18`):

- `client_max_body_size 20M;` — výchozí limit nginx je **1 MB**. Bez tohoto
  řádku padala každá fotka z telefonu s chybou 413 a administrace řekla jen
  „Chyba při nahrávání fotky". Teď fotku zmenšuje už telefon, řádek je pojistka.
- `proxy_set_header X-Real-IP $remote_addr;` — ⚠ **na tom stojí ochrana proti
  hádání hesla** (`src/lib/overeni.ts`). Bez něj web nezná adresu návštěvníka:
  útočník si ji v hlavičce podvrhne a obejde počítadlo, nebo se všichni
  počítají jako jeden a pět špatných pokusů kohokoli zamkne administraci
  všem. Kdo nginx přenastavuje, musí ten řádek zachovat.

Úprava nginx potřebuje `sudo` — heslo je v RoboFormu, ne tady.

### Ochranné hlavičky — doplněno 22. 12. 2026

V bloku `server_name retrokredenc.cz` (záloha před změnou v
`/root/zaloha-nginx-2026-12-22/`): `Strict-Transport-Security` (rok),
`X-Content-Type-Options nosniff`, `X-Frame-Options SAMEORIGIN`,
`Referrer-Policy strict-origin-when-cross-origin` a `proxy_hide_header
X-Powered-By`. Do té doby web neposílal žádnou a prozrazoval Next.js.
Ověřeno zvenku týž večer: hlavičky chodí, titulka, kontakt, administrace,
fotky (`/api/files/…`), styly i skripty 200.

⚠ `X-Frame-Options SAMEORIGIN` = web nejde vložit do cizí stránky (ochrana
přihlášení do administrace). Kdyby se někdy chtěl vkládat jinam, tady.
⚠ HSTS bez `includeSubDomains` záměrně — na `n8n.retrokredenc.cz` se nesahalo.

**Týž večer i knihovny** (commit `7187331`): `npm audit fix` → next 16.4.3 → 16.5.3,
semver, sharp; audit 0. Nasazeno postupem výš (zkušební kopie na 3001 → živý web),
ověřeno zvenku: stránky, produkt, fotky, `/api/admin` bez hesla 401, hlavičky.
⚠ **`npm audit fix --omit=dev` na Macu vyhodí z `node_modules` vývojové balíčky**
(Tailwind) a build pak hlásí `Cannot find module 'tailwindcss'` — spravit
`npm ci` a smazat `.next`. Zámek tím poškozený není.

## Ochrana proti hádání hesla — jak se chová

- 5 špatných pokusů z jedné adresy → **15 minut zamčeno**, i správné heslo
  vrátí 429 („Příliš mnoho pokusů").
- ⚠ Domácnost má jednu veřejnou adresu — **zamkne se celý dům**, ne jeden telefon.
  Kdo zkouší ochranu, zablokuje na čtvrt hodiny i Verču.
- Počítadlo žije v paměti; `pm2 restart` zámek hned zruší.

## Next.js 16 — co se změnilo proti 14 (přechod 18. 9. 2026)

- **Parametry z adresy jsou `Promise`:** `{ params }: { params: Promise<{ id: string }> }`
  a číst `(await params).id`. Týká se stránky produktu a API `products/[id]`,
  `files/[filename]`.
- Sestavuje Turbopack; `next lint` už neexistuje (skript `lint` v `package.json`
  nefunguje, ESLint v projektu ani nebyl).
- Next při prvním buildu sám přepsal `tsconfig.json` (`jsx: react-jsx`) — patří
  to do commitu.
- Záloha celé složky se starou verzí 14 leží na VPS v `~/retrokredenc-shop-v14`
  — smazat, až nová verze týden drží (po 25. 9. 2026).

## GitHub Pages a Vercel — staré kopie webu

Do 18. 9. 2026 visela na `alesm10.github.io/retrokredenc-shop` **veřejně stará
kopie e-shopu** — GitHub Pages sestavoval z kořene repozitáře, kde ležel
statický export. Soubory smazány, Pages v nastavení vypnuté (Source → None).
Na `retrokredenc-shop.vercel.app` nic neběží (404); odkaz v popisu repozitáře
nahrazen adresou `https://retrokredenc.cz`.

## Nastavení repozitáře na GitHubu (18. 9. 2026)

Repozitář zůstává **veřejný** — vědomě: ochrana proti odeslání hesla (Push
protection) je zdarma jen pro veřejné repozitáře a má větší cenu než skrytí
adresy serveru, která se dá zjistit z domény.

| Zapnuto | Proč |
|---|---|
| **Secret Protection + Push protection** | GitHub odmítne commit, ve kterém pozná heslo nebo klíč (13. 5. 2026 by zastavil únik) |
| **Dependabot alerts** (+ Dependency graph) | e-mail, když se najde díra v Next.js nebo jiné knihovně |

| Vypnuto | Proč |
|---|---|
| **GitHub Actions** | nic je nepoužívá; nasazuje se na serveru |
| Pages, Wiki, Projects, Issues | nepoužívají se; Issues by u veřejného repozitáře zval cizí „hlášení" |
| Dependabot security/version updates, CodeQL, Copilot Autofix | zakládaly by samy návrhy změn — aktualizace se dělají ručně, přes zkušební kopii |

Website v popisu repozitáře vede na `https://retrokredenc.cz`. Prostředí
`github-pages` a `Production` smazána; 85 starých záznamů o nasazení zůstalo
(bez přihlášení k API nejdou smazat, nic nedělají).

## Google Search Console (od 18. 9. 2026)

- Ověřená **celá doména** `retrokredenc.cz` (i `www`) záznamem **TXT
  `google-site-verification=…` v DNS u Wedosu**. ⚠ **Ten záznam nemazat** —
  Google by ověření zrušil. Ostatní záznamy: `@`, `www`, `n8n` → VPS.
- Wedos zveřejnil nový záznam asi za 5 minut (sami píší až 60).
- Mapa webu odeslaná jako celá adresa `https://retrokredenc.cz/sitemap.xml` —
  u ověření celé domény samotné `sitemap.xml` Search Console odmítne.
  Při odeslání: **Úspěšné, 9 stránek** (4 stránky webu + 5 produktů).
- Účet: Alešův Google účet (který, je v AIOS).

## Údaje o zboží pro Google (structured data)

Na stránce produktu (`src/app/produkty/[id]/page.tsx`) jsou v JSON-LD:
použité zboží, úplné adresy, **doprava** (`DOPRAVA`, 149–190 Kč = poštovné
89–130 + balné 60) a **vracení** (`VRACENI`, 14 dní, poštou, vratku platí
kupující). ⚠ **Čísla musí sedět s obchodními podmínkami** — Google porovnává
data se stránkou; když se cena dopravy změní, oprav obě místa.

Search Console hlásila 26. 9. 2026 jako **nekritické**: chybí `review`,
`aggregateRating`, globální identifikátor (GTIN/značka). **Vědomě se
nedoplňují:** hodnocení web nemá a vymýšlet je nesmíme, čárový kód vintage
kusy nemají. Doplní se samo, až budou skuteční zákazníci.

## Období výroby (dřív „rok", od 19. 9. 2026)

Sloupec v databázi se dál jmenuje `year`, na webu i v administraci je to
**„Období"** (nepovinné). Hodnoty jako „neuvedeno", „nevím", „?" web bere jako
prázdné a nic nezobrazí — `src/lib/obdobi.ts`. Data se kvůli tomu neměnila.

## Search Console: mail o chybě může hlásit nález starý měsíc (9. 11. 2026)

Mail „Nové důvody brání indexování stránek" z 9. 11. hlásil **„Duplicitní
stránka bez kanonické verze vybrané uživatelem"**. Ukázalo se, že jde o **jednu
adresu** — `www.retrokredenc.cz/produkty/16`, naposledy procházenou **8. 10.**,
tedy ještě před nasazením přesměrování www (27. 10.). **Nebylo co opravovat.**

🔑 **Než se podle mailu začne něco měnit, otevři v Search Console rozpad daného
důvodu a podívej se na sloupec „naposledy procházeno".** Když je starší než
poslední oprava, hlásí se minulost.

⛔ **Přímá adresa kontroly URL nefunguje** — `…/search-console/inspect?resource_id=…&id=…`
vrací 404. Jde to jen horním vyhledávacím řádkem v Search Console: vložit
adresu → Enter → *Požádat o indexování* → potvrzení „Požádáno o indexování".

✅ **Ruční žádost o indexaci prokazatelně zabírá.** Pět adres s hrnky poslaných
27. 10. bylo do 5. 11. zaindexovaných, předtím ležely měsíc. **U nového zboží
se proto nečeká, až si ho Google všimne sám.** 9. 11. stejně posláno dalších
10 adres (`/produkty`, `/o-nas`, produkty 1, 5, 6, 11, 12, 14, 17, 19).

## Datum v mapě webu musí říkat pravdu (opraveno 27. 10. 2026)

⛔ **Do 27. 10. mapa webu lhala a Google to stálo pozornost.** Titulní strana,
katalog, O nás a Kontakt měly `lastModified: new Date()`, tedy čas
přegenerování — a to se děje **každou hodinu**. Google na nespolehlivé datum
reaguje tak, že `lastmod` **přestane brát v potaz u celého webu**. Produkty
zase hlásily `created_at`, takže popisy přepsané 26. 10. vypadaly jako
nezměněné od 23. 9.

Co se změnilo:
- databáze má sloupec `products.updated_at` (migrace 27. 10., u starých
  záznamů dorovnaný na `created_at`);
- `PATCH /api/products/[id]` ho nastavuje — **i když se mění jen pořadí nebo
  výměna fotek**, protože i to je pro čtenáře jiná stránka;
- stálé stránky (`o-nas`, `kontakt`) mají pevné datum poslední skutečné úpravy;
- titulní strana a katalog dědí datum nejčerstvějšího produktu — vypisují zboží,
  takže se mění s ním.

⚠ **Když se bude přidávat další stálá stránka, nedávej jí `new Date()`.**

## IndexNow — ohlášení Seznamu, ne Googlu (od 27. 10. 2026)

Při uložení i úpravě produktu web sám ohlásí adresu na
`https://api.indexnow.org/indexnow` (`src/lib/indexnow.ts`). Odpověď **202**
znamená přijato; ověřuje se až potom podle klíčového souboru.

- Klíč leží veřejně v `public/d4c67b7efdae8bd5e208c71bd51cae45.txt` a **musí
  zůstat dostupný** — bez něj vyhledávač ohlášení zahodí. Není to tajemství,
  je to jen doklad, že web patří tomu, kdo hlásí.
- Volání je „pošli a nečekej" — chyba se jen zaloguje, uložení produktu nikdy
  neshodí.
- ⛔ **Google IndexNow nepodporuje** (ověřeno 27. 10. 2026 v soupisu na
  `indexnow.org/searchengines.json`: bing, yandex, **seznam**, naver, yep,
  internetarchive, amazonbot). Googlu se o nové stránce říká **jedině mapou
  webu**; jeho Indexing API se podle jeho vlastní dokumentace smí použít jen
  pro pracovní inzeráty a živé přenosy, nic jiného.

## Co Google o webu ví (změřeno 27. 10. 2026)

Na dotaz „stare hrnky československo" web **není do 30. místa** — tam jsou
Aukro (i placeně), Bazoš, Sbazar, Fler, Taranis. `site:retrokredenc.cz` vrací
asi 10 stránek, mezi nimi **žádnou s hrnky**: pět produktů s hrnky (č. 3, 8, 9,
10, 13) je v mapě webu objevených, ale **nezaindexovaných**. Aleš je 27. 10.
poslal ručně přes *Kontrola adresy URL → Požádat o indexování*.

🔑 **Objevená stránka ≠ zaindexovaná stránka.** Search Console to rozlišuje
v *Indexování → Stránky*; `site:` hledání je slabší měřidlo.

## www → bez www, trvalé přesměrování (od 27. 10. 2026)

Do 27. 10. odpovídaly obě adresy stránkou (kód 200) a Google si web dělil na
dvě verze; kanonická adresa to kryla, ale čisté to nebylo. Nastavení nginx má
teď tři bloky: **www na 443 vrací 301** na adresu bez www, hlavní blok
obsluhuje jen adresu bez www a nešifrovaný provoz jde **rovnou na konečnou
adresu** (dřív přes dvě přesměrování).

Ověřeno zvenku týž den: `https://www.…/produkty/10` → 301 s cílem
`https://retrokredenc.cz/produkty/10`, prohlížeč dojde **jedním skokem**,
adresa bez www vrací 200. Záloha původního nastavení leží na serveru vedle:
`/etc/nginx/sites-available/retrokredenc.zaloha-2026-10-27`.

⚠ **Certifikát pokrývá obě jména** (`retrokredenc.cz` i `www.…`) — kdyby se
někdy obnovoval jen na jedno, přesměrování www přestane jít navázat.
⚠ Soubor upravuje i **Certbot** při obnově přes `--nginx`; komentáře
`# managed by Certbot` v blocích jsou proto schválně zachované.

ℹ️ `sudo nginx -t` hlásí varování *„protocol options redefined for [::]:443"*
u **n8n** — s retrokredencí nesouvisí (její blok IPv6 vůbec neobsluhuje),
plyne ze souběhu `jaktopim` s `ipv6only=on` a ostatních webů na témže portu.

## Počítadlo návštěv (od 26. 10. 2026)

Bez cookies, bez IP adres. Ukládá jen čas, stránku, doménu odkud člověk přišel
a mobil/počítač — `src/lib/navstevy.ts`, data v `navstevy/RRRR-MM.jsonl`
na serveru (v `.gitignore`, **nezálohuje se skriptem `zaloha-db.sh`**).

- ⚠ **Hlásí se z prohlížeče** (`src/components/Pocitadlo.tsx`), ne ze serveru:
  stránky mají `revalidate = 60`, takže serverový zápis by kešované návštěvy
  minul. Vedlejší užitek: roboti skript většinou nespustí.
- Hlásí se se zpožděním 1,5 s, kdo hned odskočí, se nepočítá. `/admin` ne.
- **Přehled vidí Aleš v administraci** („Návštěvnost za 30 dní"); API
  `GET /api/navsteva` je chráněné stejným heslem jako zbytek administrace.

## AI popisy: zákaz v zadání nestačí, musí ho vynutit kód (26. 10. 2026)

Aleš dodal věty, které z návrhů maže. Podle nich se zadání zkrátilo (2–4 věty),
dekor se pojmenovává krátce („dekor lesní jahody“) a vypadly vycpávky typu
„hodí se na polévku, kávu i jako dekorace do kredence“.

⚠ **Dvě pravidla model porušil i po výslovném zákazu, dvakrát za sebou:**
slovo **„střep“** a **hádání materiálu** (psal „porcelánový hrnek“ u keramiky
Kera Vitral). Proto je v `route.ts` funkce `vady()`: najde-li v popisu „střep“
nebo materiál, který prodávající nepotvrdila, **server si jednou vyžádá
opravu** (druhé volání modelu). Po třetí zkoušce byl text čistý.

🔑 **Co z toho plyne obecně:** co musí platit vždy, nepatří do zadání pro
model, ale do kódu kolem něj. Zadání je prosba, kontrola je pravidlo.

## Návrh popisu z fotek — Claude API (od 18. 9. 2026)

- Tlačítko **„✨ Navrhnout název a popis z fotek"** v administraci pošle až
  4 fotky (zmenšené na 1024 px) na `/api/popis`, ten zavolá Claude
  (`claude-opus-5`, se záložním modelem `fallbacks: "default"`) a vrátí název,
  popis, kategorii, období a „co ověřit". **Nic neukládá** — jen předvyplní
  formulář; ukládá člověk.
- U uloženého produktu bez nových fotek vezme stávající fotky.
- Klíč `ANTHROPIC_API_KEY` je v `.env.local` na serveru. Bez něj tlačítko hlásí
  „AI není nastavená" (503), web jinak funguje.
- Změřeno: ~15–18 s na návrh (nginx čeká až 60 s). **Cena skutečně: 3 pokusy
  za 0,20 $ (Aleš 18. 9.) → ~0,07 $ ≈ 1,5 Kč za návrh.**
- **Platí se předplaceným kreditem, automatické dobíjení vypnuté** — víc, než je
  kredit, se neutratí. Když dojde, tlačítko hlásí, že AI teď nejde použít;
  dobíjí se ručně v console.anthropic.com → Billing → Buy credits.
- ⚠ Při vkládání klíče do `.env.local` se přikopírovaly **mezery na konec
  řádku** — kontrola tvaru bez vypsání: délka hodnoty a „jiné znaky než
  písmena, čísla, `-`, `_`" musí být 0.
- ⚠ V prohlížeči se fotka nesmí načítat přes `img.decode()` — ve skryté
  záložce čeká donekonečna. Používá se `onload`.
- Zadání chrání dvě věci, které se ukázaly při zkoušce: poznámka prodávající
  (třeba „broušená") je fakt a AI ji nesmí přepsat; výrobce uvádí jen, když ho
  vidí (značka, etiketa).

## Zálohy

- Databáze i fotky se zálohují: na VPS `~/zaloha-db.sh` v cronu ve 3:00
  (14 dní zpět), na Macu `~/Data/_zalohy/stahni-zalohy.sh` přes launchd ve
  20:00, a když je připojený NAS, kopíruje i tam.
- Ruční dump na serveru:
  ```bash
  set -a && . ./.env.local && set +a
  PGPASSWORD="$DB_PASSWORD" pg_dump -h "$DB_HOST" -U "$DB_USER" "$DB_NAME"
  ```
- **Fotky produktů žijí v `uploads/` na serveru a nejsou v gitu** — zálohují se zvlášť. Klon repozitáře je bez nich.

## Hesla

- **Do popisu commitu se nikdy nepíše hodnota hesla ani klíče.** 13. 5. 2026
  vznikl commit, který heslo do administrace vypsal ve zprávě — kód byl přitom
  správně (`process.env.ADMIN_PASSWORD`), prozradil to popis.
  V **veřejném** repozitáři. Historie je trvalá.
- Náprava takového úniku **není přepis historie, ale změna hesla.** Jakmile
  neplatí, je zápis neškodný. Heslo vyměněno 21. 8. 2026.
- **Dvě různá hesla, snadno se pletou:** heslo do administrace (jen v
  `.env.local` na serveru) a aplikační heslo Googlu „Retro Kredenc web"
  (Verčin účet, odesílá zprávy z formuláře). Když se změní heslo ke Google
  účtu, **Google aplikační hesla zruší** a formulář přestane odesílat.
- Jestli heslo na serveru je to staré, se dá zjistit **porovnáním otisků**
  (`sha256sum` hodnoty na serveru proti hodnotě na Macu) — bez vypsání hesla.
