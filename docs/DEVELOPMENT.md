# Razvojno okruženje

Kako lokalno pokrenuti projekat, raditi izmene, testirati i pripremiti za commit.

---

## 1. Preduslovi

| Alat | Verzija | Instalacija (Windows) |
|---|---|---|
| **.NET SDK** | 9.0 | https://dot.net ili `winget install Microsoft.DotNet.SDK.9` |
| **Node.js** | 22 LTS | https://nodejs.org ili `winget install OpenJS.NodeJS.LTS` |
| **pnpm** | 9.x | `npm install -g pnpm` |
| **Docker Desktop** | latest | https://docker.com/products/docker-desktop |
| **Git** | latest | `winget install Git.Git` |

Opcionalno:
- **JetBrains Rider** ili **Visual Studio 2022** (Community besplatna) za backend
- **VS Code** za frontend (i sve drugo)
- **DataGrip** ili **DBeaver** za pregled baze
- **Bruno** ili **Postman** za API testiranje

---

## 2. Prvi setup (jednom)

### a) Kloniranje
```bash
git clone <repo-url> DespotNekretnine
cd DespotNekretnine
```

### b) `.env` fajlovi

**Root `.env`** (za Docker Compose):
```env
POSTGRES_USER=despot
POSTGRES_PASSWORD=despot_dev_password
POSTGRES_DB=despot_dev
```

**`backend/DespotNekretnine.Api/appsettings.Development.json`** (ne commit-uje se):
```json
{
  "ConnectionStrings": {
    "Postgres": "Host=localhost;Port=5432;Database=despot_dev;Username=despot;Password=despot_dev_password"
  },
  "Cors": {
    "AllowedOrigins": ["http://localhost:4321"]
  },
  "Turnstile": {
    "SecretKey": "1x0000000000000000000000000000000AA"
  },
  "Email": {
    "Provider": "Console"
  },
  "Storage": {
    "UploadsPath": "wwwroot/uploads",
    "PublicUrl": "https://localhost:7001/uploads"
  }
}
```

**`frontend/.env.local`** (ne commit-uje se):
```env
PUBLIC_API_URL=https://localhost:7001
PUBLIC_TURNSTILE_SITE_KEY=1x00000000000000000000AA
PUBLIC_MAPTILER_KEY=<your-key-here>
```

> Turnstile dev key-evi `1x...AA` su Cloudflare test ključevi koji uvek prolaze validaciju.

### c) Docker — Postgres
```bash
docker compose up -d postgres
# proveri:
docker compose ps
```

### d) Backend — restore + migracije
```bash
cd backend
dotnet restore
cd DespotNekretnine.Api
dotnet ef database update
# seed demo podataka:
dotnet run -- --seed
```

### e) Frontend — install + tipovi iz API-ja
```bash
cd frontend
pnpm install
# nakon prvog pokretanja backenda:
pnpm run api:types
```

### f) Trust dev sertifikata (.NET)
```bash
dotnet dev-certs https --trust
```

Bez ovoga, browser će vrištati na `https://localhost:7001`.

---

## 3. Svakodnevni rad

### Pokretanje (3 terminala)

```bash
# Terminal 1 — Postgres (ako nije već gore)
docker compose up postgres

# Terminal 2 — Backend
cd backend/DespotNekretnine.Api
dotnet watch run
# → https://localhost:7001
# → https://localhost:7001/scalar (OpenAPI UI)
# → https://localhost:7001/admin (admin panel)

# Terminal 3 — Frontend
cd frontend
pnpm dev
# → http://localhost:4321
```

`dotnet watch` automatski rebuild-uje pri izmeni; isto i `pnpm dev` (Vite HMR).

### Default admin nalog (dev)
- Email: `admin@despotnekretnine.rs`
- Lozinka: `Admin123!`

Seed kreira ovaj nalog. U produkciji se mora promeniti pre prvog pristupa.

---

## 4. Tipičan workflow

### Dodavanje nove kolone u entitet
```bash
# 1. Promeni entitet u Domain/ ili DbContext.OnModelCreating
# 2. Kreiraj migraciju
cd backend/DespotNekretnine.Api
dotnet ef migrations add AddXyzColumn
# 3. Primeni
dotnet ef database update
# 4. Restart backend-a (dotnet watch će sam)
```

### Dodavanje novog API endpointa
```
1. Definiši DTO u Features/{Slice}/Dtos/
2. Dodaj endpoint u Endpoints/{Slice}Endpoints.cs
3. Validacija: FluentValidation validator u istom slice-u
4. Build → OpenAPI dokument se auto-generiše
5. Regeneriši TS tipove na frontu:
   cd frontend && pnpm run api:types
6. Koristi tipovan klijent: api.GET("/api/...")
```

### Dodavanje admin Razor Page-a
```
1. Kreiraj Areas/Admin/Pages/{Name}.cshtml + .cshtml.cs
2. Page model nasleđuje AdminPageModel (helper sa Authorize itd.)
3. Dodaj link u sidebar (Areas/Admin/Pages/Shared/_Sidebar.cshtml)
```

