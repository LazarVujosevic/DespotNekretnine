# Deployment i hosting

Production deploy strategija, Docker Compose orkestracija, CI/CD i backup.

---

## 1. Infrastruktura na visokom nivou

```
┌─────────────────────────────────────────────────────────────┐
│  Cloudflare (DNS + Turnstile)                               │
│   despotnekretnine.rs        A → VPS IP                     │
│   admin.despotnekretnine.rs  A → VPS IP                     │
│   api.despotnekretnine.rs    A → VPS IP                     │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS (Let's Encrypt)
                  ┌────────▼─────────┐
                  │  Hetzner Cloud   │  CX22 VPS (€4/mes)
                  │  Ubuntu 24.04    │  2 vCPU, 4GB RAM, 40GB SSD
                  │                  │
                  │  Docker Compose: │
                  │  ┌────────────┐  │
                  │  │   Caddy    │  │ ← reverse proxy, TLS
                  │  ├────────────┤  │
                  │  │  frontend  │  │ ← Astro Node SSR
                  │  ├────────────┤  │
                  │  │  backend   │  │ ← ASP.NET Core
                  │  ├────────────┤  │
                  │  │  postgres  │  │ ← baza
                  │  ├────────────┤  │
                  │  │   umami    │  │ ← analitika (opciono)
                  │  └────────────┘  │
                  │  Volumes:        │
                  │   - pgdata       │
                  │   - uploads      │
                  │   - caddy_data   │
                  └──────────────────┘
                           │
                  ┌────────▼─────────┐
                  │  Backblaze B2    │ ← dnevni backup-i
                  │  (off-site)      │
                  └──────────────────┘
```

---

## 2. VPS priprema (jednom)

### Provisioning
1. Naruči Hetzner Cloud CX22 (Ubuntu 24.04), Falkenstein ili Nuremberg region.
2. Dodaj SSH ključ pri kreiranju.
3. Rezerviši floating IP (opciono, korisno pri migraciji).

### Inicijalna konfiguracija (kao `root`, jednom)

```bash
# Update i osnovni alati
apt update && apt upgrade -y
apt install -y ufw fail2ban git curl

# Firewall
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable

# fail2ban — protect SSH
systemctl enable --now fail2ban

# Non-root user
adduser deploy
usermod -aG sudo deploy
mkdir /home/deploy/.ssh
cp /root/.ssh/authorized_keys /home/deploy/.ssh/
chown -R deploy:deploy /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys

# Disable root SSH login
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl restart sshd

# Docker
curl -fsSL https://get.docker.com | sh
usermod -aG docker deploy

# Postgres client (za pg_dump backup)
apt install -y postgresql-client-16

# Logout, login back kao deploy
```

### DNS

Na Cloudflare-u (zonu seleguj pre toga):

| Type | Name | Content | Proxy |
|---|---|---|---|
| A | `despotnekretnine.rs` | `<VPS IP>` | DNS only |
| A | `api.despotnekretnine.rs` | `<VPS IP>` | DNS only |
| A | `admin.despotnekretnine.rs` | `<VPS IP>` | DNS only |
| A | `umami.despotnekretnine.rs` | `<VPS IP>` | DNS only |

**Cloudflare proxy:** start sa "DNS only" da Caddy može da dobije Let's Encrypt sertifikat HTTP-01 challenge-om. Posle prvog uspešnog izdavanja, može se uključiti proxy ("Proxied") za DDoS/CDN — ali tada Caddy mora da koristi DNS challenge (Cloudflare API token).

---

## 3. Struktura na serveru

```
/home/deploy/despot/
├── docker-compose.prod.yml
├── Caddyfile
├── .env                          ← prod secrets (chmod 600)
└── data/                         ← Docker volumes (bind mount-ovi)
    ├── postgres/
    ├── uploads/
    ├── caddy_data/
    └── caddy_config/
```

---

## 4. `docker-compose.prod.yml`

