# Domain Model

Entiteti, kolone, indeksi, enums. Sve šeme su autoritativne — EF Core migracije moraju da ih reflektuju.

---

## 1. Enums

```csharp
public enum PropertyType
{
    Apartment   = 1,    // Stan
    House       = 2,    // Kuća
    Land        = 3,    // Plac / zemljište
    Commercial  = 4,    // Lokal / komercijalni prostor
    Office      = 5,    // Kancelarija
    Garage      = 6     // Garaža / parking mesto
}

public enum TransactionType
{
    Sale = 1,           // Prodaja
    Rent = 2            // Izdavanje
}

public enum HeatingType
{
    None         = 0,
    Central      = 1,   // Centralno (gradsko)
    GasOwn       = 2,   // Sopstveni gas
    ElectricTA   = 3,   // TA peći
    ElectricFloor = 4,  // Električno podno
    HeatPump     = 5,   // Toplotna pumpa
    SolidFuel    = 6    // Čvrsto gorivo
}
```

---

## 2. Tabele

### `properties`

Glavni entitet. Jedan red = jedna nekretnina.

| Kolona | Tip | Constraints | Komentar |
|---|---|---|---|
| `id` | `uuid` | PK | Generisan u aplikaciji (`Guid.CreateVersion7()` za sortable) |
| `slug` | `varchar(220)` | UNIQUE, NOT NULL | SEO URL slug, generisan iz title+city+price |
| `title` | `varchar(180)` | NOT NULL | Naslov oglasa |
| `description` | `text` | NULL | Markdown |
| `type` | `int` | NOT NULL | `PropertyType` enum |
| `transaction` | `int` | NOT NULL | `TransactionType` enum |
| `price` | `numeric(12,2)` | NOT NULL | |
| `currency` | `char(3)` | NOT NULL, DEFAULT `'EUR'` | ISO 4217 |
| `area_m2` | `numeric(10,2)` | NOT NULL | Površina u m² |
| `land_area_m2` | `numeric(10,2)` | NULL | Za kuće i placeve |
| `rooms` | `numeric(3,1)` | NULL | 2.5 = dvoiposoban |
| `bathrooms` | `int` | NULL | |
| `floor` | `int` | NULL | -1 = suteren, 0 = prizemlje |
| `total_floors` | `int` | NULL | |
| `year_built` | `int` | NULL | |
| `heating` | `int` | NULL | `HeatingType` enum |
| `city` | `varchar(80)` | NOT NULL | |
| `neighborhood` | `varchar(120)` | NULL | |
| `address` | `varchar(200)` | NULL | |
| `latitude` | `numeric(9,6)` | NULL | |
| `longitude` | `numeric(9,6)` | NULL | |
| `is_active` | `boolean` | NOT NULL, DEFAULT `true` | Soft delete |
| `is_featured` | `boolean` | NOT NULL, DEFAULT `false` | Prikazuje se na početnoj |
| `is_new_construction` | `boolean` | NOT NULL, DEFAULT `false` | Novogradnja |
| `availability_date` | `date` | NULL | Datum useljenja/preuzimanja |
| `view_count` | `int` | NOT NULL, DEFAULT `0` | Inkrementuje se kroz API |
| `search_vector` | `tsvector` | NULL | GIN indeks; auto-updated trigger-om |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT `now()` | |
| `updated_at` | `timestamptz` | NOT NULL, DEFAULT `now()` | EF Core update u SaveChangesAsync |
| `published_at` | `timestamptz` | NULL | Prvi put kad je `is_active` postao true |

**Indeksi:**
```sql
CREATE INDEX idx_properties_active_filter ON properties (is_active, transaction, type) WHERE is_active = true;
CREATE INDEX idx_properties_city ON properties (city) WHERE is_active = true;
CREATE INDEX idx_properties_featured ON properties (is_featured, created_at DESC) WHERE is_active = true AND is_featured = true;
CREATE INDEX idx_properties_created ON properties (created_at DESC);
CREATE UNIQUE INDEX idx_properties_slug ON properties (slug);
CREATE INDEX idx_properties_search_gin ON properties USING gin(search_vector);
CREATE INDEX idx_properties_price ON properties (price) WHERE is_active = true;
CREATE INDEX idx_properties_area ON properties (area_m2) WHERE is_active = true;
```

