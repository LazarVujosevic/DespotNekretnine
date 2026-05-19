# JSON API kontrakt

Read-only API koji konzumira Astro frontend (server-side) + jedan POST endpoint za kontakt formu (client-side).

**Base URL (prod):** `https://api.despotnekretnine.rs`
**Base URL (dev):** `https://localhost:7001`

OpenAPI dokument: `GET /openapi/v1.json`
Scalar UI: `GET /scalar`

---

## 1. Konvencije

### Format
- Sve requeste i response-e: `application/json; charset=utf-8`
- ID-evi: UUID v7 stringovi (`"019..."`)
- Datumi: ISO 8601 UTC sa `Z` (`"2026-05-19T14:30:00Z"`)
- Cene: stringovi (`"180000.00"`) da bi se izbegla JS float greška — frontend parsira u Number ili Intl.NumberFormat

### Paginacija
Svi list endpointi koriste isti format:

**Query:**
- `page` (int, default 1, min 1)
- `pageSize` (int, default 12, max 50)
- `sort` (string, default `created_desc`) — vidi listu po endpoint-u

**Response:**
```json
{
  "items": [ /* ... */ ],
  "page": 1,
  "pageSize": 12,
  "totalItems": 247,
  "totalPages": 21
}
```

### Greške
RFC 7807 Problem Details format:

```json
{
  "type": "https://api.despotnekretnine.rs/errors/validation",
  "title": "Validation failed",
  "status": 400,
  "detail": "One or more validation errors occurred.",
  "errors": {
    "email": ["Email is required.", "Email format is invalid."],
    "name":  ["Name must be at least 2 characters."]
  },
  "traceId": "00-abc123-def456-00"
}
```

HTTP kodovi:
- `200` OK
- `400` Bad Request (validacija)
- `404` Not Found
- `429` Too Many Requests (rate limit)
- `500` Internal Server Error
- `503` Service Unavailable (baza nedostupna)

### Rate limiting
- GET endpointi: 60 req/min po IP
- POST `/api/inquiries`: 5 req/min po IP

Pri prekoračenju: `429` + `Retry-After: 30` header.

### CORS
Dozvoljen origin: `https://despotnekretnine.rs` (+ `http://localhost:4321` u dev-u).
Methods: `GET, POST, OPTIONS`.
Headers: `Content-Type, Accept`.
Credentials: ne.

---

## 2. Endpointi

### `GET /api/properties` — listing nekretnina sa filterima

**Query parametri:**

| Parametar | Tip | Default | Opis |
|---|---|---|---|
| `type` | enum | sve | `apartment`, `house`, `land`, `commercial`, `office`, `garage` |
| `transaction` | enum | sve | `sale`, `rent` |
| `city` | string | — | Tačan match (`Beograd`) |
| `q` | string | — | Full-text pretraga (title, city, neighborhood, description) |
| `minPrice` | decimal | — | |
| `maxPrice` | decimal | — | |
| `currency` | string | — | `EUR` ili `RSD` (filter primenjen na sačuvanu valutu) |
| `minArea` | decimal | — | m² |
| `maxArea` | decimal | — | m² |
| `rooms` | decimal | — | Tačan match (`2.5`) ili `roomsMin`/`roomsMax` za opseg |
| `roomsMin` | decimal | — | |
| `roomsMax` | decimal | — | |
| `features` | csv | — | Lista feature key-eva, AND match: `?features=parking,elevator,balcony` |
| `isNewConstruction` | bool | — | |
| `page` | int | 1 | |
| `pageSize` | int | 12 | max 50 |
| `sort` | enum | `created_desc` | `created_desc`, `price_asc`, `price_desc`, `area_asc`, `area_desc` |

**Response 200:**