### Dodavanje frontend stranice
```
1. Kreiraj src/pages/{path}.astro
2. Default render mod je definisan u astro.config.mjs (hybrid)
3. Za SSR stranicu: `export const prerender = false;`
4. Za SSG: `export const prerender = true;` (ili samo bez `prerender` ako je default static)
```

---

## 5. Testiranje

### Backend
```bash
cd backend
dotnet test
```

Sadrži:
- **Unit testovi** (Domain logic, SlugGenerator, ImageProcessor)
- **Integration testovi** (xUnit + `WebApplicationFactory` + Testcontainers.PostgreSql — startuje pravu Postgres bazu u Docker-u za testove)

Pojedinačan test:
```bash
dotnet test --filter "FullyQualifiedName~PropertyEndpointsTests"
```

### Frontend
```bash
cd frontend
pnpm test
```

Vitest unit testovi za pomoćne funkcije i React komponente.

E2E (Playwright) — posle MVP-a.

---

## 6. Lint i formatting

### Backend
```bash
cd backend
dotnet format
```

Konfigurisano u `.editorconfig` (4 spaces, file-scoped namespaces, var preferred za locale gde je tip očigledan).

### Frontend
```bash
cd frontend
pnpm lint           # ESLint
pnpm format         # Prettier
pnpm typecheck      # tsc --noEmit
```

Pre-commit hook (Husky + lint-staged) pokreće lint + format na staged fajlovima.

---

## 7. Reset / čišćenje

### Resetuj bazu (briše sve podatke)
```bash
cd backend/DespotNekretnine.Api
dotnet ef database drop -f
dotnet ef database update
dotnet run -- --seed
```

### Resetuj Docker volumes
```bash
docker compose down -v
docker compose up -d postgres
```

### Očisti uploadovane slike (dev)
```bash
rm -rf backend/DespotNekretnine.Api/wwwroot/uploads/*
```

### Očisti Node modules / .NET artefakte
```bash
cd frontend && rm -rf node_modules .astro dist
cd backend && find . -name bin -o -name obj | xargs rm -rf
```

---

## 8. Lokalni Caddy (opciono)

Ako želiš da test-uješ produkcijski-style ruting lokalno (sa subdomenima `api.*` i `admin.*`):

1. Dodaj u `C:\Windows\System32\drivers\etc\hosts`:
   ```
   127.0.0.1   despotnekretnine.local
   127.0.0.1   api.despotnekretnine.local
   127.0.0.1   admin.despotnekretnine.local
   ```

2. Pokreni Caddy sa `Caddyfile.dev`:
   ```caddyfile
   despotnekretnine.local {
       reverse_proxy localhost:4321
   }
   api.despotnekretnine.local {
       reverse_proxy localhost:7001
   }
   admin.despotnekretnine.local {
       reverse_proxy localhost:7001
   }
   ```

3. Pristupi preko `https://despotnekretnine.local`.

Caddy lokalno koristi internal CA — prihvatiti sertifikate (jednom).

---

## 9. Troubleshooting

| Problem | Rešenje |
|---|---|
| `npgsql: connection refused` | Postgres kontejner nije gore. `docker compose up -d postgres`. |
| `cert is not trusted` u browseru | `dotnet dev-certs https --trust` (Windows admin terminal). |
| Frontend ne vidi backend (CORS) | Proveri `Cors.AllowedOrigins` u `appsettings.Development.json`. |
| `pnpm run api:types` baca 401/403 | OpenAPI je javan u dev-u; ako baca 401 — backend ima neki middleware koji uvek traži auth. Proveri `Program.cs`. |
| Migracija pukla na "column already exists" | Verovatno si menjao bazu ručno. `dotnet ef database drop -f` i počni iznova (u dev-u!). |
| Uploadovane slike se ne vide na frontu | Proveri da li `wwwroot/uploads` postoji i da li `app.UseStaticFiles()` ide PRE `MapGroup("/api")`. |
| Astro SSR ne vidi env varijable | Promeni `PUBLIC_*` ako je za client, ili koristi `import.meta.env.X` server-side. Restart `pnpm dev`. |
| Hangfire dashboard ne radi | Dostupan na `/hangfire`, samo logovan kao Admin. |
| ImageSharp pada na HEIC | Treba ImageSharp licenca + HEIC plugin; alternativa: konvertuj na JPEG pre upload-a (frontend). |

---

## 10. Korisni linkovi (dev)

- **Astro docs:** https://docs.astro.build
- **Tailwind v4 docs:** https://tailwindcss.com/docs
- **shadcn/ui:** https://ui.shadcn.com
- **EF Core docs:** https://learn.microsoft.com/ef/core
- **Npgsql:** https://www.npgsql.org/efcore/
- **ImageSharp:** https://docs.sixlabors.com/articles/imagesharp/
- **MapLibre GL:** https://maplibre.org/maplibre-gl-js/docs/
- **Hangfire:** https://docs.hangfire.io
- **Cloudflare Turnstile (dev keys):** https://developers.cloudflare.com/turnstile/troubleshooting/testing/