**Trigger za `search_vector`:**
```sql
CREATE FUNCTION properties_search_vector_trigger() RETURNS trigger AS $$
BEGIN
  NEW.search_vector :=
    setweight(to_tsvector('simple', unaccent(coalesce(NEW.title, ''))), 'A') ||
    setweight(to_tsvector('simple', unaccent(coalesce(NEW.city, ''))), 'A') ||
    setweight(to_tsvector('simple', unaccent(coalesce(NEW.neighborhood, ''))), 'B') ||
    setweight(to_tsvector('simple', unaccent(coalesce(NEW.description, ''))), 'C');
  RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER properties_search_vector_update
BEFORE INSERT OR UPDATE ON properties
FOR EACH ROW EXECUTE FUNCTION properties_search_vector_trigger();
```

Zahteva ekstenzije: `CREATE EXTENSION IF NOT EXISTS unaccent; CREATE EXTENSION IF NOT EXISTS pg_trgm;`

---

### `property_images`

| Kolona | Tip | Constraints | Komentar |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `property_id` | `uuid` | FK → properties.id, ON DELETE CASCADE | |
| `file_name` | `varchar(100)` | NOT NULL | Bazni naziv, npr. `abc123` (varijante su `abc123_thumb.webp` itd.) |
| `alt_text` | `varchar(200)` | NULL | |
| `sort_order` | `int` | NOT NULL, DEFAULT `0` | Manji broj = ranije u galeriji |
| `is_cover` | `boolean` | NOT NULL, DEFAULT `false` | Samo jedna po property-ju |
| `width` | `int` | NOT NULL | Originalna širina |
| `height` | `int` | NOT NULL | Originalna visina |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT `now()` | |

**Indeksi:**
```sql
CREATE INDEX idx_property_images_property ON property_images (property_id, sort_order);
CREATE UNIQUE INDEX idx_property_images_cover ON property_images (property_id) WHERE is_cover = true;
```

---

### `property_features`

Many-to-many. Svaka nekretnina ima skup feature flag-ova.

| Kolona | Tip | Constraints |
|---|---|---|
| `property_id` | `uuid` | FK, ON DELETE CASCADE |
| `feature_key` | `varchar(40)` | NOT NULL |

**PK:** `(property_id, feature_key)`

**Feature key-evi** (enum-like string, definisan u `Features` static klasi):
```
parking                 Parking mesto
garage                  Garaža
elevator                Lift
balcony                 Balkon
terrace                 Terasa
loggia                  Lođa
basement                Podrum
storage                 Ostava
furnished               Namešten
air_conditioning        Klima
internet                Internet
cable_tv                Kablovska
intercom                Interfon
security_door           Sigurnosna vrata
video_surveillance      Video nadzor
alarm                   Alarm
pet_friendly            Dozvoljeni ljubimci
garden                  Bašta
pool                    Bazen
quiet_street            Mirna ulica
near_school             Blizu škole
near_park               Blizu parka
near_public_transport   Blizu prevoza
sea_view                Pogled na more
mountain_view           Pogled na planinu
city_view               Pogled na grad
```

Lista je u `Features.cs` kao konstanta i u DB seedu sa lokalizovanim nazivima (`feature_translations` tabela ako bude trebalo, ali za MVP enum prevod živi u kodu).

---

### `inquiries`

Poruke iz kontakt forme. Mogu biti vezane za nekretninu ili opšte.

| Kolona | Tip | Constraints |
|---|---|---|
| `id` | `uuid` | PK |
| `property_id` | `uuid` | FK NULL, ON DELETE SET NULL |
| `name` | `varchar(120)` | NOT NULL |
| `email` | `varchar(200)` | NOT NULL |
| `phone` | `varchar(40)` | NULL |
| `message` | `text` | NOT NULL |
| `source_url` | `varchar(500)` | NULL | Sa koje stranice je poslata |
| `ip_address` | `inet` | NULL | Za anti-spam analizu |
| `user_agent` | `varchar(500)` | NULL | |
| `is_read` | `boolean` | NOT NULL, DEFAULT `false` | |
| `is_archived` | `boolean` | NOT NULL, DEFAULT `false` | |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT `now()` |

**Indeksi:**
```sql
CREATE INDEX idx_inquiries_unread ON inquiries (created_at DESC) WHERE is_read = false AND is_archived = false;
CREATE INDEX idx_inquiries_property ON inquiries (property_id, created_at DESC);
```

