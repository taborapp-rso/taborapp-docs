# Arhitektura

## Storitve in odgovornosti

| Storitev | Odgovornost | Baza | Javne poti | Interne poti |
|----------|-------------|------|------------|--------------|
| `member-service` | profili članov, potrjevanje/zavrnitev registracij, seznam pričakovanih članov, izvoz CSV, dodelitev vloge `clan` v Keycloaku | `member_db` | `/api/members`, `/api/expected-members` | `GET /internal/members/{sub}/status` |
| `event-service` | dogodki (CRUD, prestavitev, preklic), prijave in odjave, naknadno preverjanje prijav | `event_db` | `/api/events`, `/api/registrations` | – |
| `product-service` | katalog izdelkov in kategorij (rod, ZTS) | `product_db` | `/api/products`, `/api/categories` | `POST /internal/products/batch` |
| `order-service` | oddaja naročil, statusi z zgodovino | `order_db` | `/api/orders` | – |
| `frontend` | React SPA, statično serviran z nginx | – | `/` | – |
| Keycloak | identiteta (OIDC), realm `taborapp` | `keycloak_db` | `/auth` | – |

Vse storitve so brez stanja (stanje je samo v bazi), zato jih lahko poljubno skaliramo.

## Komunikacija

| Od → do | Protokol | Namen |
|---------|----------|-------|
| brskalnik → Traefik | HTTPS | enotna vstopna točka, TLS se zaključi na prehodu |
| frontend ↔ Keycloak | OIDC, Authorization Code + PKCE | prijava, dostopni žeton |
| frontend → storitve | REST/JSON + `Authorization: Bearer` | vse operacije |
| `event-service` → `member-service` | REST (`/internal/...`) s posredovanim žetonom | ali je član `ACTIVE` |
| `order-service` → `product-service` | REST (`/internal/...`) s posredovanim žetonom | cene, izvor, zaloga |
| storitve → Keycloak | HTTP (JWKS) | javni ključi za preverjanje podpisa, predpomnjeni |
| `member-service` → Keycloak | Admin REST API, client credentials | dodelitev vloge `clan` |
| `event-service` → Keycloak | token endpoint, client credentials | žeton storitvenega računa za periodično preverjanje |
| Prometheus → storitve | HTTP `/metrics` | zbiranje metrik |

Sinhroni klici med storitvami so samo dva in oba sta zaščitena (časovna omejitev, ponovni poskusi,
circuit breaker) ter imata rezervni scenarij – glej [odpornost-in-zdravje.md](odpornost-in-zdravje.md).

### Zaščita poti `/internal/*`

1. Poti niso navedene v nobenem `HTTPRoute`, zato do njih od zunaj ni mogoče (v docker compose jih
   Traefik prav tako ne usmerja).
2. Kljub temu zahtevajo veljaven JWT. `member-service` dovoli poizvedbo o statusu samo članu samemu,
   administratorju ali storitvenemu računu z vlogo `service`.

## Database-per-service

- En strežnik PostgreSQL, na njem **ločena baza in ločen uporabnik za vsako storitev**
  (`member_db`/`member_user`, `event_db`/`event_user`, `product_db`/`product_user`,
  `order_db`/`order_user`, `keycloak_db`/`keycloak_user`).
- Bazam je odvzet dostop `PUBLIC` (`REVOKE ALL ON DATABASE ... FROM PUBLIC`), lastnik je uporabnik
  storitve – uporabnik ene storitve se v bazo druge **ne more niti povezati**.
- Vsaka storitev dobi v svojem Secretu samo svoj `DATABASE_URL`; poverilnic drugih baz nima.
- Med bazami ni tujih ključev. `order_items.product_id` in `registrations.member_sub` sta navadna
  stolpca; potrebni podatki (ime izdelka, cena, ime člana) se ob nastanku zapisa **skopirajo**.
- Tuje podatke storitev dobi izključno prek REST.
- Lokalno: `taborapp-infra/helm/postgres-dev/files/init-databases.sh` (uporabljata ga docker compose
  in kind). Azure: `scripts/azure-setup.sh` ustvari enako strukturo na Flexible Serverju (TLS obvezen).

## Prijava in žetoni

