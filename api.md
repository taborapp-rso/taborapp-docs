# Dokumentacija API

Vsaka storitev objavlja specifikacijo OpenAPI 3.1 in Swagger UI. Vsaka končna točka ima povzetek, opis,
primere zahtev in odgovorov ter dokumentirane napake.

| Storitev | Swagger UI | OpenAPI (živa) | OpenAPI (izvožena) |
|----------|-----------|----------------|--------------------|
| member-service | `/api/members/docs` | `/api/members/openapi.json` | [openapi/member-service.openapi.json](openapi/member-service.openapi.json) |
| event-service | `/api/events/docs` | `/api/events/openapi.json` | [openapi/event-service.openapi.json](openapi/event-service.openapi.json) |
| product-service | `/api/products/docs` | `/api/products/openapi.json` | [openapi/product-service.openapi.json](openapi/product-service.openapi.json) |
| order-service | `/api/orders/docs` | `/api/orders/openapi.json` | [openapi/order-service.openapi.json](openapi/order-service.openapi.json) |

Osnovni naslov: `http://localhost` (docker compose), `http://localhost:8080` (kind),
`https://<oznaka>.<regija>.cloudapp.azure.com` (Azure). Primer: <http://localhost/api/events/docs>.

Izvožene datoteke osvežiš z ukazom v mapi storitve:

```bash
DATABASE_URL=sqlite+aiosqlite:///./x.db OIDC_ISSUER_URL=http://localhost/auth/realms/taborapp uv run python -c "import json,sys; sys.path.insert(0,'src'); from app.main import app; print(json.dumps(app.openapi(), indent=2, ensure_ascii=False))" > ../taborapp-docs/openapi/member-service.openapi.json
```

## Skupna pravila

- **Avtentikacija:** `Authorization: Bearer <dostopni žeton Keycloak>`. V Swagger UI gumb *Authorize*.
- **Paginacija:** vsi seznami sprejmejo `limit` (1–200) in `offset`; odgovor je
  `{"items": [...], "total": n, "limit": l, "offset": o}`.
- **Napake:** enotna oblika

  ```json
  {"error": {"code": "event_full", "message": "Na dogodku ni več prostih mest."}}
  ```

  | Status | Pomen | Primeri kod |
  |--------|-------|-------------|
  | 400 | neveljavna zahteva | `invalid_csv` |
  | 401 | manjka ali neveljaven žeton | `unauthorized`, `token_expired` |
  | 403 | ni pravic | `forbidden`, `member_not_active` |
  | 404 | vir ne obstaja | `event_not_found`, `profile_not_found`, `order_not_found` |
  | 409 | spor s stanjem | `already_registered`, `event_full`, `event_cancelled`, `invalid_transition`, `profile_exists` |
  | 422 | neveljavni podatki ali poslovno pravilo | `validation_error`, `zts_product`, `insufficient_stock`, `product_inactive` |
  | 503 | odvisnost ni na voljo ali zastavica izklopljena | `ordering_unavailable`, `identity_provider_unavailable`, `registrations_disabled` |

- **Sledenje:** glava `X-Request-ID` se prevzame ali ustvari, vrne v odgovoru, zapiše v dnevnike in
  posreduje pri klicih drugih storitev.

Pridobitev žetona za preizkus z ukazno vrstico (testni uporabnik):

```bash
curl -s -X POST http://localhost/auth/realms/taborapp/protocol/openid-connect/token -d grant_type=password -d client_id=taborapp-frontend -d username=clan@taborapp.test -d password=taborapp123 -d scope=openid
```

## Pregled končnih točk

### member-service

| Metoda in pot | Vloga | Opis |
|---------------|-------|------|
| `POST /api/members/me` | prijavljen | ustvari profil (`PENDING`), primerjava s pričakovanimi člani; ponovno 409 |
| `GET /api/members/me`, `PATCH /api/members/me` | prijavljen | lasten profil |
| `GET /api/members` | admin | filtri `status`, `needs_review`, `q` |
| `POST /api/members/{id}/approve` | admin | `ACTIVE` + vloga `clan` v Keycloaku (503, če Keycloak ni dosegljiv) |
| `POST /api/members/{id}/reject` | admin | `REJECTED` |
| `PATCH /api/members/{id}/review` | admin | `needs_review`, `review_note` |
| `GET /api/members/export.csv` | admin | izvoz CSV |
| `GET/POST /api/expected-members`, `DELETE /api/expected-members/{id}` | admin | seznam pričakovanih članov |
| `POST /api/expected-members/import` | admin | uvoz CSV (multipart `file`) |
| `GET /internal/members/{sub}/status` | član sam / admin / `service` | `{sub, status, first_name, last_name}`; samo v gruči |

### event-service

| Metoda in pot | Vloga | Opis |
|---------------|-------|------|
| `GET /api/events` | javno | filtri `from`, `to`; neprijavljeni samo `is_public`; vsebuje `free_spots` |
| `GET /api/events/{id}` | javno | podrobnosti |
| `POST /api/events`, `PUT /api/events/{id}` | admin | ustvarjanje, urejanje |
| `POST /api/events/{id}/reschedule`, `POST /api/events/{id}/cancel` | admin | prestavitev, preklic |
| `POST /api/events/{id}/registrations` | clan | prijava (201; `degraded: true` v rezervnem scenariju) |
| `DELETE /api/events/{id}/registrations/me` | clan | odjava |
| `GET /api/registrations/me` | clan | moje prijave |
| `GET /api/events/{id}/registrations`, `.../registrations.csv` | admin | seznam prijavljenih, izvoz |

### product-service

| Metoda in pot | Vloga | Opis |
|---------------|-------|------|
| `GET /api/products` | javno | filtri `category`, `origin` (`include_inactive` za admina) |
| `GET /api/products/{id}`, `GET /api/categories` | javno | podrobnosti, kategorije |
| `POST /api/products`, `PUT /api/products/{id}` | admin | izdelek ZTS mora imeti `external_url` |
| `DELETE /api/products/{id}` | admin | mehko brisanje (`is_active=false`) |
| `POST /api/categories` | admin | nova kategorija |
| `POST /internal/products/batch` | veljaven JWT | `{ids}` → `id, name, price_eur, origin, stock, is_active`; samo v gruči |

### order-service

| Metoda in pot | Vloga | Opis |
|---------------|-------|------|
| `POST /api/orders` | clan | oddaja; cene iz Product Service; 422 za ZTS/neaktivno/zalogo; 503, če Product Service ni dosegljiv |
| `GET /api/orders/me` | clan | moja naročila |
| `GET /api/orders/{id}` | lastnik ali admin | podrobnosti z zgodovino |
| `GET /api/orders` | admin | filter `status` |
| `PATCH /api/orders/{id}/status` | admin | `NEW→PROCESSING→READY→PICKED_UP`, `NEW\|PROCESSING→CANCELLED`; sicer 409 |
| `POST /api/orders/{id}/cancel` | lastnik | samo iz `NEW` |

### Skupno

`GET /health/live`, `GET /health/ready`, `GET /metrics` – na vratih storitve, niso izpostavljene prek prehoda.
