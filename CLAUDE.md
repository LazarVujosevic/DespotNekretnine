# CLAUDE.md

Ovaj fajl daje kontekst budućim Claude Code sesijama koje rade na ovom repozitorijumu. Pročitati pre bilo kakve izmene koda.

---

## Šta je projekat

Sajt za **Despot Nekretnine** — agenciju za nekretnine.

Cilj:
1. Vizuelno vrhunski **prezentacioni sajt** (marketing + katalog nekretnina).
2. **Admin panel** preko kog klijent unosi i menja nekretnine.

Klijent i posetioci su srpsko-govorni. Sav korisnički sadržaj na sajtu je na srpskom (latinica). Identifikatori u kodu su na engleskom.

---

## Arhitektura u jednom pasusu

Monorepo sa dva tehnička projekta. **`/frontend`** je Astro 5 aplikacija (Node SSR + SSG hibrid) — javni sajt koji konzumira read-only JSON API. **`/backend`** je **jedna** ASP.NET Core 9 aplikacija koja istovremeno servira (a) javni JSON API na `/api/*` i (b) Razor Pages admin panel na `/admin/*`. Baza je Postgres 16. Sve se hostuje na jednom Hetzner Cloud VPS-u preko Docker Compose-a sa Caddy reverse proxy-jem koji rutira `despotnekretnine.rs` → frontend, `api.despotnekretnine.rs` i `admin.despotnekretnine.rs` → backend.

Detaljno: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## Tech stack (sažetak)

- **Frontend:** Astro 5 · TypeScript strict · Tailwind CSS v4 · React 19 (islands) · shadcn/ui · Motion · MapLibre GL · PhotoSwipe · Embla · React Hook Form + Zod · Cloudflare Turnstile · openapi-typescript
- **Backend:** ASP.NET Core 9 · Minimal API + Razor Pages · EF Core 9 + Npgsql · ASP.NET Identity (cookie auth) · FluentValidation · Mapster · ImageSharp · MailKit · Serilog · Hangfire
- **Baza:** Postgres 16
- **Infra:** Hetzner Cloud VPS · Docker Compose · Caddy · GitHub Actions · Sentry · UptimeRobot

Pune tabele sa verzijama i razlozima: [docs/TECH_STACK.md](docs/TECH_STACK.md)

---

## Struktura repo-a

```
DespotNekretnine/
├── frontend/                          Astro 5 (javni sajt)
│   ├── src/
│   │   ├── pages/                     rute (SSG/SSR po fajlu)
│   │   ├── layouts/
│   │   ├── components/                .astro komponente
│   │   ├── components/react/          React islands (galerija, filteri, forme)
│   │   ├── lib/api/                   ofetch klijent + generisani TS tipovi
│   │   ├── lib/seo/                   schema.org helperi
│   │   └── content/                   MDX za blog/marketing (Content Collections)
│   ├── public/
│   ├── astro.config.mjs
│   └── package.json
│
├── backend/
│   ├── DespotNekretnine.Api/          ASP.NET Core projekat (API + Admin)
│   │   ├── Program.cs
│   │   ├── Endpoints/                 Minimal API grupe (/api/*)
│   │   ├── Areas/Admin/Pages/         Razor Pages admin UI (/admin/*)
│   │   ├── Domain/                    entiteti
│   │   ├── Data/                      DbContext, migracije, seed
│   │   ├── Features/                  vertical slices po feature-u
│   │   ├── Services/                  ImageProcessor, EmailSender, TurnstileVerifier
│   │   └── wwwroot/                   admin static + /uploads (gitignored)
│   ├── DespotNekretnine.Tests/        xUnit + Testcontainers
│   └── DespotNekretnine.sln
│
├── docs/                              arhitekturalna dokumentacija
├── docker-compose.yml                 dev (samo Postgres)
├── docker-compose.prod.yml            production stack
├── Caddyfile
└── .github/workflows/
    ├── frontend.yml
    └── backend.yml
```

---

## Ključne arhitekturalne odluke

Sve odluke su rezultat eksplicitne diskusije sa klijentom/vlasnikom projekta. Ne menjati bez razgovora.

1. **Admin nije poseban projekat.** Razor Pages admin živi u istom .NET projektu kao API (`backend/DespotNekretnine.Api`). Subdomen `admin.despotnekretnine.rs` je samo Caddy alias koji rutira na isti backend kontejner. Razlog: jednostavnost auth-a, deljen DbContext, jedan deploy.

2. **Astro hibridni render:**
   - SSG (static, build-time): `/`, `/o-nama`, `/usluge`, `/kontakt`, `/blog/*`
   - SSR (request-time, zove API): `/nekretnine`, `/nekretnine/[slug]`
   - **Server Islands** za "Istaknute nekretnine" widget na početnoj
   - Marketing stranice nikad ne zovu API → rade i kad backend padne.

3. **Otpornost na pad API-ja:**
   - Marketing stranice: nezavisne, uvek rade.
   - Server Islands: graceful fallback "Nekretnine trenutno nedostupne".
   - SSR stranice: kratkoročan `stale-while-revalidate` cache u Caddy-ju.

4. **Slike obrađuje backend.** Klijent uploaduje original kroz admin → ImageSharp generiše varijante (thumb 400px, medium 1200px, large 2400px) u WebP + AVIF. Astro samo prikazuje URL-ove preko `<Image>` sa `remotePatterns` konfiguracijom. Original se briše posle 7 dana (Hangfire job).

