# Upravljanje konfiguracije

Konfiguracija je ločena od kode: v slikah ni nobene vrednosti okolja. Vse storitve jo berejo z
`pydantic-settings` (`src/app/core/config.py`); manjkajoč obvezen parameter ustavi zagon z jasno napako.

## Viri konfiguracije

| Vir | Kje | Za kaj |
|-----|-----|--------|
| okoljske spremenljivke | ConfigMap `<storitev>-config` (`envFrom`) | nastavitve brez skrivnosti |
| Secret | `<storitev>-secrets` (`envFrom`), ustvari `scripts/create-secrets.sh` | `DATABASE_URL`, skrivnosti odjemalcev |
| datoteka `.env` | lokalni razvoj (`.env.example` v vsaki storitvi) | zagon brez vsebnikov |
| Helm values | `helm/taborapp/values.yaml`, `values-dev.yaml`, `values-prod.yaml` | razlike med okolji |
| datoteka zastavic | ConfigMap `<storitev>-features` → `/config/features.yaml` | zastavice funkcionalnosti, **brez ponovnega zagona** |
| docker compose | `taborapp-infra/docker-compose.yml`, `features/*.yaml` | lokalno okolje |

Prednost: okoljska spremenljivka > `.env` > privzeta vrednost v kodi.

### Zastavice funkcionalnosti

Datoteka je priklopljena kot imenik (brez `subPath`), zato kubelet spremembo ConfigMapa prenese v
tekoči pod, storitev pa datoteko prebere vsakih `FEATURES_RELOAD_SECONDS` (30 s). Brez gradnje slike,
brez namestitve, brez ponovnega zagona.

| Zastavica | Storitev | Privzeto | Učinek ob `false` |
|-----------|----------|----------|-------------------|
| `zts_shop_enabled` | product-service | `true` | izdelki ZTS izginejo iz kataloga |
| `registrations_enabled` | event-service | `true` | prijava na dogodek vrne 503 `registrations_disabled` |
| `ordering_enabled` | order-service | `true` | oddaja naročila vrne 503 `ordering_disabled` |
| `profile_registration_enabled` | member-service | `true` | ustvarjanje profila vrne 503 |

