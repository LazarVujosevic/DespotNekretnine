# Admin panel

Admin panel je deo iste .NET aplikacije kao API. Ovo nije poseban projekat, poseban deploy, niti poseban kontejner.

---

## 1. Tehnička suština

Jedna ASP.NET Core 9 aplikacija (`DespotNekretnine.Api`) servira:

- `/api/*` — JSON Minimal API (za Astro frontend)
- `/admin/*` — Razor Pages admin UI (za klijenta agencije)
- `/uploads/*` — statičke slike

Subdomen `admin.despotnekretnine.rs` je **samo Caddy alias** koji rutira na istu backend instancu. Možemo isto tako da koristimo `despotnekretnine.rs/admin` — subdomen je estetska/operativna stvar, ne arhitekturalna.

---

## 2. Auth model

### Tehnologija
**ASP.NET Core Identity** sa cookie auth. Nije JWT. Nije Astro-strana. Nije external IdP.

### Korisnici
- Inicijalno: **jedan admin korisnik** (`AdminUser`), seed-ovan pri prvom deploy-u.
- Email + password.
- Lozinka hash: BCrypt-equivalent (Identity default `PasswordHasher<TUser>` v3, PBKDF2 sa 100k iteracija).
- 2FA (TOTP) opciono — preporučeno za production.

### Tok logovanja

```
1. Klijent ide na admin.despotnekretnine.rs/admin/properties
2. Middleware: [Authorize] → user nije autentifikovan → 302 → /admin/login
3. Klijent unosi email + password
4. POST /admin/login
   - UserManager.FindByEmailAsync(email)
   - SignInManager.CheckPasswordSignInAsync(user, password, lockoutOnFailure: true)
   - On success: SignInManager.SignInAsync(user, isPersistent: true)
5. Server postavlja Set-Cookie:
   - Name: .AspNetCore.Identity.Application
   - HttpOnly: true
   - Secure: true
   - SameSite: Lax
   - Expires: 8h sliding
6. Redirect na originalno traženu stranicu (ReturnUrl)
7. Sledeći request šalje cookie → middleware validira → propusti
```

### Sigurnosne mere
- **Lockout:** 5 neuspešnih pokušaja → 15min lockout.
- **Password requirements:** min 12 chars, mora imati uppercase + lowercase + cifru + special (Identity policy).
- **Antiforgery (CSRF):** automatski na svakoj Razor Pages formi (`@Html.AntiForgeryToken` + `[ValidateAntiForgeryToken]`).
- **Brute-force zaštita:** rate limit na `/admin/login` (5 req/min/IP).
- **HTTPS only:** Caddy uvek HTTPS, cookie `Secure` flag obavezan u prod-u.
- **IP allowlist (opciono):** Caddy može da ograniči `/admin/*` na specifične IP-eve klijenta (ako radi sa fiksne lokacije).

### Audit log (v2)
Svaka admin akcija (create/update/delete property, login, password change) → red u `audit_log` tabeli. Ne ulazi u MVP.

---

## 3. Rute admin panela

```
GET  /admin                                      → Dashboard
GET  /admin/login                                → Login forma
POST /admin/login                                → Submit login
POST /admin/logout                               → Logout

GET  /admin/properties                           → Lista nekretnina (search, filter, sort, paginate)
GET  /admin/properties/create                    → Forma za novu nekretninu
POST /admin/properties/create                    → Snimi novu
GET  /admin/properties/edit/{id}                 → Edit forma
POST /admin/properties/edit/{id}                 → Snimi izmene
POST /admin/properties/delete/{id}               → Soft delete (is_active=false)
POST /admin/properties/destroy/{id}              → Hard delete (sa potvrdom)
POST /admin/properties/toggle-featured/{id}      → Featured flag
POST /admin/properties/toggle-active/{id}        → Active flag

POST /admin/properties/{id}/images/upload        → Upload slika (multipart)
POST /admin/properties/{id}/images/reorder       → Promena sort_order (JSON)
POST /admin/properties/{id}/images/{imgId}/cover → Postavi kao cover
POST /admin/properties/{id}/images/{imgId}/delete → Obriši sliku

GET  /admin/inquiries                            → Lista poruka (filter: unread, archived)
GET  /admin/inquiries/{id}                       → Detalj poruke
POST /admin/inquiries/{id}/mark-read             → Označi pročitano
POST /admin/inquiries/{id}/archive               → Arhiviraj

GET  /admin/account                              → Moj nalog (promena lozinke, 2FA)
POST /admin/account/change-password              → Promena lozinke
POST /admin/account/enable-2fa                   → Aktivacija 2FA
```

