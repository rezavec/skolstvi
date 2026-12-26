# Předání projektu: Školní IT helpdesk

Tenhle dokument je psaný pro **AI asistenta, který projekt přebírá** — ne pro
uživatele. Obsahuje to, co není vidět z kódu: proč jsou věci udělané tak, jak
jsou, co se už zkusilo a nefungovalo, a kde jsou miny.

Stav k poslednímu ověření: aplikace je **hotová a ověřená, ale nenasazená**.

---

## 1. Kontext — kdo a proč

**Uživatel:** Petr (GitHub `rezavec`). Učitel informatiky na základní škole,
který zároveň spravuje veškeré školní IT. Není to profesionální vývojář —
projekt vznikl jako „vibecoding", tedy zadáváním záměru AI, ne psaním kódu.
Komunikace probíhá **česky** a očekává se česky i kód (komentáře, UI texty,
commit messages).

**Širší záměr:** repozitář `rezavec/skolstvi` má být **sada nástrojů pro
školy**, ne jeden projekt. Helpdesk je první z nich. Druhý (`edu-znacka`)
už v repozitáři taky je. Z toho plyne: každý projekt je samostatná složka,
nasaditelná nezávisle, s vlastním README a vlastním `package.json`.

**Co helpdesk řeší:** Petr dostává hlášení závad ústně na chodbě, SMS,
e-mailem a přes Teams. Zapomínají se. Zároveň nemá čím doložit, kolik práce
odvedl. Aplikace má tedy **dva výstupy, oba stejně důležité**:

1. frontu „co mám udělat" (seřazenou, aby se vědělo, co dřív),
2. archiv „co jsem udělal" (použitelný jako výkaz práce pro ředitele).

Druhý bod je důvod, proč je při uzavírání tiketu **vynucené** vyplnit pole
„co jsem udělal". Kdyby to bylo nepovinné, archiv by byl k ničemu a aplikace
by splnila jen polovinu účelu. Tohle nikdy neoslabuj.

---

## 2. Kde to leží — a VAROVÁNÍ k větvím

Repozitář: **https://github.com/rezavec/skolstvi** (veřejný).

### Topologie větví je nestandardní

```
claude/sweet-bell-2hzhps  ← VÝCHOZÍ VĚTEV, obsahuje oba projekty
  0fd70b2  Merge pull request #2 (edu-znacka)
  cf13cb3  Edu značka            ← = origin/claude/vigilant-heisenberg-mmqx4n
  84de6dc  Helpdesk (KOŘENOVÝ COMMIT — nemá rodiče!)

main                      ← jen helpdesk, NESOUVISEJÍCÍ historie
  2a42de7  Merge pull request #1
  860c8cf  Helpdesk              ← = origin/projekt/helpdesk
  f3b3fc8  Založení repozitáře
```