```yaml
name: despot-prod

services:
  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./data/caddy_data:/data
      - ./data/caddy_config:/config
      - ./data/uploads:/srv/uploads:ro       # Caddy direktno servira slike
    depends_on:
      - frontend
      - backend

  frontend:
    image: ghcr.io/<org>/despot-frontend:${FRONTEND_TAG:-latest}
    restart: unless-stopped
    environment:
      NODE_ENV: production
      HOST: 0.0.0.0
      PORT: 4321
      PUBLIC_API_URL: https://api.despotnekretnine.rs
      PUBLIC_TURNSTILE_SITE_KEY: ${TURNSTILE_SITE_KEY}
      PUBLIC_MAPTILER_KEY: ${MAPTILER_KEY}
      API_INTERNAL_URL: http://backend:8080
    depends_on:
      - backend

  backend:
    image: ghcr.io/<org>/despot-backend:${BACKEND_TAG:-latest}
    restart: unless-stopped
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ASPNETCORE_URLS: http://+:8080
      ConnectionStrings__Postgres: Host=postgres;Port=5432;Database=despot;Username=despot;Password=${POSTGRES_PASSWORD}
      Cors__AllowedOrigins__0: https://despotnekretnine.rs
      Turnstile__SecretKey: ${TURNSTILE_SECRET_KEY}
      Email__Provider: Resend
      Email__Resend__ApiKey: ${RESEND_API_KEY}
      Email__FromAddress: noreply@despotnekretnine.rs
      Email__ToAddress: ${AGENCY_EMAIL}
      Storage__UploadsPath: /app/uploads
      Storage__PublicUrl: https://despotnekretnine.rs/uploads
      Sentry__Dsn: ${SENTRY_DSN_BACKEND}
    volumes:
      - ./data/uploads:/app/uploads
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: despot
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: despot
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U despot"]
      interval: 10s
      timeout: 5s
      retries: 5

  umami:
    image: ghcr.io/umami-software/umami:postgresql-latest
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql://despot:${POSTGRES_PASSWORD}@postgres:5432/umami
      DATABASE_TYPE: postgresql
      HASH_SALT: ${UMAMI_HASH_SALT}
    depends_on:
      postgres:
        condition: service_healthy
```

---

## 5. `Caddyfile`

```caddyfile
{
    email admin@despotnekretnine.rs
}

# Javni sajt
despotnekretnine.rs, www.despotnekretnine.rs {
    encode zstd gzip

    # Statičke slike direktno (bypass .NET)
    handle_path /uploads/* {
        root * /srv/uploads
        file_server
        header Cache-Control "public, max-age=31536000, immutable"
    }

    # Sve ostalo → Astro
    reverse_proxy frontend:4321
}

# API
api.despotnekretnine.rs {
    encode zstd gzip
    reverse_proxy backend:8080 {
        header_up X-Forwarded-Proto {scheme}
    }
}

# Admin
admin.despotnekretnine.rs {
    encode zstd gzip

    # Samo /admin/* — sve ostalo redirect na /admin
    @notAdmin not path /admin /admin/*
    redir @notAdmin /admin permanent

    reverse_proxy backend:8080 {
        header_up X-Forwarded-Proto {scheme}
    }

    # Opciono: IP allowlist
    # @denied not remote_ip <KLIJENTOVA_IP>
    # respond @denied 403
}

# Analitika
umami.despotnekretnine.rs {
    encode zstd gzip
    reverse_proxy umami:3000
}
```

---

## 6. `.env` (production)

Na serveru, `/home/deploy/despot/.env`, `chmod 600`:

```env
POSTGRES_PASSWORD=<strong-random>
TURNSTILE_SITE_KEY=<from-cloudflare>
TURNSTILE_SECRET_KEY=<from-cloudflare>
MAPTILER_KEY=<from-maptiler>
RESEND_API_KEY=<from-resend>
AGENCY_EMAIL=info@despotnekretnine.rs
SENTRY_DSN_BACKEND=<from-sentry>
SENTRY_DSN_FRONTEND=<from-sentry>
UMAMI_HASH_SALT=<strong-random>

FRONTEND_TAG=latest
BACKEND_TAG=latest
```

Nikad ne commit-uj ovo. `.env` ide u `.gitignore`.

---

## 7. Dockerfile-ovi

