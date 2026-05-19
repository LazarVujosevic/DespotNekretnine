# Arhitektura

Kompletna arhitektura sistema sa svim render strategijama, komunikacionim tokovima i razlozima.

---

## 1. Visok nivo

```
┌──────────────────────────────────────────────────────────────────┐
│                          Korisnici                                │
│   ┌──────────────────┐                ┌─────────────────────┐    │
│   │  Posetilac sajta │                │  Klijent (agencija) │    │
│   └────────┬─────────┘                └──────────┬──────────┘    │
└────────────┼─────────────────────────────────────┼───────────────┘
             │                                     │
   despotnekretnine.rs                  admin.despotnekretnine.rs
   api.despotnekretnine.rs                         │
             │                                     │
             └──────────────────┬──────────────────┘
                                │ HTTPS
                       ┌────────▼─────────┐
                       │       Caddy      │  TLS, reverse proxy, rate limit
                       │  (Let's Encrypt) │  rutiranje po hostname-u
                       └─┬──────┬─────┬───┘
                         │      │     │
              ┌──────────┘      │     └──────────────┐
              │                 │                    │
   ┌──────────▼────────┐  ┌─────▼──────────────────────────┐
   │  Astro 5 (Node)   │  │  ASP.NET Core 9 (Kestrel)      │
   │  Container        │  │  Container                     │
   │  Port 4321        │  │  Port 5000                     │
   │                   │  │                                │
   │  SSG + SSR        │  │  /api/*    Minimal API (JSON)  │
   │  React islands    │  │  /admin/*  Razor Pages (HTML)  │
   │                   │  │  /uploads/* static files       │
   │  fetch ──────────►│  │                                │
   └───────────────────┘  └────────────┬───────────────────┘
                                       │
                            ┌──────────▼────────┐
                            │   Postgres 16     │
                            │   Container       │
                            │   Port 5432       │
                            └───────────────────┘
```

**Sve u jednom Docker Compose-u, sve na jednom VPS-u.**

---

## 2. Kako su deljene odgovornosti

### Frontend (Astro)
- Renderuje **javne stranice** za posetioce.
- **Server-side** zove backend API (server-to-server, bez CORS-a).
- **Client-side** zove samo `/api/inquiries` (kontakt forma) — to je jedini browser → API poziv.
- Ne čuva nikakvo trajno stanje, ne piše u bazu.
- Optimizuje slike, generiše responsive `srcset`, prikazuje galeriju.

### Backend (.NET) — jedna aplikacija, dva lica

**a) JSON API (`/api/*`, Minimal API):**
- Read-only za javnost (GET endpointi za nekretnine, gradove, feature liste).
- Jedan POST endpoint: `/api/inquiries` (kontakt forma, sa Turnstile verifikacijom).
- CORS dozvoljava samo Astro frontend origin.
- Rate limit po IP-u.

**b) Admin UI (`/admin/*`, Razor Pages):**
- Cookie auth (ASP.NET Identity).
- CRUD nad nekretninama, upload slika, pregled poruka.
- Server-rendered HTML, koristi Tabler/Bootstrap 5 + Alpine.js + HTMX za interaktivnost.
- Sve mutacije direktno preko EF Core-a, bez prolaska kroz REST API.

### Baza (Postgres)
- Jedna baza, jedan vlasnik (.NET aplikacija).
- Migracije isključivo preko EF Core (`dotnet ef migrations add`).
- Niko drugi ne piše u nju.

---

## 3. Render strategija (frontend)

Astro 5 podržava tri moda. Svaka ruta bira svoj:

| Ruta | Mod | Šta se desi pri zahtevu | Zavisi od API-ja? |
|---|---|---|---|
| `/` | SSG + Server Island za "Istaknute" | Statički HTML iz build-a; widget se renderuje SSR | Delimično — samo widget |
| `/o-nama` | SSG | Statički HTML | ❌ Ne |
| `/usluge` | SSG | Statički HTML | ❌ Ne |
| `/kontakt` | SSG | Statički HTML + React island za formu | ❌ Ne (samo kad korisnik šalje formu) |
| `/blog/*` | SSG | Statički HTML iz Content Collections (MDX) | ❌ Ne |
| `/nekretnine` | SSR | Node renderuje na svaki zahtev, zove API sa filterima iz URL-a | ✅ Da |
| `/nekretnine/[slug]` | SSR | Node renderuje detalj sa svežim podacima | ✅ Da |
| `/sitemap.xml` | SSR (jednom dnevno regenerisan) | Lista svih aktivnih nekretnina | ✅ Da |

