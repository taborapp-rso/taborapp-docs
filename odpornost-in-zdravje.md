# Odpornost, zdravje in konfiguracija v praksi

Dokument opisuje izvedbo zahtev **13 (toleranca napak)**, **11 (preverjanje zdravja)** in demonstracijo
zahteve **14 (konfiguracija)** ter rezultate, izmerjene na lokalni gruči kind (15. 11. 2026).
Vse demonstracije so skripte v `taborapp-infra/scripts/demo/`; za zagovor jih zaženi z `DEMO_PAUSE=1`.

## Toleranca napak

### Izvedba

Skupni modul `src/app/core/resilience.py` (`ResilientClient`) ovije vsak klic druge storitve:

| Mehanizem | Izvedba | Parameter |
|-----------|---------|-----------|
| časovna omejitev | `httpx.AsyncClient(timeout=...)` na poskus | `HTTP_TIMEOUT_MS` |
| ponovni poskusi | `tenacity`, eksponentni zamik 0,1 s → 2 s; **samo** mrežne napake in odgovori 5xx (4xx se ne ponavljajo) | `RETRY_ATTEMPTS` |
| circuit breaker | `pybreaker`; šteje vsak neuspel poskus, po `CB_FAIL_MAX` se odpre, po `CB_RESET_SECONDS` spusti en poskusni klic (pol-odprt) | `CB_FAIL_MAX`, `CB_RESET_SECONDS` |
| metrike | `taborapp_circuit_breaker_state{target}`, `taborapp_downstream_request_duration_seconds{target}` | – |

Ko je breaker odprt, klic sploh ne zapusti storitve – odgovor je takojšen.

| Klic | Rezervni scenarij |
|------|-------------------|
| `event-service` → `member-service` (status člana) | prijava se **sprejme**: zaupa se vlogi `clan` iz žetona, `verified=false`, odgovor `degraded: true`; periodično opravilo jo kasneje preveri |
| `order-service` → `product-service` (cene, zaloga) | naročilo se **hitro zavrne** s 503 »Naročanje trenutno ni mogoče, poskusite kasneje« – cen ni dovoljeno ugibati |
| `member-service` → Keycloak Admin API | potrditev člana vrne 503, status ostane `PENDING`, administrator ponovi |

Izolacija: ločene baze, omejitve virov (`resources`), readiness ne preverja drugih storitev, zato izpad
ene storitve ne povzroči verižnega izpada.

### Demonstracija 1: izpad Member Service

```bash
scripts/demo/01-fault-tolerance-member.sh
```

| Korak | Izmerjeno |
|-------|-----------|
| `kubectl scale deploy member-service --replicas=0` | – |
| 1. prijava na dogodek | **201**, `"verified": false`, `"degraded": true`, 1,04 s (3 poskusi z zamikom) |
| 2.–4. prijava | 201, 0,53 s → 0,22 s → 0,21 s (breaker odprt, brez klica) |
| metrika | `taborapp_circuit_breaker_state{target="member-service"} 2.0`, `taborapp_event_registrations_total{result="degraded"} 4.0` |
| pod `event-service` | ostane `1/1 Running`, 0 ponovnih zagonov |
| `--replicas=1` | po `CB_RESET_SECONDS` + `REVERIFY_INTERVAL_SECONDS` je prijava `"verified": true`, breaker `0.0` |

Odzivni časi vsebujejo ~0,2 s zakasnitve odjemalca (`localhost` v Windows najprej poskusi IPv6); skripte
zato privzeto kličejo `127.0.0.1`.

> TODO (posnetek zaslona): Grafana, panel »Stanje circuit breakerjev« med izpadom (rdeče → zeleno).
> TODO (posnetek zaslona): frontend, opozorilo ob prijavi z `degraded: true`.

### Demonstracija 2: izpad Product Service

```bash
scripts/demo/02-fault-tolerance-product.sh
```

| Korak | Izmerjeno |
|-------|-----------|
| normalno stanje | naročilo 201 |
| `kubectl scale deploy product-service --replicas=0` | – |
| naročila | **503** `ordering_unavailable`: 1,02 s → 0,52 s → 0,21 s → 0,22 s (od tretjega breaker odprt) |
| ostala aplikacija | `GET /api/events` 200, `GET /api/orders/me` 200 |
| metrika | `taborapp_circuit_breaker_state{target="product-service"} 2.0`, `taborapp_orders_total{result="ordering_unavailable"} 4.0` |
| `--replicas=1` | po ~20 s (pol-odprt breaker spusti poskusni klic) naročilo spet 201, breaker `0.0` |

