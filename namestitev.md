# Namestitev

Vsi ukazi se izvajajo v lupini **bash** (na Windows: Git Bash) iz mape `taborapp-infra`, če ni
navedeno drugače.

## Orodja

| Orodje | Za kaj | Namestitev (Windows, winget) |
|--------|--------|------------------------------|
| Docker Desktop | vsebniki, compose | `winget install Docker.DockerDesktop` |
| uv | Python okolje, testi | `winget install astral-sh.uv` |
| Node.js 22+ | frontend | `winget install OpenJS.NodeJS.LTS` |
| kind, kubectl, helm | lokalna gruča | `winget install Kubernetes.kind Kubernetes.kubectl Helm.Helm` |
| Azure CLI | oblak | `winget install Microsoft.AzureCLI` |
| shellcheck (neobvezno) | preverjanje skript | `winget install koalaman.shellcheck` |

## 0. Najhitreje: zagonska skripta (Windows)

Dvojni klik na `zazeni-taborapp.cmd` v korenski mapi projekta (ali `taborapp-infra\start.cmd`).
Skripta po potrebi zažene Docker Desktop, vpraša za način in počaka, da je vse pripravljeno:

| Izbira | Kaj se zažene | Naslov |
|--------|---------------|--------|
| `1` docker compose | 4 storitve, PostgreSQL, Keycloak, Traefik, frontend (~2 min) | <http://localhost> |
| `2` Kubernetes kind | isto na gruči kind s Helm charti + Prometheus in Grafana (prvič ~15 min) | <http://localhost:8080>, Grafana <http://localhost:3000> |

Načina ne tečeta hkrati: ob zagonu enega se drugi ustavi (premalo pomnilnika za Docker).
Ustavitev: `ustavi-taborapp.cmd` (podatki ostanejo). Iz ukazne vrstice:

```bash
taborapp-infra/start.cmd compose
```

```bash
taborapp-infra/start.cmd kind -Rebuild
```

`-Rebuild` ponovno zgradi slike po spremembi kode; `stop.cmd -QuitDocker` na koncu zapre še Docker Desktop.

## 1. Docker Compose (ročno)

```bash
docker compose up --build
```

Po približno minuti (Keycloak se zažene zadnji) je aplikacija na **<http://localhost>**.

| Kaj | Naslov |
|-----|--------|
| aplikacija | <http://localhost> |
| Swagger UI | <http://localhost/api/members/docs>, `/api/events/docs`, `/api/products/docs`, `/api/orders/docs` |
| Keycloak konzola | <http://localhost/auth> (uporabnik `admin`, lokalno testno geslo `admin_dev_pw`) |

Testni uporabniki (lokalno testno geslo `taborapp123`): `admin@taborapp.test`, `clan@taborapp.test`,
`novi@taborapp.test`. Vrednosti lahko spremeniš v datoteki `.env` (glej `.env.example`).

Preizkus celotnega toka:

1. Prijavi se kot `novi@taborapp.test` (ali klikni *Registracija* in ustvari nov račun) → *Moj profil* →
   *Oddaj registracijo* → status »V čakanju«.
2. V drugem (zasebnem) oknu se prijavi kot `admin@taborapp.test` → *Administracija → Člani* → *Potrdi*.
3. V prvem oknu se profil v 15 s osveži, žeton dobi vlogo `clan`, pojavijo se članske strani.
4. *Dogodki* → izberi dogodek → *Prijavi se na dogodek*.
5. *Trgovina* → *V košarico* → *Košarica* → *Oddaj naročilo*; admin ga vidi pod *Naročila*.

Ustavitev: `docker compose down` (z `-v` izbriše tudi podatke).