```json
{
  "items": [
    {
      "id": "01923abc-...",
      "slug": "trosoban-stan-vracar-prodaja-180k-eur",
      "title": "Trosoban stan, Vračar",
      "type": "apartment",
      "transaction": "sale",
      "price": "180000.00",
      "currency": "EUR",
      "areaM2": "75.00",
      "rooms": "3.0",
      "bathrooms": 1,
      "city": "Beograd",
      "neighborhood": "Vračar",
      "coverImage": {
        "alt": "Dnevna soba",
        "width": 2400,
        "height": 1600,
        "variants": {
          "thumb":  { "webp": "/uploads/.../abc_thumb.webp",  "avif": "/uploads/.../abc_thumb.avif",  "width": 400,  "height": 267 },
          "medium": { "webp": "/uploads/.../abc_medium.webp", "avif": "/uploads/.../abc_medium.avif", "width": 1200, "height": 800 },
          "large":  { "webp": "/uploads/.../abc_large.webp",  "avif": "/uploads/.../abc_large.avif",  "width": 2400, "height": 1600 }
        }
      },
      "isFeatured": false,
      "isNewConstruction": false,
      "createdAt": "2026-04-12T10:15:00Z"
    }
  ],
  "page": 1,
  "pageSize": 12,
  "totalItems": 247,
  "totalPages": 21
}
```

**Caching:** `Cache-Control: public, max-age=30, stale-while-revalidate=600`

---

### `GET /api/properties/featured` — istaknute nekretnine za početnu

**Query:** `limit` (int, default 6, max 12)

**Response 200:** isti format `items` kao listing, bez paginacije.

```json
{ "items": [ /* ... */ ] }
```

**Caching:** `Cache-Control: public, max-age=60, stale-while-revalidate=600`

---

### `GET /api/properties/{slug}` — detalj nekretnine

**Path:** `slug` (string)

**Response 200:**

```json
{
  "id": "01923abc-...",
  "slug": "trosoban-stan-vracar-prodaja-180k-eur",
  "title": "Trosoban stan, Vračar",
  "description": "Renoviran stan na drugom spratu...",
  "descriptionHtml": "<p>Renoviran stan na drugom spratu...</p>",
  "type": "apartment",
  "transaction": "sale",
  "price": "180000.00",
  "currency": "EUR",
  "areaM2": "75.00",
  "landAreaM2": null,
  "rooms": "3.0",
  "bathrooms": 1,
  "floor": 2,
  "totalFloors": 5,
  "yearBuilt": 1985,
  "heating": "central",
  "city": "Beograd",
  "neighborhood": "Vračar",
  "address": "Njegoševa 12",
  "latitude": "44.798500",
  "longitude": "20.467800",
  "isFeatured": false,
  "isNewConstruction": false,
  "availabilityDate": "2026-07-01",
  "images": [
    {
      "id": "img1",
      "alt": "Dnevna soba",
      "isCover": true,
      "width": 2400,
      "height": 1600,
      "variants": { /* ... */ }
    }
  ],
  "features": ["parking", "elevator", "balcony", "central_heating"],
  "viewCount": 142,
  "createdAt": "2026-04-12T10:15:00Z",
  "publishedAt": "2026-04-12T10:30:00Z",
  "updatedAt": "2026-05-01T08:20:00Z"
}
```

**Response 404:** Problem Details ako slug ne postoji ili `is_active = false`.

**Caching:** `Cache-Control: public, max-age=60, stale-while-revalidate=3600`

**Side effect:** asinhrono inkrementuje `view_count` (Hangfire job, throttle po IP-u).

---

### `GET /api/properties/{slug}/similar` — slične nekretnine

Vraća do 6 nekretnina iste vrste/transakcije/grada, slične cene (±30%).

**Query:** `limit` (int, default 4, max 8)

**Response 200:** isti format kao `items` u listing-u.

**Caching:** `Cache-Control: public, max-age=300`

---

### `GET /api/cities` — lista gradova za filter

**Response 200:**

```json
{
  "items": [
    { "name": "Beograd",    "count": 142 },
    { "name": "Novi Sad",   "count": 47 },
    { "name": "Niš",        "count": 23 },
    { "name": "Kragujevac", "count": 12 }
  ]
}
```

Sortirano po `count` desc.