V docker compose (ustavljen vsebnik namesto pomanjšane namestitve) je bil tretji klic zavrnjen v **8 ms**.

> TODO (posnetek zaslona): frontend, košarica s sporočilom o nedostopnem naročanju.

## Zdravje

### Izvedba

| Končna točka | Kaj preveri | Odgovor |
|--------------|-------------|---------|
| `GET /health/live` | nič zunanjega – proces teče | vedno 200 |
| `GET /health/ready` | `SELECT 1` na **lastni** bazi (časovna omejitev 2 s) | 200 ali 503 s podrobnostmi |

Readiness **ne preverja drugih mikrostoritev**; stanje circuit breakerjev je v odgovoru samo informacija:

```json
{"status": "ready", "checks": {"database": "ok"}, "circuit_breakers": {"member-service": "open"}}
```

Probe v Helm chartu (`helm/taborapp-service/templates/deployment.yaml`):

| Proba | Pot | Nastavitve | Namen |
|-------|-----|------------|-------|
| `startupProbe` | `/health/live` | perioda 2 s, do 30 poskusov | čas za zagon; ostali probi začneta šele po uspehu |
| `readinessProbe` | `/health/ready` | perioda 5 s, timeout 3 s, 2 napaki | pod brez baze izpade iz prometa |
| `livenessProbe` | `/health/live` | perioda 10 s, timeout 3 s, 3 napake | ponovni zagon samo, če proces ne odgovarja |

Dodatno: `preStop: sleep 5` in `maxUnavailable: 0`, da posodobitev ne izgubi zahtev. Keycloak in
frontend imata lastne probe.

### Demonstracija 3: izguba baze

```bash
scripts/demo/03-health-database.sh product-service
```

Skripta bazi `product_db` prepove povezave (`ALTER DATABASE ... ALLOW_CONNECTIONS false`) in prekine
obstoječe.

| Korak | Izmerjeno |
|-------|-----------|
| začetno stanje | `READY true`, `RESTARTS 0` |
| po 20 s | `READY false`, `RESTARTS 0` |
| `/health/ready` | 503 `{"status":"not_ready","checks":{"database":"error: ... database \"product_db\" is not currently accepting connections"}}` |
| `/health/live` | 200 `{"status":"ok"}` → brez ponovnih zagonov |
| EndpointSlice | `ready: false` → Service ne pošilja prometa |
| druge storitve | `GET /api/events` 200 |
| po povrnitvi dostopa | `READY true`, **`RESTARTS 0`**, isti pod |

> TODO (posnetek zaslona): `kubectl get pods -w` med demonstracijo; Grafana panel »Pripravljene replike«.

## Konfiguracija: zastavica brez ponovnega zagona

```bash
scripts/demo/04-feature-flag.sh
```

| Korak | Izmerjeno |
|-------|-----------|
| začetno stanje | 2 izdelka ZTS v katalogu |
| `kubectl patch configmap product-service-features` (`zts_shop_enabled: false`) | po **65 s** 0 izdelkov ZTS |
| pod | isti pod, `RESTARTS 0`, nespremenjen čas zagona |
| zastavica nazaj na `true` | po 90 s spet 2 izdelka |

Zakasnitev = sinhronizacija kubeleta (do ~60 s) + interval branja (30 s). Slika ni bila ponovno
zgrajena, namestitev ni bila ponovljena. Opis virov konfiguracije: [konfiguracija.md](konfiguracija.md).

## Samodejni testi

Ista vedenja pokrivajo testi `pytest` (odvisne storitve zamenjane z `respx`):

| Test | Storitev |
|------|----------|
| `test_fallback_when_member_service_is_down`, `test_5xx_is_retried_and_falls_back` | event |
| `test_circuit_breaker_opens_and_stops_calling`, `test_reverification_after_recovery` | event |
| `test_product_service_unavailable_returns_503`, `test_open_breaker_fails_fast_without_calling` | order |
| `test_approve_returns_503_when_keycloak_is_down` | member |