**Posledica:** marketing stranice (početna sa fallback-om za widget, o-nama, usluge, kontakt) rade i kad je API/baza/backend kontejner mrtav. Samo `/nekretnine*` rute zavise od API-ja.

---

## 4. Otpornost (graceful degradation)

Tri sloja zaštite kad backend padne:

### Sloj 1: Statične stranice nisu zavisne
SSG stranice su gotovi HTML fajlovi servirani direktno od Node-a (ili CDN-a). Backend može da gori — one i dalje rade.

### Sloj 2: Server Islands fallback
Početna ima widget "Istaknute nekretnine" koji se renderuje server-side u trenutku zahteva. Ako API ne odgovori za 2 sekunde, Astro renderuje fallback:

```astro
---
const featured = await fetchFeatured().catch(() => null);
---
{featured ? <FeaturedGrid items={featured} /> : <FeaturedFallback />}
```

`FeaturedFallback` prikazuje neutralnu poruku ("Trenutno učitavamo ponude…") + skeleton placeholders + dugme "Pogledaj sve nekretnine" koje vodi na `/nekretnine` (koji možda takođe ne radi, ali to ne ruši početnu).

### Sloj 3: Caddy stale cache
Za `/nekretnine` i `/nekretnine/[slug]` Caddy ima `cache_max_age 60s` + `stale-while-revalidate 600s`. Tumačenje: ako API ne odgovori, Caddy servira poslednji uspešno keširan HTML do 10 minuta starosti uz banner "Podaci možda nisu najnoviji" (banner se renderuje u Astro layout-u ako je `X-Cache-Stale` header prisutan).

### Šta se ne pokriva
Ako pada **ceo VPS** (Caddy + frontend + backend), nema rešenja u okviru ove arhitekture. Mitigacija: UptimeRobot alerts → Hetzner ima >99.9% uptime, restart obično <1min.

---

## 5. Komunikacioni tokovi

### Tok 1: Posetilac otvara `/nekretnine?type=apartment&city=Beograd`

```
Browser ──► Caddy ──► Astro (Node SSR)
                       │
                       │  fetch("http://backend:5000/api/properties?type=apartment&city=Beograd")
                       ▼
                     ASP.NET Core ──► EF Core ──► Postgres
                       │
                       │  JSON response
                       ▼
                     Astro renderuje HTML sa rezultatima
                       │
                       │  HTML response
                       ▼
                     Caddy ──► Browser
```

Browser dobija gotov HTML. JavaScript se učitava samo za interaktivne delove (filteri = React island).

### Tok 2: Klijent unosi novu nekretninu

```
Browser ──► Caddy ──► ASP.NET Core (Razor Pages, /admin/properties/create)
                       │
                       │  Cookie auth check (Identity middleware)
                       │  Antiforgery token check
                       │  Model binding + FluentValidation
                       │
                       ├──► ImageProcessor obrađuje uploadovane slike
                       │    (thumb/medium/large u WebP+AVIF)
                       │
                       ├──► EF Core: SaveChangesAsync()
                       │
                       └──► Redirect na /admin/properties/edit/{id}
```

Astro nije uključen u ovaj tok. Klijent direktno priča sa backend-om u browseru.

### Tok 3: Posetilac šalje upit kroz kontakt formu

```
Browser ──► Cloudflare Turnstile (challenge)
   │
   │ token
   ▼
Browser ──► POST /api/inquiries { name, email, phone, message, propertyId?, turnstileToken }
              │
              ▼
            Caddy ──► ASP.NET Core (Minimal API)
              │
              │  Rate limit check (5 req/min/IP)
              │  TurnstileVerifier proverava token kod Cloudflare-a
              │  FluentValidation
              │
              ├──► EF Core: insert Inquiry
              │
              └──► Hangfire enqueue: SendEmailToAgency(inquiryId)
                     │
                     └──► MailKit ──► Resend SMTP ──► klijent dobija mail
```