### `frontend/Dockerfile`
```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
RUN corepack enable pnpm
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

FROM node:22-alpine AS build
WORKDIR /app
RUN corepack enable pnpm
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN pnpm build

FROM node:22-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/package.json .
EXPOSE 4321
CMD ["node", "./dist/server/entry.mjs"]
```

### `backend/DespotNekretnine.Api/Dockerfile`
```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY *.sln .
COPY DespotNekretnine.Api/*.csproj DespotNekretnine.Api/
COPY DespotNekretnine.Tests/*.csproj DespotNekretnine.Tests/
RUN dotnet restore
COPY . .
RUN dotnet publish DespotNekretnine.Api/DespotNekretnine.Api.csproj -c Release -o /app /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends \
    libfontconfig1 \
 && rm -rf /var/lib/apt/lists/*
COPY --from=build /app .
EXPOSE 8080
ENTRYPOINT ["dotnet", "DespotNekretnine.Api.dll"]
```

---

## 8. CI/CD (GitHub Actions)

### `.github/workflows/backend.yml`
```yaml
name: Backend

on:
  push:
    branches: [main]
    paths: ['backend/**']
  pull_request:
    paths: ['backend/**']

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: ci
          POSTGRES_DB: despot_ci
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports: ['5432:5432']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '9.0.x' }
      - run: dotnet restore
        working-directory: backend
      - run: dotnet test --no-restore
        working-directory: backend
        env:
          ConnectionStrings__Postgres: Host=localhost;Port=5432;Database=despot_ci;Username=postgres;Password=ci

  build-deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: backend
          file: backend/DespotNekretnine.Api/Dockerfile
          push: true
          tags: |
            ghcr.io/${{ github.repository_owner }}/despot-backend:latest
            ghcr.io/${{ github.repository_owner }}/despot-backend:${{ github.sha }}
      - uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.VPS_HOST }}
          username: deploy
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /home/deploy/despot
            docker compose -f docker-compose.prod.yml pull backend
            docker compose -f docker-compose.prod.yml up -d backend
            # Migracije se izvršavaju u Program.cs pri startu (db.Database.MigrateAsync())
```

### `.github/workflows/frontend.yml`
Analogno za frontend (build Docker image, push na GHCR, SSH pull + restart).

### Secrets potrebni u GitHub-u
- `VPS_HOST` — IP servera
- `VPS_SSH_KEY` — privatni ključ deploy korisnika

---

## 9. Prvi deploy

```bash
# Na lokalnoj mašini
ssh deploy@<vps-ip>

# Na serveru:
mkdir -p ~/despot/data/{postgres,uploads,caddy_data,caddy_config}
cd ~/despot

# Kopiraj docker-compose.prod.yml, Caddyfile, .env (preko scp ili git clone)
# .env mora biti chmod 600!

# Login na GHCR (jednom)
echo "$GITHUB_PAT" | docker login ghcr.io -u <user> --password-stdin

# Start
docker compose -f docker-compose.prod.yml up -d

# Proveri
docker compose -f docker-compose.prod.yml ps
docker compose -f docker-compose.prod.yml logs -f
```

---

## 10. Backup strategija

### Postgres backup

`/home/deploy/scripts/backup-db.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail

TS=$(date -u +%Y%m%d_%H%M%S)
BACKUP_DIR=/home/deploy/backups/postgres
mkdir -p "$BACKUP_DIR"

docker exec despot-prod-postgres-1 pg_dump -U despot -Fc despot \
  | gpg --symmetric --batch --passphrase-file /home/deploy/.backup-passphrase \
  > "$BACKUP_DIR/despot_${TS}.dump.gpg"

# Upload na B2
rclone copy "$BACKUP_DIR/despot_${TS}.dump.gpg" b2:despot-backups/postgres/

# Lokalno retention: 7 dana
find "$BACKUP_DIR" -name 'despot_*.dump.gpg' -mtime +7 -delete

# B2 retention je konfigurisan u bucket lifecycle policy
```

**Cron:** `0 3 * * * /home/deploy/scripts/backup-db.sh >> /home/deploy/backups/backup.log 2>&1`