Sve rute pod `/admin/*` zahtevaju autentifikaciju, osim `/admin/login`. Konfigurisano u `Program.cs`:

```csharp
builder.Services.AddRazorPages(opts =>
{
    opts.Conventions.AuthorizeAreaFolder("Admin", "/");
    opts.Conventions.AllowAnonymousToAreaPage("Admin", "/Login");
});
```

---

## 4. UI stack (admin)

Admin nije "designer perfect" — to je interni alat. Cilj: funkcionalan, brz, bez bugova.

| Sloj | Šta | Zašto |
|---|---|---|
| HTML | Razor Pages (`.cshtml`) | Server-rendered, page-centric |
| CSS | **Tabler** (Bootstrap-based admin theme) | Gotov dizajn, profesionalan izgled, free open-source |
| JS sprinkles | **Alpine.js** + **HTMX** | Bez build pipeline-a |
| Upload | **Dropzone.js** | Drag&drop multi-file, progress bar |
| WYSIWYG | **EasyMDE** (markdown editor) | Klijent kuca markdown opis sa toolbar-om |
| Mapa | **MapLibre GL JS** (isto kao javni sajt) | Klik na mapu → snima lat/lng u skriveno polje |
| Tabele | Native HTML + Alpine za sort/search; **Tabulator.js** ako preraste | Manje JS-a u start-u |
| Confirm dialogi | SweetAlert2 ili native `<dialog>` | Za destruktivne akcije |

### Layout admin panela

```
┌─────────────────────────────────────────────────────────────┐
│  Despot Nekretnine — Admin                  [User ▾] [Logout]│
├──────────┬──────────────────────────────────────────────────┤
│ Sidebar  │ Glavni sadržaj                                   │
│          │                                                  │
│ Dashboard│   ┌─────────────────────────────────────────┐   │
│ Nekret.  │   │ Page title                              │   │
│ Poruke   │   │ Toolbar (filter, search, "+ Dodaj")     │   │
│ Account  │   │                                         │   │
│          │   │ Sadržaj — forma ili tabela              │   │
│ Logout   │   │                                         │   │
│          │   └─────────────────────────────────────────┘   │
└──────────┴──────────────────────────────────────────────────┘
```

Tabler tema daje sidebar + topbar + sve form/tabele/dugme stilove besplatno.

---

## 5. Tok unosa nove nekretnine

```
1. /admin/properties → klikne "+ Dodaj nekretninu"
2. /admin/properties/create
   Forma sa step-ovima (single page, sve sekcije):
   - Osnovno (title, type, transaction, price, currency, area, rooms)
   - Lokacija (city, neighborhood, address, mapa pin)
   - Detalji (floor, year_built, heating)
   - Features (multi-select checkboxes)
   - Opis (markdown editor)
   - Status (is_active, is_featured, is_new_construction, availability_date)
3. Submit → POST /admin/properties/create
   - FluentValidation
   - SlugGenerator generiše slug
   - EF Core insert
   - Redirect na /admin/properties/edit/{newId}  ← na tu stranicu se i dodaju slike
4. Na edit stranici:
   - Dropzone za upload slika (može više odjednom)
   - Preuređivanje (drag&drop reorder)
   - Cover selekcija (radio na svakoj slici)
   - "Sačuvaj i objavi" dugme
```

**Bitno:** form fields su lokalizovani na srpski (latinica).

---

## 6. Tok upload-a slika

Detaljan flow zato što je najsloženiji deo admin panela.