---

## 6. Slike — kompletan tok

Slike su kritične za sajt nekretnina i najsloženiji deo.

### Upload (admin)

1. Klijent drag&drop-uje slike u admin formi (Dropzone.js).
2. Browser POST-uje multipart na `/admin/properties/{id}/images/upload`.
3. Server prima fajl (max 20MB, validacija MIME-a i ekstenzije).
4. **ImageProcessor servis:**
   - Učita original u SixLabors.ImageSharp.
   - Generiše varijante:
     - `thumb` — max 400px duža stranica, WebP q80 + AVIF q50
     - `medium` — max 1200px, WebP q80 + AVIF q50
     - `large` — max 2400px, WebP q85 + AVIF q60
   - Snimi sve u `/uploads/properties/{propertyId}/{imageId}_thumb.webp` itd.
5. Insert `property_images` red sa `file_name = "{imageId}"` (samo baza ime, putanja se gradi).
6. Original ostaje u `/uploads/originals/` 7 dana (Hangfire job ga briše).

### Prikaz (frontend)

API vraća za svaku sliku:

```json
{
  "id": "abc123",
  "alt": "Dnevna soba",
  "width": 2400,
  "height": 1600,
  "variants": {
    "thumb":  { "webp": "/uploads/.../abc123_thumb.webp",  "avif": "/uploads/.../abc123_thumb.avif",  "width": 400,  "height": 267 },
    "medium": { "webp": "/uploads/.../abc123_medium.webp", "avif": "/uploads/.../abc123_medium.avif", "width": 1200, "height": 800 },
    "large":  { "webp": "/uploads/.../abc123_large.webp",  "avif": "/uploads/.../abc123_large.avif",  "width": 2400, "height": 1600 }
  }
}
```

Astro renderuje `<picture>` sa `<source>` za AVIF i WebP, sa pravim `srcset` i `sizes`:

```html
<picture>
  <source type="image/avif" srcset="thumb.avif 400w, medium.avif 1200w, large.avif 2400w" sizes="(max-width: 768px) 100vw, 50vw">
  <source type="image/webp" srcset="thumb.webp 400w, medium.webp 1200w, large.webp 2400w" sizes="(max-width: 768px) 100vw, 50vw">
  <img src="medium.webp" alt="Dnevna soba" width="1200" height="800" loading="lazy">
</picture>
```

`width`/`height` su uvek prisutni → nema CLS-a.

### Storage

MVP: lokalni filesystem na VPS-u, `/var/lib/despot/uploads/`, mountovano kao volume u backend kontejner. Caddy servira `/uploads/*` direktno (bypass .NET-a).

Kada pređemo ~5GB ili ~500 nekretnina: migracija na S3-kompatibilan storage (Backblaze B2 ili Cloudflare R2). Tada `ImageProcessor` šalje varijante u bucket, backend čuva samo URL u bazi. Astro `remotePatterns` se proširuje na CDN host.

---

## 7. Sigurnost

### Admin panel
- Cookie auth, `Secure` + `HttpOnly` + `SameSite=Lax`.
- BCrypt password hash (ASP.NET Identity default).
- Lockout posle 5 neuspešnih pokušaja na 15 minuta.
- Antiforgery (CSRF) token na svakoj formi.
- 2FA opciono (TOTP) — preporučuje se za production.
- Idealno: Caddy IP allowlist na `admin.*` subdomen (klijent radi sa fiksne IP/VPN-a).

### Javni API
- Bez auth, ali sa rate limit-om: 60 req/min/IP za GET, 5 req/min/IP za POST inquiries.
- CORS striktno na `https://despotnekretnine.rs` (i `http://localhost:4321` u dev-u).
- Input validacija (FluentValidation) na svakom endpoint-u.
- Output paginacija ograničena na max 50 po stranici.

### Forme
- Cloudflare Turnstile verifikacija server-side.
- Honeypot polje (skriveni input koji bot popuni → odbacujemo).
- Sanitizacija HTML opisa nekretnine (markdown ulaz, server-side render kroz Markdig sa safelist-om).