5. **OpenAPI → TypeScript.** Backend automatski generiše OpenAPI dokument; Astro CI ga povlači i generiše `src/lib/api/types.ts`. Tipovi su uvek u sinhronizaciji sa API-jem.

6. **Auth model:**
   - Admin (`/admin/*`): cookie auth preko ASP.NET Core Identity, BCrypt hash, lockout posle 5 pokušaja.
   - Javni API (`/api/*`): bez auth, sa rate limit-om po IP-u i CORS-om koji dozvoljava samo Astro frontend origin.
   - Sve mutacije idu kroz admin Razor Pages, **ne** kroz API.

7. **Mapa:** MapLibre GL JS sa MapTiler/Protomaps vector tiles. Ne Leaflet.

8. **Animacije:** Motion (ex-Framer Motion) za React islands; Astro View Transitions za page-to-page; Lenis za smooth scroll. GSAP samo ako Motion ne pokriva slučaj.

9. **Slike u DOM-u:** uvek preko Astro `<Image>` ili `<Picture>` komponente sa eksplicitnim `width`/`height` (sprečava CLS). API uvek vraća dimenzije.

10. **Form spam:** sve javne forme (kontakt, inquiry) štite Cloudflare Turnstile + honeypot polje + rate limit.

---

## Konvencije

### Kod
- **Identifikatori:** engleski (`Property`, `propertyId`, `getProperty`).
- **User-facing stringovi:** srpski latinica (`"Nekretnine za prodaju"`).
- **Komentari:** samo gde **zašto** nije očigledan. Ne objašnjavati **šta** kod radi.
- **Brisanje:** soft delete preko `IsActive` flag-a; hard delete samo u admin "potvrdi-pa-obriši" akciji.

### Baza
- Migracije ide EF Core; nikad ručno menjati šemu u produkciji.
- Sve cene su `numeric(12,2)`; valuta u zasebnoj koloni (`EUR` primarna).
- Sva polja koja korisnik vidi imaju indeks ako se po njima filtrira ili sortira.

### Slike
- Klijent uploaduje original (do 20MB, JPEG/PNG/HEIC).
- Backend generiše tri varijante u WebP + AVIF preko `ImageProcessor` servisa.
- Frontend zove samo varijante, nikad original.

### Git
- `main` je production grana. Feature grane → PR → review → squash merge.
- Migracije nikad ne menjati posle merge-a u `main`.

---

## Komande (cheat sheet)

```bash
# Lokalni dev — Postgres
docker compose up -d postgres

# Backend
cd backend/DespotNekretnine.Api
dotnet watch run                        # https://localhost:7001
dotnet ef migrations add <Name>
dotnet ef database update

# Frontend
cd frontend
pnpm install
pnpm dev                                # http://localhost:4321
pnpm build
pnpm preview

# Test
cd backend && dotnet test
cd frontend && pnpm test

# Generisanje TS tipova iz OpenAPI
cd frontend && pnpm run api:types
```

Detaljno: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)

---

## Mapa dokumentacije

| Fajl | Sadržaj |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Kompletna arhitektura, render strategija, otpornost, sigurnost |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | Sve tehnologije sa verzijama i obrazloženjem |
| [docs/DOMAIN_MODEL.md](docs/DOMAIN_MODEL.md) | Entiteti, šema baze, indeksi, enums |
| [docs/API.md](docs/API.md) | JSON API kontrakt, primeri, error format |
| [docs/ADMIN.md](docs/ADMIN.md) | Admin panel: auth, rute, UI stack, upload flow |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Lokalni dev setup, alati, troubleshooting |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Hosting plan, Docker Compose, CI/CD, backup |

---

## Otvorena pitanja (TBD pre starta implementacije)

1. **Domen** — pretpostavlja se `despotnekretnine.rs`. Potrebna potvrda klijenta i pristup DNS-u.
2. **Brendiranje** — logo, paleta boja, primarni font. Pre frontend dizajn rada.
3. **Više jezika** — MVP samo srpski. EN ostavljen kao mogućnost (lokalizovana polja u modelu, neaktivirana).
4. **Hosting provider** — preporuka Hetzner Cloud (CX22, ~€4/mes). Potrebna potvrda i pristup.
5. **Plaćeni servisi** — Resend (mail), MapTiler (mape), Sentry — svi imaju free tier dovoljan za MVP.
6. **Importi postojećih podataka** — proveriti da li klijent ima Excel/CSV postojećih nekretnina za import.
7. **Početne fotografije** — koristimo placeholder slike dok klijent ne dostavi realne.

---

## MVP scope (v1)

✅ U v1 ulazi:
- Javni listing nekretnina sa filterima (tip, transakcija, grad, cena, m², sobe)
- Detalj nekretnine sa galerijom, mapom, kontakt formom
- Marketing stranice: početna, o nama, usluge, kontakt
- Admin: CRUD nekretnina + upload slika + inbox upita
- SEO baseline (sitemap, robots, schema.org)
- Cookie auth za admin
- Backup baze (dnevni pg_dump)

❌ Izvan v1 (v2+):
- Blog/vesti
- Više jezika
- Korisnički nalozi (sačuvane nekretnine, alerts)
- Pretraga preko mape (geo-search)
- Postgres full-text search (može u v1.1)
- Integracije sa external listing portalima