### Slike backup

`/home/deploy/scripts/backup-uploads.sh`:
```bash
#!/usr/bin/env bash
rclone sync /home/deploy/despot/data/uploads b2:despot-backups/uploads
```

**Cron:** `0 4 * * * /home/deploy/scripts/backup-uploads.sh`

### Retention policy (B2 bucket lifecycle)
- Dnevni backup-i: 7 dana
- Nedeljni (zadnji nedelje): 4 nedelje
- Mesečni (prvi u mesecu): 6 meseci

### Test restore (mesečno, manuelno)
```bash
# Skini backup
rclone copy b2:despot-backups/postgres/despot_<ts>.dump.gpg ./

# Dekriptuj
gpg --decrypt despot_<ts>.dump.gpg > despot_<ts>.dump

# Restore u staging
docker exec -i despot-staging-postgres pg_restore -U despot -d despot_staging < despot_<ts>.dump
```

---

## 11. Monitoring

### UptimeRobot (free)
- `https://despotnekretnine.rs` — HTTP keyword check za "Despot"
- `https://api.despotnekretnine.rs/health` — HTTP 200
- `https://admin.despotnekretnine.rs/admin/login` — HTTP 200
- Alert: email + Telegram bot

### Sentry
- Backend SDK: `Sentry.AspNetCore` u `Program.cs`
- Frontend SDK: `@sentry/astro`
- Source maps upload u CI-ju
- Alert: email pri novom issue-u

### Resource monitoring (server)
- Hetzner Cloud Console: CPU/RAM/Disk grafovi (uračunato)
- `docker stats` za per-container utilization
- Opciono: Netdata u istom Compose-u

---

## 12. Deploy checklist (svaki put)

Pre deploy-a:
- [ ] Testovi prolaze lokalno
- [ ] Migracije testirane na lokalnoj kopiji prod baze
- [ ] `dotnet ef migrations script` pregled pred merge u main
- [ ] Frontend `pnpm build` uspešno lokalno
- [ ] OpenAPI tipovi regenerisani

Posle merge-a u main:
- [ ] GitHub Actions zelena
- [ ] `docker compose ps` pokazuje sve `running`
- [ ] `curl https://api.despotnekretnine.rs/health` vraća 200
- [ ] Sentry nema novih issue-a
- [ ] UptimeRobot zelen

---

## 13. Rollback

Ako deploy pukne:

```bash
# Vrati prethodnu verziju (preko SHA tag-a)
ssh deploy@<vps-ip>
cd ~/despot
# Izmeni .env: BACKEND_TAG=<prethodni-sha>
docker compose -f docker-compose.prod.yml pull backend
docker compose -f docker-compose.prod.yml up -d backend
```

Ako je migracija pokvarila bazu:
```bash
# Restore iz poslednjeg backup-a
./scripts/restore-db.sh <backup-file>
# Pa rollback aplikacije kao gore
```

---

## 14. Production sigurnosna lista

- [x] SSH samo sa ključem, root disabled
- [x] UFW firewall na 22/80/443
- [x] fail2ban aktivan
- [x] Postgres NE expose-ovan na host (samo interna Docker mreža)
- [x] `.env` chmod 600, vlasnik `deploy`
- [x] HTTPS obavezan, sve cookies `Secure`
- [x] Admin lozinka promenjena sa default-a pri prvom login-u
- [x] 2FA na admin nalogu (preporučeno)
- [x] Cloudflare WAF (free tier) pred Caddy-jem (opciono)
- [x] Dnevni backup-i + test restore mesečno
- [x] Sentry alerts uključeni
- [x] OS update-ovi: `unattended-upgrades` paket konfigurisan

---

## 15. Migracija (kada prerastemo CX22)

Sledeći korak: razdvajanje baze.

1. Iznajmi Hetzner CX31 ili managed Postgres (Supabase/Neon).
2. `pg_dump` + restore na novu bazu.
3. Update `ConnectionStrings__Postgres` u `.env`.
4. Restart `backend`.
5. Skini `postgres` servis iz Compose-a.

Aplikacija ne mora da se menja.