### Infra
- Caddy automatski Let's Encrypt sertifikati.
- SSH key-only login na VPS, password disabled.
- UFW firewall: samo 22, 80, 443 open.
- Postgres dostupan samo unutar Docker network-a (nije expose-ovan).
- Secrets u `.env` fajlu van repa, dostavljen Docker Compose-u kroz `env_file`.

### Backup
- Dnevni `pg_dump` (Hangfire job ili cron) → enkriptovan tar → upload na Backblaze B2.
- Slike: rsync na drugi disk + B2.
- Retention: 7 dana dnevnih, 4 nedelje nedeljnih, 6 meseci mesečnih.

---

## 8. SEO

Real estate biznis živi od Google pretrage. SEO se ne dodaje na kraju.

### Tehnički baseline
- Server-rendered HTML (SSG/SSR) → Googlebot vidi sav sadržaj odmah.
- `sitemap.xml` regenerisan dnevno + svaki put kad admin sačuva nekretninu (Hangfire job).
- `robots.txt` dozvoljava sve osim `/admin/*` i `/api/*`.
- Canonical URL na svakoj stranici.
- Open Graph + Twitter Card meta tagovi (slika = cover nekretnine).

### Structured data
Svaka stranica detalja nekretnine ima `schema.org/RealEstateListing` JSON-LD:

```json
{
  "@context": "https://schema.org",
  "@type": "RealEstateListing",
  "name": "Trosoban stan, Vračar",
  "description": "...",
  "price": "180000",
  "priceCurrency": "EUR",
  "image": [...],
  "address": { "@type": "PostalAddress", ... },
  "geo": { "@type": "GeoCoordinates", ... },
  "floorSize": { "@type": "QuantitativeValue", "value": 75, "unitCode": "MTK" }
}
```

### URL struktura
- `/nekretnine/trosoban-stan-vracar-novogradnja-180000eur` — slug sa ključnim rečima.
- Slug je generisan iz title + city + transaction + price i uniqueness check (suffix `-2`, `-3` ako kolizija).

### Performanse (Core Web Vitals)
- LCP < 2.5s — postiže se preko Astro Image optimizacije i Caddy keširanja.
- CLS < 0.1 — postiže se preko eksplicitnih `width`/`height` na svim slikama.
- INP < 200ms — postiže se preko Islands arhitekture (minimum JS-a u browseru).

---

## 9. Monitoring i observability

| Šta pratimo | Kako |
|---|---|
| Uptime (svaki host) | UptimeRobot ping `/health` svakih 5 min, alert na email |
| Backend grešne | Sentry .NET SDK |
| Frontend grešne | Sentry Astro SDK |
| Strukturisani logovi | Serilog → JSON fajl + Seq (lokalno, opciono) |
| Performance | Sentry Performance + Astro Web Vitals |
| Analitika | Umami (self-host u istom Compose-u) ili Plausible |

---

## 10. Verzionisanje i kompatibilnost

- Backend i frontend su u istom monorepu, deploy-uju se zajedno (oba CI job-a moraju proći).
- API verzija nije prefiks (`/api/v1/...`) jer imamo jedan klijent (Astro) i sinhroni deploy. Ako sutra dodamo mobilnu aplikaciju, uvešćemo `/api/v1/`.
- OpenAPI generisanje sprečava drift tipova između frontenda i backenda.

---

## 11. Skalabilnost (kad pređemo MVP)

Realan growth path bez prepravljanja arhitekture:

| Skala | Šta se menja |
|---|---|
| Trenutno (start) | Jedan VPS CX22 (€4), sve u Docker Compose-u |
| 1000+ nekretnina | Postgres na poseban VPS (ili managed Supabase), pgbouncer |
| 10k+ poseta dnevno | Cloudflare CDN ispred Caddy-ja, brotli compression |
| Slike >5GB | Migracija na R2/B2, Cloudflare Image Resizing |
| Pretraga preko 10k zapisa | Meilisearch ili Postgres tsvector + GIN (verovatno dovoljno) |
| Mobilna aplikacija | API prefiks `/api/v1`, JWT auth za public mutacije |

Arhitektura se ne menja — komponente se po potrebi razdvajaju.
