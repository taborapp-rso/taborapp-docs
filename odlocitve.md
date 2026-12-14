# Dnevnik odločitev

Kratek zapis odločitev, ki niso bile izrecno določene v navodilih.

| # | Odločitev | Razlog |
|---|-----------|--------|
| 1 | Dodan parameter `OIDC_INTERNAL_URL` | Izdajatelj v žetonu je javni URL (`http://localhost/auth/...`, v oblaku `https://...`), ki iz vsebnika ni vedno dosegljiv. JWKS se zato prenese z notranjega naslova (`http://keycloak:8080/...`), `iss` pa se še vedno primerja z `OIDC_ISSUER_URL`. Privzeto sta enaka. |
| 2 | Dodan zaupni odjemalec `event-service` in vloga `service` | Periodično naknadno preverjanje prijav nima uporabnikovega žetona (velja 5 minut), `/internal` pa zahteva veljaven JWT. Storitev zato uporabi lasten žeton (client credentials). `/internal/members/{sub}/status` dovoli le članu samemu, adminu ali vlogi `service`. |
| 3 | Izvoz realma brez skrivnosti | Gesla testnih uporabnikov in skrivnosti odjemalcev so nadomestni znaki `${KC_...}`, ki jih Keycloak ob uvozu zamenja iz okolja. Isti izvoz je varen za javni repozitorij in za produkcijo (tam so gesla naključna). |
| 4 | Lokalne testne vrednosti kot privzetki v `docker-compose.yml` | Da `docker compose up` deluje brez priprave. Vrednosti so označene kot testne in se v gruči ne uporabijo. |
| 5 | Usmerjene so tudi poti `/api/expected-members`, `/api/registrations`, `/api/categories` | Končne točke iz specifikacije ne ležijo pod `/api/members`, `/api/events`, `/api/products`, zato imajo ustrezni `HTTPRoute` dodatno predpono. |
| 6 | Swagger UI na `/api/<storitev>/docs` | Dokumentacija je dosegljiva prek prehoda brez dodatnih poti. |
| 7 | Breaker šteje **vsak poskus**, ne celotne operacije | Breaker se odpre hitreje (`CB_FAIL_MAX` neuspelih poskusov) in ponovni poskusi se ustavijo takoj, ko je odprt. Izvedba z javnim API-jem `pybreaker` (ta nima asinhronega klica brez Tornada). |
| 8 | Migracije kot Helm hook Job (`pre-install,pre-upgrade`) | Migracija teče enkrat na izdajo, ne ob vsakem zagonu poda. Zato je razvojni PostgreSQL ločen chart (`postgres-dev`), nameščen pred aplikacijo. |
| 9 | Skrivnosti in ConfigMap realma ustvari skripta, ne Helm | V chartih in values ni skrivnosti; `create-secrets.sh` jih naredi iz lokalnih spremenljivk. |
| 10 | Gruča kind na vratih `8080`, pripeta na Kubernetes 1.34 | Vrata 80 uporablja docker compose. Kubernetes 1.35+ se ne zažene na gostiteljih s cgroup v1 (Docker Desktop na starejšem jedru WSL2). |
| 11 | V testih SQLite namesto PostgreSQL | Testi tečejo brez Dockerja. Modeli so prenosljivi (`text[]` ima različico JSON samo za SQLite); `SELECT ... FOR UPDATE` in delni indeks sta preverjena ročno na PostgreSQL. |
| 12 | Naročilo zaloge ne zmanjša | Specifikacija določa le preverjanje zaloge ob oddaji; zalogo ureja administrator. Rezervacija zaloge bi zahtevala dodatno interno končno točko. |
| 13 | `directAccessGrantsEnabled` za `taborapp-frontend` | Demo skripte in obremenitveni test dobijo žeton z geslom testnega uporabnika. Frontend uporablja samo Authorization Code + PKCE. |
| 14 | Dodatne zastavice `ordering_enabled`, `profile_registration_enabled` | Vsaka storitev ima vsaj eno zastavico, mehanizem je enak. |
| 15 | Prijava po koncu dogodka vrne 409 `event_finished` | Smiselno poslovno pravilo, ki ga specifikacija ne omenja. |
| 16 | `seedData: true` tudi v `values-prod.yaml` | Demo podatki za zagovor. Za pravo uporabo nastavi na `false`. |
| 17 | AKS privzeto 2 × `Standard_B2ms` | Na `B2s` (4 GB) je za Keycloak, Prometheus in Grafano premalo pomnilnika. Velikost je parameter `NODE_VM_SIZE`. |
| 18 | Dostop do Azure PostgreSQL samo z izhodnega naslova AKS | Ožje od pravila »dovoli vse storitve Azure«. Uporabnike baz ustvari enkratni pod `psql` v gruči. |
| 19 | Grafana brez javne poti | Dostop s `kubectl port-forward` (`scripts/grafana.sh`); `HTTPRoute` za Grafano ni bil zahtevan. |
| 20 | Obremenitveni test s k6 iz vsebnika | Ni treba nameščati `hey`/`k6`; skripta `05-load-test.sh` zažene `grafana/k6`. |
