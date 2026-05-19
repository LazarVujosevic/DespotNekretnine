# Tech Stack

Sve tehnologije korišćene u projektu sa verzijama i obrazloženjem izbora.

---

## 1. Frontend (Astro aplikacija)

### Jezgro

| Tehnologija | Verzija | Uloga | Zašto baš ovo |
|---|---|---|---|
| **Astro** | 5.x | Meta-framework, SSG + SSR + Islands | Najbolji odnos performansi (mali JS bundle) i developer ergonomije; native podrška za hibridni render |
| **Node.js** | 22 LTS | Runtime za SSR mod | Astro `@astrojs/node` adapter zahteva Node 18+; 22 je trenutni LTS |
| **TypeScript** | 5.6+ strict | Tip-safety | `strict: true`; OpenAPI generiše tipove za sve API odgovore |
| **pnpm** | 9.x | Package manager | Brži i diskovno efikasniji od npm-a; deterministički lockfile |
| **Vite** | dolazi sa Astro 5 | Dev server + build | Native, ne biramo eksplicitno |

### Stilizovanje i UI

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **Tailwind CSS** | 4.x | Utility-first CSS | v4 ima novi engine, CSS-first konfiguracija, drastično brži build |
| **shadcn/ui** | latest | Kopirajuće komponente | Ne dependency, izvorni kod u repo-u; pun dizajn-sistem baseline; radi sa React 19 |
| **Radix UI** | latest | Headless primitivi | dolazi indirektno preko shadcn/ui; accessibility |
| **Lucide React** | latest | Ikone | Konzistentan stil, tree-shakeable, koristi se u shadcn |
| **Iconify** | latest | Dodatni ikon paketi | Kad treba ikona koja ne postoji u Lucide |
| **Fontsource** | latest | Self-hosted fontovi | Bez Google Fonts third-party request-a; bolji privacy + brži LCP |

Primarni font: **Inter** (variable). Display font po izboru dizajnera (npr. **Plus Jakarta Sans** ili **Geist**).

### Interaktivnost (Islands)

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **React** | 19.x | Komponente za interaktivne islands | Najveći ekosistem (shadcn, Motion, RHF); React 19 server components nisu potrebni — koristimo samo client kompozicija |
| **Motion** | 11.x | Animacije | Ex-Framer Motion; najbolja React animaciona biblioteka |
| **Lenis** | latest | Smooth scroll | Industrijski standard za "premium feel" sajtove |
| **Embla Carousel** | latest | Slajderi/karuseli | Lagan, accessible, dobre touch geste — bolji od Swiper-a za naš slučaj |
| **PhotoSwipe** | 5.x | Lightbox za galeriju | Industrijski standard za galerije; touch + zoom |
| **MapLibre GL JS** | latest | Mape | Open-source fork Mapbox-a; vector tiles, custom dizajn — izgleda mnogo bolje od Leaflet-a |
| **MapTiler / Protomaps** | — | Tile provider | Free tier ~100k učitavanja mes.; alternativa: Protomaps self-host |

### Forme i validacija

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **React Hook Form** | latest | Forme | Standard za React forme; perfomance |
| **Zod** | latest | Schema validacija | Type-inference, deli se sa backend tipovima |
| **@hookform/resolvers** | latest | Zod ↔ RHF bridge | Standardno |
| **Cloudflare Turnstile** | — | Anti-spam | Free, ne otkucava korisnika kao reCAPTCHA |

### API klijent i tipovi

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **ofetch** | latest | HTTP klijent | Bolji error handling, retry, native fetch interface |
| **openapi-typescript** | latest | Generator TS tipova | Iz .NET OpenAPI JSON-a → `src/lib/api/types.ts` |
| **openapi-fetch** | latest | Tipovan API klijent | Garantuje da pozivi prate šemu |

### State (minimum)

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **nanostores** | latest | Cross-island state | Astro-native; koristi se samo gde mora (npr. filter state između filter panela i listing widget-a) |

### SEO i metadata

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **@astrojs/sitemap** | latest | sitemap.xml | Native, dinamičan iz API-ja |
| **astro-seo** | latest | Open Graph / Twitter Card meta | Tipovan helper |
| Custom JSON-LD | — | schema.org RealEstateListing | Ručno u layout-u |