Na originu jsou tedy **čtyři** větve: `claude/sweet-bell-2hzhps`, `main`,
`projekt/helpdesk` (head PR #1) a `claude/vigilant-heisenberg-mmqx4n`
(head PR #2). Obě poslední jsou po sloučení a nikdo je nesmazal.

**Klíčové:** `84de6dc` je kořenový commit bez rodičů. `main` a
`claude/sweet-bell-2hzhps` tedy mají **nesouvisející historie** (unrelated
histories) — vznikly dvě paralelní linie se stejným obsahem helpdesku.

Ověřitelná fakta:

- Strom složky `helpdesk/` byl ve chvíli sloučení obou PR **bajt po bajtu
  identický** na všech čtyřech větvích: `204bb362f0b4bf3c9515182b708da4ae66e08d52`.
  Ověříš si to kdykoli přes `git rev-parse 84de6dc:helpdesk` a
  `git rev-parse 860c8cf:helpdesk`. Head větví se od té doby mění, jak do
  složky přibývají soubory (třeba tenhle dokument), ale **kód helpdesku se
  od PR #1 nezměnil** — to je ta podstatná informace.
- Obsahový rozdíl mezi `main` a `claude/sweet-bell-2hzhps`: `main` **nemá
  `edu-znacka/`** (99 souborů) a nemá v kořenovém `README.md` odstavce
  o druhém projektu. `git diff` mezi nimi hlásí 100 souborů — těch 99 plus
  kořenový `README.md`. Složka `helpdesk/` v tom rozdílu není.
- Výchozí větev repozitáře je pořád `claude/sweet-bell-2hzhps`. Uživatel ji
  měl přepnout na `main`, ale neudělal to a pak už se pracovalo dál na ní.

**Co z toho plyne pro tebe:**

- Kanonický je **`claude/sweet-bell-2hzhps`** — je výchozí a má oba projekty.
- `git merge main` by si vyžádal `--allow-unrelated-histories`. **Needělej to**
  bez výslovného pokynu; obsah helpdesku je stejně identický, takže není co
  slučovat.
- Sloučené větve `projekt/helpdesk` a `claude/vigilant-heisenberg-mmqx4n`
  existují dál, stejně jako `main`. Uživatel je nesmazal — ptal se na to
  a odpověď byla „až řekneš". **Nemaž v jeho repozitáři nic bez výslovného
  pokynu.**
- Pracuj na větvi, kterou ti zadá prostředí (`claude/<něco>`), a pushuj tam.
  PR otevírej jen když o něj uživatel výslovně požádá — jednou už se ptal
  „Co je PR?", takže vysvětlení oceňuje, ale nechce je automaticky.

### Pull requesty

| PR | Co | Kam sloučeno |
| --- | --- | --- |
| #1 | Helpdesk (53 souborů, 13 039 řádků, 1 commit) | `main`, 8. 11. 2026 |
| #2 | Edu značka | `claude/sweet-bell-2hzhps` |

Repozitář **nemá CI** — žádné GitHub Actions, žádné kontroly na PR. Ověřování
běží lokálně (viz kapitola 12).

---

## 3. Stav projektu

| Co | Stav |
| --- | --- |
| Kód | hotový, kompletní pro v1 |
| `tsc --noEmit` | čistý (ověřeno opakovaně) |
| `next build` | prochází, 12 routes |
| `eslint` | čistý |
| `npm audit --omit=dev` | 0 zranitelností |
| End-to-end test | **34 kontrol, 0 selhání** proti skutečnému Postgresu |
| Nasazení na Vercel | **NEUDĚLÁNO** |
| Neon databáze | **NEZALOŽENA** |
| Resend / DNS pro `zsulesa.cz` | **NENASTAVENO** |
| Reálné použití ve škole | zatím vůbec |

Takže: funguje to, ale nikdo to ještě nepoužil. Při prvním nasazení se dají
čekat drobnosti, které lokální test neodhalí (hlavně kolem Resendu a DNS).

---

## 4. Co rozhodl uživatel (a co neměnit)

Tohle jsou jeho vlastní rozhodnutí, ne návrhy AI. **Neměň je bez ptaní.**

**Hosting: Vercel + Neon Postgres**, auto-deploy z repozitáře. Zná to,
je to zadarmo pro tuhle velikost.

**Identifikace žadatele: magic link na školní e-mail, omezený na doménu.**
Tohle je jeho vlastní nápad, který nahradil všechny varianty, co dostal
nabídnuté. Doslova:

> „Zadal by svůj email, na který by přišel link, který by byl to přihlášení
> pro zadání daného problemu. To by zároven vyfiltrovalo, že by mě nemohl
> spamovat někdo bez emailu naší školy. Musel by být zadán email
> s @zsulesa.cz"

Dvě věci v jedné: identifikace *a* antispam. Původní zadání znělo „bez
jakéhokoli přihlašování", ale tohle ho nahradilo — důležité je, že **kolegové
si nezakládají účty a nepamatují hesla**, ne že se vůbec nepřihlašují.

**Pořadí: nejdřív přihlášení, pak formulář závady.** (Druhá varianta byla
vyplnit závadu a pak si nechat poslat potvrzovací odkaz — tu odmítl.)

**Admin: jedno heslo + cookie.** Žádné uživatelské účty, je na to sám.

**Maily: Resend.**

**Doména školy: `zsulesa.cz`.**

Rozsah v1 nechal na AI („bez preference").

---

## 5. Jak to funguje z pohledu lidí

**Kolega (žadatel):**
`/` → zadá školní e-mail → přijde mail s odkazem → klik →
`/nahlasit` (formulář: co, kde, kategorie, priorita, popis, nepovinně jméno) →
`/moje/<kód>` (detail s historií) → může přidat komentář.
Přihlášení drží **90 dní**, takže podruhé už jde rovnou na formulář.
**Odpověď na uzavřený tiket ho znovu otevře** — je to slíbené v mailu
o vyřešení a test to hlídá.

**Správce IT (Petr):**
`/admin/prihlaseni` (heslo) → `/admin` fronta → `/admin/tiket/<kód>` →
mění stav, píše žadateli, zapisuje interní poznámky → při uzavření vyplní
„co jsem udělal" a nepovinně čas → `/admin/hotovo` archiv s filtrem období
a exportem do CSV. Admin cookie drží **30 dní**.

**Stavy:** `new` Nový → `in_progress` Řeším → `waiting` Čeká (díly, servis) →
`done` Hotovo, plus `rejected` Zamítnuto.
Otevřené = new, in_progress, waiting. Uzavřené = done, rejected.

**Kategorie:** `pc`, `printer`, `projector`, `network`, `software`, `other`.
**Priority:** `high` (váha 3), `normal` (2), `low` (1).

**Maily se posílají přesně tři** a je to záměr, ne nedodělek:
1. přihlašovací odkaz (žadateli),
2. upozornění na nový tiket (správci, jen když je vyplněný
   `ADMIN_NOTIFY_EMAIL`),
3. „je to hotové" (žadateli, jen při přechodu do `done`/`rejected`).

Žádné „změnil jsem stav na Řeším", žádné „někdo komentoval". Důvod: kdyby to
zasypalo schránky, lidi si to zafiltrují a přestanou číst i ten důležitý mail.

---

## 6. Datový model

Tři tabulky, `src/db/schema.ts`.

### `tickets`
`id` serial PK · `code` varchar(10) UNIQUE · `requester_email` ·
`requester_name` (nullable) · `location` · `category` · `priority` (default
`normal`) · `title` · `description` · `status` (default `new`) ·
`created_at` · `started_at` (nullable) · `resolved_at` (nullable) ·
`resolution` (nullable) · `time_spent_minutes` (nullable int)
Indexy: `status`, `created_at`, `requester_email`, `resolved_at`.

**Proč `code` a ne `id` v URL:** `T-7F3K` se dá přečíst po telefonu a z adresy
nejde hádat cizí tikety podle pořadí. Abeceda `23456789ABCDEFGHJKMNPQRSTUVWXYZ`
— bez 0/O/1/I/L, protože se to opisuje z papíru. 31⁴ ≈ 920 tisíc kombinací;
`createTicket` má retry na unique violation (5 pokusů).
`normalizeTicketCode()` zvládne i `t7f3k` nebo `T7F3K`.

### `ticket_events`
`id` · `ticket_id` FK → tickets **ON DELETE CASCADE** · `type` ·
`body` · `author` · `created_at`. Index na `ticket_id`.

`type` ∈ `status_change` | `comment` | `internal_note`.
`author` je `"admin"` nebo e-mail žadatele.

**Jedna tabulka schválně pokrývá timeline, diskuzi i audit.** Rozdělovat to
na tři by znamenalo tři dotazy a slučování v paměti kvůli jednomu seznamu.

**`internal_note` se žadateli NIKDY nezobrazí** a filtruje se **už v SQL**
(`getTicketEvents` bez `includeInternal` přidá `ne(type, 'internal_note')`).
Záměrně v SQL, ne v šabloně — aby to nešlo rozbít úpravou komponenty.
Test to hlídá na dvou místech: v pohledu žadatele i v CSV exportu.

### `magic_tokens`
`id` · `token_hash` varchar(64) UNIQUE · `email` · `ip` (nullable) ·
`created_at` · `expires_at` · `used_at` (nullable).
Indexy: (`email`,`created_at`), (`ip`,`created_at`).

V databázi je **jen SHA-256 hash**, nikdy token sám. Tabulka slouží zároveň
jako úložiště pro rate limit — proto ty indexy a proto se tu drží IP.

### Migrace

**Migrace se necommitují.** `drizzle.config.ts` má `out: "./drizzle"`, ale
složka v repozitáři není — workflow je `npm run db:push` (drizzle-kit
porovná schéma s databází a doaplikuje rozdíl). Pro vývoj je to pohodlné.
**Až v databázi budou reálná data, push může být destruktivní** (přejmenování
sloupce vidí jako drop+add). Jakmile se to nasadí doopravdy, přejdi na
`db:generate` + commitované migrace. Tohle je nejdůležitější technický dluh.

---

## 7. Mapa routes a oprávnění

| Route | Typ | Kdo | Poznámka |
| --- | --- | --- | --- |
| `/` | page | kdokoli | zadání e-mailu; přihlášený redirect na `/nahlasit` |
| `/prihlaseni/potvrdit` | **GET route handler** | kdokoli s tokenem | spotřebuje token, nastaví cookie, redirect `/nahlasit` |
| `/prihlaseni/neplatny-odkaz` | page (statická) | kdokoli | jediná statická stránka kromě 404 |
| `/nahlasit` | page | žadatel | bez cookie redirect na `/` |
| `/moje` | page | žadatel | jen vlastní tikety |
| `/moje/[kod]` | page | žadatel | cizí tiket → **404**, ne 403 |
| `/admin/prihlaseni` | page | kdokoli | **mimo** route group `(chraneno)` |
| `/admin` | page | admin | fronta |
| `/admin/hotovo` | page | admin | archiv, filtr `?od=&do=` |
| `/admin/tiket/[kod]` | page | admin | detail |
| `/admin/export` | **GET route handler** | admin | CSV, **vlastní kontrola přihlášení** |

Všechny stránky kromě `/prihlaseni/neplatny-odkaz` jsou **dynamické** (`ƒ`),
protože čtou session cookie.

Server Actions: `requestMagicLink`, `logout`, `adminLogin` (`actions/login.ts`),
`createTicket`, `addRequesterComment` (`actions/tickets.ts`),
`changeStatus`, `addAdminComment`, `addInternalNote`, `adminLogout`
(`actions/admin.ts`).

---

## 8. Architektura

| Vrstva | Čím | Verze |
| --- | --- | --- |
| Framework | Next.js App Router | **16.4.5** |
| React | | 19.3.0 |
| Styl | Tailwind CSS 4 (přes `@tailwindcss/turbopack`) | ^4 |
| DB | PostgreSQL + Drizzle ORM | ^0.45.4 |
| Driver | `pg` (node-postgres) | ^8.23.1 |
| Session | vlastní, HS256 JWT přes `jose` | ^6.2.15 |
| Validace | Zod | ^4.6.7 |
| Maily | Resend SDK + vlastní `console` driver | ^6.37.0 |
| Node | | 20.9+ |

Rozvrstvení: `app/` (stránky a handlery) → `actions/` (mutace) →
`db/queries.ts` (**všechny** SQL dotazy) → `db/schema.ts`.
`lib/` je bez závislosti na Next kromě `session.ts` a `rate-limit.ts`
(čtou `cookies()` / `headers()`).

Serverové moduly mají `import "server-only"` — `db/`, `lib/env.ts`,
`lib/session.ts`, `lib/magic-link.ts`, `lib/rate-limit.ts`, `lib/mail*`.

Dvě místa, která se vyplatí znát:
- **`src/lib/statuses.ts`** — všechny stavy, kategorie, priority, jejich
  české labely a Tailwind třídy odznaků. Změna textu nebo přidání stavu =
  jeden soubor.
- **`src/db/queries.ts`** — všechny dotazy. Nikdy nepiš SQL jinde.

---

## 9. Technická rozhodnutí a proč

Tohle je nejdůležitější kapitola. Každý bod už někdo rozhodl z konkrétního
důvodu; než ho změníš, přečti důvod.

### `pg` místo `@neondatabase/serverless`
HTTP driver Neonu **neumí transakce** — má jen `batch()`. Původní verze
`batch()` používala a narazila: s lokálním Postgresem kód nefungoval, protože
`batch()` na klasickém driveru neexistuje (a naopak `transaction()` neexistuje
na HTTP driveru). Místo dvou verzí kódu pro lokál a produkci se driver vyměnil
za obyčejný `pg`. Stejný kód teď mluví s Neonem i s Postgresem na notebooku.
**Daň:** na Vercelu je nutný **pooled** connection string (ten s `-pooler`),
jinak si každá serverless instance drží vlastní spojení a Neon je brzy začne
odmítat. Pool má `max: 5` a vytváří se **líně**, aby `next build` nepotřeboval
`DATABASE_URL`. Export `db` je `Proxy`, který spojení naváže až při prvním
dotazu.

### Cache Components (PPR) vypnuté
`cacheComponents: false`, `partialPrefetching: false` v `next.config.ts`.
Každá stránka čte session cookie a podle ní sahá do DB — není co
prerenderovat. Se zapnutými Cache Components je volání `cookies()` mimo
`<Suspense>` **build error**, takže by to znamenalo Suspense hranice a
`"use cache: private"` ceremonii okolo každé stránky za nulový přínos.
Je to dokumentovaná a podporovaná cesta, ne obcházení —
viz `node_modules/next/dist/docs/01-app/02-guides/caching-without-cache-components.md`.

### Guard administrace v route group `(chraneno)`
**Layouty se v App Routeru VNOŘUJÍ, nenahrazují.** Tohle byla jediná reálná
chyba, kterou odhalil až test: guard seděl v `app/admin/layout.tsx` a platil
tím pádem i pro `/admin/prihlaseni`, která se přesměrovávala sama na sebe →
`ERR_TOO_MANY_REDIRECTS`. Pokus to „opravit" vnořeným
`app/admin/prihlaseni/layout.tsx` nefunguje — vnořený layout nenahrazuje
rodičovský. Řešení: guard a chráněné stránky do
`app/admin/(chraneno)/layout.tsx`, přihlašovací stránka zůstává mimo skupinu.
Název v závorkách se do URL nepropisuje, takže adresy jsou dál `/admin`,
`/admin/hotovo`, `/admin/tiket/<kód>`.

### Bezstavová session místo tabulky
Podepsaný JWT v httpOnly cookie, žádná tabulka sessions. Pro tuhle velikost
je to nejjednodušší, co funguje — nic se neuklízí a nepřidává to dotaz do DB
na každý request. **Daň:** odhlásit jednoho konkrétního člověka na dálku
nejde. Když by bylo potřeba odhlásit všechny, mění se `APP_SECRET`.
`secure: true` jen v produkci — přes http na localhostu by prohlížeč secure
cookie neuložil. `sameSite: "lax"` je nutné, aby cookie přežila příchod
z e-mailového klienta.

### Vlastní magic link místo NextAuth
NextAuth umí přesně tenhle flow, ale přitáhne adaptéry a konfiguraci. Vlastní
implementace je necelých 200 řádků ve třech souborech, celá na očích:
`lib/magic-link.ts` (47 řádků), `lib/session.ts` (118) a
`app/prihlaseni/potvrdit/route.ts` (34). U projektu, který má sloužit jako
čitelný vzor pro další školy, to vyhrálo.

### `console` mail driver
`MAIL_DRIVER=console` nic neposílá — mail vypíše do terminálu a uloží do
`.dev-mail/last.json` (poslední) a `.dev-mail/log.jsonl` (historie).
**Na tomhle stojí celý end-to-end test**: přečte si z `last.json` odkaz a
projde přihlášení bez poštovní schránky. Zápis na disk je best-effort
v `try/catch`, protože na Vercelu je souborový systém read-only — kdyby tam
někdo omylem nechal `console`, aplikace nespadne.

### Chyba odeslání mailu se nepropaguje
`sendMail()` vrací `{ ok, error }` místo vyhození výjimky. Když spadne pošta,
nemá kvůli tomu spadnout založení tiketu — tiket vznikne a je ve frontě, jen
o něm nepřijde upozornění. **Výjimka:** u přihlašovacího odkazu se neúspěch
uživateli **ukáže**, protože bez mailu se nedostane dál.

### CSV pro český Excel
Oddělovač **středník** (čárku čte český Excel jako desetinnou a nasype
všechno do jednoho sloupce), **BOM** na začátku (jinak Excel čte soubor
ve windows-1250 a místo diakritiky jsou „Ăˇ"), konce řádků **CRLF**.
A bezpečnostní vrstva: hodnota začínající na `=`, `+`, `-`, `@`, tab nebo CR
se v Excelu vyhodnotí jako **formule** — popisy závad píšou lidi, takže se
takové hodnotě předsadí apostrof. Export má `Cache-Control: no-store`,
protože obsahuje jména a adresy.

### Fronta je plochý seznam, ne kanban sloupce
Řazení: priorita sestupně, v rámci priority od nejstaršího (`sql` CASE na
váhy 3/2/1). Co leží nejdéle a spěchá, je nahoře. Petr to bude otevírat
na mobilu mezi hodinami — jeden sloupec, prstem shora dolů.

### Cizí tiket vrací 404, ne 403
Jinak by šlo uhádnutím kódu zjistit, že nějaký tiket existuje. Stejný princip
u neplatného odkazu: nerozlišuje se „propadl" / „už použitý" / „neexistuje".

---

## 10. Bezpečnostní model

**Model hrozby:** jediné místo, kam může kdokoli z internetu poslat POST a
nechat aplikaci odeslat e-mail, je přihlašovací formulář. Všechno ostatní je
za cookie. Formulář je proto ošetřený v tomhle pořadí: *je to e-mail → je na
povolené doméně → neposlali jsme na ni pět odkazů za hodinu → teprve pak se
něco odešle.*

| Opatření | Kde | Detail |
| --- | --- | --- |
| Kontrola domény **přesnou shodou** | `lib/magic-link.ts` | `email.split("@")[1]` ∈ seznam. Ne „končí na" — jinak projde `zsulesa.cz.utocnik.cz` i `nasezsulesa.cz` |
| Rate limit | `lib/rate-limit.ts` | 5 odkazů / adresu / hodinu, 20 / IP / hodinu. Počítá se z `magic_tokens`, takže nepotřebuje stav v paměti (což by na serverless stejně nefungovalo) |
| Token | `lib/magic-link.ts` | 32 náhodných bajtů base64url, v DB jen SHA-256 hex, platnost 30 min, jednorázový |
| Atomická spotřeba | `db/queries.ts` → `consumeMagicToken` | **jeden** `UPDATE ... WHERE hash=? AND used_at IS NULL AND expires_at > now() RETURNING email`. Dvě souběžná kliknutí nemůžou projít obě |
| Admin heslo | `lib/session.ts` | obě strany se prohashují SHA-256 a pak `timingSafeEqual` — bez hashování by `timingSafeEqual` při rozdílné délce vyhodil výjimku a prozradil délku hesla |
| Escapování v HTML mailech | `lib/mail-templates.ts` | funkce `esc()` na každou uživatelskou hodnotu |
| Robots | `app/layout.tsx` | `robots: { index: false, follow: false }` — interní nástroj |

### Nejdůležitější pravidlo: layout NENÍ bezpečnostní hranice

Guard v `(chraneno)/layout.tsx` chrání **jen zobrazení stránek**:

- **Server Actions** se dají zavolat přímo POSTem na jejich endpoint, mimo
  jakýkoli layout → proto má každá **mutující** akce v `actions/admin.ts` na
  začátku `await requireAdmin()`: `changeStatus`, `addAdminComment`,
  `addInternalNote`. (`adminLogout` ji nevolá — odhlásit nepřihlášeného je
  neškodné.)
- **Route handlery** se layoutem vůbec nerenderují → proto má
  `/admin/export` vlastní `if (!(await isAdmin())) return 401`. Bez toho by
  byl celý archiv včetně jmen a e-mailů veřejně stažitelný. Test to hlídá.
- Stejně tak si `createTicket` a `addRequesterComment` samy ověřují session
  žadatele a u komentáře navíc **vlastnictví tiketu**.

Platí i opačně: HTML `required` v prohlížeči je jen pohodlí, všechno se
validuje znovu na serveru (Zod). Test schválně odstraní `required` z DOM,
aby ověřil serverovou kontrolu, ne tu prohlížečovou.

### GDPR

Aplikace ukládá jména, školní e-maily a popisy závad — osobní údaje
zaměstnanců. V README je kapitola s tím, co s tím: oprávněný zájem školy,
mazání starších tiketů SQL příkazem (`ON DELETE CASCADE` vezme i historii),
mazání na žádost konkrétního člověka, upozornění že CSV nemá ven ze školy,
a **region Neonu v EU** (Frankfurt). Pokud se tohohle tématu dotkneš,
nezlehčuj to — je to škola, ne hobby projekt.

---

## 11. Co se při vývoji pokazilo

Ať se do toho nevracíš. Všechno níž je už opravené.

1. **Dva paralelní `cd` v Bash volání** zapsaly soubory do kořene repozitáře
   místo do `helpdesk/`. → **Používej absolutní cesty u každého zápisu.**
2. **`cat > cesta/soubor` tiše selhalo**, protože neexistoval rodičovský
   adresář, a `set -e` to u přesměrování nezachytilo — skript vypsal „OK".
   → `mkdir -p` předem a ověřuj `test -s`.
3. **`sql.raw()` s interpolovanými poli stavů a `as never` přetypováními.**
   S natvrdo zapsanými konstantami to bylo bezpečné, ale je to vzor, který
   někdo zkopíruje na uživatelský vstup. Nahrazeno `inArray()`, `ne()`
   a správně otypovaným `PgUpdateSetSource`. **Žádné `as never` v tomhle
   projektu není, ať tam nepřibyde.**
4. **`PageProps<"/moje/[kod]">` neexistoval** → `npx next typegen`. Globální
   typy `PageProps`, `LayoutProps`, `RouteContext` jsou **generované** do
   `.next/types/`. Po čerstvém klonu, dokud neproběhl `next dev`, `next build`
   nebo `next typegen`, **`tsc --noEmit` na nich spadne**. Není to chyba kódu.
5. **`db.batch()` vs `db.transaction()`** — viz kapitola 9, výměna driveru.
6. **`import { chromium } from "playwright"`** hodilo `ERR_MODULE_NOT_FOUND`,
   protože ESM resolution ignoruje `NODE_PATH`. Řešeno přes `createRequire`,
   který respektuje CommonJS resolution a najde i globálně nainstalovaný
   Playwright.
7. **Test chytal špatný `[role="alert"]`** (na stránce byly dva, jeden prázdný
   z dev overlaye). Řešeno stabilními `data-testid` hooky — `form-error`,
   `field-error`, `link-sent`, `status-saved`, `note-saved` — a helperem
   `waitForFormResult()`. Vedlejší přínos: test nezávisí na českých textech
   v UI. **Ty testid atributy jsou součástí kontraktu testu, nemaž je.**
   (Playwright taky neumí spojit čárkou text engine a CSS selektor.)
8. **`ERR_TOO_MANY_REDIRECTS` na `/admin`** — reálná chyba, kterou odhalil
   až test. Viz route group v kapitole 9. Komentáře, které tvrdily, že
   vnořený layout rodičovský „nahrazuje", byly opravené.
9. **Pořadí testů:** CSV export musí běžet **před** testem znovuotevření.
   Znovuotevřený tiket už není uzavřený, takže správně mizí z exportu —
   při opačném pořadí selžou dvě kontroly na správném chování aplikace.
10. **Label priority se ořezával na mobilu** („Normální — potřebuju to tento
    týder") — odhaleno až ze screenshotu na 390×844. Zkráceno na
    „Normální — tento týden". **Vizuální kontrolu screenshotem nevynechávej**,
    typecheck a testy tohle nechytí.
11. **`.env.example` byl gitignorovaný** — `.gitignore` z `create-next-app`
    má `.env*` bez negace. Doplněno `!.env.example`.
12. **Větev pojmenovaná `helpdesk` kolidovala se složkou `helpdesk/`** —
    `fatal: ambiguous argument 'helpdesk'`. Přejmenováno na `projekt/helpdesk`.

### Metodická poznámka

Next.js 16 je **novější než trénovací data**. Soubor `helpdesk/AGENTS.md`
(generuje ho `next dev`, je commitovaný schválně) na to upozorňuje a říká:
**než začneš psát kód, přečti si příslušnou příručku v
`node_modules/next/dist/docs/`.** Dělej to. Ověřené tímhle způsobem byly mimo
jiné: async Request APIs (`cookies()`, `headers()`, `params`, `searchParams`
jsou všechno Promises), `revalidateTag(tag, profile)` se druhým argumentem,
nové `updateTag()` a `refresh()`, přejmenování `middleware` → `proxy`.
Stejně tak se ověřovala API knihoven místo hádání: Zod 4 má `z.email()`
nahoře (ne `z.string().email()`), třetí parametr `pgTable` musí vracet
**pole**, ne objekt.

---

## 12. Jak to rozchodit a ověřit

```bash
cd helpdesk && npm install
```

```bash
cp .env.example .env.local
```

Vyplň minimálně `DATABASE_URL`, `APP_SECRET` (≥ 32 znaků),
`ADMIN_PASSWORD`, `ALLOWED_EMAIL_DOMAINS=zsulesa.cz`.
`MAIL_DRIVER` nech na `console`.

```bash
npm run db:push
```

```bash
npm run dev
```

Přihlašovací odkaz najdeš **v terminálu**, kde běží dev server, nebo
v `.dev-mail/last.json`.

### End-to-end test

```bash
npm run smoke
```

Potřebuje běžící dev server, `MAIL_DRIVER=console` a Playwright
(`npm install -D playwright && npx playwright install chromium`).
V cloudovém kontejneru bývá Playwright předinstalovaný globálně — proto to
`createRequire`.

**34 kontrol ve 13 sekcích:** omezení na školní domény · přihlášení magic
linkem · jednorázovost odkazu · zadání tiketu · izolace mezi žadateli ·
rate limit · administrace (redirect, špatné i správné heslo) · vynucený zápis
práce při uzavírání · interní poznámka · uzavření a mail žadateli · pohled
žadatele po uzavření · CSV export (401 bez přihlášení, BOM, středník,
diakritika, obsah, neprosáknutí interní poznámky) · znovuotevření odpovědí.

**Dvě úskalí testu:**
- Čeká `ADMIN_NOTIFY_EMAIL=spravce@zsulesa.cz` a `ADMIN_PASSWORD` buď
  z prostředí, nebo `tajneheslo123`. S jinou adresou jedna kontrola selže —
  není to chyba aplikace. (README tohle nezmiňuje, mohlo by.)
- **Pouštěj ho jen na vývojové databázi.** Zakládá tikety a sežere část
  hodinového rate limitu.

Postgres v kontejneru bez Dockeru: binárky bývají v
`/usr/lib/postgresql/16/bin/`. Datadir založ **jako root** někde, kam
uživatel `postgres` dosáhne (např. `/var/tmp/pgdata`), pak `chown postgres`
a teprve `su postgres` pro `initdb`/`pg_ctl`. Scratchpad adresáře mívají
práva `drwx------ root`, kudy se `postgres` neprotáhne.

---

## 13. Známé nedostatky

Nic z toho není blokující, ale měl bys o tom vědět.

**Zastaralé cesty v komentářích.** `src/actions/admin.ts:25` a
`src/app/admin/export/route.ts:12` odkazují na `app/admin/layout.tsx`, který
neexistuje — guard je v `app/admin/(chraneno)/layout.tsx`. Tvrzení („layout
není bezpečnostní hranice") platí, jen ta cesta je špatně. Kosmetika.
Třetí výskyt téže cesty, v `src/app/admin/(chraneno)/layout.tsx:12`, je
**správně** — je hypotetický („Kdyby guard seděl v app/admin/layout.tsx…").

**Časová zóna u filtru období.** `parseDateRange()` staví
`new Date("YYYY-MM-DDT00:00:00")` v **lokální zóně serveru** — na Vercelu
UTC, ale `resolved_at` je `timestamptz`. Filtr „od 6. 11." tak na produkci
začíná v 01:00 středoevropského času. Tikety uzavřené mezi půlnocí a první
hodinou ranní v hraniční den vypadnou. Oprava = počítat hranice v
`Europe/Prague`.

**Žádné stránkování.** Fronta i archiv načítají všechny řádky. Při školním
objemu (desítky až stovky tiketů ročně) je to jedno, po pár letech archivu
ne.

**Admin nemůže změnit prioritu, kategorii ani místo.** Mění se jen stav,
„co jsem udělal" a čas. Když kolega zvolí prioritu špatně, nedá se to
přeřadit. Pravděpodobně první věc, kterou si Petr vyžádá.

**`reopenTicket` nastavuje stav vždy na `new`**, i když byl tiket
`rejected`. Zamítnutý tiket se tedy odpovědí vrátí do fronty jako nový.
Spíš záměr než chyba, ale není to nikde řečeno.

**Mrtvý kód.** `todayInputValue()` v `lib/date-range.ts` se nikde nepoužívá
(navíc počítá dnešek v UTC) a stejně tak `dateRangeSchema` ve
`lib/validation.ts` — filtr období jde přes `parseDateRange()`, ne přes Zod.

**`z.enum(Object.keys(...) as [string, ...string[]])`** ve `validation.ts`
ztrácí literálové typy — funguje, ale TypeScript nepohlídá tolik, kolik by
mohl.

**Migrace se necommitují** — viz kapitola 6. Největší dluh.

**Žádné unit testy.** Jediné ověření je end-to-end smoke test. U čistých
funkcí (`csv.ts`, `ticket-code.ts`, `date-range.ts`, `statuses.ts`) by se
pár unit testů vyplatilo.

**Žádné CI.** Nic se nekontroluje automaticky na PR.

**Fotka k tiketu chybí záměrně.** U „nefunguje tiskárna" by hodně pomohla,
ale vyžaduje další službu (Vercel Blob) a další konfiguraci při nasazení.
Schéma i formulář jsou navržené tak, aby to šlo doplnit jedním sloupcem
a jedním polem, ne přestavbou.

---

## 14. Co dál

**Nejbližší kroky jsou uživatelovy, ne tvoje:**

1. Založit projekt na Neonu, **region v EU**, vzít **pooled** connection
   string (ten s `-pooler`).
2. Naimportovat repozitář do Vercelu a nastavit **Root Directory na
   `helpdesk`**. Bez toho Vercel aplikaci v kořeni nenajde. (Repozitář má
   víc projektů — `edu-znacka` má Root Directory `edu-znacka/web`.)
3. Vyplnit Environment Variables, `APP_URL` bez lomítka na konci.
4. Spustit `npm run db:push` z notebooku proti Neonu.
5. Resend: přidat doménu `zsulesa.cz`, nechat správce domény přidat DNS
   záznamy (SPF, DKIM, návratová cesta), počkat na ověření, pak teprve
   přepnout `MAIL_DRIVER=resend`. **Dokud DNS nejsou hotové, nech `console`**
   — Resend by odesílání odmítl.

**Co se nabízí dál** (uživatel to zatím nezadal):
možnost přeřadit prioritu · fotka k tiketu · QR kódy po třídách
s předvyplněnou místností · opakující se úkoly (revize, zálohy) ·
evidence techniky.

---

## 15. Jak na tomhle projektu pracovat

- **Česky.** UI texty, komentáře, commit messages, README. Tón v UI je
  konkrétní a lidský („Napiš, kde to je — číslo třídy, kabinet, sborovna"),
  ne korporátní. Drž ho.
- **Komentáře vysvětlují proč, ne co.** Celý kód je psaný tak, aby se v něm
  vyznal i někdo, kdo není vývojář — je to vzor pro další školy. Dodržuj to.
- **Next.js 16 je novější než tvoje trénovací data.** Čti
  `node_modules/next/dist/docs/` dřív, než začneš psát. Viz `AGENTS.md`.
- **Nehádej API knihoven** — ověř si je v typech v `node_modules`.
- **Absolutní cesty** u každého zápisu souboru, žádné paralelní `cd`.
- **Po změně spusť** `npx tsc --noEmit`, `npm run lint`, `npm run build`
  a `npm run smoke`. Smoke test je to jediné, co odhalí chyby jako ten
  redirect loop.
- **Vizuální změny zkontroluj screenshotem**, mobil (390×844) i desktop
  (1280×900).
- **Nemaž nic v uživatelově repozitáři** — větve, soubory, data — bez
  výslovného pokynu. Už jednou se o to říkalo a odpověď byla „až řekneš".
- **PR otevírej jen na vyžádání.**
- Uživatel není vývojář: vysvětluj, co děláš a proč, bez žargonu, a u každého
  rozhodnutí řekni, co ho to bude stát.