Razvoj frontenda z vročim nalaganjem: `cd ../taborapp-frontend && npm install && npm run dev`
(<http://localhost:5173>, API in Keycloak iz compose).

## 2. Lokalna gruča kind

```bash
scripts/kind-up.sh
```

Skripta: ustvari gručo `taborapp` (Kubernetes 1.34), zgradi in naloži slike, namesti Gateway API CRD-je,
Traefik, kube-prometheus-stack, ustvari `secrets.dev.env` in Secrete, namesti PostgreSQL (`postgres-dev`)
in aplikacijo z `values-dev.yaml` v imenski prostor `taborapp-dev`. Traja 10–15 minut (prvič).

| Kaj | Naslov / ukaz |
|-----|---------------|
| aplikacija | <http://localhost:8080> |
| Grafana | `scripts/grafana.sh` → <http://localhost:3000> (`admin` / `GRAFANA_ADMIN_PASSWORD` iz `secrets.dev.env`) |
| stanje | `kubectl get pods,httproute,gateway -n taborapp-dev` |
| demonstracije | `scripts/demo/01-…05-*.sh` |
| odstranitev | `scripts/kind-down.sh` |

Možnosti: `SKIP_MONITORING=1` (brez Prometheusa in Grafane), `SKIP_BUILD=1` (brez ponovne gradnje slik).
Po spremembi kode skripto preprosto zaženi znova.

Ročna namestitev samo aplikacije (če je ostalo že nameščeno):

```bash
helm dependency update helm/taborapp
```

```bash
helm upgrade --install taborapp helm/taborapp -n taborapp-dev -f helm/taborapp/values-dev.yaml
```

## 3. Azure

Skripte so pripravljene in sintaktično preverjene (`bash -n`, `shellcheck`), **niso pa bile zagnane
proti Azure** – prvi zagon opravi sam in spremljaj izpis.

### Predpogoji

```bash
az login
```

```bash
az account set --subscription "Azure for Students"
```

Docker Desktop mora teči (gradnja slik).

### Namestitev

```bash
LETSENCRYPT_EMAIL=tvoj@e-naslov scripts/azure-setup.sh taborapp-rg westeurope
```

Kaj skripta naredi (idempotentno – ob napaki jo zaženi znova):

1. skupina virov, **ACR** (Basic), **AKS** (Free tier, 2 × `Standard_B2ms`, `--attach-acr`);
2. **Azure Database for PostgreSQL Flexible Server** (Burstable B1ms, PostgreSQL 16, TLS obvezen),
   požarni zid samo za izhodni naslov AKS, 5 baz in 5 uporabnikov z dostopom samo do svoje baze;
3. statični **javni IP z DNS oznako** `taborapp-<pripona>.westeurope.cloudapp.azure.com`;
4. Gateway API CRD-ji, **Traefik**, **cert-manager**, **kube-prometheus-stack**;
5. `scripts/build-push.sh 1.0.0` (gradnja in potisk slik v ACR);
6. `scripts/azure-deploy.sh 1.0.0` (Secreti + `helm upgrade --install` z `values-prod.yaml`).

Imena virov se zapišejo v `azure.env`, gesla v `secrets.prod.env` (oboje v `.gitignore`). Na koncu
skripta izpiše javni naslov. Certifikat Let's Encrypt je izdan v nekaj minutah:

```bash
kubectl get certificate,gateway,httproute -n taborapp-prod
```

Parametri: `NODE_VM_SIZE`, `NODE_COUNT`, `DNS_LABEL`, `VERSION`.

### Nova različica

```bash
scripts/build-push.sh 1.0.1
```

```bash
scripts/azure-deploy.sh 1.0.1
```

### Varčevanje s kreditom

```bash
scripts/azure-stop.sh
```

```bash
scripts/azure-start.sh
```

`az aks stop` ustavi vozlišča (plačuje se samo disk), PostgreSQL se ustavi posebej; Azure ga po 7 dneh
sam zažene. Brisanje vsega: `az group delete --name taborapp-rg` (nepovratno).

### Odpravljanje težav

| Simptom | Preveri |
|---------|---------|
| certifikat ni izdan | `kubectl describe certificate -n taborapp-prod`, `kubectl get challenges -A`; DNS oznaka mora kazati na IP Traefika (`kubectl get svc -n traefik`) |
| stran ni dosegljiva | `kubectl get svc traefik -n traefik` (EXTERNAL-IP), `kubectl get gateway -n taborapp-prod -o yaml` (stanje poslušalcev) |
| pod ni Ready | `kubectl describe pod`, `kubectl logs`; `/health/ready` pove, ali je težava baza |
| migracijski Job ne uspe | `kubectl logs job/<storitev>-migrate -n taborapp-prod` (običajno požarni zid baze ali geslo) |
| Docker Desktop se ne zažene (okno z napako »Secrets Engine … engine.sock«) | po nepravilni ustavitvi ostane pokvarjen vtičnik; zapri Docker, preimenuj mapo `%LOCALAPPDATA%\docker-secrets-engine` (npr. v `docker-secrets-engine.broken`) in ga zaženi znova |
| Keycloak se dolgo zaganja | v produkcijskem načinu prvi zagon traja 1–3 minute (startupProbe dovoli 6 minut) |
