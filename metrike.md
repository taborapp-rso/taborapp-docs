# Zbiranje metrik (zahteva 20)

## Izvedba

- Vsaka storitev izpostavlja `GET /metrics` (format Prometheus).
- **kube-prometheus-stack** (Prometheus + Grafana) teče v imenskem prostoru `monitoring`; vrednosti v
  `taborapp-infra/helm/values/kube-prometheus-stack.yaml`.
- Vsaka storitev ima `ServiceMonitor` (generični chart), Prometheus jih zbira na 15 s.
- Grafana plošča **»TaborApp – pregled«**: `taborapp-infra/grafana/taborapp-dashboard.json`
  (naloži jo sidecar iz ConfigMapa z oznako `grafana_dashboard=1`).

Dostop do Grafane: `scripts/grafana.sh` → <http://localhost:3000> (`admin`, geslo
`GRAFANA_ADMIN_PASSWORD` iz `secrets.dev.env` oziroma `secrets.prod.env`).

### Metrike

| Metrika | Tip | Vir | Pomen |
|---------|-----|-----|-------|
| `http_requests_total{handler,method,status}` | števec | prometheus-fastapi-instrumentator | število zahtev in statusne kode |
| `http_request_duration_seconds{handler,method}` | histogram | instrumentator | latenca po končnih točkah |
| `http_request_duration_highr_seconds` | histogram | instrumentator | latenca z gostimi razredi (za p95) |
| `taborapp_event_registrations_total{result}` | števec | event-service | prijave po izidu: `success`, `degraded`, `already_registered`, `event_full`, `member_not_active` … |
| `taborapp_orders_total{result}` | števec | order-service | naročila po izidu: `success`, `ordering_unavailable`, `zts_product`, `insufficient_stock` … |
| `taborapp_circuit_breaker_state{target}` | merilnik | member, event, order | 0 zaprt, 1 pol-odprt, 2 odprt |
| `taborapp_downstream_request_duration_seconds{target}` | histogram | member, event, order | trajanje poskusa klica druge storitve |
| `container_cpu_usage_seconds_total`, `container_memory_working_set_bytes` | – | kubelet/cAdvisor | poraba virov po podih |
| `kube_deployment_status_replicas_ready` | – | kube-state-metrics | pripravljene replike |

### Paneli plošče

1. Zahteve na sekundo po storitvah · 2. Latenca p95 po storitvah · 3. Delež napak (5xx) ·
4. Stanje circuit breakerjev · 5. CPU po podih · 6. Pomnilnik po podih ·
7. Prijave na dogodke po izidu · 8. Naročila po izidu · 9. Latenca p95 klicev med storitvami ·
10. Pripravljene replike.

Ploščo spreminjaš v `grafana/generate-dashboard.py` (ustvari JSON), nato `scripts/kind-up.sh` ali
funkcija `apply_dashboards`.

## Obremenitveni test

```bash
scripts/demo/05-load-test.sh 30 60s
```

Orodje k6 (iz vsebnika `grafana/k6`), skripta `taborapp-infra/load/k6-events.js`:

- scenarij `browse`: 30 navideznih uporabnikov bere `GET /api/events?limit=20` (premor 0,1 s);
- scenarij `register`: 1 član se izmenično prijavlja in odjavlja z dogodka (klic Member Service,
  transakcija z zaklepanjem vrstice).

## Uporaba metrik za optimizacijo

Okolje: kind na prenosniku (Docker Desktop, 16 jeder, 11,5 GiB), 15. 11. 2026.

### Pred optimizacijo

`event-service`: 1 replika, `requests` 25m / 96Mi, `limits` 500m / 256Mi.

Poizvedbe (enake prikazujejo paneli 2, 5, 6):

```promql
max_over_time(sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="taborapp-dev",container="event-service"}[1m]))[5m:15s])
```

```promql
sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{container="event-service"}[1m])) / sum by (pod) (rate(container_cpu_cfs_periods_total{container="event-service"}[1m]))
```

Ugotovitev: pod je bil **zabit na omejitev CPU** (0,50 jedra) in dušen v 95 % period, pomnilnika pa je
porabil le tretjino omejitve. Ozko grlo je CPU, ne pomnilnik in ne baza (PostgreSQL 0,20 jedra).

### Ukrep

V `values-dev.yaml` (in enako v `values-prod.yaml`) za `event-service`:

- `replicaCount: 2` (v prod dodatno HPA 2–4 pri 70 % CPU),
- `limits.cpu: "1"`, `requests.cpu: 100m`,
- pomnilnik nespremenjen (`requests` 96–128Mi, `limits` 256Mi) – izmerjena poraba ~80 MiB.

Ostale storitve so pod isto obremenitvijo porabile < 0,04 jedra in ~75 MiB, zato so ostale pri 1 repliki
z majhnimi `requests`.

### Primerjava pred / po

| Kazalnik | Pred (1 replika, limit 500m) | Po (2 repliki, limit 1 jedro) |
|----------|------------------------------|-------------------------------|
| prepustnost | 105 zahtev/s | **275 zahtev/s** |
| latenca p95 (k6, `GET /api/events`) | 284 ms | **15 ms** |
| latenca povprečna | 190 ms | 9 ms |
| latenca p95 na strežniku (Prometheus) | 467 ms | 72 ms |
| neuspele zahteve | 0 % | 0 % |
| CPU na pod (največ) | 0,50 jedra (= limit) | 0,73 jedra |
| delež dušenih period CPU | 95 % | 1 % |
| pomnilnik na pod (največ) | 83 MiB | 78 MiB |

Po ukrepu omejitev ni več prepustnost storitve, temveč premor v testnem scenariju (30 uporabnikov ×
~0,11 s na iteracijo ≈ 275 zahtev/s).

Stranska ugotovitev: pri prvem ponovljenem testu je 20 zahtev (0,18 %) odpovedalo, ker se je stari pod
med testom ravno ugašal. Dodan je bil `preStop: sleep 5`; ponovljen test je bil brez napak.

> TODO (posnetek zaslona): Grafana plošča med testom pred optimizacijo (CPU na omejitvi, p95).
> TODO (posnetek zaslona): Grafana plošča med testom po optimizaciji.
> TODO: ponovi meritev na AKS (`BASE_URL=https://... NAMESPACE=taborapp-prod scripts/demo/05-load-test.sh`)
> in vpiši številke za produkcijsko okolje.