**Caching:** `Cache-Control: public, max-age=300`

---

### `GET /api/features` — lista feature-a za filter

**Response 200:**

```json
{
  "items": [
    { "key": "parking",          "label": "Parking mesto" },
    { "key": "garage",           "label": "Garaža" },
    { "key": "elevator",         "label": "Lift" },
    { "key": "balcony",          "label": "Balkon" }
  ]
}
```

**Caching:** `Cache-Control: public, max-age=3600`

---

### `POST /api/inquiries` — kontakt forma

**Headers:** `Content-Type: application/json`

**Request body:**

```json
{
  "name": "Marko Marković",
  "email": "marko@example.com",
  "phone": "+381 60 123 4567",
  "message": "Interesuje me obilazak ove nekretnine...",
  "propertyId": "01923abc-...",
  "sourceUrl": "https://despotnekretnine.rs/nekretnine/trosoban-stan-vracar-...",
  "turnstileToken": "0.abc..."
}
```

**Validacija:**
- `name`: 2–120 chars, required
- `email`: validan email format, required
- `phone`: 6–40 chars, optional
- `message`: 10–2000 chars, required
- `propertyId`: UUID, optional (ako fali, opšti upit)
- `sourceUrl`: max 500 chars, optional
- `turnstileToken`: required, server verifikuje kod Cloudflare-a

**Response 201:**

```json
{
  "id": "01923def-...",
  "createdAt": "2026-05-19T14:30:00Z"
}
```

**Response 400:** Problem Details (validacija ili Turnstile fail).

**Response 429:** rate limit prekoračen.

**Side effects:**
1. Insert u `inquiries`.
2. Hangfire job `SendInquiryEmail` → mail klijentu.
3. Honeypot polje `website` u request-u (skriveno HTML polje) — ako je popunjeno, vraćamo 201 ali ne snimamo (silent drop bota).

---

### `GET /api/sitemap-data` — podaci za Astro sitemap generator

Interno; Astro build/SSR ga zove da napravi `sitemap.xml`.

**Response 200:**

```json
{
  "properties": [
    { "slug": "trosoban-stan-vracar-...", "updatedAt": "2026-05-01T08:20:00Z" }
  ]
}
```

**Caching:** `Cache-Control: private, max-age=600`

---

### `GET /health` — health check

Nije pod `/api` prefiksom. Koristi ga UptimeRobot i Caddy.

**Response 200:**

```json
{ "status": "Healthy", "checks": [ { "name": "npgsql", "status": "Healthy" } ] }
```

**Response 503:** ako baza nije dostupna.

---

## 3. Generisanje TypeScript tipova

Backend automatski izlaže OpenAPI JSON na `/openapi/v1.json`.

Frontend skripta:

```jsonc
// frontend/package.json
{
  "scripts": {
    "api:types": "openapi-typescript https://localhost:7001/openapi/v1.json -o src/lib/api/types.ts"
  }
}
```

Pokreće se u CI-ju pre frontend build-a, ili ručno tokom razvoja kad se API menja.

U kodu se koristi `openapi-fetch` klijent koji prihvata generisane tipove:

```ts
import createClient from "openapi-fetch";
import type { paths } from "./types";

export const api = createClient<paths>({ baseUrl: import.meta.env.PUBLIC_API_URL });

// Tipovan poziv
const { data, error } = await api.GET("/api/properties", {
  params: { query: { type: "apartment", page: 1 } }
});
```

---

## 4. Šta NIJE u API-ju (i zašto)

| Endpoint | Zašto ne |
|---|---|
| `POST /api/properties` | Mutacije idu kroz admin Razor Pages, ne kroz API |
| `PUT /api/properties/{id}` | Isto |
| `DELETE /api/properties/{id}` | Isto |
| `POST /api/images/upload` | Isto — admin direktno snima preko Razor Pages controller-a |
| `POST /api/auth/login` | Admin koristi cookie auth na Razor Pages, ne JWT |
| Korisnički endpointi | Nema javnih korisničkih naloga u v1 |
