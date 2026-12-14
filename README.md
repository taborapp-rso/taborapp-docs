# TaborApp – tehnična dokumentacija

TaborApp je spletni informacijski sistem za taborniški **Rod bistre Savinje**. Člani ustvarijo račun,
urejajo svoje podatke, se prijavljajo na dogodke in naročajo rodove izdelke; administratorji upravljajo
članstvo, dogodke, katalog in naročila. Izdelki Zveze tabornikov Slovenije (ZTS) so v katalogu samo kot
povezave na uradno trgovino ZTS.

Projekt pri predmetu Računalniške storitve v oblaku (FRI, 2026/27), skupina *Azimut* (samostojno).

## Arhitektura

```mermaid
flowchart TB
    U[Uporabnik<br/>brskalnik] -- HTTPS --> T[Traefik<br/>Gateway API + TLS cert-manager]

    subgraph K8s[Gruča Kubernetes · AKS]
        T -- "/" --> FE[frontend<br/>React + nginx]
        T -- "/auth" --> KC[Keycloak<br/>realm taborapp]
        T -- "/api/members<br/>/api/expected-members" --> MS[member-service]
        T -- "/api/events<br/>/api/registrations" --> ES[event-service]
        T -- "/api/products<br/>/api/categories" --> PS[product-service]
        T -- "/api/orders" --> OS[order-service]

        ES -. "REST /internal/members/{sub}/status<br/>timeout + retry + circuit breaker" .-> MS
        OS -. "REST /internal/products/batch<br/>timeout + retry + circuit breaker" .-> PS
        MS -. "Admin API (dodelitev vloge)" .-> KC
        MS & ES & PS & OS -. "JWKS (javni ključi)" .-> KC

        PR[Prometheus] -. "scrape /metrics" .-> MS & ES & PS & OS
        GR[Grafana] --> PR
    end

    subgraph DB[PostgreSQL · baza in uporabnik na storitev]
        MDB[(member_db)]
        EDB[(event_db)]
        PDB[(product_db)]
        ODB[(order_db)]
        KDB[(keycloak_db)]
    end
    MS --> MDB
    ES --> EDB
    PS --> PDB
    OS --> ODB
    KC --> KDB
```

Poti `/internal/*` nimajo vnosa v `HTTPRoute`, zato so dosegljive samo znotraj gruče.

## Mape (bodoči repozitoriji)

| Mapa | Vsebina |
|------|---------|
| [`taborapp-frontend`](https://github.com/taborapp-rso/taborapp-frontend/blob/main/README.md) | React + TypeScript (Vite), nginx |
| [`member-service`](https://github.com/taborapp-rso/member-service/blob/main/README.md) | člani, potrjevanje registracij, pričakovani člani |
| [`event-service`](https://github.com/taborapp-rso/event-service/blob/main/README.md) | dogodki in prijave nanje |
| [`product-service`](https://github.com/taborapp-rso/product-service/blob/main/README.md) | katalog izdelkov (rod in ZTS) |
| [`order-service`](https://github.com/taborapp-rso/order-service/blob/main/README.md) | naročila rodovih izdelkov |
| [`taborapp-infra`](https://github.com/taborapp-rso/taborapp-infra/blob/main/README.md) | Helm charti, Keycloak realm, Grafana, docker-compose, skripte |
| `taborapp-docs` | ta dokumentacija |

## Dokumenti

| Dokument | Vsebina |
|----------|---------|
| [arhitektura.md](arhitektura.md) | storitve, komunikacija, database-per-service, žetoni, clean architecture |
| [namestitev.md](namestitev.md) | docker compose, kind, Azure – korak za korakom |
| [konfiguracija.md](konfiguracija.md) | tabela vseh parametrov vseh storitev |
| [api.md](api.md) | Swagger UI, datoteke `openapi.json`, pregled končnih točk |
| [odpornost-in-zdravje.md](odpornost-in-zdravje.md) | retry, circuit breaker, rezervni scenariji, probe + demonstracije |
| [metrike.md](metrike.md) | Prometheus, Grafana, obremenitveni test, optimizacija virov |
| [odlocitve.md](odlocitve.md) | kratek dnevnik tehničnih odločitev |

## Izpolnjene zahteve (55 točk)

| # | Zahteva | Točke | Kako je izpolnjena | Kje pokazati |
|---|---------|-------|--------------------|--------------|
| 1 | Repozitorij | 2 | vsaka mapa ima `README.md` in `.gitignore`; brez skrivnosti v datotekah | korenske mape |
| 2 | Mikrostoritve, cloud-native | 5 | 4 storitve FastAPI + frontend, vsebniki, Kubernetes, stanje samo v bazah | [arhitektura.md](arhitektura.md), `kubectl get pods` |
| 3 | Database-per-service | 3 | 4 baze in 4 uporabniki; vsaka storitev dobi le svoj `DATABASE_URL` | [arhitektura.md](arhitektura.md#database-per-service) |
| 4 | Tehnična dokumentacija | 3 | ta mapa (Markdown) | `taborapp-docs/` |
| 5 | Dokumentacija API | 4 | OpenAPI s povzetki, opisi, primeri in napakami; Swagger UI | [api.md](api.md) |
| 7 | Helm charts | 5 | generični chart storitve + krovni chart, `values-dev.yaml` / `values-prod.yaml` | `taborapp-infra/helm/` |
| 8 | Namestitev v oblak | 6 | AKS + ACR + Azure PostgreSQL, javni HTTPS s certifikatom Let's Encrypt | [namestitev.md](namestitev.md#3-azure) |
| 11 | Preverjanje zdravja | 5 | `/health/live`, `/health/ready`, startup/readiness/liveness probe | [odpornost-in-zdravje.md](odpornost-in-zdravje.md#zdravje) |
| 13 | Toleranca napak | 6 | timeout, retry z eksponentnim zamikom, circuit breaker, rezervna scenarija | [odpornost-in-zdravje.md](odpornost-in-zdravje.md) |
| 14 | Upravljanje konfiguracije | 5 | pydantic-settings; env, ConfigMap, Secret, Helm values, zastavice v datoteki | [konfiguracija.md](konfiguracija.md) |
| 15 | Grafični vmesnik | 5 | React, 14 podstrani, REST | `taborapp-frontend` |
| 20 | Zbiranje metrik | 6 | Prometheus + Grafana, poslovne metrike, optimizacija virov z meritvami | [metrike.md](metrike.md) |

Namenoma **ni** vključeno: gRPC, GraphQL, sporočilni sistem, Notification Service, zunanji API-ji,
Event Sourcing/CQRS, serverless, centralizirani dnevniki, večnajemništvo, CI/CD, Terraform, API Gateway.