```
1. Klijent drag&drop-uje 5 slika u Dropzone na /admin/properties/edit/{id}
2. Dropzone šalje 5 paralelnih POST-ova:
   POST /admin/properties/{id}/images/upload
   multipart/form-data: file=<binary>, antiforgeryToken=<...>
3. Server (po request-u):
   a. Antiforgery token check
   b. Authorize check (cookie auth)
   c. Validate file: max 20MB, MIME u {image/jpeg, image/png, image/heic, image/webp}
   d. Generiši UUID za imageId
   e. Snimi original u /uploads/originals/{imageId}.ext  (briše se posle 7 dana)
   f. ImageProcessor:
      - Učitaj sa ImageSharp
      - Generiši thumb (400px), medium (1200px), large (2400px)
      - Svaka varijanta: i WebP (q80) i AVIF (q50/60)
      - Snimi u /uploads/properties/{propertyId}/{imageId}_{variant}.{ext}
   g. EF Core: insert PropertyImage red
      - file_name = imageId
      - width, height = original dimensions
      - sort_order = MAX(sort_order)+1
      - is_cover = (count == 1 ? true : false)
   h. Return JSON: { id, sort_order, isCover, variants: {...} }
4. Dropzone callback: prikazuje progress, na success dodaje preview u listu slika
5. Klijent može da:
   - Drag&drop preuredi → POST /admin/.../reorder sa novim sort_order array-em
   - Klikne radio za cover → POST /admin/.../cover
   - Klikne X → POST /admin/.../delete (potvrda)
```

**Greške:**
- File too large → 413 + toast
- Wrong MIME → 415 + toast
- ImageSharp greska (corrupt file) → 422 + toast
- Server error → 500 + toast + Sentry alert

**Cleanup:**
- Hangfire daily job `CleanupOriginals` briše `/uploads/originals/*` starije od 7 dana.
- Kad se obriše PropertyImage red → svi varijantni fajlovi se brišu u istoj transakciji.
- Kad se obriše Property (hard delete) → kaskada na sve slike → fajlovi se brišu.

---

## 7. Inbox upita

```
/admin/inquiries
├── Tabovi: [Nepročitane (5)] [Sve] [Arhivirane]
├── Tabela sa kolonama: Datum, Ime, Nekretnina, Email, Telefon, Status
└── Klik na red → /admin/inquiries/{id}
   ├── Detalj poruke
   ├── Link na nekretninu (ako postoji)
   ├── Dugme: "Označi pročitano", "Arhiviraj"
   └── Brza akcija "Odgovori mailom" → mailto: link
```

Notifikacija: pri svakoj novoj poruci (Hangfire job) → mail klijentu na njegovu adresu sa rezimeom + link na /admin/inquiries/{id}.

---

## 8. Dashboard

```
/admin
├── Brojači (4 kartice):
│   - Aktivne nekretnine
│   - Istaknute nekretnine
│   - Nepročitane poruke
│   - Poseta u poslednjih 7 dana (iz Umami API-ja, ako je integrisano)
├── "Najnoviji upiti" (5 redova, link na inbox)
└── "Najnovije nekretnine" (5 redova, link na listing)
```

---

## 9. Account / podešavanja

```
/admin/account
├── Promena lozinke
├── Aktivacija 2FA (TOTP, QR kod)
├── Recovery codes (download)
└── Session log (lista poslednjih login-a sa IP-em i user-agent-om) — v2
```

---

## 10. Šta admin NE radi (i zašto)

| Funkcija | Status | Razlog |
|---|---|---|
| Multi-user (više agenata) | v2 | MVP ima samo klijenta-vlasnika |
| Role i permission-i | v2 | Single user → ne treba |
| WYSIWYG sa HTML editorom | Ne | Markdown je sigurniji + lakši za stilizaciju |
| Direktan SQL editor | Ne | Korisničko sučelje za sve operacije |
| Export svih podataka u Excel | v2 | Lepa-imati funkcija, ne MVP |
| Push notifikacije za nove upite | Ne | Mail je dovoljan; push notifikacije zahtevaju PWA / service worker |
| Edit istorija / verzioniranje | v2 | `audit_log` ide u v2 |

---

## 11. Lokalizacija admin sučelja

Sav UI tekst je na srpskom (latinica). Resource fajlovi nisu potrebni za MVP — direktno u Razor template-ima. Ako se kasnije doda više jezika, prebacujemo na `IStringLocalizer`.