---

### ASP.NET Identity tabele

Generisane automatski preko EF Core migracije iz `IdentityDbContext`:

- `AspNetUsers` — admin korisnici (email, password hash, lockout, 2FA secret)
- `AspNetRoles` — role (predefinisano: `Admin`)
- `AspNetUserRoles`
- `AspNetUserClaims`, `AspNetUserLogins`, `AspNetUserTokens` (default Identity)
- `AspNetRoleClaims`

Custom `AdminUser : IdentityUser`:
```csharp
public class AdminUser : IdentityUser<Guid>
{
    public string FullName { get; set; } = "";
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? LastLoginAt { get; set; }
}
```

---

### `audit_log` (v2, ne u MVP-u)

Opciono, za buduće verzije:

| Kolona | Tip |
|---|---|
| `id` | `bigserial` PK |
| `user_id` | `uuid` FK NULL |
| `action` | `varchar(50)` — `property.create`, `property.update`, `property.delete`, `image.upload`, `inquiry.read` |
| `entity_type` | `varchar(50)` |
| `entity_id` | `uuid` NULL |
| `metadata` | `jsonb` NULL |
| `created_at` | `timestamptz` |

---

## 3. Veze (FK graf)

```
properties ──< property_images
     │
     ├──< property_features
     │
     └──< inquiries (property_id NULL allowed)

AspNetUsers (admin only) — stoji odvojeno
```

---

## 4. Računata polja i invarijante

**Slug:**
- Format: `{slugified-title}-{city-slug}-{transaction-prefix}-{price-short}`
- Primer: `trosoban-stan-vracar-prodaja-180k-eur`
- Ako postoji kolizija → suffix `-2`, `-3`, ...
- Generiše ga `SlugGenerator` servis pri kreiranju/update title-a.

**`is_cover` invarijanta:**
- Tačno jedna slika po property-ju može imati `is_cover = true`.
- Implementirano partial unique indeksom (gore).
- Ako se postavi nova cover slika, prethodna se update-uje na `false` u istoj transakciji.

**Soft delete:**
- `is_active = false` znači "ne prikazuj javno".
- API filtrira po `is_active = true`; admin vidi sve.
- Hard delete iz admin-a ima explicit "obriši zauvek" akciju sa potvrdom.

**`published_at`:**
- Postavlja se prvi put kad nekretnina postane `is_active = true`.
- Koristi se za sortiranje "najnovije" (a ne `created_at`, koji je vreme draft-a).

**`view_count`:**
- Inkrementuje se asinhrono (Hangfire fire-and-forget) kad se posetilac pojavi na detail stranici.
- Anti-double-count: throttle po IP-u 1x na sat (Redis ili IMemoryCache).

---

## 5. Seed podaci

U razvoju, `dotnet run --seed` ubacuje:

- 1 admin korisnik: `admin@despotnekretnine.rs` / `Admin123!` (mora se promeniti na prvom login-u u prod-u)
- 20 demo nekretnina sa placeholder slikama (LoremFlickr ili Picsum)
- 50+ demo inquiries (random)
- Lista standardnih `Features` konstanti

Seed je idempotent: proverava postojanje pre insert-a.

---

## 6. Migracioni workflow

```bash
# Kreiraj migraciju
cd backend/DespotNekretnine.Api
dotnet ef migrations add InitialCreate

# Pregled SQL-a pre primene
dotnet ef migrations script

# Primeni
dotnet ef database update

# Rollback (samo u dev-u)
dotnet ef database update <PreviousMigrationName>
```

**Pravila:**
- Migracije idu samo unapred u `main`-u.
- Ako migracija nije merge-ovana, može se obrisati i prepraviti.
- Posle merge-a u `main`, nova migracija → `dotnet ef migrations add Fix...`.
- Drop kolone se nikad ne radi direktno — prvo `[Obsolete]` u kodu, deploy, pa u sledećoj iteraciji drop.

---

## 7. Backup strategija (rezime)

- **Postgres:** dnevni `pg_dump --format=custom --compress=9` → enkripcija sa GPG → upload na Backblaze B2.
- **Retention:** 7 dnevnih, 4 nedeljnih, 6 mesečnih.
- **Test restore:** mesečno, manuelno, na staging environment.

Detalji: [DEPLOYMENT.md § Backup](DEPLOYMENT.md#backup).