Demonstracija: `taborapp-infra/scripts/demo/04-feature-flag.sh` (rezultat v
[odpornost-in-zdravje.md](odpornost-in-zdravje.md#konfiguracija-zastavica-brez-ponovnega-zagona)).

### Razlike dev / prod (Helm)

| Nastavitev | `values-dev.yaml` (kind) | `values-prod.yaml` (AKS) |
|------------|--------------------------|---------------------------|
| javni URL | `http://localhost:8080` | `https://<oznaka>.<regija>.cloudapp.azure.com` |
| TLS | izklopljen (`sectionName: web`) | Let's Encrypt (`sectionName: websecure`, preusmeritev HTTP→HTTPS) |
| slike | lokalne (`kind load`), oznaka `dev` | ACR, oznaka različice |
| replike | 1 | event 2 (HPA 2–4), product 2, frontend 2, ostale 1 |
| viri | manjši `requests` | `requests`/`limits` iz meritev |
| `LOG_LEVEL` | `DEBUG` | `INFO` |
| baze | PostgreSQL v gruči (`postgres-dev`) | Azure Database for PostgreSQL, TLS |
| Keycloak | `start-dev` | `start` (produkcijski način) |
| `REVERIFY_INTERVAL_SECONDS` | 30 | 60 |

## Tabela parametrov

Vir: **CM** = ConfigMap (v Helm values pod `<storitev>.config` oziroma izpeljano iz `global.*`),
**S** = Secret, **F** = datoteka zastavic. Lokalno so vsi parametri okoljske spremenljivke oziroma `.env`.

### Skupni vsem štirim storitvam

| Parameter | Vir | Namen | Privzeto |
|-----------|-----|-------|----------|
| `DATABASE_URL` | S | povezava do **lastne** baze (`postgresql+asyncpg://...`; v Azure `?ssl=require`) | – (obvezen) |
| `OIDC_ISSUER_URL` | CM | javni URL realma; mora se ujemati z `iss` v žetonu | – (obvezen) |
| `OIDC_INTERNAL_URL` | CM | isti realm, dosegljiv iz gruče (JWKS, token endpoint) | = `OIDC_ISSUER_URL` |
| `OIDC_AUDIENCE` | CM | pričakovani `aud` | `taborapp-api` |
| `SERVICE_NAME` | CM | ime v dnevnikih | ime storitve |
| `PORT` | CM | vrata uvicorn | `8000` |
| `LOG_LEVEL` | CM | nivo beleženja | `INFO` |
| `CORS_ORIGINS` | CM | dovoljeni izvori (z vejico); prazno = brez CORS (isti izvor) | prazno |
| `FEATURES_FILE` | CM | pot do datoteke zastavic | `/config/features.yaml` |
| `FEATURES_RELOAD_SECONDS` | CM | interval ponovnega branja zastavic | `30` |
| `SEED_DATA` | CM (Job) | ali migracijski Job vnese demo podatke | `false` |

### Odpornost klicev (member, event, order)

| Parameter | Storitev | Vir | Namen | Privzeto |
|-----------|----------|-----|-------|----------|
| `HTTP_TIMEOUT_MS` | event, order | CM | časovna omejitev enega poskusa klica | `500` |
| `HTTP_TIMEOUT_MS` | member | CM | enako, za Keycloak Admin API | `2000` (Helm: `3000`) |
| `RETRY_ATTEMPTS` | member, event, order | CM | število poskusov (eksponentni zamik 0,1 s … 2 s) | `3` |
| `CB_FAIL_MAX` | member, event, order | CM | zaporedne napake do odprtja breakerja | `5` |
| `CB_RESET_SECONDS` | member, event, order | CM | čas odprtega breakerja pred poskusnim klicem | `30` |

### Posebni parametri

| Parameter | Storitev | Vir | Namen | Privzeto |
|-----------|----------|-----|-------|----------|
| `KEYCLOAK_ADMIN_CLIENT_ID` | member | CM | odjemalec za Admin API | `member-service-admin` |
| `KEYCLOAK_ADMIN_CLIENT_SECRET` | member | S | skrivnost tega odjemalca | prazno |
| `MEMBER_SERVICE_URL` | event | CM | naslov Member Service | `http://member-service:8000` |
| `SERVICE_CLIENT_ID` | event | CM | storitveni račun za naknadno preverjanje | `event-service` |
| `SERVICE_CLIENT_SECRET` | event | S | skrivnost storitvenega računa (prazno = preverjanje izklopljeno) | prazno |
| `REVERIFY_INTERVAL_SECONDS` | event | CM | interval naknadnega preverjanja prijav | `60` |
| `PRODUCT_SERVICE_URL` | order | CM | naslov Product Service | `http://product-service:8000` |

### Frontend (nginx ustvari `/config.js` ob zagonu vsebnika)

| Parameter | Namen | Privzeto |
|-----------|-------|----------|
| `KEYCLOAK_URL` | javni URL Keycloaka | `http://localhost/auth` |
| `KEYCLOAK_REALM` | realm | `taborapp` |
| `KEYCLOAK_CLIENT_ID` | odjemalec OIDC | `taborapp-frontend` |
| `API_BASE_URL` | osnovni URL API; prazno = isti izvor | prazno |

Ista slika frontenda teče v dev in prod – razlikujejo se samo te spremenljivke.

### Keycloak

| Parameter | Vir | Namen |
|-----------|-----|-------|
| `KC_HOSTNAME` | Helm (`global.publicUrl`) | javni URL (`iss` v žetonih) |
| `KC_DB_URL`, `KC_DB_USERNAME` | Helm (`keycloak.database`) | lastna baza |
| `KC_DB_PASSWORD`, `KC_BOOTSTRAP_ADMIN_PASSWORD` | S `keycloak-secrets` | gesli baze in konzole |
| `KC_MEMBER_ADMIN_CLIENT_SECRET`, `KC_EVENT_SERVICE_CLIENT_SECRET`, `KC_TEST_USER_PASSWORD`, `KC_FRONTEND_URL` | S / Helm | vrednosti, vstavljene v izvoz realma ob uvozu |

## Skrivnosti

- V repozitorijih ni gesel: shranjen je le `taborapp-infra/secrets.example.env` s praznimi vrednostmi.
- `scripts/kind-up.sh` in `scripts/azure-setup.sh` ob prvem zagonu ustvarita `secrets.dev.env` oziroma
  `secrets.prod.env` z naključnimi vrednostmi (v `.gitignore`), `scripts/create-secrets.sh` pa iz njih
  naredi Kubernetes Secrete.
- Izjema so dokumentirane **lokalne testne vrednosti** v `docker-compose.yml` (privzetki `${VAR:-...}`),
  da `docker compose up` deluje brez priprave; v gruči se nikoli ne uporabijo.