```mermaid
sequenceDiagram
    participant B as Brskalnik (frontend)
    participant K as Keycloak
    participant M as member-service
    participant E as event-service
    B->>K: Authorization Code + PKCE
    K-->>B: dostopni žeton (JWT RS256, 5 min) + osvežitveni žeton
    B->>M: POST /api/members/me (Bearer)
    M-->>B: profil PENDING (needs_review glede na seznam pričakovanih)
    Note over M: administrator: POST /api/members/{id}/approve
    M->>K: Admin API: dodeli vlogo clan (client credentials, retry)
    M-->>B: status ACTIVE
    B->>K: tiha osvežitev žetona
    K-->>B: žeton z vlogo clan
    B->>E: POST /api/events/{id}/registrations (Bearer)
    E->>M: GET /internal/members/{sub}/status (isti Bearer)
    M-->>E: ACTIVE
    E-->>B: 201 prijava
```

- Realm `taborapp`, vloge `clan`, `admin` (in tehnična vloga `service`).
- Odjemalci: `taborapp-frontend` (javni, PKCE, audience mapper `aud: taborapp-api`),
  `member-service-admin` (zaupni; `realm-management`: `manage-users`, `view-users`),
  `event-service` (zaupni; storitveni račun z vlogo `service`).
- Izvoz realma: `taborapp-infra/keycloak/realm-taborapp.json`. V njem **ni skrivnosti** – gesla testnih
  uporabnikov in skrivnosti odjemalcev so nadomestni znaki `${KC_...}`, ki jih Keycloak ob uvozu
  zamenja z okoljskimi spremenljivkami.
- Storitve žeton preverijo **lokalno** (`core/security.py`): JWKS iz
  `{OIDC_INTERNAL_URL ali OIDC_ISSUER_URL}/protocol/openid-connect/certs` (predpomnjen, osvežitev ob
  neznanem `kid`), podpis RS256, `iss`, `aud`, `exp`. Vloge iz `realm_access.roles`.
  Odvisnosti FastAPI: `get_current_user`, `get_optional_user`, `require_role("admin")`,
  `require_role("clan")`.
- Frontend: `oidc-client-ts`, žeton v `sessionStorage`, tiha osvežitev (`automaticSilentRenew`).

Testni uporabniki (geslo je `TEST_USER_PASSWORD`; lokalno privzeto `taborapp123`, samo za razvoj):
`admin@taborapp.test` (admin), `clan@taborapp.test` (clan, potrjen profil), `novi@taborapp.test` (brez vloge).

## Notranja zgradba storitve (clean architecture)

```
src/app/
  api/            # routerji FastAPI, sheme zahtev in odgovorov, preslikava domenskih napak v HTTP
  application/    # primeri uporabe; vmesniki (ports) do repozitorijev in drugih storitev
  domain/         # entitete, poslovna pravila, domenske izjeme (brez FastAPI in SQLAlchemy)
  infrastructure/ # modeli SQLAlchemy, repozitoriji, odjemalci HTTP drugih storitev
  core/           # config, security (JWT), health, metrics, logging, features, resilience
  main.py
```

Odvisnosti kažejo navznoter: `api → application → domain ← infrastructure`. Aplikacijski sloj pozna
samo vmesnike (`ports.py`), zato so pravila preizkušena brez prave baze druge storitve; odvisne
storitve so v testih zamenjane z `respx`.

`core/security.py` je v vseh štirih storitvah **namenoma enaka kopija** (brez skupne knjižnice, da
ostanejo repozitoriji neodvisni).

### Ključni primer uporabe: prijava na dogodek

1. Preveri JWT in vlogo `clan`; zastavica `registrations_enabled`.
2. `GET member-service/internal/members/{sub}/status` s posredovanim žetonom: `HTTP_TIMEOUT_MS`,
   `RETRY_ATTEMPTS` poskusov z eksponentnim zamikom (samo mrežne napake in 5xx), circuit breaker.
3. Status ni `ACTIVE` → 403. Member Service nedosegljiv ali breaker odprt → **rezervni scenarij**:
   zaupa se vlogi iz žetona, ime iz žetona, `verified=false`, odgovor `"degraded": true`.
4. Ena transakcija: `SELECT ... FOR UPDATE` vrstice dogodka → obstaja, ni preklican, ni podvojene
   aktivne prijave (409; dodatno delni enolični indeks), kapaciteta ni presežena (409).
5. 201 z zapisom prijave.

Periodično opravilo (asyncio) vsakih `REVERIFY_INTERVAL_SECONDS` ponovno preveri prijave z
`verified=false`: aktivnega člana potrdi, sicer prijavo prekliče.
