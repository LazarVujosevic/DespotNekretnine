# Despot Nekretnine

Prezentacioni sajt i sistem za upravljanje nekretninama za agenciju **Despot Nekretnine**.

🚧 U razvoju — inicijalni setup.

---

## Pregled

| Aplikacija | URL | Šta radi |
|---|---|---|
| Javni sajt | `despotnekretnine.rs` | Marketing stranice, katalog nekretnina, kontakt forma |
| Admin panel | `admin.despotnekretnine.rs` | Login + CRUD nekretnina, upload slika, inbox upita |
| Backend API | `api.despotnekretnine.rs` | Read-only JSON API koji konzumira frontend |

`api` i `admin` rutiraju na **isti** .NET proces — to nije greška u dokumentaciji.

---

## Tech stack

**Frontend:** Astro 5 · TypeScript · Tailwind CSS v4 · React 19 islands · shadcn/ui · Motion · MapLibre GL
**Backend:** ASP.NET Core 9 · EF Core 9 · ASP.NET Identity · Razor Pages (admin) · Minimal API
**Baza:** Postgres 16
**Infra:** Hetzner Cloud VPS · Docker Compose · Caddy · GitHub Actions

Kompletan stack sa razlozima: [docs/TECH_STACK.md](docs/TECH_STACK.md)

---

## Brzi start

Zahtevi: .NET 9 SDK · Node.js 22 · pnpm · Docker Desktop.

```bash
# 1. Postgres u Dockeru
docker compose up -d postgres

# 2. Backend (API + Admin)
cd backend/DespotNekretnine.Api
dotnet ef database update
dotnet watch run
# → API:   https://localhost:7001/api
# → Admin: https://localhost:7001/admin

# 3. Frontend
cd frontend
pnpm install
pnpm dev
# → http://localhost:4321
```

Detaljno: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)

---

## Struktura repo-a

```
DespotNekretnine/
├── frontend/              Astro 5 — javni sajt
├── backend/
│   ├── DespotNekretnine.Api/    ASP.NET Core — API + Admin
│   └── DespotNekretnine.Tests/
├── docs/                  Dokumentacija
├── docker-compose.yml     Lokalna infra
├── docker-compose.prod.yml
└── Caddyfile
```

---

## Dokumentacija

| Fajl | Sadržaj |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Kontekst za Claude Code sesije |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Arhitektura, render strategija, otpornost |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | Sve tehnologije sa razlozima |
| [docs/DOMAIN_MODEL.md](docs/DOMAIN_MODEL.md) | Entiteti i šema baze |
| [docs/API.md](docs/API.md) | JSON API kontrakt |
| [docs/ADMIN.md](docs/ADMIN.md) | Admin panel |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Lokalni dev setup |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Production deploy |

---

## Licenca

Privatni projekat. Sva prava zadržana.