### Analitika i monitoring (frontend)

| Tehnologija | Uloga | Zašto |
|---|---|---|
| **Umami** ili **Plausible** | Privacy-friendly analytics | Bez cookie bannera; self-host Umami u istom Compose-u |
| **Sentry** (Astro SDK) | Error tracking | Free tier 5k events/mes. |

---

## 2. Backend (.NET aplikacija)

### Jezgro

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **.NET** | 9.0 | Runtime | Najnovija verzija sa performance gains; STS (Standard Term Support) |
| **ASP.NET Core** | 9.0 | Web framework | Native za .NET 9 |
| **Minimal APIs** | native | JSON endpointi (`/api/*`) | Manje boilerplate-a od kontrolera za read-only API |
| **Razor Pages** | native | Admin UI (`/admin/*`) | Page-centric, savršen za CRUD admin |
| **Kestrel** | native | Web server | Native, iza Caddy-ja |

### Persistence

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **EF Core** | 9.x | ORM | Standard za .NET, LINQ, migracije |
| **Npgsql.EntityFrameworkCore.PostgreSQL** | 9.x | Postgres provider | Najbolji EF Core provider za PG |
| **EF Core Tools** | 9.x (CLI) | `dotnet ef migrations` | Migracioni alat |
| **Postgres** | 16 | Baza | Tvoj zahtev; native full-text search, `jsonb`, GIN indeksi |

### API ergonomija

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **Microsoft.AspNetCore.OpenApi** | 9.x | OpenAPI generacija | Native u .NET 9 — ne treba Swashbuckle |
| **Scalar.AspNetCore** | latest | OpenAPI UI | Mnogo lepši od Swagger UI |
| **FluentValidation** | 11.x | Validacija inputa | Čisto razdvajanje od DTO-a |
| **Mapster** | 7.x | Entity ↔ DTO mapping | Brži i čitljiviji od AutoMapper-a |

### Auth

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **ASP.NET Core Identity** | 9.x | Admin user management + auth | Out-of-the-box: BCrypt hash, lockout, password reset, 2FA |
| **Cookie auth** | native | Admin session | `Secure` + `HttpOnly` + `SameSite=Lax` |

### Admin UI dependencies (server-rendered)

| Tehnologija | Uloga | Zašto |
|---|---|---|
| **Tabler** ili **Bootstrap 5** | Admin theme/CSS | Gotov admin dizajn bez frontend rada |
| **Alpine.js** | Sprinkles JS | Lagan, deklarativan, bez build pipeline-a |
| **HTMX** | AJAX bez SPA-a | Listing filteri, modali — server-rendered partial HTML responses |
| **Dropzone.js** | Multi-image upload | Drag&drop, progress bar, preuređivanje |
| **TinyMCE** ili **EasyMDE** | WYSIWYG za opis | Klijent piše rich text |
| **Tabulator.js** | Tabele | Sort/filter/paginate liste — opciono, native + Alpine je često dovoljno |

### Obrada slika

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **SixLabors.ImageSharp** | 3.x | Image processing | Cross-platform; podržava WebP + AVIF |
| **SixLabors.ImageSharp.Web** | 3.x (opciono) | On-the-fly resize | Korisno ako ne želimo da unapred generišemo sve varijante |

### Pozadinski poslovi

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **Hangfire** | latest | Background jobs sa Postgres storage-om | Slanje mejlova, regeneracija sitemap-a, brisanje sirovih originala slika |
| **Hangfire.PostgreSql** | latest | Storage provider | Koristi istu bazu, bez Redis-a |

### Email

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **MailKit** | latest | SMTP klijent | Standard za .NET |
| **Resend** ili **Postmark** | — | SMTP relay | Pouzdana isporuka; Resend ima dev-friendly API i free tier |

### Logovi i monitoring (backend)

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **Serilog** | latest | Strukturisani logovi | JSON output, lakše parsing |
| **Serilog.Sinks.File** | latest | File sink | Rotacioni log fajlovi |
| **Serilog.Sinks.Seq** | latest | Seq sink (opciono) | Lokalna instanca Seq-a za pretragu logova |
| **Sentry.AspNetCore** | latest | Error tracking | Free tier; isti dashboard kao frontend |
| **AspNetCore.HealthChecks.NpgSql** | latest | `/health` endpoint | UptimeRobot ga pinguje |

### Sigurnost i misc

| Tehnologija | Verzija | Uloga | Zašto |
|---|---|---|---|
| **Microsoft.AspNetCore.RateLimiting** | native | Rate limiting | Built-in, ne treba dodatak |
| **Markdig** | latest | Markdown → HTML | Za opise nekretnina (server-side render sa safelist HTML) |

---

## 3. Baza

| Tehnologija | Verzija | Uloga |
|---|---|---|
| **Postgres** | 16 | Glavna baza |
| **pg_dump** | 16 | Backup |
| Postgres ekstenzije | `pg_trgm`, `unaccent` | Full-text + diacritics |

---

## 4. Infrastruktura i DevOps

| Tehnologija | Uloga | Zašto |
|---|---|---|
| **Hetzner Cloud** (CX22) | VPS | €4/mes; 2 vCPU, 4GB RAM, 40GB SSD — dovoljno za MVP |
| **Ubuntu** 24.04 LTS | OS | Standard za servere |
| **Docker** | Kontejnerizacija | Konzistentno između dev i prod |
| **Docker Compose** | Orkestracija (jedan host) | Jednostavno, bez Kubernetes overhead-a |
| **Caddy** 2.x | Reverse proxy + automatski HTTPS | Automatski Let's Encrypt, jednostavan config |
| **GitHub Actions** | CI/CD | Free za privatne repo-e do određenog limita |
| **GitHub Container Registry** (GHCR) | Docker images | Free za public/private repo-e |
| **Backblaze B2** ili **Cloudflare R2** | Object storage za backup-e i (kasnije) slike | Jeftino, S3-kompatibilno |

---

## 5. Spoljašnji servisi

| Servis | Uloga | Plan |
|---|---|---|
| **Cloudflare** | DNS + Turnstile + (kasnije) CDN | Free |
| **MapTiler** | Map tiles | Free do 100k load/mes. |
| **Resend** | Transactional email | Free do 3000 mail-a/mes. |
| **Sentry** | Error tracking | Free do 5k events/mes. |
| **UptimeRobot** | Uptime monitor | Free 50 monitora |
| **Umami Cloud** (alt.) | Analytics | Self-host besplatan; cloud plan opcioni |

---

## 6. Razvojni alati (lokalno)

| Alat | Uloga |
|---|---|
| **Rider** ili **Visual Studio 2022** | .NET IDE |
| **VS Code** | Astro/TS editor (i sve drugo) |
| **JetBrains DataGrip** ili **DBeaver** | Postgres GUI |
| **Postman** ili **Bruno** ili **Hoppscotch** | API testiranje |
| **Docker Desktop** | Lokalni Docker |
| **Git** | VCS |
| **pnpm** | JS package manager |

---

## 7. Testing

| Tehnologija | Uloga |
|---|---|
| **xUnit** | .NET unit/integration testovi |
| **Testcontainers.PostgreSql** | Integration testovi sa pravom bazom |
| **WebApplicationFactory** | ASP.NET Core integration testovi |
| **Vitest** | Frontend unit testovi |
| **Playwright** | E2E testovi (opciono, posle MVP-a) |

---

## 8. Šta NE koristimo (i zašto)

| Tehnologija | Zašto ne |
|---|---|
| Blazor | Server-rendered, ali realan SEO/perf wins traže Astro za javni deo |
| Next.js | Tražimo .NET backend; Astro bolje pristaje JAM modelu sa eksternim API |
| Swagger UI (Swashbuckle) | .NET 9 ima native OpenAPI; Scalar UI je lepši |
| AutoMapper | Mapster je brži i lakši za debug |
| Leaflet | MapLibre + vector tiles izgleda mnogo bolje |
| Redis | Hangfire može da koristi Postgres; cache je IMemoryCache; CDN je Caddy |
| Kubernetes | Jedan VPS, jedan klijent — overkill |
| reCAPTCHA | Cloudflare Turnstile bolji UX i privacy |
| Webpack/separate build | Vite kroz Astro pokriva sve |
| Google Fonts (CDN) | Self-host preko Fontsource — bolji LCP + privacy |
